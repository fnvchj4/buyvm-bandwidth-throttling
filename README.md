# BuyVM Bandwidth: Is It Really Unmetered, How Fast Is the Port, and When Do You Get Throttled? (All 10 Plans, Real Monthly Cost, and the Throttle Ticket Most Reviews Skip)

BuyVM does not bill bandwidth by the gigabyte. The product cards for the four Slice plans say "Unmetered Bandwidth" and nothing else, with no port speed attached. The High Volume table on the same site says "Unlim. 1000 Mbps". Those two lines describe the same company's bandwidth in two different ways, and the gap between them is the first thing worth knowing.

The second: throttling happens. A LowEndTalk thread from June 2023 documents a $3.50/month seedbox capped at 100 Mbps, with support answering that sustained usage means moving to a bigger plan. After the customer upgraded to the $30/month plan and was still capped, the reply was blunt: "You'd be bumped to 200 - 300mbit then. You aren't getting bumped to 1Gbit/sec unmetered unless you're paying for it."

Neither the plan pages nor the FAQ publish a numeric limit. Below is everything that is actually written down, that throttle case in full, all 10 current plans, and the add-on math that turns a $24/year box into roughly $60 in year one.

> **Quick pick.** Most readers land between SLICE 512 at **$24.00/year** (about $2/month for 512 MB RAM and 10 GB SSD) and SLICE 1024 at **$3.50/month**. If you want a port speed stated in writing plus two cores, that starts at High Volume 8 GB, **$30.00/month**. DDoS-filtered IPs are **$3.00/month extra per IP**, not bundled.
> 👉 [Compare the Slice and High Volume plans](https://my.frantech.ca/aff.php?aff=7343)

## All 10 BuyVM plans, with the bandwidth wording each one carries

The bandwidth column is where the plans actually differ, so read it before the price.

| Plan | CPU / RAM | SSD | Bandwidth (as listed) | Price | Order |
| --- | --- | --- | --- | --- | --- |
| SLICE 512 | 1 core, fair share / 512 MB | 10 GB | Unmetered | $24.00/year (≈$2/mo) | [Order SLICE 512](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 core, fair share / 1 GB | 20 GB | Unmetered | $3.50/mo | [Order SLICE 1024](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 1 core, fair share / 2 GB | 40 GB | Unmetered | $7.00/mo | [Order SLICE 2048](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 1 dedicated core / 4 GB | 80 GB | Unmetered | $15.00/mo | [Order SLICE 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 8 GB | 2 cores / 8 GB | 160 GB | Unlim. 1000 Mbps | $30.00/mo | [Order High Volume 8 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 12 GB | 3 cores / 12 GB | 240 GB | Unlim. 1000 Mbps | $45.00/mo | [Order High Volume 12 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 16 GB | 4 cores / 16 GB | 320 GB | Unlim. 1000 Mbps | $60.00/mo | [Order High Volume 16 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 20 GB | 5 cores / 20 GB | 400 GB | Unlim. 1000 Mbps | $75.00/mo | [Order High Volume 20 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 24 GB | 6 cores / 24 GB | 480 GB | Unlim. 1000 Mbps | $90.00/mo | [Order High Volume 24 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 28 GB | 7 cores / 28 GB | 560 GB | Unlim. 1000 Mbps | $105.00/mo | [Order High Volume 28 GB](https://my.frantech.ca/aff.php?aff=7343) |

Every plan includes one IPv4 address. Users report receiving a /48 IPv6 block on request. SLICE 4096 is the only Slice with a dedicated core. Servers run in three locations: Las Vegas, New York, and Luxembourg.

## What "unmetered" means on BuyVM's pages, and what it leaves out

Unmetered describes the billing, not a guaranteed port speed. The four Slice cards carry the phrase "Unmetered Bandwidth" with no Mbps figure anywhere. BuyVM's own comparison table lists its bandwidth row as "Unmetered" against "0 GB" for AWS and "4 TB" for DigitalOcean, Linode, and Vultr, which is a jab at per-GB metering, not a speed claim.

Nothing on the product pages, the DDoS page, or the FAQ gives a monthly terabyte figure, a fair-use threshold, or a table of speed tiers by plan. The only written rule that touches heavy use is section 1,1,1 of the acceptable use policy, which defines resource abuse as "any activity, intentional or otherwise, that consumes sufficient system resources to negatively affect other clients or equipment."

That policy also suggests a move most buyers skip: if you think your workload might be too intense for the plan you're considering, open a support ticket and ask before you order. It's the only way to get a specific answer, because there is no published number to check against.

What circulates instead is forum arithmetic. A 2019 LowEndTalk post put the informal ratio at "100Mbps dedicated 24/7 usage per 4GB of ram on your slice," which scales down to roughly 12.5 Mbps on a 512 MB slice, or about 4 TB in and 4 TB out per month. Treat that as folklore from seven years ago, never confirmed by BuyVM and never published as policy.

## The one documented throttle case, in full

The thread is titled "Can anyone please advise if BuyVM's throttling policy is reasonable?" and it lays out the sequence plainly. The customer ran a $3.50/month VPS as a seedbox. On May 3, 2023, BuyVM throttled it to 100 Mbps, and the ticket said: "For sustained usage and access to more BW, you'd have to consider upgrading your service to a higher plan."

The customer then kept usage low (CPU under 10%, peak bandwidth under 10 Mbps) and later upgraded to the $30/month plan, as suggested. The cap stayed at 100 Mbps. A second ticket produced the line quoted at the top of this article, and a partial concession: 200 to 300 Mbps was what the $30 tier would get.

Read together, the two replies imply a ladder that BuyVM has never published: 100 Mbps for small Slice plans under sustained load, 200 to 300 Mbps around the $30 mark, and a full unmetered gigabit port only further up. The current High Volume listings of "Unlim. 1000 Mbps" are the closest thing to a written version of that ladder, which is why the wording difference in the table above matters more than the price difference.

For a VPN endpoint, a DNS slave, a monitoring node, or a small site, none of this will ever apply. For a seedbox or a mirror moving hundreds of gigabytes a day on a $2 slice, it will.

## What the $2 slice actually costs

The $24/year price is real and shows up consistently across independent reviews and user posts. It is also the base of a stack.

| Item | Price | Notes |
| --- | --- | --- |
| SLICE 512 | $24.00/year | ≈ $2/mo |
| DDoS-filtered IP | $3.00/mo per protected IP | Optional; $36/year |
| Automatic backups | 10% of base ($0.50/mo on 512 MB and 1 GB) | Nightly, 7-day retention |
| Block Storage Slab | $1.25/mo per 256 GB | Moves between services in the same facility without downtime |

Add the DDoS IP and the bill is $60 for the first year. Add backups and it's $66. That's roughly 2.5 times the sticker price, and it's the normal configuration for anything publicly reachable.

The DDoS IP buys filtering only: BuyVM advertises 500+ Gbps of capacity and 700+ million packets per second across Layers 4 to 7, priced at $3.00/month per protected IP in every location. It does not change your port speed, and skipping it does not slow you down. Buy it if you expect attacks, not if you expect traffic.

Included at no cost: five snapshots per location, DirectAdmin licences (restricted to BuyVM IPs, and the company suggests at least 1 GB of RAM for it), Blesta, and Softaculous.

## Measured throughput on a 512 MB slice

A July 2025 write-up on a Luxembourg 512 MB slice ran a 48-hour iperf3 loop against BuyVM's own LU endpoint, sampling every five minutes. Speed held at about 940 Mbps up and down, with no packet loss and no throttling detected. Against a Hetzner box in Nuremberg it was about 890 Mbps. Routing to Cloudflare's 1.1.1.1 took four hops; latency was roughly 4 ms to Frankfurt, 9 ms to Amsterdam, 11 ms to London, and 75 ms to New York.

So both things are true at once. A $2 slice can saturate a gigabit port on a quiet night, and BuyVM has not promised you a gigabit port on that plan. The measured result is what the network does; the product page is what the company commits to.

The same test is worth reading for the operational details. Provisioning took four minutes from payment to welcome email. Custom ISO uploads go through manual verification that took about six hours. There are no Windows images in the template list. The noVNC console defaults to a US keymap. The Stallion panel's bandwidth counter updates hourly rather than in real time, though its numbers matched vnstat inside the VM.

Compute is the weaker half. BuyVM's site says "3.5Ghz+ Intel" and "Absolutely no overselling," while that same test reported an AMD EPYC 7402P pinned to one thread at 2800 MHz, a Geekbench 6 single-core score around 850, and a kernel build at 47 minutes against 28 minutes on a Hetzner CPX11. Node hardware varies by batch. A long-term Las Vegas customer in the thread reports 15 to 20% steal time on a 1 GB plan during US evening hours, which is worth knowing if you're buying CPU rather than bandwidth.

## BuyVM's comparison table, and how much weight to give it

The 4 GB / 1 core row on BuyVM's own site reads: BuyVM $15.00, AWS $37.44, DigitalOcean $40.00, Linode $20.00, Vultr $40.00 per month. The footnotes are the honest part. AWS doesn't include bandwidth or disk in that figure. Vultr's DDoS protection is capped at 10 Gbps and costs $10/month per IP. BuyVM's own DDoS protection is $3/month per IP.

Two claims survive scrutiny: nobody in that row meters traffic by the gigabyte the way DigitalOcean, Linode, and Vultr do at 4 TB, and a real filtering service is $3 rather than $10. The "62.5% less than the closest competitor" line depends entirely on which competitor you call closest, since Linode is $5 more per month in the same table. This is vendor marketing material, useful for the footnotes and not for the verdict.

## Where it goes wrong

**You can upgrade but not downgrade.** The FAQ states it: "We only allow upgrading to a bigger plan. Downgrading can lead to data loss…" Buy the size you'll need in six months.

**Stock is genuinely tight.** Las Vegas and Luxembourg sell out within minutes of a restock. Restocks are announced in advance, and regulars use a Discord stock bot rather than refreshing the order page.

**IP reputation is a lottery.** Users report the 107.189.x.x range appearing on UCEPROTECT Level 2 and some Barracuda lists, with Gmail soft-bouncing a community mailing list. Support's response was "We don't control third-party reputation services." If you're sending mail from the box, plan a relay.

**Layer 7 is your problem.** Volumetric filtering is the strong part of the service. One user's HTTP flood got through and saturated nginx workers; support suggested rate limiting in nginx.

**IPv6 has dropped out.** A Las Vegas customer reports two outages of four to six hours with IPv4 unaffected and no notification.

If those trade-offs are acceptable, this is a lot of network for the money. 👉 [Start with a Slice or a High Volume plan](https://my.frantech.ca/aff.php?aff=7343)

## FAQ

**Is BuyVM bandwidth really unlimited?**
There is no per-gigabyte meter and no published cap. The acceptable use policy can still be applied to sustained resource consumption that affects other customers, and the 2023 ticket shows it being applied.

**Can I run a seedbox on the $2 plan?**
You can run one. Expect a 100 Mbps ceiling if the load is sustained, based on the documented case: that customer was on a $3.50 plan and stayed capped even after upgrading to $30/month.

**Is the 1 Gbps port guaranteed?**
Not on the Slice plans. Only the High Volume listings state "Unlim. 1000 Mbps" in writing. Independent testing hit about 940 Mbps on a 512 MB slice anyway, so the capability is there without the commitment.

**Do I need the $3 DDoS IP to get full speed?**
No. It buys attack filtering, not throughput. A plain IPv4 address runs at the same port speed.

**How much traffic before I get throttled?**
BuyVM hasn't published a number. The only public references are the 2023 throttle thread and the 2019 forum ratio of roughly 100 Mbps per 4 GB of RAM. If your usage is heavy and predictable, ask support before ordering.

## How to decide

A small always-on box where peak throughput doesn't matter: SLICE 512 at $24/year, and skip the add-ons unless the service is public.

A stated gigabit port and two cores or more: High Volume 8 GB at $30/month, which is also the tier where the 2023 ticket suggested you'd see 200 to 300 Mbps rather than 100.

Anything that sends email, or needs consistent single-core performance: price the IP reputation risk and the compute limits before you commit, and consider running mail elsewhere.

Three things to confirm at checkout: whether the location you want is in stock, that the plan you're picking is the one you'd want after an upgrade (there's no going back down), and whether the $3 DDoS IP is actually necessary for your workload. 👉 [Check stock and current pricing on BuyVM](https://my.frantech.ca/aff.php?aff=7343)
