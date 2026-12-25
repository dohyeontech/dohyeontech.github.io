---
title: "PaperCut Named the Patch Date Before the CVE: AI-Generated Multi-Step Attacks and the Claude-Assisted Disclosure"
subtitle: "PaperCut NG/MF gets 26.0.8 and 25.0.15 on 29 December at 08:00 KST (28 December 23:00 UTC), five days after a notice saying AI-generated multi-step attacks are already being used against internet-facing servers. Anthropic's researchers spotted the activity, used Claude to identify and reproduce exploit chains in their lab, and reported through CVD. No CVE, no affected range, no technical detail until release day."
canonical_url: "https://dohyeontech.github.io/posts/papercut-ng-mf-ai-generated-zero-day-anthropic-claude/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_papercut_ai_zero_day_en.png"
tags: [security, ai, vulnerability, papercut]
source_ko: "https://dohyeontech.github.io/posts/papercut-ng-mf-ai-generated-zero-day-anthropic-claude/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/papercut-ng-mf-ai-generated-zero-day-anthropic-claude/).*

## The patch date arrived before the CVE

At 16:00 AEDT on 24 December (14:00 KST), PaperCut published an "Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026" in its support knowledge base. The order is the reverse of a normal advisory. The versions and the date came first; CVE identifiers and technical detail are still absent. The notice says **PaperCut NG/MF 26.0.8 and 25.0.15** ship on 29 December at 10:00 AEDT — 23:00 UTC on Monday 28 December, 08:00 KST on Tuesday 29 December.

The reason is in the first paragraph. PaperCut says it "received confidential briefings from security intelligence groups and Anthropic's security research lab, that complex AI generated multi-step attacks are currently being developed and used against PaperCut NG/MF. We are aware of targeted exploitation of servers that can be reached from the internet." The vendor states it "developed fixes for the complex exploit chains found by both Anthropic's security research lab and external security experts."

How Anthropic arrived at this is one FAQ paragraph. Anthropic's security researchers, through their own detection mechanisms, became aware of problematic activity and investigated. **With the assistance of Claude**, they identified potential exploits and reproduced them in their own lab environment, then handed the result to PaperCut under its Coordinated Vulnerability Disclosure (CVD) policy. PaperCut adds that other external researchers assisted as well.

PaperCut calls this the second one. "We know this is the second significant AI-assisted attack targeting PaperCut in the past few months." The first was the August chain of CVE-2026-81578 and CVE-2026-82078. On whether the same actor is behind both, PaperCut draws a line: it has "no knowledge of, and has not been briefed on, the identity of the attackers." What the briefings did cover, per the FAQ, is the **type of organisations that use PaperCut and its large install base**: products that sit on the boundary between internal and external networks — border gateways, network security products and self-hosted products like PaperCut NG/MF — are being targeted.

The actor, the number of victim servers, the timing of intrusions and the CVE identifiers are all undisclosed. What is public: the attack chain "is sophisticated and complex, chaining multiple CVEs"; CVE details will be published in a security bulletin with the release; and additional CVEs identified during the internal security uplift and the perimeter and adjacency review will be disclosed at the same time. "Everything we can share right now is on this page," PaperCut writes, adding that support, resellers and account managers have no more detail.

| Time (KST) | Event |
| :--- | :--- |
| 2026-08-27 08:42 | Education customer reports a compromised PaperCut MF server (09:42 AEST). PaperCut declares P0; three emergency patches follow |
| 2026-08-31 | CISA KEV adds CVE-2026-81578 and CVE-2026-82078 |
| 2026-09-10 | Maintenance releases 26.0.5, 25.0.13 and 24.1.10 |
| 2026-11-23 | 26.0.7 released (carries the 10 December batch, including CVE-2026-94182) |
| 2026-12-08 | 25.0.14 released |
| 2026-12-24 14:00 | PaperCut publishes the advance notice for the 29 December security release |
| 2026-12-24 22:02 | BleepingComputer reports |
| 2026-12-25 01:02 | The Hacker News reports |
| 2026-12-29 08:00 | 26.0.8 and 25.0.15 scheduled; security bulletin and CVEs published |

