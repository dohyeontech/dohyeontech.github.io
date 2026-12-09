---
title: "One Header Handed Over SSO: An LLM Agent Took Three Apereo CAS Deployments in Five Days"
subtitle: "CrowdStrike traced three intrusions between 4 and 9 October 2026 to an unauthenticated SpEL injection in Apereo CAS theme resolution — a flaw Apereo fixed in September without a CVE, which is why scanners never flagged it. The code path is a one-line header read, a chaining resolver that never asked whether the theme existed, and a view layer that pasted the string into a template name."
canonical_url: "https://dohyeontech.github.io/posts/apereo-cas-theme-spel-llm-agent-intrusions/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_apereo_cas_theme_spel_en.png"
tags: [security, ai, identity, vulnerability]
source_ko: "https://dohyeontech.github.io/posts/apereo-cas-theme-spel-llm-agent-intrusions/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/apereo-cas-theme-spel-llm-agent-intrusions/).*

On 7 December 2026, CrowdStrike's Counter Adversary Operations published a report on three intrusions that ran between 4 and 9 October. The victims were a U.S. logistics company, a multinational insurer, and a U.S. insurer. In all three, the commands the intruder sent appeared as child processes of a Java CAS process. In almost nothing else were they alike: the tooling, C2 ports, shells and exfiltration methods differed from case to case.

What tied them together was tempo, not artefacts. The operator read the output of one intrusion and planned the next, debugged tooling during the second, and in the third spent a single 74-minute session reverse-engineering a proprietary encryption class. Pauses between bursts ran 8 to 21 minutes and each pause preceded a change of objective. CrowdStrike's assessment is that this was a human-guided agent, not a person typing.

The reason it is worth reading again now sits at the entrance. Apereo's advisory of 8 September 2026 opens with this: an unauthenticated attacker can execute arbitrary commands on a CAS server by sending a crafted `theme` header to the public login endpoint. No credentials, secrets, user interaction, optional CAS modules, writable files or outbound connection required. The attack surface is one HTTP header on the login page.

| Item | Value | Source |
| :--- | :--- | :--- |
| Affected | Apereo CAS Server 7.3.x | Apereo advisory, 2026-09-08 |
| Type | SpEL injection via theme name, leading to unauthenticated RCE as the CAS service account | Apereo, CrowdStrike |
| CVE | **None** — NVD keyword search on 8 Dec 2026 returns no 2026 Apereo CAS record | NVD API |
| CVSS | **None** — the project published no score | Apereo advisory |
| CISA KEV | **Not listed** — catalog 2026.12.07 (1,815 entries) has no Apereo entry | KEV catalog |
| National advisory | CERT-FR CERTFR-2026-AVI-1150 (2026-09-10), risk "remote arbitrary code execution" | CERT-FR |
| Exploitation | 4–9 Oct 2026, three organisations | CrowdStrike CAO |
| Fix | 7.3.8.3 per the September advisory; 7.3.9 / 8.0.5 per the 4 December advisory | Apereo advisories |

The missing CVE is not decoration. Scanners match assets by CVE identifier; patch management tools set deadlines from CVSS and KEV membership. The 7.3.8.3 the project shipped on 8 September appears in neither. CrowdStrike says as much — the absence of a CVE made the flaw hard for scanners and patch programmes to detect or prioritise — and notes that it asked for one to be assigned.

## 1. Where a single header goes

The theme feature in CAS is not cosmetic. Every Thymeleaf view — login, admin, error pages — can have a per-theme template override, and the theme is decided per request. That decision point is where the flaw lives.

The order is fixed in `CasThemesAutoConfiguration`: cookie (`CookieThemeResolver`), session (`SessionThemeResolver`), request header (`RequestHeaderThemeResolver`), registered service (`RegisteredServiceThemeResolver`), then a fixed value (`FixedThemeResolver`), with `TenantThemeResolver` appended when multitenancy is on. All of them sit behind `ChainingThemeResolver`. The header name defaults to `theme` (`ThemeProperties.java:39`), and the default theme name is `cas-theme-default` (`:24`).

