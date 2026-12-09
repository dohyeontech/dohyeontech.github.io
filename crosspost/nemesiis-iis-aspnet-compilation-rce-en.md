---
title: "One Request Was Compiled as Code: NemesIIS Turns a URL Path Into ASP.NET Source"
subtitle: "CVE-2026-142748 needs no account, no user interaction and no custom application — only stock IIS with classic ASP.NET enabled. The flaw sits where IIS hands a request path to the ASP.NET runtime compiler, and the vendor's own Azure WAF regex, published the same day, shows exactly what the escape looks like."
canonical_url: "https://dohyeontech.github.io/posts/nemesiis-iis-aspnet-compilation-rce/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_nemesiis_en.png"
tags: [security, ai, microsoft, vulnerability]
source_ko: "https://dohyeontech.github.io/posts/nemesiis-iis-aspnet-compilation-rce/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/nemesiis-iis-aspnet-compilation-rce/).*

Microsoft's December 2026 Patch Tuesday carried more than 1,300 CVEs. Buried in that pile, `CVE-2026-142748` has a title that reads like filler: ".NET Framework Remote Code Execution Vulnerability." What makes it worth an afternoon is the conditions column. The problem is not one application but the platform. Not a hardened configuration but the default one. No credentials, no user interaction. One request.

Adam Kues of Searchlight Cyber found it during a month-long review of Microsoft IIS, assisted by OpenAI's cyber-capable Daybreak models. The vulnerability is named NemesIIS. It was reported to Microsoft jointly with OpenAI on 2 December 2026 and patched on 8 December. Six days from discovery to a fix is the most interesting number in the whole story.

| Item | Value |
| :--- | :--- |
| CVE | `CVE-2026-142748` — CWE-94, improper control of code generation |
| Classification | Microsoft .NET Framework, Impact RCE, Severity Critical |
| CVSS 3.1 | 9.8 base / 8.5 temporal — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Disclosure status | Published 2026-12-08 · Exploited: No · Publicly disclosed: No · Assessment: Exploitation More Likely |
| Scope | IIS with classic ASP.NET (`System.Web` on .NET Framework). .NET 5+ and ASP.NET Core are not affected |
| Fix | .NET Framework security updates of 2026-12-08 (13 KBs across platforms and versions); restart required |
| Workaround | None from the vendor. Azure WAF, Akamai and Cloudflare rules are interim blocking only |

Breadth claims are usually marketing, but here the affected product list argues on its own. Everything that matters runs classic ASP.NET on IIS: Exchange Server's Outlook on the web, SharePoint, WSUS, RD Web Access, Citrix StoreFront. OpenAI states that on the Exchange server it tested, an attacker could run code without signing in, while the same chain against SharePoint required an account with permission to add or edit site content. One flaw, different preconditions per product — which for an administrator becomes a question of ordering: which server gets the patch first.

## An old structure, seen for the first time

Two things are worth getting straight before the mechanics.

This is not a memory-safety bug. No double free, no reference-count overflow, no race window. Searchlight's sentence is precise: "entirely logic-based and does not rely on memory corruption and can be exploited with a single HTTP request." Memory corruption pays a tax to ASLR, DEP, CFG and heap luck. A logic bug succeeds deterministically once its conditions are met. There is no unlucky day for this exploit.

Second, the flaw is not new code. IIS receives a request URL, hands it to ASP.NET as a virtual path, and ASP.NET writes that path into generated source code as a string. That write is where data fails to stay data. CWE-94 is the correct category for exactly this reason.

```text
client request
   │  GET /<attacker-controlled path>
   ▼
IIS (URL normalisation · legacy %uXXXX decoding · ASP.NET routing/module)
   │  vpath fixed
   ▼
System.Web compilation pipeline (BuildManager → parser → source generation)
   │  directive + vpath string written into generated source   ← the boundary
   ▼
CodeDomProvider (vbc / csc) → assembly
   │
   ▼
executed inside w3wp.exe (web application identity)
```

