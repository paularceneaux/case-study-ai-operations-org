# Case Study: Building a Working AI Operations Company

> How I built an AI-run operations layer for my consultancy — 8 departments, 20+ specialized agents, and a human approval gate on anything that touches a customer or a dollar. Not a demo. The system I actually run the business on.

**Author:** Paul Arceneaux — founder, [Snap2Flow](https://snap2flow.com) · AI & automation systems for small and mid-sized businesses
**What this is:** A narrative walkthrough of a production system. No source code is published here — this is the story and the architecture, not a download.

---

## The problem

Most one-person and small consultancies hit the same wall: the founder *is* the company. Every proposal, every follow-up, every invoice, every social post, every contract review routes through one head. Growth doesn't make that better — it makes the bottleneck worse.

The usual "fix" is to wire a chatbot into a few tasks and hope. That fails for a predictable reason: a single general-purpose assistant with no structure has no idea who owns what, when to stop and ask, or how to keep one client's information away from another's. It's helpful for five minutes and untrustworthy for anything that matters.

I wanted something different: an operations layer that behaves like an actual company — with departments, defined ownership, clean handoffs, and a hard rule that nothing irreversible happens without me saying "go."

## The approach

I built and now run an AI operations org structured exactly like a real company. Every function of the business is a **department** with a clear charter (what it owns, what it explicitly does *not* own). Each department has a **lead** — a named, specialized agent — and most leads have their own sub-agents for the detailed work.

A founder doesn't manage twenty specialists directly, so neither do I. A **Chief of Staff** agent sits above the departments. I describe what I need in plain language; it figures out which department owns the work, routes it there, and reports back. I almost never have to know which specialist does what.

The whole thing runs on one unbreakable rule: **agents do the work; I keep the authority.** Anything that leaves the building — a proposal, an email, an invoice, a live ad campaign, a website deploy — stops at a gate and waits for my explicit approval. The system is fast and autonomous right up to the edge of anything irreversible, and then it asks.

## How it works

```mermaid
flowchart TD
    Paul([Paul · CEO — the only universal actor])
    COS[Chief of Staff<br/>routes plain-language asks, never does the work]
    Paul <--> COS

    COS --> STR[Strategy]
    COS --> SAL[Sales]
    COS --> DEL[Delivery]
    COS --> DEV[Internal Development]
    COS --> MKT[Content / Marketing]
    COS --> OPS[Operations]
    COS --> FIN[Finance]
    COS --> LEG[Legal]

    SAL --> SAL2[proposal + cold-email<br/>writer / editor / analyst]
    DEL --> DEL2[whitepaper + figures<br/>specialists]
    DEV --> DEV2[script-builder · agent-builder<br/>agent-maintainer · website-builder]
    MKT --> MKT2[content writer / editor]

    GATE{{Approval gate:<br/>anything client-facing<br/>or irreversible}}
    SAL -.-> GATE
    DEL -.-> GATE
    MKT -.-> GATE
    FIN -.-> GATE
    GATE -->|waits for explicit go| Paul
```

**The departments, and what each one owns:**

| Department | Owns | Led by |
|---|---|---|
| **Strategy** | Positioning, pricing, offer design, go/no-go calls | A senior strategic advisor that pushes back instead of flattering |
| **Sales** | Everything a client reads *before* they sign — prospect prep, outreach, proposals | A Sales Lead with a proposal team and a cold-email team under her |
| **Delivery** | Everything built and shipped *after* signature — websites, automations, reports, plus onboarding and invoicing | A Delivery Lead who also gates deliverable quality before it reaches me |
| **Internal Development** | The org's own tooling — the scripts, the agents, the methodology for building more | A Director of Development with a team that builds and maintains the other agents |
| **Content / Marketing** | Market-facing content and the brand, under a hard "no client names" privacy rule | A Marketing Lead with a writer/editor pair |
| **Operations** | Running my day — tasks, planning, email drafts, daily briefing | An executive assistant who drafts but never sends |
| **Finance** | Payment tracking and invoicing workflow, with personal finances walled off entirely | Directive-driven; invoicing operated by Delivery |
| **Legal** | First-pass triage of any contract I'm asked to sign — classified green / yellow / red | A Chief Counsel that flags risk and escalates to a real attorney on red |

**A real example — a deal moving through the org:**

1. I mention a new prospect. The Chief of Staff routes it to **Sales**.
2. The Sales Lead preps the conversation, then runs her proposal team: a writer drafts, an editor grades it and lists must-fixes, and a deterministic script assembles the final branded document.
3. **Gate:** the proposal does not go out until I say "go." I review, approve, it's sent.
4. The client signs. Sales hands off to **Delivery**.
5. The Delivery Lead runs onboarding, preps the deposit invoice (**gate**), coordinates the build, and quality-checks every agent-produced deliverable against my standard before it ever reaches me.
6. **Operations** drafts the kickoff email; I approve it before it sends (**gate**).

Each step has a clear owner. Each handoff is clean. Every external action stops for me.

## What's under the hood

- **A separation-of-duties model, enforced by access.** Each department can read only what it needs. Delivery sees the current client's workspace and nothing else. Marketing can't read client data at all. One client's information never crosses into another engagement. This isn't a guideline — it's how access is scoped.
- **Specialist agents, not one generalist.** 20+ agents, each with a tight charter and its own operating instructions, beat one assistant trying to do everything. A specialist that only writes proposals writes better proposals.
- **Agents that build and maintain other agents.** The Internal Development department has a defined hiring process: a need is identified, a role is scoped, a builder generates the new agent in a sandbox, it passes verification scenarios before going live, and a maintenance agent keeps the whole roster from drifting out of sync. The org grows itself, under my ratification.
- **A documented org chart as the source of truth.** When any part of the system is unsure who owns a task, it consults the same org chart a new employee would read. Ownership, handoffs, and gates all live in one canonical document.

## Results

- **A fully staffed AI operations layer running the business today** — Strategy, Sales, Delivery, Internal Development, Marketing, Operations, Finance, and Legal, each with a defined charter and lead.
- **20+ specialized agents** coordinating through a single Chief of Staff dispatcher, so I work in plain language instead of memorizing tools.
- **48 packaged capabilities and 36 standard operating procedures** behind those agents — the accumulated, reusable "how we do it" of the business.
- **A self-extending org:** new agents are scoped, built in a sandbox, verified, and promoted to production through a repeatable process — not hand-coded one-off.
- **Zero irreversible actions without my approval.** Every client-facing or money-touching step is gated, by design.

The honest headline: most consultancies *talk about* using AI. I built an AI company-within-a-company and run my actual operations on it.

## Where this fits

This is the same thinking I bring to client work: don't bolt a chatbot onto a business and hope — design an operations layer with clear ownership, clean handoffs, and a human in command of anything that matters. If your team is bottlenecked on one or two people doing everything, that's exactly the problem this approach is built to solve.

**Snap2Flow** builds enterprise-grade automation and AI systems for small and mid-sized businesses. → [snap2flow.com](https://snap2flow.com) · [LinkedIn](https://www.linkedin.com/in/paularceneauxofficial/)

---

*This case study describes a production system in narrative form. It intentionally does not publish the underlying agent instructions, source code, or any client information.*
