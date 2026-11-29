---
title: "Ten Symbols Can Draw Any Workflow: A Constructive Proof"
date: 2026-11-28
description: "If a workflow is made of a finite number of executable operations, each with a finite set of outcomes, and the next step can always be decided, then it can be drawn as a behaviorally equivalent flowchart with ten symbols: Start, End, Simple and Composite Operations, Branch, Merge and a few connectors. This article proves it across three dimensions — control, concurrency and scale — and walks through a cross-border payment example."
tags: ["Process design", "Product management", "Digital transformation", "Bank operations"]
publication: ""
external_url: ""
cover: "/images/uploads/cover_en_ten-symbols-workflow.png"
draft: false
---
**The claim: if a workflow is made of a finite number of executable operations, each operation produces one of a finite set of outcomes, and what happens next can be decided from past outcomes and data, then the workflow can always be drawn as a behaviorally equivalent flowchart using just ten symbols.**

The ten symbols are:

1. **Start**: where the process begins
2. **End**: where the process ends
3. **Simple Operation**: a single step that moves to a different next node depending on its outcome
4. **Composite Operation**: a complex step made up of many simple operations
5. **Branch**: goes to several next nodes at the same time
6. **Merge**: waits until several upstream nodes have all finished before continuing
7. **Start-from-External**: the starting node inside a composite operation
8. **End-to-External**: an ending node inside a composite operation
9. **flow**: a directed arrow connecting one node to the next
10. **connector**: an auxiliary junction; two connectors with the same number are the same point, and the two segments together form one flow. It exists mainly to keep drawings clean

## 1. The proposition

Let the symbol set be Σ = { Start, End, Simple Operation, Composite Operation, Branch, Merge, Start-from-External, End-to-External, flow, connector }. The proposition to prove is:

> For every workflow W that satisfies the assumptions in Section 3, there is a flowchart G that uses only the symbols in Σ and is behaviorally equivalent to W: it performs the same operations, with the same ordering and concurrency, and ends under the same conditions.

The proof is constructive. It does not just say a drawing exists; it shows how to draw it. Workflows get complicated along three independent dimensions, and the article shows that Σ covers each one:

1. **Control complexity**: decisions, alternative paths, rework and loops (Section 4).
2. **Concurrency complexity**: several things happening at once, waiting for one another, racing and synchronizing (Section 5).
3. **Scale complexity**: hundreds or thousands of steps and deeply nested sub-processes (Section 6).

The argument rests on two classic results: Böhm and Jacopini's 1966 structured program theorem (sequence, selection and iteration are enough to express any algorithm), and the Workflow Patterns catalogued by van der Aalst and colleagues in 2003. Section 7 asks whether every symbol is really needed, Section 8 works through a cross-border payment process, and Section 9 sets out where the result stops applying.

## 2. Precise semantics of the symbols

To prove that something can be expressed, we first need to say exactly what each symbol does. This article uses **token semantics**: picture one execution as tokens moving along the flows, and a node runs whenever a token reaches it. The whole process also shares **process data** (variables, forms, counters, status flags) that operations can read and write.

[![Drawing conventions for the ten symbols: Start and End are rounded pills, Simple Operation is a rectangle, Composite Operation is a double-bordered rectangle, Branch and Merge are thick bars, Start-from-External and End-to-External are dashed pills, flow is an arrow, connector is a small numbered circle](/images/articles/ten-symbols-legend-en.svg)](/images/articles/ten-symbols-legend-en.svg)

