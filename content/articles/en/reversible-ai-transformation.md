---
title: "Reversible AI Transformation: AI Is Strategy, and So Is the Way Back"
date: 2026-12-05
description: "McKinsey, BCG and other consulting firms sell AI as strategy and push for process and organizational redesign, yet their answer to failure stays tactical: more guardrails, more budget, more change management. This article explains why they rarely talk about rollback, and uses the 3A strategy to show how to build reversibility into the AI strategy itself."
tags: ["AI","AI strategy","Digital transformation","Management consulting","Business continuity","Risk management"]
publication: ""
external_url: ""
cover: "/images/uploads/cover_en_reversible-ai-transformation.png"
draft: false
---

> **Summary.** AI is strategy, not a tool. I agree that enterprise change in the AI era requires redesigning processes and organizations. But what clients really need is a transformation that builds reversibility into the strategy itself: the lowest practical risk, a way back when AI fails, and a business that keeps running. Consulting firms sell AI as strategy but treat failure as a tactical problem. That is the gap in their methodology.

## Introduction: redesign is necessary, but who catches the failure?

McKinsey, BCG and their peers say a great deal about how to change, and very little about what to do when the change fails. Drawing on my experience delivering the 3A strategy (All Online, Automatic, Autonomous) in cross-border payments, this article examines that gap and proposes a reversible approach to AI transformation.

## 1. Why consulting firms push for redesign: sound logic and business incentives

The case for "redesigning processes and structures" rests half on real logic and half on a business model. The two should be separated.

**The sound part**

- **Adding AI to old processes yields little.** Early in electrification, factories replaced steam engines with electric motors but kept the old floor layouts, and productivity barely moved for decades. The gains came only when production lines were redesigned around electricity. Adding an AI assistant to an old approval chain likewise saves only minutes.
- **AI changes the cost of handling information.** Many middle layers and approval levels exist because moving and verifying information is expensive. Once AI lowers that cost, those structures lose their reason to exist.
- **Bottlenecks move.** Speed up one step and the constraint shifts to human review, data quality or unclear ownership. Optimizing a single point does not make the whole process faster.

**The incentive part**

- **Fees scale with size.** Strategy consulting profits come from multi-year, multi-team transformation programs, not from advice on a single tool.
- **Urgency sells.** The "redesign or be left behind" story lifts AI from an IT topic to a CEO topic, and budgets grow with it.
- **Defending their own business.** AI is eroding consulting's traditional research, analysis and report-writing work. Moving toward "organizational change" means moving toward what AI finds hard to replace: aligning interests, managing change and lending senior-level credibility.

The conclusion: the direction of redesign is usually right, but the scale and pace of "full redesign" are often amplified by the consulting business model.

## 2. The gap in the methodology: prevention without recovery

Consulting firms do talk about risk. But they talk about preventing failure, and rarely about recovering from it.

**What they cover**