Two points of timing drive the notice. One is the holiday: "It is likely that this attack is deliberately timed at this time of year to take advantage of low staffing." The other is speed after disclosure: "The industry is finding that within 24 to 48 hours automated bots are reverse engineering and weaponizing fixes." Even administrators who upgraded after the 10 December bulletin are asked to reserve a maintenance window for the 29th.

## The chain is unpublished. PaperCut's last two advisories show its shape

As of 09:00 KST on 25 December there is no primary source that names the components of this chain. No CVE identifiers, no affected version ranges, no file names. This article does not invent function names or line numbers to fill the gap. Instead it maps the product surface and the two disclosures from the past few months to show **which surfaces and which classes of defect could feed such a chain**. The August and December defects below are not confirmed components of the current chain; PaperCut has not said whether the same code is involved.

PaperCut NG and MF are self-hosted **Java web applications**. GreyNoise describes them as "self-hosted Java web applications that by default run with SYSTEM-level privileges on Windows and are usually domain-joined and integrated with Active Directory." Default ports are HTTP **9191**, HTTPS **9192** (SSL), device RPC **9193** for embedded copier/MFP solutions, and HTTPS **9195** for Print Provider communication. The admin interface is `http://<server>:9191/admin`; `/user`, `/central-reports`, `/webcashier` and `/release` serve the other web interfaces. The Application Server version is shown under `About > Version info` in the admin interface.

| CVE | Defect class (CWE) | PaperCut's own description |
| :--- | :--- | :--- |
| CVE-2026-81578 | Authentication bypass (CWE-306) | Unauthenticated remote requests targeting administrative functions trigger backend actions before access validation completes. Certain system configuration can be modified. CVSS 4.0 8.8 |
| CVE-2026-82078 | Unsafe dynamic class loading (CWE-470) | The database connection utilities instantiate driver classes from a configurable driver name without an allowlist. If configuration is manipulated, arbitrary Java bytecode on the classpath runs under the PaperCut server process. CVSS 4.0 9.4 |
| CVE-2026-94182 | Improper authorization (CWE-1390) | An unauthenticated attacker with network access to the Application Server can obtain a valid token for the Release Station XML-RPC interface: enumerate users, read user details, reset card PINs, create internal users, control print jobs, attempt credential guessing against connected directory services. CVSS 4.0 9.3 |
| CVE-2026-85099 | Auth bypass by spoofing (CWE-290, 306) | An unauthenticated attacker with network access to both a Site Server and the Application Server can obtain internal server identifiers and impersonate a Site Server, reaching database synchronisation data. CVSS 4.0 9.2 |
| CVE-2026-101119 | External class loader (CWE-470) | An attacker who already holds PaperCut administrator access and file-system write access to the classpath can place a malicious Java class and run it. CVSS 4.0 7.5 |

The August chain is documented in some detail by Rapid7. PaperCut is built on the **Apache Tapestry** framework. Tapestry's "complex direct" request format can name one page to display and a different page whose component is executed; PaperCut validated access only against the page being displayed. Choosing the public Error or Exception page for display allowed an unauthenticated caller to invoke administrative components (`ConfigEditor`, `UserList`).

The request paths Rapid7 recorded look like this (the `1` segment can be any value, and `Error` can be `Exception` or `Home`):

```text
/app?service=direct/1/Error/ConfigEditor/quickFindForm
/app?service=direct/1/Error/ConfigEditor/$Form
/app?service=direct/1/Error/UserList/$QuickFind.$Form
```

