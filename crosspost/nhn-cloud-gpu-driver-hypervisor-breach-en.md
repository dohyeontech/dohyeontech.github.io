---
title: "The Boundary Was the GPU Driver: One Container, a Hypervisor, and Seven Million Records"
subtitle: "NHN Cloud says an NVIDIA GPU driver flaw took an attacker into a container in its Gwangju region on 29 November. By 14 December the same thread runs through Payco (6.06M accounts), Kia Shop (900K), Soongsil University (31,718) and a Japanese hosting subsidiary. Why a local privilege bug in a graphics driver is a multi-tenant isolation failure, and what a tenant should do without waiting for the provider's next notice."
canonical_url: "https://dohyeontech.github.io/posts/nhn-cloud-gpu-driver-hypervisor-breach/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_nhn_gpu_hypervisor_en.png"
tags: [security, cloud, nvidia, privacy]
source_ko: "https://dohyeontech.github.io/posts/nhn-cloud-gpu-driver-hypervisor-breach/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/nhn-cloud-gpu-driver-hypervisor-breach/).*

On 8 December, Korea's Financial Supervisory Service walked into NHN Payco for an on-site inspection and said it would stay until 14 December. That Monday morning, the damage ledger reads: about 5.7 million individual members and 360,000 merchant accounts at Payco, roughly 900,000 customers of Kia's online mall, 31,718 students, graduates and staff at Soongsil University, and customer identifiers plus point histories at Tdeal, a text-message shopping service run for SK Telecom by Incross. In Japan, a sister company's data-centre management server was compromised and Sega moved five games — Uma Musume among them — to AWS.

All of it traces back to 05:25 on 29 November and **a single container** in NHN Cloud's Gwangju region.

NHN Cloud's notice, posted at 22:30 on 6 December, is two sentences of substance: an attacker used "a vulnerability in some GPU drivers" to breach a container in the Gwangju region, and "some customer instances on the compromised hypervisor show traces of communication with the outside." The sentences are short, but the structure of this month's incident is entirely inside them.

This is not a list of breaches. It is about why a GPU driver was the way in, how one process inside a rented container reaches the hypervisor and somebody else's virtual server, and why tightening container security cannot close this path.

## What a cloud provider actually sells

NHN Cloud is one of Korea's cloud providers. Reporting puts its customer base above 7,200 organisations, including the Bank of Korea, Coupang, HYBE and parts of government. The Gwangju region hosts the national AI data centre it built and operates: the place where customers rent GPU capacity for training, which means containers and virtual servers belonging to different tenants share physical hosts.

What a cloud provider sells is not servers. It is **isolation**. The invoice rests on a promise that my process cannot read your memory and my disk cannot surface in your snapshot, even though we share a rack, a switch and a kernel. December's incident shows which layer of that promise broke.

| Disclosed | Detail | Source |
| :--- | :--- | :--- |
| First intrusion attempt | 29 Nov 2026, around 05:25 (exact time under investigation) | NHN Cloud notice |
| Entry path | Vulnerability in some GPU drivers → container breached in Gwangju | NHN Cloud notice |
| Scope | Some hypervisors; customer instances on them showed outbound traffic | NHN Cloud notice |
| Provider actions | Blocked attacker IPs, disabled the compromised management tool's API, powered off and isolated relay nodes, revoked privileges believed leaked | NHN Cloud notice |
| Indicators | 84.32.70.155, 66.165.226.43 | NHN Cloud notice |
| Not disclosed | The CVE used, whether the driver was patched, how many customers were affected, any direct link to the Japanese incident | Notice and reporting |

The last row is the shape of this incident. The provider published the **shape** of the intrusion and withheld the **number**. As of 14 December, no agency or company has confirmed which CVE was used. So the rest of this piece separates what is on the record from the mechanism that fits it.

## A container is only as isolated as the driver it talks to

Containers divide the filesystem, process table and network with Linux namespaces. But to use a GPU, a container has to talk to the host's driver directly: open `/dev/nvidiactl` and `/dev/nvidia0`, then issue commands through `ioctl()`. Namespaces do not isolate that channel. What gets isolated is which device you may open; what the device does inside the kernel is still host kernel code.

In a GPU cloud that channel must stay open by design. The moment you attach a GPU to a training container, that container sits on the attack surface of the host's kernel-mode driver. CVE-2026-47501, published by NVIDIA on 30 September in bulletin 5861, lands exactly there.

