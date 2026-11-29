### Hi, I'm Saeed Yari

Senior Software Engineer · Backend & DevOps · Payments, based in Tehran, Iran. Open to relocation to Europe.

I have spent 8 years building payment, wealth management and social media automation platforms in Go, PHP and Python.

At Ronexer I work on ClearSettlePay, a multi-tenant payment aggregator (Pay-In/Pay-Out via PSPs, ledger, USDT settlement, reconciliation, risk). I design its money path with the tech lead and own the integration of its second PSP.

[Website](https://saeedyari.com) · [LinkedIn](https://www.linkedin.com/in/itssaeedyari) · [Email](mailto:saeedyari.work@gmail.com)

**Stack:** Python, Go, PHP, FastAPI, Laravel, PostgreSQL, Redis, Apache Kafka, Docker, Kubernetes, Prometheus, Grafana

#### Selected work

- ClearSettlePay reached pre-launch in 3 months with a 10-person team working by AI-automation-driven development: engineers decide, specify and verify, and AI agents write all code. I introduced OpenSpec there and help build the knowledge mesh that is its source of truth. The 85K-line backend holds 98% test coverage and A ratings in SonarQube.
- Its money path rests on one double-entry ledger for every fund movement, a model the board adopted. I specified sign-in to 13 OWASP ASVS 5.0 controls, and my audit of 68 AI-written changes caught 2 critical money-path defects.
- At NovinHub, led a 5-person team on a high-load PHP monolith used by 300K+ businesses. Moving heavy webhook processing into queue workers cut latency by up to 60%, and uptime rose from about 98% to 99.9%.
- At Pinvest, scaled a wealth management platform to 600K+ users and 9M+ transactions, leading 4 engineers. I built its stock-market connection engine in Go, and the engineering standards I set reduced production incidents by 35%.
- At Zoodipay, built Payment Facilitator and payment gateway services in PHP (Laravel) for 500+ business clients.

#### Projects

- [PCI DSS MCP server](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant) (open source): an offline PCI DSS v4.0.1 lookup and code, config and payment-page checks for AI assistants. [Announcement](https://saeedyari.com/blog/open-source-pci-dss-mcp-server).
- [DoctorPay](https://doctorpay.ir) (freelance): a Care Now, Pay Later platform. I wrote most of its Go (Kratos) merchant module: 30+ gRPC/REST endpoints, contract-first in Protocol Buffers.
- [Moshaverline](https://moshaverline.com) (freelance): upgraded the consulting platform from Laravel 6 to 8 and restructured its MariaDB data access.

#### How I work

Backend first, but I own the path to production too: CI/CD, Docker, Kubernetes and observability. I work spec-driven and AI-assisted (Claude Code, Cursor). Most of my code lives in private company repositories.

I'm looking for senior backend or team lead roles on payment, fintech or other high-load platforms in Europe. Reach me by [email](mailto:saeedyari.work@gmail.com).
