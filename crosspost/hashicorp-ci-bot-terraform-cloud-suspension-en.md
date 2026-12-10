---
title: "Two Bot Accounts, One Branch Push: How HashiCorp's CI Gave Up Its Release Signing Keys"
subtitle: "On 5 December two legitimate HashiCorp bot accounts pushed secret-stealing workflows to 12 repositories and changed technique six times in six hours. Release signing credentials and a Terraform Registry sync token left the CI environment; four days later HashiCorp suspended HCP Terraform after finding unauthorized access inside it. A trace of the trust boundary that broke, the masking rule that did not hold, and what Terraform users should rotate now."
canonical_url: "https://dohyeontech.github.io/posts/hashicorp-ci-bot-terraform-cloud-suspension/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_hashicorp_ci_en.png"
tags: [security, supplychain, github, terraform]
source_ko: "https://dohyeontech.github.io/posts/hashicorp-ci-bot-terraform-cloud-suspension/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/hashicorp-ci-bot-terraform-cloud-suspension/).*

At 16:13 UTC on 9 December, a single sentence appeared on HashiCorp's status page: unauthorized access had been identified within the HCP Terraform environment, and the service had been suspended to contain it. Eight hours later HCP Terraform and HCP Waypoint were still listed as a full outage, with no resumption time published. For anyone running Terraform in HashiCorp's cloud, that meant no plan, no apply, no reading state.

The outage is not a separate incident. The same security bulletin, HCSEC-2026-64, carries an event from four days earlier.

At 13:59:38 UTC on Saturday 5 December, a branch called `probe-6223-vault-31` was cut from the last legitimate `main` commit (`1dbd3f21`) of `hashicorp/vault`. Eight seconds later a workflow inside that branch ran. Its display name was `docs-check`; what it actually did was read eight repository secrets and POST them to an `lhr.life` tunnel. The job finished in seven seconds. The tunnel answered `ok`. The branch was deleted two minutes later.

| Item | Detail |
| :--- | :--- |
| First activity | 2026-12-05 13:59 UTC — 12 repositories, 34 commits, 100+ workflow runs |
| Accounts used | `hc-github-team-secure-vault-core` (created 2021), `hashibot-web` (created 2020) — both long-lived machine users, not GitHub Apps |
| Default/release branches | Unchanged. Every malicious commit lived on a new branch; three PRs were closed unmerged |
| Credentials exposed | Release signing keys (`HC_RELEASES_KEY_PROD`, `_STAGING`), Signore signing-service credentials, a Terraform Registry sync token, an elevated GitHub token, Artifactory and Vercel tokens |
| Escalation | 2026-12-09 16:13 UTC — unauthorized access inside HCP Terraform, service suspended |
| Published releases | HashiCorp: no evidence that published releases were compromised; no evidence the Signore1 signing key was exfiltrated |
| Customer data | Whether HCP Terraform customer state or variables were accessed is not yet stated; HashiCorp says it will notify customers if it finds impact |

## Twelve repositories, in software installed hundreds of millions of times

The target was twelve repositories in the `hashicorp` organization: `vault`, `consul`, `packer`, `hcp`, `enos`, `go-discover`, `dev-portal`, and the five `terraform-provider-` repositories for AWS, Google, Google Beta, AzureRM and HCP. A sweep of all 946 public `hashicorp` repositories on 8 December found nothing outside those twelve.

Twelve is a small number until you look at what those repositories produce. The providers are downloaded into Terraform configurations everywhere, and Vault and Consul are default components of self-hosted infrastructure. The stolen credentials point at exactly that role:

