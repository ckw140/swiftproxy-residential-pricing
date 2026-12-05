# swiftproxy residential proxy pricing: What does the entry plan cost, which GB tier is actually cheapest, and what do the terms hide? (Full plan table + static ISP rates)

Swiftproxy's residential proxies start at **$15 for 5 GB**, which works out to **$3.00 per GB**. The **$0.70/GB** figure the site leads with belongs to the 10 TB plan at $7,000, and no tier below 1 TB gets anywhere near it. Billing is one-time and purchased traffic never expires, so the tier you pick depends on how much you'll eventually burn, not on what you use in a single month.

Most people comparing this pricing fall into one of four groups: a 5 GB test, the 100 GB plan at $220 for steady scraping, static ISP IPs at $6 per IP per 30 days for account work, or an Enterprise tier once volume passes a terabyte. Below are all eight published residential tiers, the four static ISP rates, and the conditions that decide whether the cheap per-GB rate is usable for your job.

> **Quick pick.** Testing a scraper or running a few thousand requests: 5 GB for $15. Around 100 GB a month: the 100 GB plan at $220. Need a fixed IP that stays put for logins: static ISP from $6/IP per 30 days. Over 1 TB: the 1 TB plan at $1,200, priced from $1.20/GB downward.
>
> 👉 [See the current residential tiers and per-GB rates](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)

## Every residential plan on the price list

All eight tiers are one-time purchases in USD. Taxes and payment processing fees may be added at checkout.

