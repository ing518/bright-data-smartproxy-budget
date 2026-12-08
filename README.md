# bright data vs smartproxy: which fits a $200–$2,000/month budget, why the cheaper per-GB option loses on datacenter IPs, and what the NetNut case changed (full plan table)

Bright Data is the right buy when a serious share of your targets sit behind Cloudflare-grade protection, when procurement wants compliance paperwork, or when monthly spend runs past roughly $1,000. Smartproxy, renamed Decodo in 2024 and still searched under its old name, is the right buy for plain residential volume on a $200–$2,000 budget where cost per gigabyte decides the purchase.

Three things decide what you actually pay, and they're worth checking before anyone deposits money: the real per-GB cost once Bright Data's minimum deposit is factored in, how far apart the two trial windows are, and what buyers started asking about IP sourcing after the NetNut case in July.

## The short answer, with numbers attached

> **Pure residential scraping, $200–$2,000/month:** Decodo. Its own pricing page lists $4/GB pay-as-you-go, dropping to $3.75/GB at 3 GB and $2.75/GB at 100 GB, with no deposit floor.
>
> **Hard anti-bot targets, mobile proxies, compliance documentation, or datacenter IPs at volume:** Bright Data. Residential starts at $8/GB pay-as-you-go with a **$499 minimum deposit**, but datacenter IPs run about half of Smartproxy's per-IP rate and it's the only one of the two selling mobile traffic at all.

