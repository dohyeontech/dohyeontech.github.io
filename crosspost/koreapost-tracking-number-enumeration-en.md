---
title: "The Tracking Number Was the Only Credential: Inside Korea Post's 113,855-Record Exposure"
subtitle: "A delivery-redirect page let anyone with a 13-digit parcel number read a recipient's name, address and phone — no login, no identity check, for eight days. What Korea Post has confirmed, what it has not, and why a tracking number should never be an authorization token."
canonical_url: "https://dohyeontech.github.io/posts/koreapost-tracking-number-enumeration/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_koreapost_tracking_number_en.png"
tags: [security, privacy, websecurity, incidentresponse]
source_ko: "https://dohyeontech.github.io/posts/koreapost-tracking-number-enumeration/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/koreapost-tracking-number-enumeration/).*

On 28 November 2026, Korea Post's parent body inside the Ministry of Science and ICT confirmed a data breach at the country's online postal portal. The entry point was the mobile feature that lets a recipient redirect a registered parcel: enter the 13-digit registered-mail number and choose a different delivery address. Attackers reached it from overseas IPs, without logging in, and queried the names, addresses and telephone numbers of recipients whose registered mail was in transit between 17 and 24 November.

Analysis of a single day out of those eight produced **113,855 affected customers**, corporate recipients included. The rest of the window is still being counted.

The number is not the alarming part. The combination is. A legal name, a full street address, and a phone number in use right now, tied to a parcel that is *currently in the delivery pipeline*. Registered mail in Korea carries court filings, bank and insurer notices, and government correspondence. Whoever holds that bundle does not need to spray generic smishing at a population; they can approach people who are actively waiting for a delivery, using the correct name and the correct street.

This piece covers three things: the boundary between what is confirmed and what is not, the authorization design that made the exposure trivial, and how the same week's disclosures about autonomous exploitation tooling frame what defenders should take away.

**The boundary first.** Korea Post and the police have not published a root-cause analysis, an attribution, or the tooling used. Sections 2 and 3 rest on the service's own published guidance and on press reporting for the service's behavior; where I reason about how a request was handled, I say so.

## 1. What is established

### 1.1 Timeline

| Time (KST) | Event |
| :--- | :--- |
| 2026-11-17 → 11-24 | Unauthorized queries of recipient data via the mobile delivery-redirect service |
| 2026-11-25, ~10:30 | Korea Post detects the exfiltration |
| After 11-25 | Redirect service and guest login suspended; all overseas IPs blocked from the mobile site; reported to the Personal Information Protection Commission; police investigation requested |
| 2026-11-27 evening → 11-28 | First press reports (Yonhap filed at 00:23 on 11-28) |
| 2026-11-28, 06:00 | Official announcement: 113,855 from one day's analysis |
| 2026-11-28 morning | Individual notifications to confirmed-affected customers begin by SMS and post |

Three days separate detection from disclosure. That gap presumably went into containment, log preservation and scoping, but the agency has not described what happened inside it.

### 1.2 Confirmed versus open

| Item | Status |
| :--- | :--- |
| Data exposed | **Confirmed** — name, address, phone. Sender data also believed exposed, per Korea Post |
| Intrusion window | **Confirmed** — 17–24 November (8 days) |
| Scope measured | **Confirmed** — 113,855 from one analyzed day; not the total |
| Method | **Confirmed in outline** — no login, random enumeration of 13-digit registered-mail numbers |
| Origin | **Confirmed in outline** — overseas IP addresses |
| Total scope | **Open** — seven days unanalyzed; no further figure published as of the morning of 29 November |
| Technical root cause | **Not disclosed** — request shape, verification step, and response fields are all unpublished |
| Actor and tooling | **Not disclosed** — police investigation ongoing; no confirmed link to ARTEX or any named framework |
| Secondary harm | **None reported** as of 28 November |

