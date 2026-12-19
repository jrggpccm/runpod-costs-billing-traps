# Is Runpod worth it? What a month actually costs, Community vs Secure, and the billing traps behind the hourly price (full price table inside)

Runpod is worth it if you need a specific GPU by the hour and can manage your own storage: an RTX 4090 rents for **$0.89/hr on Secure Cloud** ($0.34/hr on the cheaper Community tier), everything bills by the second with no data-transfer fees, and a hobby month of 40 GPU hours plus 100 GB of storage lands around **$43**. It fits worse if you want guaranteed availability, an uptime SLA, or the absolute lowest hourly rate, and two billing rules around stopped pods and zero balances explain most of the angry reviews you'll find.

> **Quick take:** for short experiments, supervised fine-tuning runs, and bursty inference, Runpod's per-second Pods are one of the easiest ways to get a 4090 or an H100 without a contract. For 24/7 production or regulated data, go in knowing its compliance paperwork has a $3,000/month threshold and its reliability rating sits below the bigger clouds.
> 👉 [check Runpod's current per-hour prices](https://www.runpod.io/pricing?ref=9vs4cwnv)

Runpod is a San Francisco GPU cloud founded in 2022, valued at $1 billion after a $100 million round led by Summit Partners in June 2026 (following an earlier $20 million round from Intel Capital and Dell Technologies Capital). It sells GPU time three ways: per-second Pods, Serverless endpoints that scale to zero, and multi-node Instant Clusters.

## Runpod prices right now: the full table

| GPU | VRAM | Community Cloud | Secure Cloud | Deploy |
| --- | --- | --- | --- | --- |
| RTX A5000 | 24 GB | $0.16/hr | $0.27/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| RTX A6000 | 48 GB | $0.33/hr | $0.69/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| RTX 4090 | 24 GB | $0.34/hr | $0.89/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| RTX 5090 | 32 GB | $0.69/hr | $1.39/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| L40S | 48 GB | $0.79/hr | $1.09/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| A100 SXM | 80 GB | $1.39/hr | $2.19/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| RTX Pro 6000 | 96 GB | $1.69/hr | $2.69/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| H100 SXM | 80 GB | $2.69/hr | $4.39/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| H200 | 141 GB | $3.59/hr | $5.29/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| B200 | 180 GB | $5.98/hr | $8.99/hr | [ deploy](https://www.runpod.io/pricing?ref=9vs4cwnv) |

Pod prices from Runpod's pricing page, marked "Updated December 3, 2026" and checked December 9, 2026. A capture of the same page on December 9 also listed a B300 at $6.94 Community / $9.29 Secure, and the console adds newer cards above B200. All Pods bill per second with no data ingress or egress fees, and you need at least one hour of credit for your chosen setup before an on-demand Pod starts.

Three things the table doesn't show:

- **Community prices are "from" rates on a shrinking tier.** Runpod no longer accepts new Community hosts, popular cards sell out by data center, and organization accounts can only deploy to Secure Cloud. Treat the Community column as a maybe.
- **A listed price doesn't mean a free card.** If your GPU is sold out everywhere, "Deploy when available" queues the Pod until one frees up.
- **There's a same-price swap worth knowing:** an H100 SXM on Community and an RTX Pro 6000 on Secure both cost $2.69/hr. If your model fits in 96 GB on one card and you care about the machine staying up, the Secure Pro 6000 is the better risk at identical cost.

## What a month of Runpod actually costs

Hourly rates are only half the bill; storage and usage pattern decide the rest.

**A hobby month** (40 GPU hours on a Secure RTX 4090, 100 GB network volume): 40 × $0.89 = $35.60, plus 100 GB × $0.07 = $7.00, so about **$43/month**. If you instead leave your models on a stopped Pod's volume disk, the stopped rate doubles to $0.20/GB/month and the same month costs roughly **$55**. That doubling is the single most common source of "why is my bill higher than I calculated" posts.

**A work month** (8 hours/day × 22 days = 176 GPU hours, storage excluded, list price × hours):

| GPU | Community Cloud | Secure Cloud |
| --- | --- | --- |
| RTX 4090 | $59.84 | $156.64 |
| RTX Pro 6000 | $297.44 | $473.44 |
| H100 SXM | $473.44 | $772.64 |

For a one-off fine-tuning month of 100 hours on an H100, a comparison read on November 4 (against the pricing page as of October 28, before two November increases) put Runpod Community at **$199** (H100 PCIe at $1.99/hr), Runpod Secure at **$289**, Vast.ai around **$285** at its H100 PCIe median listing, Lambda at **$329**, Modal around **$395** for GPU time alone, and Replicate at **$549**. Runpod raised list prices twice after that read, so its current Secure figures run higher; the marketplace numbers move daily too.

## The billing rules that generate most Runpod complaints

These live in the help center and billing docs rather than on the pricing page, and they're where the "hidden fee" stories come from:

- **Stopped pods still bill storage.** A volume disk costs $0.10/GB/month while running and **$0.20/GB/month while stopped**. Runpod's own help center states: "Stopped pods continue to incur storage charges at $0.20 per GB per month." A 200 GB volume parked for a month costs $40. The container disk is wiped and free when the Pod stops.
- **A zero balance kills your pods and your data.** When your balance hits $0, every Pod stops. Pods without a network volume are terminated and the data is gone for good; network volume data survives. Runpod's docs tell you to back up critical data elsewhere.
- **Credits are non-refundable.** Per Runpod's billing docs, deposited credits can't be refunded or withdrawn, there's no free tier or trial, billing runs every 5 minutes, and unused running resources are not waived or reimbursed.
- **Default spend cap: $80/hour across all resources.** Fine for one GPU, but a multi-GPU H100 or B200 setup hits it fast until support raises your tier.
- **Auto-pay turns off permanently after the 10th failed attempt**, so fix your card before a long run.
- **One softener:** new accounts that top up $10 and sign up with Google get a random $5–$500 bonus credit ($5 flat in Europe).

Four settings prevent nearly every billing horror story: attach a network volume (Secure Cloud only) to anything you care about, turn on low-balance alerts or auto-pay before long jobs, **Terminate** pods you're done with instead of just stopping them, and check the live console price before deploying, since list prices have been moving.

👉 [see Runpod's storage rates and billing rules before your first deploy](https://www.runpod.io/pricing?ref=9vs4cwnv)

## Serverless or Pods?

Serverless workers cost more per hour but scale to zero between requests, and you're billed for cold starts (model loading into memory) plus a 5-second idle window after each request. Runpod claims its FlashBoot caching gets cold starts under 200ms; that's a vendor figure, so treat it as a best case.

The per-hour numbers have shifted with the November price changes, so each one needs its date:

- December 9 read: the 96 GB tier costs **$3.69/hr on Serverless vs $2.69/hr for a Secure Cloud Pod**. Serverless wins if your workers are busy less than about 73% of an always-on Pod's hours (2.69 ÷ 3.69). Spiky inference clears that easily; a batch job running all day doesn't.
- November 4 read: H100 flex workers were **$5.39/hr** against a $2.89 Secure Pod, so Serverless only paid off below roughly 54% utilization (about 13 hours/day).
- A September read recorded H100 Serverless at $4.79.

The pattern is consistent even if the numbers moved: bursty traffic favors Serverless, steady load favors a Pod. Two newer options round out the picture: Flash, an open-source Python SDK that deploys a function without a Dockerfile, and Public Endpoints (beta) exposing ready-made models like Qwen3, Wan, and Kling billed per use. More than 60 Serverless workers requires a support request.

👉 [compare Pod and Serverless rates in one place](https://www.runpod.io/pricing?ref=9vs4cwnv)

## Community Cloud or Secure Cloud?

The decision rule is simple: if the job is restartable and you can tolerate a machine vanishing without notice, Community Cloud halves the bill. If the Pod holds state, serves users, or you'd be annoyed to lose an afternoon, pay for Secure.

Community runs on third-party peer hosts with variable reliability, doesn't support network volumes at all, and Runpod has stopped accepting new hosts, so existing capacity is what you get. Secure runs in T3/T4 data centers whose partners hold SOC 2, ISO 27001, and PCI DSS certifications, and it's what Runpod's own docs recommend for production and sensitive data. If your reason for choosing Community is purely price and your model fits a single card, check the Secure RTX Pro 6000 first; at $2.69/hr it matches the Community H100 with far less risk.

## Why Runpod got more expensive in November

Runpod's list prices rose twice in November 2026 (November 12 and 25). One r/RunPod user tracked the RTX 5090 going "$0.9 → $1.20 → $1.40" during the month, and Runpod's own blog (updated November 17) says "Rental contract pricing has climbed roughly 40% since October," attributing it to a GPU supply squeeze. The December 3 price page now lists the 5090 at $0.69 Community / $1.39 Secure. So if you're comparing against a review written before November, expect the Secure column to be higher than what you read. Older savings plans have been discontinued; only sales-negotiated reservations remain.

## Reliability: what ClusterMAX and users say

SemiAnalysis's ClusterMAX 3.0 (September 23, 2026) placed Runpod in its new **Participation Ribbon** tier, below Bronze, describing such providers as doing the bare minimum to get by. On the test cluster, a network link failure wasn't caught by any health check and drivers and firmware were out of date. The same review praised Runpod's fast provisioning and how quickly the team improved the dashboard after feedback.

User ratings are sharply split. Trustpilot currently shows **3.5/5 from nearly 400 reviews (60% five-star, 22% one-star)**; a September read recorded 3.8/5 from 315 reviews. Five-star reviews center on per-second billing, cheap GPUs, a simple interface, and an easy API. One-star reviews center on pods that fail or crash while still billing, credits burned with nothing to show, listed cards that turn out to be unavailable, and storage surprises.

Reddit echoes both sides. "It has become impossible to find an available GPU" (r/RunPod, October 2026) matches the sold-out-by-datacenter reality. "Runpod is basically unusable" (r/StableDiffusion, August 2026) came from a user burning billed GPU time on waiting and downloads; a network volume fixes the re-download half of that. A new user who couldn't get a Pod running after loading $10 posted under "RUNPOD IT'S A SCAM," and a reply appearing to be from Runpod's team compensated credits through a support ticket. Support itself is polarized in reviews: some users report instant refunds, others got brushed off with "try a new pod." Tickets go through the dashboard's Help and Resources → Support, the help center login is separate from your console account, and the site footer lists +1 (888) 478-6012.

## Security and compliance

Runpod's compliance page (updated September 13, 2026) lists a completed SOC 2 Type II audit covering a six-month observation period (report available via the Trust Center under NDA), SOC 3, and an ISO/IEC 27001:2022 certificate (RUN-ISMS-20260827, issued by Sensiba LLP, valid August 27, 2026 through August 26, 2029). The ISO certificate covers the management system, not individual products. Each pod or worker runs in its own container in a multi-tenant environment, and Runpod's terms bar hosts from inspecting your pod data. Enterprise contracts can add a 99.99% uptime SLA.

The catch for regulated workloads: Runpod maintains HIPAA and GDPR programs and offers a Security & compliance filter for eligible GPUs, but a BAA, DPA, or custom contract terms are only signed for customers committing **$3,000/month or more** (per its help center, updated March 20, 2026). Below that threshold, keep regulated data off the platform entirely, and off Community Cloud in any case.

👉 [read Runpod's compliance page and request the audit reports](https://www.runpod.io/legal/compliance?ref=9vs4cwnv)

## Runpod vs Vast.ai, Modal, Lambda and Replicate

For an H100-class hour, current figures from each provider's own pricing:

| Provider | H100-class rate | Model | Worth knowing |
| --- | --- | --- | --- |
| Runpod | $2.69 Community / $4.39 Secure (SXM, Dec 9) | Per-second Pods, Serverless, clusters | No egress fees; storage rules above apply |
| Vast.ai | from $2.53, median $2.85 (PCIe, Nov 4); RTX 4090 around $0.47 (Dec 10) | Open marketplace, hosts set prices | Rates move daily; quality varies by host |
| Lambda | $3.29/GPU/hr single PCIe; $3.99/GPU-hr on 8-GPU nodes | Contract-free data center instances | Simpler lineup, higher floor |
| Modal | ~$3.95/hr | Serverless from Python, no containers | CPU and memory billed separately; $30 monthly Starter credit |
| Replicate | $5.49/hr ($0.001525/sec) | Run hosted models behind an API | Highest rate here, least setup |

Translated to a 100-hour H100 fine-tuning month (November 4 read, before Runpod's increases): Runpod Community $199, Vast.ai about $285, Runpod Secure $289, Lambda $329, Modal about $395, Replicate $549. The practical split: throwaway compute at the lowest price leans toward Vast; something that must keep running, or bursty inference that scales to zero, is where Runpod earns its premium over the marketplace.

## Is Runpod worth it for you?

By situation:

- **A few hours of experiments or a supervised training run** → yes. Per-second billing means a 20-minute test costs 20 minutes; Community Cloud if it's restartable, Secure if not.
- **Bursty inference** → yes, via Serverless, as long as utilization stays under the breakeven point for your tier.
- **Steady all-day batch jobs** → a Pod, not Serverless.
- **Multi-week large-scale training, or you need an SLA and committed capacity** → look at CoreWeave- or Nebius-class providers instead.
- **Absolute lowest hourly price and you'll gamble on hosts** → Vast.ai's marketplace, roughly half Runpod's Secure rate on consumer cards.
- **Python-first teams that hate Docker** → Modal.

Before you commit, do four things: top up enough credit (an on-demand Pod needs at least one hour's worth), attach a network volume on Secure Cloud for anything you'd hate to lose, switch on low-balance alerts or auto-pay, and plan around popular cards selling out by using the availability queue.

👉 [pick your GPU on Runpod's pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv)
