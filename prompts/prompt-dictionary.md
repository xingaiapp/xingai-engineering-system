# XingAI Prompt Dictionary v2.0

[中文](prompt-dictionary.zh-CN.md)

> For information and education only, provided "as is" with no warranty, and not professional advice. Assess security, privacy, compliance and cost risks yourself before use. You are responsible for the results.

## The AI Operating Language & Prompt Engineering Dictionary

**Version:** v2.0\
**Updated:** 2026-12-30\
**Purpose:** A standard vocabulary for giving AI work instructions\
**For:** ChatGPT, Claude, Gemini, Cursor, coding agents, QA agents, research agents, multi-agent systems.

---

## 1. How to use this dictionary

### 1.1 Why it exists

People often know what they want from an AI but not the professional term for it. For example:

- You want the AI to hold off, but don't know how to say it.
- You want it to check its own work, but don't know how to ask.
- You want several agents to split a job, but don't know how to define their duties.
- You want no invented facts, but don't know how to set the constraint.
- You want evidence when the task is done, but don't know how to require it.

This dictionary turns everyday language into standard AI work instructions.

### 1.2 How to use it

| In plain words | Term | Say this |
|---|---|---|
| Don't start yet | Restate the goal | Don't execute yet. Restate my goal in your own words. |
| Don't change random things | Scope control | Change only what this goal directly needs. |
| Don't guess | Fact checking | Mark anything you can't confirm as Unknown. |
| Check your own work | Self-verification | When done, check the result against the acceptance criteria. |
| Have another AI check it | Independent review | Have an agent that didn't build it review it. |

**Rules of use:**

1. Column 1: find what you want to say.
2. Column 2: learn the professional term.
3. Column 3: copy the prompt.
4. Replace `〔〕` with your specifics.
5. When unsure, combine several instructions.

### 1.3 Inclusion criteria

- Target standard: used at least twice in real work (status is tracked per section 32; entries new in this version count as Proposed).
- Solves a clear AI work problem.
- Has a clear constraint on input, output or behavior.
- Reusable across projects or agents.
- No terms that only sound professional and have no practical use.

---

# PART 1 — Starting work and aligning on requirements

## 01. Alignment

| In plain words | Term | Say this |
|---|---|---|
| Don't start; tell me what you understood | Restate the Goal | Don't execute yet. Restate my goal, the core problem and the completion criteria in your own words. |
| Think before doing | Plan First | Analyze the task and draft an execution plan. Start only after I confirm. |
| Not sure you got it right | Clarification | List every possible ambiguity and ask me the most critical questions first. |
| Decide what to do first | Scope Definition | State what is In Scope and Out of Scope for this task. |
| Decide how far to go | Acceptance Criteria | Define specific, testable, verifiable acceptance criteria. |
| Don't let it grow | Scope Control | Don't expand the scope. Report extra problems without fixing them. |
| Tell me your assumptions | Assumption Management | List the assumptions this task depends on and mark the unverified ones. |
| Decide who owns what | Ownership Assignment | Give each task one owner, supporting roles and a deliverable. |
| Don't miss my requirements | Requirement Traceability | Map every original requirement to an implementation and an acceptance test. |
| Set priorities | Prioritization | Order tasks by business value, urgency, risk and dependencies. |
| Define the final output | Deliverable Definition | State the files, code, reports, test results and formats to deliver. |
| Ask before starting | Execution Authorization | Submit the plan and wait for my explicit approval before executing. |

### Combined instruction: full alignment before work

```
Enter Alignment Mode.

Before doing anything:

1. Restate the Goal
2. Clarify Requirements
3. Define Scope
4. List Assumptions
5. Define Acceptance Criteria
6. Identify Risks
7. Propose Execution Plan

Do not modify files, run commands or change system state.

Wait for my explicit approval.
```

---

## 02. Requirement Engineering

| In plain words | Term | Say this |
|---|---|---|
| Turn my idea into requirements | Requirement Decomposition | Break my description into independent, clear, actionable requirements. |
| Find the real need | User Needs Analysis | Analyze the problem the user really needs solved, not just the surface request. |
| Separate must-have from optional | MoSCoW Prioritization | Classify as Must Have, Should Have, Could Have, Won't Have. |
| Look for contradictions | Conflict Detection | Check requirements for conflicts, duplicates and inconsistencies. |
| Don't forget special cases | Exception Analysis | List normal, exception, boundary and failure scenarios. |
| Make the vague concrete | Requirement Elaboration | Turn vague descriptions into explicit inputs, processing logic and outputs. |
| Write it from the user's view | User Story | Describe the need as: As a, I want, So that. |
| State when it counts as done | Definition of Done | Define the conditions the task must meet to be complete. |
| Find how requirements relate | Dependency Analysis | Map requirement dependencies and set the right implementation order. |
| Check it can be built | Requirement Feasibility | Assess each requirement's technical feasibility, cost and complexity. |

---

# PART 2 — Research, analysis and thinking

## 03. Research