> **CVE-2026-47501** — In the kernel-mode layer of the NVIDIA GPU Display Driver for Linux, supplying mismatched memory buffers during event buffer setup causes an out-of-bounds write (CWE-787). CVSS 3.1 7.8, `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`. Impact: code execution, privilege escalation, denial of service, information disclosure, data tampering.

The score is 7.8 because the attacker must already be a local user. It is not something you throw across the internet. In a multi-tenant GPU cloud, though, "local user" means something else: an ordinary process inside a rented container is a local user. It shares the host kernel with every neighbouring container, so a local privilege escalation in one container is a boundary violation against the tenant next door.

An independent research group published an analysis in November naming the flaw 'ForgePtr'. Their account: the driver converts a caller-supplied handle into a kernel pointer, never checks whether the conversion succeeded, keeps the raw value and reports success. When the object is later freed, the kernel decrements a counter at an address the attacker chose. Repeat that and you get an arbitrary kernel write. With one separate way to leak a kernel address for KASLR, an unprivileged account with no special group membership and no `CAP_SYS_ADMIN` can modify kernel memory.

Reduced to code, the missing check looks like this. This is a model of the published description, not the vendor's source.

```c
/* A model of the missing check, not real driver source. */
client = lookup_handle(arg->handle);      /* NULL on failure */
/* if (!client) return -EINVAL;  <- this line is absent */
kptr = to_kernel_ptr(client);             /* NULL converted anyway */
arg->status = NV_OK;                       /* caller is told it worked */
/* later, at free time */
atomic_dec(&kptr->refcount);               /* kptr was attacker-chosen */
```

The final step the analysis points at is `core_pattern`. When a process dies abnormally, the kernel runs whatever program that setting names. The setting is global kernel state and is not namespaced. If a process inside a container points it at a program in its own filesystem, the kernel executes that program **as real host root** when a child crashes. It is the classic container-to-host-root path, and the analysis claims the same write primitive also disables ASLR, kernel lockdown and module signature enforcement.

Not all of that is confirmed. NVIDIA's bulletin does not repeat the container-escape or lockdown claims, and no exploit code is public. The CVE is not in CISA's KEV catalog, and neither an agency nor the provider has said this was the flaw used in Korea. Korean reporting pointed at this CVE as a similar defect; NHN Cloud's own words were "a vulnerability in some GPU drivers."

The fix versions disagree too. NVIDIA lists 610.57.04 as the fixed R610 build; the researchers say they obtained root on 610.57.04. Neither document addresses the other. The safe operational choice is **615.71.09 or later**, which both sources accept as fixed.

| Branch | Fixed version (Linux) | Note |
| :--- | :--- | :--- |
| R580 | 580.178.04 | Same as vGPU 19.6 guest driver |
| R595 | 595.91.07 | Same as vGPU 20.2 guest driver |
| R610 | 610.57.04 | Researchers say this build was still exploitable |
| R615 | 615.71.09 | Both sources accept it as fixed |
| vGPU Manager | 580.178.05 / 595.91.04 | XenServer, vSphere, RHEL KVM, Ubuntu |

## Counting the layers that did not fail

A table makes the gap visible. Every control held its own ground; none of them owned the place where the boundary broke.

| Layer | What it isolates | State on this path |
| :--- | :--- | :--- |
| Namespaces, cgroups | Files, PIDs, network, resources | Intact. Driver kernel state is not their subject |
| seccomp | Permitted syscalls | Intact. `ioctl()` is a required, legitimate call |
| AppArmor / SELinux | File and device policy | Intact. Device access is allowed by policy |
| Pod Security, read-only rootfs | Container configuration | Intact. Unrelated to a kernel memory write |
| GPU driver | Host kernel and device | **Broken. Source of an arbitrary write primitive** |
| Hypervisor management plane | VM creation, console, snapshots | **Broken. Evidence of leaked management credentials** |

The last two rows matter. NHN Cloud's action list includes "disabled the API of the compromised management tool" and "revoked privileges believed to have been leaked." That reads as an attacker holding **management-plane credentials**. The customer's account points the same way: NHN Payco disclosed that the attacker "used a software vulnerability to obtain administrative privileges and then installed malware in the server management area." Privileges attached to the provider's management tooling reached into a customer's management area — which is how a single container became several customer databases out of 7,200 tenants.

From here, the following is inference; NHN Cloud has not published the step-by-step path from container to hypervisor to customer instances. Read together, the disclosed actions, the customer's account and the normal shape of a GPU node make this sequence the most natural: obtain a kernel write primitive from a GPU container, get root on the host, read the token of the management agent running there, call the hypervisor management API with that token, and reach other tenants' instances. The "customer instances that communicated with the outside" are the result of that step.