| Symbol | In / out | Execution semantics |
| --- | --- | --- |
| Start | 0 in / 1 out | Creates one token when the process starts. |
| End | ≥1 in / 0 out | A token that arrives is consumed. The process ends when no active tokens remain. |
| Simple Operation | ≥1 in / k≥1 out | Every incoming token triggers one execution. It performs one indivisible action, may read and write process data and may wait for an external event. It produces one of k outcomes, and the token leaves on the flow for that outcome. |
| Composite Operation | ≥1 in / k≥1 out | From outside, the same interface as a Simple Operation. Inside, a sub-flowchart that starts at Start-from-External and finishes at one of its End-to-External nodes; that node's label is the outcome. |
| Branch | 1 in / n≥2 out | Consumes one token and sends one token down every outgoing flow: all successors start together. |
| Merge | n≥2 in / 1 out | Waits until a token has arrived on every incoming flow, then combines them into one token: waits for all predecessors. |
| Start-from-External | 1 in from outside / 1 out inside | The entry point inside a composite operation: receives the token coming in from outside. |
| End-to-External | ≥1 in inside / 1 out to outside | An exit inside a composite operation. It carries an outcome label and hands the token back to the outside flow with the same outcome. |
| flow | one exit → one entry | A directed arrow. It only carries tokens and does no processing. |
| connector | used in pairs | Two connectors with the same number are the same point; the two segments together are one flow. |

Two rules are easy to overlook but matter for the proof:

- **Several flows pointing at the same operation mean "run when any one arrives"** (an exclusive, or XOR, join). Only Merge means "run when all have arrived" (an AND join). Together they cover both basic kinds of join.
- **Decisions need no separate diamond.** A pure decision ("amount > 100,000?") is a Simple Operation whose action is to evaluate the condition and whose outcomes are "yes" and "no".

## 3. What counts as "any complex workflow"

"Any" needs boundaries, or there is nothing to prove. This article defines a workflow as a triple:

**W = (A, D, R)**

A is the set of activities, D is the process data, and R is the control rules: after an activity ends, which activities may start, whether they run in parallel and whether they must wait for others. W must satisfy four assumptions:

1. **Finiteness**: A is finite, and every execution of an activity produces an outcome from a finite set (for example "approve / reject / send back for changes").
2. **Executability**: every activity that is not broken down further is an executable action. It can read and write D and can wait for external events (a customer reply, a timer, a system callback).
3. **Decidability**: R is computable. What happens next is fully determined by the outcomes so far and the current values of D.
4. **Finite nesting**: activities may be broken down into sub-processes, but only to a finite depth.

**Behavioral equivalence** means: for every initial data set and every sequence of external events, G and W produce the same partial order of activity executions (what must come before what, and what may run at the same time), the same data changes and the same termination conditions.

These assumptions are not demanding. Approvals, procurement, payment clearing, customer service, production scheduling and software releases almost always satisfy them. Section 9 discusses the cases that do not.

## 4. Proof 1: control-flow completeness

**Result: Start, End, Simple Operation and flow alone can express any sequential workflow (one thing at a time), with the same control power as any computer program.**

**Lemma 1 (sequence).** "Do A, then B": one flow from A to B.

**Lemma 2 (selection).** "Take a different path depending on the case": each of a Simple Operation's k outcomes gets its own flow. For a decision based on data, insert a Simple Operation that only evaluates the condition. A multi-way choice is just k > 2. Where separate paths come back together, point them at the same node (an XOR join, see Section 2).

**Lemma 3 (iteration).** "Redo it if it fails", "process items until none are left": point a flow back to an earlier node to form a loop. A while loop is a decision node "anything left to process?": "yes" leads to the processing step, which flows back to the decision; "no" leaves the loop. Add a counter and you have "retry at most three times".

**Theorem 1.** Every sequential workflow that satisfies the assumptions in Section 3 can be drawn as an equivalent flowchart using only the symbols above.

*Proof.* A sequential workflow has exactly one "current activity" at any moment. Draw one Simple Operation for each activity in A, with one exit per outcome (finite by assumption 1). For each outcome, R names the next activity. If the next activity depends only on that outcome, draw a flow; if it also depends on data, add a decision node first and split there (assumption 3 guarantees the decision is computable). Connect Start to the first activity and send every "process ends here" outcome to End. By construction, the path of the token in G matches the execution path of W step for step. □

This construction allows arbitrary jumps, so it is freer than a "structured" flowchart. The Böhm–Jacopini theorem guarantees the converse: if you want a tidier chart, nesting only sequence, selection and iteration will always work, at the cost of perhaps a few extra flag variables.

