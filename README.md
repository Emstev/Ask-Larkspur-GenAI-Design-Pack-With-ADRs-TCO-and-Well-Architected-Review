# Ask Larkspur: GenAI Design Pack With ADRs, TCO and Well-Architected Review

> **Design-only lab.** You play the cloud architect. Nothing runs, nothing is deployed. The product is a design pack a board can sign off before anyone writes code.

![Architecture](architecture.png)


![Architecture](PricingCalculator,L1Launch.png)![Architecture](PricingCalculator,L2Scale.png)


![Architecture](Well-Architected1.png)![Architecture](Well-Architectedbefore2.png)


![Architecture](ADR-003.png)








architecture.png

## The story in plain English

Larkspur Lettings is a UK letting agency with **6,000 tenancies**. Tenants use a web portal to pay rent, read tenancy documents and report repairs. Support answers about **300 messages a day**.

The board wants an assistant called **Ask Larkspur** inside the portal. Before anyone builds it, they want four answers:

| # | Board question | Where the answer lives |
|---|----------------|------------------------|
| 1 | What changes? | Before and after diagrams (Task 1) |
| 2 | What does it cost at launch and at scale? | Pricing Calculator estimates and `tco-table.csv` (Task 2) |
| 3 | Which big decisions were made, and why? | Three ADRs (Task 3) |
| 4 | How does the design score against AWS best practice for generative AI? | Well-Architected Tool, Generative AI Lens (Task 4) |

## What you will produce

| File | What it is |
|------|------------|
| `larkspur-brief.md` | One-page design brief |
| `before.png`, `after.png`, `after-ai-layer.png` | draw.io diagrams with official AWS icons |
| `tco-table.csv` | Cost at L1 (Launch) and L2 (Scale), line by line |
| `adr-001-handbook.md`, `adr-002-agent-runtime.md`, `adr-003-model.md` | Three decision records |
| `M1` and `M2` PDF reports | Well-Architected milestones, before and after the fix |
| `capstone-design-sheet.md` | The same questions applied to your own capstone |

> **Tip:** No AWS resources are created, so the lab costs nothing. The Pricing Calculator and Well-Architected Tool are free to use.

## Architecture (what changes)

| Layer | Today | After Ask Larkspur |
|-------|-------|--------------------|
| Edge | Route 53, AWS WAF, public ALB | Unchanged |
| Web tier | EC2 (nginx + React) | Adds the chat widget |
| API tier | `tenant-api` on ECS Fargate | Adds `POST /assistant` (20 messages per hour per tenant) |
| Data | RDS PostgreSQL Multi-AZ, S3 documents | Unchanged, RDS stays the system of record |
| Agent | none | Amazon Bedrock AgentCore: Runtime `ask-larkspur`, Memory, Gateway, Observability |
| Model | none | Amazon Nova Lite in London (eu-west-2) |
| Knowledge | none | Bedrock Knowledge Base `tenant-handbook`, Titan Text Embeddings V2, S3 Vectors index `handbook-idx` |
| Tools | none | Two Lambda tools: `get_repair_status`, `create_repair_request` |
| Safety and audit | none | Bedrock Guardrails, scoped IAM roles, CloudTrail |
| Private path | AgentCore calls leave through NAT | Interface endpoint `com.amazonaws.eu-west-2.bedrock-agentcore` (milestone M2) |

---

## Step-by-step

### Task 1: Draw the before and after (draw.io)