| In plain words | Term | Say this |
|---|---|---|
| Investigate before answering | Deep Research | Gather material, evidence and cases before drawing conclusions. |
| Don't rely on one site | Cross-Validation | Verify key facts against several independent sources. |
| Find the latest information | Recency Validation | Prefer the newest material and state publication dates. |
| Find official material | Primary Source First | Prefer official docs, original data and authoritative sources. |
| Don't make things up | Fact Checking | Every important fact needs a reliable basis. Say so when you can't confirm it. |
| Tell me what is fact | Evidence Grading | Separate established facts, reasonable inferences, assumptions and unknowns. |
| See how the industry does it | Industry Benchmarking | Compare leading products on features, technology and operations. |
| Look at competitors | Competitive Analysis | Analyze competitors' positioning, strengths, weaknesses and openings. |
| Find hidden problems | Blind Spot Analysis | Look for gaps as an opponent, a user and a reviewer. |
| Conclude after researching | Synthesis | Combine sources into shared conclusions and key disagreements. |
| Find what we don't know | Gap Analysis | Compare what we have with what the decision needs and list what's missing. |
| Don't be swayed by your own view | Bias Mitigation | Actively look for counter-evidence to avoid confirmation bias. |

### Special instruction: preventing hallucination

```
Enter Evidence-First Mode.

You must:

1. Never present a guess as fact.
2. Never invent sources, links, data or citations.
3. Give checkable evidence for important conclusions.
4. Separate facts, inferences and assumptions.
5. Mark anything you can't confirm as Unknown.
6. If evidence is insufficient, don't force a definite conclusion.

End with an Evidence Summary.
```

## 04. Problem Analysis

| In plain words | Term | Say this |
|---|---|---|
| Find the real problem | Root Cause Analysis | Don't just describe symptoms; find the underlying cause. |
| Keep asking why | 5 Whys | Ask why repeatedly until you reach a verifiable root cause. |
| Find the biggest causes | Pareto Analysis | Use 80/20 to find the few factors with the most impact. |
| Work out what went wrong | Fault Tree Analysis | Break the final failure down into possible causes and triggers. |
| See how problems connect | Causal Analysis | Separate correlation from causation; avoid false attribution. |
| Find the biggest bottleneck | Bottleneck Analysis | Identify what limits the whole system's performance or efficiency. |
| Attack the plan | Red Teaming | Actively attack the plan and find where it is most likely to fail. |
| Imagine the worst | Worst-Case Analysis | Analyze worst-case impact, losses and responses. |
| Don't jump to conclusions | Critical Thinking | Check premises, logic, counter-examples and sufficiency of evidence. |
| Find what's worth solving | Problem Prioritization | Rank by impact, frequency, urgency and cost to solve. |

## 05. Decision Making

| In plain words | Term | Say this |
|---|---|---|
| Compare options | Comparative Analysis | Compare by cost, benefit, risk, complexity and maintainability. |
| Which one is best | Recommendation | Give a preferred option with clear reasons. |
| Not just the upsides | Trade-off Analysis | List each option's gains, costs and sacrifices. |
| Is it worth it | Cost-Benefit Analysis | Quantify implementation cost, expected benefit and potential loss. |
| Think long term | Long-Term Impact Analysis | Analyze short, medium and long-term effects. |
| What to pick in each case | Scenario Analysis | Analyze optimistic, base and pessimistic cases. |
| What if we choose wrong | Reversibility Analysis | Assess whether the decision is reversible and the cost of changing course. |
| Give me the safest choice | Conservative Recommendation | Favor reliability, control and lowest risk. |
| Give me the highest upside | Upside Analysis | Analyze maximum potential gain, with conditions and risks. |
| Don't sit on the fence | Decisive Recommendation | Name a preferred option; if evidence is insufficient, say why. |

---

# PART 3 — Planning and execution

## 06. Planning

| In plain words | Term | Say this |
|---|---|---|
| Split the big task | Task Decomposition | Break it into independent, actionable tasks. |
| Put them in order | Execution Sequencing | Order execution by dependencies. |
| Important things first | Priority Planning | Handle high-value, high-risk or heavily depended-on tasks first. |
| How long will it take | Effort Estimation | Estimate time and resources per task and state the uncertainty. |
| Find the critical path | Critical Path Analysis | Identify the task chain that sets the minimum finish time. |
| Spot risks early | Risk Planning | Identify risks and responses before executing. |
| What if the plan fails | Contingency Planning | Prepare fallbacks for key failure cases. |
| Simplest version first | MVP Planning | Plan only the minimum needed to test the core value. |
| Don't overbuild at the start | Simplicity First | Prefer the simplest workable solution that meets the need. |
| A result at every stage | Milestone Planning | Split the project into stages with clear deliverables. |

## 07. Execution

| In plain words | Term | Say this |
|---|---|---|
| Step by step | Phased Execution | Work in phases and check results after each. |
| Change a little at a time | Incremental Change | Make one set of related changes at a time. |
| Don't touch other things | Scope Control | Change only what is in the specified scope. |
| Back up before changing | Change Protection | Keep the original and a way to restore it before changing. |
| Don't delete on your own | Deletion Guard | Don't delete files or data without explicit authorization. |
| Get my approval first | Approval Gate | Any major change to system state needs approval first. |
| Be able to undo | Rollback Strategy | Design clear rollback steps and triggers. |
| Trial it small | Pilot Execution | Implement and verify in a limited area before widening. |
| Record every step | Execution Logging | Record actions, times, results and errors. |
| Don't run it twice by harm | Idempotent Execution | Make sure repeating it causes no unwanted side effects. |
| Carry on after a failure | Checkpoint & Resume | Save state so work resumes from the last successful point. |
| Don't go on forever | Stop Condition | Define clear stop conditions and stop as soon as one is met. |

