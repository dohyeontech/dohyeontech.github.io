---
title: "The HTML Validator Ran the Attacker's Code: W3C's 32-Hour Breach and the Nu HTML Checker Schematron RCE (GHSA-h42g-x9f9-rgvr)"
subtitle: "W3C's public Nu HTML Checker took any schema URL from an unauthenticated request, data: URLs included. A Schematron schema was compiled to XSLT and run by the bundled Saxon 9.1, whose reflexive Java extension functions reach java.lang.Runtime.exec(). GHSA-h42g-x9f9-rgvr, CVSS 3.1 9.8, no CVE. Three commits on 20 December removed request-supplied schemas, jing's Schematron support and Saxon; 26.12.22 ships the fix. W3C's HTML validator is still offline."
canonical_url: "https://dohyeontech.github.io/posts/w3c-nu-html-checker-schematron-rce/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_w3c_vnu_rce_en.png"
tags: [security, webdev, java, vulnerability]
source_ko: "https://dohyeontech.github.io/posts/w3c-nu-html-checker-schematron-rce/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/w3c-nu-html-checker-schematron-rce/).*

On 21 December, W3C published an incident report on its blog, "Security incident of 19–20 December 2026", written by Vivien Lacourba, Director, Systems. Between 19 and 20 December an attacker gained unauthorized access to part of W3C's internal infrastructure. W3C detected the intrusion on 20 December, cut off the attacker's access the same day, and says it has seen no attacker activity since 20 December at 16:40 UTC. Until then, the attacker moved through internal systems for 32 hours.

The way in was one of W3C's public web services: the open-source **Nu HTML Checker** that powers its HTML validator at validator.w3.org/nu. W3C names the flaw's GitHub advisory, GHSA-h42g-x9f9-rgvr. On 19 December the attacker used it to run commands on the servers hosting the validator. From there it moved to other internal systems using SSH keys and system passwords it found along the way, including credentials the configuration and backup systems rely on. That gave it read access to many W3C servers, its configuration management system and its source code repositories. The discovery started with an alert about an access token W3C had not created.

W3C lists what it treats as exposed: the directory that stores W3C account credentials, copied by the attacker (passwords were stored hashed, not in plain text, but hashes can be attacked offline); internal databases, including member and participant records; a number of staff and board mailboxes, copied or read; internal documents and support tickets, some Member-only and Board documents among them; and source code and configuration from internal repositories, plus the credentials that servers use to communicate securely with each other. The attacker searched the stolen mail for payment, banking and cryptocurrency terms, which W3C reads as a financial motive. W3C has no evidence so far that the information has been misused, no evidence the attacker sent mail from W3C systems, and has verified that its specifications and published documents were not changed. It has reset all W3C account passwords and asks account holders to change the same password anywhere else it was reused.

## The advisory: GHSA-h42g-x9f9-rgvr, CVSS 9.8, no CVE

The advisory is [GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr), "Remote code execution in the checker service through request-supplied schemas", published on 22 December at 10:54 UTC by validator/validator maintainer sideshowbarker. Severity is Critical, CVSS 3.1 score 9.8, vector `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` — network reachable, no privileges, no user interaction, high impact on confidentiality, integrity and availability. The weakness is CWE-73, external control of file name or path. **There is no CVE ID.**

Affected packages are Maven `nu.validator:validator` and npm `vnu-jar` below 26.12.22; the fixed version is 26.12.22. npm published vnu-jar 26.12.22 at 09:44 UTC on 22 December, and GitHub's "latest" release was updated at 12:53 UTC the same day. The Hacker News covered the incident on 22 December at 17:42 UTC.

One distinction matters for exposure. The advisory is about the checker **running as a web service**: `nu.validator.servlet.Main`, `vnu.war`, the Docker image. The command-line checker (`vnu`, `java -jar vnu.jar`) is not affected by itself, but a service that hands untrusted schema URLs to the CLI or to `SimpleDocumentValidator` is affected the same way.

W3C took the HTML validator down. As a precaution it also suspended the other validators: CSS Validator, Internationalization Checker, Feed validator, RDF Validator and Link Checker. The HTML validator will stay offline until the vulnerability is fixed and the service runs in a more isolated environment. As of 09:00 KST on 23 December, validator.w3.org/nu redirects to W3C's status incident page. The fix is out; W3C has not yet brought its service back.

## A schema the request chooses, a schema the server preloads

Nu HTML Checker is the Java validator W3C publishes on GitHub (`validator/validator`). It checks HTML documents against fixed schema sets (HTML5 Relax NG and friends) and built-in checkers for ARIA, microdata, SVG and so on.

