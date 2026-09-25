# opensre: public problem and user-feedback corpus

**Researched:** 2026-09-25. **Project:** [ckryptickunal/opensre](https://github.com/ckryptickunal/opensre). **Scope:** Audit, trust, on-call noise and human control.

**Reading note:** These are third-party discussions in the problem space, **not feedback from users of this repo**. User posts are experiences or questions, not proof of prevalence. Relevance statements are hypotheses to test, not features claimed to exist. Each record uses stable fields for agents: date, audience, type, evidence, source, and project relevance.

## What emerges

- **Problem cluster:** Evidence gathering is costly, but unreviewed actions and hallucinated causes can make on-call worse.
- Maintain source-level provenance and distinguish user-reported failure from speculation, feature request, promotional claim or counterpoint.

## Source records

### OPENSRE-01
- date: 2026-02-02
- audience: DevOps practitioners deploying agents
- type: discussion
- evidence: The poster says fragmented logs make it hard to reconstruct "exactly what the AI did, why it did it, and what changed" after an incident.
- source: https://www.reddit.com/r/devops/comments/1qtmzt3/how_do_you_audit_what_an_ai_agent_actually_did/
- opensre relevance: Record action evidence and state changes in an inspectable incident trail.

### OPENSRE-02
- date: 2025-07-20
- audience: DevOps commenters assessing AI SRE tools
- type: discussion
- evidence: A high-voted commenter says AI output in production must be reviewed by a human; this is an opinion, not a benchmark.
- source: https://www.reddit.com/r/devops/comments/1m4egqq/a_growing_wave_of_ai_sre_tools_are_they/
- opensre relevance: Make read-only investigation and human approval distinct from remediation privileges.

### OPENSRE-03
- date: 2026-06-04
- audience: On-call tool builder and practitioner comment
- type: discussion
- evidence: The builder identifies slow correlation of alerts, logs and code changes; a commenter says an AI that creates more 3 a.m. noise would be disabled quickly.
- source: https://www.reddit.com/r/devops/comments/1twv0fn/thinking_about_building_an_ai_oncall/
- opensre relevance: Measure investigation time and alert-noise impact separately; let users set notification thresholds.

### OPENSRE-04
- date: Date unverified
- audience: HN commenter using LLM log analysis
- type: firsthand comment
- evidence: A commenter says LLMs analyzing logs hallucinated root causes; the discussion asks whether an AI SRE actually works.
- source: https://news.ycombinator.com/item?id=47182125
- opensre relevance: Tie each proposed root cause to logs and changes and label uncertainty. Exact posting date was not verified.

### OPENSRE-05
- date: 2025-10-07
- audience: DevOps practitioner
- type: skeptical opinion
- evidence: The poster argues simple alert/metric correlation is already automated, whereas business-logic bugs remain hard for AI SRE tools to diagnose.
- source: https://www.reddit.com/r/devops/comments/1o089mj/thoughts_on_aisre_tools_in_the_market/
- opensre relevance: Benchmark against existing automation and distinguish incident classes.

### OPENSRE-06
- date: 2026-03-31
- audience: NOC/SOC investigator building a tool
- type: firsthand need / interested builder
- evidence: The author describes jumping among Jira, PagerDuty, Opsgenie and GitHub during investigations; they built a correlator.
- source: https://www.reddit.com/r/devops/comments/1s92u2x/am_i_overengineering_incident_management_built_a/
- opensre relevance: Bring alert, change and ticket evidence into one trail; author has a product interest.

### OPENSRE-07
- date: 2025-11-13
- audience: DevOps commenter
- type: skeptical opinion
- evidence: A highly discussed satirical post calls autonomous AI SRE an overpriced black box and mocks granting production access.
- source: https://www.reddit.com/r/devops/comments/1ow1653/ai_sre_platforms_because_what_devops_really/
- opensre relevance: Make permissions, inspectability and cost transparent; satire is sentiment, not a measured finding.

### OPENSRE-08
- date: 2026-02-03
- audience: Incident-tool builder
- type: reported analysis
- evidence: The author claims a review of 100+ incident calls found context switching/gathering consumed time; method is not verified in the post.
- source: https://www.reddit.com/r/devops/comments/1quwlf2/we_analyzed_100_incident_calls_the_real_problem/
- opensre relevance: Measure evidence-gathering time separately from actual diagnosis; do not repeat 100+ as independently validated.

### OPENSRE-09
- date: 2026-02-02
- audience: DevOps practitioner comment
- type: safety concern
- evidence: In an agent-audit thread, a commenter objects to letting AI write directly to a production database.
- source: https://www.reddit.com/r/devops/comments/1qtmzt3/how_do_you_audit_what_an_ai_agent_actually_did/
- opensre relevance: Use read-only defaults and explicit authority boundaries for actions.

## Candidate checks (not an instruction to implement)

- Reproduce the cited problem with a small example before treating it as a priority.
- Compare a baseline workflow against the proposed improvement; keep failure states and confidence visible.
- Ask actual users of this repository before claiming product-market fit.

## Method and limits

Searched relevant public discussions and opened each linked page. The selected posts are independent problem-space signals; samples are small and selection-biased. Some are questions, feature requests, or interested commentary rather than reproducible bug reports. This is a dated snapshot, not an exhaustive or live feed. No private repository sources were used.
