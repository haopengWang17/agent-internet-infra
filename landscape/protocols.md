# Agent Protocol Tracker

> Last updated: 2026-02-27

## Protocol Landscape

```
Agent A                          Agent B
┌──────────┐                    ┌──────────┐
│ LLM Core │                    │ LLM Core │
└────┬─────┘                    └────┬─────┘
     │                               │
┌────┴─────┐                    ┌────┴─────┐
│   MCP    │  ← tools/data      │   MCP    │
└────┬─────┘                    └────┬─────┘
     │                               │
     └──────────┐    ┌───────────────┘
                │    │
           ┌────┴────┴────┐
           │     A2A      │  ← agent-to-agent
           └──────────────┘
```

**MCP** = how agents use tools (the "hands")
**A2A** = how agents collaborate (the "voice")
**They are complementary, not competing.**

## Detailed Comparison

| Dimension | MCP | A2A | ACP | ANP |
|-----------|-----|-----|-----|-----|
| **Creator** | Anthropic | Google | IBM | Open source community |
| **Launch** | Late 2024 | April 2025 | 2025 | 2025 |
| **Core function** | Agent ↔ Tools/Data connection | Agent ↔ Agent communication | Distributed agent messaging | Decentralized agent network |
| **Transport** | JSON-RPC over stdio/HTTP+SSE | JSON-RPC 2.0 over HTTP(S) | HTTP-based | Three-layer (identity → meta-protocol → app) |
| **Discovery** | MCP server directories | Agent Cards (capability description) | ACP Registry | DID-based |
| **Auth** | OAuth 2.1 (emerging) | Agent Card + enterprise IAM | — | DID (Decentralized Identifier) |
| **Streaming** | SSE | SSE | — | — |
| **Async** | Limited | Push notifications | Async messaging | P2P |
| **Governance** | AAIF (Linux Foundation) | Linux Foundation | IBM-led | Community |
| **Adoption** | 17,000+ servers, 97M+ monthly SDK downloads | 50+ tech partners | JetBrains IDE | Early stage |
| **Platform support** | OpenAI, Anthropic, Google, Microsoft | Google, Salesforce, SAP, etc. | JetBrains | — |

## Adoption Milestones to Track

### MCP
- **17,000+ servers** (2026.2) — next milestone: 50,000
- **97M+ monthly SDK downloads** — tracking quarterly growth rate
- **Four major platforms** support it simultaneously (unprecedented)
- AAIF established (2025.12) — Anthropic + OpenAI + Block
- Enterprise adoption inflection: Airia MCP Gateway has 1,000+ pre-configured integrations

### A2A
- **50+ technology partners** including Atlassian, Box, PayPal, Salesforce, SAP, ServiceNow, Workday
- **Major consulting firms**: Accenture, BCG, Deloitte, McKinsey, PwC
- **Real-world deployments**: Tyson Foods + Gordon Food Service using A2A for supply chain
- Donated to Linux Foundation — neutral governance
- S&P Global Market Intelligence adopted A2A for inter-agent communication

### x402 (Payment Protocol)
- **50M+ transactions** processed
- Cloudflare integrated
- Minimum payment: $0.001/request
- Based on USDC stablecoin (Base + Solana)

## Key Questions

1. Will MCP servers hit 50K by end of 2026? (Key adoption milestone)
2. Will A2A achieve MCP-level explosive adoption or remain more enterprise-focused?
3. Will a "protocol middleware" layer emerge above MCP? (CDN/API Gateway analogy)
4. How will AAIF governance evolve? Will it truly enable cross-platform interop?
5. Will x402 (crypto) or AP2 (fiat-compatible) win the agent payment standard?
