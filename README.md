# Is Vast.ai safe? SOC 2 Type 2, host-level risk, and the storage and bandwidth fees that decide your real bill (current prices and a host checklist)

Vast.ai is a real company. It has operated a GPU rental marketplace since 2018, it has completed SOC 2 Type 2, and it isolates every tenant inside an unprivileged Docker container. What decides whether your data and your invoice are safe is the machine you choose, because Vast is a marketplace: individual hosts set the storage rate, the bandwidth rate, and much of the physical security around the box. A typical on-demand RTX 4090 was renting for **$0.47 an hour** in the December 3, 2026 marketplace read, about half of what Runpod charges for the same card on its Secure Cloud tier.

What follows covers the protections Vast enforces itself, the point where the host becomes the weak link, the two fees that surprise first-time renters, the real discount on interruptible instances, and a filter list you can apply before you add credit.

> **Short version.** Hobby renders, fine-tunes, batch jobs you can checkpoint: any **Verified** host with 99%+ reliability and bandwidth under about $5/TB. Client files, health data, API keys: **Secure Cloud** only, or a managed provider. Minimum top-up is $5, billing is per second, and credit you have already spent is not refundable. 👉 [Open the marketplace and apply both filters](https://cloud.vast.ai/?ref_id=893641)

## What the platform protects, and what the host controls

Vast's own security documentation draws a line that most "is Vast.ai safe" answers skip: the platform protects you from other renters, and the host decides how well you are protected from the host.

**Enforced by Vast**

- Tenant isolation runs on unprivileged Docker containers with separate namespaces and cgroups, plus network, filesystem and process isolation. The documentation puts it plainly: "Clients are isolated in unprivileged Docker containers and only have access to their own data."
- Console and API traffic is encrypted with TLS 1.2+, SSH is encrypted by default, and Jupyter runs over HTTPS with a self-signed certificate.
- Deleting an instance destroys its data immediately. Stopping one does not; the disk stays intact and copyable.
- SOC 2 Type 2 is complete, with the report available under a signed NDA. The SOC 3 report is available on request. HIPAA-covered workloads are supported on the Secure Cloud tier, and qualifying customers can sign a BAA.
- Account-level controls include API key authentication, role-based access internally, a vulnerability bounty program, and a public Trust Center. Vast states it has had no major security incidents since launching in 2018.

**Set by the individual host**

- Physical access to the machine. The FAQ says "Tier 4 datacenters have extensive physical and operational security" and, on the same page, "Individual hosts may have less formal security measures."
- Storage price, which keeps billing after you stop an instance.
- Bandwidth price, charged per byte in both directions.
- Reliability, meaning whether the box stays up long enough to finish your job.
- Maximum rental duration, which can be shorter than your training run.

## Rental types, and what a GPU actually costs right now

Vast has no S/M/L plans. The closest thing to a price list is the live marketplace, where hosts list individual machines and set their own rates. Prices move hourly, so treat both tables below as dated snapshots rather than quotes.

| Rental type | How it is priced | Can it be interrupted? | Fits |
| --- | --- | --- | --- |
| On-demand | Fixed host rate, billed per second while running | No | Jobs you cannot checkpoint |
| Interruptible | You bid at or above the host's floor | Yes, by a higher bid or an on-demand renter | Batch work with checkpoints |
| Reserved | Prepay an on-demand instance for a longer term, discount up to 50% | No | The same box for weeks or months |

👉 [Compare on-demand, interruptible and reserved offers side by side](https://cloud.vast.ai/?ref_id=893641)

Marketplace read, December 3, 2026, 16:20 UTC:

| GPU | Lowest listing | Typical (median) | Suits |
| --- | --- | --- | --- |
| RTX 4090 | $0.28/h | **$0.47/h** | Image models, 30B-class LLMs at 4-bit |
| RTX 5090 | $0.39/h | **$0.67/h** | The same work with more headroom |
| H100 SXM | $1.73/h | **$3.03/h** | Large fine-tunes, multi-GPU training |

The "lowest" column is close to useless for planning. Those listings can sit on a host with a poor uptime record, a $40/TB bandwidth rate, or a maximum duration measured in hours. The median is the number worth budgeting against. For context on how fast the market moves, the RTX 4090 median was $0.36 on July 29, 2026; the H100 SXM median jumped from $1.60 on November 17 to $3.33 the next day, and only eight single-GPU on-demand H100 SXM listings existed on November 27.

👉 [Check today's live GPU list before you budget](https://cloud.vast.ai/?ref_id=893641)

## Secure Cloud is the safer tier, and it is a small slice of the market

Secure Cloud is the tier Vast built for regulated industries. Datacenter partners must run in professionally managed facilities, operate at least five GPU servers with flagship-class hardware, sign a Data Processing Agreement, and pass due diligence on facility security, ownership and business identity. The physical checklist covers biometric or badge access, video surveillance retained 90+ days, fire detection and suppression, redundant power and climate control, and annual testing of environmental systems.

On certifications, the compliance page lists ISO 27001, ISO 20000-1, ISO 22301, ISO 14001, SOC 1 Type 2, SOC 2 Type 2, SOC 3, HIPAA, HITRUST, PCI DSS and NIST frameworks as credentials partners "may include," then states that ISO 27001 or SOC 2 are "encouraged" but "not strictly required." An earlier Vast blog post claimed every Secure Cloud datacenter provider holds a minimum of ISO 27001. The compliance page is the newer and more detailed statement, so treat the certification as common rather than guaranteed.

The practical catch is supply. In a November 18, 2026 read of 347 RTX 3090, 4090 and 5090 offers, only **11.8%** came from datacenter hosts (11.7% on November 3). Turning on the "Secure Cloud (Only Trusted Datacenters)" filter removes most of the cheap listings, and the ones that remain usually cost more than the marketplace median.

Machine verification is a separate axis. The same read found 213 verified machines, 78 unverified and 56 marked deverified. Unverified offers are hidden by default because they are typically new machines Vast's team has not tested. Verified is the minimum bar; it is not a security certification.

## The two fees that decide your real bill

The GPU hourly rate is the number on the listing. Storage and bandwidth are the numbers that arrive later.

**Storage keeps billing while the instance is stopped.** Vast's billing FAQ says it directly: "You are still charged storage costs for stopped instances." The pricing page adds that storage is billed continuously while the instance exists, regardless of running state, and is typically *higher* for stopped instances than running ones. The November 18 read put the median at **$0.20/GB/month**, with the top decile at $0.67/GB/month and above. A 100GB instance parked for a month costs **$20 to $67** without a single second of compute. Stopping does not end the meter; only destroying the instance does, and Vast notes that destroyed instances have all data permanently deleted.

**Bandwidth is priced by each host, per byte sent and received.** In the same November 18 read, the median download rate was **$3.91/TB** and upload **$4.04/TB**. One offer in ten charged $39.06/TB or more to download, with the highest at $52.08/TB, and only 2.6% of hosts offered free upload. A November 3 read of 512 offers found the same shape: most hosts cheap, a handful extreme.

Run the arithmetic before you pull weights. At $39/TB, downloading a 30GB model costs about $1.17, and at $10/TB about $0.30. A 100GB video model at $40/TB costs $4 before the first frame renders. On a large dataset, that line item can exceed the GPU time. One host explained on Reddit that the fee exists because some tenants saturate the connection for days and degrade the machine for everyone else, which is a fair reason and still a cost you pay.

## Interruptible instances save less than the marketing says

Vast's pricing documentation says interruptible rentals are "often 50%+ cheaper than on-demand." On November 18, 2026, the RTX 4090 interruptible median was $0.39 against a $0.47 on-demand median, roughly 18% off. Across the whole marketplace on November 27, the median interruptible saving across 56 GPUs was **21%**. The 50–80% figure exists in the docs, but the typical listing does not deliver it.

Interruptible also means what it says: "Can be stopped by higher bids," and running processes die with the instance. Use it for jobs that write checkpoints on a schedule. Use on-demand for anything with a deadline you cannot restart.

## Vast.ai vs Runpod, with the dates attached

| Card | Vast.ai typical on-demand | Runpod Secure Cloud |
| --- | --- | --- |
| RTX 4090 | $0.47/h (Dec 3, 2026) | $0.89/h (Nov 18, 2026) |
| RTX 5090 | $0.67/h (Dec 3, 2026) | $1.39/h (Nov 18, 2026) |
| H100 SXM | $3.03/h (Dec 3, 2026) | $4.39/h (Nov 18, 2026) |

The comparison is not quite like for like. Runpod's Secure Cloud rate is fixed and published, and every machine sits in a managed datacenter; Vast's median is a marketplace average that includes individual hosts. Runpod's cheaper Community Cloud tier listed an RTX 4090 at $0.34/h on November 18, above Vast's cheapest on-demand 4090 that day at $0.27. That tier no longer accepts new hosts, and popular cards are frequently fully booked, so availability is the constraint there rather than price.

## How to filter hosts before you pay

1. **Verified only.** Unverified machines are hidden by default; leave them hidden.
2. **Reliability 99% or better for anything over an hour.** Every machine starts at 60% and the score reflects historical uptime. The November 18 median was 99.2%, so this filter still leaves you plenty of choice.
3. **Bandwidth under about $5/TB** unless the job transfers a few hundred megabytes. Check the number on the offer card, not the headline network speed.
4. **Storage rate per GB per month.** This is the fee that follows you after you stop.
5. **Maximum rental duration** must exceed your planned run, with margin for a retry.
6. **Datacenter host** if the data is regulated, belongs to a client, or touches health information.
7. **No credentials in the instance**, encryption before upload, and destroy the instance when the work is done.

The listed network speed deserves one warning: it is shared across the whole machine, not dedicated, and the detail only appears when you hover over the number. Trustpilot reviewers in 2026 described renting a "verified" 4× RTX PRO 6000 listed at 2010 Mbps that delivered roughly 1 MB/s, and a Verified RTX 4090 whose transfers collapsed to 10–20 KB/s while they were retrieving a checkpoint. Support told both that bandwidth is shared and not guaranteed, and declined compensation. That is a reliability risk, not fraud, and it is why the bandwidth line on the offer card matters more than the throughput headline.

## Deposits, auto-stop and refunds

The minimum top-up is **$5**, payable by credit card, BitPay or Crypto.com. Billing runs per second from that balance. There is no free trial and no public promo code, so any site offering one is selling something else.

When the balance reaches zero, Vast stops running instances automatically. If a job cannot tolerate that, enable auto top-up and a low-balance email alert before you start.

Refunds cover unspent credit only. The billing documentation is blunt: "After spending credits, there are absolutely no refunds." Unspent credit can be requested through the site chat. Small top-ups until you have found a host you trust is the sensible sequence, and separate accounts per project makes the billing review easier.

## Is Vast.ai a scam? No, but a scam borrowed the name

Search "Vast AI scam" and you will find a South African investment scheme called VAST that collapsed in November 2026, reported by GroundUp on November 2. Its promotional material described Vast.ai as "a legitimate American marketplace where people rent out GPUs," which is accurate and also irrelevant to what the scheme was selling. Vast.ai rents GPU hours. It does not offer investment returns, and no one there will promise you a monthly yield.

The complaints that do attach to Vast.ai are about variance and support, not theft. A January 2026 r/LocalLLaMA thread asking "What's the real price of Vast.ai?" produced answers that match the fee structure above: storage and bandwidth are the extras, and most people who checked found the amounts small. One longer warning focused on something other than money: "the time you spend dealing with the inconsistency of the machines and internet connections." An August 2026 r/vastai thread titled "Why aren't these people banned?" targeted an RTX 5090 host charging $40/TB, and another user said "bonkers upload/download prices" drove them off the platform. A third-party aggregator put the Trustpilot average at 3.8 from 263 reviews in November 2026, a polarised spread where support often gets praised and network performance gets blamed.

## Who should not rent on Vast.ai

- **Anyone using a GPU four hours a day, every day.** At $0.47/h that is about **$56 a month** for compute alone, before storage and bandwidth. A fixed-price provider or a local card starts to win on predictability.
- **Anyone handling client or customer data who will not use Secure Cloud.** Vast's own FAQ says individual hosts may have less formal security measures.
- **Anyone whose job cannot be restarted.** A low-reliability host drops mid-run and interruptible instances can be outbid.
- **Anyone who just wants to chat with a model occasionally.** An instance bills while it exists, stopped or not. A hosted API is simpler and cheaper.

## FAQ

**Can the host see my data?** A determined host with physical access to the machine can, in principle, reach the disk. That is the honest answer. Container isolation keeps other renters out; it does not keep the host out. Encrypt sensitive files before upload and keep keys off the instance.

**Am I charged if I stop an instance?** Yes, storage continues at the host's per-GB rate. Destroy the instance to stop the meter, and accept that the data goes with it.

**Is the $0.28 RTX 4090 real?** It is a real listing, usually on a host with weaker reliability, a high bandwidth rate, or a short maximum duration. Budget on the $0.47 median.

**Can I get a refund?** Only on credit you have not spent, requested through the site chat.

**Does Vast.ai have H100s?** Yes, when hosts list them, but supply is thin. Check the live list before planning an H100 job.

## Before you click rent

Match the tool to the job:

- Checkpointed batch work, hobby models, a fine-tune you can rerun: a Verified host, 99%+ reliability, bandwidth under $5/TB, destroyed when finished.
- Client data, health data, contract work, API keys: Secure Cloud, or a managed provider.
- Daily four-hour sessions: expect roughly $56 a month in compute before fees, and price the alternative.
- Occasional chatting with a model: a hosted API.

Then open the offer card and read three numbers: storage per GB per month, bandwidth per TB, and maximum rental duration. Those decide the bill far more than the hourly rate does.

👉 [Start with a $5 balance and filter for Verified hosts](https://cloud.vast.ai/?ref_id=893641)
