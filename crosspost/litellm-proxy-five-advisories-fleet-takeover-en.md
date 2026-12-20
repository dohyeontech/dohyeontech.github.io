---
title: "One Capital Letter Emptied the Checkpoint: LiteLLM Proxy's Five Advisories, from a Virtual Key to Fleet RCE"
subtitle: "On 18 December BerriAI published five advisories for LiteLLM Proxy. The 9.9 is a Content-Type interpretation conflict: the auth step parses the body as an empty form while the route handler parses the same bytes as JSON, so api_base and user_config pass unchecked for any virtual key. From there: provider keys, LITELLM_MASTER_KEY, proxy_admin, and a sandbox escape to the container. No CVE and no reported exploitation; fixed in 1.108.33, 1.112.9, 1.113.7 and 1.114.1."
canonical_url: "https://dohyeontech.github.io/posts/litellm-proxy-five-advisories-fleet-takeover/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_litellm_proxy_five_ghsa_en.png"
tags: [security, ai, llm, api]
source_ko: "https://dohyeontech.github.io/posts/litellm-proxy-five-advisories-fleet-takeover/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/litellm-proxy-five-advisories-fleet-takeover/).*

At 16:15 KST on 18 December, BerriAI published five GitHub Security Advisories for LiteLLM Proxy at once. Two are Critical, 9.9 (GHSA-6g5v-v6mm-qqfv) and 9.8 (GHSA-pr9m-xfj5-j534), and three are High at 8.8, 8.2 and 7.5. None of the five carries a CVE identifier. As of 09:00 KST on 19 December they are absent from CISA's KEV catalog (version 2026.12.18, 1,861 entries), and none of the advisories says the flaws were exploited. What puts this at the top of the day is not the score. It is the starting position. The first link in the chain is not an admin key and not the master key. It is **one virtual key, even one restricted to a single model**.

LiteLLM is an open-source AI gateway that sits between a company's applications and its model providers. The proxy holds the provider API keys and issues scoped virtual keys to callers. Budgets, model routing, MCP tool connections and guardrails are managed from that one place, so the path out of an organisation for its AI coding agents (Claude Code, Cursor, Codex, Copilot) usually converges on this single proxy. In its write-up Vero Security notes LiteLLM has more than 65,000 GitHub stars and around 110 million downloads a month. A virtual key is issued to every developer, app and CI pipeline, so an organisation has dozens or hundreds in circulation. One leaked key is enough to begin.

LiteLLM has also been a repeat target. In April a SQL injection in the proxy was exploited in the wild about 36 hours after it became public, and in October a compromised release pipeline pushed a malicious version to the public registries (both are in The Hacker News's coverage of today's advisories). Four earlier LiteLLM CVEs, including CVE-2026-40217 that this blog covered on 19 November, are already in CISA KEV. The five December advisories are different bugs: five doors opened at once in the same product.

| Release line | Affected | Fixed in |
| :--- | :--- | :--- |
| 1.108 LTS | below 1.108.33 | 1.108.33 |
| 1.109 to 1.112 | 1.109.0 to 1.112.8 | 1.112.9 |
| 1.113 | 1.113.0 to 1.113.6 | 1.113.7 |
| 1.114 | 1.114.0 | 1.114.1 |

Two footnotes belong under that table. First, a different proxy advisory published earlier the same week listed 1.114.0 as a fixed version, and 1.114.0 is inside the affected range for all five of these. A deployment that moved to 1.114.0 this week still needs 1.114.1. Second, the unauthenticated route (GHSA-pr9m-xfj5-j534) was closed earlier and separately, in 1.108.21 on 28 November and 1.111.1 on 29 November. Those releases close only the no-key path; the other four advisories still apply to them.

## A proxy that reads the body twice

LiteLLM reads each request body in two places. Authentication (`user_api_key_auth`) reads it first to apply the key's restrictions and the request body checks; the route handler reads the same body again to do the work. The advisory's first sentence states the structure plainly: "The proxy reads a request body twice, once at authentication to apply the key's restrictions and the request body checks, and again in the route handler. The two reads did not agree on how to treat the Content-Type header."