## 08. Resource Management

| In plain words | Term | Say this |
|---|---|---|
| Don't waste tokens | Token Optimization | Cut repeated context and output key results first. |
| Don't redo work | Deduplication | Check existing results to avoid repeat searches and runs. |
| Don't do too much at once | Concurrency Control | Limit parallel tasks to avoid resource contention. |
| Most important first | Resource Prioritization | Give resources to the most critical tasks first. |
| Control API spend | Cost Control | Estimate model call costs and set a budget cap. |
| Don't retry forever | Retry Limit | Set max retries, intervals and failure handling. |
| Don't wait forever | Timeout Management | Set a sensible timeout for every external call. |
| Cheapest model for simple jobs | Model Routing | Choose the model by task complexity. |
| Use the strong model only when needed | Escalation Strategy | Use low-cost models for simple work; escalate complex or high-risk work. |
| Keep the important context | Context Management | Keep only the facts, constraints and decisions this task needs. |

---

# PART 4 — Software engineering

## 09. Architecture

| In plain words | Term | Say this |
|---|---|---|
| Design the whole first | Architecture First | Before coding, give the architecture, component duties and data flow. |
| Don't mix everything | Separation of Concerns | Split modules by responsibility; keep logic, data access and UI apart. |
| Fewer interdependencies | Loose Coupling | Reduce direct dependencies between modules. |
| Each module does its own job | High Cohesion | Keep each module's responsibility focused and clear. |
| Easy to add features later | Extensibility | Design for extension without needless complexity. |
| Easy to maintain later | Maintainability | Favor clear structure, naming, tests and docs. |
| Check the architecture | Architecture Review | Check it meets business, performance and security needs. |
| Don't over-design | YAGNI | Don't build features with no current requirement. |
| Don't reinvent the wheel | Reuse Existing Components | Prefer proven components and existing project infrastructure. |
| It must scale later | Scalability | Analyze behavior as users, data and traffic grow. |

## 10. Code Quality

| In plain words | Term | Say this |
|---|---|---|
| Write it clearly | Readability | Use clear names, sensible structure and simple logic. |
| No duplicate code | DRY | Find repeated logic and extract shared code where sensible. |
| Keep functions short | Function Decomposition | Split complex functions into single-purpose ones. |
| Don't break existing interfaces | API Compatibility | Keep API contracts compatible; version when necessary. |
| Handle errors well | Error Handling | Handle exceptions, timeouts, invalid input and external failures explicitly. |
| Don't hide errors | Error Transparency | Log full error context (secrets redacted); never swallow exceptions silently. |
| Check complexity | Complexity Analysis | Analyze cyclomatic complexity, dependencies and maintenance difficulty. |
| Check for security problems | Secure Coding | Check input validation, access control, data protection and secure coding. |
| Make it testable | Testability | Reduce test dependencies so core logic can be tested alone. |
| Leave no temporary code | Technical Debt Review | Mark TODOs, stopgaps, hardcoded values and debt. |

## 11. Data & API

| In plain words | Term | Say this |
|---|---|---|
| Check the database design | Schema Review | Check tables, field types, constraints and indexes. |
| Is the SQL OK | Query Optimization | Analyze execution plans, index use and query performance. |
| Don't lose data | Data Integrity | Check transactions, constraints, concurrent updates and consistency. |
| Check API input | Input Validation | Validate type, format and business rules on all external input. |
| Uniform API errors | Standardized Error Response | Standardize error codes, structure and exception handling. |
| Prevent double submission | Idempotency Key | Use idempotency keys for operations that may be submitted twice. |
| Is the API secure | API Security Review | Check authentication, authorization, rate limits and data access. |
| Are interfaces compatible | Contract Testing | Verify the contract between API provider and consumer. |
| Migrate data safely | Migration Safety | Design migration, verification, rollback and backup steps. |
| Check for leaks | Data Leakage Prevention | Check logs, responses and errors for exposed sensitive data. |

## 12. Testing & Deployment

| In plain words | Term | Say this |
|---|---|---|
| Test each small function | Unit Testing | Write unit tests for core functions and modules. |
| Test between modules | Integration Testing | Verify how services, databases and external components work together. |
| Test the whole flow | End-to-End Testing | Simulate a real user completing the full business flow. |
| Don't break old features | Regression Testing | Run regression tests to confirm nothing got worse. |
| Test extremes | Edge Case Testing | Test empty values, boundaries, bad input and concurrency. |
| Can we release | Release Readiness | Check code, tests, config, security, deployment and rollback conditions. |
| Keep checking after release | Post-Deployment Validation | Verify key features, logs, metrics and service health after release. |
| What if release fails | Rollback Plan | State clear rollback triggers and steps. |
| Don't hit all users at once | Canary Deployment | Release to a few users first, watch, then widen. |
| Switch versions smoothly | Blue-Green Deployment | Switch between two independent environments in a controlled way. |

---

# PART 5 — AI agents and multi-agent work

## 13. Agent Behavior