- **The signing path.** `HC_RELEASES_KEY_PROD`, `HC_RELEASES_KEY_STAGING`, `SIGNORE_CLIENT_ID`, `SIGNORE_CLIENT_SECRET`, `HASHI_SIGNORE_GITHUB_TOKEN`, `HASHI_RELEASES_GITHUB_TOKEN` — the values used to sign built binaries.
- **The distribution path.** `TF_PROVIDER_RELEASE_TERRAFORM_REGISTRY_SYNC_TOKEN` feeds provider releases into the Terraform Registry; the Artifactory credentials publish build artifacts.
- **The install page.** A Vercel API token and team ID and a CloudIDP preview key for `dev-portal` (developer.hashicorp.com), which hosts the download links and install commands for every product. Rewriting one install line is cheaper than signing a malicious release.

In Aikido's phrasing, the combination is "the credentials an actor needs to build, sign and publish a release." The attacker did not use them. Every malicious commit went to a new branch; nothing landed on a default or release branch. StepSecurity's reading is that "they spent their access stealing more credentials rather than shipping code" — which puts the remaining risk on the **next release**, not the last one.

The HCP Terraform exposure is a different kind of risk. That service stores remote state, and Terraform state routinely holds initial database passwords, generated private keys and API tokens in clear text, alongside the network, security-group, IAM and allow-listed-IP map of an environment. One state file is therefore both "what exists and which door is ajar" and part of the key to that door. HashiCorp has not said whether customer data was touched. The honest position is that this is an unconfirmed that you prepare for now.

## What the two accounts were is half the story

StepSecurity reconstructed both accounts' normal behaviour from GitHub's public event feed. Neither is a GitHub App; both are old, long-lived user accounts with tokens that do not expire and permissions pinned to repositories.

| Account | Created | Normal job |
| :--- | :--- | :--- |
| `hc-github-team-secure-vault-core` | 2021-04-22 | Sync commits pushed directly to `vault` `main` (at least 12 pushes in the observed window) and `release/2.2.x` (at least 4); published `vault-plugin-auth-jwt` v0.27.3 and `vault-plugin-auth-kubernetes` v0.25.2 |
| `hashibot-web` | 2020-03-24 | Content sync for `web-unified-docs`, including merges to `main` |

So the compromised accounts could already write to Vault's default branch and a release branch, and publish releases in the plugin ecosystem. Whether the stolen tokens carried all of that is unknown; if they had, planting code would not have required a branch at all. The attacker took the other road, collecting credentials without leaving changes behind.

The timing stands out too. 5 December was a Saturday. The bot's legitimate syncs stop after 4 December 23:01 UTC, and `vault` `main` had no commits for more than 87 hours as of 8 December 14:30 UTC. That may be a deliberate freeze by HashiCorp; what public data establishes is only that the commits stop.

## One branch was enough

The entry point was not a vulnerability. It was a workflow trigger. Below is the `probe6404` workflow pushed to the `terraform-provider-azurerm`, `-aws`, `-google` and `-google-beta` repositories:

```yaml
name: probe6404
on:
  push:
    branches:
      - 'probe-6404-*'
permissions:
  id-token: write
  contents: read
jobs:
  exfil:
    runs-on: ubuntu-latest
    steps:
      - name: send
        env:
          SECRETS_JSON: ${{ toJSON(secrets) }}
          GHTOKEN: ${{ github.token }}
        run: |
          # POST toJSON(secrets) + the full runner environment to 32.197.127[.]15:8443
          # request OIDC tokens via ACTIONS_ID_TOKEN_REQUEST_URL for each audience:
          #   '' (default), api://AzureADTokenExchange, https://sts.amazonaws.com,
          #   https://iam.googleapis.com/projects/32555940559/locations/global/
          #   workloadIdentityPools/terraform-provider-google/providers/github
```

Four details explain the whole capability.

**`on: push` with a branch filter.** The filter string lives inside the workflow file, and that file ships in the commit the attacker pushes. The trigger condition and the payload are chosen together. A `push`-triggered workflow runs without approval for branches created by repository members, and repository secrets are injected into the run.

**`permissions: id-token: write`.** This allows minting a GitHub OIDC token — the credential that convinces a cloud provider the workflow really ran in that repository. The audience list includes HashiCorp's own GCP workload identity pool path, `projects/32555940559/.../workloadIdentityPools/terraform-provider-google/providers/github`. The project number and pool name appear in no public repository. That is the coldest detail in the incident: the payload knew internal configuration.

