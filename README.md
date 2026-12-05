# VPSDime benchmarks: how fresh is the newest public trial, what the CPU grades actually measure, and which numbers you can trust (full plan list with prices)

VPSDime's newest published benchmark of a single plan is dated 30 May 2023. It was run on the $7/month 6GB Linux VPS from Piscataway, New Jersey, on Ubuntu 22.04.2, and nothing newer has appeared for any individual VPSDime plan since.

The detailed scores that are public come from an earlier run of the same plan, in October 2021. In that trial, sustained CPU endurance, sysbench multi-thread and memory read all landed below the all-provider median. The most recent cross-provider page, published 2 November 2026, gives VPSDime a consistency score of 53, against a 65 threshold the same page defines as high consistency.

That is the whole public record. What follows separates the numbers you can lean on from the ones that will mislead you if you quote them out of context, plus the current plan list and prices so you can see what the benchmarked plan actually costs today.

> **Quick pick:** the only VPSDime plan with any public benchmark trail is the $7/month 6GB Linux VPS, currently listed at 4 vCPU, 6 GB RAM and 30 GB NVMe. Start there if you want to reproduce the numbers on your own workload. 👉 [Check the current price of the 6GB plan](https://vpsdime.com/a/4877)

## The current plan list, since the benchmarks cover exactly one of these

VPSDime sells four families: Linux VPS, Premium VPS, Windows VPS and Storage VPS. Prices below are monthly in USD, and third-party listings show them renewing at the same rate rather than jumping after the first term. VPSDime's own pre-sales FAQ names the 4 GB Linux VPS at $5/month as the entry plan, and its Premium VPS page describes the $20 and $40 tiers directly, so those three price points are corroborated on VPSDime's own pages.

**Compute plans**

| Plan | vCPU / RAM | Disk | Price/month | Order |
| --- | --- | --- | --- | --- |
| Linux VPS 4GB | 2 / 4 GB | 20 GB NVMe | $5.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 6GB | 4 / 6 GB | 30 GB NVMe | $7.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 12GB | 4 / 12 GB | 60 GB NVMe | $14.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 18GB | 4 / 18 GB | 90 GB NVMe | $21.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 24GB | 4 / 24 GB | 120 GB NVMe | $28.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 30GB | 4 / 30 GB | 150 GB NVMe | $35.00 | [ order](https://vpsdime.com/a/4877) |
| Linux VPS 36GB | 4 / 36 GB | 180 GB NVMe | $42.00 | [ order](https://vpsdime.com/a/4877) |
| Premium VPS 4GB | 1 / 4 GB | 60 GB NVMe | $20.00 | [ order](https://vpsdime.com/a/4877) |
| Premium VPS 8GB | 2 / 8 GB | 120 GB NVMe | $40.00 | [ order](https://vpsdime.com/a/4877) |
| Premium VPS 12GB | 3 / 12 GB | 180 GB NVMe | $60.00 | [ order](https://vpsdime.com/a/4877) |
| Windows VPS 6GB | 2 / 6 GB | 50 GB NVMe | $15.00 | [ order](https://vpsdime.com/a/4877) |
| Windows VPS 8GB | 4 / 8 GB | 100 GB NVMe | $20.00 | [ order](https://vpsdime.com/a/4877) |
| Windows VPS 12GB | 5 / 12 GB | 150 GB NVMe | $30.00 | [ order](https://vpsdime.com/a/4877) |
| Windows VPS 16GB | 6 / 16 GB | 200 GB NVMe | $40.00 | [ order](https://vpsdime.com/a/4877) |
| Windows VPS 32GB | 8 / 32 GB | 400 GB NVMe | $80.00 | [ order](https://vpsdime.com/a/4877) |

**Storage plans**

| Plan | vCPU / RAM | Disk | Price/month | Order |
| --- | --- | --- | --- | --- |
| Storage VPS 100GB | 1 / 1 GB | 100 GB HDD | $3.33 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 250GB | 2 / 2 GB | 250 GB HDD | $5.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 500GB | 4 / 2 GB | 500 GB HDD | $7.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 750GB | 4 / 2 GB | 750 GB HDD | $11.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 1000GB | 4 / 2 GB | 1000 GB HDD | $14.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 2000GB | 4 / 2 GB | 2.0 TB HDD | $28.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 3000GB | 4 / 2 GB | 2.9 TB HDD | $42.00 | [ order](https://vpsdime.com/a/4877) |
| Storage VPS 4000GB | 4 / 2 GB | 3.9 TB HDD | $56.00 | [ order](https://vpsdime.com/a/4877) |

Check the cart before paying. Prices and stock move, and the plan names used by benchmark sites ("6GB $7") are shorthand for what the order page calls Linux VPS 6GB. 👉 [See VPSDime's current plan list and prices](https://vpsdime.com/a/4877)

## Everything that has actually been measured

| Plan | Date | Test | Result | Reference point |
| --- | --- | --- | --- | --- |
| 6GB $7 | Oct 2021 | Endurance, 24h CPU (ops/hour) | 5,579, grade E | 11,856 median |
| 6GB $7 | Oct 2021 | Sysbench multi-thread (ops/sec) | 1,253, grade E | 3,159 median |
| 6GB $7 | Oct 2021 | Sysbench memory read (MiB/sec) | 16,267, grade D | 17,886 median |
| 6GB $7 | Oct 2021 | Raw CPU Power, composite | grade B | A best, F worst, evenly spread |
| Premium KVM 8gb | Geekbench 4.0.4 | Single / multi-core | 3,185 / 5,921 | not comparable to Geekbench 6 |
| 6GB $7 | 30 May 2023 | Web, sysbench, endurance, remote timing | run confirmed | Ubuntu 22.04.2, Piscataway NJ |
| All plans | 2 Nov 2026 | Consistency score | 53 | 65 = high consistency |

The 2023 run is the one that matters most for a buying decision, and its per-test scores sit behind the trial itself rather than in the summary data that's publicly indexed. What is verifiable is the date, the OS, the location and the fact that it covered web response, sysbench, endurance and remote timing.

To make sense of the grade letters: the endurance test pushes the CPU hard for 24 straight hours and reports throughput in ops per hour with a coefficient of variation, so a low number means the plan did less work per hour, not that it crashed. The web test runs a database-heavy application locally and records response time plus the maximum request rate before timeouts. Network transfers use multiple files, 10 threads, at least 10 seconds at full speed, repeated three times with the fastest run reported.

## How to read these numbers without being misled

**Geekbench 4 scores don't line up with Geekbench 6.** The 3,185 single-core and 5,921 multi-core figures come from Geekbench 4.0.4 on a QEMU guest with an Intel Xeon E5-2643 at 3.30 GHz, two cores and 7.79 GB of RAM. Geekbench reworked its scoring between major versions, so these numbers are on a different scale from any Geekbench 6 chart you'll see today. Put 3,185 next to a modern Geekbench 6 result and you'll draw a conclusion the data doesn't support. The Ubuntu 16.04.2 install dates the machine too, since that point release shipped in 2017.

**A composite grade of B doesn't mean the plan scored B across the board.** The Raw CPU Power grade is weighted across three metrics, and in that same October 2021 trial those three individual metrics graded E, E and D. Endurance came in at 47% of the all-provider median, sysbench multi-thread at 40%, memory read at 91%. If you quote "grade B" alone, you're describing a plan as roughly average when the underlying tests put it well below average on two of three. Quote the numbers or quote nothing.

**The gap between the data and today is the biggest caveat.** A 2021 trial describes a 2021 host node, kernel and virtualization stack. The 2023 trial describes 2023. Neither tells you what a new order gets in 2026, and VPSDime publishes nothing plan-level in between.

**Consistency 53 is a spread measure, not a verdict.** The comparison page defines scores above 65 as high consistency, meaning servers of the same type behave similarly across many trials and plans. VPSDime at 53 falls short of that line, so two VPSDime servers of the same plan may differ more than you'd like. It doesn't mean the servers are slow, and it doesn't mean they fail.

**Zero is not a fast time.** The same page reports instance creation times, and VPSDime's sample count is 0 with an average and median of 0s. That's missing data, not instant provisioning. Vultr's sample of 12 runs averaged 77 seconds with a 60-second median, which at least gives you a realistic baseline for what a provisioned instance takes.

**The disk numbers floating around are unlabeled.** A search summary shows 4K random read at 289.45 MiB/s and mixed read-write at 82.84 / 55.23 MiB/s for Vpsdime, with average latency around 0.05 ms. No plan name, no test date, no sysbench version. Treat it as a lead worth checking yourself, not as VPSDime's disk performance.

## Premium is the tier with guarantees and no public benchmarks

VPSDime's Premium line is sold on a different promise from the $7 Linux plans. The company's Premium VPS page describes CPU pinning, where your virtual cores are bound to specific physical cores no other VPS can touch, memory handed out as dedicated virtual DIMMs, and NVMe I/O with enforced minimum and maximum limits. The $20/month tier is described as one equal "slice" of a host server, and the $40/month tier as two slices combined.

None of that shows up in the public benchmark record. The Geekbench 4 run labelled "Premium KVM 8gb" shows a 2-core, 7.79 GB machine, which fits the current Premium 8GB spec of 2 cores, 8 GB and 120 GB NVMe at $40/month. But that run used Geekbench 4 on Ubuntu 16.04.2, so it says next to nothing about the pinned-core setup as sold now. If guaranteed isolation is why you're considering VPSDime, you're buying on the architecture description, not on test data.

## VPSDime vs Vultr on the one number both appear in

The comparison page published on 2 November 2026 is the most recent cross-provider data available, and it has a hole in it. Its plan table and its grade table both list twelve Vultr plans and no VPSDime plan, which is why you won't find per-plan VPSDime grades anywhere on that page. The only VPSDime figure it reports is the consistency score.

| Metric | VPSDime | Vultr |
| --- | --- | --- |
| Consistency score | 53 | 63 |
| Backups | Yes | Yes |
| Block storage | No | Yes |
| Object storage | No | Yes |
| Load balancer | No | Yes |
| DDoS protection | No | Yes |
| Hourly billing | Yes | not listed on the page |
| SSH key setup | Yes | not listed on the page |
| Data centers | 31 across 5 continents | not listed on the page |

Vultr's twelve plans on that page run from $10.00/month (Regular 2GB, 1 core, 55 GB disk, 2000 GB transfer) to $110.16/month (VX1 GP 4C 16G 240S, 4 cores, 16 GB, 240 GB disk, 6000 GB transfer), with a cluster in the $24 to $55 range. Their grades are mixed: the $55.48 VX1 plan scores A for stability and A for disk IO, the $10 Regular 2GB scores E for web performance and F for raw CPU, and the $48 High Performance 8GB takes a C for raw CPU with a B for stability.

Both providers sit under the 65 high-consistency threshold, VPSDime further below it. On features the split is clean, and it's the part of this comparison that should drive most decisions.

## Who VPSDime fits, and who it doesn't

It fits you if you want a cheap Linux box with a known plan name and a small, fixed monthly cost, and you're willing to run your own sysbench and fio before you trust it with anything important. The $5 4 GB entry plan and the $7 6 GB plan are priced low enough that a one-month test costs less than the time you'd spend reading reviews.

It doesn't fit if you need block storage, object storage, a load balancer or DDoS protection. VPSDime's feature table answers No to all four. Those are infrastructure features you can't bolt on later from inside the VPS.

It also doesn't fit if recent, third-party-verified performance data is part of how you justify a purchase. The public trail stops in May 2023.

## Before you order

Five things to confirm on the order page, because none of them are settled by benchmark data:

1. **Current price and billing cycle.** Monthly prices are listed as renewing at the same rate, but confirm that in the cart rather than trusting a listing.
2. **Refund window.** Third-party plan listings show a 3-day refund period. That's short. Verify it before paying, and don't plan on a 30-day escape hatch.
3. **Data center location.** Piscataway, New Jersey is on record from the 2023 trial, and the comparison page counts 31 data centers across 5 continents. Moving a VPS later costs a $4 fee, and your IP changes with the location, so pick right the first time.
4. **Bandwidth overage.** You get warning emails at 75% and 100% of your allowance. If you haven't added traffic or upgraded within 24 hours of hitting 100%, the VPS is suspended until you do or until the allowance resets on the 1st.
5. **Payment method.** Bitcoin and USDT are accepted alongside cards, and account credit works for prepaying 1 to 24 months. If you're paying a $5 invoice in crypto, fund account credit in one larger payment, since many wallets won't send small amounts.

👉 [Start with the $7 6GB plan and confirm the current terms at checkout](https://vpsdime.com/a/4877)

## The decision, in one pass

Running something light and want to verify performance yourself? Take the $7 6GB Linux VPS, which is the only plan with any public benchmark history, and run your own tests in the first month. The numbers you generate will be more useful than a 2021 trial.

Need block storage, object storage, a load balancer or DDoS protection? VPSDime says No to all four, so look at a provider whose feature table says Yes.

Want the pinned-CPU isolation described on the Premium page? Budget $20 to $60/month and accept that you're buying on the architecture write-up, since no public benchmark covers the Premium line.

Need benchmark data from this year? It doesn't exist for VPSDime. Anyone quoting a current VPSDime score should be able to show you the trial date, and if they can't, the number is older than it looks.
