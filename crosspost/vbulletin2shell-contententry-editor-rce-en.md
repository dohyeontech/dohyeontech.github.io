---
title: "One Guest, One POST: vBulletin2Shell Unserialized Its Way From BBCode to shell_exec"
subtitle: "A guest request to /ajax/render/contententry_editor reached unserialize() without a class allow-list, and Guzzle's own FileCookieJar → PumpStream → HandlerStack chain turned it into command execution. The output came back base64-wrapped inside a PHP 'Undefined constant' error (CVE-2026-137330)."
canonical_url: "https://dohyeontech.github.io/posts/vbulletin2shell-contententry-editor-rce/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_vbulletin2shell_en.png"
tags: [security, php, vulnerability, webdev]
source_ko: "https://dohyeontech.github.io/posts/vbulletin2shell-contententry-editor-rce/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/vbulletin2shell-contententry-editor-rce/).*

On 19 November 2026, vBulletin shipped a security patch for self-hosted 6.2.2, 6.2.3 and 6.2.4. The announcement was four sentences long: security issues had been found "in the search and private messaging APIs that could expose extraneous user information," and administrators should download the patch for their version and overwrite the files. It closed with a note that the patch might trigger false altered-file reports in the Suspect Files Diagnostic. Nowhere does it say remote code execution.

Twelve days later, researcher Duarte Santos published what that patch actually closed. The vulnerability he named `vBulletin2Shell`, `CVE-2026-137330`, needs **one POST request from a visitor who is not logged in**. No account, no session, no user interaction. One request runs one shell command, and the output comes back in the same HTTP response.

vBulletin's own marketing figure is more than 40,000 online communities. A forum database holds private messages, registration email addresses and password hashes, and this bug runs as the web server user, which can read the configuration file that holds the database credentials.

| Item | Status |
| :--- | :--- |
| Affected | **Confirmed** — self-hosted vBulletin 6.2.2 / 6.2.3 / 6.2.4, below Patch Level 1 on each branch. vBulletin Cloud is patched automatically |
| Class | **Confirmed** — PHP object injection (CWE-502) in BBCode attachment settings passed to `unserialize()` |
| Severity | **Confirmed** — VulnCheck CVSS 3.1 9.8, CVSS 4.0 9.3. CISA SSVC: `exploitation: poc`, `automatable: yes`, `technicalImpact: total` |
| Public exploit | **Confirmed** — full request, serialized payload and response decoding published 1 December |
| Exploitation in the wild | **Not observed** — no reporting of attacks as of 7 December |
| CISA KEV | **Not listed** — absent from the 1,814-entry catalogue dated 4 December; the only vBulletin entries are 2019 and 2020 CVEs. VulnCheck KEV does include it |
| NVD analysis | **None** — the NVD record is `Deferred`; the scores shown are VulnCheck's |
| Fix | **Confirmed** — 6.2.2 PL1, 6.2.3 PL1, 6.2.4 PL1 (19 November 2026) |

The `Deferred` status is an operational problem of its own. If a vulnerability management programme ranks by NVD state, this CVE can sit in "awaiting analysis" indefinitely while a working one-request exploit is public. VulnCheck put it in its own KEV, and the CISA Coordinator's SSVC assessment marked exploitation as `poc` and automatable as `yes`.

## Four gates, one request

The attack surface is not an admin panel or a login form. It is the normal ability of a guest to have a template rendered.

```text
#1  POST /ajax/render/contententry_editor
    guest with no session, POST fields become template variables
#2  bbcode::parseWysiwyg()
    [ATTACH=CONFIG]n1[/ATTACH] → look up attachment 1's settings
#3  unserialize($settings)
    includes/vb5/template/bbcode.php — no class restriction
#4  FileCookieJar::__destruct()
    → PumpStream::__toString()
    → HandlerStack::resolve()
#5  shell_exec("id")  — as the web server user
```

Gate #1 is open by design. `contententry_editor` renders the post editor server-side, and guests can receive that screen; the POST fields flow into the template as variables. Gate #2 is where the design gets dangerous: the template hands `conversation[rawtext]` and `conversation[attachments]` to the BBCode parser, and an `[ATTACH=CONFIG]` tag makes the parser read the settings of a referenced attachment.

Gate #3 passes those settings into `unserialize()` in `includes/vb5/template/bbcode.php`, with no class restriction. PHP's default for `unserialize()` is "all classes allowed", so any class name in the serialized string that is reachable through the autoloader is instantiated. Once attacker-controlled input creates objects, the destructors and magic methods of those objects belong to the attacker. That is CWE-502 in its ordinary form.

```bash
curl -s https://forum.example.com/ajax/render/contententry_editor \
  -H 'X-Requested-With: XMLHttpRequest' \
  --data 'editPost=1' \
  --data-urlencode 'conversation[rawtext]=[ATTACH=CONFIG]n1[/ATTACH]' \
  --data 'conversation[attachments][0][nodeid]=1' \
  --data-urlencode 'conversation[attachments][0][settings]=a:2:{i:0;O:32:"vB_Mail_Transport_PhpMailer_Smtp":0:{}i:1;O:31:"GuzzleHttp\Cookie\FileCookieJar":4:{...}}'
```