👉 [Check Bright Data's current residential tiers and the $8/GB pay-as-you-go rate](https://get.brightdata.com/1i6720kvc3fm)

## Bright Data's residential plans, as listed on its pricing page

These are the tiers Bright Data's residential pricing page shows. The page currently displays a 50%-off first-purchase banner next to list rates of $5–$7/GB, so the billed amounts below match the promotional per-GB figures. Confirm which rate your account is charged before you commit.

| Plan | Traffic included | Billed monthly | Effective $/GB | Start |
| --- | --- | --- | --- | --- |
| Pay As You Go | Bought by the GB, expires 30 days after purchase | Prepaid, $499 minimum | $8.00 list | [Open a pay-as-you-go account](https://get.brightdata.com/1i6720kvc3fm) |
| Entry monthly | 141 GB on the current promo (71 GB at the $7/GB list rate) | $499 | $3.50 shown / $7.00 list | [Start with the entry tier](https://get.brightdata.com/1i6720kvc3fm) |
| Mid monthly | 332 GB on promo (roughly 166 GB at the $6/GB list rate) | $999 | $3.00 shown / $6.00 list | [See the $999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Large monthly | 798 GB on promo (400 GB at the $5/GB list rate) | $1,999 | $2.50 shown / $5.00 list | [View the $1,999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Custom | 1 TB and up, unlimited seats, premium SLA | Quoted | Custom | [Request custom pricing](https://get.brightdata.com/1i6720kvc3fm) |

Two payment-side details from the same page: purchased traffic **expires after 30 days**, and the minimum deposit is **$499**. That deposit is what separates Bright Data from every mid-market provider on paper.

Datacenter, mobile and SERP products bill on separate meters, so they don't sit in the table above. Datacenter IPs are priced per IP per month, mobile runs from $8.40/GB with a $500 minimum, and the SERP API is a monthly product starting at $500. Decodo sells residential and datacenter, a SERP API from $50/month, and no mobile proxies at all.

## What a gigabyte really costs after the deposit

At 50 GB a month, Bright Data's $7/GB list rate would come to $350. You can't buy $350 worth. You deposit $499, receive 71 GB at that rate, and anything unbought or unused inside 30 days is gone. Priced against the 50 GB you actually consume, that works out to **$9.98/GB**, roughly double the headline number. This is the single most under-reported figure in bright data vs smartproxy write-ups, and it's the one that decides whether a $200/month budget can use Bright Data at all. It can't, on residential.

Decodo's pricing page has no deposit floor. $11.25 buys 3 GB, and $275 buys 100 GB at the $2.75/GB tier, which is more traffic than Bright Data's $499 deposit yields at list rates. For pure residential volume, that gap is not close, and no amount of comparison-table shopping changes it.

The direction reverses on datacenter IPs. A May 2026 third-party comparison put Bright Data at **$0.90 per IP per month** against Smartproxy's **$1.80**. At 500 datacenter IPs that's about $450 versus $900 a month, and the gap widens linearly as you scale. If your stack is mostly datacenter with a thin residential layer for the difficult 10%, the "expensive" provider is the cheaper one.

👉 [See what the $499 deposit buys at your monthly volume](https://get.brightdata.com/1i6720kvc3fm)

## The trial windows aren't symmetrical

Bright Data offers a **7-day free trial that requires a credit card**. Decodo's pricing page lists a **3-day free trial option**; reviews published in mid-2026 describe no trial at all plus a 3-day refund window instead. Either way you get three days of evaluation time on the Decodo side against seven on Bright Data's, and three days is not enough to profile a scraping workload that varies by target.

Treat both policies as movable. Trial terms change without notice, and the two providers describe theirs differently depending on which page you land on. If the trial length is load-bearing for your decision, confirm it at signup rather than three weeks later.

👉 [Start Bright Data's 7-day trial (credit card required)](https://get.brightdata.com/1i6720kvc3fm)

## Where the product gap actually sits

The proxy pools are closer than the marketing suggests. Bright Data advertises **400M+ residential IPs** on its current residential page; older comparisons still quote 72M+ and 150M+, which is why the numbers in circulation disagree so wildly. Decodo states **115M+ IPs in 195+ locations**. Both figures are vendor statements, and neither is auditable from outside.

The real difference is the layer above the proxies. Bright Data sells a Web Unlocker that handles JavaScript challenges, a Scraping Browser, a Web Scraper API with 700+ pre-built scrapers for common sites, and Scraper Studio for custom builds on hosted infrastructure with an optional managed-service tier. Decodo's Scraping API covers some anti-bot scenarios, but there is no equivalent dedicated unblocker and no scraping browser. If a third of your targets fight back, that's the feature you're paying for, not the IP count.

Proxy management splits the same way. Bright Data ships an open-source Proxy Manager that runs on-premise on Windows or Linux or as a hosted web app, with country and region targeting, per-user permissions, custom and waterfall rotation, bandwidth controls and per-zone statistics. Decodo gives you an endpoint generator: pick a region and session type, copy the endpoint list. That's fine for a single developer and awkward for a team running five products.

Session handling: Decodo's documentation caps sticky sessions at 30 minutes. Bright Data's page advertises long-session peers without stating a cap, so check your specific use case rather than trusting either comparison table.

## The compliance checklist buyers now run

The July NetNut case moved IP sourcing from a footnote to a purchase criterion. The questions worth asking any provider, including these two: where the IPs come from, whether customers pass KYC, how abuse is monitored, whether end users can opt out, how the acceptable-use policy is enforced, and which certifications or independent audits back any of it.

Bright Data answers more of that on paper. KYC is required for everyone, per its own KYC documentation, and users consistently report the process is strict enough to slow onboarding: you're asked to justify your use case before residential access opens. The company states ISO 27001 certification and a 99.99% uptime SLA, and its residential page makes ethical sourcing a headline claim. Independent verification of the sourcing claim is another matter, but the documentation exists.

Decodo's published material doesn't lay out an equivalent KYC and audit program, so treat that as an open question to raise during evaluation rather than a mark against it.

👉 [Review Bright Data's KYC requirements before you deposit](https://get.brightdata.com/1i6720kvc3fm)

## Ignore the 66.7% success rate

A widely shared comparison measured Smartproxy at **66.7% success rate and 1,874 ms average latency**, with Bright Data marked "measuring" in the same table. Read the footnote: the test ran on 2026-06-01 against `books.toscrape.com` and `httpbin.org`, Amazon wasn't in the test set, and Bright Data was never measured. Two easy targets and a missing competitor don't add up to a verdict.

Vendor-published numbers are equally unusable side by side. Bright Data's own materials claim around 99% success at roughly 0.7–1.2 seconds depending on which page you read; Decodo claims sub-0.6-second responses and cites Proxyway's methodology for its speed figures. Different targets, different test scripts, different dates.

The one independent study worth citing came from Proxyway and was run at scale: 1 million requests with no geo filter returned over 800,000 unique IPs from Bright Data against roughly 691,000 from Smartproxy, and at the country level Smartproxy returned more unique IPs in Germany, France, India and Australia while Bright Data led in the US and UK. The study's own conclusion was that the overall practical difference wasn't significant. Translation: pool depth is not where this decision gets made.

## So which one do you buy?

- **Under $100/month:** Decodo, at $11.25 for 3 GB. Bright Data's $499 residential deposit rules it out entirely at this level.
- **$200–$2,000/month, mostly residential, targets that don't fight back:** Decodo. You're paying $2.75–$3.75/GB against an effective $9.98/GB on Bright Data's smallest realistic residential commitment.
- **Hard targets above roughly a third of your workload:** Bright Data. Web Unlocker and Scraping Browser do work that Decodo's Scraping API doesn't attempt, and at that mix the per-GB premium gets absorbed by the requests you no longer have to retry.
- **Datacenter at volume, or any mobile proxies:** Bright Data. Half the per-IP datacenter rate, and Decodo doesn't sell mobile at all.
- **Mixed stack:** running routine targets through Decodo and routing the difficult domains through Bright Data is a legitimate setup, and cheaper than putting everything on one provider.

Two things to confirm before you pay: whether the 50%-off banner applies automatically to your first invoice or needs a code at checkout, and that the $499 is a deposit whose unused traffic expires in 30 days rather than a monthly fee you can draw down indefinitely.

👉 [Compare Bright Data's plan tiers on the live pricing page](https://get.brightdata.com/1i6720kvc3fm)