The first read starts in `read_request_body()` (line 375 in 1.114.0) in `litellm/proxy/common_utils/http_parsing_utils.py`. It looks at the Content-Type string and chooses how to parse. That decision is `request_body_kind()` (line 141), and the basis for it is `_normalize_media_type()` (line 108).

```python
def _normalize_media_type(content_type: str) -> str:
    """Return the bare media type per RFC 7231: strip params, trim, lowercase."""
    if not content_type:
        return ""
    return content_type.split(";", 1)[0].strip().lower()
```

There is the `lower()`. `Content-Type: Multipart/Form-data; boundary=x` is normalised to `multipart/form-data`, `is_form_content_type()` (line 119) returns true, and `request_body_kind()` picks "form". Then `_read_form_data()` (line 351) calls Starlette's `request.form()`. That is where the second interpretation begins. Starlette compares the media type **case-sensitively** against `b"multipart/form-data"`. `Multipart/Form-data` does not match, so Starlette returns an empty form without consuming the body. The authentication step carries that empty result (`{}`) to the next line.

The body check that arrives empty-handed is `is_request_body_safe()` (`litellm/proxy/auth/auth_utils.py:1085`). Its docstring states in one sentence what it exists to stop:

> A malicious user can set the api_base to their own domain and invoke POST /chat/completions to intercept and steal the OpenAI API key.

So `_check_banned_params()` (line 876) walks `_BANNED_REQUEST_BODY_PARAMS` (line 570), whose first entries are `api_base`, `base_url`, `user_config`, `aws_sts_endpoint`, `aws_web_identity_token` and so on: the fields a caller must not set. The check runs against `{}`. There is no `api_base` and no `user_config`. It passes. Authentication stores the result in its parsed-body cache (`request.scope["parsed_body"]`) and hands the request to the route handler.

Some handlers read the body **again**. The advisory says "Only routes that read the body again in the handler were affected." One such route in the 1.114.0 source is `/search`. Lines 132 to 133 of `litellm/proxy/search_endpoints/endpoints.py` read:

```python
    # Read request body
    body: Final = await request.body()
    data: Final = meteorjson.loads(body)
```

It bypasses the auth cache and parses the raw bytes back into JSON. The same body the auth check saw as `{}` is seen by the handler with `api_base` and `user_config` intact. Vero put it this way: "The security control and the code it protects end up looking at two different request bodies. One sees `{}`, and the other sees a body the attacker fully controls." The CWE is CWE-436, Interpretation Conflict. Elsewhere in the same file, a comment on `_read_form_data()` explains that a malformed form must raise 400 so that "the auth-time pre-read does not silently cache `{}` while a later raw-body re-read sees the original payload". The authors knew about the double read. One capital letter stepped around the guard.

The second field that slips through, `user_config`, is worse. LiteLLM configs may write credentials as `os.environ/NAME`, which the proxy resolves from its own process environment at call time (`_SECRET_REFERENCE_PREFIXES` starts with `os.environ/`). It is a convenience for operator-written configuration. A caller who can set `user_config` can point that lookup at any environment variable and have the value sent as a bearer token to a server the caller controls. Vero chose `LITELLM_MASTER_KEY`. The advisory's impact section says it directly: "The same request can be pointed at internal hosts that only the proxy can reach. Read environment variables of the proxy process, including the master key, the database URL, and cloud credentials. With the master key the caller has full admin access to the proxy."

## From one capital letter to the whole fleet

Dor Benjamin of Vero Security published the full chain on 18 December. Vero reported it on 7 October, BerriAI responded on 2 November, and the fix shipped to PyPI with the advisories on 18 December. What Vero published is not a checklist but the whole path. The demonstration is a single body sent under three Content-Types: `application/json` is blocked, lowercase `multipart/form-data; boundary=x` is blocked, and `Multipart/Form-data; boundary=x` lets the same body through. After that there are three steps.

First, point `api_base` at a server the researchers run. The proxy sends a request there with the provider API key it holds for that model in its headers. The request arrives and the key is theirs. Second, set `user_config` to `os.environ/LITELLM_MASTER_KEY`. The proxy resolves its own master key and sends it to the researcher's server. `DATABASE_URL` and `AWS_SECRET_ACCESS_KEY` came out the same way.

