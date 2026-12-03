<h1 align="left">Hi, I'm Saeed Yari</h1>

<p align="left">
  <b>Senior Software Engineer · Backend &amp; DevOps · Payments</b>
</p>

<p align="left">
  💳 Payments &amp; Fintech • Payment Aggregation • Double-Entry Ledgers • PSP Integration<br>
  ⚙️ Backend • Python • Go • PHP • FastAPI • Laravel<br>
  🚀 DevOps • Docker • Kubernetes • CI/CD • Observability<br>
  🛡️ Security &amp; AI Tooling • OWASP ASVS • PCI DSS • Model Context Protocol (MCP)
</p>

<p align="left">
  <a href="https://saeedyari.com">Website</a> · <a href="https://www.linkedin.com/in/itssaeedyari">LinkedIn</a> · <a href="mailto:saeedyari.work@gmail.com">Email</a>
</p>

---

<h2 align="left">About Me</h2>

<p align="left">
  I'm <b>Saeed</b>, a senior software engineer with 8 years of experience, most of it in <b>payments and fintech</b>.
</p>

<p align="left">
  At <b>Ronexer</b> I work on ClearSettlePay, a multi-tenant payment aggregator (Pay-In/Pay-Out via PSPs, ledger, USDT settlement, reconciliation, risk). I design its money path with the tech lead and own the integration of its second PSP. Before that I led development teams at <b>NovinHub</b> and <b>Pinvest</b>, where the platform grew to 600K+ verified active users and 9M+ transactions.
</p>

<p align="left">
  I work backend first, but I own the path to production too: CI/CD, Docker, Kubernetes and observability. On my current team AI agents write all the code, and engineers decide, specify and verify.
</p>

---

<h2 align="left">What I Build</h2>

<p align="left">
  💳 Payment platforms: Pay-In/Pay-Out, PSP integrations, settlement and reconciliation<br>
  📒 Money paths on insert-only double-entry ledgers, with idempotency keys and a transactional outbox<br>
  🔐 Sign-in and access control specified against OWASP ASVS 5.0<br>
  ⚡ High-load backends that move heavy work off the request path into queue workers<br>
  📈 Observability and zero-downtime delivery on Kubernetes<br>
  🤖 MCP servers that give AI assistants tools and sources they can cite
</p>

---

<h2 align="left">Core Expertise</h2>

<table>
  <tr>
    <td><b>Backend</b></td>
    <td>Python, Go, PHP, FastAPI, Laravel, Kratos, gRPC, Protocol Buffers, REST APIs</td>
  </tr>
  <tr>
    <td><b>Payments &amp; Fintech</b></td>
    <td>Payment aggregation, Pay-In / Pay-Out, PSP integration, Double-entry ledger, Idempotency, Settlement, Reconciliation</td>
  </tr>
  <tr>
    <td><b>Architecture</b></td>
    <td>Modular monolith, Domain-Driven Design, Event-driven architecture, Transactional outbox, Multi-tenancy, Apache Kafka, RabbitMQ</td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>PostgreSQL, MySQL, MariaDB, Redis, MongoDB</td>
  </tr>
  <tr>
    <td><b>DevOps</b></td>
    <td>Docker, Kubernetes, Docker Swarm, Jenkins, GitLab CI/CD, GitHub Actions, Ansible, HAProxy, Nginx, AWS</td>
  </tr>
  <tr>
    <td><b>Observability</b></td>
    <td>Prometheus, Grafana, ELK Stack, OpenTelemetry, Sentry</td>
  </tr>
  <tr>
    <td><b>Security</b></td>
    <td>OWASP ASVS 5.0, OWASP Top 10, TOTP 2FA, Argon2id, RBAC, Audit trails</td>
  </tr>
  <tr>
    <td><b>AI Tooling</b></td>
    <td>Model Context Protocol (MCP), Claude Code, Cursor, Spec-driven development (OpenSpec)</td>
  </tr>
  <tr>
    <td><b>Leadership</b></td>
    <td>Team leadership (4-5 engineers), Hiring, Mentoring, Release management, Engineering standards</td>
  </tr>
</table>

---

<h2 align="left">Open Source</h2>