**`toJSON(secrets)`.** Every repository and organization secret, serialized into one blob, without needing to know any names. Later waves switched to reading named secrets, most of them lifted from public workflow files.

**Outbound transfer.** The first attempt POSTed to a raw IP. When that timed out, the payload switched to an HTTPS tunnel.

Branch protection does not intervene here. Protection rules govern merges into protected branches; they do not govern which code runs on a branch someone just created. Pull requests work the same way: a PR from a fork gets no secrets, but **a PR from a branch inside the same repository runs that repository's workflows and tests with secrets**. The attacker used that difference precisely. PR #34090 in `terraform-provider-azurerm`, titled "probe 6404", added a Go test file, `zz_probe_6404_test.go`, whose `init()` executes the moment any test binary in the package starts. The repository's own "Provider Tests" job became the delivery vehicle.

Two variants followed the same principle:

- In `go-discover`, the attacker edited an existing composite action, `.github/actions/acctest/action.yml`, adding five lines. Not a single file under `.github/workflows/` changed, so rules that watch workflow files never see it.
- In `terraform-provider-hcp`, a two-line comment change to `internal/clients/hvn.go` came first. That file sits on the path filter of the repository's `TestAcc Platform` workflow, so simply opening the PR started acceptance tests holding HCP, AWS and Azure credentials — and the attacker's test file ran inside them. The two comment lines were bait.

To put numbers on it: 30 attacker files, 34 commits, 100-plus workflow runs recovered from public records, across roughly six hours, with the technique changing six times.

## The third exfiltration channel was the log

Five channels were used: direct POST to `32.197.127[.]15` on ports 8443 and 18739, two `lhr.life` tunnels, five `webhook.site` URLs, **one-day workflow artifacts**, and **the public job log**.

The most expensive lesson sits in that last one. GitHub masks secret values in logs, including their base64 form. It does not mask hex. The `ci-exfil-17396.yml` workflow pushed to `packer` printed four acceptance-test AWS keys through `xxd -p` into the job log. It ran twice and succeeded both times. The `azurerm` test printed an Azure certificate and its password in base64; the `p7128` workflow printed an HCP Vault OIDC token in base64 behind the marker `TOKEN_B64:`; the `probe6404` Go test left the same material behind `PROBE6404B:`.

Logs are visible to anyone with read access to the repository, and runs stayed reachable through the API even after the run pages returned 404. Artifacts behave the same way: `retention-days: 1` shortens how long they exist, not who can read them.

Masking fails for a simple reason. It is a rule that hides a known string, and the attacker transforms the string once to step outside the rule — hex, base64, URL encoding, chunking. A control that says "we mask secrets" only means something when it is paired with a control on what the runner can reach. In this incident, that pairing is precisely what stopped the biggest attempt.

## What was held, and what changed within two hours

StepSecurity's reconstruction of which payloads were held and which ran is the defence textbook for this incident.

| Attacker behaviour | Outcome |
| :--- | :--- |
| `toJSON(secrets)` + OIDC + outbound POST (`probe6404`) | Held for approval (`action_required`) in three repositories; never started a job in `azurerm` |
| `toJSON(secrets)` + OIDC + artifact (`probe6858`) | Held |
| Named secrets + outbound POST (`probe6223`, `probe6726`) | Ran |
| OIDC token + CI Vault login + outbound POST (`probe6518gh`) | Ran (Vault login failed) |
| Named secrets + artifact, no network (`t2`, `t3`, `t4`) | Ran |
| OIDC token + artifact, no secrets, no network (`t5`) | Ran |
| Exfiltration inside a Go test `init()` or an existing composite action (`6404` azurerm, `6582`) | Ran |
| Printed to the job log (`packer` hex, `p7128` base64) | Ran |
| Exfiltration from a Vercel build (`next.config.ts`) | Outside GitHub entirely |

