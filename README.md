# ColoCrossing Cloud VPS pricing: which of the six plans is enough, what cPanel and backups add to the bill, and what happens if you want a refund

ColoCrossing sells six monthly Cloud VPS plans, from $3.95 for 1 GB of RAM to $45 for 16 GB, all of them with 20 TB of transfer on a 1 Gbps port. Most people should buy the 2 GB at $6.95 or the 4 GB at $13.95 and stop reading the spec sheet. The $3.95 entry plan is real and orderable, but the number at the top of the pricing page is not the number on your invoice once cPanel or backups go into the cart, and there is no published refund window behind any of it.

> **Quick pick:** one small WordPress site or a static site fits the 2 GB plan at $6.95/mo. A control panel, several sites and a database need the 4 GB at $13.95/mo. Both bill monthly, both can be resized after purchase, and neither depends on a money-back guarantee that ColoCrossing doesn't publish.
>
> 👉 [See the current plan list and prices](https://cloud.colocrossing.com/aff.php?aff=2350)

## All six ColoCrossing Cloud VPS plans

Prices below are the monthly rates shown on ColoCrossing's own VPS pages and product pages. Every plan includes 1 IPv4, a 1 Gbps port and 20 TB of monthly transfer, so the only things that change are RAM, vCPU count and SSD space.

| Plan | RAM · vCPU · SSD | Bandwidth · Port | Price (monthly) | Order |
| --- | --- | --- | --- | --- |
| 1 GB | 1 GB · 1 vCPU · 25 GB SSD | 20 TB · 1 Gbps | **$3.95/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 GB | 2 GB · 2 vCPU · 50 GB SSD | 20 TB · 1 Gbps | **$6.95/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 4 GB | 4 GB · 3 vCPU · 100 GB SSD | 20 TB · 1 Gbps | **$13.95/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 8 GB | 8 GB · 4 vCPU · 165 GB SSD | 20 TB · 1 Gbps | **$24.95/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 12 GB | 12 GB · 6 vCPU · 200 GB SSD | 20 TB · 1 Gbps | **$39.00/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 16 GB | 16 GB · 8 vCPU · 330 GB SSD | 20 TB · 1 Gbps | **$45.00/mo** | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |

Two notes on that table. ColoCrossing's pages present these as monthly "starting from" prices; there is no annual rate published on the plan pages, so if you want to prepay a year you have to look at what the checkout offers. And at the time of writing the 12 GB and 16 GB entries on the official product page showed **0 Available**, meaning you could not complete an order for either. Treat the top two rows as "available when in stock," not as plans you can build a migration around.

## What the $3.95 doesn't include

cPanel is a paid add-on and it costs more than the server it runs on. The official licence tiers are $23/mo for Solo (1 account), $27/mo for Admin (1–5 accounts), $42/mo for Pro (6–30), $55/mo for Plus (31–50) and $64/mo for Premier (51–100). Put Solo on the 4 GB plan and you're at $36.95 before backups, with $23 of that being a licence for a single account.

Backups are separate too, and the tiers differ more than the prices suggest:

- **Daily, $10/mo.** Incremental, three-day retention, up to 5 restores per month.
- **Weekly, $5/mo.** Incremental, retains the last two days, up to 5 restores per month.
- **Manual/Snapshot, $2/mo.** Three manual backups per month, one copy kept, a new backup overwrites the old one, up to 5 restores per month.

Add it up and the real monthly cost of a small cPanel box looks like this: 4 GB plan $13.95 + cPanel Solo $23 + Daily backups $10 = **$46.95/mo**. Stack the cheapest plan instead and you get 1 GB + cPanel Solo = **$26.95/mo**, where the licence is almost six times the price of the VPS.

If you don't need cPanel, skip all of it. The Virtualizor control panel that comes with the VPS handles reboots, OS reinstalls, ISO mounts and root access, and it's included. Plenty of buyers pay $23 a month for cPanel out of habit when a $0 panel plus a $13.95 server would do the same job.

## No refund, no trial, and an SLA without numbers

ColoCrossing advertises a 100% network and uptime SLA. What it does not publish is the credit schedule that would tell you what a missed hour is worth, so the SLA functions as a statement of intent rather than a calculable guarantee.

There is also no free trial and no published money-back guarantee for Cloud VPS. Independent VPS directories that track provider terms list "Money-back: None published" against ColoCrossing, and that matches what the site itself shows. The practical consequence: your first order is the test, so make the first order a monthly one. A $6.95 month tells you more about the network, the disk speed and the support queue than any review can, and it costs less than a single cPanel licence.

Support runs 24/7 by phone at 1-800-518-9716, with sales staffing 24/7/365 as well. That suits people who want a human on the line during an outage; it doesn't replace an unmanaged server's need for you to know your way around a shell.

👉 [Start with a monthly 2 GB or 4 GB plan and test it for a month](https://cloud.colocrossing.com/aff.php?aff=2350)

## Which plan fits which job

The per-gigabyte maths is worth knowing before you pick, because the curve isn't flat: $3.95 per GB of RAM on the 1 GB plan, $3.48 on 2 GB, $3.49 on 4 GB, $3.12 on 8 GB, $3.25 on 12 GB, $2.81 on 16 GB.

- **Static site, small blog, monitoring bot, personal VPN relay:** the 1 GB at $3.95. The constraint you'll hit first is the 25 GB SSD, not the RAM or the transfer.
- **One to three WordPress installs with MySQL:** the 2 GB at $6.95. Two vCPUs and 50 GB of disk is the smallest configuration that doesn't need constant pruning.
- **A control panel, multiple sites, a small API or staging environment:** the 4 GB at $13.95. Three vCPUs and 100 GB of SSD.
- **Anything that needs headroom for a build process, a search index or a busy database:** the 8 GB at $24.95, which is the cheapest per gigabyte of the three mid tiers and the sensible ceiling for a single VPS.
- **12 GB and 16 GB:** priced at $39 and $45, and both showed 0 Available on the product page when checked. Confirm stock before you plan around either.

The 20 TB transfer allowance is not the limit that matters for most buyers. A website that pushes 20 TB in a month is saturating a large share of a 1 Gbps port continuously, and long before that happens you'll be out of disk or CPU on a 1 or 2 vCPU plan. Size for disk and cores, not for bandwidth.

## When a dedicated server is the cheaper answer

ColoCrossing's own dedicated line undercuts its high-end VPS. The Intel Xeon E3-1240v3 with 32 GB of RAM, a 1 TB SSD, 40 TB of transfer and a 1 Gbps port is **$34.95/mo**. That is $10 less than the 16 GB VPS at $45, with double the memory and dedicated cores.

The trade-off is deployment time. VPS instances deploy instantly; dedicated hardware averages 12 to 24 hours. If you need a box today, the VPS is the only option. If you need 32 GB of RAM this week, buying the VPS costs more for less. Above that, a dual E5-2683v4 with 128 GB DDR4 and 10 Gbps runs $129.95/mo and a Ryzen 9 5950X with 128 GB and NVMe runs $209/mo, both of which are different purchases entirely.

👉 [Compare the VPS plans against the dedicated server line](https://cloud.colocrossing.com/aff.php?aff=2350)

## How the entry price compares

Third-party directories put the starting prices of a few alternatives at: Microsoft Azure B-series $3.80/mo, OVHcloud VPS $4.54/mo, Amazon Lightsail $5.00/mo, CheapWindowsVPS $3.00/mo, AccuWeb Hosting $8.99/mo and LikeVPS $9.50/mo. Those are unverified starting figures from a directory, not like-for-like configurations, and the cheap Azure and Lightsail tiers buy you far less RAM than ColoCrossing's $3.95 plan.

ColoCrossing's genuine advantages are 20 TB of transfer on every tier, six VPS locations (Buffalo, Los Angeles, Chicago, Dallas, Toronto and Dublin, across three countries) and a low price per gigabyte of RAM. Its weaknesses are equally concrete. The same directory records a Trustpilot score of **2.6/5 from 112 reviews**, ranking it 66th among the 83 providers it tracks with more than 50 reviews, and there is no refund policy to soften a bad first month.

## What to check on the order page before you pay

Configuration drift is real here. In 2024 ColoCrossing's cloud page advertised the same $3.95 and $6.95 prices with 50 GB and 100 GB of SSD and 40 TB of transfer; today those same prices buy 25 GB and 50 GB with 20 TB. Nothing about the pricing page announces that change, so read the storage and transfer lines in the cart rather than the marketing copy.

The platform underneath is KVM virtualisation managed through Virtualizor, on Intel Xeon Gold and E5 hardware with SSD storage, 10GbE networking and fully replicated storage. The OS list covers AlmaLinux, CentOS, Debian, Ubuntu, Fedora, Windows and more, with custom ISO support. Resources can be scaled before and after purchase, so starting small and adding RAM or disk later is a supported path rather than a rebuild.

Two things to confirm at checkout: that the disk and transfer figures match what you're planning for, and which of the six data centres you selected, since latency to Dublin and latency to Los Angeles are not the same product for a European audience.

If you only need a small site or a utility box, take the 1 GB at $3.95 and watch the disk. If you're running WordPress with a database, take the 2 GB at $6.95. If cPanel, multiple sites or a small application stack is in the plan, take the 4 GB at $13.95 and budget $10 for backups before you budget $23 for a licence. And if you were eyeing the 16 GB, price the 32 GB Xeon E3 first.

👉 [Check the current ColoCrossing Cloud VPS plans and prices](https://cloud.colocrossing.com/aff.php?aff=2350)