The third arrow is the whole vulnerability. ASP.NET compiles a requested page on demand. While generating source it emits compiler directives that map generated lines back to the original markup, and it passes the original file's path as a string argument to those directives — `#line` in generated C#, `#ExternalSource("file", line)` in generated VB. The border between that string argument and actual code is the compiler's grammar, and keeping the path on the safe side of that border is the job of whoever assembles the string.

Microsoft describes the failure without naming the directive: "When an affected ASP.NET application processes a request whose URL path contains specially crafted characters, such as encoded quotation marks or line separators, those characters can break out of compiler directives in the generated source code." Breaking out is the entirety of it: close the literal, terminate the directive, start writing code.

Searchlight is withholding its technical write-up, so no public source names the function that skipped a check. But the custom rule Microsoft shipped to Azure WAF customers the same day published the shape of the escape anyway. For defenders, that rule is the most useful primary artefact in this incident.

## What the published WAF regex admits

The Azure Front Door rule decodes the request URI, lowercases it, and then requires this sequence: (1) a quotation mark, (2) optional whitespace, (3) a comma, (4) one or more digits, (5) an optional numeric type suffix, (6) a closing parenthesis, (7) a line break or Unicode line separator. Each element enumerates its normal, fullwidth and legacy `%uXXXX` encodings.

| Rule element | Normal form | Variants also blocked |
| :--- | :--- | :--- |
| Quote | `"` / `\x93`·`\x94` (CP1252) | U+201C, U+201D, U+FF02, `%u0022`, `%u201c`, `%uff02` |
| Comma | `,` | U+FF0C, `%u002c`, `%uff0c` |
| Digits | `0`–`9` | U+FF10–U+FF19, `%u0030`–`%u0039` |
| Type suffix | `S`, `I`, `L` (either case) | `u` prefix, `%u0053`, `%u0069`, `%u004c` |
| Closing paren | `)` | U+FF09, `%u0029`, `%uff09` |
| Terminator | CR, LF, NUL, `\x85` | U+0085, U+2028, U+2029, `%u000d`, `%u2028` |

That is not an arbitrary combination. It is a quote closing a string, a comma starting the next argument, digits filling a line number, a type character and a parenthesis closing the directive, and a line separator opening a fresh line for statements. The rule even accepts the numeric literal suffixes a VB-family compiler understands (`S`, `I`, `L`) and normalises fullwidth characters to the same shape. Microsoft did not name the directive, so treat the mapping as a reconstruction from the rule rather than a vendor statement — but the rule was written by the vendor, which makes it closer to confirmation of form than to guesswork.

The sequence then runs like this. The attacker requests a path that ASP.NET compiles at runtime. IIS normalises it, decoding the encoded quote and line separator. ASP.NET writes that path into the directive argument of generated source. The injected characters close the literal and end the directive, so what follows the path is compiled as code. The resulting assembly executes in the worker process. Nowhere in this chain is write access to disk, an upload feature, or authentication required. "A single request" is not exaggeration.

One practical condition matters. The MSRC FAQ scopes the bug to "an affected ASP.NET application running on .NET Framework that allows runtime compilation." Applications deployed precompiled do not generate source per request and do not take this path. A default IIS website, which compiles on first request, satisfies the condition by simply existing — which is why Searchlight reproduced it on a fresh Windows install with IIS and ASP.NET enabled and the default website untouched.

## There are no indicators yet. You can build the telemetry today.

At disclosure the vulnerability had not been seen exploited, had not been publicly disclosed, and is absent from CISA's KEV catalog (checked against catalog 2026.12.07, 1,815 entries). There are therefore no known IOCs — no IPs, no domains, no hashes. Publishing an invented IOC list is the most common failure mode in weeks like this.