**Corollary (computational universality).** Three Simple Operations ("increment counter", "decrement counter", "is the counter zero?"), two counters and loops are enough to simulate a Minsky counter machine, which is equivalent to a Turing machine. So when it comes to deciding what happens next, these symbols are as expressive as anything can be: any routing rule a computer can compute can be drawn.

## 5. Proof 2: concurrency completeness

**Result: once Branch and Merge are added, any process where several things run at the same time and coordinate somewhere can be drawn, and every widely recognized workflow control pattern can be built from Σ.**

**Lemma 4 (parallel split).** "After A, start B and C together": A → Branch → B, C. Branch turns one token into n, so from then on the process has several parallel "current activities".

**Lemma 5 (synchronization).** "Do D only after both B and C are done": B, C → Merge → D. Merge collects n tokens back into one.

**Lemma 6 (coordination primitives).** Because a Simple Operation can read and write shared data and wait for a condition, "check and set a flag", "increment or decrement a counter" and "wait until a resource is free" are all valid Simple Operations. Together they give mutual-exclusion locks and semaphores. Dijkstra's classic result is that parallel split, synchronization and semaphores are enough to express any concurrent coordination logic.

**Theorem 2.** Every workflow that satisfies the assumptions in Section 3 and includes concurrency can be drawn as an equivalent Σ flowchart. The table below builds each of the basic control patterns identified by van der Aalst and colleagues — the yardstick the industry uses to test the expressiveness of standards such as BPMN and UML activity diagrams.

| Workflow pattern | Meaning | Construction with Σ |
| --- | --- | --- |
| Sequence | B after A | flow |
| Parallel split | Start several paths at once | Branch |
| Synchronization | Wait until several paths are all done | Merge |
| Exclusive choice | Take exactly one of several paths | The outcome exits of a Simple Operation |
| Simple merge | Exclusive paths rejoin at one point | Several flows into the same node |
| Multi-choice | Start any subset of paths, by condition | Branch into n paths; each starts with a decision "is condition i true?": if yes, do task i, otherwise skip it; all paths go into a Merge |
| Synchronizing merge | Wait only for the paths actually started | As above: skipped paths reach the Merge at once, so nothing gets stuck |
| Multi-merge | Each arriving path triggers the next step separately | Several flows into the same Simple Operation (every token triggers one run) |
| Discriminator / m-out-of-n join | Continue once the first m paths finish | End each path with "add 1 to the finish count; has it just reached m?": if yes, continue, otherwise go to End |
| Arbitrary cycles | Return from any point to any earlier point | A flow back to an earlier node |
| Implicit termination | The process ends when nothing is left to do | The semantics of End: the process ends when no tokens remain |
| Multiple instances (count known at design time) | Run the same task n times in parallel | Branch into n copies, then Merge |
| Multiple instances (count known only at run time) | For example, "handle each order line separately" | A Branch inside a loop: one path starts an instance; the other asks "is there another one?" and, if so, returns to the Branch. Each finished instance updates a counter; the last one continues and the rest go to End |
| Deferred choice | The first external event to occur decides the path | A Simple Operation "wait for event" whose outcome is whichever event arrives first |
| Interleaved parallel routing | Tasks in any order, but never two at once | "Acquire lock" before each task and "release lock" after it |
| Milestone | A step is allowed only while the process is in a given state | A Simple Operation "wait until state = X" |
| Cancel activity / cancel case | Withdraw part way through | Set a "cancelled" flag; each operation gains a "cancelled" outcome whose exit leads to clean-up or End |

*Proof of Theorem 2.* Start from the construction in Theorem 1. Wherever R says "start together", insert a Branch; wherever it says "continue only when all are done", insert a Merge. More complex coordination rules (partial completion, mutual exclusion, waiting for a state, cancellation) are all computable checks on shared data (assumption 3), implemented with the primitives of Lemma 6. The splitting, joining and waiting of tokens in G then match the concurrent partial order of W one to one. □

One practical note: every incoming flow of a Merge must eventually receive a token, or the process waits forever (a deadlock). That is a question of whether a particular chart is drawn correctly — known in the literature as soundness — not a limit on what the symbols can express.

## 6. Proof 3: hierarchical completeness and connectors

