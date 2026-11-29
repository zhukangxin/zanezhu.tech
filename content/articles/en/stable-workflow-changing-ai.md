---
title: "AI Keeps Changing, the Business Must Stay Stable: Let the Workflow Absorb the Change"
date: 2026-11-29
description: "What changes in AI is its capability; what a business needs is stability. Separate structure from content: the stable structure is the business workflow plus a quality standard for every step, and AI is the changing content. The workflow stays the same while each step moves from people to proven AI, and people can always take over when AI fails."
tags: ["AI","AI strategy","Workflow","Product management","Enterprise transformation"]
publication: ""
external_url: ""
cover: "/images/uploads/cover_en_stable-workflow-changing-ai.png"
draft: false
---

## 1. AI changes; the business needs to stay stable

For the past two or three years, a new generation of models has arrived every few months. Context windows grew longer, reasoning got stronger, models learned to call tools and to finish multi-step tasks on their own. AI is changing, and changing fast. But look closely and what changes is always AI's **capability**: what it can do, how well, and at what cost.

A business wants the opposite. Customers want reliable delivery. Regulators want traceable processes. Employees want clear responsibilities. Finance wants predictable costs. A business structure that has to be torn down and rebuilt every quarter cannot be run, however advanced it is.

So every company adopting AI faces a real tension: **how do you absorb AI's continuous progress without shaking the business structure every time it moves?** My answer is to find a middle layer that can absorb the change. That layer is **the business workflow, plus a quality standard for every step in it.**

## 2. Chasing AI with your business structure costs too much

Many companies start by redesigning their organization and processes around a specific AI tool or model. This creates three problems:

- **Constant rework.** AI capability turns over in months; organizations and processes change over years. A structure built around one generation of capability may be outdated before it is fully rolled out.
- **Uncontrolled risk.** When the process itself keeps changing, it is hard to tell whether a problem comes from the AI, the process or the people, and lines of accountability blur.
- **Organizational resistance.** Large structural changes ripple through headcount, roles and performance reviews. The friction of the change often costs more than the AI brings in.

The root cause is treating fast-changing AI as if it were the business structure itself. The fix is to **separate structure from content: the structure stays the same, the content changes.** Treat AI as the content and operations inside each step, and treat the workflow as the structure that does not change.

Four arguments support this:

1. **They change at different speeds.** The workflow is set by the business itself: what customers need, how value is delivered, what regulators require. These change over years. AI capability changes over months. Put the fast variable in the content and the slow variable in the structure, and the fast variable's swings will not reach the structure.
2. **Replacing a step does not affect the steps around it.** A workflow constrains each step in only three ways: what it receives, what it delivers, and the standard the delivery must meet. It does not say how the step does its work. If a new performer delivers to the same standard, the next step receives the same input as before. Apply this step by step and the output of the whole workflow is unchanged. So whether a step is performed by a person, a person with AI, or AI alone, the structure does not need to change.
3. **It has happened many times before.** Accounting moved from paper ledgers to computerized bookkeeping and then to ERP. The process (voucher → posting → reconciliation → reporting) never changed; what changed was who did each step and with what tools. AI replacing the performer of a step is the same kind of change.
4. **The reverse does not hold.** If AI is the structure, every model upgrade means redrawing processes and redefining roles. The company would be in permanent reorganization, which directly contradicts the business's need for stability.

Layered architecture follows the same logic: **what stays fixed is the logical dependencies and interfaces between layers; what changes is the content that implements each layer.** As long as the upper layer uses the lower layer through the agreed interface, the lower layer's implementation can be replaced again and again without the upper layer needing to know. For a business, the workflow and the step-level quality standards are those fixed dependencies and interfaces. AI is the implementation inside, and it keeps being updated.

## 3. The stable layer: workflow + step-level quality standards

My core argument is this: **what can absorb changes in AI capability without disrupting the business structure is the business workflow, plus the quality standard for each step.**

There are two parts:

1. **The workflow:** the steps a piece of business goes through from input to output, their order, and where it branches or needs approval. It reflects the logic of the business, not who does the work.
2. **Step-level quality standards:** what each step receives, what it delivers, and to what standard: accuracy, turnaround time, cost, compliance requirements, and what happens when something goes wrong.