Reading the header is one line.

```java
// RequestHeaderThemeResolver.java (7.3.8.2)
public String resolveThemeName(final HttpServletRequest request) {
    val theme = request.getHeader(this.themeHeaderName);      // :23
    return StringUtils.defaultIfBlank(theme, getDefaultThemeName());
}
```

The string comes back untouched. So did the chaining resolver.

```java
// ChainingThemeResolver.java (7.3.8.2) — :40-49
for (val themeResolver : chain) {
    val resolverTheme = themeResolver.resolveThemeName(httpServletRequest);
    if (!resolverTheme.equalsIgnoreCase(getDefaultThemeName())) {
        return resolverTheme;                 // no definition check
    }
}
return getDefaultThemeName();
```

Anything that is not the default name passes. Nothing asked whether a theme bundle by that name exists in this deployment, or whether the string walks out of the path with `../../`. The value then enters the view layer. `ThemeBasedViewResolver.resolveViewName()` pulls the theme per request and builds a `ThemeViewResolver` (factory `create()` at `ThemeViewResolver.java:95-101` in 7.3.8.3), and that resolver prefixes the theme name onto the template name.

```java
// ThemeViewResolver.configureTemplateThemeDefaultLocation() — 7.3.8.3
val baseTemplateName = thymeleafView.getTemplateName();
val templateName = theme + '/' + baseTemplateName;   // theme lands in the template name
val path = thymeleafProperties.getPrefix().concat(templateName)...
if (location.exists(applicationContext)) {
    thymeleafView.setTemplateName(templateName);      // view now points at it
}
```

This is where Apereo's sentence continues: the header value "reaches Thymeleaf as part of a view name and can invoke Thymeleaf's Webflow expression parser," turning a template expression into unrestricted Spring expression evaluation and then command execution with the CAS service account's privileges. CAS runs its login flow on Spring Webflow 4.0.2 (`springWebflow` in `gradle/libs.versions.toml`) and renders those views with Thymeleaf; Webflow view names pass through an expression parser, so an expression placed in the theme name is what gets evaluated.

I could not pin down the last line from public code — the exact point inside Thymeleaf where the expression is evaluated. Apereo disclosed the component and the order on 8 September and held the detail behind a grace window that, as of 8 December, has not lifted. What the code does establish is the absence of a guard in front of it. A name arriving from a cookie, a session, a header, a service, a REST endpoint or a Groovy script all met the same rule in 7.3.8.2: not the default, therefore accepted.

## 2. Trigger and three intrusions

The request is unremarkable. A GET to an endpoint that is open to anyone before authentication, plus one header.

```bash
# Shape only. The actual payload was withheld by Apereo past the grace window.
curl -s 'https://cas.example.edu/cas/login' -H 'theme: <template expression>'
```

What follows uses tools the host already has. Placed side by side, the three cases show how the operation matured.

| Aspect | Case 1 (logistics) | Case 2 (multinational insurer) |
| :--- | :--- | :--- |
| Time (UTC) | 4 Oct 02:26, ~3 hours | 5 Oct 03:48–04:57 |
| Landing | Alpine + BusyBox container, Java | Apache Tomcat, `tomcat` account |
| First foothold | BusyBox `ssl_client` reverse shell to `84.75.40[.]95:8443` | SSH key `root@blackfyre` |
| Key actions | LDAP directory dump, four account passwords overwritten, SSO tickets issued for six downstream apps | ~9,000 TOTP seeds from the Oracle MFA database, Kerberos keytabs, SAML signing keys, OAuth/JWT signing material |
| Escalation | CVE-2026-52910 kernel LPE tried three times, all failed | No evidence of success |
| Cleanup | Custom ELF left at `/tmp/poc` | ~80 cleanup commands, SSH key removed |