When the hypervisor falls, a tenant loses more than a database. VM memory, disk snapshots, console access and the cloud API keys and database passwords stored inside those VMs come into range. Credentials harvested from one compromised VM reach **other systems** that VM could touch. That is why December's confirmed damage spreads across payments, commerce, a university and games.

## From 05:25 on 29 November to 14 December

The published timestamps alone show the tempo.

| Time (KST) | Event | Confirmed by |
| :--- | :--- | :--- |
| 29 Nov 05:25 | First intrusion attempt; matches the attack start NHN Payco published | NHN Cloud, NHN Payco |
| 4 Dec 18:54 | Kia Shop breach begins, routed through the cloud provider's server operations | NHN Commerce |
| 4 Dec 19:16–19:17 | Personal data extracted from the Kia Shop database | NHN Commerce |
| 4 Dec 23:29 – 5 Dec 07:31 | Extracted data transferred out | NHN Commerce |
| 5 Dec 14:00–18:00 | Personal data leaves NHN Payco servers | NHN Payco |
| 5 Dec | NHN Cloud confirms the breach | NHN Cloud |
| 6 Dec 22:09 | NHN Commerce notified by the cloud provider | NHN Commerce |
| 6 Dec 22:30 | NHN Cloud posts its notice | NHN Cloud |
| 7 Dec | Breach reports filed with KISA | Notice, reporting |
| 8 Dec 09:00 | API access restored across all regions | NHN Cloud |
| 8 Dec | Payco discloses 6.06M; FSS inspection begins | NHN Payco, FSS |
| 9 Dec 09:15 | NHN Commerce confirms Kia Shop data left | NHN Commerce |
| 11 Dec | Kia Shop notifies 900K; Soongsil discloses 31,718 | Companies |
| 14 Dec | FSS inspection scheduled to end | FSS |

Three gaps stand out. Six days between the first attempt (29 November) and confirmation (5 December). A day and change between the Kia Shop database extraction on the night of 4 December and the customer notification at 22:09 on 6 December. Another three days between that notification and confirmation that data had left (09:15 on 9 December). The provider's time to notice, the provider's time to tell customers, and the customer's time to confirm what left are three separate clocks. For a tenant, those three days are time an attacker may be using credentials already in hand.

That same week a DDoS against the Pyeongchon region intermittently disrupted the console and some API calls. No causal link to the intrusion was established, and the provider did not connect them. Still, availability attacks landing during incident response tend to push log collection and forensics to the back of the queue.

## Where the indicators live

The provider published two external addresses and asked customers to check their own traffic against them. For a tenant, that search starts in its own logs.

```bash
# 1) Flow or firewall logs against the indicators
zgrep -h -E '84\.32\.70\.155|66\.165\.226\.43' /var/log/flow/*.gz | head -50

# 2) Residual connections inside the instance
ss -tanp | grep -E '84\.32\.70\.155|66\.165\.226\.43'
conntrack -L 2>/dev/null | grep -E '84\.32\.70\.155|66\.165\.226\.43'

# 3) On a GPU node: driver version and core pattern (operator side)
nvidia-smi --query-gpu=driver_version --format=csv,noheader | sort -u
cat /proc/sys/kernel/core_pattern      # a leading pipe (|) points at a program to run
```

A `core_pattern` of the form `|/proc/.../root/...` is a reason to suspect the escape step. Some legitimate setups pipe core dumps, so the value alone proves little; **when and by whom it changed** is the question that matters. An audit rule answers it.

```bash
auditctl -w /proc/sys/kernel/core_pattern -p wa -k core_pattern_change
ausearch -k core_pattern_change -ts recent
```

On a GPU node, three more places. Kernel logs for driver out-of-bounds or page faults (`dmesg -T | grep -iE 'nvidia|NVRM'`). Processes originating inside a container appearing in the host namespace. And hypervisor management API calls arriving from a different origin, or at a different hour, than the console work a human does. That last one needs management-plane audit logs — which a provider that exposes the management API to the internet may not have.

For a tenant the indicators are simpler: outbound connections from a compromised VM, calls made with that VM's credentials from **somewhere else**, and bulk reads at unusual hours. Most of December's disclosures involved valid credentials making well-formed requests. That is why credential-use context, not request-rate anomaly detection, is what catches this.

