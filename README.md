# China Optimized Routing Explained: CTGNet, AS9929 and CMIN2 Compared, How to Verify a Route With traceroute, and Which SixtyNet Plans Actually Include It (Full Price Table)

SixtyNet's price list names a China route on a small number of products. The one that states it outright is **Los Angeles China Unicom-Premium on China Unicom's AS9929 backbone, $2,500 per year against a $3,000 list price**, a BGP-oriented network product with 100 Mbps base bandwidth and 95th-percentile billing. Two residential-IP plans carry an "AS9929 Optimize for China" tag. Everything else in the lineup, including the $200/year LAX-STARTER, is sold on hardware, traffic and DDoS protection, with no carrier route published anywhere on the page.

That split decides most purchases. What follows is what a China-optimized route actually changes, how the three carriers' tiers rank, where SixtyNet's products sit on that map, the four ways "triple-network optimization" gets oversold, and the traceroute checks that settle the question in about ten minutes.

> **Quick pick.** If your users are mostly on China Unicom and you want a documented premium return path, the Los Angeles China Unicom-Premium product is the only SixtyNet listing that states AS9929 by name. If you need residential IPs and still want AS9929, the 2-core residential plan is the smaller commitment. If you're hosting a public site and China is a secondary audience, LAX-STARTER at **$200/year** gives you 2 cores, 2 GB RAM, 40 GB NVMe and 5 TB of traffic with DDoS protection, but confirm the China path with a test IP before you pay for a year.
> 👉 [See SixtyNet's current VPS lineup and prices](https://sixtynet.net/aff.php?aff=39)

## SixtyNet's full VPS lineup and prices

All prices below are annual, in USD, as published on SixtyNet's VPS hosting page. Plans marked "price at checkout" show their specifications publicly but not their price.

| Plan | CPU / RAM / Storage | Network & traffic | Annual price | Order |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 cores / 2 GB / 40 GB NVMe | 2 Gbps premium, 5 TB, DDoS protection | $200 (list $240) | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 cores / 8 GB / 160 GB NVMe | 10 Gbps premium, 20 TB, DDoS protection | $800 (list $960) | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 cores / 16 GB / 320 GB NVMe | 10 Gbps premium, 40 TB, DDoS protection | $1,600 (list $1,920) | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| Residential-STARTER | 2 cores / 2 GB / 40 GB NVMe | 2 Gbps, 5 TB, residential IP, ports 80/443 closed | $260 (list $300) | [Order Residential-STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential larger tiers | 4 / 8 / 16 cores, up to 16 GB RAM, up to 320 GB NVMe | up to 10 Gbps, up to 40 TB, residential IP | price at checkout | [Check residential tier pricing](https://sixtynet.net/aff.php?aff=39) |
| Residential + AS9929 | 2 or 4 cores / 2–4 GB RAM / 40–80 GB NVMe | 2–4 Gbps, 5–10 TB, AS9929 China optimization | price at checkout | [Check AS9929 residential pricing](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | BGP network product, free BGP session setup | 100 Mbps base, 3x burst, 95th-percentile billing, AS9929 | $2,500 (list $3,000) | [Order China Unicom-Premium](https://sixtynet.net/aff.php?aff=39) |

Two limits sit in the fine print and change who should buy. Residential plans on this list **do not open ports 80 and 443**, a deliberate risk-control decision tied to the residential IPs, so they can't host a public website. And the AS9929 residential variant carries a clause that refunds are issued to website balance rather than back to your payment method.

Third-party write-ups also mention a $50/year mobile-IP plan and $400–$700/year storage plans. I couldn't match those figures to a published price on SixtyNet's own VPS page, so treat them as leads rather than budget numbers until the cart shows you one.

## What "china optimized routing" actually changes

Mainland China traffic crosses the border through a small number of international gateways. When those gateways congest in the evening, packets take extra hops through intermediary networks, latency climbs and loss appears, and no amount of CPU or application tuning on either endpoint fixes it. A China-optimized route is a commercial arrangement in which the provider buys a specific upstream exit and routing policy so traffic stays on well-connected carrier backbones for a larger share of the journey.

The part most buyers miss: there are two directions to check. Inbound is the path from a Chinese user's request to your server. Outbound is the return path from your server back to that user. A provider can optimize only the return leg and still advertise "China optimized," or only the outbound-from-China leg to make an idle-hour latency test look good. Both legs need to ride a priority path before the label means much.

## The three carriers, ranked honestly

| Carrier | Default tier | Middle tier | Premium tier | How to spot it in traceroute |
| --- | --- | --- | --- | --- |
| China Telecom | 163 backbone, AS4134 | CN2 GT, AS4809 at the exit or return only | CN2 GIA, AS4809 end to end | 59.43.x throughout for GIA; 202.97.x in the domestic leg means 163 is still in the path |
| China Unicom | AS4837 / China169 | AS10099 international exit + AS4837 domestic return | AS9929 / CUII (AS10099 + AS9929) | Domestic nodes on 218.105.x or 210.51.x |
| China Mobile | CMI, AS58453, with QoS throttling possible at peak | — | CMIN2, AS58807 | Fewer hops and steadier peak-hour loss than CMI |

The practical differences are large enough to be worth money. Published benchmarks for CN2 GIA put South China to Hong Kong at 12–20 ms with loss under 0.5%, at roughly two to three times the bandwidth cost of CN2 GT. AS9929 holds 150–170 ms to North America with peak loss under 0.5%. On the default tiers, evening-peak loss on the 163 and 169 backbones can reach the 5–10% range, which is the difference between a usable game server and an unplayable one.

Telecom's CN2 GT is the most commonly misrepresented product in this market. Its domestic leg still runs on the 163 backbone, with CN2 nodes appearing only at the exit or on the return, so intra-province and inter-province congestion at peak remains.

## Where SixtyNet's products sit

AS9929 is China Unicom's top premium return network: overseas traffic hands off to the CUG international gateway, then rides the low-load AS9929 domestic backbone before reaching the user over AS4837. SixtyNet listing "China Unicom Premium AS9929" and "AS9929 Optimize for China" is a specific, checkable claim about the Unicom leg, and it is the strongest routing statement on the site.

There is no CTGNet, CN2 or CMIN2 claim on the official page. If your audience is mostly China Telecom or China Mobile, SixtyNet is not currently selling you a documented premium path, and the sensible move is to test before committing to an annual term. A third-party review describes the Los Angeles footprint as Coresite LA2 with Any2 peering and CN2 GIA for China Telecom traffic; the vendor's own page doesn't say that, so ask support for the ASN before you count on it.

For a premium Unicom return path plus BGP session setup, the China Unicom-Premium product is the matching SKU, and it's priced for resellers and businesses rather than hobby projects.
👉 [Check the Los Angeles China Unicom-Premium listing](https://sixtynet.net/aff.php?aff=39)

## Four ways "triple-network optimized" gets oversold

**One-way optimization.** The provider optimizes the return path only, then quotes you latency from a China test point. Ask explicitly whether inbound and outbound both use priority paths.

**CN2 GT sold as CN2 GIA.** Trace the route and look at the domestic leg. Nodes starting with 202.97 mean the 163 backbone is still in the path, which is not a full GIA route regardless of the marketing name.

**"Triple-network direct" without ASNs.** Some products claim all three carriers but run China Mobile and China Unicom over older-generation networks that congest across carriers at peak, without CMIN2 or 9929 anywhere. Ask for the ASN of each carrier's domestic backbone access.

**Judging by idle-hour ping.** A 3 a.m. latency test says almost nothing. The number that matters is loss and jitter between 20:00 and 23:00 China time.

## How to verify a route before you pay

1. **Get a test IP.** Ask support for one, or use a public looking glass if they offer it. Test on all three carriers if your audience is mixed, because each behaves differently.
2. **Trace the return path from the server** toward a Chinese IP with `mtr -rwc 100`. This is the leg most sellers skip.
3. **Trace from a Chinese IP** toward the server and check the domestic nodes against the table above.
4. **Check the identifiers.** 59.43.x means CN2. 202.97.x means 163. 218.105.x or 210.51.x means AS9929. A route that looks clean in one direction and shows 202.97 in the other isn't a full premium path.
5. **Repeat at 20:00–23:00 China time.** Compare hop count and loss against the same test at midday.

If a seller won't give you a test IP, an ASN per carrier, or a straight answer on whether the return leg is optimized, that's your answer.

For SixtyNet specifically, the residential AS9929 plans are the cheapest way to see the Unicom path with your own traffic, provided you don't need ports 80 and 443.
👉 [Compare the AS9929 residential plans](https://sixtynet.net/aff.php?aff=39)

## What a properly scoped vendor claim looks like

Vendor announcements are worth reading for their limits, not their adjectives. In August 2026, V.PS announced China-optimized routing for its Performance KVM VPS line in Tokyo and Singapore, naming CTGNet for China Telecom, CUP for China Unicom and CMIN2 for China Mobile, with Tokyo running on AS3258 and direct upstream relationships to all three carriers. The announcement is also unusually explicit about scope: the routing applies only to the Performance KVM line in those two cities, not other plan tiers or locations; it improves the network path but doesn't change distance; performance varies by destination inside mainland China; and it does nothing extra for users outside China. That last set of caveats is the standard any vendor claim should be held to, SixtyNet's included.

That announcement describes V.PS's network in Tokyo and Singapore. It says nothing about SixtyNet's Los Angeles routing, and the carrier relationships in one company's datacenters don't transfer to another's.

## Who should skip China-optimized routing

If China-facing traffic is a small slice of your audience, the benefit scales down with it, and a standard route plus DDoS protection is the better buy. Routing also can't compensate for an undersized instance: a well-routed 2-core box still runs out of CPU on a busy WordPress site. And no route removes the Pacific crossing, so a Los Angeles server will never match a Hong Kong server for Guangdong users.

## Final selection rules

- **China Unicom is your main audience, you need a documented premium return path, and you're buying at business scale:** Los Angeles China Unicom-Premium at $2,500/year, with free BGP session setup.
- **You need residential IPs for platform trust and want AS9929 on top:** the 2-core or 4-core residential AS9929 plan. Accept that ports 80 and 443 stay closed.
- **You're hosting a public site, China is secondary, and price matters:** LAX-STARTER at $200/year, or LAX-MEDIUM at $800 if you need 8 cores and 20 TB.
- **China Telecom or China Mobile dominates your traffic:** SixtyNet publishes no premium route for either. Request a test IP and run the traceroute first; if the answer is vague, don't buy an annual term.

Before you order, confirm three things at checkout: the refund window, which third-party reports put at **3 days** rather than the usual 30; the payment methods actually enabled, since card processing has reportedly been suspended for fraud-prevention reasons; and whether your plan's refund returns to your payment method or to account balance. SixtyNet runs a single Los Angeles datacenter, so if you need Asia or Europe, this isn't the provider yet.

👉 [Open SixtyNet's VPS hosting page to check current prices and availability](https://sixtynet.net/aff.php?aff=39)
