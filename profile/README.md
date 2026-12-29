# CTI Tools

Open-source threat-intelligence tooling for defenders, built by [Andrea Fortuna](https://andreafortuna.org).

## Projects

- **DaLeMoS** — generic CTI alerting: aggregates data breaches, ransomware victim claims, phishing and malware URLs, infostealer and threat-actor Telegram channels, NoName057(16) DDoS targets and Italian authority alerts into MongoDB, with deduplication, source-health tracking, Telegram alerts and RSS/JSON feeds.
- **ctifeeds** — the live feeds produced by DaLeMoS: https://ctifeeds.andreafortuna.org, with alerts on Telegram at https://t.me/ctifeeds.

Feed items are third-party claims, aggregated as published by their sources and not independently verified. Phishing and malware URLs are defanged and never clickable.