One piece of arithmetic is worth doing. 113,855 in 24 hours is 1.32 records per second sustained. Real traffic would cluster in business hours, so the daytime rate was likely several per second. In a service an ordinary person might use a handful of times in a lifetime, nobody noticed eight days of it.

Extrapolating the same daily rate across the full window gives a ceiling in the high hundreds of thousands. Korea Post says the unauthorized query volume varied by day, so treat that only as an order-of-magnitude bound.

### 1.3 Why this bundle matters

Redirecting a parcel requires the recipient's name, the current delivery address, the new address, and some proof that the requester is the recipient. It does not require the sender's identity. Korea Post nonetheless believes sender details were exposed too, which doubles the population affected per single query: one lookup, two unrelated people.

There is a detail specific to this service that makes impersonation unusually convincing. When the redirect crosses postal-region boundaries, the recipient **pays a 2,400 KRW fee on delivery**. "Pay the additional delivery fee" is not a pretext invented by a scammer; it is the service's actual charging rule. Attackers can build a message on top of a real policy, which is exactly what makes it hard to dismiss.

## 2. The design: knowing the number was treated as owning the parcel

### 2.1 The intended flow

From the service's published guidance:

- A registered item (ordinary registered mail or parcel) that has arrived at the delivering post office can be redirected, once, by the recipient.
- The recipient enters through a link in the delivery-notification SMS sent to their mobile phone.
- Once accepted, the request cannot be cancelled. Cross-region redirects cost 2,400 KRW on delivery.
- Excluded categories include special delivery, certified content, election mail, semi-registered mail, self-designated delivery, and certificate-bearing items.

The design intent is coherent: **the delivery SMS having reached the recipient's phone is the authentication.** Only the person waiting for the parcel receives it, and only they can open the link. The token in this system was meant to be SMS.

The problem is that a path existed which did not require receiving the message at all. Per reporting, an attacker could submit a 13-digit number and receive the recipient's personal data without logging in and without the SMS. KBS described it as: query random 13-digit registered-mail numbers, and personal data comes back.

### 2.2 A 13-digit number is not random

The registered-mail number is a logistics identifier, not a nonce. Korea Post's guidance on contract registered mail states that numbers are pre-assigned by the post office and that the system **uses serial numbers**. Public guidance on the format describes the leading digits as the accepting office code and mail class, the middle as a serial, and the final digit as a checksum for barcode-read errors.

That is a reasonable design for barcodes. It is a poor credential:

- **The space is dense.** A random 13-digit value would essentially never hit a live record. But knowing the office code and mail class narrows the day's serial range, and serials are issued consecutively.
- **Validation is free.** A trailing checksum cuts candidates by a factor of ten and rejects wrong guesses instantly. To the server, each rejection is one failed request.
- **The number becomes an identity document.** Knowing it is sufficient to see the shipment's personal data. No password, no account, no identity verification.

The flaw is not the numbering scheme. The flaw is the **authorization predicate**: "does the caller know the number?" That number is printed on receipts, sent in SMS, known to the sender, and handled by fulfilment agents. It leaks too widely to stand in for ownership.

### 2.3 Same rows, different predicates

Other screens over the same parcel data impose a stronger condition. The domestic tracking page states that lookups are available only when the name recorded at acceptance (or the portal account name) and the phone number match. It binds name and phone to the number being queried.

On the redirect path, per reporting, no such condition applied: no login, no name, no phone — one number returned personal data. **The same row in the same database was served behind two extra secrets on one screen and behind none on another.** That is the classic shape of authorization logic implemented per screen, with the loosest copy left standing. (Korea Post has not published the per-request flow, so this paragraph is a structural reading of the two documented preconditions, not a description of the code.)

### 2.4 The response carried more than the task needed

A redirect needs the recipient's name, the current address, the new address, and a verification factor. It does not need the sender's name, address and phone. Korea Post reports the sender's details were exposed as well. Data minimization is a response-shaping decision, not a policy paragraph: once authorization fails, every extra field multiplies the damage, and a single query yields two people who may not know each other.

