# Agent Infrastructure Company Tracker

> Last updated: 2026-02-27

## Layer 1: Perception & Data Access

| Company | Type | One-liner | Total Funding | Valuation | Key Traction | Website |
|---------|------|-----------|---------------|-----------|-------------|---------|
| Browserbase | Bridge | Managed headless browser fleet for agents | $67.5M | $300M | 50M sessions/yr, 1000+ customers | [browserbase.com](https://www.browserbase.com/) |
| Firecrawl | Bridge | Web pages → LLM-ready markdown/JSON | YC | — | Covers 96% of web, <1s response | [firecrawl.dev](https://www.firecrawl.dev/) |
| Crawl4AI | Bridge/OSS | Open-source LLM-optimized web crawler | — | — | 38,700+ GitHub stars | [github](https://github.com/unclecode/crawl4ai) |
| Steel.dev | Bridge/OSS | Open-source browser API for agents | — | — | <1s startup, 100 free hrs/mo | [steel.dev](https://steel.dev/) |
| Hyperbrowser | Bridge | Web infra for AI agents | — | — | — | [hyperbrowser.ai](https://www.hyperbrowser.ai/) |
| Lightpanda | Bridge/OSS | AI-native headless browser | — | — | Open source | [github](https://github.com/nickelpack/lightpanda) |

## Layer 2: Identity & Trust

| Company | Type | One-liner | Total Funding | Key Traction | Website |
|---------|------|-----------|---------------|-------------|---------|
| GoDaddy ANS | Native | DNS + PKI based agent identity & discovery | GoDaddy internal | IETF draft, Salesforce integration, open source | [agentnameregistry.org](https://www.agentnameregistry.org/) |
| Arcade.dev | Hybrid | Enterprise auth runtime for MCP | $12M Seed | Okta+Redis founding team, MCP core contributor | [arcade.dev](https://arcade.dev/) |
| Clerk | Hybrid | Human→agent auth extension | — | Agent Toolkit, Skills for Agents | [clerk.com/ai-authentication](https://clerk.com/ai-authentication) |
| Auth0 (Okta) | Hybrid | Agent secure identity | Okta subsidiary | — | [auth0.com/ai](https://auth0.com/ai) |
| WorkOS | Hybrid | Enterprise agent auth (SSO/SCIM/MFA) | — | — | [workos.com](https://workos.com/) |

## Layer 3: Payment & Economy

| Company/Protocol | Type | One-liner | Route | Key Traction | Website |
|-----------------|------|-----------|-------|-------------|---------|
| x402 (Coinbase) | Native | HTTP 402 micropayments via USDC | Crypto | 50M+ transactions, Cloudflare integrated | [x402.org](https://www.x402.org/) |
| AP2 (Google) | Native | Agent payment protocol (fiat+crypto) | Hybrid | Mastercard, PayPal participating | [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol) |
| Coinbase Agentic Wallets | Native | First agent-specific wallet infra | Crypto | New product | [coinbase.com](https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets) |
| MoonPay Wallets | Native | Non-custodial agent wallets | Crypto | New product | [moonpay.com](https://crypto.news/moonpay-launches-ai-agents-non-custodial-wallets-2026/) |

## Layer 4: Communication Protocols

| Protocol | Creator | Function | Adoption | Governance | Website |
|----------|---------|----------|----------|-----------|---------|
| MCP | Anthropic | Agent ↔ Tools/Data | 17K+ servers, 97M+ monthly SDK downloads | AAIF (Linux Foundation) | [modelcontextprotocol.io](https://modelcontextprotocol.io/) |
| A2A | Google | Agent ↔ Agent | 50+ tech partners | Linux Foundation | [a2aprotocol.ai](https://a2aprotocol.ai/) |
| ACP | IBM | Distributed agent messaging | JetBrains IDE integration | IBM-led | [ibm.github.io/acp](https://ibm.github.io/acp/) |
| ANP | Community | Decentralized agent network | Early stage | Open source | [agent-network-protocol.com](https://www.agent-network-protocol.com/) |

## Layer 5: Discovery & Registry

| Company/Product | Type | Scope | Website |
|----------------|------|-------|---------|
| GoDaddy ANS | Open standard | Cross-platform | [agentnameregistry.org](https://www.agentnameregistry.org/) |
| Salesforce MuleSoft Agent Fabric | Enterprise | Salesforce ecosystem | [salesforce.com](https://www.salesforce.com/news/stories/mulesoft-agent-fabric-automated-agent-discovery/) |
| Microsoft Agent 365 + Entra | Enterprise | Microsoft ecosystem | [microsoft.com](https://www.microsoft.com/en-us/microsoft-365/blog/2025/11/18/microsoft-agent-365-the-control-plane-for-ai-agents/) |
| AWS Marketplace for Agents | Marketplace | AWS ecosystem | [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2025/07/ai-agents-tools-aws-marketplace/) |

## Layer 6: Runtime & Compute

| Company | Type | One-liner | Total Funding | Key Traction | Website |
|---------|------|-----------|---------------|-------------|---------|
| Daytona | Native | Forkable/snapshotable agent compute | $31M | ARR $1M→$2M in 6wks, YC to F100 | [daytona.io](https://www.daytona.io/) |
| E2B | Native | Secure code execution sandbox (Firecracker) | $32M | 88% of Fortune 100 | [e2b.dev](https://e2b.dev/) |
| Neon | Native | Serverless Postgres, 80%+ DBs created by agents | Acquired by Databricks | 500ms to create isolated instance | [neon.tech](https://neon.tech/) |
| Modal Labs | Hybrid | Serverless compute for AI | — | — | [modal.com](https://modal.com/) |

## Cross-Layer: Memory & State

| Company | One-liner | Total Funding | Key Traction | Website |
|---------|-----------|---------------|-------------|---------|
| Mem0 | Persistent memory layer for AI | $24M | 41K GitHub stars, AWS exclusive, 186M API calls/Q3 | [mem0.ai](https://mem0.ai/) |
| Letta | OS-level agent memory (from MemGPT) | $10M Seed | Jeff Dean angel, HuggingFace CEO angel | [letta.com](https://www.letta.com/) |
| Zep | Graph-structured agent memory | — | — | [getzep.com](https://www.getzep.com/) |

---

## How to Update

When adding a new company:
1. Identify which layer it belongs to (could be multiple)
2. Classify as Bridge / Native / Hybrid
3. Include: funding, traction metrics, founding team background if notable
4. Add source links