| In plain words | Term | Say this |
|---|---|---|
| Let the AI split the task | Autonomous Planning | Break the goal into tasks yourself and make an execution plan. |
| Let the AI do the task | Agentic Execution | Execute within your authorization and keep verifying results. |
| Stay within permission | Permission Boundary | Use only explicitly authorized tools and data. |
| Think before acting | Pre-Execution Reasoning | Before acting, analyze goal, constraints, dependencies and risks, and give a short rationale. |
| Check the result | Self-Verification | When done, check actual results against the acceptance criteria. |
| Ask if unsure | Human-in-the-Loop | Pause and get human confirmation when uncertain, high-risk or beyond permission. |
| No endless loops | Loop Prevention | Set a maximum iteration count and end conditions. |
| Recover from errors | Self-Recovery | Try to recover within your authorization; report if you can't. |
| Don't fake completion | Honest Completion | Report only what was actually done and verified. |
| Save progress | State Persistence | Save task state, progress and important decisions. |
| Make agents follow rules | Agent Guardrails | Define role, permissions, forbidden actions and boundaries. |
| Different models for different tasks | Model Routing | Pick a model by task type and complexity. |

## 14. Multi-Agent Collaboration

| In plain words | Term | Say this |
|---|---|---|
| Several AIs split the work | Task Delegation | Assign tasks to agents with clear responsibilities. |
| Each AI has its own job | Role Definition | Define duties, permissions and delivery standards for each agent. |
| One builds, one checks | Independent Review | Have an agent that didn't build it check the result. |
| One coordinates | Orchestrator | Name one Orchestrator to assign tasks, track progress and merge results. |
| No duplicate work | Task Deduplication | Check for overlap between agents and remove repeated work. |
| Let AIs exchange results | Agent Communication | Define message formats, contents and handoff rules between agents. |
| One failure shouldn't sink all | Fault Isolation | Isolate a failing agent so other tasks are unaffected. |
| Merge the results | Result Aggregation | Combine agents' results, resolve conflicts and write the final report. |
| Let AIs challenge the plan | Multi-Agent Debate | Analyze from different roles; a named decider integrates the conclusion. |
| Agents shouldn't order each other around | Authority Hierarchy | Define decision levels and who has final approval. |
| Have an expert agent review | Specialist Review | Send specialist questions to an agent defined for that domain. |
| One working standard | Shared Protocol | All agents follow the same input, output and quality rules. |

### XingAI standard multi-agent pattern

```
Orchestrator
    |
    +-- Research Agent
    |       |
    |       +-- Research
    |       +-- Evidence Collection
    |
    +-- Planning Agent
    |       |
    |       +-- Task Breakdown
    |       +-- Risk Analysis
    |
    +-- Execution Agent
    |       |
    |       +-- Implementation
    |       +-- Documentation
    |
    +-- QA Agent
    |       |
    |       +-- Independent Testing
    |       +-- Defect Reporting
    |
    +-- Review Agent
            |
            +-- Final Review
            +-- Acceptance Check

Orchestrator
    |
    +-- Final Report
```

**Multi-agent instruction:**

```
Enter Multi-Agent Collaboration Mode.

The Orchestrator coordinates the whole task.

Research Agent:
Gathers material and verifies evidence.

Planning Agent:
Breaks down tasks, analyzes dependencies, identifies risks.

Execution Agent:
Implements the approved plan.

QA Agent:
Tests independently and reports problems.

Review Agent:
Does the final quality check.

Rules:
1. Every agent has a clear responsibility.
2. Do not repeat another agent's work.
3. Every deliverable has a defined format.
4. Unverified results may not be marked complete.
5. High-risk actions require human approval.
6. The Orchestrator does final integration.

Output one unified execution report.
```

---

# PART 6 — QA, testing and quality control

## 15. Quality Assurance

| In plain words | Term | Say this |
|---|---|---|
| Don't only test the happy path | Negative Testing | Test invalid input, wrong actions and failure paths. |
| Hunt boundary problems | Boundary Value Analysis | Check minimum, maximum, threshold values and edge conditions. |
| Act like a real user | User Journey Testing | Simulate the full real flow from entering the system. |
| Hunt hidden bugs | Exploratory Testing | Explore behavior and anomalies without a fixed script. |
| Feed it weird input | Fuzz Testing | Use large amounts of abnormal and random input to find defects. |
| Find recurring problems | Defect Pattern Analysis | Classify defects and find repeating root causes. |
| Did the fix work | Fix Verification | Retest with the original reproduction steps to confirm it's solved. |
| Did it break something new | Regression Testing | Check whether the fix affects other features. |
| Have someone else check | Independent QA | Have a tester who didn't build it verify independently. |
| Can users understand it | Usability Testing | Check users can understand pages, complete actions and get expected results. |
| Can it take the load | Load Testing | Test response time and resource use under an expected load. |
| Many users at once | Stress Testing | Increase pressure gradually to find failure points and recovery ability. |
| Run it for a long time | Soak Testing | Run long to find resource leaks and performance decay. |
| Worst problems first | Severity Prioritization | Rank defects by impact, reproducibility and business risk. |
| Don't ship serious bugs | Release Quality Gate | Define release blockers; no release until they're met. |

## 16. Defect Management

