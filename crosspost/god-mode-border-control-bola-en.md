---
title: "God Mode at the Border: Six Immigration Back Offices Where the Browser Decided Who Was Authorized"
subtitle: "Eaton Zveare spent a year inside passport, visa and border systems in Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia and Ghana. No zero-day was used. Every break came from the same class of bug: the server trusted the role, the object ID and the permission header the client sent it."
canonical_url: "https://dohyeontech.github.io/posts/god-mode-border-control-bola/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_border_god_mode_en.png"
tags: [security, api, webdev, cybersecurity]
source_ko: "https://dohyeontech.github.io/posts/god-mode-border-control-bola/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/god-mode-border-control-bola/).*

On 10 December, at Black Hat Europe in London, Eaton Zveare presented a briefing titled "God Mode at the Border." The next morning, UK outlets reported that Downing Street had opened an urgent investigation into a potential breach of passport databases. The names attached to the story were Prince Harry and Meghan, Prince Edward, former prime ministers Boris Johnson and Tony Blair, the UK national security adviser, Emmanuel Macron, Frank-Walter Steinmeier, Narendra Modi, Queen Mary of Denmark, Crown Princess Victoria — along with Sam Altman and Bill Gates.

The interesting part is not the guest list. It is that six countries, built by six different contractors on six different stacks, all failed on one line of code discipline: **the authorization decision was made in the browser, and the server accepted it.**

Zveare's own framing is blunt. "There's no secret zero-day that was used here or anything." CWE-639, CWE-306, CWE-862, CWE-916 — textbook classes, all of them.

## What was actually reachable

| Country | System (developer) | Exposure | Records |
| :--- | :--- | :--- | :--- |
| Nigeria | International Passport Backoffice (NIS) | View, approve, deny applications across 54 embassies | 830k |
| Nigeria | Domestic Passport Backoffice | Applications, fee and refund control | 2.47M |
| Nigeria | Newworks Backoffice / Config | Visas, e-visas, visa-on-arrival, embassy control | 970k+ |
| Nigeria | BMIS (Border Management Information System) | Live traveller list, watchlist, eGates, deportations | 5M passengers |
| Ethiopia | E-Visa Admin (Ethiopian Airlines) | 1.3M applications, approve/deny, validity changes | 1.3M |
| Ghana | eCIMS (Eagle London) | Visas, status changes, super administrator | 1.51M |
| Sri Lanka | RCMS (built by IOM) | EU readmission and deportation case management | 40k |
| Zambia | ZIMS (dotGov Solutions) | Passport search by name across all arrivals | 1M+ est. |
| Fiji | ImmiHub (ITGalax) | Visa and permit applications, email logs | 26k |

Nigeria carried the most weight. The international passport back office handled applications from 54 embassies in one interface — 121k at the London embassy alone, 370k globally as of 30 January 2026, with the final published figure at 830k. The domestic back office held 2.47M applications going back to 13 November 2023. BMIS, the command centre for the country's borders, held a live entry/exit list, a 1,278-name watchlist, five million advance passenger records from airlines, 189k eGate users, 13k temporary work permits, 50k e-CERPAC applications and 1.4k ECOWAS biometric ID card applications.

That is not "a website was hacked." That is a country's border control rendered copyable.

## Six doors, one key

### Nigeria: turn the failure path into the success path

The entry point was a Bing search for "backoffice admin login." Zveare notes that Bing indexes a lot more private infrastructure than Google does. That alone is worth a paragraph for defenders: `noindex` is a reduction in exposure, not an access control.

The international passport back office was an Angular SPA behind Keycloak, with no registration. The consumer passport portal, however, did allow sign-up. So: would a consumer Keycloak token open the back office? Initially no — the token error sent the browser back to login.

So he edited the Keycloak client. The branch that threw on a failed token refresh was replaced with a success branch, which convinced the client the refresh had worked. The next gate was an "Invalid Access" page caused by role mismatch; he replaced the code that loads roles with a hardcoded array. The last gate was the Keycloak user profile lookup, which he replaced with a hardcoded object carrying the London embassy code. The back office loaded.