What can be built now is request-side telemetry, because the shape Microsoft published is itself a high-fidelity signature. There is almost no legitimate reason for an encoded quote (`%u0022`, `%u201c`, `%u201d`, `%uff02`), a fullwidth comma, or a U+2028 in a URL path.

| Source | What to look for | How to judge |
| :--- | :--- | :--- |
| IIS access logs | `%u0022`, `%u201c`, `%uff02`, `%uff0c`, `%u2028`/`%u2029` in `cs-uri-stem` | Any request whose path carries an encoded quote, fullwidth separator or line terminator |
| ASP.NET temp directory | New assemblies under `Temporary ASP.NET Files` | Assembly creation outside a deployment window, correlated to request logs |
| Process lineage | `vbc.exe` or `csc.exe` as a child of `w3wp.exe` | Compiler processes spawning outside deployment windows |
| ASP.NET runtime errors | Compilation and parser exceptions | Repeated compile failures from one source that later stop — success after probing |
| Edge WAF logs | Azure WAF custom rule, Akamai Rapid Rule `3000993` | Block-count spikes concentrated on a single source |

The lineage check carries false positives but costs nothing. ASP.NET only spins up a compiler on deployment or configuration change, so a `vbc.exe` child that does not match the change calendar is worth an investigation on its own. Assemblies in the temp directory are hash-named and unreadable in practice, but matching their creation timestamps against request logs is enough to narrow "what was compiled at that moment."

This is also why investigation is hard here. Nothing lands on disk, and there is no webshell to find. A compiled assembly can live and die inside the worker process. Request-time records matter far more than after-the-fact forensics, so an organisation with a short IIS log retention window should check that window this week.

## What the patch changes, and what it does not

Microsoft closed the issue with .NET Framework security updates. KBs split by platform and framework version, with 3.5 on a separate track, and the FAQ states a restart is required. Skipping the restart can leave files updated while the loaded runtime is not.

| Platform | Framework | KB | Fixed build |
| :--- | :--- | :--- | :--- |
| Windows Server 2025 / Win11 24H2·25H2 | 3.5 + 4.8.1 | KB5137282 | 2.0.50727.9192 / 4.8.9366.0 |
| Windows Server 2022 | 3.5 + 4.8 | KB5137287 | 2.0.50727.9192 / 4.8.4813.0 |
| Windows Server 2022 | 3.5 + 4.8.1 | KB5137284 | 2.0.50727.9192 / 4.8.9366.0 |
| Windows Server 2019 | 3.5 + 4.8 | KB5137289 | 2.0.50727.9077 / 4.8.4813.0 |
| Windows Server 2016 | 4.8 | KB5137295 | 4.8.4813.0 |
| Windows Server 2016 / 2019 | 3.5 + 4.6.2–4.7.2 | KB5134786 / KB5137290 | 2.0.50727.8990 / 4.7.4152.0 |
| Windows 10 21H2·22H2 | 3.5 + 4.8 / 4.8.1 | KB5137288 / KB5137285 | 2.0.50727.9192 / 4.8.4813.0·4.8.9366.0 |
| Windows 11 23H2 | 3.5 + 4.8.1 | KB5137286 | 2.0.50727.9192 / 4.8.9366.0 |

No diff and no function name has been published. The nature of the bug narrows the shape of the fix anyway: either the path is now safely represented as a literal before it reaches generated source, or characters that cannot appear in a directive argument are rejected. Either way, the boundary is now enforced at code generation. Had IIS's normalisation stage been the fix, Microsoft would not have needed to publish WAF rules within hours.

Two things the patch does not change are worth stating plainly. First, any other input path that still accepts fullwidth and encoded variants can repeat the same mistake at a different generation point. Second, this vulnerability never touched the authentication layer; patched or not, an OWA or SharePoint front end exposed to the internet remains a target for other reasons.