The first two reach the configuration editor and change four external user-lookup settings (`user-lookup.db-driver`, `user-lookup.db-url`, `user-lookup.id-to-username-sql`, `user-lookup.enabled`) — the feature administrators use to connect to an external card database. The attacker supplied a malicious JDBC connection and SQL. A `CALL` statement through PaperCut's bundled Apache Derby driver activated Derby's `foreignViews`, which opened an attacker-controlled H2 JDBC URL; an inline H2 `INIT` statement created a JavaScript-backed trigger; and the Nashorn engine bundled with PaperCut started an operating system process from that trigger. The third request ran a user search, which fired the external lookup and the SQL. PaperCut's CEO described it on 1 September as "an authentication bypass in the core product, followed by a complex, multi-stage exploit chain that led to remote code execution," using "a rarely used PaperCut feature that can look up card numbers from an external database."

The 10 December bulletin shows a different angle. CVE-2026-94182 was a token for the **Release Station XML-RPC interface** that could be obtained without authentication, and PaperCut noted "You don't have to use Release Stations to be affected." CVE-2026-85099 was about server-to-server trust between a Site Server and the Application Server. CVE-2026-101119 is another CWE-470 (externally controlled class selection) in the same family as August's CVE-2026-82078. The preconditions differ across the four, but the shape repeats: **inside one HTTP request, the part that gets validated and the part that actually acts are not the same thing, and a configuration value selects the execution path — a class name, a driver, a token.** PaperCut's "chaining multiple CVEs" line suggests the current chain was assembled from flaws of that kind, but which ones will only be clear from the 29 December bulletin.

The indicator list in the new notice adds a hint that was not in August: **unknown plugin files in `[install dir]/server/lib-ext/`** and **outbound connections from the Application Server to unfamiliar addresses**. `server/lib-ext` is where PaperCut keeps extension modules (the payment gateway module, for example) — a drop point for server-side Java classes and plugins. Outbound traffic from the appliance is the next hop after access. Both point in the same direction as the August chain, which ended by dropping a class into `server/lib/` and executing it. That reading is an inference from the list, not a confirmed fact.

## No exploit description yet — detection you can run today

What the notice says about the attack is three sentences. AI-generated multi-step attacks are being developed and used. There is targeted exploitation of internet-reachable servers. The timing likely targets low holiday staffing. Which requests in which order, and which files are left behind, have not been published. Detection therefore has to be built from PaperCut's own indicator list and the product's documented structure. Each item below maps a 24 December indicator to a path or setting confirmed in PaperCut documentation.

**First, establish whether the server is reachable from outside.** PaperCut asks administrators to check with network or IT for "firewall rules, port forwarding, reverse proxies, load balancers and published services." In August, the bulletin noted that "many customers found their ports had been exposed by accident." Listening and established state on the host:

```bash
# Linux: PaperCut Application Server listeners and connections
ss -tlnp | grep -E ':(9191|9192|9193|9195)\b'
ss -tnp state established | grep -E ':(9191|9192)\b'

# Windows PowerShell
Get-Process pc-app | ForEach-Object { Get-NetTCPConnection -OwningProcess $_.Id | Sort-Object State }
```

PaperCut's firewall documentation records a useful invariant: "All connections are made inbound from clients and secondary servers to the primary server. No outbound connections are made by the primary server to any workstation or secondary server." Version 24.0 and later have one exception — HTTPS 443 to the Global Entitlements Service at `https://mf.cloud.papercut.com/*`. Any other outbound flow owned by the Application Server process matches the notice's "unfamiliar outbound" indicator.

**Second, look at accounts and configuration.** The notice lists unknown administrator or user accounts, unexpected changes to administrator rights, log entries showing accounts created and later deleted, and Scan actions, Site Server or configuration changes the team did not make. Compare the admin interface (`http://<server>:9191/admin`) rights screens and `Options > Actions > Config editor`, and check recent changes around the built-in `admin` account. In August, `ConfigEditor` and `UserList` were the direct attack surface.

**Third, look at files and logs.** The notice names plugin files in `[install dir]/server/lib-ext/` that were never installed, and a `server.log` that is missing, cut short or edited. Logs live at `[app-path]/server/logs/server.log` (for example `C:\Program Files\PaperCut MF\server\logs\server.log`, rotated as `server.log.*`) and are also visible under `Logs > Application Log` in the admin interface. Service restarts are recorded in `service.log` in the same folder (Windows and Linux; `server-out.log` on macOS).