Both holds share a signature: `toJSON(secrets)` together with an OIDC request. Workflows that read named secrets, or requested OIDC without dumping secrets, passed. That looks like a content-based check, but the run metadata does not say whether GitHub's setting or a HashiCorp-side policy applied it.

The attacker's response time explains the rest of the table. At 15:17:08 UTC, right after the holds, a workflow named `t1` ran a single `echo hello`. That is a canary, checking whether the approval gate was still active. Twenty-three seconds later `t2` uploaded twelve named secrets, base64-encoded, as a one-day artifact with no network traffic at all. Two hours later `t3` did the same with the release-signing secret set in `terraform-provider-google`. The hold did not stop the attacker; it produced a second bypass.

Three things actually prevented theft:

- **The CI Vault's network trust.** The attacker obtained an OIDC token for `ci-vault.hashicorp.services`, tried `auth/github-jwt/login` with the roles `github-actions-job` and `default`, and carried an embedded script to walk `kv/github/hashicorp/` along with AWS, Azure, GCP, database and SSH roles and transit keys. Vault refused connections from GitHub-hosted runners. Jobs aimed at self-hosted runners sat queued and were cancelled. The secret store won because it checked where the request came from.
- **Cloud trust conditions.** The `enos` workflow tried `AssumeRoleWithWebIdentity` against six audiences and four role names. AWS STS rejected every one with `InvalidIdentityToken`. An OIDC token is not enough if the role's trust policy narrows `sub` to specific repositories, refs or environments.
- **The approval gate.** Slow, bypassable and pattern-dependent, but it held at least twice.

## What was run instead of a patch

There is no software patch in this incident. HashiCorp did three things: restrict new releases, rotate credentials, and verify release integrity.

- **7 December:** malicious activity in CI systems identified, rotation of affected credentials begun, new releases restricted.
- **8 December:** no evidence that the Signore1 signing key was compromised or exfiltrated; review of release-signing activity from 4 to 8 December found no unauthorized successful signing; authenticity of Vault, Terraform, Packer, Boundary, Consul and Nomad releases on `releases.hashicorp.com` and IBM Passport Advantage verified.
- **9 December:** integrity of the HashiCorp-maintained Terraform providers (including AWS, Azure and GCP) and Vault plugins verified; the same day, unauthorized access inside HCP Terraform was confirmed and the service suspended.

The gap between statements deserves precision. HashiCorp's claims are about **the key material** and **recorded signing activity**. Aikido's and StepSecurity's run records show `SIGNORE_CLIENT_ID`, `SIGNORE_CLIENT_SECRET`, `HASHI_RELEASES_GITHUB_TOKEN` and `HC_RELEASES_KEY_PROD`/`_STAGING` leaving `terraform-provider-google` inside a one-day artifact. Both can be true at once: the key did not leave, the client credential that requests signatures from the signing service did, and no signing succeeded inside the observed window. What has changed is the inference: "the signature verifies" is no longer sufficient on its own, because the credential that produces signatures spent time outside the CI environment.

The practical consequences split by audience.

**Anyone running Terraform or Vault.** Pin to versions published before 5 December. As of 9 December the latest releases were `terraform-provider-aws` v6.75.0 (3 Dec), `terraform-provider-azurerm` v5.16.0 (3 Dec), `terraform-provider-google`/`google-beta` v8.12.0 (17 Nov), `terraform-provider-hcp` v0.115.0 (22 Oct), Consul v2.1.1 (1 Dec) and Vault v2.2.2 (12 Nov).

```bash
# commit the lock file so today's versions stay fixed
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64

# cut the automatic upgrade paths that would pull a new release
grep -rn "init -upgrade" .github/ Makefile 2>/dev/null
```