One discrepancy remains. Searchlight states the affected range as Windows Server 2012 through 2025, all current versions, but Microsoft's 21-row affected-product table lists neither Windows Server 2012 nor 2012 R2. The likely explanation is that those releases are out of support and received no update, but the verified fact is only that they are absent from the table. A host of that generation still serving IIS with classic ASP.NET should not be treated as safe because it has no KB to install; taking it off the internet is the safer reading.

## Buying time before the patch lands

Microsoft published no workaround — only edge rule sets. Azure Front Door gets a custom rule; Application Gateway gets separate rules for CRS 3.2 / DRS 2.1–2.2 and for CRS 3.1 and older. Akamai shipped Rapid Rule `3000993`, and Searchlight shared early findings so that Cloudflare and Akamai could put protections in front of customers first. The vendor states explicitly that these rules do not replace patching: they block known shapes while the defect remains inside the server.

The ordering that follows is unglamorous.

**Inventory.** Counting "servers with IIS" is not enough; count servers with classic ASP.NET. On-premises Exchange, SharePoint, WSUS, RD Web Access, AD FS and Citrix StoreFront are the usual suspects, plus in-house applications. Record which .NET Framework versions are installed and whether each application is deployed precompiled.

```powershell
# Installed .NET Framework 4.x versions on this host
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full' |
  ForEach-Object { Get-ItemProperty $_.PSPath } |
  Select-Object PSChildName, Version, Release

# Sites that have compiled something at runtime
Get-ChildItem "$env:SystemRoot\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files" -Directory -ErrorAction SilentlyContinue |
  Select-Object Name, LastWriteTime
```

**Patch and restart.** Apply the KB for the platform, restart, and include the 3.5 update wherever a 3.5 application exists. Exchange and SharePoint are closed by the operating system's .NET Framework update rather than their own installer, so an application-patch list that reads "not applicable" is a trap.

**Block at the edge.** During the gap, enable the WAF rule. Note that the Azure rule applies `UrlDecode` to `RequestUri` — a rule that inspects raw bytes without decoding will miss this attack.

**Reduce exposure structurally.** Drop publishing rules for OWA and SharePoint where internet exposure is not required, or move them behind VPN. And where possible, precompile applications so no runtime compilation happens at all. That is an engineering decision rather than vendor guidance, but it removes the precondition instead of filtering the symptom.

**Check legacy path handling.** Akamai recommends ensuring .NET Framework applications explicitly target 4.6.2 or later, which disables legacy path handling by default. Any application that re-enabled `Switch.System.IO.UseLegacyPathHandling` for compatibility is carrying a wider risky surface even after patching.

The patch-day workload does not stop with this one CVE. The same December release fixed a separate Exchange Server RCE, `CVE-2026-118158` (CVSS 9.8), again with no user interaction and no known exploitation. Exchange administrators should schedule the .NET Framework update and the Exchange update in the same window.

## What six days tells us

The most interesting part of this incident is not the vulnerability but the clock. Reported 2 December, patched 8 December. Shipping .NET Framework updates across every supported version in six days implies the fix was not the hard part. Finding the bug was — and a model helped find it.

OpenAI describes using Codex to analyse binaries for both Exchange and SharePoint, and to work out that because the two products consume the same software differently, confirming one did not establish the risk to the other. Work that used to mean installing and comparing several versions by hand was largely delegated. The same post predicts that AI will revisit decades of software and surface flaws that would otherwise have stayed hidden for years, which is a polite way of saying the defenders' window is narrowing.

For defenders the conclusion is not dramatic. List the servers that serve classic ASP.NET, install the .NET Framework updates, restart them, and in the meantime look in the logs for URL paths carrying encoded quotation marks. It is a week that tests inventory, restart discipline and log retention — not heroics. When Searchlight publishes its technical write-up, a public proof of concept will most likely arrive with it. If the servers are patched by then, the write-up is just something to read.

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/nemesiis-iis-aspnet-compilation-rce/).*