```javascript
// Conceptual shape of the first change: the refresh-failure branch
// now returns a success object instead of throwing, so the client
// believes the session is still valid.
if (refreshFailed) {
  return { ok: true, token: previousToken, expiresIn: 3600 };  // was: throw
}
```

The domestic back office ran essentially the same codebase. Tweak the roles and it opened, with refund handling and passport fee configuration included. Along the way: the passport producer's open registration page led straight to a production statistics dashboard, and a subdomain called "Biopulse Insight" served immigration dashboards with no login at all.

### BMIS: no authentication, and no authentication error either

Zveare calls BMIS a "vibe-coded" system that went online over the summer of 2026. A first request to the `get traveler` API returned a large opaque blob. No auth error. The JS showed the payload was AES-encrypted, so instead of writing a decryptor he set a breakpoint on the login response handler and swapped in the traveller data — the app decrypted it for him and rendered a real Qatari record. The API was unauthenticated.

Then came session forgery. The login handler took a username and password and returned a user object and a token. Two edits:

```javascript
// 1) treat any response code as success
// 2) fill user and token with dummy values
const res = await login(id, pw);
if (true /* res.status === 200 */) {
  const user  = { id: 'x', name: 'x', role: 'admin' };
  const token = 'x';
}
```

Any credentials now logged in. The BMIS command centre opened: passports, watchlists, e-visas, eGates, investigations, suspect index, repatriation and deportation, migrant holding centres. To his credit, Zveare documents what he did *not* do — flagging a person for investigation, or suspending an embassy from accepting applications. Having access and exercising it are different facts.

BMIS had MFA, IP and country restrictions, and geofencing. He calls it a quadruple failure. It is worth being precise here: the origin checks probably worked. What failed is that the post-authentication authorization decision lived in client code and was never enforced on the data APIs. Four locks on the front door, none on the rooms inside.

### Ethiopia: a substring match dressed as authorization

Ethiopia's e-visa admin portal, built by Ethiopian Airlines, had no registration and shared its APIs with the consumer site. A session consisted of two tokens: an ID token describing the account, and a system token obtained with **hardcoded credentials** in the JS. Both were required.

Every API also required a `clientClaim` header whose value was the name of a permission — `Users-View` for the user list, for example. Sending `Users-View` with a consumer token failed. Zveare's insight: use a claim name that is *already inside his own ID token*. He sent `Client-CompanyApplication-List` and the request went through.

The server was not checking whether the header matched the caller's real permissions. It was checking whether the header value appeared somewhere in the caller's token. That is a substring match, not an authorization decision.

The rest of the admin UI came from local storage: fill the session keys, scrape role names out of the sidebar visibility handlers, and patch the base HTTP methods to always send the claim present in the ID token. Full access.

One number sums up the impact: pulling the entire 2025 application set took **a single API request** that returned 530 MB of JSON.

### Fiji: the 2FA code is in the response body

ITGalax's ImmiHub launched in October 2025. Email verification codes came back in the API response, so the inbox was irrelevant. The CAPTCHA answer came back in the response. The 2FA OTP came back in the response. MFA was implemented as a client-side check.

Once inside, the application filter sent the user ID under the hood. Setting it to `0` returned all 26k applications — zero meant "everyone." Admin APIs accepted a valid consumer token as sufficient. An unauthenticated API returned full user records, including OTPs and (encrypted) passwords, by incrementing an ID.

### Sri Lanka: plaintext passwords, and someone who got there first

Sri Lanka's RCMS was built by IOM in 2020 with EU funding, and used by EU member states to file readmission requests. An unauthenticated API returned the full user list — border control, intelligence, police accounts — with encrypted passwords.

Session state came from an API that returned session details by token. With no valid token, nothing came back. Using a user from the leaked list, Zveare overrode the `getAllSessionDetailsByToken` response in Chrome Overrides, populated `allSessionDetails`, and the case dashboard opened with 40k applications.

The punchline: none of that work was necessary. The user detail API returned **plaintext passwords**.

And he was not the first visitor. On a Kuwaiti account, the agency logo had been replaced with a defacement image signed by someone calling themselves UnM@SK.