## What "no class restriction" buys an attacker

The risk is never that serialization was used. It is that anything could be constructed. PHP offers `allowed_classes` precisely to bound that, and this call did not use it. That leaves one question: does the codebase contain a chain that executes in an order the attacker wants?

vBulletin 6 did. Not in vBulletin's own classes, but in the Guzzle copy bundled with it. The payload is an array of two entries.

| Entry | Object | Role |
| :--- | :--- | :--- |
| 0 | `vB_Mail_Transport_PhpMailer_Smtp` (empty) | Triggers vBulletin's autoloader to load Guzzle |
| 1 | `GuzzleHttp\Cookie\FileCookieJar` | The real chain, starting in its destructor |
| 1-1 | `GuzzleHttp\Psr7\PumpStream` in the `filename` property | Calls a callback when converted to string |
| 1-1-1 | `GuzzleHttp\HandlerStack` as element 0 of `source` | Turns an array of function names into calls |

Entry 0 does nothing on its own. Loading its class definition is what makes the Guzzle classes in entry 1 exist, because autoloading happens at object construction time. Serialized payloads that begin with an apparently useless object exist for exactly this reason: without the ordering, the chain's classes are undefined and the whole thing fails.

## The ladder Guzzle supplied

All three chained classes live in Guzzle 7.x. Comparing against `guzzle/guzzle` 7.9 and `guzzle/psr7` 2.x as published on 7 December, the chain reads directly out of the source.

The destructor first. `FileCookieJar` tries to save to its own `filename` property when it is destroyed.

```php
// guzzle/guzzle src/Cookie/FileCookieJar.php:45
public function __destruct()
{
    $this->save($this->filename);
}

// same file :68 — filename is converted to a string here
if (false === \file_put_contents($filename, $jsonStr, \LOCK_EX)) {
```

Normally `filename` is a string path. The payload puts a `PumpStream` object there instead. PHP requires a string for the first argument of `file_put_contents()`, and an object that defines `__toString()` is converted by calling it. At that moment, a method on an object the attacker chose runs.

```php
// guzzle/psr7 src/PumpStream.php:54
public function __toString(): string
{
    try {
        return Utils::copyToString($this);
    } catch (\Throwable $e) { ... }

// same file :126, :164 — read() calls pump(), pump calls source
public function read($length): string { ... $this->pump($remaining); ... }

private function pump(int $length): void
{
    if ($this->source !== null) {
        do {
            $data = ($this->source)($length);
```

`source` only has to be callable. The payload sets it to `[HandlerStack object, "resolve"]` — a valid PHP callable array — so `($this->source)($length)` invokes `HandlerStack::resolve()`.

The last step builds an arbitrary function pipeline.

```php
// guzzle/guzzle src/HandlerStack.php:202
public function resolve(): callable
{
    if ($this->cached === null) {
        if (($prev = $this->handler) === null) {
            throw new \LogicException('No handler has been specified');
        }

        foreach (\array_reverse($this->stack) as $fn) {
            $prev = $fn[0]($prev);
        }
        $this->cached = $prev;
```

Here `handler` is `"id"` and `stack` is `[["constant"], ["base64_encode"], ["shell_exec"]]`. Because of `array_reverse()`, the actual evaluation order is:

```text
shell_exec("id")                 → "uid=33(www-data) gid=33(www-data) ..."
base64_encode(output)            → "dWlkPTMzKHd3dy1kYXRhKSA..."
constant("dWlkPTMzKHd3dy1kYXRhKSA...")
```

The final `constant()` throws "no such constant". PHP's `Undefined constant` error message, however, **contains the name it was looking for**. So the command output leaves the process base64-encoded inside an error string, which vBulletin serializes into a JSON error response. The attacker decodes it.

```json
{"errors":[["unexpected_error","Undefined constant \"dWlkPTMzKHd3dy1kYXRhKSBnaWQ9MzMod3d3LWRhdGEpIGdyb3Vwcz0zMyh3d3ctZGF0YSkK\""]]}
```

```bash
$ echo dWlkPTMzKHd3dy1kYXRhKSBnaWQ9MzMod3d3LWRhdGEpIGdyb3Vwcz0zMyh3d3ctZGF0YSkK | base64 -d
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

The base64 wrapping is mechanical, not cosmetic. Shell output contains spaces and newlines and cannot be a constant name as-is; base64 reduces it to alphanumerics plus `+`, `/` and `=`, which survives the error-message channel. The result is not a blind RCE but a stateless shell — one request, one response, one command. The published PoC sends a fresh request per command.

One sentence captures the shape of this bug: **the unpatched code was vBulletin's `unserialize()` call, but the gun was the bundled Guzzle.** That distinction matters for how the fix was written.

## Indicators

When this works, almost nothing remains on disk. No file is written, no process persists, and each command arrives as its own request. What remains is the web server access log and the error response body.

| Indicator | Type | Value |
| :--- | :--- | :--- |
| `POST /ajax/render/contententry_editor` | Path | Request without session cookies. Legitimate editor rendering uses the same path, so separate by user agent and rate |
| `routestring=ajax/render/contententry_editor` | Alternate route | Same route supplied as a query or body parameter |
| `[ATTACH=CONFIG]n1[/ATTACH]` + `settings=` | Body | Attachment settings reference in `conversation[rawtext]`, serialized string in `conversation[attachments][0][settings]` |
| `vB_Mail_Transport_PhpMailer_Smtp` | Payload | Autoload trigger inside the serialized string |
| `GuzzleHttp\Cookie\FileCookieJar`, `Psr7\PumpStream`, `HandlerStack` | Payload | Chain classes. They do not appear serialized in legitimate requests |
| `"Undefined constant \"` + base64 | Response | Shape of a successful command's JSON error response |

