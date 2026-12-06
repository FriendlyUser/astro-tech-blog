---
title: "Why proxies matter for scraping, monitoring and geo-testing (and why I recommend IPRoyal)"
description: "What a proxy does, the problems it solves for developers (rate limits, geo-restricted content, keeping your own IP clean), the four proxy types, and how to use IPRoyal's rotating and sticky residential proxies from curl, httpx and Playwright."
tags: ["Proxies", "Web Scraping", "Networking", "Python", "HTTPX", "IPRoyal"]
pubDate: "2026-12-06T16:00:00.000Z"
imgSrc: "/imgs/2026/why_proxies_matter_iproyal.webp"
imgAlt: "A script sending requests through a proxy gateway that fans out to exit IPs in the US, Germany and Japan before reaching a target site"
---

:::note[Disclosure]
The IPRoyal links in this post are referral links. If you sign up through one, I may earn a commission, at no extra cost to you.
:::

Sooner or later, any program that talks to websites runs into the same wall. A price tracker works for a week and then starts getting `403`s. A scraper that was fine at 10 requests a minute gets a CAPTCHA at 100. A checkout page looks right from your desk but shows the wrong currency to customers in Germany. All three problems come down to one thing: **the website decides what to show you based on your IP address**.

A proxy lets you choose that IP address. This post covers what proxies do, why they matter for everyday developer work, the four kinds you can buy, and how to use <a href="https://iproyal.com/?r=943115" rel="sponsored noopener">IPRoyal</a>, the provider I recommend, from curl, Python and Playwright.

## What a proxy does

A forward proxy is a server that makes requests on your behalf. Your program connects to the proxy, the proxy connects to the website, and the website sees the proxy's IP address instead of yours. A proxy *provider* runs a gateway in front of a large pool of these exit IPs. You connect to one address and choose (or let it choose) which exit IP your request leaves from.

```mermaid
graph LR
    A["Your script<br>(curl, httpx, Playwright)"] -->|"user:pass@gateway"| B["Proxy gateway"]
    B --> C1["Exit IP<br>United States"]
    B --> C2["Exit IP<br>Germany"]
    B --> C3["Exit IP<br>Japan"]
    C1 --> D["Target website"]
    C2 --> D
    C3 --> D
```

For HTTPS sites, the proxy never sees your traffic in plain text. The client sends a `CONNECT host:443` request, the proxy opens a TCP tunnel to the site, and TLS runs end to end through that tunnel. The proxy only knows which host you connected to and how many bytes went each way.

## Why proxies matter

### Per-IP rate limits and blocks

Almost every site limits how many requests one IP can make, and anti-bot services score IPs by their past behaviour. A job that sends everything from one IP is fragile: one ban stops the whole run. Spreading requests over many IPs keeps each one under the limit, and losing one IP costs you a single request instead of the job.

This matters for more than scraping:

- **Price and stock monitoring.** Checking a few thousand product pages a day is a normal business task, and it's exactly the pattern rate limiters are built to stop.
- **SEO and search rank tracking.** Search engines personalise and throttle results by IP and location.
- **Market and investment research.** Collecting public listings, filings or review data over weeks needs a collector that doesn't get cut off halfway through.

### Seeing what users in other countries see

Content changes with location: prices, currencies, product availability, cookie banners, search results, ads, even which CDN edge you hit. If you only ever test from your own connection, you only ever see one version of your site.

With a proxy in the right country (or state or city), you can:

- check that localised pricing and tax display are correct before customers report them,
- verify that geo-blocked or region-gated features behave as designed,
- confirm that a GDPR consent banner appears for EU visitors and not elsewhere,
- see which ads and affiliate offers run in each market (ad verification).

### Keeping your own IPs out of it

If a scraper runs on the same server as your production app, every block it earns lands on your server's IP. That can hurt things that have nothing to do with scraping: outbound email, webhooks, and third-party APIs that check IP reputation. Sending collection traffic through a proxy keeps your infrastructure's reputation separate from your data-collection jobs. It also means a research script on your laptop doesn't reveal your home IP to every site it touches.

### Checking from many places at once

Uptime and latency checks from one location only tell you that the site works from that location. Routing the same check through exit IPs in several regions shows you regional outages, misconfigured geo-routing and slow edges that a single vantage point would miss.