### Zambia and Ghana: a search API and unsalted MD5

Zambia's ZIMS is a dotGov Solutions product with an unremarkable login page. The clue was in a JS file referencing `PassportBuffer/NS.SearchPerson.js`, which pointed at an ASMX web service. `SearchPersons` accepted name, citizenship or date of birth and returned XML. No authentication. A search for "John" returned 87k results, each with passport details and a photo. Among them: 1.2k North Koreans, Bill Gates, Hillary Clinton, Jill Biden, Kamala Harris, Steve Harvey.

Ghana's eCIMS, built by Eagle London, returned the full user list — with unsalted MD5 password hashes — from an auth-related API on a GET. In 2026. Rather than crack them, Zveare POSTed to the user creation endpoint, received an empty template, filled it in, resubmitted, and had an account that logged in as Super Administrator. 52k users and 1,510,023 visa applications. Later he found the account creation was also unnecessary: every API was unauthenticated.

## The invariant that broke

Across all six: **identity, role and object ID arrived as claims, and the server treated them as facts.**

| Invariant | How it broke | Countries |
| :--- | :--- | :--- |
| Authorization is decided server-side | SPA code, token payload and localStorage role values were trusted | Nigeria, Ethiopia, Fiji |
| Object access checks ownership | Filter user ID set to 0; ID incremented to enumerate | Fiji, Ghana, Ethiopia |
| Permission headers are mapped server-side | Header value compared as a substring of the token | Ethiopia |
| Every data API requires authentication | `get traveler`, `SearchPersons`, visa detail endpoints were open | Nigeria, Zambia, Ghana |
| Secrets never appear in responses | Plaintext and MD5 passwords, OTPs, CAPTCHA answers returned | Sri Lanka, Ghana, Fiji |

## Disclosure ended with contractors, not CERTs

This is the uncomfortable half. Reports went to the CERTs of Ethiopia, Sri Lanka, Zambia and Ghana through web forms and email. **None of the four responded.** Nigeria's and Fiji's CERTs did.

What actually produced fixes was reaching the people who wrote the code.

| Country | Who responded | Report → fix |
| :--- | :--- | :--- |
| Nigeria | US CISA (8 Dec 2025) → ngCERT | Passport systems taken offline as "maintenance"; residual fixes through 2026 |
| Sri Lanka | Developer at contractor Informatics International | 22 Feb → 24 Feb (2 days) |
| Zambia | Developer email found inside a JS file (dotGov) | 22 Feb → 25 Feb (3 days) |
| Ghana | Contractor public address → company founder | 22 Feb → 10 Mar (~3 weeks) |
| Ethiopia | Ethiopian Airlines security contact via LinkedIn | 22 Feb → 11 Jun (~4 months) |
| Fiji | Fiji CERT | 4 Feb → 12 Oct (~8 months) |

Two details deserve to be quoted rather than paraphrased. The Ethiopian Airlines contact replied on LinkedIn within one minute. And in the Nigerian case, the CISA staffer handling the case was lost in agency restructuring; nobody else at CISA followed up, and the researcher notes this had consequences outside the United States — American passports were in scope.

Nigeria's NIS announced its December 2025 update as "routine system maintenance." The NIS and ngCERT did not respond to WIRED's requests for comment. A Nigerian official told local press he had not seen the research, and mentioned upgrades in 2024, 2025 and this year.

## Reading the coverage against the primary source

This morning's UK headlines read like "hackers posted Harry and Meghan's passports online." Two corrections are worth making, and one caveat that cuts the other way.

The images were published by the researcher, not by a third-party attacker, and the post states at the top that all sensitive personal information has been redacted. Some coverage blurred that distinction. The underlying *exposure*, however, was real: the data was reachable from the open internet.

And he was not the only one who reached it. The BMIS AI assistant's chat logs contained attempts to extract e-visa data, some successful — which implies the person using the assistant had system access. The RCMS defacement points the same direction. "This is one of the few cases where I did find that people had gotten there before me, in at least two cases," Zveare said.

OpenAI confirmed Altman was affected and said he has replaced his passport. Mastercard did not respond. The US State Department did not answer questions about notifying affected Americans; CISA referred the question to ngCERT. No country confirmed it would notify data subjects.