1. Open [draw.io](https://app.diagrams.net) and turn on the **AWS 19** shape library (More Shapes).
2. Draw the **before** diagram: Route 53, WAF, public ALB, EC2 web tier, internal ALB, `tenant-api` on Fargate, RDS Multi-AZ, S3, Secrets Manager, CloudWatch, inside a VPC `10.20.0.0/16` across two AZs.
3. Number the flows (DNS, HTTPS 443, HTTP 8080, PostgreSQL 5432, presigned GET, and so on) and add a legend.
4. Copy the page and add the AI layer. Mark every new component **NEW**.
5. Add a small table on the diagram: *layer, then component* (model access, orchestration, tools, memory, data pipeline, observability, governance).
6. Export three PNGs: before, after, and the AI layer view.

> **Checkpoint:** three PNGs, every new box labelled NEW, no overlapping text.

### Task 2: Price it (AWS Pricing Calculator)

1. Create two estimates in the [Pricing Calculator](https://calculator.aws): **Larkspur L1 Launch** and **Larkspur L2 Scale**. Choose Europe (London).
2. Add the portal lines (ALB, EC2, Fargate, RDS, NAT, public IPv4, CloudWatch) and the AI lines (Nova Lite, Titan embeddings, AgentCore, S3 Vectors).
3. Use the lab's traffic numbers: **9,125 sessions a month at L1** and **109,500 at L2**, 300 seconds per session.
4. Share each estimate and keep the links.
5. Copy the figures into `tco-table.csv`. Add by hand any line the calculator does not offer, such as Guardrails and Memory, and mark the source column *manual*.

| | L1 Launch | L2 Scale |
|---|-----------|----------|
| Calculator total, whole portal and AI layer | **$376.76 / month** ($4,521.12 a year) | **$1,230.48 / month** ($14,765.76 a year) |
| Nova Lite model line | $12.70 | $152.41 |
| AgentCore (calculator line) | $28.45 | $341.49 |

> **Tip:** The calculator and your hand-built table can differ by a few dollars because some lines (Memory, Guardrails) are added by hand. Say which number you are quoting.

> **Checkpoint:** two shared links, a filled `tco-table.csv`, and one sentence on what grows fastest from L1 to L2 (the AI lines).

### Task 3: Write three ADRs

An ADR (Architecture Decision Record) is a one-page note: what we chose, what else we looked at, and what it costs us.

| ADR | Decision | Why in one line |
|-----|----------|-----------------|
| 001 | Where the handbook lives | Handbook text in S3, searched through a Knowledge Base on S3 Vectors |
| 002 | Where the agent runs | **AgentCore Runtime**: an isolated microVM per session, built-in Memory and traces, keeps agent load off `tenant-api` |
| 003 | Which model | **Amazon Nova Lite in London**: tenant data stays in the UK, supports tools and Guardrails, cheapest option |

ADR-003 compared four models:

| Option | Where it runs | L1 / L2 per month |
|--------|---------------|-------------------|
| **A. Amazon Nova Lite** | London only | $12.70 / $152.41 |
| B. Claude Haiku 5.5 | EU geo | $17.82 / $213.84 |
| C. Claude Sonnet 4.6 | EU geo | $534.60 / $6,415.20 |
| D. Amazon Nova 2 Lite | Global only | about $83 / $1,000 |

Each ADR has: Status, Context, Options, Decision, Negatives, Mitigations and a **monthly compliance check**.

> **Tip:** Write the downsides honestly. ADR-002 lists the biggest AI cost line, a new service to learn, and NAT use until the private endpoint arrives. ADR-003 lists weaker reasoning and no cross-Region failover.

> **Checkpoint:** three ADRs, each with at least three options, a decision, negatives and a way to check it every month.

### Task 4: Review in the Well-Architected Tool

1. Open **AWS Well-Architected Tool**, Europe (London).
2. **Define workload**: `larkspur-tenant-portal-genai`. Add the **Generative AI Lens**.
3. Answer the **eight** Generative AI Lens questions for this design.
4. Choose **Save milestone**: `M1`. Download the PDF report.
5. Open the **High risk** item. Fix it in the design (the fix was the private interface endpoint for AgentCore), update the answer and the diagram.
6. Save milestone `M2-private-endpoint`. Download the PDF.

| Milestone | High risk | Medium risk |
|-----------|-----------|-------------|
| M1 (before the fix) | 1 | 2 |
| M2 (after the fix) | **0** | 2 |

> **Checkpoint:** two milestones, two PDFs, and High risk goes from 1 to 0.

### Task 5: Apply it to your own project

Fill `capstone-design-sheet.md` for your own project: security model, deployment, observability, and your top two Well-Architected improvements.

### Task 6: Clean up

Nothing was deployed, so there is nothing to delete. Optionally delete the workload in the Well-Architected Tool once you have the PDFs.

---

## What I learned

- Cost is mostly a **design choice**. The AI layer is small at launch and grows fast at scale, so the runtime and model choices matter most.
- **Region choice is a privacy choice.** Picking a model that stays in London keeps tenant data in the UK.
- A decision is only useful with its **downsides and a check** written next to it.
- A framework review finds real problems before anything is built, which is the cheapest time to fix them.

## Skills shown

Solution architecture, architecture diagrams, AWS cost estimation (Pricing Calculator), Architecture Decision Records, AWS Well-Architected Framework and Generative AI Lens, Amazon Bedrock, Bedrock AgentCore, Knowledge Bases and S3 Vectors, data protection by design.

## Notes

- `portal.larkspur.example` is a placeholder domain.
- Prices are estimates from the AWS Pricing Calculator at the time of the project (December 2026) and will change.