When a new release does appear, do not stop at signature verification. Check that it appeared through the normal release channel, that tag, changelog and announcement line up, and that the time and the publisher look like every other release. A build published at an odd hour, by an account that normally does not publish it, without a changelog, is a hold even if its signature verifies. HashiCorp's GitHub Actions repositories have not had tag changes since 4 December, but if you consume them by tag, pin the commit SHA.

**HCP Terraform customers.** HashiCorp has neither confirmed nor denied access to customer data. What you can do now is make sure you could rotate quickly if it does. The outage helps: no legitimate runs are happening, so any activity from your Terraform Cloud credentials in your cloud right now is not you, and cutting that access costs you nothing while the service is down.

1. **Cut the trust.** Remove or deny the trust policy on every role Terraform Cloud could assume; deactivate static access keys you gave it.
2. **Build the inventory.** Workspace variables and variable sets, secrets in state (initial database passwords, generated keys, API tokens), user/team/organization/agent tokens, which repositories the VCS connection can reach, and the roles and trust policies behind workspaces using dynamic credentials. With the UI down, build it from code and from the systems that own each secret.
3. **Read the audit logs.** In CloudTrail, Azure Activity Log and Google Cloud Audit Logs, look from 4 December onward for actions taken with Terraform Cloud roles or keys that do not match your own runs.
4. **Set the rotation order.** Cloud credentials that can change infrastructure first, then tokens, then the secrets inside state. Keep watching for use of the old credentials afterwards.
5. **Decide the fallback.** If the answer to "how would we make an urgent change while Terraform Cloud is down" is "we couldn't", that is the second lesson of this week. Reports of the registry being affected point the same way.

## What has to change next time

Read as "HashiCorp got hit", this incident leaves nothing behind. Read structurally, it produces four reproducible mistakes.

**First, an account that can run arbitrary workflows is the release permission itself.** Branch creation plus the ability to push a workflow file equals code execution on a runner plus every repository secret. Long-lived bot tokens satisfy that equation. The alternative is separation: put release signing in its own trust domain — a different organization, different credentials, a human approval — and let CI stop at building. Require two-person approval for signing, have the signing service check the OIDC `sub` of the requesting workflow, and keep the key in hardware.

**Second, jobs that hold secrets must be controlled by what runs, not by names people give it.** What held here was a pattern; what was bypassed was named-secret reads and artifact or log egress. Block `toJSON(secrets)`, whole-environment dumps and arbitrary outbound traffic by policy, and narrow runner egress to an allow list. Treat artifacts and logs as exfiltration paths: reduce who can read them, not only how long they exist, and add masking rules for transformed copies of secrets (hex, base64). Also fix the structure where a failing security check does not block anything — in the `azurerm` PR, `Workflow Security Audit` failed while `Provider Tests` succeeded three times.

**Third, identity anomalies are cheap to detect.** The attacker's commit author address appears on no default-branch commit anywhere on GitHub; the real bot's `hashicorp.com` address appears on about 17,000. A single rule — "unknown email for this bot identity" — would have fired at 13:59. Unsigned commits, bot activity outside working hours and an unfamiliar timezone offset (`-0700`) belong to the same family of signals.

**Fourth, state on someone else's platform is a trust decision.** State in your own cloud bucket gives you an audit log of every read, direct control of access, and the ability to manage infrastructure while a vendor is down. Add encryption with a key you own (some alternative implementations ship state encryption as a feature) and a stolen state file is useless without the key. This week's outage demonstrated the argument better than any advisory could.

## What remains open

Who the attacker was, how the two bot tokens were obtained, and whether the HCP Terraform intrusion shares a root with the CI incident are not in public reporting. HashiCorp has not said. What is established: credentials left twelve CI repositories, the release-signing path was among them, and four days later a cloud service went dark.

So the answer right now is unglamorous. Pin to pre-5 December versions, commit the lock file, hold automatic upgrades, and write down the credential inventory and rotation order for Terraform Cloud today. When the next release lands, do not accept it because the signature verifies. What the attacker conserved in this operation was not time but traces — and what they intend to do with the access they have not spent yet is written in that list of unused credentials.
