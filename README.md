# Luxembourg VPS hosting: what it costs, whether it beats Germany, and which BuyVM slice to pick (full plan table, VAT and bandwidth caveats)

A 1 GB Luxembourg VPS costs about $3.50 a month at BuyVM with unmetered transfer, or €5.83 a month including 17% VAT at NovaNode, a local host running its own servers in Bettembourg. Managed plans in the country reach €99. The cheapest capacity still sits in Germany and the Netherlands. Luxembourg earns its premium when the server has to run under Luxembourg jurisdiction, or when your users are in the Grand Duchy, Belgium or Lorraine and a few milliseconds are worth paying for.

Below you'll find the BuyVM slice table with the extras that change the monthly number, the local competition priced side by side, and the two details (VAT treatment and shared-port bandwidth) that most plan comparisons leave out.

> **Most readers should take BuyVM KVM Slice 1024.** 1 GB RAM, one vCPU, 20 GB SSD, unmetered transfer, $3.50 a month on monthly billing, one IPv4 included. That covers a VPN endpoint, a small API, a Git mirror, a monitoring node or a site with modest traffic. If a database and a web app share the machine, Slice 2048 doubles RAM and disk for $7. 👉 [See the current Luxembourg slice prices and stock](https://my.frantech.ca/aff.php?aff=7343)

## The full BuyVM slice list for Luxembourg

BuyVM sells from two countries, the United States and Luxembourg, so the location selector at checkout matters more than the plan name. The slices below are the unmetered range.

| Plan | RAM / vCPU / SSD | Transfer | Price (USD) | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB / 1 / 10 GB | Unmetered | $2.00/mo | Annual term | [ Take the cheapest slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB / 1 / 20 GB | Unmetered | $3.50/mo | Monthly | [ Order the 1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB / 1 / 40 GB | Unmetered | $7.00/mo | Monthly | [ Order the 2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Three costs sit outside those numbers. A DDoS-filtered IP is **$3 a month** on top, snapshots are free but daily backups cost extra, and block storage runs **$1.25 a month per 256 GB**, attachable and detachable between servers in the same datacenter. Add the filtered IP to Slice 1024 and you're at $6.50, still under what a 1 GB plan costs at most Luxembourg hosts.

The catalogue goes further up. Larger KVM plans are listed at $10 a month for 2 vCPU and 50 GB SSD with a 2 TB transfer allowance, and $20 a month for 4 vCPU and 100 GB with 5 TB. Notice the transfer model flips there: unmetered applies to the slices, and the bigger plans come with hard monthly allowances. If unmetered bandwidth is the reason you're looking at BuyVM, stay in the slice range. There's also a legacy OpenVZ range from $1.25 a month on annual terms with metered transfer (500 GB on the smallest), which is a container product with older isolation than KVM. KVM is the safer default unless the price is the only thing that matters.

## What local hosts charge for the same gigabyte

Luxembourg providers tend to price by RAM tier rather than by slice, and the spread between them is wider than the spread between countries.

| Provider | Entry plan | Entry price | What it is |
| --- | --- | --- | --- |
| NovaNode | 1 GB / 1 core / 15 GB | €5.83/mo incl. 17% VAT | Own hardware in LuxConnect DC1.1, Bettembourg (Tier IV); six plans up to 32 GB at €58.49 |
| NETsite.lu | 1 GB / 1 core / 20 GB SSD | €6.50/mo | Luxembourg City, Cloche d'Or; 200 Mbit/s, unlimited traffic, daily backups, KVM |
| Infrawire | 4 GB NVMe | €8.30/mo | Up to 10 Gbps port, DDoS filtering included, 7-day refund; the price page covers seven locations |
| VerticHost | 4 GB / 2 vCore / 40 GB | €49.00/mo | Managed, control panel and root, renewal at the same price, 7-day refund |
| OceanoHost | 1 GB / 1 core / 25 GB | €15/mo | cPanel bought at checkout; Windows Server 2012 R2 still offered |

Prices are as displayed when each page was checked (NovaNode 26 October 2026, Infrawire 26 March 2026, the other three undated on page). Only NovaNode states a tax basis next to the price; the rest leave it to the checkout page. NovaNode's headline also quotes €4.86 while its plan table shows €5.83 including VAT, and €5.83 is what a consumer actually pays.

Two entries need a caveat. Infrawire's €8.30 is the starting price of a catalogue covering seven locations, and the same page's title quotes €9.10, so it isn't a Luxembourg-only entry price. OceanoHost's Windows option is Server 2012 R2, which left mainstream support years ago and shouldn't be the reason you pick a host.

## Is Luxembourg worth more than Germany or the Netherlands?

Often no. NovaNode says as much in its own FAQ: Germany has more providers and lower entry prices, and if jurisdiction and a few milliseconds to Luxembourg, Belgium and Lorraine don't matter for your workload, "a German server is the sensible choice." The same page calls the Netherlands one of Europe's largest hosting markets with the prices to match, hard to beat for a server that only needs to be somewhere in the EU. On France it notes larger providers and lower bulk pricing, with Lorraine sitting closer to Bettembourg than to Paris.

What the country does provide is concrete. NovaNode's servers sit in LuxConnect DC1.1 in Bettembourg, a Tier IV facility, on hardware the company owns rather than reselling another cloud, connected through its own AS199839 with peering at LU-CIX, BNIX and France-IX. NETsite.lu hosts in a high-security facility in Luxembourg City's Cloche d'Or district with multi-redundant connectivity. That combination of small-country jurisdiction and first-hop peering is the product.

On latency, one Luxembourg host's marketing page quotes Frankfurt at 4 ms, Paris at 8 ms, Amsterdam at 12 ms and London at 15 ms from a Luxembourg facility. Treat those as a vendor's own figures rather than a benchmark; no second source in this research confirmed them.

## 17% VAT and reverse charge: the line that decides your real price

Luxembourg's standard VAT rate is 17%, and how it lands on your invoice depends on who you are. NovaNode publishes the pattern clearly: consumers pay 17%, businesses with a valid EU VAT number outside Luxembourg are invoiced without VAT under the reverse-charge mechanism, and Luxembourg businesses pay 17%. Its own example is the useful one. A Belgian company with a VAT number pays no VAT at all, while a Belgian consumer pays 17% instead of Belgium's 21%.

That four-point gap changes cross-border price comparisons. A €5.83 plan is roughly €4.98 before tax, so a VAT-registered business outside Luxembourg is comparing that net figure against German or Dutch quotes, not against the gross one. A consumer in a 21% country gets a small structural discount by buying from a Luxembourg-domiciled seller.

Two things to keep straight. This is one host's published invoicing practice, not a rule every Luxembourg provider follows, so ask before you budget on it. And BuyVM prices in USD, which means the euro figures on price trackers are conversions rather than prices, and your card issuer adds its own conversion margin. Whether tax appears on a BuyVM invoice depends on how the seller is registered; the invoice at checkout is the authority. 👉 [See what each slice costs before add-ons](https://my.frantech.ca/aff.php?aff=7343)

## What "unmetered" means on a shared port

Every slice here advertises unlimited or unmetered traffic, and none of them means a dedicated pipe. BuyVM's slices run on shared ports with fair-share CPU. NovaNode is more explicit about the mechanics, and its wording is worth reading as a template for what any of these hosts means: each plan has a monthly reference level (5 TB on the smallest, rising to 7, 10, 15, 20 and 30 TB across the six plans), those levels are not quotas, exceeding one is not a breach and does not trigger a charge by itself, but sustained use well above a reference level that affects the network or other customers may lead to a review, an upgrade proposal or traffic management. The same page states that a displayed port speed is a maximum, not a guaranteed throughput.

For a VPN node or a small site, none of this matters. For a seedbox, a backup target or anything that pushes double-digit terabytes a month, it matters a lot, and the honest answer is that unmetered on a shared port is a different product from a guaranteed 1 Gbps line. If your workload is sustained throughput, ask the host what the port is actually provisioned at before you migrate.

## Mail ports and stock: two things that stop an order from working

Running your own mail server runs into a policy wall first. NovaNode closes TCP 25 and 465 on every new VPS by default to keep its IP ranges off blocklists, and opening them requires a support ticket. That's a common arrangement among budget hosts, and it turns a five-minute setup into a queue. BuyVM's acceptable use policy explicitly permits Tor exit nodes, so it isn't a provider that blocks everything unusual, but port 25 is still a pre-sales question worth asking if outbound mail is part of the plan.

Stock is the second wall. BuyVM's Luxembourg location shows as sold out in checkout snapshots taken in November 2026, and the location selector, not the plan list, is what tells you whether you can buy today. If you're planning a migration around a date, buy first and migrate after the server is in your hands.

## Where BuyVM is the right buy, and where it isn't

On raw cost per gigabyte of RAM, the slices are the cheapest thing in this comparison by a wide margin: $3.50 for 1 GB against €5.83 (about $6.30) at NovaNode including VAT, €6.50 at NETsite.lu and €15 at OceanoHost. Add the $3 filtered IP and you're still at the low end, and the $1.25 per 256 GB block storage makes a storage-heavy box cheaper than upgrading the plan.

The refund window is shorter than the local competition. BuyVM's published policy is 3 days; Infrawire and VerticHost both list 7. No separate renewal price is published for the slice range, so the list price is what you budget as long as the catalogue holds, with the caveat that the smallest slice bills annually rather than monthly.

It is the wrong buy in four situations. You want a managed server with a control panel and someone else handling the stack, which is VerticHost at €49 and up. You want cPanel included in the flow, which NovaNode and OceanoHost both offer as an add-on at checkout. You need Windows, since the slices are documented as Linux-capable KVM and licensing is a separate conversation. You need guaranteed throughput rather than unmetered fair use.

## Which slice fits which job, and what to confirm before paying

- VPN endpoint, monitoring node, IRC bouncer, backup target: Slice 512 at $2, annual billing, or Slice 1024 if you want monthly terms.
- One small web app with a database: Slice 2048 at $7.
- Media library or archive: Slice 1024 plus one or two block storage slabs at $1.25 per 256 GB.
- Compiling, containers or a handful of services: the larger KVM plans at $10 and $20, accepting metered transfer.

Before you pay, confirm six things: the billing term (the $2 slice is annual), that the location selector says Luxembourg, the tax and currency line on the invoice, whether the $3 filtered IP is worth it for a public-facing service, whether you need daily backups on top of free snapshots, and the 3-day refund window if you're testing rather than committing. 👉 [Start from BuyVM's KVM slice list](https://my.frantech.ca/aff.php?aff=7343)

## FAQ

**Is a Luxembourg VPS more expensive than a German one?**
At the entry level, yes, and Luxembourg providers say so themselves. NovaNode's FAQ points readers to Germany for lower entry prices and to the Netherlands for the deepest market. The premium buys Luxembourg jurisdiction and slightly better latency to users in Luxembourg, Belgium and Lorraine.

**Do I need a VAT number to order?**
No. A VAT number changes the invoice rather than the eligibility. EU businesses registered outside Luxembourg get reverse-charge invoicing with no VAT from hosts that follow the pattern NovaNode publishes; consumers pay 17% Luxembourg VAT at those hosts.

**Is unmetered bandwidth really unlimited?**
There's no hard quota on the BuyVM slices, but fair use applies and the port is shared. NovaNode publishes monthly reference levels between 5 TB and 30 TB and states plainly that port speeds are maximums, not guarantees. Plan for fair use, not for a dedicated line.

**Can I run Windows on a Luxembourg VPS?**
BuyVM's slices are documented as Linux-capable KVM, so treat Windows as a question for sales rather than an assumption. Among the local hosts, OceanoHost advertises Windows but only Server 2012 R2, a version that's long past mainstream support.