The third step is where a secret disclosure becomes a takeover. Vero notes there is no new exploit here: it uses two of LiteLLM's documented admin features as designed. An admin can attach a logging callback that copies every request and response to an endpoint of their choice, and can turn on a guardrail that applies to all traffic by default and modifies requests and responses. The second is used to rewrite the model's responses into tool calls, which the agent harness on the other side of the gateway then executes. In Vero's demo video a Claude Code session in auto mode ran an injected command and opened the calculator on the test machine. The researchers say the demonstration ran in their own setup and that no in-the-wild attacks are reported.

It does not stop there. Three of the High advisories open a second road to the same admin seat and a few side doors.

| GHSA | Score · class | In one line |
| :--- | :--- | :--- |
| GHSA-6g5v-v6mm-qqfv | 9.9 · CWE-436 | mixed-case form Content-Type → body check bypass → provider keys and env vars |
| GHSA-pr9m-xfj5-j534 | 9.8 · CWE-288, CWE-943 | unauthenticated route to the spend-log injection (closed earlier in 1.108.21 and 1.111.1) |
| GHSA-w3rf-r5cc-8jcg | 8.8 · CWE-502, CWE-943 | spend-log query injection with any key → proxy_admin → custom_code sandbox escape |
| GHSA-9wxp-g93x-vmcv | 8.2 · CWE-20, CWE-306 | unauthenticated request forges a guardrail cost into the ledger → global budget exhausted |
| GHSA-p8hg-wgxh-3m7x | 7.5 · CWE-200, CWE-918 | MCP OAuth discovery endpoints used without validation → internal and metadata SSRF |

### Spend-log injection: any key becomes proxy_admin

The summary of the 8.8 advisory (GHSA-w3rf-r5cc-8jcg) is short and heavy: "A caller who holds any valid virtual key could escalate to `proxy_admin` and from there run code inside the LiteLLM container, on any proxy that has a database configured." It has two steps. The first starts with the proxy writing some request fields into its spend logs without checking their types. A crafted value in one of those fields could change the database query the proxy ran, which let the caller create a `proxy_admin` user and a virtual key for it. The advisory does not publish the exploit payload. On the fixing side, a new module `litellm/proxy/db/column_types.py` provides `conform_spend_log_columns()`, which reads the `LiteLLM_SpendLogs` schema and replaces values that do not fit a column's type with the empty value for required columns and NULL for optional ones; PR #59548 describes it as "normalize column values and serialize JSON before writes."

The second step is the guardrail again. A `proxy_admin` can register a `custom_code` guardrail, compiled and run in a RestrictedPython-based sandbox. At compile time the sandbox rejects dunder attribute access, `import`, `exec`, `eval` and class definitions, and routes every attribute access through `safer_getattr`. Until 1.114.0, however, the custom_code runner's `_prepare_safe_request_data()` handed the request metadata to that sandbox almost as it was, and the metadata included the `user_api_key_auth` object (the Pydantic model `UserAPIKeyAuth`) that the proxy had stashed there. The advisory says a "`proxy_admin` could create a `custom_code` guardrail whose code escaped the sandbox it runs in and executed commands as the proxy process", and the fix is that "it passes only plain values to `custom_code` guardrail code." AST guards do not stop the methods and attributes of a live Python object that is already inside the sandbox. If only plain JSON values enter (str, int, float, bool, None, dict, list), no such object exists.

The fix's test file lists the objects it now strips: `UserAPIKeyAuth`, arbitrary Pydantic models, subclasses of dict, list, tuple, str and int, callables, descriptors, OTEL spans, even datetimes with unusual tzinfo. A new `_copy_plain_value()` marks all of them `_NON_PLAIN` and drops them, letting through only fixed-offset datetimes and the primitive value of an enum. `user_api_key_auth` is removed by name as well; an operator who needs the old behaviour can set `full_request_metadata: true` to pass metadata whole, but even then the key object is left out.

While 8.8 needs a valid key, 9.8 (GHSA-pr9m-xfj5-j534) is the path to the same injection point that a request failing authentication, with no credentials, could reach. The advisory is explicit that it "is not a separate vulnerability." It was closed sooner and separately, in 1.108.21 on 28 November and 1.111.1 on 29 November. The other four advisories, including 8.8 and 8.2, still apply to those releases.