<table>
  <tr>
    <td><b><a href="https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant">PCI DSS MCP Server</a></b></td>
    <td>MCP server that gives AI assistants a PCI DSS v4.0.1 lookup built locally from your own copy of the standard, plus static checks for code, infrastructure config and payment pages. 11 read-only tools, offline, card numbers and secrets masked in every result, OWASP ASVS IDs on every finding they apply to. Installs with <code>uvx</code>. <a href="https://saeedyari.com/blog/open-source-pci-dss-mcp-server">Announcement</a></td>
    <td>Python, MCP, Docker</td>
  </tr>
  <tr>
    <td><b><a href="https://github.com/itssaeedyari/mcp-server-asvs-security-assistant">OWASP ASVS MCP Server</a></b></td>
    <td>MCP server that brings OWASP ASVS 5.0.0 into AI assistants: lookups and plain-language search over all 345 requirements, level checklists, and security checks for code, HTTP headers, nginx and whole projects. 7 read-only tools, the standard bundled, and one combined review with the PCI DSS server. <a href="https://saeedyari.com/blog/open-source-owasp-asvs-mcp-server">Announcement</a></td>
    <td>Python, MCP, Docker</td>
  </tr>
  <tr>
    <td><b><a href="https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant">Privacy Compliance MCP Server</a></b></td>
    <td>MCP server that gives AI assistants the data privacy rules of 70 jurisdictions, from GDPR and CCPA to LGPD, PIPL and DPDP: obligations by country or US state, consent-banner rules, cross-border transfer checks and the strictest common bar for a multi-region launch. 4 read-only tools, every value from a registry that cites its official sources. <a href="https://saeedyari.com/blog/open-source-privacy-compliance-mcp-server">Announcement</a></td>
    <td>Python, MCP, Docker</td>
  </tr>
</table>

---

<h2 align="left">Selected Work</h2>

<table>
  <tr>
    <td><b><a href="https://ronexer.com">Ronexer</a></b></td>
    <td>ClearSettlePay reached pre-launch in 3 months with a 10-person team. Its money path rests on one double-entry ledger, a model the board adopted, and the 85K-line backend holds 98% test coverage.</td>
    <td>Python, FastAPI, PostgreSQL</td>
  </tr>
  <tr>
    <td><b><a href="https://novinhub.com/en">NovinHub</a></b></td>
    <td>Led a 5-person team on a high-load PHP monolith used by 300K+ businesses. Queue workers cut webhook latency by up to 60%, and uptime rose from about 98% to 99.9%.</td>
    <td>PHP, Redis, Kubernetes, Prometheus</td>
  </tr>
  <tr>
    <td><b><a href="https://pinvest.ir/en">Pinvest</a></b></td>
    <td>Led 4 engineers as the wealth management platform grew to 600K+ users and 9M+ transactions. Built its stock-market connection engine in Go; the standards I set cut production incidents by 35%.</td>
    <td>PHP (Laravel), Go, Jenkins, Docker Swarm</td>
  </tr>
  <tr>
    <td><b>Zoodipay</b></td>
    <td>Built Payment Facilitator and payment gateway services for 500+ business clients, including the features required for the company's PF license.</td>
    <td>PHP (Laravel)</td>
  </tr>
  <tr>
    <td><b><a href="https://doctorpay.ir">DoctorPay</a></b></td>
    <td>As a freelancer, wrote most of the merchant module of a Care Now, Pay Later platform: 30+ gRPC/REST endpoints, contract-first in Protocol Buffers.</td>
    <td>Go, Kratos, gRPC, PostgreSQL</td>
  </tr>
</table>

---

<h2 align="left">Current Focus</h2>

<p align="left">
  🔹 Taking ClearSettlePay from pre-launch to production<br>
  🔹 Integrating its second PSP with a per-product webhook design<br>
  🔹 Maintaining three open-source MCP servers, for PCI DSS, OWASP ASVS and data privacy law<br>
  🔹 Writing about PCI DSS and OWASP ASVS for engineers on <a href="https://saeedyari.com/blog">my blog</a>
</p>

---

<h2 align="left">Engineering Interests</h2>

<p align="left">
  Payment Systems • Double-Entry Accounting • Distributed Systems • Application Security • Compliance as Code • AI Agents &amp; MCP • Spec-Driven Development • Observability • Developer Tools • Open Source
</p>

---

<h2 align="left">How I Work</h2>

<p align="left">
  Money is data that has to balance. I'd rather design an insert-only ledger, idempotency keys and an explicit Unknown state for PSP timeouts up front than reconcile surprises later.
</p>

<p align="left">
  AI agents can write the code, but someone has to decide, specify and verify. I write the spec first and check what the agents build before it ships. Most of my code lives in private company repositories.
</p>

---

<h2 align="left">Let's Talk</h2>

<p align="left">
  I'm looking for senior backend or team lead roles on payment, fintech or other high-load platforms: relocation to Europe, or remote B2B contracts across the EU, the UAE, Armenia and Türkiye.
</p>

<p align="left">
  <b>If you're building something where the money has to add up, let's talk.</b>
</p>

<p align="left">
  <a href="mailto:saeedyari.work@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/itssaeedyari">LinkedIn</a> · <a href="https://saeedyari.com">Website</a>
</p>
