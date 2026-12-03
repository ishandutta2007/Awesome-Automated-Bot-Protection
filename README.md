# Awesome-Automated-Bot-Protection

# Awesome Automated Bot Protection [![Awesome](https://awesome.re)](https://awesome.re)



Top Automated Bot Protection (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source automated bot protection software, proof-of-work & cryptographic AI scraper firewalls (Anubis / ALTCHA / Cloudflare Bot Fight Mode alternatives), Web Application Firewalls (WAFs) & behavioral IPS engines (CrowdSec / BunkerWeb / SafeLine), browser & TLS fingerprinting libraries (FingerprintJS / BotD / JA4), AI crawler tarpits & honeypots, distributed rate limiters, and commercial SaaS bot protection platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Proof-of-Work Firewalls, AI Scraper Blockers & Privacy-First CAPTCHAs](#proof-of-work-firewalls-ai-scraper-blockers--privacy-first-captchas)

  - [Behavioral IPS, Web Application Firewalls (WAFs) & Reverse Proxies](#behavioral-ips-web-application-firewalls-wafs--reverse-proxies)

  - [Browser, Headless Automation & TLS Fingerprinting Libraries (BotD / FingerprintJS / JA4)](#browser-headless-automation--tls-fingerprinting-libraries-botd--fingerprintjs--ja4)

  - [AI Crawler Traps, Tarpits & Honeypot Defense Tools](#ai-crawler-traps-tarpits--honeypot-defense-tools)

  - [Distributed Rate Limiting, L7 Throttling & DDoS Protection](#distributed-rate-limiting-l7-throttling--ddos-protection)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Proof-of-Work Firewalls, AI Scraper Blockers & Privacy-First CAPTCHAs



* [Anubis](https://github.com) - Open-source Web AI firewall utility that weighs the soul of your connection using SHA-256 proof-of-work challenges to stop aggressive AI crawlers and scrapers.

* [ALTCHA](https://altcha.org) - Self-hosted, GDPR-compliant, open-source proof-of-work CAPTCHA alternative with zero cookies or tracking to block spam, credential stuffing, and automated bots. ([Source Code](https://github.com))

* [Cap (Cap.js)](https://js.org) - Lightweight, modern open-source proof-of-work CAPTCHA designed for high performance, privacy, and seamless integration into web forms and APIs. ([Source Code](https://github.com))

* [mCaptcha](https://mcaptcha.org) - Free, open-source proof-of-work-based anti-spam and rate-limiting system protecting web endpoints without invasive user tracking. ([Source Code](https://github.com))

* [Friendly Captcha (Open-Source Client/Widgets)](https://friendlycaptcha.com) - Privacy-first crypto-puzzle bot protection widgets integrated across modern web frameworks. ([Source Code](https://github.com))

* [PoW-Captcha / Hashcash Implementations](https://github.com) - Collection of lightweight open-source cryptographic challenge-response middlewares for stopping headless form spam and automated scraping.



### Behavioral IPS, Web Application Firewalls (WAFs) & Reverse Proxies



* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral Intrusion Prevention System (IPS) and WAF engine that analyzes access logs in real time to block credential stuffing, scrapers, and malicious bots using crowdsourced threat intelligence. ([Source Code](https://github.com))

* [BunkerWeb](https://bunkerweb.io) - Next-generation open-source WAF and reverse proxy built on NGINX featuring automated antibot challenges (JS/Cookie/CAPTCHA), rate limiting, ModSecurity CRS, and bad-behavior banning. ([Source Code](https://github.com))

* [SafeLine WAF (Chaitin)](https://chaitin.com) - Self-hosted open-source Web Application Firewall powered by semantic analysis algorithms with built-in dynamic HTML/JS encryption and bot defense. ([Source Code](https://github.com))

* [Coraza WAF](https://coraza.io) - Enterprise-grade open-source Web Application Firewall written in Go, 100% compatible with OWASP ModSecurity Core Rule Set (CRS) for blocking automated scanner and bot signatures. ([Source Code](https://github.com))

* [open-appsec (Check Point)](https://openappsec.io) - Open-source machine-learning-based preemptive WAF and API security engine that adapts automatically to block zero-day attacks and automated bots. ([Source Code](https://github.com))



### Browser, Headless Automation & TLS Fingerprinting Libraries (BotD / FingerprintJS / JA4)



* [BotD (Fingerprint)](https://github.com) - Open-source JavaScript library for detecting browser automation tools (Puppeteer, Playwright, Selenium, PhantomJS) and headless browsers in real time.

* [FingerprintJS (Open Source)](https://github.com) - Popular open-source browser fingerprinting library that queries browser attributes to generate a visitor identifier for spotting multi-accounting and bot farms.

* [CreepJS](https://github.com) - Advanced open-source browser fingerprinting and lie-detection test suite identifying spoofed canvas, WebGL, audio, and navigator attributes used by stealth bots.

* [JA4+ Network Fingerprinting (FoxIO)](https://github.com) - Open-source suite of network fingerprinting methods (JA4, JA4S, JA4H, JA4T) for identifying bot clients, Python `requests`, Go `net/http`, and headless browsers at the TLS/HTTP handshake layer.



### AI Crawler Traps, Tarpits & Honeypot Defense Tools



* [Nepenthes](https://zadzmo.org) - Open-source HTTP tarpit and endless labyrinth generator designed specifically to trap and waste the compute of aggressive AI web scrapers.

* [Endlessh](https://github.com) - Classic open-source tarpit concept extended across SSH/HTTP services to tie up automated scanners and crawler threads indefinitely.

* [ai.robots.txt](https://github.com) - Community-maintained open-source list of AI scraper user-agents and IP ranges with ready-to-use NGINX, Apache, Caddy, and HAProxy blocking rules.



### Distributed Rate Limiting, L7 Throttling & DDoS Protection



* [Envoy Rate Limit Service](https://github.com) - Open-source Go/gRPC distributed rate-limiting service for throttling high-velocity API and scraping traffic behind Envoy or Kong.

* [HAProxy (Stick Tables)](https://haproxy.org) - High-performance TCP/HTTP load balancer utilizing in-memory stick tables to detect and tarpit abusive bot request rates and HTTP error spikes. ([Source Code](https://github.com))

* [Fail2Ban](https://fail2ban.org) - Proven open-source intrusion prevention framework that scans web/auth logs for brute-force bots and updates firewall rules dynamically. ([Source Code](https://github.com))



---



## Sector Overview & Market Dynamics

The dedicated **Bot Management & Bot Security** market is estimated at roughly **$1.2 billion to $2.2 billion** globally (growing at ~18%–20% CAGR), driven by the surge in automated scraping, credential stuffing, and malicious AI-agent traffic. The sector is **moderately fragmented**: a concentrated core of major cloud/CDN and enterprise security vendors (such as Cloudflare, Akamai, Imperva/Thales, HUMAN Security, and DataDome) commands significant market share, while a vibrant layer of specialized startups competes on niche vectors like API security, cryptographic proof-of-work, and mobile/agentic bot defense.

## SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [AWS WAF Bot Control](https://amazon.com) | Managed AWS edge rule group providing visibility and control over common and targeted bots, headless browsers, and scrapers. | **$10.00/mo** per Web ACL + $10.00/M requests (Targeted); $0.60/M base WAF | **Free forever:** First **10M requests/mo** (Common) and **1M requests/mo** (Targeted) | **~$2T+** Market Cap (Amazon) |
| [Cloudflare Bot Management & Robot Protection](https://cloudflare.com) | Global edge bot mitigation platform combining machine learning, behavioral analysis, TLS fingerprinting, AI Labyrinth traps, and Turnstile invisible challenges to block automated abuse. | **Custom Enterprise** (typically **$2,000+/mo** annual contract) | **No free trial** for full Bot Management; **Free forever** basic Bot Fight Mode on Free/Pro plans | **~$100B–$119B** Market Cap ($2.5B+ TTM rev) |
| [Cloudflare Turnstile](https://cloudflare.com) | Smart, privacy-preserving, frustration-free CAPTCHA replacement verifying real human visitors without visual puzzles. | **$0** (Enterprise custom for off-label/SLA) | **Free forever:** **Unlimited** verifications, up to **20 widgets**, 7-day analytics | **~$100B–$119B** Market Cap ($2.5B+ TTM rev) |
| [Imperva Advanced Bot Protection (Thales)](https://imperva.com) | Cloud WAAP and automated bot mitigation solution defending web, mobile, and API channels against account takeover, scraping, and business-logic abuse. | **~$59+/mo** (bundled entry tiers; Enterprise custom quote) | **30-day free trial** on Cloud Application Security platform | **~$52B–$54B** Market Cap (~$25B–$26B rev, Thales) |
| [F5 Distributed Cloud Bot Defense](https://f5.com) | Enterprise multi-cloud bot mitigation service analyzing telemetry across networks to block automated fraud and account takeover attacks. | **~$5,000/mo** (baseline enterprise deployments) | **Free enterprise trial** (time-limited PoC via F5 sales) | **~$18B–$24B** Market Cap ($3.42B FY26 rev) |
| [Akamai Bot Manager](https://akamai.com) | Enterprise edge bot management solution identifying and mitigating sophisticated credential-stuffing, scraping, and inventory-hoarding bots at global scale. | **Custom Enterprise** (typically **$2,000+/mo** based on traffic) | **PoC / Guided trial** only (no self-serve free tier) | **~$13.5B–$14.6B** Market Cap ($4.39B TTM rev) |
| [Fastly Bot Management](https://fastly.com) | Edge cloud security solution combining client-side and server-side signal analysis to detect and block automated abuse in real time. | **$50/mo** minimum (Fastly delivery prerequisite) + custom add-on | **No free tier** for Bot Management (basic CDN testing includes 100 GB) | **~$2.5B–$2.86B** Market Cap ($719M TTM rev) |
| [Radware Bot Manager](https://radware.com) | AI-driven bot management platform leveraging intent-based deep behavioral analysis to distinguish human users from automated threats. | **~$740/mo** (basic tiers; scales with traffic) | **30-day free trial** (PoC or via AWS Marketplace) | **~$1.5B–$1.6B** Market Cap ($326M TTM rev) |
| [HUMAN Security (formerly PerimeterX & White Ops)](https://humansecurity.com) | Enterprise cyber defense platform protecting organizations from sophisticated bot attacks, account takeover (ATO), scraping, and digital ad fraud. | **~$7,800/mo** (~$100,000+/yr estimated enterprise contract) | **PoC / Demo** only (no self-serve free trial) | **~$1.5B** Valuation ($100M+ ARR) |
| [DataDome](https://datadome.co) | Real-time AI-powered bot and online fraud protection platform safeguarding mobile apps, websites, and APIs against scraping, credential stuffing, scalping, and DDoS. | **$3,830/mo** (Essentials plan) | **30-day free trial** (Detection mode; active blocking requires paid plan) | **~$70M+** Est. Revenue ($82M+ Funding) |
| [Arkose Labs](https://arkoselabs.com) | Bot management and account security platform combining continuous behavioral telemetry with interactive enforcement challenges to bankrupt automated attacks. | **Custom Enterprise** (annual license + volume-based) | **PoC / Demo** only (no self-serve free trial) | **~$46.9M** Est. ARR ($107M Funding) |
| [Kasada](https://kasada.io) | Modern anti-bot and scraper defense platform using client-side cryptographic proof-of-work and dynamic obfuscation with zero CAPTCHAs. | **~$3,000+/mo** ($20k–$200k+/yr estimated annual contract) | **PoC / Demo** only (no self-serve free trial) | **$60M+** Total Funding (Private) |
| [hCaptcha Enterprise](https://hcaptcha.com) | Privacy-focused anti-bot and human verification platform protecting login, signup, and checkout flows against automated abuse. | **$99/mo** (Pro, billed annually; Enterprise custom) | **Free forever:** **10,000 requests/mo** (Basic tier) | **~$8M–$10M+** Est. Revenue (Intuition Machines) |
| [Netacea](https://netacea.com) | Agentless server-side bot detection and mitigation platform utilizing Intent Analytics™ machine learning to stop credential stuffing, scraping, and carding. | **~$30,000/yr** (~$2,500/mo core enterprise tier) | **PoC / Guided evaluation** only (no self-serve free trial) | **~$3.8M–$7.2M** Est. ARR ($12.2M–$30M Funding) |