Start with the path. A guest POSTing to that endpoint has almost no legitimate explanation. The path alone is not enough, because ordinary users pass through it when they open the editor. If request bodies are logged, the `settings` parameter is conclusive. If they are not, response code and body-size distribution are the remaining signal: a successful execution returns HTTP 200 with an `errors` array whose body length varies with the command output, unlike a normal render failure.

Where response bodies are not logged, a temporary proxy rule matching `Undefined constant` is worth having, because that string is this vulnerability's output channel.

## What the patch actually built

The fix, as the researcher describes it, makes `unserialize()` refuse objects. With `allowed_classes` empty, an `O:` entry in the serialized string becomes `__PHP_Incomplete_Class` instead of an object, and neither destructors nor magic methods run. The first rung of the ladder disappears.

What makes that choice interesting is that Guzzle was not changed. `FileCookieJar`, `PumpStream` and `HandlerStack` are not bugs in Guzzle. They are ordinary PHP ecosystem classes, and they become a ladder for any application that hands serialized input to `unserialize()`. Fixing the input point rather than the vendored library also blocks the same classes being reused through another path.

Fixing at the input has a cost: any feature that legitimately passes objects through `unserialize()` stops working at the same time. That is probably why the vendor shipped separate patch builds for three branches instead of a single line — the code differed, so the files differed.

Two things matter for administrators.

**The version banner cannot tell you whether you are patched.** vBulletin exposes `<meta name="generator" content="vBulletin 6.2.1" />` in the page source, without the patch level. You have to confirm that the files from `members.vbulletin.com/patches.php` actually landed, by file time or checksum. The vendor's warning about false "suspect files" reports belongs here too: it tells you to ignore the altered-file warnings after applying a patch, not that a patch was applied. If the diagnostic reports nothing at all, the more likely explanation is that the patch files were never uploaded.

**One patch closed three issues.** The code execution came with two data-exposure bugs.

| CVE | Description | CVSS 3.1 |
| :--- | :--- | :--- |
| `CVE-2026-137330` | PHP object injection in BBCode attachment settings → unauthenticated RCE (vBulletin2Shell) | 9.8 |
| `CVE-2026-137328` | Broken access control lets an unauthenticated visitor read all private messages | 7.5 |
| `CVE-2026-137329` | IDOR in search results exposes other users' searches and the private messages they matched | 6.5 |

The researcher also reported six more issues privately; four remain redacted until fixed. A site on 6.2.4 PL1 is current for this batch but not finished with this line of research.

## What to do on a live forum

**Establish the version.** Check the `generator` meta tag for the 6.2.x line, then confirm the patch level by file state. Anything other than 6.2.4 PL1, 6.2.3 PL1 or 6.2.2 PL1 is vulnerable; 6.2.1 and below must move to 6.2.4 PL1. vBulletin Cloud customers have nothing to do.

**If you cannot patch now, narrow the path.** The researcher's interim mitigation is a WAF rule blocking POSTs to the route, and the important detail is that two forms must be blocked: the path itself (`/ajax/render/contententry_editor`) and the same route supplied as `routestring=ajax/render/contententry_editor` in either the query string or the body. Blocking one leaves the other open. This is a researcher recommendation, not a vendor-tested workaround, and it can affect the legitimate editor.

**Treat compromise as a separate question.** Nothing is written to disk, so evidence lives in logs and credentials. Because the command runs as the web server user, everything that user can read is in scope — including the forum configuration file and the database credentials inside it. If that file was readable, rotate the database account and the administrator credentials, and assume the user table (private messages, emails, password hashes) is exposed. `CVE-2026-137328` is a reminder that "no code execution" and "no data left" are different findings.

**Check log retention.** The public PoC appeared on 1 December; the patch appeared on 19 November. A forum that deferred patching stayed vulnerable on the internet through that window, and since 1 December anyone can copy the request. With 30-day access-log retention, that window is already rotating out. Securing what remains is the first step.

The lesson worth keeping is about the patch note. "Security issues in the search and private messaging APIs that could expose extraneous user information" is not false. It simply does not mention that the same patch closed unauthenticated code execution. Reading patch notes to rank risk is not enough; the better source is the list of files a patch changes. This time, one of those files was the BBCode parser, and the line that mattered inside it was `unserialize()`.

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/vbulletin2shell-contententry-editor-rce/).*