There are two ways to choose a schema. One is the **preset** the server reads from `resources/presets.txt` at startup. The file holds five presets, each line pairing a label such as `HTML + SVG + MathML` with the schema URLs that preset uses (for example `http://s.validator.nu/html5.rnc http://s.validator.nu/html5/assertions.sch http://c.validator.nu/all/`). The server's static initializer preloads the schemas for those URLs into `preloadedSchemaUrls` and `preloadedSchemas`, looked up by binary search.

The other is the **schema the request names**. The checker's HTML form has always allowed its `schema` field to carry an `http(s)://…` URL or a `data:…` URL list: "check my document against my schema". The question is how far the server trusted that field.

Before the fix, `setup()` in `VerifierServletTransaction.java` (near line 1080) copies the request's `preset` parameter into `schemaUrls` if it is non-empty, otherwise it copies the `schema` parameter — with no check against the presets list. Then `validate()` calls `validatorByUrls(schemaUrls)` (line 1836), which splits the value on spaces and hands each URL to `validatorByUrl(url)` → `resolveSchema(url, jingPropertyMap)` (line 1925).

```java
// VerifierServletTransaction.java (pre-26.12.22, resolveSchema)
int i = Arrays.binarySearch(preloadedSchemaUrls, url);
if (i > -1) {
    Schema rv = preloadedSchemas[i];
    if (options.contains(WrapProperty.ATTRIBUTE_OWNER)) {
        ...
    } else {
        return rv;
    }
}

externalSchema = true;

TypedInputSource schemaInput = (TypedInputSource) entityResolver.resolveEntity(null, url);
SchemaReader sr = null;
if ("application/relax-ng-compact-syntax".equals(schemaInput.getType())) {
    sr = CompactSchemaReader.getInstance();
} else {
    sr = new AutoSchemaReader();
}
Schema sch = sr.createSchema(schemaInput, options);
```

The key point is that any URL missing from `preloadedSchemaUrls` is **fetched and compiled as-is**. The `entityResolver` is a `LocalCacheEntityResolver` over a `DataUriEntityResolver` and a `PrudentHttpEntityResolver`: both `data:` URIs and `http(s)` URLs are accepted and read. If the media type is Relax NG Compact (`application/relax-ng-compact-syntax`) the code uses `CompactSchemaReader`; otherwise it uses `AutoSchemaReader`, which, as the name says, detects the schema language from the document itself. What sits inside that detection is the **Schematron** module of jing (the `thaiopensource` library, relocated to `nu.validator.vendor.thaiopensource.*` in the build). `jing-trang/mod/jing/mod.xml` registered two SchemaReaderFactory providers: `NewSaxonSchemaReaderFactory` and `SchematronSchemaReaderFactory`.

Schematron (ISO/IEC 19757-3) is a rule-based validation language for XML. jing's Schematron implementation **compiles a Schematron schema into an XSLT stylesheet** and hands it to the JAXP `TransformerFactory`. Both vnu.jar and vnu.war bundled **Saxon 9.1** (`jing-trang/lib/saxon9.jar`, 5,032,115 bytes) as that XSLT engine; `build/build.xml` packs the jar into both the jar and the war. The problem is that Saxon 9.1 enables **reflexive Java extension functions**. An XPath expression inside a Schematron schema can call arbitrary Java methods, `java.lang.Runtime.exec()` included, and for the same reason `unparsed-text()` reads local files without passing through the URI resolver the checker installs.

The risk differs by Saxon edition. The Maven artifact `nu.validator:validator` declares Saxon-HE 9.6.0-4 in its POM, and HE refuses reflexive Java calls — so on that path Java execution is blocked, though `unparsed-text()` still reads local files. The Saxon 9.1 bundled in vnu.jar, vnu.war, the `vnu-jar` npm package and the Docker image, and builds that explicitly use Saxon-PE or Saxon-EE, allow the Java calls too.

Put simply, this is a flaw where **a rule file (data) sent by the requester is compiled into code and runs with the checker process's privileges** — the point CWE-73 points at. The checker itself never used Schematron: `http://s.validator.nu/html5/assertions.sch` in the presets only has the `.sch` name; it is the built-in Assertions checker, not a Schematron schema. An unused capability sat open to a single unauthenticated request, and that capability brought an execution engine with it.

## From one request to command execution

One thing up front: there is no public PoC. Neither W3C nor the advisory says which request or which schema document the attacker used, or whether it was a `data:` URL or an external one. The flow below is reconstructed from the advisory, the pre-26.12.22 source and the patch diff.