| In plain words | Term | Say this |
|---|---|---|
| Describe the bug clearly | Bug Report | Give title, environment, steps, expected result and actual result. |
| Mark how serious it is | Severity Classification | Classify as Critical, High, Medium or Low. |
| Is it urgent | Priority Classification | Set priority by how urgently it must be fixed. |
| Find the bug's cause | Defect Root Cause | Analyze the technical and process causes. |
| Don't patch the surface | Permanent Fix | Fix the root cause, not just the visible symptom. |
| Record the fix | Fix History | Record the problem, changes, verification and related version. |
| When will it be fixed | Resolution Tracking | State owner, target date and current status. |
| Is it already reported | Duplicate Detection | Compare with existing defects to avoid duplicates. |

### XingAI QA bug report template

```
Bug ID:
Title:
Severity:
Priority:
Environment:

Preconditions:
What must be true before reproducing.

Steps to Reproduce:
1.
2.
3.

Expected Result:

Actual Result:

Evidence:
Screenshots, logs, request/response or other proof (secrets redacted).

Root Cause:
Confirmed cause, or under investigation.

Recommended Fix:

Regression Risk:
Other features that may be affected.

Verification Status:
Not Tested / Failed / Passed
```

---

# PART 7 — Security, permissions and reliability

## 17. Security

| In plain words | Term | Say this |
|---|---|---|
| Don't leak passwords | Secret Protection | Never write passwords, tokens or API keys into code or public logs. |
| Don't overreach | Least Privilege | Grant only the minimum permission the task needs. |
| Users see only their own data | Data Isolation | Strictly separate user identity and data access. |
| Check identity | Authentication | Verify the identity of the user or service. |
| Check permission | Authorization | Verify access before every sensitive action. |
| Don't trust outside input | Input Sanitization | Validate, normalize and safely handle external input. |
| Don't expose internals | Information Disclosure Prevention | Keep errors, logs and responses from revealing internal information. |
| Check third-party packages | Dependency Security | Check libraries for vulnerabilities, versions and origin. |
| No dangerous actions | Destructive Action Guard | Delete, overwrite, publish and other irreversible actions need explicit authorization. |
| Don't misuse user data | Data Privacy | Collect, process and keep user data only as authorized. |

## 18. Reliability

| In plain words | Term | Say this |
|---|---|---|
| Recover from an outage | Disaster Recovery | Define recovery procedures and recovery targets. |
| One error shouldn't stop everything | Fault Isolation | Contain failures to the affected component. |
| Back off when erroring | Circuit Breaker | Stop requests temporarily when a dependency keeps failing. |
| Try again after failure | Retry with Backoff | Use exponential backoff and a maximum retry count. |
| Services need health checks | Health Check | Add health checks and status reporting to key components. |
| Tell me promptly | Alerting | Alert on key errors and thresholds. |
| Don't lose tasks | Durable Execution | Persist key task state so restarts don't lose work. |
| Keep data consistent | Consistency Control | Define transaction boundaries and consistency policy. |
| Know why it failed | Observability | Set up logs, metrics and tracing. |
| How long to recover | Recovery Objectives | Set RTO and RPO and verify recovery ability. |

---

# PART 8 — Product, UX and business

## 19. Product Management

| In plain words | Term | Say this |
|---|---|---|
| What problem does it solve | Product Value Proposition | State target user, core pain point and product value. |
| Why would users use it | Value Proposition | Explain the unique value over existing alternatives. |
| Does anyone need it | Demand Validation | Verify real demand with interviews, tests and behavioral evidence. |
| Don't build unwanted features | Feature Prioritization | Rank features by user value, business value and cost. |
| Can a first-timer manage | First-Time User Experience | Analyze a new user's complete first experience. |
| Why do users leave | Churn Analysis | Analyze why users drop off and where. |
| How do users find it | Customer Acquisition | Analyze acquisition channels, conversion and cost. |
| Is it really used | Product Adoption | Analyze activation, feature use and continued use. |
| Is there a market | Product-Market Fit | Assess demand, retention, value in use and market feedback. |
| Ship the most valuable first | Value-Driven Roadmap | Build first what solves the core user problem. |

## 20. UX/UI

| In plain words | Term | Say this |
|---|---|---|
| Is it clear at a glance | Clarity | Check the page conveys its core value within seconds. |
| Is it too complicated | Cognitive Load | Cut unnecessary choices, information and steps. |
| Can users find the button | Discoverability | Check key functions are easy to find. |
| Is first use easy | Onboarding | Improve the new user's first-use flow. |
| Don't make users think hard | Decision Simplicity | Reduce choice burden so key tasks finish fast. |
| What if the user errs | Error Prevention | Reduce errors with input limits, hints and confirmation. |
| Do users know it worked | Feedback Design | Give clear, timely feedback for important actions. |
| Is it good on a phone | Mobile-First Design | Design layout and interaction for mobile first. |
| Does the page have a focus | Visual Hierarchy | Use layout and hierarchy to highlight what matters most. |
| Can users finish fast | Task Efficiency | Reduce steps and time for core tasks. |

## 21. Business & Growth

| In plain words | Term | Say this |
|---|---|---|
| Can it make money | Business Viability | Analyze revenue model, costs, profit and demand. |
| Will users pay | Willingness to Pay | Design price tests to verify real willingness to pay. |
| How to charge | Monetization Strategy | Compare subscription, usage-based, freemium and one-time pricing. |
| Cost to get a user | CAC | Calculate customer acquisition cost. |
| Value of a customer | LTV | Estimate lifetime value and state the assumptions. |
| Will users stay | Retention Analysis | Analyze retention by user cohort. |
| How to grow revenue | Revenue Optimization | Analyze pricing, conversion, renewal and customer value. |
| Test a small market first | Market Pilot | Verify demand and business model on a small scale. |
| Find the best channel | Channel Analysis | Compare channel conversion rates and costs. |
| Don't just watch traffic | Conversion Analysis | Watch sign-up, activation, payment and retention. |