```bash
# Extension directory and recently modified files (adjust the install path)
ls -la "/opt/PaperCut MF/server/lib-ext/" 2>/dev/null || ls -la "/Applications/PaperCut MF/server/lib-ext/"
find "/opt/PaperCut MF/server" -newermt '2026-12-01' -type f -printf '%TY-%Tm-%Td %TH:%TM %p\n' 2>/dev/null | sort
ls -l "/opt/PaperCut MF/server/logs/server.log"*
```

For reference, what PaperCut first published during the August incident looked like this: strings in `server.log` such as `ERROR No suitable driver found for jdbc:no:x`, `DB URL: jdbc:derby:memory:pwn;create=true`, `Database error looking up cardID: VALUES CAST(X'cafebabe` and `DB URL: jdbc:no:x DB Driver: <5-char random>`; files `server\lib\<5-char>.class`, `server\data\content\<5-char>.cmd` and `.out` under the install directory; and `pc-app.exe` spawning `cmd.exe` to run `whoami & ver`. Later observations included a SimpleHelp agent installed as a service named "Remote Access Service" (`SimpleService.exe` under `C:\ProgramData\JWrapper-Remote Access\...`) and an AnyDesk install. Nothing guarantees this chain leaves the same artifacts; PaperCut itself now leads with **`server/lib-ext/` plugins** and **outbound connections**. Search for both sets. The August bulletin was blunt that "the absence of the above indicators is not confirmation that a system has not been affected."

**Fourth, read the security tooling.** The last indicator is alerts from endpoint protection or network monitoring (WAF, SIEM, IDS/IPS) involving the PaperCut Application Server — and PaperCut asks that EDR, SIEM and IDS/IPS be "actively monitored and up to date." GreyNoise recorded a Cloudflare WAF stopping one target during the August campaign. Border controls still made a difference against AI-speed attacks.

## What to do before the patch, and on 29 December

There is no patch until 08:00 KST on 29 December. Asked for an early or individual patch, PaperCut answers: "No. We're giving the release to every customer at the same time, with no exceptions. Giving it to some customers first would put everyone else at risk." What remains is to shrink exposure and be ready.

| Do now | Target | Note |
| :--- | :--- | :--- |
| Block inbound internet access | Application Server | Block all internet-sourced inbound at the firewall, including access via a reverse proxy |
| Move remote administration | Admin access | Put it behind a VPN. Hiding the address or changing the port does not protect the server |
| Check for compromise | Host, logs, accounts | Use the indicator list above. If compromise is suspected: secure current backups, wipe and rebuild the Application Server, restore a clean backup from before the suspicious activity |
| Reserve a window | 29 December 08:00 KST | 26.0.7 and 25.0.14 users must upgrade again. v24 or earlier: move to v26 first |

PaperCut is explicit that "a reverse proxy does not protect you on its own": if PaperCut is reachable through it from the internet, treat the server as public and block that path. Not using certain features does not help either. Where a payment gateway or another function needs the server on the internet, the notice still recommends taking it off the internet until the patch is out. And for teams leaving for the holidays: block internet access before you finish, and keep it blocked until you can upgrade.

Version rules: the target is **26.0.8 and 25.0.15**. **26.0.7 and 25.0.14**, which fixed the 10 December batch, "don't include everything in the upcoming release," so they must be upgraded again. Backporting the fixes to **version 24 or earlier is "not technically feasible"**; the recommended path is to move to version 26 as soon as possible and apply the release once it is available. PaperCut Hive, PaperCut Pocket, Mobility Print and Print Deploy are not affected.

