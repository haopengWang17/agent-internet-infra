# Agent Internet Infrastructure

> **An open research log tracking the emergence of internet infrastructure purpose-built for AI agents — not humans.**

Today's internet was designed for people: HTML pages, CAPTCHAs, credit card checkouts, cookie-based sessions. As AI agents become autonomous actors — browsing, transacting, communicating, and discovering services — they need a fundamentally new infrastructure stack.

**We are at the "TCP/IP moment" of the Agent Internet.** Protocols just standardized (MCP, A2A). Native infrastructure is just being built. The direction is irreversible, but we're 2-3 years from mass adoption.

This repo is a **living research log** — continuously updated as the landscape evolves.

---

## The Six-Layer Stack

AI agents need to solve six fundamental problems that the human internet never solved for machines:

| Layer | Core Question | Human Internet | Agent Internet |
|-------|--------------|----------------|----------------|
| **1. Perception** | How does an agent "see" the web? | Browser renders HTML | Structured data APIs / Agent browsers |
| **2. Identity** | How does an agent prove who it is? | Username + password + CAPTCHA | Machine identity / Delegated auth / Agent DNS |
| **3. Payment** | How does an agent spend and earn? | Credit cards + human confirmation | Programmable micropayments / Agent wallets |
| **4. Communication** | How do agents talk to each other? | Humans operate UIs | MCP / A2A / ANP protocols |
| **5. Discovery** | How does an agent find services? | Search engines / App Stores | Agent registries / Service directories |
| **6. Runtime** | Where does an agent "live"? | Traditional cloud (stateless) | Stateful sandboxes / Agent-native compute |

## Key Insight: Bridge vs Native

Every agent infrastructure product falls into one of two categories:

- **Bridge**: Helps agents use the *human* internet (e.g., headless browsers, web scrapers)
- **Native**: Builds *new* infrastructure purpose-built for agents (e.g., agent DNS, programmable payments, forkable compute)

Short-term certainty is highest for Bridge (the old internet isn't going away). Long-term value is highest for Native.

## Where We Are (Internet History Clock)

```
1993 ARPANET ──── Single agent calls single API                    (2023-2024)
1995 TCP/IP+DNS ── MCP/A2A + ANS ◄── WE ARE HERE                  (2025-2026)
1997 WWW+Browser ─ Agent frameworks + first agent-native apps      (2026-2027)
2000 Portals ───── Agent registries + discovery engines            (2027-2028)
2004 Platforms ─── Agent economy + programmable payments           (2028-2030)
```

---

## Repo Structure

```
.
├── paper/                        # LaTeX output (open in Overleaf)
│   └── main.tex                  # Always the latest version
├── framework/                    # Core cognitive frameworks
│   └── 00-cognitive-framework.md # The master framework (Chinese)
├── landscape/                    # Market landscape tracking
│   ├── companies.md              # Company database with key metrics
│   ├── protocols.md              # Protocol comparison & adoption
│   └── funding.md                # Funding events timeline
├── research-log/                 # Dated research entries
│   └── 2026-02-27-v1.0.md       # Initial framework creation
├── templates/                    # Templates for new entries
│   └── research-update.md        # Template for research log entries
├── CHANGELOG.md                  # Cognitive version history
└── README.md                     # This file
```

## Overleaf Integration

The `paper/main.tex` file is regenerated with each research update. To use with Overleaf:

1. In Overleaf → **New Project** → **Import from GitHub**
2. Select this repo
3. Compile `paper/main.tex`
4. When the repo updates, click **Pull from GitHub** in Overleaf to get the latest version

## Key Numbers (as of 2026-02)

| Metric | Value |
|--------|-------|
| AI Agent market size (2025) | $8.03B |
| AI Agent market forecast (2034) | $251.4B (CAGR 46.6%) |
| MCP servers | 17,000+ |
| MCP monthly SDK downloads | 97M+ |
| x402 protocol transactions | 50M+ |
| Gartner: B2B agent-mediated purchases (2028) | $15T |
| IDC: Global active agents (2029) | 1B+ |

## Four Biggest White Spaces

| Gap | Internet Analogy | Why It Matters |
|-----|-----------------|----------------|
| **"Google" for Agents** — cross-platform discovery engine | Search engine | 1B agents (2029) need to find each other |
| **"Stripe" for Agents** — fiat-native agent payments | Stripe | x402 is crypto-only; fiat rails are empty |
| **Agent-native websites** — services with no HTML, only API/MCP | SaaS | When MCP matures, some services will serve agents only |
| **"Datadog" for Agents** — runtime security monitoring | Security infra | One compromised agent can poison 87% of downstream decisions in 4h |

---

## How to Use This Repo

- **If you're exploring this space**: Start with [`framework/00-cognitive-framework.md`](framework/00-cognitive-framework.md) for the complete thinking model
- **If you're tracking companies**: Check [`landscape/companies.md`](landscape/companies.md) for the latest
- **If you want to see what changed**: Read [`CHANGELOG.md`](CHANGELOG.md) for cognitive version history
- **If you want to contribute**: Open an issue with new companies, corrections, or perspectives

## Research Process

This research is conducted using AI-assisted deep research (Claude + web search), then validated and iterated by human judgment. Each update goes through:
1. Broad web search (8-15 queries per topic)
2. Full-text extraction from authoritative sources
3. Cross-validation of key claims
4. Framework integration and cognitive update

---

## License

This research is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Feel free to use, adapt, and build upon it with attribution.

## Contact

Research maintained by [@haopengWang17](https://github.com/haopengWang17). DMs open for discussion.
