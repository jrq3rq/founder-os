# Founder OS

A clean, structured operating system for solo founders building from day zero to scale.

**One place for decisions, ownership, product, growth, and tech — so nothing important gets lost.**

## Core structure

```markdown
founder-os/                          # Complete operating system for solo founders building from day 0 to scale
├── README.md                        # Main project documentation – explains what Founder OS is, why it exists, and how to use it
├── LICENSE                          # MIT License – allows anyone to freely use, modify, and distribute this template
├── .gitignore                       # Specifies files and folders that should not be committed (sensitive documents, OS junk, etc.)
├── CHANGELOG.md                     # Records major changes and updates to the Founder OS template over time
│
├── company/                         # Legal, ownership, finance & governance – the non-negotiable foundation of the company
│   ├── README.md                    # Overview and guidance for the company layer (recommended Delaware C-Corp setup)
│   │
│   ├── legal/                       # All legal and corporate formation documents
│   │   ├── incorporation/           # Company formation and governance rules
│   │   │   ├── certificate-of-incorporation.md   # Summary of the Delaware Certificate of Incorporation
│   │   │   └── bylaws.md                        # Official company bylaws
│   │   │
│   │   ├── stock/                   # Equity issuance and stock plan
│   │   │   ├── founder-stock-agreement.md       # Restricted Stock Purchase Agreement for founder shares
│   │   │   └── stock-plan.md                    # Equity Incentive Plan and option pool rules
│   │   │
│   │   ├── 83b/                     # Critical tax election documentation
│   │   │   └── 83b-election.md                  # 83(b) election filing record and notes
│   │   │
│   │   ├── board/                   # Board governance and approvals
│   │   │   └── initial-board-consent.md         # First board consent – adopts bylaws, issues founder shares, creates option pool
│   │   │
│   │   └── ip/                      # Intellectual property ownership
│   │       ├── ip-assignment.md                 # Assignment of pre-incorporation IP to the company
│   │       └── ciiaa.md                         # Ongoing Confidential Information & Invention Assignment Agreement
│   │
│   ├── cap-table/                   # Ownership tracking – the single source of truth for equity
│   │   ├── founder/                 # Founder ownership details
│   │   │   └── founder-allocation.md            # Founder shares, vesting, and ownership percentage
│   │   ├── option-pool/             # Reserved equity for future hires and advisors
│   │   │   └── option-pool.md                   # Option pool size, usage, and rules
│   │   └── investors/               # Future investor tracking
│   │       └── README.md                        # Notes on investor rounds and ownership changes
│   │
│   ├── finance/                     # Financial setup and compliance
│   │   ├── banking/                 # Bank account setup
│   │   │   └── bank-setup.md                    # Bank account details and access
│   │   ├── accounting/              # Accounting tools and structure
│   │   │   └── accounting-setup.md              # Accounting system setup and processes
│   │   ├── taxes/                   # Tax obligations
│   │   │   └── tax-notes.md                     # Tax deadlines, filings, and important notes
│   │   └── models/                  # Financial models and projections – single source of truth for money decisions
│   │       ├── README.md                        # Overview of all financial models
│   │       ├── runway.md                        # Cash runway tracker and monthly burn projections
│   │       ├── unit-economics.md                # CAC, LTV, contribution margin, payback period
│   │       ├── forecast.md                      # Revenue, expense & P&L forecasts (3-5 years)
│   │       └── pricing.md                       # Pricing tiers, experiments, and strategy
│   │
│   ├── governance/                  # Formal decision history
│   │   ├── board-minutes/           # Board meeting records
│   │   │   └── README.md                        # Format and examples for board minutes
│   │   └── resolutions/             # Formal board resolutions
│   │       └── README.md                        # Record of major board decisions
│   │
│   └── ops/                         # Agreements and external relationships
│       ├── contracts/               # Vendor and partner contracts
│       │   └── README.md                        # Index of signed contracts
│       └── agreements/              # Internal agreements
│           └── README.md                        # NDAs, advisor agreements, etc.
│
├── docs/                            # High-level narrative, vision, and strategy
│   ├── mission/mission.md           # Current mission and purpose of the company
│   ├── vision/vision.md             # Long-term vision and goals
│   ├── why/why-statement.md         # Founder motivation and "why" behind the company
│   ├── pitch/pitches.md             # Pitch deck versions and materials
│   └── strategy/README.md           # Strategic frameworks and high-level decisions
│
├── product/                         # What you are actually building
│   ├── research/                    # User research and validation
│   │   ├── user-research.md         # User interviews, quotes, and insights
│   │   ├── problem-statement.md     # Core problem definition
│   │   ├── icp.md                   # Ideal Customer Profile
│   │   ├── hypotheses.md            # Key hypotheses to validate
│   │   ├── validation.md            # Validation experiments and results
│   │   └── positioning.md           # Positioning and differentiation
│   ├── features/features.md         # Current and planned product features
│   └── roadmap/roadmap.md           # Product roadmap and priorities
│
├── growth/                          # How users discover and adopt the product
│   ├── experiments/experiments.md   # Growth experiments, hypotheses, and results
│   ├── channels/channels.md         # Acquisition channels and tactics
│   └── content/content.md           # Messaging, content ideas, and hooks
│
├── tech/                            # Technical foundation and decisions
│   ├── architecture.md              # High-level architecture and design principles
│   ├── infra.md                     # Infrastructure, deployment, and scaling decisions
│   └── integrations.md              # External service integrations
│
└── examples/                        # Example filled templates to help new users get started
    └── sample-company/              # Sample populated version of the OS for reference
```

