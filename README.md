# Unraid Unleashed Discount: Is There One Right Now, What Unleashed Really Costs Over Five Years, and Do You Need More Than Six Drives? (All Three Plans Compared)

As of December 21, 2026, there is no active Unraid Unleashed discount. Unraid's own pricing page lists **$109 one-time** for a perpetual licence with unlimited storage devices. The most recent verified discount was 25% off during the November 25–30 Cyber Weekend sale, which brought Unleashed to **$81.75**; July's sale ran at 20% off, or $87.20. All three plans include the same features, so the $60 gap between Starter and Unleashed buys exactly one thing: headroom for more drives.

> **Quick pick:** building a first server that will hold five data drives or fewer? Buy Starter at $49; the extra $60 for Unleashed buys capacity you will never use. Already know the box will grow past that? Buy Unleashed now at $109, because buying Starter and upgrading later costs more than buying it up front. 👉 [Check the current Unleashed price and what the licence covers](https://unraid.net/pricing?via=a68991)

## All three Unraid plans, side by side

| Plan | Price (one-time, USD) | Storage cap | Updates | Buy |
| --- | --- | --- | --- | --- |
| Starter | **$49** | 6 storage devices total; parity array up to 6 drives including parity | 1 year included, then optional $36/year | [See Starter at $49](https://unraid.net/pricing?via=a68991) |
| Unleashed | **$109** | Unlimited attached devices; parity array up to 30 drives (28 data + 2 parity) | 1 year included, then optional $36/year | [See Unleashed at $109](https://unraid.net/pricing?via=a68991) |
| Lifetime | **$249** | Same limits as Unleashed | Updates for the life of the product | [See the Lifetime licence](https://unraid.net/pricing?via=a68991) |

The finer limits come from Unraid's licensing FAQ, not from the marketing page:

| Plan | Parity-protected array | Named pools | Devices per pool | Total attached storage devices |
| --- | --- | --- | --- | --- |
| Starter | Up to 6, parity included | Up to 6 | Up to 6 | Up to 6 |
| Unleashed | Up to 30 (28 data + 2 parity) | Up to 34 | Up to 200 | Unlimited |
| Lifetime | Up to 30 (28 data + 2 parity) | Up to 34 | Up to 200 | Unlimited |

Every tier gets the full platform: the parity-protected array, ZFS/BTRFS/XFS storage pools, Docker containers, virtual machines, the 10,000+ community app catalogue, VPN and Tailscale remote access, and the same community support. There is no feature locked behind the higher tiers. Prices are USD; taxes and regional pricing can change the final charge at checkout.

## What the Unleashed discount actually is right now

Nothing is running today. Unraid discounts Unleashed through scheduled sales rather than a permanent lower tier, and the promotion that ended November 30, 2026 was the last one I could verify on official terms. During that window Starter dropped 20% to $39.20 and Unleashed dropped 25% to $81.75, with the sale closing at 11:59 p.m. Pacific on November 30. July's summer sale used a flat 20% across Starter and Unleashed, which put Unleashed at $87.20.

Two things follow from that history. First, the discount depth moves around: 20% in July, 25% in November. Waiting for a sale is worth somewhere between roughly $22 and $27 on Unleashed, and there is no published schedule telling you when the next window opens. Second, Lifetime has not been discounted in any sale I could verify, so do not hold a purchase waiting for a $249 tier to drop.

The sales also carry two side offers that get misread. A second licence at 50% off ($24.50 for Starter, $54.50 for Unleashed) licenses a **second machine**; it does not raise the drive cap on your first one. And the Starter-to-Unleashed upgrade ran at 30% off, $48.30 against a $69 reference price.

Coupon sites advertising 45% off or $20 codes for Unraid have no official page backing them. The discounts Unraid has actually run were applied automatically inside published sale windows on the pricing page. If a code happens to work, treat it as a bonus; do not schedule a build around one.

## Is Unleashed worth $109 when Starter is $49?

Only if you will genuinely exceed the Starter cap. Because the feature set is identical across tiers, that $60 buys device headroom and nothing else: same array, same Docker, same VMs, same apps, same remote access. Anyone who tells you Unleashed is faster or more capable is describing a different product.

The upgrade path makes the decision sharper than the sticker price suggests. Unraid sells a Starter-to-Unleashed upgrade, listed at $69 outside of promotions. Buy Starter now and upgrade later and you have paid $49 + $69 = **$118** for the same licence that costs $109 today. Even during the November sale, when both steps were discounted, the arithmetic did not flip: $39.20 for a discounted Starter plus $48.30 for the discounted upgrade comes to $87.50, still above the $81.75 direct price for Unleashed. Two-step buying has never been the cheaper route in anything I could verify.

So the honest framing is not "which tier is better value" but "will this machine hold more than five data drives". If the answer is a firm no, Starter wins and the $60 stays in your hardware budget. If the answer is "probably yes, eventually", Unleashed is the cheaper way to get there. 👉 [Compare Starter and Unleashed on the official pricing page](https://unraid.net/pricing?via=a68991)

## The Starter cap is tighter than "6 devices" sounds

The six-device limit includes the parity drive. A Starter array with single parity therefore holds **five data drives plus one parity drive**, which is a perfectly good 5-bay-plus-parity media server and a much smaller machine than most people picture when they read "6 devices".

It gets tighter once you count everything attached. The FAQ lists Starter's total attached storage devices as 6, the same number as the array limit, so a cache SSD takes a slot from that pool. A realistic Starter build looks like four data drives, one parity drive and one cache drive, with the array sitting at five drives. If your plan involves a mirror pair of NVMe cache drives plus a parity-protected array, you are already over.

Unleashed has a ceiling too, just a distant one. "Unlimited devices" refers to attached storage overall; the parity array itself tops out at 30 drives (28 data plus 2 parity), with up to 34 named pools and 200 devices per pool. Past 28 data drives you extend with pools rather than with more array members. For a home server that is a non-issue, but it is worth knowing that "unlimited" means unlimited devices, not an unlimited array.

## What Unleashed really costs over one, three and five years

The $36 annual update extension applies to Starter and Unleashed at the same price, which means the $60 gap between them never closes. It also means the update fee is a separate decision from the tier.

| Purchase | Year 1 | Year 3 | Year 5 |
| --- | --- | --- | --- |
| Starter, no extensions | $49 | $49 | $49 |
| Starter, extending every year | $49 | $121 | $193 |
| Unleashed, no extensions | $109 | $109 | $109 |
| Unleashed, extending every year | $109 | $181 | $253 |
| Lifetime | $249 | $249 | $249 |

Skipping the extension is a legitimate choice. Unraid keeps working on the version you have, indefinitely, and you still receive patch releases within your minor version for as long as that minor version is supported. Lime Technology supports the two most recent public minor versions, so the practical cost of never paying again is that your version eventually reaches end-of-life and stops receiving security patches. For a box exposed to the internet, that matters; for an offline backup target, it matters much less.

The table also exposes a crossover most buyers miss. Pay for updates every year and by year five Unleashed has cost you $253, four dollars more than **Lifetime at $249**, which includes updates for the life of the product. If you intend to keep the server patched for the long haul and you need unlimited devices anyway, Lifetime is the cheaper route somewhere around the fourth extension. If you only need Starter's capacity, Lifetime never pays off: $249 against $49 is a lot of money for updates alone.

## Try it on your real hardware before you pay anything

The trial runs 30 days with full functionality and, notably, **no storage device limit**, so you can attach every drive you own, build the array the way you actually intend to run it, and only then look at your device count against the tiers. You can extend it by 15 days twice for 60 days total if a part is shipping late. When the trial expires the array stops until you buy a key, and the trial needs an internet connection at boot for initial validation.

That is the cheapest way to settle the Starter-versus-Unleashed question, because it replaces guessing with a number. Count the devices the array actually ends up with, add the cache drives you plan to attach, and compare that to six. 👉 [Open the pricing page and start the 30-day trial](https://unraid.net/pricing?via=a68991)

## When Unleashed is the obvious buy

Buy Unleashed when expansion is the plan rather than a hypothetical. Concretely: a media library that adds a drive every few months, a backup target that grows with the machines it protects, a lab box absorbing drives for new roles, or any build where you would otherwise be deleting content or shuffling disks to stay under six. It is also the right tier if you want multiple pools with several devices each, since the 30-drive array and 34-pool allowance stop the licence from shaping the hardware.

The distinction that matters is likely growth versus imaginary growth. "I might add drives someday" is Starter, because upgrading later costs $9 more than buying Unleashed today and nothing bad happens in the meantime. "I have three drives on the shelf waiting for a case" is Unleashed, bought now.

## When you should buy Starter, or skip Unraid entirely

A compact media box, a single-purpose backup target, a small test lab, or a personal server that will not keep collecting disks all fit comfortably inside six devices. Starter is the correct purchase there, and the $60 saved goes further on a parity drive or a UPS than it does on a licence tier.

Unraid is also not the only sensible answer. If your storage philosophy is ZFS-first with a structured vdev model, TrueNAS SCALE is the platform to look at instead. If you want an appliance that comes with the hardware and a vendor-managed interface, Synology covers that ground. And if the actual need is long-term offsite file retention rather than a local server, cloud storage solves that problem directly, as a complement to a NAS rather than a replacement for one. Unraid's advantage is mixed drive sizes and gradual growth on hardware you already own; if that is not what you need, paying $109 for it is a waste.

## Upgrading later, second licences, and old keys

Upgrades are only worth buying when the current cap is the thing blocking you. Starter, Basic and Plus owners can move up through discounted upgrade pricing during sales, but if your array still has room, keeping the licence you have is the better decision and the sale is not a reason to spend.

Two mechanics catch people out. A second licence at 50% off during sales licenses a second server, useful for a backup box or a remote machine, and does nothing for capacity on the first one. And if you are still running a pre-March 2024 Basic, Plus or Pro key, those are grandfathered under older terms with updates included; confirm what carries over in your account before you trade one in for a current tier, because the current Starter and Unleashed terms are not the same arrangement.

Licence transfers are handled on a per-key basis: the first transfer can be done at any time, later ones once every 12 months through the automated system, with support handling anything more frequent. 👉 [Check the current upgrade price before you buy a second licence](https://unraid.net/pricing?via=a68991)

## Questions buyers actually ask

**Does Unraid discount Unleashed every Black Friday?**
There is no published schedule. The two 2026 sales I could verify ran 20% off in July and 25% off in late November. Treat a discount as a timing bonus, not a plan.

**Can I stack a coupon code on top of a sale price?**
No official page lists promo codes at all. Unraid's verified discounts have been applied automatically on the pricing page during sale windows, so there is nothing to stack.

**If I skip the $36 extension, do I lose the licence?**
No. You keep the licence and keep running your installed version indefinitely. You stop receiving new major versions, and once your minor version reaches end-of-life you stop receiving security patches too.

**Is the extension fee the same on Starter and Unleashed?**
Yes, $36 per year for both. Lifetime includes updates for the life of the product and has no extension fee.

**Does the trial limit how many drives I can attach?**
No. The 30-day trial runs the full product without a storage device limit, which is exactly why it is the right way to test whether you need Unleashed.

## The decision rule, and what to check before you pay

Work backwards from the drive count. Five data drives or fewer plus parity and cache: Starter at $49, and revisit only when a drive will not fit. More than that, or a build that will pass six devices within a year or two: Unleashed at $109 today, because the two-step route costs $118. Need unlimited devices and intend to stay patched for five years or more: Lifetime at $249 beats Unleashed plus four extensions by a few dollars, and beats it by more after that.

Before checkout, confirm three things on the pricing page: the currency and any tax added for your region, that the licence is the perpetual type rather than an update subscription, and whether a sale is currently live, since the difference between $109 and $81.75 is real money for identical software. If none of that has changed since this was written, buying Unleashed at list price is still cheaper than buying Starter and upgrading.

👉 [Buy Unleashed at $109, or drop to Starter at $49 if six devices covers your build](https://unraid.net/pricing?via=a68991)