## The four types of proxy

Providers sell four kinds of IP, and the difference is where the IP address comes from. That decides how websites treat it.

| Type | Where the IP comes from | Good at | Trade-offs | Usually billed |
|---|---|---|---|---|
| Datacenter | Cloud and hosting providers | Speed, low cost, stable IPs | Sites can tell the IP belongs to a hosting company, so strict sites block them first | Per IP |
| Residential | Home internet connections, through ISPs | Look like ordinary visitors; large pools; city-level targeting | Slower and more variable than datacenter | Per GB of traffic |
| ISP (static residential) | Addresses registered to consumer ISPs, hosted in data centers | Residential reputation with datacenter speed; the IP stays the same | Fewer locations; you pay per IP | Per IP, per month |
| Mobile | 3G/4G/5G carrier networks | Highest trust: carriers share each IP among many real phone users | Most expensive | Per day or per GB |

A rough rule: start with datacenter proxies for lenient sites and internal testing. Move to residential when sites start blocking datacenter ranges or you need precise locations. Use ISP proxies when you need one stable identity, such as a long-lived logged-in session. Use mobile only when nothing else gets through.

## Why I recommend IPRoyal

<a href="https://iproyal.com/?r=943115" rel="sponsored noopener">IPRoyal</a> is the provider I recommend. Here's why.

**Residential traffic doesn't expire.** This is the big one for side projects. Many proxy plans are monthly, so the gigabytes you don't use are gone at the end of the cycle. IPRoyal's residential traffic stays on your account until you use it. You can buy a block of traffic for a scraper you run in bursts, use some this month and the rest in six months, and nothing is wasted.