The case 1 shell piped `/bin/sh` through a FIFO and BusyBox `ssl_client` over TLS, wrapped in a 30-second `sleep` loop so it reconnected. The LPE targeted `6.8.0-136-generic` on Ubuntu 24.04 using a modified public PoC (written for `6.8.0-139-generic`); when it failed, the operator kept reading `/tmp/poc.log` and rebuilding. The ELF left behind hashes to `a69d65015a03d12c92875baf311ff000f7937089aeda55165d17fc1208dacc6b`.

Case 2 states the objective plainly. Within ten minutes of access the operator pulled roughly 9,000 TOTP seeds out of the Oracle MFA database. A TOTP seed is what generates the six digits a user types, so once it is out, second-factor authentication for those users is theatre. The same session took SAML IdP private keys and OAuth/JWT signing material, which is enough to forge tokens for every system CAS federates. Persistence followed with an SSH key (`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJ4S761MS692NFtPpDpzTws6XRwwLNg9wBPpxDPhCXRr`) written into the `tomcat` account's `authorized_keys`, then a reverse SSH tunnel (`-R 127.0.0.1:2223:127.0.0.1:22 -p 443`) routed through the corporate proxy via `HTTP CONNECT`. The tunnel appears to have failed, and along the way the operator left the private key to their own infrastructure on the victim's disk. An OPSEC failure, but a useful artefact for defenders.

Case 3 evolved toward leaving nothing. On 9 October, between 01:22 and 02:36, the operator worked three load-balanced CAS nodes for 74 minutes with no C2, no custom binary and no persistence. Because the load balancer distributed requests unpredictably, every command had to be atomically self-contained. After mapping the cluster with 27 `id` calls, the operator found encrypted credential blobs in CAS property files and, in under six minutes, located the proprietary encryption class using only `jar`, `unzip`, `python3` and `jshell`.

That search was done without tooling. `jar tf` listed the JARs inside the WAR so framework libraries could be filtered out, then seven Python one-liners in 60 seconds hunted the nested archives for the `S2Enc` class — two dead ends, then `commons-boot-utils-v22x-2.2.x.RELEASE.jar`. Printable ASCII strings came out of the bytecode in two paginated passes because of SpEL output size limits, which tells you how the operator was executing. From those strings came method signatures and calling conventions, enough to deliver a Base64 JShell payload that opened the WAR as a ZIP, extracted classes from four JARs into an in-memory map, defined them through a custom `ClassLoader`, loaded `S2EncPropertyDecrytingPostProcessor` reflectively and called its `main` to decrypt the `casadmin` LDAP bind password. Nothing touched disk.

The point of interest here is that the class is not open source. A payload aimed at a misspelled identifier (`Decryting`) inside a vendor JAR cannot be prepared from documentation. It was read and tested live, which is the basis for CrowdStrike's assessment that the agent generated environment-specific tooling in real time. From there the operator moved into Active Directory, attempted Kerberoasting against six service accounts, and extracted a LAPS password and a wildcard TLS certificate private key. No refusal or safety leakage appeared in any command across the three cases, and each case was more precise than the last; CrowdStrike assesses with moderate confidence a custom or fine-tuned model at the level of `dealignai/MiMo-V2.6-Flash-RL-UNCENSORED` or Zhipu's `GLM-5.3`.

## 3. What the 9 September commit actually built

Apereo pointed to 7.3.8.3 on 8 September and deferred the detail. The change that closes this class in the codebase is commit `cf20a111d3` of 9 September ("memoize themes and protect theme caching feeds in unbounded caches"), and it touches three places.

| File | Change | Effect |
| :--- | :--- | :--- |
| ChainingThemeResolver | adds `isThemeDefined()` | names without a definition fall through to the next resolver |
| HttpUtils | drops SpEL resolution of header keys and values | removes the evaluation path in outbound REST calls |
| RegisteredServiceThemeResolver | stores the result as a request attribute | resolves once per request |

