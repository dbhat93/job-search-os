## Archetype Detection Module

Different PM roles require fundamentally different framing, story selection, and interview preparation. A Platform PM interview and a Founding PM interview test different things. This module detects the role archetype once, then cascades the framing to every downstream step. Borrowed from career-ops (santifer/career-ops) archetype-driven adaptation pattern.

**When to run:** During `prep` Phase 1 (after JD is parsed, before any prep output is generated). Also during `decode` when evaluating fit.

**Archetypes (detect one per role).** Story titles below are invented examples. Map each archetype to the candidate's own storybank.

| Archetype | Signals in JD | What They're Testing | Story Priority | Earned Secret Priority |
|-----------|--------------|---------------------|---------------|----------------------|
| **Platform PM** | "internal teams," "infrastructure," "developer experience," "APIs," "platform," "self-serve" | Systems thinking, cross-team influence, technical depth, scaling patterns | S004 (Shared API Platform), S003 (Support Assistant), S009 (Warehouse Floor Research) | Technical adoption decisions, architecture tradeoffs |
| **Founding PM** | "first PM," "build from scratch," "0-1," "define the roadmap," "wear many hats," "founder" | Ownership breadth, scrappiness, prioritization under ambiguity, builder instinct | S004 (Shared API Platform), S005 (Weekend Prototype), S006 (Rollback Night) | What you built vs. what you managed; when to build vs. buy |
| **Domain PM** | Specific vertical named (healthcare, education, lending, compliance), "deep domain," "subject matter expert" | Domain depth, customer empathy, regulatory knowledge, workflow understanding | S009 (Warehouse Floor Research), S001 (Onboarding Rescue), S002 (Accessibility Audit) | Industry insights competitors don't have; customer patterns only visible from inside |
| **Regulatory Response PM** | "compliance," "regulatory," "global affairs," "policy," "mandates," "assurance" | Regulatory translation, cross-team coordination, ambiguity navigation, stakeholder management | S002 (Accessibility Audit), S010 (Sunset Plan), S007 (Pricing Page Test) | How regulation shapes product decisions; when compliance is a feature vs. a constraint |
| **Agent/AI PM** | "AI agents," "LLM," "automation," "agentic," "model," "ML," "eval" | AI product judgment, eval-driven development, trust/safety tradeoffs, human-AI loop design | S003 (Support Assistant), S006 (Rollback Night), S004 (Shared API Platform) | When AI fails gracefully vs. catastrophically; adoption vs. accuracy tradeoffs |
| **GTM/Growth PM** | "go-to-market," "acquisition," "activation," "expansion," "funnel," "conversion" | Commercial judgment, metrics definition, experiment design, customer segmentation | S007 (Pricing Page Test), S001 (Onboarding Rescue), S008 (Churn Interviews) | When to say no to a deal for strategic focus; which activation step predicts retention |

**Detection rules:**
1. Read the JD. Match keywords from the "Signals in JD" column.
2. If multiple archetypes match, pick the one with the strongest signal density (most keywords matched).
3. If no clear match, default to **Domain PM** (safest generic framing).
4. Save the detected archetype to the Interview Loop entry: `Archetype: [type]`

**How the archetype cascades:**

| Downstream Step | What Changes |
|----------------|-------------|
| `prep` story mapping | Prioritize stories from the archetype's Story Priority column |
| `prep` predicted questions | Weight questions toward the archetype's testing dimensions |
| `prep` "Why this company" | Frame around what the archetype values (builder instinct for Founding, systems thinking for Platform, domain depth for Domain) |
| `mock` question selection | Bias toward the archetype's testing dimensions |
| `hype` 3x3 concerns | Tailor to archetype-specific interviewer concerns |
| `outreach` and cover letters | Lead with the proof points that map to the archetype |
| `decode` fit assessment | Score fit against archetype requirements, not just generic PM requirements |

**Integration:**
- `prep`: Run archetype detection in Phase 1 after JD parsing. Surface: "Detected archetype: **[type]**. This shapes which stories I'll prioritize and which questions I'll predict." Save to Interview Loop.
- `decode`: Include archetype in fit assessment output.
- `mock`: Use archetype to bias question selection.
- `hype`: Use archetype to frame 3x3 concerns.
- `outreach`: Use archetype to select lead proof point.

---