- **Guardrails.** McKinsey likens AI agents to toddlers and calls for "baby gates" the agents cannot bypass, along with clear ownership of risk and a record of everything agents do [[1]](#ref-1).
- **Risk at scale.** McKinsey notes that a flaw in one agent can travel downstream and be amplified, so the risk is not just a wrong answer but wrong answers at scale [[2]](#ref-2).
- **High failure rates.** BCG itself estimates that about 70% of AI transformations fall short of expectations [[3]](#ref-3).

**What is missing**

In their published work I found little systematic discussion of rollback plans, parallel running or business continuity. Their prescription for failure is usually to invest more and go further:

- BCG argues that an illusion of early success leads leaders to cut funding before the transformation is complete, and that the "last mile" must be finished [[4]](#ref-4).
- McKinsey proposes a 1:3:5 pattern: for every dollar spent on agentic technology, three go to process redesign and five to capability building and adoption [[5]](#ref-5).
- Failure is usually attributed to the client: weak leadership or poor change management.

**Five root causes for the silence on rollback**

1. **Business model.** Revenue comes from moving transformations forward. Talking about rollback admits the plan may fail and shrinks the project.
2. **Asymmetric risk.** The consulting team leaves when the project ends; the client bears the cost of failure. Without skin in the game, rollback is not a core topic.
3. **Asymmetric attribution.** Success is credited to the methodology, failure to execution. In that story the methodology is never wrong, so it never needs a way back.
4. **The narrative.** They sell urgency and certainty. Dwelling on exits weakens the case for "bold, complete change."
5. **Division of labor.** Rollback, disaster recovery and business continuity belong to engineering, operations and risk. They are technical, low-margin work, not the home ground of strategy consulting.

## 3. AI is strategy, and so is the way back

Consulting firms position AI as a strategic issue, yet respond to failure tactically. This is the most fundamental contradiction in their approach.

BCG estimates that roughly 70% of AI's value potential sits in core business workflows [[4]](#ref-4). If AI is reshaping core workflows, failure means core business disruption, which is a strategic risk. Yet the responses on offer, more guardrails, more budget, stronger change management, are tactical patches. A strategy consulting firm that offers only tactical remedies for failure is selling half a strategy.

Reversibility at the strategic level means at least four things:

1. **Resilience is part of the goal.** Transformation targets include business continuity and reversibility, not just efficiency and profit, and these are written into the board's and executives' risk appetite.
2. **The roadmap is staged and gated.** Every stage has criteria for moving forward and conditions for stepping back.
3. **The operating model works in both directions.** Organization, roles, skills and budgets support moving forward and moving back.
4. **Reversibility is funded as an option.** The cost of keeping a way back buys the right to try boldly. Companies with an exit move forward faster.

In other words, rollback is not the opposite of transformation; it is what makes bold transformation possible. The 3A strategy below was designed on this principle.

## 4. The 3A strategy: All Online, Automatic, Autonomous

3A is a digital strategy I led and delivered in cross-border payments (the full framework is in [From All Online to Autonomous](/articles/bank-ai-path-all-online-to-autonomous/)). It is not a one-off redesign but three successive stages, each keeping the ability to fall back to the stage below. The roadmap was later adopted as the institution-level strategic roadmap.

[![Every 3A stage can fall back: All Online (information online, less client re-entry) → Automatic (automate only confirmed rules) → Autonomous (gradually delegate low-risk cases); any stage that fails or meets a new risk falls back to the manual channel, which is both the safety net for automation and the source of new rules](/images/articles/reversible-ai-3a-en.svg)](/images/articles/reversible-ai-3a-en.svg)

Move forward only when the criteria are met; on failure or a new risk, fall back to the manual channel, which exists from day one and is never dismantled.

**All Online: move information online before adding AI**

- Talking with clients who resisted digitization, I found they did not object to digital itself. They objected to copying, uploading or re-keying documents they already had into the bank's systems. So the key to All Online is to minimize what clients must submit for a payment.
- From this came the 3L client strategy: Paperless → InfoLess → InfoLeast, rolled out by client maturity and risk level.
- The logic of InfoLess: payments follow real business, so proving a payment is compliant means proving the business is real and lawful. Collecting evidence directly from counterparties, trusted intermediaries or government systems is cheaper, more authentic and more complete than asking the payer to prove it.
- For example, we connected to external government and third-party data systems, routed each request to the lowest-cost source, and normalized the different formats into one standard message. This capability significantly raised client online adoption.

**Automatic: automate only confirmed rules**

- The core principle is to let systems execute only compliance rules that have already been confirmed, never to let them guess.
- Rules are configured on a low-code platform and approved jointly by operations, compliance and product; trained operations staff maintain them. When regulation or client needs change, we change configuration, not code.
- In automated collections matching, any receipt that fails a condition goes back to the manual queue with the reason attached. Whatever automation cannot handle, people pick up directly.

**Autonomous: delegate step by step, within what regulation allows**

- Regulatory facilitation measures let qualified institutions simplify documentation for low-risk clients. We used rules (or AI) to exempt low-risk clients and scenarios from submitting and checking documents, while widening post-payment alert rules.
- Humans stay in the loop: only fully approved scenarios pass automatically, rules can switch any business back to manual review at any time, and rules or AI give reviewers the basis and likelihood of risk to speed their decisions.

**Scope**

The full 3A rollout changed the work of several hundred people across multiple functions, including operations, relationship managers, sales, technology, compliance and product. This is exactly the "process and organizational redesign" consulting firms describe, except that we advanced stage by stage, with a way back at every stage.

## 5. Eight design principles for reversible transformation

Reversibility is not a patch added later; it is a capability designed into the process from day one. The table maps general principles to how 3A applied them.

| Principle | What it means | In 3A |
| --- | --- | --- |
| 1. Choose cases by cost of error × reversibility | Start where errors are cheap and easy to correct; for high-risk, irreversible decisions, AI only advises | 3L tiers clients by maturity and risk; only low-risk clients enter InfoLeast |
| 2. Build the manual path before the automated one | Before automating, make sure people can complete the same path | External data exchange first had a manually triggered channel: when a source was down or auto-exchange failed, staff triggered it by hand and fed results into approval |
| 3. Automate only confirmed rules | Do not let systems handle cases whose rules are not settled | Compliance rules are approved jointly by compliance, product and operations, and re-approved and re-tested on every change |
| 4. Run in shadow mode | Run old and new in parallel, act only on the old result, switch after sustained comparison | Rules are validated with test data and scenario simulation before going live |
| 5. Roll out gradually | Open up by share, client segment or region, with clear release criteria at each step | Paperless → InfoLess → InfoLeast is itself a staged rollout by client tier |
| 6. Circuit breakers and automatic downgrade | Set thresholds in advance; when breached, fall back to the rules engine or people automatically | Any receipt failing a condition returns to the manual queue with a reason; rules can move a scenario back to manual review |
| 7. Route by confidence | High confidence is processed automatically; low confidence or large amounts go to people | Rules or AI give reviewers the basis and likelihood of risk |
| 8. Reduce technology and vendor lock-in | Pin model versions, version-control configuration, keep fallbacks for critical cases | Adapters hide format differences across external sources; protocol changes mean configuration changes, not system changes |

**The most overlooked part: the organizational ability to fall back**

Rollback is not just a technical switch. If the original staff are laid off, skills are lost and procedures are retired, flipping the switch back leaves no one to take over.

When rolling out 3A, I told the operations team that manual review would still be needed, but their workload would fall sharply. The manual queue never went away: it is both the safety net for automation and the source of new rules.

Set a "fallback window": keep key roles, procedures and the minimum working capability of the old process, and retire them gradually once the new process is stable.

**The cost to face honestly**

Parallel running, keeping the old team and building monitoring all cost money, and short-term efficiency may even drop. The key is to agree with decision-makers in advance: how long to keep it, how much it costs, and what criteria allow it to be retired.

## 6. Manage AI like talent: autonomy is earned by promotion

If AI is strategy, its governance cannot stop at "tool plus guardrails." It needs a management system that can evolve. My position: [manage AI like talent](/articles/manage-ai-like-talent/).

- **Talent has levels; AI should have authority levels.** New hires prepare the work and senior staff decide; only after proving themselves do they judge independently. So with AI: first execute confirmed rules in the Automatic stage, then gradually earn judgment in the Autonomous stage.
- **People sit at the key decision nodes.** On the critical decision path, AI finishes all the preparatory work and must pause for authorization. Whether AI may decide depends on the risk at that node.
- **Promotion and demotion both need a mechanism.** Performance reviews promote people and also move them. AI authority must go both ways: proven-safe scenarios are promoted to full automation, and new risks send them back to manual review. A demotion is not a failure; it is the management system working.
- **ROI needs no new method.** The mature practices companies use to evaluate investment in people apply directly to AI. ROI is both a metric and a signpost; the key is finding the path to reach it.

Seen this way, rollback is not a tactical remedy but part of the strategy: an authority system that can only promote and never demote is itself a flawed strategy.

## Conclusion: write reversibility into the strategy

The success of an AI transformation depends less on how complete the redesign is than on whether the company can move freely between going forward and stepping back. Consulting firms sell AI as strategy but fix failure as a tactical problem. That is the gap in their methodology.

Four recommendations for decision-makers:

1. **Define reversibility at the strategic level.** Put business continuity and reversibility into transformation goals and risk appetite, rather than leaving them to IT and operations to fix afterward.
2. **Advance in stages, with a way back at each.** First move information online, then automate confirmed rules, and only then delegate within what regulation allows.
3. **Manage AI like talent.** Replace the "one-time go-live" with an authority system that can promote and demote.
4. **Agree on the exit with your consultants.** Before signing, ask: if it fails, what is the rollback plan, who executes it, who bears the cost, and can fees be tied to results?

Redesign is necessary, but a good strategy explains not only how to move forward but how to step back safely. With a way back, you can move forward boldly.

## Related reading

- [From All Online to Autonomous: A Product Strategy for AI-Ready Banking Platforms](/articles/bank-ai-path-all-online-to-autonomous/)
- [Why AI Transformations Fail: When AI Is Just Technology, Not the CEO's Strategy](/articles/why-ai-transformations-fail/)
- [Manage AI Like Talent, Not Like Software](/articles/manage-ai-like-talent/)

## References

1. <span id="ref-1"></span>McKinsey & Company. [Are Your AI Guardrails Keeping Pace with Your Agents?](https://www.mckinsey.com/featured-insights/themes/are-your-ai-guardrails-keeping-pace-with-your-agents)
2. <span id="ref-2"></span>McKinsey & Company, The McKinsey Podcast. [Trust in the Age of Agents](https://www.mckinsey.com/capabilities/quantumblack/our-insights/trust-in-the-age-of-agents)
3. <span id="ref-3"></span>Boston Consulting Group. [Artificial Intelligence at Scale](https://bcg.com/ru-ru/capabilities/digital-technology-data/artificial-intelligence)
4. <span id="ref-4"></span>Boston Consulting Group (2026). [Five Barriers CEOs Must Overcome for AI Impact](https://www.bcg.com/publications/2026/five-barriers-ceos-must-overcome-for-ai-impact)
5. <span id="ref-5"></span>McKinsey & Company. [How to Close the Agentic Adoption Gap](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/how-to-close-the-agentic-adoption-gap)