`isThemeDefined()` is the core. Given a name, it checks for `[theme].properties` at the root of a configured template prefix, then at the classpath root, and drops the name if neither exists. Only successful lookups are cached — the comment notes this bounds the set by the themes the deployment actually ships, which pairs with the same commit's work on unbounded caches.

The tests added alongside show what the change was meant to stop.

```text
# theme header in, resolved theme out (ChainingThemeResolverTests)
custom-theme               -> custom-theme        defined theme
<random UUID>              -> cas-theme-default   undefined: ignored
../../../../etc/cas/config -> cas-theme-default   traversal: ignored
bogus + service theme      -> service theme       yields to next resolver
REST returns unknown name  -> cas-theme-default   name does not exist
```

The third line matters. Locking down path traversal with a test is the project acknowledging that a theme name is pasted into a template and resource path. The fifth brings Groovy and REST theme sources under the same contract. The 8.1.0-RC2 release notes describe it as closing "a gap where names taken from a request header, cookie or session value were used without any check."

Now the part worth checking yourself: is that verification in the recommended 7.3.8.3? In the public repository the difference between `v7.3.8.2` and `v7.3.8.3` is two files and one commit — the version string in `gradle.properties` and a Thymeleaf bump from `3.1.3.RELEASE` to `3.1.5.RELEASE` in `gradle/libs.versions.toml`. `isThemeDefined()` is not in 7.3.8.3, and it is not in 7.3.9 or 8.0.4 either. It exists in tags from 8.1.0-RC2 through RC4, none of which is a release. Thymeleaf 3.1.5 shipped in April 2026, so it is hard to read as a change aimed at a September flaw.

Which means the public repository cannot establish what 7.3.8.3 closes. Until the withheld detail is published, treating the header as input from outside the trust boundary is the safer bet than trusting a version string.

## 4. What to do on a live deployment

There are two patch targets. For the September flaw alone, 7.3.8.3. Including Apereo's 4 December advisory, 7.3.x moves to 7.3.9 and 8.0.x to 8.0.5; that one covers deployments acting as a SAML2 identity provider or an OAuth/OpenID Connect provider, and bundles several reports received from 24 November into a single release. If you are opening a change ticket now, 7.3.9 / 8.0.5 is the destination.

Separately, the fact that the entrance is an HTTP header leaves risk that a proxy line can remove. Where theme switching is not actually in use, drop the header at the edge.

```nginx
# Drop the theme header on the login path (deployments without theme switching)
map $http_theme $drop_theme { default 1; "" 0; }
if ($drop_theme) { return 400; }   # or: proxy_set_header theme "";
```

For detection, child processes of the CAS JVM are the cheapest signal. In all three cases the intruder's commands spawned beneath the CAS process. If `ps -ef --forest` shows `sh`, `bash`, `python3`, `jshell`, `nc` or `openssl s_client` hanging under `java`, that is the incident. Keep containers minimal and remove `jshell` and `python3` where they are not operationally needed — CrowdStrike recommends this, and the case 3 reflection ran on exactly those two interpreters.

Patching is only half the work; the material has to be rotated. On the case 2 evidence, ~9,000 TOTP seeds are gone, so those users need re-enrolment. SAML IdP private keys, OAuth/JWT signing material, Kerberos keytabs and the wildcard TLS private key all need replacement. So do the CAS property encryption key (the `S2Enc` family) and any `casadmin`-style bind passwords. On the hosts, check `authorized_keys` for `blackfyre` or the ed25519 key above, check for `/tmp/poc`, `/tmp/poc.log` and `/tmp/.x2`, and look for `.vault` files, SQL dumps and property files sitting on NFS mounts — the AD credentials and LAPS password in case 3 came from files like those.

One last thing the campaign shows. The operator did not go looking for a vulnerability. It picked a flaw disclosed in September that had no CVE and therefore never surfaced in a patch list, and it worked in three organisations the same way. Closing a flaw and making that flaw visible to asset management tooling are separate jobs, and here the second one was missing, so the first one was late.

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/apereo-cas-theme-spel-llm-agent-intrusions/).*