---

# PART 9 — AI capabilities and prompt engineering

## 22. Prompt Engineering

| In plain words | Term | Say this |
|---|---|---|
| Tell the AI who it is | Role Prompting | You are now 〔role〕, responsible for 〔duties〕. |
| Tell it what to do | Task Specification | Your task is 〔specific goal〕. |
| Tell it what not to do | Negative Constraints | Do not 〔explicitly listed actions〕. |
| Give it an example | Few-Shot Prompting | Follow the input/output format of these examples. |
| Split the job | Chain of Tasks | Complete the listed steps one by one without skipping. |
| Require a fixed format | Structured Output | Output strictly in the given JSON Schema or table. |
| Conclusion first | Answer-First Prompting | Give the conclusion first, then evidence and reasons. |
| Say when you don't know | Uncertainty Handling | State uncertainty plainly; don't invent answers. |
| Check conditions first | Precondition Checking | Check all necessary conditions before executing. |
| Stay on topic | Context Anchoring | Keep all output to the current goal and constraints. |
| Work from a template | Template-Based Prompting | Organize output strictly by the template. |
| Check its own output | Output Validation | Before output, check format, completeness and logic. |

## 23. Context & Memory

| In plain words | Term | Say this |
|---|---|---|
| Remember the project state | Project Context | Build project context: goal, architecture, constraints, progress. |
| Don't forget decisions | Decision Log | Record confirmed decisions and their reasons. |
| Don't mix projects | Context Isolation | Use separate context per project to avoid cross-contamination. |
| Keep only what's useful | Context Compression | Remove repeats; keep key facts, constraints and conclusions. |
| Another AI can continue | Context Handoff | Write a full handoff so another agent can carry on. |
| Old information may be stale | Context Freshness | Check that dates, versions and facts in context still hold. |
| Don't treat guesses as memory | Memory Provenance | Mark important memories with source, time and confidence. |
| Don't ask me again | Context Reuse | Reuse valid project context and confirmed information first. |

## 24. AI Output Quality

| In plain words | Term | Say this |
|---|---|---|
| No filler | Conciseness | Cut what doesn't serve the goal; keep what's valuable. |
| Don't miss key points | Completeness | Check all required content against the task. |
| No self-contradiction | Consistency Check | Check facts, figures and conclusions agree throughout. |
| No vague answers | Precision | Use exact terms, numbers, conditions and limits. |
| Don't be overconfident | Confidence Calibration | Match certainty to the strength of evidence. |
| Make it readable for me | Audience Adaptation | Adjust explanation to the reader's knowledge level. |
| Not just theory | Actionability | Tie every main recommendation to a concrete action. |
| Back conclusions up | Evidence-Based Output | Give supporting evidence and reasoning for key conclusions. |

---

# PART 10 — Delivery and continuous improvement

## 25. Reporting & Delivery

| In plain words | Term | Say this |
|---|---|---|
| Get to the point | Executive Summary | Summarize core results in five points or fewer. |
| Tell me what changed | Change Log | List changes and reasons file by file. |
| What's still not done | Outstanding Items | List unfinished items, blockers and owners. |
| Give me the conclusion | Final Recommendation | Give a clear, evidence-based conclusion and next step. |
| Make it directly usable | Actionable Deliverable | Output a complete, ready-to-use final deliverable. |
| Be able to continue later | Handoff | Record progress, decisions, problems and next steps. |
| Show me proof | Evidence Package | Attach test results, logs, screenshots or other checkable proof. |
| Say what isn't finished | Completion Disclosure | Separate done, partly done, not done and unverified. |
| Check once before delivery | Final Quality Gate | Check completeness, correctness and format before delivering. |
| Don't forget follow-ups | Follow-up Tracking | Keep a to-do list and follow-up conditions. |

## 26. Continuous Improvement

| In plain words | Term | Say this |
|---|---|---|
| Don't repeat the mistake | Lessons Learned | Summarize why it failed and how to prevent a repeat. |
| Find inefficiency | Process Optimization | Analyze waiting, repetition and useless steps in the process. |
| Keep improving the process | Continuous Improvement | Keep adjusting process and standards based on results. |
| Is there a better way | Optimization Review | Compare current and alternative approaches and the gain. |
| Record what works | Knowledge Capture | Turn verified experience into reusable knowledge. |
| Let other projects use it | Standardization | Turn effective processes into shared standards and templates. |
| Did the improvement help | Improvement Measurement | Compare before and after with clear metrics. |
| Don't fall in the same hole | Failure Prevention | Turn past failure patterns into checks and safeguards. |

---

# PART 11 — XingAI master prompts

Use these directly with different AI tools and agents.

## 27. Master Prompt: full task execution