## Decide the isolation before you patch

Patching has one condition attached. This defect lives in a kernel module, so the package update only takes effect after a reboot. Live-migrating VMs to another node does not swap the module. You drain the GPU node, rebuild it from an image with the new driver, and only then return workloads.

For an operator, the real decision is not the patch but the **isolation design**. The moment a GPU is shared, that node's kernel is a common asset of every tenant on it. So the first rule is not to put workloads of different trust levels on the same node. Environments where outsiders upload code — competitions, training, public notebooks, rented GPU — should be physically separate from internal services. MIG partitions performance, not security. As long as the kernel is shared, a driver defect makes tenants neighbours again.

Second is the management plane. Hypervisor APIs and operational tooling are the shortest route to customer data. Keep them off the internet, separate management identities from workload credentials, log every call, and keep token lifetimes short. That the provider's response included "disable the management tool's API" means that API was useful to the attacker.

Third is the density of what a tenant is told. The night the provider's notice said "no personal data breach confirmed," at least one customer's data had already left. A provider's first notice cannot function as reassurance. What belongs in a contract is not an apology paragraph but a notification deadline, the scope of logs the provider will hand over, and who pays for credential rotation.

For a tenant, the order is: rotate every credential that ran on that infrastructure during the exposure window (cloud API keys, database accounts, SSH keys, CI secrets, external SaaS tokens); rebuild instances from clean images; verify or discard snapshots and images; then compute the impersonation surface from the leaked fields. A VIN, plate number, contract number and delivery date from Kia Shop are the raw material for a call that says "there's a problem with your vehicle contract," and a Korean CI links a person across services. The fact that a password did not leak does not prevent that call.

## What remains

Confirmed: the times and the counts. NHN Cloud logged 05:25 on 29 November as the first attempt, confirmed the breach on 5 December, and put two external IPs and four emergency actions into its 6 December notice. NHN Payco disclosed 5.7 million individual and 360,000 merchant accounts, an exfiltration window of 14:00–18:00 on 5 December, and an attacker who took administrative privileges before installing malware in the server management area. NHN Commerce put numbers on Kia Shop: 900,000 people, one minute of database extraction, eight hours of exfiltration, three days from notification to confirmation. Soongsil published 31,718. Incross disclosed customer identifiers and point histories.

Not confirmed: the CVE. CVE-2026-47501 matches the timing and the conditions, and is a strong candidate, nothing more; no agency has tied it to this intrusion. Whether NHN Cloud had patched the driver, how many customers were affected, and whether the Japanese incident shares an actor or a path are all unpublished; the provider said it has not established a direct link between the two. We also have nothing beyond the company's own statement that Payco's encryption keys did not leak.

The lesson is not "patch GPU drivers." That was already known. What changed is the location. A GPU driver is no longer just the software that produces performance; it is **part of tenant isolation**, the riskiest line in a cloud provider's patch list, and a question a tenant should ask in a contract. Until you can answer "whose kernel does my workload share," tightening container settings will not put the boundary back where you think it is.

*Sources: [NHN Cloud notice (6 Dec 2026)](https://www.nhncloud.com/cab-api/cab/v4.0/oc/notices/10363) · [BleepingComputer — Hackers exploit NVIDIA driver flaws in NHN Cloud hypervisor breach](https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/) · [The Register — Korea's national AI datacenter cracked through an insecure Nvidia driver](https://www.theregister.com/security/2026/12/08/koreas-national-ai-datacenter-cracked-through-an-insecure-nvidia-driver/) · [NVIDIA security bulletin 5861 (30 Sep 2026, updated 9 Dec)](https://nvidia.custhelp.com/app/answers/detail/a_id/5861) · [CVE-2026-47501](https://www.cve.org/CVERecord?id=CVE-2026-47501) · [PlayCISO — NVIDIA ForgePtr CVE-2026-47501: GPU Container to Root](https://playciso.com/blog/nvidia-forgeptr-cve-2026-47501-gpu-container-escape) · [Yonhap — Payco breach, 5.7M](https://www.yna.co.kr/view/AKR20261208112051017) · [Newsis — Kia Shop, 900K](https://www.newsis.com/view/NISX20261211_0003906068) · [Byline Network — the NHN Cloud cascade](https://byline.network/2026/12/14-662/) · [Chosun Ilbo — the hacking domino (14 Dec)](https://www.chosun.com/economy/tech_it/2026/12/14/66GEZO7HHJBV3NJQ5DTA7KUY6U/)*
