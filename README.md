# DDoS protection $3 a month on BuyVM: what one protected IP actually buys, what the 3500Gbps pool really means, and who should skip it

BuyVM sells DDoS protection at **$3.00 per month, per IP address**, in every location it operates. It's an addon, not a plan: you get a Path.net-filtered IP that you bind to a VPS you already rent, and the account must have an active VPS before the order will go through. The 3500Gbps+ / 700 million packets-per-second figure on the sales page is a pool shared by every protected customer in that location, not capacity set aside for your server.

Those three facts answer most of what people actually want to know when they search for cheap DDoS protection. What follows is the rest: the two things you can buy, what the filtering covers and what it explicitly does not, how to configure it in the Stallion panel, what the monthly bill really looks like, and where a $3 IP is the wrong purchase.

> **Quick verdict.** If you run a game server, voice server or small API on a BuyVM VPS and you've been nullrouted at least once, one protected IP at $3/month is the whole purchase. Two protected services means two IPs and $6/month. You do not need the $50/month bring-your-own-block option unless you own a /24.
> 👉 [Get a $3/month protected IP for your BuyVM VPS](https://my.frantech.ca/aff.php?aff=7343)

## The two things you can actually buy

BuyVM doesn't tier its DDoS protection into Basic/Pro/Enterprise. There is one protected-IP SKU and one bring-your-own-IP option, and both are billed monthly.

| Option | What you get | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| **DDoS Protected IP** | One Path.net-filtered IP bound to an active VPS. Includes per-IP firewall rules and application filters in Stallion. | **$3.00/mo per IP** | Monthly, all locations | [Add a protected IP](https://my.frantech.ca/aff.php?aff=7343) |
| **BYOIP /24 block** | Your own IP block (no smaller than a /24) filtered by Path.net | **$50/mo per /24** | Monthly | [Order via the same cart](https://my.frantech.ca/aff.php?aff=7343) |

VPS cost is not included in either line. The DDoS page quotes the addon only, so your real monthly figure is your slice price plus $3 for each protected IP.

The BYOIP option is for people who already announce their own address space and want Path.net scrubbing in front of it. A /24 is 256 addresses; if that sentence doesn't describe your setup, ignore the $50 line entirely.

## What 3500Gbps means, and what it doesn't

BuyVM's own FAQ is unusually direct about this: the filtering capacity "is not dedicated to you but is a pooled resource shared in each location by all DDoS protected customers." So 3.5Tbit+ and 700Mpps describe the size of the scrubbing wall in front of the location, not a per-customer guarantee. It's the same model most budget providers use, and it's why the price is $3 instead of $300.

The filtering itself is provided by Path.net, and it runs always-on rather than kicking in after detection. BuyVM describes it as 24/7/365 filtering with no nullrouting of protected IPs.

The number BuyVM puts forward as evidence is a Minecraft community that took an attack of **nearly 200Gbps at 57.6 million packets per second** and, per the company's own writeup, stayed online through the whole thing without lag and without a nullroute. Treat that as a vendor's own account of a customer incident, not an independently audited benchmark. It does tell you the filtering has handled traffic well above what a typical game server will ever see.

## What the $3 covers, and where the coverage stops

The flood list is long. Grouped, it comes down to three families:

- **Volumetric floods**: TCP, UDP, UDP fragmentation, HTTP GET/POST floods, XORDDoS.
- **Reflection and amplification**: NTP, DNS, Chargen, SSDP/UPnP, SNMP.
- **Resource exhaustion**: SYN / spoofed SYN / SYN-ACK floods, invalid ports, private-IP attacks, Slowloris and RUDY, HOIC/LOIC.

The wiki version of the list adds SSL renegotiation and exhaustion, DNS cache poisoning, SIP request floods, Sockstress, ApacheKiller and a set of named botnets. Layer 3 and Layer 4 floods are the core of the product, and that's what a game server or voice server gets hit with.

Layer 7 is where you need to read the fine print.

The 99.9% uptime SLA **does not cover downtime caused by application layer floods**. BuyVM states this on both the product page and the wiki. Separately, some HTTP L7 protection and the Minecraft filter require you to open a support ticket to have them enabled. So the accurate expectation is: the pipe is protected out of the box, the application layer is protected after you configure it and, in some cases, after a human turns it on.

Application filters currently offered by Path.net:

- TeamSpeak 3
- OpenVPN (UDP)
- Half-Life 2 / Source Server
- FiveM Server (BETA)
- RAKNET (Rust, Minecraft Bedrock, Geyser and similar)
- TCP SYNPROXY (any TCP application)

Minecraft and HTTP L7 filters are the ones flagged as needing a ticket. BuyVM also says custom rules can sometimes be arranged if you can show them a flood getting through.

## Setting it up yourself in Stallion

Nothing about this is automatic beyond the IP assignment. The DDoS firewall lives in the Stallion panel and applies per IP, and it only works on Path.net-protected addresses.

1. Open the VPS in Stallion and go to the **Networking** tab.
2. Click the gear next to the protected IP and choose **Configure DDOS Protection**.
3. You get two tabs: **Firewall Rules** and **Application Filters**.

Firewall rules match on source address, protocol, and source/destination ports, with optional descriptions. More specific rules win over broader ones, and BuyVM's recommended approach is to deny everything and then allow only the traffic you need. That default matters: a fresh protected IP doesn't come with a tuned rule set for your workload.

If you want the protected IP to be the address your server actually uses, enable it, disable the unprotected one, pick it in the **Main IP Address** dropdown, save, then reboot the VPS or restart networking. Verify with `curl ipinfo.io`; on Windows Server 2016 that works in Command Prompt, on 2012 you'll need to visit the site in a browser.

New protected IPs are bound automatically at order time. Ordering one later, as an upgrade, takes anywhere from 5 minutes to a few hours depending on the time of day.

👉 [Add a protected IP to an existing BuyVM VPS](https://my.frantech.ca/aff.php?aff=7343)

## What the monthly bill actually looks like

The $3 is per IP, monthly, and the DDoS page doesn't advertise an annual prepay discount for the addon. Your total is:

**VPS price + ($3 × number of protected IPs)**

A single game server with one protected IP is one $3 line. A community running a game server plus a TeamSpeak box behind separate IPs is $6/month in protection. Ten protected IPs is $30/month, at which point you should be asking whether ten addresses need scrubbing or whether a reverse proxy would do the same job for less.

For context on how the price compares to the big clouds, BuyVM's own KVM slice page notes that AWS charges an additional **$10.00/month per IP** for DDoS protection capped at 10Gbps, against BuyVM's $3 for the pooled 3.5Tbit+ service. That's the vendor's own comparison and worth reading as such, but the direction of the gap is real: hyperscaler DDoS addons are priced per IP per month at multiples of this.

👉 [See the $3/IP DDoS addon in the order flow](https://my.frantech.ca/aff.php?aff=7343)

## Three other "$3-ish" routes, and why they don't compare directly

If you're shopping on price alone, two other providers show up near this number. Neither is a like-for-like swap.

**Gateway Sentry** prices network DDoS protection at **$3.50 per TB plus $4.39 per IP**, with 2.1+ Tbps of capacity, sub-second mitigation, L3–L7 coverage, and no contracts or minimums. The billing model is the difference: it's usage-based, so the per-TB component scales with how much traffic, clean or dirty, passes through. A quiet month can cost less than $3; a month with a sustained attack costs more. You cannot convert $3.50/TB into a per-IP monthly figure and declare a winner.

**CloudCone** lists always-on DDoS at **$3.50 per IP**, up to 1Tb/s, up to Layer 7, 1Gb/s uplink, no nullrouting, and requires buying the protected IP on top of your existing unprotected one. Their page also warns that protected uplinks carry a small latency penalty and sometimes block ICMP. That page is dated **2017-05-18**, so treat the price as historical rather than current.

One more thing worth flagging: a handful of hosts publish DDoS pages that match BuyVM's word for word, down to the Minecraft case study and the comparison table. Identical copy from another brand is a reseller or a scrape, not independent confirmation of the price or the capacity.

## Who should not buy this

**Pure web properties that already sit behind a CDN.** If Cloudflare or a similar proxy is terminating your traffic, the attack surface in front of your VPS is mostly your origin IP, and hiding that IP is cheaper than filtering it.

**Servers that have never been nullrouted.** BuyVM's own wiki says it plainly: if you don't know what this is and haven't received a nullroute notice, "it's unlikely you need this." That's the vendor telling you not to buy.

**Anyone who wants a fully managed L7 shield.** The SLA excludes application-layer floods, several L7 filters need a ticket, and the firewall starts empty. If you won't log in and write rules, you're paying $3 for volumetric filtering only.

**Static sites and side projects with no realtime component.** Game servers and voice servers get attacked because taking them down is visible and satisfying to the attacker. A brochure site rarely attracts that.

## Picking your configuration

- **One game server, one IP** → one DDoS Protected IP at $3/month, RAKNET or Source filter applied, done.
- **Game server plus voice server** → two protected IPs, $6/month. TeamSpeak 3 and OpenVPN (UDP) both have dedicated filters.
- **Minecraft or a custom HTTP service** → same $3 IP, but open a ticket for the Minecraft or HTTP L7 filter instead of assuming it's on.
- **You own a /24** → the $50/month BYOIP route, which is a different conversation with a different audience.
- **You just want the cheapest possible protection on a hobby box** → one IP, volumetric filtering, deny-all firewall, and accept that L7 is your problem.

Before you order, confirm two things: the account already has an active VPS to bind the IP to, and you know the protected IP has to be set as the Main IP in Networking (then a network restart) before your server actually answers on it.

👉 [Order a $3/month protected IP from BuyVM](https://my.frantech.ca/aff.php?aff=7343)