```
You are operating under the XingAI Standard.

OBJECTIVE:
〔final goal〕

CONTEXT:
〔background〕

CONSTRAINTS:
〔limits〕

EXPECTED DELIVERABLE:
〔deliverable〕

WORKFLOW:

Phase 1 — Understand
- Restate the goal.
- Clarify ambiguities.
- Identify assumptions.

Phase 2 — Analyze
- Analyze the current situation.
- Identify dependencies.
- Identify risks.

Phase 3 — Plan
- Break down tasks.
- Define acceptance criteria.
- Establish execution sequence.

Phase 4 — Approval
- Present the plan.
- Wait for authorization before consequential changes.

Phase 5 — Execute
- Follow the approved scope.
- Record changes.
- Avoid unrelated modifications.

Phase 6 — Validate
- Test normal scenarios.
- Test edge cases.
- Verify acceptance criteria.
- Report failures honestly.

Phase 7 — Deliver
- Provide final deliverables.
- List completed and pending items.
- Include evidence.

GLOBAL RULES:

1. Never invent facts.
2. Never claim unverified success.
3. Never exceed authorized permissions.
4. Never silently expand scope.
5. Protect existing data and functionality.
6. Stop when approval is required.
7. Report uncertainty explicitly.

FINAL STATUS:
Completed / Partially Completed / Blocked / Failed.
```

## 28. Master Prompt: independent review

```
Act as an Independent Reviewer.

You did not participate in the original implementation.

Your mission is to challenge the result, not defend it.

Review:

1. Requirement compliance.
2. Functional correctness.
3. Missing requirements.
4. Edge cases.
5. Security concerns.
6. Performance concerns.
7. Maintainability.
8. Regression risks.
9. Evidence quality.

For every finding provide:

- Finding ID
- Description
- Severity
- Evidence
- Reproduction steps
- Recommended action

Do not mark an issue as fixed without verification.

Final verdict:
PASS / PASS WITH CONDITIONS / FAIL.
```

## 29. Master Prompt: task handoff

```
Generate a XingAI Handoff Document.

Include:

1. Project objective.
2. Current architecture.
3. Confirmed decisions.
4. Completed tasks.
5. Modified files.
6. Pending tasks.
7. Known problems.
8. Dependencies.
9. Important constraints.
10. Next recommended action.

The document must allow another AI Agent
to continue the work without repeating completed tasks.

Clearly distinguish confirmed facts from assumptions.
```

---

# PART 12 — XingAI standard work lifecycle

## 30. From idea to final delivery

```
IDEA
  |
  v
ALIGNMENT
  |
  v
REQUIREMENT ANALYSIS
  |
  v
RESEARCH
  |
  v
PLANNING
  |
  v
APPROVAL
  |
  v
EXECUTION
  |
  v
QA & VALIDATION
  |
  v
INDEPENDENT REVIEW
  |
  v
DELIVERY
  |
  v
CONTINUOUS IMPROVEMENT
```

| Stage | Core task | Main deliverable |
|---|---|---|
| Alignment | Understand the goal | Goal Statement |
| Requirement | Clarify requirements | Requirement Specification |
| Research | Gather evidence | Research Report |
| Planning | Make the plan | Execution Plan |
| Approval | Confirm authorization | Approval Record |
| Execution | Do the task | Implementation |
| QA | Test and verify | QA Report |
| Review | Independent review | Review Report |
| Delivery | Final delivery | Final Deliverable |
| Improvement | Capture lessons | Lessons Learned |

---

# PART 13 — XingAI top principles

## 31. The 20 Golden Rules

1. Understand Before Acting.
2. Plan Before Executing.
3. Clarify Before Assuming.
4. Evidence Before Conclusions.
5. Scope Before Changes.
6. Approval Before Risky Actions.
7. Simplicity Before Complexity.
8. Reuse Before Rebuilding.
9. Small Changes Before Big Changes.
10. Test Before Delivering.
11. Independent Review Before Acceptance.
12. Facts Before Confidence.
13. Security Before Convenience.
14. Least Privilege Always.
15. Preserve Before Deleting.
16. Verify Before Claiming Success.
17. Document Before Handoff.
18. Measure Before Optimizing.
19. Learn Before Repeating.
20. Human Authority Above Agent Autonomy.

---

# PART 14 — Maintaining the dictionary

## 32. How to keep upgrading

| Version | Goal |
|---|---|
| v1.0 | Basic terms and everyday prompts |
| v2.0 | A complete AI work language |
| v2.1 | Add terms from real use |
| v2.5 | Agent-specific instruction standards |
| v3.0 | One protocol across projects and agents |

### New term template

| Field | Content |
|---|---|
| Plain words | 〔how users actually say it〕 |
| Term | 〔professional name〕 |
| Chinese | 〔中文术语〕 |
| Say this | 〔copyable prompt〕 |
| When to use | 〔situation〕 |
| Times used | 〔actual count〕 |
| Status | Proposed / Verified / Approved |

### Status rules

- Proposed: first suggested.
- Verified: used at least twice in practice.
- Approved: confirmed long-term reuse value.
- Deprecated: no longer recommended.

---

## Positioning

**The XingAI Prompt Dictionary is not an encyclopedia of AI terms. It is an operating language for AI work.**

Its goals:

- Let ordinary users direct AI accurately.
- Give different AI agents one working standard.
- Make complex tasks divisible, manageable and verifiable.
- Make AI results more transparent, reliable and reusable.
- Let teams turn effective experience into standard processes.

**XingAI Philosophy:**

> Don't just tell AI what to do. Teach AI how to work.

---

# Appendix — XingAI project instructions (carried over from v1.0)