---

## Why Founder OS Exists

Most founders scatter important information across Notion pages, Slack threads, random docs, and their own head.

Founder OS replaces that chaos with a single source of truth.

It’s not just folders — it’s a **decision system** that helps you think clearly, document why choices were made, and stay organized as your company grows.

---

## Core Structure

The repository is organized into four logical layers:

### 1. `company/` — Legal, Ownership & Governance

The non-negotiable foundation.

- Incorporation documents
- Cap table and equity structure
- Tax elections (83(b))
- Banking, accounting, and compliance
- Board decisions and contracts

If it involves money, ownership, or legal structure — it lives here.

### 2. `product/` — What You’re Building

Where ideas become reality.

- User research and problem validation
- Features and roadmap
- Positioning and hypotheses

### 3. `growth/` — How It Spreads

How users discover and adopt your product.

- Experiments and learnings
- Acquisition channels
- Messaging and content

### 4. `tech/` — How It Runs

The technical foundation.

- Architecture and design decisions
- Infrastructure and integrations
- Technical strategy

---

## How to Use Founder OS

1. **Copy** this repository as your starting point.
2. **Adapt** it to your company (replace placeholders, add your context).
3. **Write** as you go — document decisions, not just tasks.
4. **Update** when things change.

**Rule of thumb:**
Clarity > Completeness.
Write it down even if it’s imperfect.

---

## What Makes This System Powerful

- **Decisions over ideas** — Capture *why* you chose something
- **Memory over recall** — Never lose important context
- **Structure over chaos** — Everything has its place
- **Future-proof** — Ready for hiring, fundraising, and scaling

Whether you're in idea validation, building an MVP, running growth experiments, or preparing to raise — this structure supports you.

---

## Principles

- Simple > Complex
- Documented > Remembered
- Structured > Scattered
- Ownership > Assumptions

---

## Getting Started

1. Read `company/README.md` for the legal and equity foundation
2. Fill in your product vision in `product/`
3. Start documenting user conversations in `product/research/`
4. Keep equity and legal documents clean in `company/`

---

## Who This Is For

- Solo founders
- Early-stage startup teams
- Anyone who wants to run their company with more clarity and less mental overhead

---

## License

This project is open source under the [MIT License](LICENSE).

Feel free to fork it, adapt it, and make it your own.

---

## Final Thought

This system is only as valuable as you make it.

Use it consistently.
Keep it honest.
Let it evolve with your company.

Happy building.

---

**Made for founders who want to focus on building — not chasing lost information.**