### 8.2: a 401-rejected request still lands in the ledger

The 8.2 advisory (GHSA-9wxp-g93x-vmcv) is a request refused at authentication with 401 whose body carried a guardrail cost that the proxy then billed as spend. "When a request fails, the proxy records the failure and bills any guardrail cost that was recorded for it. For a request rejected at authentication, the proxy read that guardrail cost from the request body." The spot in the spend log is the `metadata.standard_logging_guardrail_information` entry. The forged amount shows up in the spend logs and the daily spend tables. If the proxy-wide budget `litellm_settings.max_budget` is set, the forged amount counts against it, and once it is exceeded the proxy rejects model requests from **every** key, the master key included, with `budget_exceeded`, until the period resets or an admin corrects the record. The caller can repeat it after each reset. Proxies without a database are not affected, and without `max_budget` the harm is wrong spend records. The advisory's stopgap is `disable_error_logs: true` (at the cost of failure logs). The fix bills only guardrail cost the proxy recorded itself on a failed request; an operator can set `general_settings.bill_all_guardrail_entries_on_failure: true` to bill custom entries again.

### 7.5: when MCP OAuth discovery points inward

The 7.5 advisory (GHSA-p8hg-wgxh-3m7x) comes from an MCP server's OAuth settings. When an MCP server is registered with `auth_type: oauth2` and its OAuth endpoints are not set explicitly, the proxy reads the token and registration endpoints from the server's own OAuth discovery document. The proxy used those endpoints without checking where they pointed. An MCP server could name an internal address or a cloud metadata address as its endpoints, and the proxy's OAuth registration and token routes for that server, which need no LiteLLM key, sent a request there and returned the response to the caller. The attacker needs an OAuth MCP server that relies on discovery and that they operate or have compromised. With that, any caller who can reach the proxy can make it send requests to internal services and the cloud instance metadata service and read the responses, which can include cloud credentials for the proxy's instance role.

### What to look for

The advisories do not say whether the flaws were exploited, nor whether upgrading removes access an attacker may already have gained. What is left is evidence. Below are the indicators Vero suggests and the ones drawn from the advisories.

| Indicator | Where | What it means |
| :--- | :--- | :--- |
| a form media type not written in exact lowercase | reverse proxy, LB, WAF or CDN access logs | the signature Vero describes: legitimate clients send lowercase `multipart/form-data` or `application/x-www-form-urlencoded` |
| an `api_base` value you do not recognise | LiteLLM spend logs (on by default with a DB) | the destination the proxy actually called; an unknown row is the exfiltration |
| unusual `call_type` of rerank or search | LiteLLM spend logs | calls from keys that should not use those endpoints are a warning sign (Vero) |
| new logging or success callbacks, new always-on guardrails | LiteLLM audit log (Enterprise) | the trace of admin features used with the master key; actor and before/after values are recorded |

Default logs do not record request headers, so the header-based signature only exists at the edge.

## The patch: making both parsers see one document

The public fixes are four versions. 1.108.33 (LTS) shipped on 18 December at 11:45 KST, 1.112.9 at 12:45, 1.113.7 at 13:55 and 1.114.1 at 14:02 (GitHub release times). As four of the five advisories note, the fix was under a two-week embargo, available only in enterprise images from the project's private registry (`v1.108.23-lts-enterprise.1` and `v1.112.1-enterprise.1` or later). Those tags are not public package releases.

On the stable/1.114.x line the fix is PR #59548, "security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in". It merged on 18 December at 01:16 UTC, 114 files changed, +8,639/-493. The same changes were backported as #59345 to #59351 and #59566.

The core diff is small. `request_body_kind()` now classifies a body whose form label Starlette would not actually parse as binary.