**Result: Composite Operation, with Start-from-External and End-to-External, can break a process of any size into a finite number of levels, each of them simple, and neither wrapping nor unwrapping changes behavior. Connectors change nothing at all.**

**Lemma 7 (wrapping).** Take any set of nodes S in a flowchart. You can wrap them in a Composite Operation:

1. Point every flow that enters S at the new composite node. Inside, connect Start-from-External to the original entry node. If S had several entries, set an "entry number" variable before entering and, inside, start with a decision node that dispatches on that number.
2. For every way of leaving S, draw an End-to-External with a matching label inside. Outside, give the composite node an outcome flow with the same label.
3. If S contains parallel paths, join them with a Merge before any End-to-External (or send surplus tokens to an internal End), so that the composite node hands back exactly one outcome each time.

From the outside, the wrapped node is indistinguishable from a Simple Operation: one token goes in and comes out carrying one outcome.

**Lemma 8 (unwrapping).** Conversely, replace a composite node with its inside: replace Start-from-External with the flow coming in from outside, and replace each End-to-External labeled r with the outside flow for outcome r. The resulting flat chart behaves exactly like the original.

**Theorem 3.** Every workflow that satisfies assumption 4 (finite nesting) can be drawn as a set of layered Σ flowcharts, and the number of nodes on each layer can be kept under any limit chosen in advance (say, 10).

*Proof.* By induction on nesting depth. At depth 0 the process contains only atomic activities and Theorems 1 and 2 draw it directly. Suppose every process of depth at most d can be drawn. In a process of depth d + 1, each decomposable activity is itself a sub-process of depth at most d, so by hypothesis it can be drawn; wrap it as a composite node (Lemma 7). The top level then contains only nodes that behave like Simple Operations, and Theorems 1 and 2 draw it. As for the node limit: whenever a layer has too many nodes, wrap part of it in a composite node. The node count strictly decreases, so a finite number of repetitions is enough. □

Lemma 8 shows that composite nodes add no expressive power: whatever they express, a flat chart can express too. Their value is in **keeping the cost of understanding under control**. A 500-step process drawn flat is unreadable; split into three levels of no more than eight nodes each, it is clear. A composite node can also be reused in several places, like a subroutine in a program.

**Lemma 9 (connectors).** Replace every pair of connectors with the same number — "… → ①" and "① → …" — with one flow from the start of the first segment to the end of the second. The resulting chart has exactly the same nodes and connections as the original. Connectors are purely a drawing device for avoiding crossing lines and continuing across pages; they have no effect on behavior. □

## 7. Necessity: is every symbol needed?

**Result: five of the ten symbols are indispensable for expressive power. The other five could in principle be replaced by other symbols, but keeping them makes the chart state its intent directly and stay readable.** The set is complete without being bloated.

The key is counting tokens. Start is the only node that creates a token, Branch is the only node that adds tokens, and End is the only node that removes them (Merge reduces their number too, but always leaves at least one).

| Symbol | Needed for expressive power? | Why |
| --- | --- | --- |
| Start | Yes | Without it there is no first token and the process cannot begin. |
| End | Yes | Every operation has at least one exit, so tokens never disappear anywhere else. Without End, the process cannot finish. |
| Simple Operation | Yes | The only node that actually does work or makes a decision. |
| flow | Yes | The only way to express ordering. |
| Branch | Yes | The only symbol that increases the number of tokens. Without it, the chart never holds more than one token, so everything happens one step at a time: total duration becomes the sum of the paths rather than the longest one, and behavior is no longer equivalent. |
| Merge | Replaceable | End each incoming path with "add 1 to the arrival count; is everyone here?": if yes, continue, otherwise go to End. But waiting for everything to finish is the most common kind of coordination, and a dedicated symbol makes it visible at a glance. |
| Composite Operation | Replaceable | Lemma 8: unwrap it. The cost is that large processes become unreadable and nothing can be reused. |
| Start-from-External | Replaceable | Exists only inside composite nodes and disappears when they are unwrapped. |
| End-to-External | Replaceable | Same as above. |
| connector | Replaceable | Lemma 9: it is just a flow. |