1. The attacker sends one unauthenticated request to the checker service, pointing the `schema` or `preset` parameter at a Schematron schema. The value is a space-separated URL list, so a request can mix a legitimate built-in schema URL with an attacker schema URL (or a Schematron document carried in a `data:` URL).
2. `setup()` copies the parameter into `schemaUrls` without comparing it to the presets list. `validatorByUrls()` splits on spaces; `resolveSchema()` sees the URL is not in the preloaded list, sets `externalSchema = true`, and fetches it through the entity resolver. The chain `LocalCacheEntityResolver` → `DataUriEntityResolver` → `PrudentHttpEntityResolver` handles both `data:` and `http(s)` URLs.
3. `AutoSchemaReader` sees the Schematron namespace and selects Schematron. `SchematronSchemaReaderFactory` builds a `SchemaReaderImpl`, and the schema is compiled to XSLT. The execution engine is the Saxon 9.1 bundled in vnu.jar.
4. During XSLT evaluation, an XPath expression in the schema calls a Java method such as `java.lang.Runtime.exec()` through reflexive extension functions. Commands run as the user the checker process runs as. The same schema can read local files that user can read via `unparsed-text()`.
5. What happened next inside W3C's network is what the report summarises. Having run commands on the validator servers, the attacker spent 32 hours moving to internal systems and collecting SSH keys and system passwords. Configuration and backup system credentials were among them, leading to read access to many servers, the configuration management system and source repositories. Detection came on 20 December from an alert about an access token W3C had not created.

The request shape, at the parameter level only:

```text
# request parameters (query string or multipart/form-data body)
# the value is a space-separated list of schema URLs
preset=<schema URL list>
schema=http://s.validator.nu/html5.rnc data:application/xml,<Schematron schema document ...>

# setup() (before the fix)
String preset = request.getParameter("preset");
if (preset != null && !"".equals(preset)) {
    schemaUrls = preset;
} else {
    schemaUrls = request.getParameter("schema");
}
# -> validatorByUrls() -> SPACE.split(schemaList) -> validatorByUrl(url) -> resolveSchema(url, jingPropertyMap)
```

The checker form's own `schema` field had long accepted `https?://…` and `data:` URL lists. The attacker did not have to create a vulnerability; one branch of the input the service already accepted happened to be an executable schema format.

## What operators of the checker should do now

For anyone running a public instance or an internal checker service, the first step is a version check and an upgrade. At 26.12.22 or later this path is closed.

```bash
# npm distribution
npm ls vnu-jar          # should be 26.12.22 or later

# is Saxon still inside vnu.jar / vnu.war? (a sign of a pre-fix build)
unzip -l vnu.jar | grep -i saxon9.jar
unzip -l vnu.war | grep -i saxon9.jar
```

If a pre-fix version was exposed to the internet or to untrusted clients, the advisory says to **treat that server as possibly compromised**. Look in access logs for `schema` or `preset` values that are not in the presets file, and rotate every credential the checker's user account could read. But the checker form posts both parameters as `multipart/form-data` fields, and most access logs do not record POST bodies — a clean log does not rule out an attack. Since the checker fetches arbitrary URLs by design, the advisory also says it should not be able to reach internal services at all.

If you cannot upgrade immediately: do not expose the checker service to untrusted clients, or put a reverse proxy in front of it that rejects every request whose `schema` or `preset` parameter is non-empty and does not exactly match a value in the presets file. That filter has to cover POST bodies (multipart form fields), not just query strings.

If you only use the CLI, this flaw itself does not affect you. A wrapper that feeds user-supplied schema URLs to the CLI gets the same treatment. Note also that 26.12.22 drops Schematron support from the CLI's `--schema` option as a side effect: pipelines that validate with Schematron schemas at the CLI may break or silently behave differently, so check before upgrading.

## The patch: close the door and remove the capability

The fix went in on 20 December — the same UTC day W3C detected the intrusion — in three commits between 12:30 and 12:50 UTC. Release 26.12.22 bundles all three.

| Commit | File changed | What it does |
| :--- | :--- | :--- |
| `cf8fa88` (12:30:16 UTC) | `src/nu/validator/servlet/VerifierServletTransaction.java` (+46/−80) | `resolveSchema()` returns only schemas preloaded at startup. A request-supplied URL is refused with "Only built-in schemas are supported." and `CannotFindPresetSchemaException`. Drops the `externalSchema` / `externalSchematron` flags and related stats |
| `d604c23` (12:30:56 UTC) | `jing-trang/mod/jing/mod.xml` (+0/−3) | Removes the bundled jing's `schematron` module dependency and the `NewSaxonSchemaReaderFactory` / `SchematronSchemaReaderFactory` provider registrations. The CLI `--schema` option no longer takes Schematron either |
| `f180e4c` (12:50:05 UTC) | `build/build.py`, `build/build.xml`, `CREDITS`, `README.md` | Removes `saxon9.jar` from the jar, the war and the classpath, drops the `net.sf.saxon:Saxon-HE:9.6.0-4` dependency from the POM, and deletes 381 lines of Saxon license text from CREDITS |

