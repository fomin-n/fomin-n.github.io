---
title: "Short notes: Yandex AI Analytics Week"
description: Course notes on framing analytical questions, organizing verified knowledge, choosing context for LLM calls, and evaluating analytical agents.
date: 2026-12-10
tags: [analytics, ai, agents]
---

*Block quotes are translated from my original course notes.*

## From question to decision

> The value of analytics lies in the decisions it informs.

Define who will act, what could change and how large an effect would justify the action. Specify the population, period, metric and comparison.

| Step                          | Question to answer                                                                |
| ----------------------------- | --------------------------------------------------------------------------------- |
| Form hypotheses               | Which explanations could account for the change?                                  |
| Test explanations             | Where would each explanation show up, and what comparison would distinguish them? |
| Establish facts               | What changed, by how much, and with what uncertainty?                             |
| Interpret the evidence        | What do the size of the effect and the cost of acting mean for the business?      |
| Choose and validate an action | What should change, and which outcome will show whether it worked?                |

### Choose a method

| Analytical question | Methods to consider |
|---|---|
| What changed, and where? | Metric decomposition, segment and cohort analysis |
| What might explain the change? | Correlation and regression to explore explanations. A causal claim needs a design that rules out alternatives. |
| What is likely to happen next? | Time-series models, regression, scenario analysis |
| What effect would an action have? | Randomized experiments, quasi-experiments, matching |
| For whom does the effect differ? | Segment analysis, uplift models, causal trees |
| Which action is worth taking? | Optimization or simulation to compare options. Incremental economics, payback and sensitivity analysis to assess value. |

### What changes when an analyst works with AI?

| Stage | Traditional workflow | With an analytical agent |
|---|---|---|
| Define the task | Clarify the request | Specify the decision and success criteria |
| Choose the method | Find relevant knowledge and select a comparison | Give the agent the context, comparison and assumptions |
| Calculate | Write queries, run calculations and make charts | Delegate exploration, calculation and presentation |
| Validate | Check the data and conclusions | Check the method, numbers, alternative explanations and limits |
| Decide | Interpret the result with the product team | The analyst and manager review the evidence and own the decision |

## Build reusable knowledge

> First, define the task the analytical agent will handle. Then build the knowledge base around that task.

Collect incoming material in `knowledge_store/`. Move a definition, procedure or answer into `verified_knowledge/` once it has been checked.

```text
knowledge_base/
├── README.md
├── knowledge_store/
└── verified_knowledge/
    ├── 01_glossary/
    ├── 02_business/
    ├── 03_metrics/
    ├── 04_data/
    ├── 05_queries/
    ├── 06_cases/
    └── 07_operational/
```

| Where to look | What to keep there |
|---|---|
| Glossary and business | Terms, synonyms, product processes and business exceptions |
| Metrics and data | Formulas, units and effective dates for metrics. Row grain, keys, valid joins and lineage for tables. |
| Queries and cases | Recurring questions paired with validated SQL, plus solved cases with a data snapshot, verified answer and required checks |
| Operations | Runbooks, owners and checks to perform. Link to monitoring for current load status and freshness. |

<img src="/images/yandex-ai-analytics-week/knowledge-organization.webp" width="640" loading="lazy" alt="Documents and cards store individual rules. Hierarchies group them by topic, and graphs connect related rules." />

- **Retrieve the right rule.** Use a card to look up the definition in force during the period being analyzed. Link it to the document explaining the rule and its exceptions. A hierarchy helps readers browse by topic. Typed links show which tables and reports depend on a metric.
- **Maintain and test it.** Record the owner, governing document, version and effective dates. When a rule changes, update dependent cards, summaries and index entries. Rerun a reference question and check both the version the agent received and the calculation it produced.

## Select context for each model call

> Context shapes the range of solutions.

| Component | Usually in context | Load when needed |
|---|---|---|
| Instructions | Base prompt and applicable project rules | Rules specific to the task or file |
| Skills | Names and short descriptions | Procedure, examples and supporting files |
| Tools | Names, descriptions and argument schemas | Results from calls and newly discovered schemas |
| Conversation | Request and retained history or summary | Relevant memories and updated task state |
| Documents | Excerpts retained from earlier steps | Passages matching the task and definition version |

<img src="/images/yandex-ai-analytics-week/shared-semantic-layer.webp" width="660" loading="lazy" alt="A shared semantic layer supplies the same metric formulas and calculation rules to BI tools, SQL queries and LLM agents." />

*BI, SQL queries and agents use the same metric definitions.*

Check freshness and completeness in the data platform. Run calculations there and return the value, units, period, evidence and check result.

## Evaluate the agent

<img src="/images/yandex-ai-analytics-week/agent-runtime-steps.webp" width="680" loading="lazy" alt="The runtime assembles context, calls the model, checks and executes a tool call, records the result and decides how to proceed." />

*After a tool call, the runtime records the result before deciding what to do next.*

The runtime checks permissions, executes tool calls and returns results or errors. Set step and spending limits. Use reference questions with verified answers to locate failures.

| Check | What to inspect |
|---|---|
| Did the evidence reach the model? | The excerpts actually sent, the applicable version and any exceptions |
| Did the model use it correctly? | The executed calculation, evidence for each claim and whether the agent recognized missing information |
| Was the answer worth the cost? | Quality across reference tasks, total tokens, tool calls and latency |

> Always reread what the LLM writes. Only send people something you would want to receive and read yourself.

## Sources

- [Lecture 1 · Introduction to AI Analytics](https://www.youtube.com/live/40m-D_oYEis)
- [Lecture 2 · From Data Platform to LLM Context: Structuring Context for Analytical Tasks](https://www.youtube.com/live/Cc4VO1pTJ_4)
- [Lecture 3 · Experiments and LLMs](https://www.youtube.com/live/xFEzZ4PDNao)
- [Workshop 3 · Experiments and LLMs](https://www.youtube.com/live/ERCWN-jKmhE)
- [Lecture 4 · Modeling and ML](https://www.youtube.com/live/2GzuntpnQOc)
- [Lecture 5 · Agentic Systems](https://www.youtube.com/live/etcQ4WnvlNY)
- [Workshop 5 · Agentic Systems](https://www.youtube.com/live/kPRtRdQxfv4)