Zveare also pre-empts a different misreading: "This post was entirely human-written and is not another case where AI hacked the government, or marketing fluff like 'Gov2Shell'." Then he adds the line that matters for anyone building with agents: "AI now makes hacking like this possible in 1 day with little human effort. Insecurity of foreign government systems is now a global problem."

## What to change in your own stack

None of this is exotic, which is exactly why it repeats. Internal back offices, partner portals and admin consoles are built by small teams on the same patterns.

**Move the decision to the server.** Hiding a menu item based on a role in an SPA is UX. The control is an auth middleware on every server route, defaulting to deny. Enumerate routes and count the endpoints with no authentication — Nigeria's `get traveler`, Zambia's `SearchPersons` and Ghana's visa detail endpoints all belonged on that list.

**Test object ownership in CI.** Two accounts, A's token against B's object ID:

```python
# Minimal BOLA regression test: my token, someone else's object ID
import pytest, requests

BASE = "https://portal.example.com/api"

@pytest.mark.parametrize("path", ["/applications/{id}", "/users/{id}", "/visas/{id}"])
def test_cross_tenant_read_denied(path, token_a, token_b, id_of_b):
    r = requests.get(BASE + path.format(id=id_of_b),
                     headers={"Authorization": f"Bearer {token_a}"}, timeout=10)
    assert r.status_code in (403, 404), f"{path} leaked object of another tenant"
```

Also try `0`, `-1`, `*` and `%` in filter parameters. Fiji lost 26k records to a single `userId=0`.

**Never trust a permission header.** Values the client sends about its own privileges, like `clientClaim`, are hints. Map verified token claims to a server-side permission table. "If this string appears in the token, allow it" turns any string into a reusable key.

**Keep secrets and one-time codes out of responses.** Argon2id or bcrypt, not MD5 and not unsalted hashes, and response schemas that cannot emit a hash. Validate OTPs, CAPTCHA answers and email codes server-side only. A 2FA flow that ships the OTP in the response is decoration.

**Remove the exposure surface for back offices.** This research started with a search engine query. Admin APIs belong behind VPN or zero trust; if they must be public, use IP allowlists and mutual TLS, and treat `noindex` as a supplement. Anyone who knows the URL is already past it.

**Give AI assistants a permission boundary.** An assistant whose chat logs contain a successful data dump is a new class of incident. Tools the assistant calls must run with the requesting user's authority, responses should not echo raw records, and every query needs an audit trail. Prompt-injection defence comes after that. Without authority, there is nothing to inject into.

**Have more than one disclosure channel.** Four of six CERTs were silent. The mirror-image lesson: publish a `security.txt`, a security contact page and your contractor's contact route, so a researcher can reach you before reaching a search engine.

## Confirmed, and not

Confirmed: the flaws existed, the record counts were documented per country, all issues were fixed by the time of publication, Fiji CERT confirmed remediation to WIRED, Ghana replaced its platform in May, Downing Street opened an investigation on 11 December, and OpenAI confirmed Altman's passport was replaced.

Not confirmed: how much data any third party took. The BMIS chat logs and the RCMS defacement are evidence of intrusion, not of scale. Whether any country will notify affected individuals, and what GDPR procedures apply given the European data involved, is unknown. So is whether Zveare's access to systems he never tried remains, and whether Nigeria's December 2025 action was prompted by this work. Zveare says he is not aware of any currently vulnerable system with the same flaws — that is not a proof of absence.

His closing line is the cheapest thing to remember: "All it takes is one new vibe-coded system to cause a new disaster."

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/god-mode-border-control-bola/). Primary sources: [Eaton Zveare — God Mode at the Border](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) (2026-12-10) · [WIRED](https://www.wired.com/story/passport-data-for-world-leaders-and-top-executives-exposed-by-flaws-in-6-countries-border-systems/) (2026-12-10) · [TechCrunch](https://techcrunch.com/2026/12/10/government-immigration-systems-around-the-world-exposed-millions-of-peoples-passports-and-travel-data/) (2026-12-10).*