Once both are clearly defined, "who performs this step" becomes a replaceable choice. The performer can be a person, a person with AI, or proven AI. As long as the step's quality standard is met, neither the neighbouring steps nor the business structure has to change.

In other words, the workflow and its quality standards are the fixed **structure**; AI is the changing **content and operations**. Each AI upgrade simply means that more steps can pass their quality checks and be handed to AI. It does not mean redrawing the org chart.

[![Fixed structure, changing content: changing AI capability sits on top and enters the workflow only after passing step-level quality checks; within the workflow, performers move from people to proven AI; the business structure below stays stable](/images/articles/stable-workflow-layers-en.svg)](/images/articles/stable-workflow-layers-en.svg)

AI capability keeps changing at the top, and enters the workflow in the middle only by passing each step's quality checks. The business structure at the bottom therefore stays stable.

This view is not an outlier. After reviewing more than 50 agentic AI builds it led, McKinsey summed up its first lesson as "it's not about the agent; it's about the workflow": agents create value only when they are part of an end-to-end workflow, and the first step is mapping the process and users' pain points [[1]](#ref-1).

## 4. Three workflows that cover the full business lifecycle

This approach is not limited to a few roles. It covers three workflows across the business lifecycle: building and launching a business, growing and operating it, and winding it down and retiring it. Their steps differ, but the logic is the same: the process stays fixed while the performers of each step are gradually replaced.

| Workflow | Typical steps | Example quality standards | Steps to hand to AI first |
| --- | --- | --- | --- |
| Build and launch | Research → solution design → prototype → testing → review → launch | Requirement coverage, prototype usability, defect rate | Organizing research, generating prototypes, writing test cases |
| Grow and operate | Lead generation → customer service → data analysis → business review | Response time, resolution rate, accuracy of analysis | FAQ-type customer service, report generation, anomaly detection |
| Wind down and retire | Exit assessment → customer migration and notice → data and asset disposal → compliant shutdown | Migration completion rate, compliant data disposal, cost of exit | Impact analysis, customer notices and Q&A, data archiving checklists |

The table is illustrative; each company needs to define its own steps and metrics. The point is that every step needs a measurable quality standard first. Only then does "hand it to AI" mean anything.

## 5. From people to AI, one step at a time, proof first

"The workflow stays the same while steps move from people to AI." The key words are "gradually" and "proven". Replacing a step usually goes through four stages:

1. **People perform the step and set a baseline.** People do the work while the quality standard is quantified, and their actual performance becomes the baseline.
2. **AI assists; people are accountable.** AI produces drafts or recommendations, people review them before delivery, and the gap between AI output and the baseline is tracked continuously.
3. **AI performs; people spot-check.** Once AI meets the standard consistently over a long enough period and a large enough sample, AI takes the lead and people only spot-check and handle exceptions.
4. **AI owns the step under continuous monitoring.** The step is formally handed to proven AI, but its quality metrics are monitored continuously. If they fall below the standard, the step rolls back to the previous stage.

[![Four stages for moving one step from people to AI: people perform and set a baseline; AI assists and people are accountable; AI performs and people spot-check; AI owns the step under monitoring. Every stage is judged against the same quality standard, and a step that falls below it rolls back one stage](/images/articles/stable-workflow-node-path-en.svg)](/images/articles/stable-workflow-node-path-en.svg)

This brings three benefits. First, risk is contained within a single step and does not spill over into the whole business. Second, "is the AI reliable?" stops being a matter of opinion and becomes a question answered by step-level metrics. Third, when a new model generation arrives, the company only needs to re-test it against the same metrics to see which additional steps it can hand over. The change in AI is absorbed rather than disruptive.

McKinsey's experience matches this. It recommends treating agents like new employees, with clear job descriptions, onboarding and continual feedback, and evaluating them with metrics such as task success rate and hallucination rate. It also advises monitoring every step of the workflow, not just the final outcome, so that when something goes wrong you can find where [[1]](#ref-1).

People's roles shift naturally as well: from performing steps to designing workflows, setting quality standards and supervising AI performance.