| Plan | Traffic | Price (USD) | Cost per GB | Billing | Purchase |
| --- | --- | --- | --- | --- | --- |
| Basic | 5 GB | $15.00 | $3.00 | One-time | [5 GB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Enhanced | 25 GB | $67.50 | $2.70 | One-time | [25 GB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Advanced | 50 GB | $125.00 | $2.50 | One-time | [50 GB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Professional | 100 GB | $220.00 | $2.20 | One-time | [100 GB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Premium | 350 GB + 50 GB free | $630.00 | $1.80 ($1.58 with bonus) | One-time | [350 GB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Premium Plus | 1 TB | $1,200.00 | $1.20 | One-time | [1 TB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Enterprise | 5 TB | $4,500.00 | $0.90 | One-time | [5 TB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Enterprise Plus | 10 TB | $7,000.00 | $0.70 | One-time | [10 TB plan](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |

Volume above 10 TB is quoted per use case rather than listed. The site also publishes struck-through reference prices on the smaller tiers (5 GB is shown against $55, 100 GB against $800), which are marketing anchors rather than what anyone actually pays today.

## The per-GB math: where the discount really starts

Going from $3.00/GB to $0.70/GB is a 4.3x spread, but the curve isn't smooth. Some steps buy you a lot of traffic for a little money, and one of them is almost pure margin.

- 25 GB → 50 GB: +85% spend for 2x traffic
- 50 GB → 100 GB: +76% spend for 2x traffic
- 100 GB → 350 GB: +186% spend for 3.5x paid traffic (4x counting the 50 GB bonus)
- 350 GB → 1 TB: +90% spend for 2.5x traffic
- 1 TB → 5 TB: +275% spend for 5x traffic
- 5 TB → 10 TB: +56% spend for 2x traffic

Two steps stand out. The jump from 100 GB to 350 GB is the last one that doesn't require an enterprise-sized commitment, and it also carries the 50 GB bonus. The 5 TB to 10 TB step costs 56% more for double the traffic, which is the only place on the ladder where the headline rate moves meaningfully for a modest extra outlay.

The $1.58/GB figure shown on the 350 GB tier is calculated on 400 GB (350 paid plus 50 free). If you count only what you paid for, the rate is $1.80/GB. Both numbers are honest, just measured differently, and either way it's the cheapest tier available before Enterprise.

One practical consequence of non-expiring traffic: buying a bigger tier is a prepayment, not a subscription. There's no renewal date and no monthly bill, so unused gigabytes sit in your account until you spend them. That makes the 350 GB tier a reasonable bet for anyone who expects to keep scraping for six months or more, and a poor one for a one-off project that finishes next week.

👉 [Compare the 100 GB and 350 GB tiers before you commit](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)

## Static residential (ISP) pricing: per IP, not per GB

Static ISP proxies are billed per address for a 30-day term with unlimited bandwidth, so the cost question is completely different from residential. The published rates run from $6 to $12 per IP depending on where the address is registered.

| Location group | Price per IP / 30 days | Notes |
| --- | --- | --- |
| Most locations, including all US, UK and Canada | $6.00 | Largest coverage group |
| Hong Kong, Taiwan, Japan, Indonesia, India, Malaysia, Thailand, Vietnam, Mexico (Queretaro) | $9.00 | Selected locations only |
| Germany (Frankfurt), France (Paris), South Korea (Incheon), Mexico (Chihuahua) | $11.00 | Selected locations only |
| Brazil (Sao Paulo) | $12.00 | One location |

Rates apply from a single IP upward. The product is dedicated rather than shared, valid for 30 days, and documented with a 99.99% uptime guarantee, which is a supplier claim rather than an audited measurement. The homepage lists 60+ ISP locations; the documentation describes thousands of vetted static IPs across 30+ countries, and says the addresses come from carriers including AT&T, Sky UK, Rogers, KT and VNPT.

Which one you want comes down to session behaviour. Rotating residential is built for many short requests spread across many addresses, with per-request rotation, unlimited concurrency and country, state and city targeting across 195 countries. ISP is for the opposite case: one address that has to stay the same across logins, checkouts or dashboards. At $6 per IP per month, ISP is cheap per address but you pay whether or not you push traffic through it, while residential has no fixed cost at all.

👉 [Check static residential availability and per-IP rates](https://www.swiftproxy.net/pricing/static-residential-proxies?code=YB8X0WRHO)

## What the terms say before you pay

These are the details that decide whether a $3.00/GB entry price works out, and most of them sit in the FAQ or documentation rather than the pricing page.

**Refunds are narrow.** A full refund applies only if the service is inactive or defective within 24 hours of purchase and can't be fixed in that window. The FAQ states plainly that there are no refunds once a proxy has been used. This is not a trial period, so buy the smallest tier first if you're unsure.

**The free trial needs a conversation.** New users can request a trial, but it has to be activated through support, and neither the traffic allowance nor the duration is published. Budget for a day of back-and-forth before you can test.

**Sessions are capped at 3 hours.** Sticky sessions run up to 180 minutes; after that you rotate. It's plenty for most scraping and account work, but it rules out long-lived sessions that need the same IP for a full day.

**KYC can be requested.** Sign-up asks for name, email, phone and country, and the terms allow the company to ask for identity or phone verification. Not every account gets flagged, but don't plan on fully anonymous purchasing.

**The IP pool number is inconsistent.** The homepage advertises over 80 million residential IPs across 195 countries; the documentation says 9,000,000+. Both are supplier figures with no third-party audit, and the gap is large enough that you should treat pool size as unverified.

**Sourcing isn't disclosed.** Swiftproxy says its residential IPs are ethically sourced from real devices without describing the method. Proxyway's 2026 market research lists swiftproxy.net as a functioning brand in its table of China-related proxy brands, makes no specific allegation about how it sources IPs, and does not include it among the 13 brands Google linked to IPIDEA. Treat that as context, not a verdict either way.

**Reviews are thin.** Trustpilot shows 3.1 out of 5 from 9 reviews at the time of writing. Nine reviews is too small a sample to generalise from, in either direction.

**What you do get:** HTTP(S) and SOCKS5 on both products, username/password and IP whitelist authentication, API access, and support through live chat, email, Telegram, Discord, WhatsApp and an account manager, staffed 24/7.

👉 [Start with one 5 GB plan to test the pool](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)

## Current promotions and what the banners don't say

The site is running a Black Friday and Christmas promotion alongside standing offers. As displayed on the homepage:

- Advanced (50 GB) plan: 60% extra traffic, listed as 50 GB + 30 GB free
- Static residential: up to 30% off, with 30% off specifically on 50–99 IPs
- Unlimited traffic plans: 25% off bandwidth and port plans
- Wallet top-up: up to $1,400 in bonus credit
- Residential traffic: up to 1,200 GB free

The banners don't publish end dates or full eligibility conditions, and the bonus traffic tiers aren't broken down by plan. Confirm what applies to your cart before paying, especially on the static IP discount, which is tied to a quantity range rather than the whole product.

A 5% discount code, SWIFT5P, is recorded by a third-party pricing directory as applying to all residential plans. That code isn't confirmed on Swiftproxy's own pages in this research, so enter it at checkout and check the total before you complete the order.

## FAQ

**Is $0.70/GB a real price?**
Yes, on the 10 TB Enterprise Plus plan at $7,000. No smaller plan reaches that rate. The realistic entry point is $3.00/GB on 5 GB, and the first tier that beats $2.00/GB is 350 GB at $1.80/GB.

**What's the minimum purchase?**
The smallest published plan is 5 GB for $15, one-time. A directory that tracked this pricing notes the live residential page had unresolved package placeholders at check time, so verify the cart total rather than assuming the displayed entry price is final.

**Does purchased traffic expire?**
Residential traffic doesn't expire and stays in your account until consumed. Static ISP works differently: it's a 30-day rental with unlimited bandwidth, and the IP renews or expires on that cycle.

**Can I get a refund?**
Only if the service fails within 24 hours of purchase and can't be repaired. Once proxies have been used, the FAQ says no refund. Static IP assignment errors can be raised with support for an address swap.

**Is there a free trial?**
Yes, for new users, activated through support. Traffic amount, duration and eligibility checks aren't published.

**Residential or ISP?**
Rotating residential for scraping, price monitoring, ad verification and anything that benefits from many IPs. Static ISP for accounts, checkouts and dashboards where a single address has to persist across sessions.

**How can I pay?**
Card, PayPal, Google Pay, Alipay/WeChat, UnionPay, crypto and local wallets. One comparison site lists PayPal only, which understates the options.

**How long can a session stay sticky?**
Up to 180 minutes, with per-request rotation as the alternative. Concurrency isn't capped by plan.

## Which tier fits your workload

- A few thousand requests or a first test of the pool: **5 GB at $15**. Nothing else makes sense at this volume.
- Regular scraping at roughly 100 GB: **100 GB at $220**, or **350 GB at $630** if you expect the project to run for months, since the traffic carries over and the effective rate drops to about $1.58/GB.
- Fixed IPs for logins, marketplaces or ad accounts: **static ISP at $6/IP per 30 days** in US, UK and Canada, $9 to $12 in the listed Asia, Europe and Latin America locations.
- Anything past a terabyte: **1 TB at $1,200 ($1.20/GB)**, then 5 TB and 10 TB if the volume is genuinely there. The 10 TB step is the only one where $0.70/GB becomes real.

Two things to check before you pay: whether the current promotion applies to the tier in your cart, and whether the bonus traffic is included in the plan you selected or only on the Advanced tier. Prices on this ladder were published in the current pricing pages and change often, so confirm the number at checkout.

👉 [Pick your tier at the current residential pricing page](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)