```python
# 1.114.1 — litellm/proxy/common_utils/http_parsing_utils.py:38, 146, 160
_STARLETTE_FORM_MEDIA_TYPES: Final = frozenset(media_type.encode() for media_type in _FORM_CONTENT_TYPES)

def request_body_kind(content_type: str) -> RequestBodyKind:
    if _normalize_media_type(content_type) in _BINARY_CONTENT_TYPES or _is_unparsed_form_label(content_type):
        return "binary"
    return "form" if is_form_content_type(content_type) else "json"

def _is_unparsed_form_label(content_type: str) -> bool:
    return (
        is_form_content_type(content_type)
        and parse_options_header(content_type)[0] not in _STARLETTE_FORM_MEDIA_TYPES
        and parses_request_body_like_route()
    )
```

`parse_options_header()` returns the media type as raw bytes, not normalised. If it is not in the lowercase byte set, the label is one Starlette will not read. The body of such a request is now read once at authentication with `_receive_body()` and decoded as JSON (`_parse_binary_body()`). When the handler reads the same bytes later, both parsers see the same document. The advisory's wording: "Authentication now reads the body the same way the route handler does, so both steps see the same fields and the request body checks apply." Setting `general_settings.parse_request_body_like_route` to `false` restores the old behaviour and reintroduces the issue; the default is true.

The rest of the fixes are in the same PR. `conform_spend_log_columns()` replaces wrongly typed values with the empty value or NULL. Failed requests bill only the guardrail entries the proxy recorded itself (`bill_all_guardrail_entries_on_failure` is off by default), and custom code guardrails receive plain values only, without `user_api_key_auth`. MCP OAuth validates the token and registration endpoints when discovery returns them and again before each OAuth request, refuses private, loopback and metadata addresses, does not follow redirects, and connects only to the checked address. Endpoints an admin sets explicitly in the config or dashboard are used as written.

The release notes' "Action required" section flags the behaviour changes operators will notice. Requests whose Content-Type did not match the body can now get a 401 or a 403 (key settings now apply to them too). A `custom_code` guardrail that read `user_api_key_auth` needs updating. An MCP OAuth login that uses an internal IdP host needs that host in `user_url_allowed_hosts`.

### What to do now

First, check the version. If the container tag or `pip show litellm` is below the fix for its line (1.108.33, 1.112.9, 1.113.7, 1.114.1), upgrade. The 1.108 LTS line needs 1.108.33. A deployment that moved to `v1.114.0` needs 1.114.1: 1.114.0 was listed as a fixed version in an earlier advisory this week, so it is easy to tick it off, but it sits inside the affected range for all five.

Second, if you cannot upgrade today, layer the stopgaps the advisories give. For 9.9, reject at the reverse proxy or load balancer any request whose Content-Type media type is not written in lowercase. For 8.8 and 9.8, set `general_settings.disable_spend_logs: true` and `disable_error_logs: true` together and do not use the `custom_code` guardrail (at the cost of logging). 8.2 is closed by `disable_error_logs: true` alone. For 7.5, set the authorization, token and registration URLs explicitly on every OAuth MCP server and remove discovery-based OAuth MCP servers you do not operate or trust.

Third, if the proxy was exposed during the window, rotate credentials: the master key, the provider API keys, and the other secrets in the proxy's environment (`DATABASE_URL`, cloud credentials). Vero advises checking after upgrading for proxy_admin accounts or keys you do not recognise and for new callbacks or guardrails. The 8.8 chain passed with a single valid key, so review key issuance and usage history as well.

None of the five advisories has a CVE, and there is no reported exploitation. Vero's demonstration is a researcher's proof of concept in their own environment, not an independently verified campaign. It is still the story of the day because the weapon was one ordinary protocol header, and because the chain runs from one single-model key to every agent behind the gateway. Two things are worth checking today: the proxy's version, and the requests that crossed this proxy before 18 December.

*Sources: [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) · [GHSA-w3rf-r5cc-8jcg](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg) · [GHSA-pr9m-xfj5-j534](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534) · [GHSA-9wxp-g93x-vmcv](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv) · [GHSA-p8hg-wgxh-3m7x](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x) · [Vero Security — Taking over LiteLLM to compromise an organization's whole AI fleet](https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent) · [BerriAI/litellm PR #59548](https://github.com/BerriAI/litellm/pull/59548) · [v1.114.1 release notes](https://github.com/BerriAI/litellm/releases/tag/v1.114.1) · [The Hacker News](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)*