**Pay as you go, no subscription required.** You can buy a small amount of residential traffic to try it out, without committing to a monthly plan, and the per-GB price drops as you buy more. The [pricing page](https://iproyal.com/pricing/) has the current tiers.

**A large pool with precise targeting.** By IPRoyal's own count, its residential network has more than 60 million IPs in 195+ countries. You can target by country, state or city, which is what geo-testing needs.

**Rotating or sticky, per request.** By default, you get a fresh IP for each new connection. Add a session ID and the same IP stays with you for anywhere from 1 second to 7 days. That's long enough for a multi-step checkout test or a logged-in crawl.

**Every proxy type from one account.** Residential, ISP, datacenter and mobile proxies are all in the same dashboard. When a project outgrows one type, you don't need a second provider.

**No SDK lock-in.** All the options (country, session, lifetime) go in the proxy password, so anything that accepts a normal proxy URL works: curl, `requests`, `httpx`, Scrapy, Playwright, Puppeteer and browser extensions. HTTP, HTTPS and SOCKS5 all use the same endpoint.

**Built for more than one project.** Sub-users let each project or client have its own credentials, and an API can generate proxy lists for tools that want a file of `host:port:user:pass` lines.

If any of that fits what you're building, <a href="https://iproyal.com/?r=943115" rel="sponsored noopener">create an IPRoyal account here</a> and try it with a small amount of traffic first. The rest of this post shows how to use it.

## Using IPRoyal residential proxies

Every residential request goes to one gateway: `geo.iproyal.com:12321`. Your username stays as it is, and the options are appended to your password with underscores. The [rotation](https://docs.iproyal.com/proxies/residential/proxy/rotation) and [location](https://docs.iproyal.com/proxies/residential/proxy/location) docs list every key. These are the ones you'll use most:

| Password suffix | What it does |
|---|---|
| `_country-us` | Exit from the United States (ISO 3166-1 alpha-2 code). A comma-separated list picks one of them at random. |
| `_country-us_state-iowa` | Narrow the exit IP to a state (city targeting works the same way). |
| `_session-ab12cd34` | Keep the same IP for this session. The ID must be exactly 8 letters or digits. |
| `_lifetime-10m` | How long the sticky session lasts: one unit, from `1s` up to `7d`. |

### curl

The fastest way to check your credentials is to ask an IP-echo service which address it sees:

```bash
# Rotating: a German exit IP, a different one on each run
curl -x "http://USERNAME:PASSWORD_country-de@geo.iproyal.com:12321" https://api.ipify.org

# Sticky: the same US exit IP for the next 10 minutes
curl -x "http://USERNAME:PASSWORD_country-us_session-ab12cd34_lifetime-10m@geo.iproyal.com:12321" https://api.ipify.org
```

### Python with httpx

Keep the credentials in environment variables and build the proxy URL in one place:

```python
import os
import secrets

import httpx

USER = os.environ["IPROYAL_USER"]
PASSWORD = os.environ["IPROYAL_PASS"]
GATEWAY = "geo.iproyal.com:12321"


def proxy_url(country: str | None = None, sticky_for: str | None = None) -> str:
    """Build an IPRoyal residential proxy URL.

    country: ISO code such as "us" or "de"; None lets the gateway pick.
    sticky_for: keep one IP for this long ("10m", "2h", "7d"); None rotates.
    """
    password = PASSWORD
    if country:
        password += f"_country-{country}"
    if sticky_for:
        # Session IDs must be exactly 8 alphanumeric characters.
        password += f"_session-{secrets.token_hex(4)}_lifetime-{sticky_for}"
    return f"http://{USER}:{password}@{GATEWAY}"
```

There's one catch with rotating proxies. **The gateway picks an exit IP per connection, not per request.** For an HTTPS site, the client opens one `CONNECT` tunnel through the gateway, and an `httpx.Client` keeps that tunnel open and reuses it for the next request to the same host. With the default settings, three requests from one client go through one tunnel, so all three come from the same exit IP. To get a new IP every time, tell the client not to keep idle connections:

```python
# Rotating: a new tunnel, and so a new exit IP, for every request
rotating = httpx.Client(
    proxy=proxy_url(country="us"),
    limits=httpx.Limits(max_keepalive_connections=0),
    timeout=30,
)

# Sticky: one German IP for 10 minutes, and keep-alive is fine
sticky = httpx.Client(proxy=proxy_url(country="de", sticky_for="10m"), timeout=30)

with rotating, sticky:
    for _ in range(3):
        print("rotating:", rotating.get("https://api.ipify.org").text)
    for _ in range(3):
        print("sticky:  ", sticky.get("https://api.ipify.org").text)
```

I checked this with `httpx` 0.29 against a local `CONNECT` proxy that counted tunnels. The default client sent three requests through one tunnel; with `max_keepalive_connections=0` it opened three. The same applies to `requests.Session` and most other clients that pool connections. If your "rotating" proxy keeps returning the same IP, connection reuse is the first thing to check.

### Playwright: see the page as a visitor from another country

Browsers take the proxy server and credentials separately. This takes a screenshot of a page as a visitor from the UK sees it:

```python
import os

from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(
        proxy={
            "server": "http://geo.iproyal.com:12321",
            "username": os.environ["IPROYAL_USER"],
            "password": os.environ["IPROYAL_PASS"] + "_country-gb",
        }
    )
    page = browser.new_page()
    page.goto("https://example.com/pricing")
    page.screenshot(path="pricing-gb.png", full_page=True)
    browser.close()
```

Run it once per market (`_country-de`, `_country-jp`, and so on) and you have a visual check of localised pricing that you can repeat before every release.

## Use proxies responsibly

A proxy changes where a request comes from. It doesn't change whether you're allowed to make it. A few rules keep a project on the right side of that line:

- **Read the site's terms and `robots.txt`**, and don't collect data from behind a login without permission.
- **Throttle anyway.** Spreading requests over many IPs is about resilience, not about hitting a site harder than a reasonable visitor would. Cache what you've already fetched.
- **Be careful with personal data.** Public pages can still contain personal information, and privacy laws such as the GDPR apply to how you collect and store it.
- **Prefer an official API** when one exists. It's more stable than scraping HTML anyway.

For a free starting point, my earlier post on [scraping a free proxy list and rotating proxies with Python requests](/posts/tech/2024/getting_started_with_requests_and_proxies/) shows the do-it-yourself approach. It also shows why it doesn't last: free proxies are slow, short-lived and often already blocked. When you need proxies that keep working, <a href="https://iproyal.com/?r=943115" rel="sponsored noopener">IPRoyal</a> is where I'd start.