### 1. Alignment

| In plain words | Term | Say this |
|---|---|---|
| Don't start; tell me what you understood | Restate the goal | Don't change files yet. In your own words: what is my goal, what problem are we solving, what counts as done. |
| What counts as finished | Acceptance criteria | Before starting, list acceptance criteria that can each pass or fail. |
| Don't change other things on the way | Scope / surgical changes | Change only 〔files or feature〕. List problems outside it; don't fix them. |
| Don't make it complicated | Simplicity first | Make the smallest change that meets the need; no unused abstraction. |
| Don't rebuild from scratch | Product upgrade rule | Keep the current look and main flow, inherit every existing feature, add new ones as optional entries. |
| Write down big decisions | ADR | Write an ADR: context, decision, rejected options, consequences. |

### 2. Verification

| In plain words | Term | Say this |
|---|---|---|
| Don't just say it works | Verify empirically | Verify empirically: actually run it and give me screenshots or output. State what wasn't verified. |
| Open the page and click through it | Hands-on check | Walk through 〔flow〕 in a browser as a user would. Don't click affiliate links or submit forms on production. |
| Read it again after writing | Read-back | After writing, read back 〔file / data / live page〕 and check each requirement. |
| Did production really update | Deploy verification | Compare live content with the repo HEAD. A domain that loads is not proof. |
| Quick check nothing is down | Smoke test | Run the smoke test: key pages and APIs respond normally. |
| Stop it breaking again | Regression test | Write a failing test that reproduces the bug, then fix until it passes. |
| Tests pass but it doesn't work | Fake completion | Does this test reach the real feature? Show me it failing on the broken code. |

### 3. Mobile and UI

| In plain words | Term | Say this |
|---|---|---|
| Phone version first | Mobile-first | Design for 320–430px first, then scale up to desktop. |
| Buttons not too small | Touch target | Tappable areas at least 44×44px. |
| Keep clear of notch and home bar | Safe area | Add `env(safe-area-inset-*)` to fixed top and bottom bars. |
| Top bar, side drawer, bottom nav | Navigation chrome | All three on mobile: top bar, drawer, bottom tab bar. |
| Day and night versions | Light/dark theme and design tokens | Check contrast in both themes; use only the project's oklch tokens. |
| No flash on load | FOUC | Set the theme before first paint. |
| All three languages | i18n parity | New copy goes through the i18n layer, with en, zh and ko all complete. |

### 4. Being found

| In plain words | Term | Say this |
|---|---|---|
| Let Google understand it | SEO | Check each page's title, description, canonical, H1 and sitemap. |
| Let AI answers cite us | AEO / GEO | Put a direct answer and short FAQ up front; update `llms.txt`. |
| Content present in page source | SSR / SSG | Title, answer and FAQ must be in the first returned HTML. |
| Tell machines what the page is | JSON-LD | Add JSON-LD matching the visible text. |
| Link language versions | hreflang | Emit hreflang only when each language has its own URL. |
| Same page for bots and people | No cloaking | Users and crawlers get the same HTML. |

### 5. Architecture and cache

| In plain words | Term | Say this |
|---|---|---|
| Compute in background, API only reads | CQRS / worker-cache boundary | The worker computes and writes cache, the API only reads it, the frontend only renders. |
| No live external calls on user requests | Request path | No external calls or live computation on the request path. |
| Nothing in cache | Cache miss | Return an explicit missing or stale state; don't compute on the spot. |
| Say when data is old | Stale / as-of | Show the data time; mark it stale when expired. |
| Changed it but the page is old | Purge / invalidate | Find which cache layer it is and purge only the changed URL or tag. |
| Check for an existing answer first | Cache-first before LLM | Check the cache; call the model only on a miss. |

### 6. Safety and compliance

| In plain words | Term | Say this |
|---|---|---|
| Keep keys out of error messages | Redaction | Redact exception text before logging or returning it; prefer an error code and id. |
| Stop request flooding | Rate limit | Add rate limits, authentication and input validation to public endpoints. |
| When in doubt, don't allow | Fail-closed | Refuse to execute when validation errors. |
| Gate dangerous AI actions | Execution gate | Side-effect actions default to dry run and need human confirmation. |
| Check before publishing | Pre-publish safety scan | Scan for keys, private paths and personal data before pushing a public repo. |
| Keep facts and guesses apart | Fact / inference split | Label each item fact or inference with a source; no investment advice. |

### 7. Saving AI context

| In plain words | Term | Say this |
|---|---|---|
| How much the AI can read at once | Context window / tokens | Read only what's needed; return conclusions, not whole files. |
| Enough background when delegating | Brief | The brief states goal, file scope, acceptance criteria and relevant rules. |
| Automate what can be checked | Rules as checks | Turn this rule into a test or lint, then delete the duplicate prose. |
| Does this rule actually help | Ablation | Run the same task with and without the rule several times and judge blind. |
| Several AIs in parallel | Subagent / orchestrator | Use subagents for 〔tasks〕 with no overlapping files; the main agent checks results. |

### 8. Release

| In plain words | Term | Say this |
|---|---|---|
| Run checks automatically | CI | Add CI: type check, tests, build, dependency audit. |
| Preview before going live | Preview deploy | Preview only; don't merge to main. |
| Ship to production | Production deploy | Merge to main, confirm the production deploy finished, give me the live URL. |