### 2.5 The controls that were absent

Eight days of continuous enumeration implies the absence of the following:

| Control that should exist | What an eight-day run implies |
| :--- | :--- |
| Per-IP / per-session request limits | Hundreds to thousands of requests per hour from the same origin passed |
| Per-number attempt limits | No reason exists to try one parcel repeatedly, yet attempts were not stopped |
| Failure-rate detection | Checksum failures and non-existent numbers should have dwarfed normal traffic |
| Sequential-lookup detection | Consecutive serial ranges being walked |
| Monitoring for guest (unauthenticated) flows | No account exists, so account-based anomaly detection never fires |

That last row is the trap. A flow without accounts has no per-user baseline. Without separate instrumentation on volume, response codes and origin, a bulk enumeration looks like ordinary traffic.

## 3. Exploitation shape and detection signals

### 3.1 The sequence

Reduced to behavior, on the facts published so far:

```
[1] Open the mobile redirect service (guest, no login)
[2] Submit a 13-digit number → valid or not (a failure response just means next candidate)
[3] On success, read the recipient's name, address and phone
    (plus sender details the task did not require)
[4] Move through the number space and repeat — for eight days
[5] Use the data for Korea Post impersonation: address-change notices, delivery-fee demands
```

Step 4 is the actual vulnerability. Nothing was "discovered" in the exploit sense; **calling a normal feature repeatedly was enough to produce a mass extraction.** No exploit code is needed — a script and a list of proxies suffice. Step 5 is not yet observed, but it is the obvious next move given the shape of the data.

### 3.2 What a log should have shown

For operators of comparable services, the signals are ordinary. (Korea Post has not said what triggered detection on 25 November.)

| Signal | Threshold worth alerting on |
| :--- | :--- |
| Requests per IP per hour | Legitimate users make single digits per day; hundreds is an incident |
| Ratio of "not found" responses | Normal flows mostly succeed; a majority of misses is enumeration |
| Sequential lookups | One session walking incrementing serials |
| Distinct numbers per session | Ten or more in one session |
| Field access pattern | Repeated reads of sender-side fields |
| Geography / ASN | Guest traffic concentrated in one country or ASN |
| Header consistency | One user agent across thousands of requests |

Beyond these, the metric worth building is blunt: **count how many responses containing personal data left the system, per day.** This incident would have surfaced on day one.

## 4. Response, and what a restart must require

### 4.1 What Korea Post did, and what each measure is

Four measures were announced: suspend the redirect service, suspend guest login, block all overseas IPs from the mobile site, and report to the regulator while requesting a police investigation. Announced remediation includes real-time anomaly monitoring and minimizing personal data exposed per service.

Each has a different character:

- **Suspension** is a real stop. The vulnerable path is closed, so no further extraction happens this way.
- **Overseas IP blocking** is an attacker filter, not a fix. Domestic proxies, VPN exits in-country, or an acquired domestic range restore the same enumeration. That the attack came from overseas was an attacker's choice, not a structural limit.
- **Guest login suspension** narrows the service. It trades convenience for verification, which puts weight on what the design looks like when the service reopens.

Four things belong in that restart. First, bind the lookup to the phone number recorded at acceptance and answer only on a match. Second, put a one-time, expiring, parcel-bound signed token in the notification link instead of relying on the number. Third, cut the response to the fields the task needs: drop sender data entirely, mask the recipient's name. Fourth, add per-number, per-session and per-phone rate limits plus sequential-lookup detection. None of these is a feature; they are the authorization layer that was missing.

### 4.2 For recipients in Korea

Notifications started on 28 November by SMS and post. If you were expecting registered mail in that window:

1. **Do not open links in messages.** Check delivery status by going to the portal directly and entering the number. Korea Post does not ask, by SMS or phone, for an app install, an extra delivery payment, or account credentials.
2. **A correct name and address is not proof of legitimacy.** That bundle is precisely what leaked.
3. **Enable carrier-level blocks** for small-amount mobile payments and for number-spoofed messaging before anything happens.
4. **If you opened a link, switch the phone to airplane mode first** to cut remote-control traffic, keep a screenshot for the report, then scan and reset if needed. If financial details were entered, call the bank and the police (112) or the Financial Supervisory Service (1332) for an account freeze; KISA's incident center (118) handles technical advice.
5. **Scope questions: 1588-1300**, weekdays and weekends 09:00–18:00, with weekends limited to breach inquiries.

### 4.3 For anyone building tracking, booking or case-status pages

There is one question to ask when building a page that shows status and personal data off a reference number: **is knowing this number the same as being the party to this record?** If the answer is no, the number is an identifier, not an authorization factor, and something must sit on top of it — a matching phone number, an SMS possession check, or identity verification.

The second question is whether the response contains only what the task needs. Update endpoints that return sender fields out of habit are the ones that turn a broken authorization check into a two-for-one breach.

## 5. The other half of the same week: enumeration at machine speed

Return to the volume. 113,855 records a day for eight days is not hand-driven traffic. In the same week, a formal warning about tooling that automates exactly this appeared.

On 13 November 2026 the FBI published FLASH-20261113-001 on **ARTEX**, an open-source autonomous penetration-testing framework written in Go. It is multi-agent: natural-language objectives are translated into commands executed by specialized agents across reconnaissance, vulnerability discovery, exploitation, privilege escalation and exfiltration. It ships no model of its own and integrates external LLMs — Anthropic Claude, OpenAI GPT, DeepSeek, GLM, Grok and Kimi. Since at least August 2026 it has been used against financial services, government, technology, defense, semiconductor, energy, healthcare, manufacturing, telecommunications and legal organizations; some intrusions went from initial targeting to privileged access in under three hours. Among the campaigns the FLASH names are **financially motivated attacks against South Korean financial institutions that exfiltrated personal data of roughly 67,000 individuals**, and a ConnectWise Cloud Backup supply-chain compromise that resulted in attempted sign-ins to more than 2,250 downstream tenants. By early November researchers had found over 1,600 internet-exposed ARTEX consoles. The developer removed the repository in October; forks, localized variants and a commercial edition (ARTEX PRO) kept it available.

One line of the FLASH mitigation guidance maps onto this incident almost word for word:

> On partner and employee portals, alert on **sequential lookups and unusually high numbers of records accessed per session**; apply rate limits to affected endpoints; **enforce server-side authorization** for access to customer records and limit responses to fields required for the operation.

All four were missing here. Automation turns this class of defect from a latent risk into a live one: eight days and hundreds of thousands of queries is implausible for a human operator and is a configuration value for an agent.

A parallel case landed on 28 November. The US College Board confirmed that its account-registration systems and its CSS Profile financial-aid application service were accessed. Its official update attributes the activity to "sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide." A spokesperson named **ARTEX**, an open-source AI tool, as the preliminary lead, and said the actors found a vulnerability in the sign-up page for professional accounts. They initiated password resets for some users and saw basic registration data such as names and email addresses; new registrations and CSS Profile were suspended; no scale was disclosed, and the test-score and exam-content repository was not accessed. What the vulnerability was has not been published — the same gap as here: the AI attribution is public, the defect is not.

Draw the line clearly: **no link between the Korea Post incident and ARTEX has been confirmed.** Neither the postal service nor the police have named a tool. But eight days at 113,855 records a day is hard to explain without automation, and Korean financial institutions already appear on the target list. If the actor chose a postal portal, the target was not a hardened core system but **a peripheral service with thin authentication** — which is what these frameworks are built to find.

---

Strip the incident to one sentence: a system treated anyone holding a 13-digit number as the owner of the parcel, the number was a consecutive serial rather than a secret, and for eight days nobody counted the lookups. Breaking any one of the three would have kept 113,855 names and addresses in place. Two things remain unpublished: the total scope, and what verification the reopened service will require.