The heart of the first commit:

```java
// 26.12.22 (cf8fa88) — resolveSchema()
int i = Arrays.binarySearch(preloadedSchemaUrls, url);
if (i > -1) {
    Schema rv = preloadedSchemas[i];
    if (!options.contains(WrapProperty.ATTRIBUTE_OWNER)) {
        return rv;
    }
    if (rv instanceof CheckerSchema) {
        errorHandler.error(new SAXParseException(
                "A non-schema checker cannot be used as an attribute schema.",
                null, url, -1, -1));
        throw new IncorrectSchemaException();
    }
}
// A schema from a request-supplied URL is never loaded: Compiling one can run arbitrary code.
errorHandler.schemaError(new SAXException("Only built-in schemas are supported."));
throw new CannotFindPresetSchemaException();
```

In one line: **the patch closed the entrance (no more fetching and compiling request-supplied schemas) and removed the capability (Schematron support and Saxon)**. `resolveSchema()` now returns only URLs preloaded from the presets file and the built-in checkers. The `schema` and `preset` parameters still accept the preset URL lists the form uses, and nothing else. The commit message for `d604c23` notes that nothing in the checker used jing's Schematron implementation: the `assertions.sch` URL is the built-in Assertions checker, not a Schematron schema. `f180e4c` then took out the Saxon 9.1 jar that sat in the jar and war only to serve Schematron, along with the Maven Saxon-HE dependency. With no XSLT processor needed, there was no reason to keep it.

> The advisory fixes the version at 26.12.22. Upgrade whichever distribution you use — npm `vnu-jar`, GitHub's latest release (vnu.jar, vnu.war), or the Docker image. Separately from the patch, W3C says it will isolate services that process internet content from the rest of its infrastructure, harden backup and configuration management, move secrets into a dedicated secrets manager, and add alerting that catches unusual activity in minutes. It is replacing every credential its systems use, from database passwords to TLS certificates, and rebuilding affected servers.

For W3C account holders, W3C asks for a new account password (all were reset) and a change anywhere the same password was reused. It also warns that messages apparently from W3C asking for urgent payment or new bank details should be confirmed through a channel you already trust, and that phishing may quote real W3C conversations. W3C never asks for a password by email.

## What remains unconfirmed

- No CVE ID was assigned — only the GitHub advisory and the vendor advisory exist. Vulnerability scanners keyed on CVEs may not flag it.
- There is no public PoC and no published indicator of compromise. Which endpoint and which schema document the attacker used, and whether it was a `data:` URL or an external URL, is not disclosed by W3C or the advisory. The attack flow in this article is reconstructed from the advisory and the source diff.
- W3C has not said how many accounts, mailboxes or records were affected, nor who was behind the intrusion. It promises a fuller report once the investigation is complete.
- W3C has not published the hash scheme or storage layout of its account credentials. Beyond W3C's note that hashes can be attacked offline, the real cracking difficulty is unknown.
- It is unknown whether any other operator's public checker instance was actually exploited.
- This article did not build or run a PoC. Everything here was established from the lookup path, the patch diff and the advisory text.

*Sources: [W3C Blog — Security incident of 19–20 December 2026](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) · [GitHub Advisory — GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) · [validator/validator commit cf8fa88](https://github.com/validator/validator/commit/cf8fa88594121556003c3cd852aab6e014b925c1) · [commit d604c23](https://github.com/validator/validator/commit/d604c23c94a5430b094d41c2497657cb58ce3671) · [commit f180e4c](https://github.com/validator/validator/commit/f180e4c48fecf49e4d19f5d87a5f93d16fc4abba) · [W3C Status — incident notice](https://status.w3.org/incidents/rldclvrkyfxb) · [The Hacker News — Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html) · [validator/validator — pre-26.12.22 source (9980b10)](https://github.com/validator/validator/tree/9980b10ee70ee823d7a36facd08364831884396d) · [validator/validator — resources/presets.txt](https://github.com/validator/validator/blob/9980b10ee70ee823d7a36facd08364831884396d/resources/presets.txt)*

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/w3c-nu-html-checker-schematron-rce/).*