A November 2025 report from the McKinsey Global Institute reaches a similar conclusion. Applying AI to individual tasks inside old processes is unlikely to bring large productivity gains; work must be redesigned at the level of whole workflows. People's roles will shift from doing tasks to directing how machines do them, with more time spent validating results, handling exceptions and interpreting outputs [[2]](#ref-2).

## 6. AI patterns revisited: an effective AI pattern is itself a workflow

New AI patterns keep appearing, and each looks like a brand-new way of doing business. But take them apart and the reason they work is that each relies on a workflow: which step the model performs, who it hands off to, and when it retries or stops. And the **requirements and quality standard for each step are set by the prompt**.

Anthropic, summarizing what it learned from working with dozens of teams building agents, draws a similar line. "Workflows" orchestrate models and tools through predefined paths; "agents" let the model decide its own steps and tool use. For well-defined tasks, workflows are more predictable and consistent [[3]](#ref-3). The first five patterns in the table below (prompt chaining, routing, parallelization, orchestrator-workers and evaluator-optimizer) come from that article.

In his *Agentic AI* course at DeepLearning.AI, Andrew Ng groups agentic workflows into four design patterns: reflection, tool use, planning and multi-agent collaboration. The course starts from breaking business processes down into agentic workflows and identifying each step, and it evaluates both the whole system and individual components [[4]](#ref-4). This is the same idea as "workflow + step-level quality standards".

The table breaks common AI patterns down into workflows:

| AI pattern | Workflow | Requirements and quality standards set by the prompt |
| --- | --- | --- |
| Prompt chaining | Break down the task → generate step 1 → gate check → generate step 2 → output | The task, input and output format of each step, and what it takes to pass the gate |
| Routing | Classify the input → send it to the matching flow → specialized handling → output | Classification criteria and the handling rules for each category |
| Parallelization (sectioning or voting) | Split into subtasks → run in parallel → aggregate or vote → output | Subtask boundaries, aggregation rules, voting thresholds |
| Orchestrator-workers | Orchestrator plans → assigns subtasks → workers complete them → orchestrator combines → output | Planning principles, each worker's scope, completeness of the combined result |
| Evaluator-optimizer | Generate → evaluate → give feedback → revise → output once it passes | The evaluation criteria are the quality standard, plus pass conditions and a maximum number of rounds |
| Retrieval-augmented generation (RAG) | Understand the question → retrieve sources → filter relevant content → answer from sources → cite | Answer only from sources, citation rules, what to say when nothing is found |
| Autonomous agent (ReAct loop) | Think → act (call a tool) → observe → repeat until done → deliver | The goal, available tools, forbidden actions, stopping conditions |
| Multi-agent collaboration | Break down the task → role A works → hand off → role B works → cross-check → output | Each role's job description, format and completeness of hand-offs |
| Human-in-the-loop | AI generates → human review gate → approve or send back → execute | Which cases must go to a person and what information must come with them |
| Copilot | A person starts the task → AI suggests or drafts → the person edits and confirms → the person delivers | Scope, style and format of suggestions; accountability for the step stays with the person |

The table shows that the prompt plays the same role in an AI pattern as a job description and acceptance criteria do in a company:

- **Role instructions** correspond to the job's responsibilities;
- **Input and output formats** correspond to the hand-off rules between steps;
- **Examples (few-shot)** correspond to samples of acceptable work;
- **Constraints and evaluation criteria** correspond to the quality standard and acceptance conditions.

McKinsey likewise argues for giving agents clear "job descriptions" [[1]](#ref-1), and Anthropic advises writing prompts and tool descriptions with the care you would put into documentation for a new junior developer, then refining them through thorough evaluation [[3]](#ref-3).

One caveat: the prompt states the standard, but whether a model actually meets it must be verified with independent test sets and with monitoring after launch. That is the verification described in section 5.

The conclusion: **an effective AI pattern is itself a workflow, and the prompt is the step-level quality standard written for AI.** When models improve, what usually changes is that prompts can get simpler and some steps can be merged or lose their human review gate, while the backbone of the business workflow stays the same. This reinforces the main argument: once a company defines its workflow and step standards clearly, it has already prepared the slots where AI can plug in.

So a company does not need to chase every new AI pattern. With its workflow and step-level standards defined, it can judge any new pattern with the same yardstick: which steps does it now bring up to standard, and where does it require me to change a hand-off?

## 7. The right order: map the workflow first, then replace step by step

Using AI well does not start with picking the strongest model. It starts with clearly writing down the business's **stable workflow** and the **quality standard for each step**. The order matters:

1. **Map the workflow.** For building and launching, growing and operating, and winding down and retiring, write down the steps, their order, branches and approval points. Separate what the nature of the business requires from what is merely habit.
2. **Define quality standards and owners.** For each step, state its input, output and acceptance standard, and name one person accountable for the result.
3. **Replace steps with AI one at a time.** Start with the steps whose standards are clearest and where mistakes cost least. Move through the four stages in section 5, proving one step before replacing the next.

AI will, of course, also take part in designing workflows. As section 6 showed, every AI pattern is a small workflow inside. AI can also help map and improve a company's workflows, for example by spotting steps that can be merged or run in parallel. But whoever does the design, the result must come back to clear steps, standards and owners, and must be confirmed by people before it becomes part of the business.

It is worth noting that McKinsey puts more emphasis on redesigning end-to-end workflows around AI [[1]](#ref-1). This does not contradict the argument here. When introducing AI, use the moment to clean up and improve the workflow once. After that, the workflow's backbone and step standards should stay stable, as the foundation for step-by-step replacement.

The biggest benefit of this approach is that **when AI fails, people can catch it.** Because the workflow and responsibilities are clear:

- **You know where the problem is:** every step has quality metrics, so output below standard is spotted quickly and traced to a specific step;
- **You know who takes over:** every step has an owner, who steps in as soon as the AI stops;
- **You know how to do the work:** the person works to the same quality standard, so the steps before and after are unaffected;
- **The impact is contained:** the failure stays inside one step instead of bringing the whole business to a halt.

[![Human fallback when AI fails: a step-level quality alert fires, the problem is traced to one step, the step owner takes over immediately and works to the same standard, and the steps before and after keep running](/images/articles/stable-workflow-fallback-en.svg)](/images/articles/stable-workflow-fallback-en.svg)

Industry practice also keeps room for people to step in. Anthropic recommends that agents pause and return control to a person at checkpoints or when they hit blockers, and that they run under stopping conditions such as a maximum number of iterations [[3]](#ref-3). McKinsey notes that people remain responsible for accuracy, compliance, judgment and edge cases, for example through expert review of high-stakes outputs and a final human sign-off [[1]](#ref-1).

Conversely, a company that hands a whole business to AI without first mapping its workflow is stuck when the AI makes a mistake: it does not know where the error is, has no one ready to take over, and can only roll everything back. A clear workflow with quality standards is both the precondition for bringing AI in and the safety net when AI fails.

## 8. Conclusion: stay constant to handle constant change

AI's capabilities will keep changing, possibly faster and faster. A company cannot predict what the next generation of models will be able to do, but it can design its business now so that it can take in whichever generation comes next.

The part that does not change is the business workflow and the quality standard for each step. Together they capture the company's understanding of its own business, and they are its real core asset. In this framework AI is not a disruptor; it is a set of performers that each prove themselves and take up their place step by step.

So the first step in adopting AI is not choosing a model. It is answering two questions: **What is our business workflow? And what does "good enough" mean at each step?** Answer those clearly, and you can stay constant while everything around you changes.

## References

1. <span id="ref-1"></span>Yee, L., Chui, M., Roberts, R. & Xu, S. / McKinsey & Company (September 12, 2025). [One year of agentic AI: Six lessons from the people doing the work](https://www.mckinsey.com/capabilities/quantumblack/our-insights/one-year-of-agentic-ai-six-lessons-from-the-people-doing-the-work).
2. <span id="ref-2"></span>McKinsey Global Institute (November 25, 2025). [Agents, robots, and us: Skill partnerships in the age of AI](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/agents-robots-and-us-skill-partnerships-in-the-age-of-ai).
3. <span id="ref-3"></span>Anthropic (December 19, 2024). [Building effective agents](https://www.anthropic.com/research/building-effective-agents).
4. <span id="ref-4"></span>Ng, A. / DeepLearning.AI. [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) (online course).