Notice that the five replaceable symbols all serve **people**: Merge makes the intent to synchronize explicit, composite nodes keep scale manageable, and connectors keep layouts tidy. A notation meant for real use should aim to be both executable by machines and readable by people.

## 8. Example: a cross-border payment process in ten symbols

The bank cross-border payment process below includes choices, rework, parallel work, synchronization, a retry loop and a sub-process, and it uses all ten symbols.

[![Top level of a cross-border payment process: Start → receive payment instruction → compliance review (composite, outcomes pass, manual review, reject) → create payment order → Branch into FX quote and limit and risk check in parallel → Merge → execute payment, retrying on failure while retries remain, then notify the customer and reach End](/images/articles/ten-symbols-payment-en.svg)](/images/articles/ten-symbols-payment-en.svg)

How to read it:

- **Choice**: compliance review has three outcomes, each with its own flow.
- **XOR join**: "create payment order" has two incoming flows (pass, release); either one triggers it.
- **Parallel work and synchronization**: the FX quote and the limit check run at the same time; the Merge waits for both before the payment is executed.
- **Loop**: if the payment fails and a retry is still allowed, the flow returns to "execute payment".
- **Connector**: the "deny" outcome of manual review reaches "notify customer: rejected" on the left through connector 1, instead of a long line across the whole chart.

[![Inside the compliance review composite operation: Start-from-External → Branch into sanctions screening and KYC document check in parallel → Merge → risk scoring; low, medium and high risk reach the End-to-External nodes pass, manual review and reject](/images/articles/ten-symbols-composite-en.svg)](/images/articles/ten-symbols-composite-en.svg)

Unwrapped, Start-from-External takes over the token coming in from outside, and the labels of the three End-to-External nodes — pass, manual review, reject — match exactly the three outgoing flows of compliance review in the top-level chart. This is the matching interface described in Lemmas 7 and 8: from the outside, the composite looks just like a Simple Operation with three outcomes.

## 9. Limits and conclusion

The proof depends on the four assumptions in Section 3. A few cases deserve comment:

- **Activities with infinite or continuous outcomes**, such as continuously adjusting a valve to the current temperature, are continuous control problems rather than discrete workflows. The usual approach is to keep the continuous value in the data and use a finite set of ranges as outcomes (high / normal / low).
- **Timeouts and forced interruption** are expressed in Σ as outcomes of an operation ("timed out", "cancelled"), which the operation itself detects and reports. This requires the execution system to support interrupting operations. If an action really cannot be interrupted, that is a limit of the real world, not of the notation.
- **Rules that cannot be decided mechanically**: if the next step depends on judgment nobody can spell out, model the judgment itself as a Simple Operation performed by a person ("manager decides"). Its outcomes are still finite, so assumption 3 is almost always met in practice.
- **Drawable does not mean drawn correctly**: this article proves expressive power. Whether a particular chart is sound — no deadlocks, no stray tokens, every path able to reach End — has to be checked separately.

**Conclusion.** Theorem 1 shows that control complexity can be expressed, up to Turing completeness. Theorem 2 shows that concurrency can be expressed, covering the widely recognized basic control patterns. Theorem 3 shows that scale can be expressed while keeping every level simple. Taken together: **any workflow that is finite, executable, decidable and finitely nested can be drawn as a behaviorally equivalent flowchart using ten symbols — Start, End, Simple Operation, Composite Operation, Branch, Merge, Start-from-External, End-to-External, flow and connector.** Section 7 adds that five of them form a minimal set for expressive power, and the other five keep the charts readable.

## References

- Böhm, C. & Jacopini, G. (1966). Flow diagrams, Turing machines and languages with only two formation rules. *Communications of the ACM*, 9(5).
- van der Aalst, W. M. P., ter Hofstede, A. H. M., Kiepuszewski, B. & Barros, A. P. (2003). Workflow Patterns. *Distributed and Parallel Databases*, 14(1).
- Minsky, M. (1967). *Computation: Finite and Infinite Machines*. Prentice-Hall.
- Dijkstra, E. W. (1968). Cooperating Sequential Processes. In *Programming Languages*, Academic Press.