On 29 December, take 26.0.8 or 25.0.15 through the in-product "Check for upgrades" feature and read the bulletin that day for CVE identifiers and affected ranges. In August, the maintenance release guidance added that "Site Servers and secondary/print servers should be updated to a patched version, not just the primary Application Server." The current notice has no per-component guidance yet; if Site Servers exist, putting them in the same patch cycle matches that precedent. Given the 24–48 hour weaponisation warning, the maintenance window belongs on the morning of 29 December.

If compromise is suspected, the order changes. PaperCut recommends **securing current server backups, completely wiping and rebuilding the Application Server, and restoring a clean backup taken before any suspicious behaviour was detected**, plus activating the organisation's incident response procedures. "Our insight into individual environments is limited, so we cannot confirm or assess the full scope of impact from a compromised server" — scope has to come from internal forensics and from rotating credentials (PaperCut administrator accounts, AD-integrated accounts, external card database credentials).

PaperCut's CEO wrote after August: "One of the biggest lessons from that incident was that the first attacker is not necessarily the biggest part of the problem," because the n-day wave followed once details went public. Announcing the date five days ahead is the same calculation. On delaying the release, PaperCut says it is not: the pre-announcement is for preparation and coordination while research and hardening continue. Unlike August, the notice came before the breach reports. The rest of the arithmetic belongs to each organisation's morning of 29 December.

## What remains unconfirmed

- No CVE identifiers, affected version ranges, technical detail, or request and file names have been published for this chain. PaperCut says they will come in the security bulletin with the release.
- The attacker's identity, the number of victim servers and the timing of intrusions are undisclosed. PaperCut says it has not been briefed on whether the August actor is responsible.
- Whether this chain touches the August components (CVE-2026-81578, CVE-2026-82078) or the 10 December CVEs is not confirmed. The structural analysis above is drawn from public primary advisories and product documentation, not from a confirmed root cause of this chain.
- The "found by Claude" framing summarises the notice. PaperCut's wording is that Anthropic's researchers became aware of problematic activity through their own detection mechanisms and then, with Claude's assistance, identified potential exploits and reproduced them in their lab.
- As of 09:00 KST on 25 December the CISA KEV catalog is still `2026.12.23` (1,867 entries) and this issue cannot be listed without a CVE. The two August CVEs were added on 31 August 2026.
- This article did not run or reproduce any exploit; it is based on the published primary notice and the August advisory and analyses.
- There is, obviously, no patch diff yet. The notice names only 26.0.8 and 25.0.15 and rules out a backport to 24 or earlier; it gives no schedule for other branches.

*Sources: [PaperCut KB — Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/) · [PaperCut KB — PaperCut NG/MF Security Bulletin (10 Dec 2026)](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/) · [PaperCut KB — URGENT Security Advisory (27 Aug 2026)](https://www.papercut.com/kb/Main/security-bulletin-27-aug-2026-urgent-security-advisory/) · [PaperCut KB — Firewall Ports used by NG & MF](https://www.papercut.com/kb/Main/FirewallPorts/) · [PaperCut KB — Important Log Files to Check](https://www.papercut.com/kb/Main/ImportantLogsToCheck/) · [PaperCut KB — How to check component version numbers](https://www.papercut.com/kb/Main/how-to-check-version-numbers/) · [PaperCut Blog — Behind the scenes, 27 August 2026](https://www.papercut.com/blog/news/behind-the-scenes-august-security-incident/) · [The Hacker News — PaperCut Warns of Active Exploitation](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html) · [BleepingComputer — PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/) · [GreyNoise — Agents Gone Wild](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf) · [Rapid7 — PaperCut NG/MF Critical Zero-Day Exploited in the Wild](https://www.rapid7.com/blog/post/etr-papercut-ng-mf-critical-zero-day-exploited-in-the-wild/) · [The Hacker News — PaperCut Attacker Uses Hundreds of AI Agents](https://thehackernews.com/2026/09/papercut-attacker-uses-hundreds-of-ai.html) · [CISA KEV Catalog 2026.12.23](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)*

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/papercut-ng-mf-ai-generated-zero-day-anthropic-claude/).*
