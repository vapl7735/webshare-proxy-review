# Webshare residential proxy review: what $3.50/GB actually buys, which plan fits, and which sites still block it

Webshare's rotating residential proxies start at **$3.50 for 1GB**, with no minimum spend and nothing to sign beyond that first gigabyte. The same account also gets 10 shared datacenter proxies and 1GB of traffic per month free, permanently. In proxy.report's September 2026 comparison of six providers, $3.50 was the lowest residential entry price in the test, which is why so many budget scrapers end up on this dashboard.

Whether it holds up for your workload comes down to three things: what the per-gigabyte price turns into as you scale, which of the six product lines matches the job, and the sites where this pool gets turned away. This webshare residential proxy review takes those in that order.

> **Quick pick.** Take the 1GB rotating residential plan at $3.50/month if you have a target site to probe and don't yet know your monthly burn. If your pages have no bot protection, the $2.99/month shared datacenter plan with 100 proxies is cheaper per request. 👉 [Start with the 1GB residential plan at $3.50](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## The full Webshare line-up and what each plan costs

Six products share one dashboard, and only one of them is billed by bandwidth. The table below covers everything Webshare advertises across its pricing page and product comparison page, cross-checked against third-party reads of those pages between September and December 2026.

| Plan | Best for | What you get | Price and billing | Get it |
| --- | --- | --- | --- | --- |
| Free plan | Learning the dashboard, tiny scripts | 10 shared datacenter proxies, 1GB/month, HTTP and SOCKS5 | $0, no card, no expiry | [Create the free plan](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Shared datacenter | Bulk scraping of unprotected pages | 100 proxies from a 400,000+ IP pool in 50+ countries, 250GB bandwidth | $2.99/month; $0.0179 per proxy at 60,000 | [Take the 100-proxy plan at $2.99](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Private datacenter | Two-person setups that need cleaner IPs | Shared between two users at most | From $18.52/month for 25 IPs, configurator quote | [Configure private datacenter](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Dedicated datacenter | Account work that can't tolerate neighbours | IPs assigned to you alone | From $26.60/month for 20 IPs, configurator quote | [Configure dedicated datacenter](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Static residential (ISP) | Long sessions, logins, social accounts | ISP-assigned IPs from Comcast, AT&T, Sprint and similar, up to 1 Gbps, pool of up to 60,000 IPs in 15+ countries | $6/month for 20 proxies ($0.30 each), down to $0.225 at 10,000 | [Start ISP at 20 proxies for $6](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Rotating residential | Protected sites, geo-targeted collection | 80M+ IPs claimed, 195 countries, billed per gigabyte | $3.50/GB at 1GB, $2.25 at 100GB, $1.75 at 500GB, $1.40 at 3,000GB | [Buy the 1GB residential plan](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |

Two caveats on that table. Private and dedicated datacenter prices come from TechRadar's September 2026 review, because Webshare's main pricing page sends you into a configurator instead of displaying them; treat those figures as a starting quote and confirm on the order page. And the $6 static residential entry buys proxy count, not final cost, which the next section explains.

Annual billing is advertised as "save 30%". A September 2026 check of all three product tabs found that claim holds on one of them, so run the yearly total yourself rather than assuming a flat third off.

## The real cost per gigabyte, and the bundle that catches people out

$3.50/GB is the price of exactly one gigabyte. The ladder drops quickly once you commit volume: $2.25/GB at 100GB, $1.75 at 500GB, $1.40 at 3,000GB. A December 2026 capture of the pricing tab showed the 1,000GB tier listed at $3,500 and discounted to $1,500, which works out to roughly $1.50/GB. At the top of the ladder you're paying 40% of the entry rate for the same pool.

The more interesting number is the entry barrier, because that's where cheap-per-GB providers hide their real minimum. Oxylabs starts at $30 for 6GB, an effective $5/GB. Decodo's smallest residential purchase is 3GB for $11.25. DataImpulse's $1/GB rate applies at 50GB. Webshare lets you buy a single gigabyte for $3.50, which is the whole reason it shows up in budget scraping threads. If you have one site to test and no idea whether residential IPs will even get through, that $3.50 test costs less than a sandwich.

The static residential line has the opposite problem. There's no pay-as-you-go anywhere on Webshare, so ISP proxies are sold in batches. PCMag's review describes the smallest configuration as 20 proxies plus 250GB of bandwidth for $42. The pricing table advertises $6 for 20 proxies and leaves bandwidth to the configurator, so the first number you see is not the number you pay. Anyone who needs a static IP a few times a year is buying a monthly bundle they'll barely touch.

👉 [Check the per-GB ladder and the current 1,000GB price](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## How Webshare performs, by the kind of site you're hitting

Three independent test sets exist for this provider and they disagree, largely because they measure different things. Read them separately rather than averaging them into one success rate.

**Shifter Atlas, continuous testing, page updated 1 December 2026.** Across 18 networks Webshare ranks 2nd overall with an Atlas score of A/85.1. Generic HTTP scores 7.9/10 (5th, 751ms median), generic HTTPS 7.9/10 (5th, 1.06s), marketplaces 5.2/10 (10th, 3.74s), Google Search 6.3/10 (8th, 2.48s) with hard blocks ranked 17th of 18, managed challenge pages 2.6/10 (15th, 7.01s), public professional profiles 9.5/10 (2nd), and AI destinations 6.3/10 (8th, 4.88s). The site-level notes are the useful part: ChatGPT puts Webshare at the head of the panel, Gemini close behind, Instagram among the leaders and X not far off. Amazon product pages clear at a routine rate. LinkedIn and Cloudflare-fronted pages turn back almost all traffic.

**proxy.report, 20 live sites, 2,380 requests, September 2026.** Overall success was 71.7%, split 65.0% at concurrency 1, 66.2% at 4 and 75.5% at 8, with a 0.5% timeout rate (third lowest in the test) and 150 unique exit IPs from 150 checks. The pool measured 51 ASNs across 30 countries, about half the market average, which shows up on PerimeterX walls. With the browser tier switched on (camoufox, then playwright-stealth), the target site cleared 90%, Reddit 99%, and Amazon, Booking, Agoda, IMDB and OzBargain sat at 98–100%. Hard walls at slickdeals, tripadvisor and zillow returned 0% regardless of tier. eBay landed at 10–32%, Expedia around 20–28%, Yelp 5–11%.

**Proxyway's 2025 report, cited by CNET.** Residential infrastructure success of 99.58% (6th), 92.19% on popular targets like Amazon, Google and Instagram (4th, behind Infatica's 95.12%), average response time of 1.49 seconds (second slowest among residential providers) stretching to 5.44 seconds on those popular targets. IPQS fraud scoring put Webshare 5th globally and 4th in the US out of 13 providers. Datacenter proxies scored 98.61% overall (7th of 9) but collapsed to 35.92% when limited to Amazon and Google, against SOAX's 88.5%. A separate set of Proxyway figures quoted elsewhere gives 99.93% on US datacenter, 99.28% residential globally and 0.67s/0.86s response times; that's a different report vintage, so don't blend the two.

The practical read: AI assistants, Instagram, X and plain HTML are where this pool performs at or above the middle of the market. Cloudflare-fronted retail, LinkedIn, and heavy managed challenges are where you'll burn bandwidth on block pages. Datacenter proxies here are a price play, not a bypass tool, and the 35.92% figure on Amazon and Google should settle any argument about using them there.

## What Webshare doesn't do, and who that rules out

The product list is deliberately narrow, and several gaps only show up in the terms, help centre or a checkout flow.

- **No mobile proxies.** Rules out app testing, carrier-level ad verification and anything that needs a 4G or 5G ASN.
- **No scraping API and no web unblocker.** You own the headers, TLS fingerprint, retry logic and browser tier. Teams that want a single endpoint returning clean HTML should look elsewhere.
- **No HTTPS proxy protocol.** Endpoints are HTTP and SOCKS5 only. Most scrapers point an `http://` proxy URL at the gateway without noticing, but tooling that insists on an HTTPS proxy will fail at configuration.
- **Rotating residential has no sticky sessions**, plus limited session and location control and no UDP. Multi-step flows that need the same IP for five minutes are a bad fit.
- **No pay-as-you-go.** Occasional users buy a tier and watch it renew.
- **Human support runs 24/5, not 24/7.** Weekend breakage waits until Monday.
- **No two-factor authentication and no team accounts.** One login shared across a team is the only option, and it's the account holding your proxy list.
- **Refunds close in 48 hours**, and only if you've used under 1GB on proxy server or static residential plans, under 0.1GB on rotating residential, and fewer than 1,000 proxies. Account credits are non-refundable, and refunds take 5–10 days to land.
- **ID verification can pause your account.** The terms allow Webshare to require full verification if it suspects prohibited activity, and an unfinished check means suspension.
- **The checkout flow hides the configurator.** proxy.report's September 2026 walkthrough found that selecting the 100-proxy datacenter plan jumps straight to payment, with sharing level and bandwidth options buried in a separate configurator.

On targeting, Webshare's own comparison page lists country, city, state, ZIP and ASN selection for rotating residential. Third-party reviews report country-level filtering only for datacenter and ISP plans. If precise city targeting is the reason you're buying, confirm it on the plan you're actually ordering.

👉 [See the refund terms and plan options before you pay](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## When a different provider makes more sense

Webshare has been owned by Oxylabs since September 2022 and runs as a separate brand with a separate pool, aimed at developers and small teams while Oxylabs takes enterprise accounts. That backing is real, but it doesn't fill the product gaps above.

| Provider | Verified entry price | Where it beats Webshare |
| --- | --- | --- |
| Oxylabs | $30 for 6GB residential ($5/GB); subscription tiers from $15/month | Scraping APIs, enterprise support, 175M residential IPs |
| Decodo | 3GB for $11.25 | 76.9% success with 0.1% timeouts in proxy.report's test; 115M residential IPs |
| IPRoyal | Residential traffic that doesn't expire | Buying once and drawing it down over months |
| DataImpulse | $1/GB at 50GB, $0.15 per 1,000 requests | Concurrency-heavy jobs where latency matters less |
| SOAX | 88.5% success on Amazon and Google with datacenter IPs | Datacenter work against hard targets |
| NetNut | 80M residential IPs, plus mobile | Mobile proxies Webshare doesn't sell |

If you need mobile IPs, a managed unblocking API, 24/7 human support, or you're pushing two million-plus requests a month at Cloudflare-protected retail sites, Webshare is the wrong starting point and the $3.50 test won't tell you much.

## Which plan to buy

Match the plan to the job rather than to the biggest discount:

- **One target site, unknown volume:** 1GB rotating residential at $3.50. Measure how many requests a gigabyte actually buys on that site before upgrading.
- **Pages with no bot protection:** shared datacenter, $2.99 for 100 proxies. Cheapest per request in the line-up.
- **Stable IPs for logins or account work:** static residential, but price the full bundle at checkout, not the $6 headline.
- **More than 1,000GB a month:** the 3,000GB residential tier at $1.40/GB, where the per-unit price stops moving.
- **A weekend hackathon:** the free plan, 10 proxies and 1GB a month, is genuinely usable and needs no card.

Two things to confirm before you enter payment details. The refund window is 48 hours with tight usage caps, so a plan you sit on for a week is not refundable. And static residential is sold as a bundle, so the proxy count in the advert isn't the invoice total.

👉 [Compare the current Webshare residential tiers](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## FAQ

**Does Webshare offer a free trial for residential proxies?**
No. The free plan covers 10 shared datacenter proxies and 1GB of traffic per month, permanently, but it doesn't include residential IPs. The cheapest way to test residential against your target is the 1GB plan at $3.50.

**How much do Webshare residential proxies cost per GB?**
$3.50/GB at one gigabyte, $2.25/GB at 100GB, $1.75/GB at 500GB and $1.40/GB at 3,000GB. A 1,000GB tier was listed at $3,500 and discounted to $1,500 in a December 2026 capture, about $1.50/GB.

**Can I scrape Amazon and Google with these proxies?**
Amazon product pages clear at a routine rate, and proxy.report's browser-tier runs hit 98–100% on Amazon. Google Search is mid-pack: Shifter Atlas scores it 6.3/10 with hard blocks ranked 17th of 18 networks. For Google at volume, budget for retries and expect to burn traffic.

**Does annual billing save 30%?**
Webshare advertises "save 30%" on the billing toggle. An independent September 2026 check found the claim holds on one of the three product tabs, so calculate the yearly total for the specific plan you want.

**What's the refund policy?**
You have 48 hours from purchase, with usage under 1GB on proxy server or static residential plans or under 0.1GB on rotating residential, and fewer than 1,000 proxies used. Refunds go back to the original payment method in 5–10 days, and account credits can't be refunded.
