---
title: "The Door Was Locked. The Counter Was Open: Korea's December Leak Wave and the Missing Object Check"
subtitle: "Lotte ON (7.14M), Pulmuone (570K) and Samsung Securities (13,895, including account PINs) were disclosed within four days of each other. The wording in each notice differs; the failure does not. Authentication passed. Nothing checked whether the caller was allowed to read the object it asked for."
canonical_url: "https://dohyeontech.github.io/posts/korea-december-787m-leak-read-authorization/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_korea_december_leak_en.png"
tags: [security, api, privacy, webdev]
source_ko: "https://dohyeontech.github.io/posts/korea-december-787m-leak-read-authorization/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/korea-december-787m-leak-read-authorization/).*

On the morning of 13 December 2026, Samsung Securities confirmed that account passwords had left the company. Every customer whose password was exposed — fewer than 100 — was called individually and told to change it. The entry point was the broker's customer-voice (VOC) board: an unauthorised party reached the board on 21 November and took **a subset of the files customers had attached**. The victim count is 13,895, staff included, and the exposed fields include names, phone numbers and account numbers alongside HTS IDs, resident registration numbers, passport numbers, trade history, balances — and account passwords.

The same week added more numbers. Pulmuone disclosed 570,000 customers from its Shop Pulmuone mall on 12 December, 69% of them dormant accounts, plus 5,800 building entrance codes stored in delivery instructions. Lotte ON disclosed 7.14 million on 10 December — 3.36 million with only a CI (Korea's online identity linkage value) and 3.78 million with fuller profiles. Adding LF Mall (153,376) and 11st (7,485), four disclosures in December sum to roughly 7.87 million people.

The regulator's own figures move in the same direction. Korea's Personal Information Protection Commission (PIPC) counted 1,019 breach notifications from January to October 2026, 2.3 times the 447 filed in all of 2025, with monthly filings rising from 112 in August to 175 in September and 233 in October. The government will publish a reorganisation on 16 December that expands the PIPC's breach-investigation headcount from 37 to 53, a 43% increase. Investigations are losing the race to incidents.

This is not a list of breaches. It is about a single place where all of these notices stop, what that place looks like in code, and why the security stack that each company paid for does not look there.

## What left is less interesting than what cannot be reset

| Service | Access / disclosure | People | Notable fields |
| :--- | :--- | :--- | :--- |
| Lotte ON | 5 Dec 10:00, noticed 7 Dec, disclosed 10 Dec | 7.14M (3.36M CI only) | CI, name, mobile, delivery address, **building entrance code**, refund account, customs ID, order history |
| Pulmuone | 9 Dec 20:32, disclosed 12 Dec | 570K (69% dormant) | ID, hashed password, name, phone, address, **5,800 building entrance codes** |
| Coway | disclosed 10 Dec | 78,000 | name, phone, address, order and rental data; card issuer and expiry for ~900 |
| 11st | 3 Dec access, disclosed 5 Dec | 7,485 | mostly sellers; 61 customer name/phone records |
| CU (BGF Retail) | disclosed 11 Dec | 497 | name, mobile, email |
| Samsung Securities | 21 Nov VOC access, reported 13 Dec | 13,895 | account number, **account password (<100)**, HTS ID, RRN, passport number, balance |

The property that matters is not the size. Passwords can be rotated. A building entrance code has to be changed by every household in the building. A resident registration number and a passport number cannot be changed at all. A CI exists so that the same person can be recognised across services; reissuing it severs the user from their existing accounts. A refund account carries a name and a bank account number, which is raw material for voice phishing. Yet the remediation line in almost every notice is the same: change your password, do not click unknown links.

Samsung Securities also resets a baseline the financial regulator had set. On 5 November the Financial Services Commission said that 37 financial companies had lost 473,000 records but that "information that could enable fraudulent payment, such as account passwords, was not leaked." A month later, account passwords were leaked. Korean rules require account passwords to be stored encrypted and to be unreadable even internally, precisely because a value that can be read can be taken. A file a customer uploads while asking for help sits outside that rule.

The company has not said where each field came from. If the exposure came through VOC attachments, then an account password was written into an attachment. That is common enough in practice — ID copies, trade screenshots and account paperwork arrive with a PIN noted in the memo. It is an inference, not a confirmed fact, and I flag it as such.

## Authentication passed; authorization was never asked

Put the wording of this month's notices side by side and the same seam appears.

| Company's wording | What it points at |
| :--- | :--- |
| Lotte ON: "illegal login via abnormal system calls" | the calls after a successful login |
| Pulmuone: "unauthorised lookup of personal information" | the read itself was the incident |
| Coway: "authentication flaw used to impersonate a coordinator's normal lookup" | role forgery, normal-looking read |
| Gmarket / SSG.com: "unauthorised access via an external service API flaw" | API authentication and authorization |
| Samsung Securities: "subset of VOC attachments taken" | access control on a file object |

All five describe one failure: the system established who was calling — or the request looked normal enough that it never asked — but never established whether the caller was entitled to the object it named. That is BOLA, broken object level authorization, the first entry in the OWASP API Security Top 10. Authentication answers "who are you". Authorization answers "may you read this object". The second question has to be asked again for every controller, every object and every field, and it is the question that gets skipped when features ship faster than reviews.

```java
// The session is checked. The object is not.
@GetMapping("/api/v1/orders")
public List<OrderSummary> orders(@RequestParam("memberNo") long memberNo) {
    return orderRepository.findByMemberNo(memberNo);   // memberNo came from the request
}
```

Increment `memberNo` and the next person's orders come back with a 200. The access log records a normal read by a normally authenticated session. Written the other way, the question moves to the server.

```java
// The subject never comes from the request.
@GetMapping("/api/v1/me/orders")
public List<OrderSummary> orders(@AuthenticationPrincipal SessionUser user) {
    return orderRepository.findByMemberNo(user.memberNo());
}
```

No scanner flags the difference between those two methods; a design review does. And the first shape keeps coming back, because the help desk needs "look up by member number", operations needs "search by order number", and partner APIs need "verify member by phone number". A large share of convenience features are proxy reads, and proxy reads rest on the assumption that the caller is not the data owner.

Coway shows what happens when that assumption is not enforced. On the mobile ordering service used by sales staff, the attacker impersonated "a coordinator's normal lookup" and collected a customer list. If the role (coordinator) was decided from a request value or from a marker in the app rather than from the server-side session, changing the marker grants the proxy-read privilege. Order numbers are sequential, and the response carries name, address and monthly rental fee. That is how 78,000 records accumulate.

Samsung Securities' VOC board is the same failure with a different shape. Attachment access control depends on whether "may view this post" and "may download this file" are separate decisions. If the file path is predictable, or the download endpoint takes an attachment ID and never checks the relationship to the post's author, the board becomes a file server — and a support channel is a dangerous store, because users upload sensitive documents voluntarily and the business keeps them for handling.

## Where the security stack was looking

Lotte ON listed the controls it operated: IPS, network separation, database encryption, ransomware blocking, app tamper protection, APT detection. Those controls exist, and most large Korean retailers have the same set. 7.14 million records still left. Each control aims at a different threat from the one that arrived.

| Control | Threat it targets | The gap this time |
| :--- | :--- | :--- |
| IPS / WAF | known attack patterns, malformed requests | well-formed reads, no signature to match |
| Network separation | direct internet-to-database access | web tier to database reads are allowed by design |
| DB encryption | disk and backup theft, insider reads | the app decrypts and returns plaintext in the response |
| APT detection | malware, beacons, lateral movement | HTTP 200s indistinguishable from a browser |
| Ransomware blocking | file encryption | exfiltration is not encryption |
| App tamper protection | modified clients, some automation | direct calls to the web API |

The point is not that the controls were wrong. It is that they do not overlap. Network separation exists so the web tier can read the database; closing that path stops the service. Database encryption protects media and backups, and does not prevent an authorised application from decrypting a value to show it. If the attacker aimed at exactly that path, all three controls held their own ground while the data walked out between them.

"Encrypted" carries weight that depends on the algorithm. Jeonghee Cheon, a professor at Seoul National University, told reporters that companies describe one-way hashing as encryption while "depending on the data type, the original value can be recovered in under a second," and that how the data was encrypted should be disclosed. A resident registration number has a narrow entropy budget — birth date in front, gender and region codes behind. A four-to-six-digit account PIN is narrower. Ciphertext leaving the building is not the same as safety.

The figure of 5,800 building entrance codes says the same thing. Of 570,000 affected Pulmuone customers, 5,800 had typed that code into a delivery message. The value lives on the delivery profile record, so it travels on every path that reads an order. Masking it on the screen while returning it in the API response is not masking.

## The arithmetic of 7.14 million

Lotte ON's access began at 10:00 on 5 December and was discovered on the 7th: at most 48 hours for 7.14 million records. The request count was never published, but the number of requests depends entirely on how many rows a response returns.

| Rows per response | Requests needed | Average rps over 48h |
| :--- | :--- | :--- |
| 1 | 7,140,000 | 41.3 |
| 100 | 71,400 | 0.41 |
| 1,000 | 7,140 | 0.04 |

Firewalls and WAFs measure requests per second. The bottom two rows do not cross any threshold. 0.4 requests per second is indistinguishable from a person clicking through pages, and the cookie on the session belongs to one logged-in customer. Detecting authenticated bulk reads means measuring how many objects a single request touches, not how many requests arrive.

```sql
-- How many distinct members did one session read?
SELECT session_id,
       actor_id,
       COUNT(DISTINCT member_no) AS members,
       COUNT(*)                  AS requests,
       MIN(ts) AS first_seen,
       MAX(ts) AS last_seen
FROM api_access_audit
WHERE ts >= NOW() - INTERVAL '1 day'
  AND path LIKE '/api/v1/%'
GROUP BY 1, 2
HAVING COUNT(DISTINCT member_no) > 20
ORDER BY members DESC;
```

That query only runs if the audit log records `session_id`, `actor_id` and the identifiers of the objects returned. Most web server access logs hold a path and a status code; not logging the response body is correct practice, which is why the application has to record how many rows each request returned. Log design is a detection prerequisite.

The other signals are weaker individually and hard to explain together: calls that skip the UI (list endpoints repeated with no preceding search or detail view), regular intervals, uniform response sizes, late-night traffic, sequential member numbers within one session, and several sessions originating from one address.

Speed has another answer from this month. NHN Payco lost 6.06 million records (5.7 million individuals, 360,000 merchants) from an intrusion that began at 05:25 on 29 November and exfiltrated data between 14:00 and 18:00 on 5 December. The entry point was an unpatched NVIDIA GPU driver vulnerability in NHN Cloud's Gwangju data centre; the compromise reached the hypervisor management layer and crossed a network link into the Pangyo region, where Payco's database ran. Security sources reported traces of ARTEX, a Chinese-developed autonomous AI penetration tool published on GitHub in July and made private in October, on an external IP tied to the intrusion. Korean police said the same tool was used by a group arrested in October that took 8.2 million records from about 90 domestic organisations: 30 hosts in a year with conventional tooling, then 60 hosts in 40 days after adopting it. Automation did not change the number of vulnerabilities; it changed attempts per hour.

## Closing the gap

**Take the subject from the session, never from the request.** Inventory the read endpoints that accept a member, account or order number as the subject. Resolve the subject from the session and keep parameters as object identifiers only.

```bash
# Find controllers that take the subject as a request parameter (Spring example)
grep -Rn --include='*.java' -E '@RequestParam\("(member|user|customer|account)(No|Id|Number)"\)' .
```

**Enforce object authorization in the repository.** Per-controller checks are the ones that go missing as features grow. Make read methods accept the session subject and carry the ownership predicate into SQL, and stop creating read methods without one.

```sql
SELECT o.order_no, o.ordered_at, d.recipient, d.address
FROM   orders o
JOIN   delivery_profile d ON d.id = o.delivery_id
WHERE  o.member_no = :session_member_no
  AND  o.order_no = :order_no;
```

**Make identifiers opaque and cap lists.** Sequential numbers reduce collection cost to zero. Move to ULIDs or UUIDs, cap page size and total rows, and do not expose CSV export to customer endpoints. Export is a legitimate feature and a window that turns one session into hundreds of thousands of rows.

**Control fields at serialization.** Do not serialize entities; emit a DTO allowlist. Store a building entrance code apart from the address record, encrypt it, purge it after delivery, and show it once through a separate endpoint behind re-authentication. Breaking the habit of one field travelling with the whole record comes before masking.

**Treat authenticated bulk reads as anomalous behaviour.** Run the query above near-real-time, and bundle signals: distinct objects per session, response row counts, share of night-time calls, calls without a UI path. Watch egress too — hundreds of megabytes to a destination unlike the service's normal outbound pattern is the last warning.

**Shorten retention.** 69% of Pulmuone's affected customers were dormant, and 14,000 gift recipients had delivery details on file without an account. The 2.76 million records taken from Hollys came from a temporary data file built between 2009 and February 2020 during a membership migration, not from the live database. Dormant-account segregation and purge, plus an inventory that includes production databases, backups, temporary files and analytics snapshots, is the work. CIs, refund accounts and customs IDs collected for convenience are the values that outlive their purpose.

**Split post-incident guidance by field.** A password can be changed, a building entrance code has to be changed by the household, and an RRN or passport number cannot be changed at all — the three need different responses. Samsung Securities offered each affected customer KRW 30,000, voice-phishing compensation insurance and a month of waived online equity commissions. A statement that data was encrypted should carry the algorithm with it. Against harvest-now-decrypt-later collection, ciphertext at rest buys time; it is not immunity.

## What is confirmed, and what is not

Confirmed: the timing and scale of each incident, the disclosed field lists, the companies' own descriptions of how they were breached, the controls they say they operated, and the PIPC numbers. Confirmed figures include Lotte ON's 7.14 million (3.36 million CI-only), Pulmuone's 570,000 with 5,800 entrance codes, Coway's 78,000 with about 900 financial records, and Samsung Securities' 13,895 with fewer than 100 account passwords.

Not confirmed: which endpoint was abused in any of these incidents, how many requests were made, who was behind them, or whether Samsung Securities' account passwords came from attachments. The code and the arithmetic here are a failure model that fits the published wording, not the incident's actual source.

What this month shares is the absence of a vulnerability name. There is no CVE, no product to patch, no version matrix. There are normal login records and 200 responses, and 7.87 million people between them. The question for the next audit is not whether the WAF would stop this attack. It is whether the read API returns only what belongs to the person asking.
