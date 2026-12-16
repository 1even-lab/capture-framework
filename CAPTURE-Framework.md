# Agentic Analytics

## The CAPTURE Framework

### A Practical Framework for Implementing Agentic Analytics

**English** · [Русский](CAPTURE-Framework.ru.md) · Version 1.1 · [1even.lab](https://github.com/1even-lab)

---

## Introduction

Analytics does not exist to produce reports, dashboards or SQL queries.
Its product is a better management decision. LLMs and AI agents change
how that product is made. Given governed access to corporate data,
business semantics and analytical methods, an agent can run a multi-step
investigation: understand the question, plan, query the data, test
hypotheses, change direction and reach a conclusion backed by evidence.
We call this **Agentic Analytics**.

The CAPTURE Framework describes how to implement it, from connecting the
first analyst to corporate data to a governed analytical capability that
decision-makers use directly. Do not start with months of designing a new
AI platform. Connect a small group of specialists, solve real problems,
learn from the failures, formalize what you learn, then scale what
works.

> **Connect. Play. Scale.**

---

# 1. Why Analytics Is Changing

## 1.1. The Product of Analytics Is a Management Decision

Analytics is usually measured by its output: dashboards delivered,
studies completed, requests closed, BI adoption, SLA performance,
infrastructure cost. These numbers describe production, not value.

Analytics creates value when it helps a person make a better-informed
decision. Two dimensions matter: **Decision Velocity**, how quickly the
organization moves from a signal or question to action, and **Decision
Quality**, how well-founded the decision is. The fewer barriers between a
question and a good investigation, the more analysis fits into the time
in which the decision is made.

## 1.2. The Constraint Is the Cost of Applying Knowledge, Not a Lack of It

Traditional analytics can preserve knowledge. Mature organizations have
data governance, catalogs, documentation, Confluence, dbt, metric
definitions, data contracts and knowledge-transfer processes.

The constraint is applying that knowledge to a new question. That takes
a specialist who can connect business context, the technical structure
of the data and a suitable method. So analytical expertise scales mainly
through people: hiring, training, specialization and how their work is
organized. Dashboards, standard reporting and automation absorb part of
the demand, but new and ambiguous questions still go through a human
cycle: formulate the task, transfer context, wait for the investigation,
clarify, validate the result.

As companies grow, analytics often swings between centralization and
decentralization. A central team concentrates expertise, standardizes
technology and controls quality; as demand grows it turns into a shared
backlog and slows down. Analysts are then moved into Product, Marketing,
Finance, Risk or Operations. Over time tools and practices fragment,
definitions diverge, and the organization needs standardization again.

These swings are not necessarily management failures. They reflect a real tension
between speed, specialization and standardization. Each transition still
costs something: management overhead, coordination, onboarding, changed
responsibilities, moved people and sometimes lost tacit expertise.

Agentic Analytics does not replace data governance or make the
organization independent of people. It changes how accumulated knowledge
is applied. Users need to know less about the physical database, SQL or
how a calculation is implemented, and can work in the language of the
business.

## 1.3. Access to Analytical Expertise Becomes Programmable

Natural language used to be an interface to another person: the
business asked an analyst, and the analyst translated the question into
data and methods. Now it is also an interface to the expertise itself.

Models write SQL and Python, apply statistical methods, build
visualizations, decompose problems, propose hypotheses and interpret
results. Agents add the ability to act: open sources, run queries and
code, read intermediate output and continue.

Text-to-SQL turns a sentence into a query. Agentic Analytics runs the
investigation that a business question needs. The unit of work is the
**analytical task**.

## 1.4. Analysts Are Augmented First

The transition does not start by replacing the analytics function or by
giving the whole business direct access. It starts inside the analytics
team.

Each analyst gets an agent that speeds up SQL, data exploration,
decomposition, modelling, visualization and routine technical work.
Tasks that took hours or days can often be done in minutes or hours.

The bigger change is in the analyst's role. As the agent takes on
execution, analysts spend more time on what makes the capability
reliable: checking conclusions, refining business semantics, formalizing
methods, finding edge cases and turning their expertise into reusable
knowledge.

The analyst stops being the "human runtime" that every request has to
pass through, and becomes one of the engineers and stewards of a shared
analytical capability.

## 1.5. The Democratization of Analytical Expertise

Once analysts have taught the system to understand corporate data and
business context reliably enough, business users can use it directly.
This is the **democratization of analytical expertise**.

Executives do not have to become data scientists. They need to know
less about the data model, SQL or statistical methods. What they need is
to understand the business, ask good questions, judge conclusions
critically and decide.

Expertise that a person had to deliver every time is increasingly
embedded in the system. A new question no longer has to start another
human cycle of similar cost: formalized semantics, skills and methods are
reused by different users and agents.

It also changes which questions get asked. When every analysis costs a
request and a wait, decision-makers filter their own curiosity, and many
hypotheses never become a task. When the capability is in their working
interface, those questions can be explored on the spot.

---

# 2. What Is Agentic Analytics?

**Agentic Analytics is an approach in which AI agents use governed
access to corporate data, business context and analytical methods to
perform multi-step analytical work in response to a business question.**

The user gives a business question, not a technical specification. For
example:

> Why did revenue fall last week although the number of active customers
> grew?

To answer it, an agent may decide which metrics to decompose, pick the
sources and periods, run several queries, compare segments, test
alternative explanations, find a shift in customer mix, build a chart and
write up a conclusion backed by the evidence.

A typical cycle:

**Business Question → Understand → Plan → Query & Analyse → Test →
Iterate → Explain**

It is agentic not because it is autonomous but because the agent performs
a sequence of connected actions: it reads intermediate results and
adjusts the next step.

The human stays in the loop. Depending on the system's maturity, the
human asks the question, validates the result, decides which actions are
allowed and makes the decision.

> **Agentic Analytics is not Text-to-SQL. It is the delegation of
> analytical work to an AI agent.**

---

# 3. The Agentic Analytics Architecture

To the user, mature Agentic Analytics looks simple: open a familiar AI
interface, ask a question, get an investigation. Underneath are several
layers.

## 3.1. Corporate Data & Access

The base is the company's actual data: databases, warehouses, data
marts, BI systems and other sources.

Agentic Analytics does not automatically fix poor data and does not remove the need
for sound data architecture. But the first implementation does not need
a perfect platform. It can start with the data that exists; real work
will show where it is weak.

Agent access to data must be governed and technically controlled.

## 3.2. Business Semantics

The physical schema is not enough. The agent needs to know what the data
means to the business: metric definitions, business logic, authoritative
(golden) sources, relationships between entities, filtering rules and
domain conventions.

A business user thinks in the logical model of the business, not the
physical storage model. The semantic layer connects the two.

## 3.3. Analytics Harness

Above business semantics sits the **Analytics Harness**: a governed
environment for analytical knowledge and methods. It may include:

-   analytical skills;
-   research workflows;
-   SQL recipes;
-   domain instructions;
-   routing rules;
-   metric definitions;
-   reusable code;
-   tests and evaluations;
-   instructions for specific sources and classes of tasks.

Semantics says **what the data means**. The Harness also says **how to
use the data for a given kind of analytical problem**.

As it matures, the Harness becomes a version-controlled engineering
asset: changes live in Git and are reviewed, tested and deployed to the
agent environments the organization uses.

## 3.4. Native AI Interface

Users do not necessarily need a separate analytics application. The
capability can be exposed where employees already work with AI: Claude,
Codex, Cursor, an enterprise AI interface or, where it fits, a Slack bot.

> **Bring the analytical capability into the user's working environment
> instead of building another analytics interface by default.**

For many users, native AI interfaces are also simpler and cheaper. They give access to leading
models through per-user enterprise or professional subscriptions, instead
of routing every interaction through metered API usage and maintaining a
custom platform. This depends on provider terms, usage patterns,
governance requirements and integrations, so evaluate it before
committing to an API-heavy custom architecture. A custom API-based layer
is justified when the organization needs what native interfaces cannot
provide: specialized workflows, central orchestration, custom UX,
automation or specific integrations.

## 3.5. Security & Governance

Security & Governance wraps every layer: identity, authentication,
permissions, data protection, auditability, secrets management,
versioning, quality controls, and governance of the connectors and AI
environments in use.

> **A user should never gain access through an agent to data they could
> not legitimately access without the agent.**

---

# 4. The CAPTURE Framework

CAPTURE is a sequence for implementing Agentic Analytics. It generalizes
a real implementation: make
the capability work in a constrained environment, teach it with real
questions, extend validation across the analytics team, structure the
knowledge, and only then open it to business users.

**C — CONNECT**\
Connect a small trusted data team to real corporate data.

**A — APPLY**\
Start playing with real analytical work and real business questions.

**P — PROVE**\
Verify answers, correct mistakes and teach the agent.

**T — TEAM SCALE**\
Expand the working setup across the analytics team.

**U — UNIFY**\
Turn accumulated semantics, skills and knowledge into a structured
Analytics Harness.

**R — RESTRICT & GOVERN**\
Establish enterprise security, permissions and governance for broader
access.

**E — EXPAND**\
Bring proven analytical capability directly to business decision-makers.

> **Connect. Play. Scale.**

The difference from a "build the platform first" approach is the order.
Semantics and the Harness are not designed completely up front; much of
them is grown from real analytical work.

---

# 5. C — CONNECT

## Connect a Small Trusted Data Team to Real Corporate Data

Start with one analyst or a small group of trusted data specialists:
analysts, analytics engineers or data engineers who already know the
company's data and have legitimate access to it.

Connect their existing AI environment, for example Claude, Codex or
Cursor, to corporate data through MCP or another governed connector.

Do not start by rebuilding the data platform. Well-organized marts, dbt,
a data catalog, documented metrics, data-quality controls and golden
sources make the work easier. Without them, do not postpone the
experiment for a year.

An existing BI tool can be the first source. Direct governed access to
the database usually lets the agent investigate more, because it can go
below aggregated views.

The initial setup needs only enough context to begin: descriptions of
key tables, trusted sources, a few rules about where to look and what to
avoid, and basic business semantics.

Security starts here too, although a pilot has a different threat model
from an enterprise rollout. Use corporate accounts, approved AI providers
and connectors, controlled credentials, care with sensitive data and no
unnecessary write access. A pilot should not run on an employee's
personal AI account with uncontrolled production access.

> **CONNECT is done when the first agent works safely with real company
> data.**

---

# 6. A — APPLY

## Start Playing with Real Analytical Work

Once the connection works, the **PLAY** phase begins.

There is no need to invent benchmark questions when real demand exists.
The analyst gives the agent their own tasks and real requests from the
business, often as they arrived: a Slack message, Jira ticket, email,
screenshot or the analyst's own question.

The agent tries to do the work: understand the problem, find sources,
write SQL or code, inspect the data, form hypotheses and return a
result.

The first answers will almost inevitably expose problems. The agent may pick the wrong
table, misread a field, use an outdated source, make a wrong join, miss
an internal metric definition or misinterpret a business term. Each error shows **which corporate context
the system is missing**.

Lightweight instructions follow from these errors: table descriptions,
source-selection rules, basic skills, metric definitions and routing
instructions.

> **Do not design Agentic Analytics in theory. Let real analytical work
> show what the system needs to know.**

Every real question is both useful work and a test case.

---

# 7. P — PROVE

## Verify, Correct and Teach

In the early stages, treat every material answer from the agent as a
hypothesis for the analyst to verify: compare it with existing BI, a
known figure, hand-written SQL or another trusted reference. Sometimes
it is enough to ask the agent for its SQL and read the logic.

When the result is wrong, getting the right number in this conversation
is not the goal. Find the **cause of the error**: the source, join,
filter, metric definition, business assumption or method. Fix the
semantic definition, skill or instruction it came from, then run the
original question again.

**Real Question → Agent Answer → Verify → Find the Gap → Correct
Semantics / Skill → Retest**

A correction is done when the agent reproduces the right approach from
the updated knowledge, not when the analyst has told it the right
answer.

> **Every mistake should make the analytical capability better.
> Verification is not only quality control. It is how the system learns
> the organization.**

The foundation model is not retrained. The system learns the
organization through governed corporate context: semantics,
instructions, skills, examples and reusable analytical logic.

---

# 8. T — TEAM SCALE

## Expand the Working Setup Across the Analytics Team

Once the setup works reliably on a meaningful set of real questions,
roll it out to the whole analytics team. More analysts get an agent and
use it every day, which raises productivity.

Each analyst also brings new domains,
question types, validation habits and business knowledge. There are many
more real test cases, and they surface inaccuracies the pilot group
would not have met.

Analysts keep validating answers on real requests and correcting source
selection, definitions, semantics and analytical logic. Their domain
knowledge becomes shared instructions and reusable skills.

So the rollout does two things:

1.  it makes the analytics function more productive;
2.  it spreads the testing and refinement of the shared capability
    across the team.

**More analysts → More real questions → More corrections → Better shared
analytical capability**

---

# 9. U — UNIFY

## Turn Accumulated Knowledge into a Governed Analytics Harness

After several cycles there is a lot of accumulated knowledge: table
descriptions, metric definitions, corrections, domain rules, skills, SQL
examples, reusable code and instructions written by different analysts.

Early on, some mess helps the team move fast. At scale it causes
duplication, contradictions and maintenance problems. UNIFY structures
this knowledge into the Analytics Harness and separates the kinds of
knowledge:

-   what a field or table means;
-   where the authoritative source is;
-   how a metric is calculated;
-   how a type of investigation is done;
-   which executable logic is canonical;
-   which rules belong in every agent context;
-   which knowledge applies only to a domain or task.

The Harness moves into Git and is treated as an engineering asset: version
history, review, tests and controlled deployment. Git is the source of
truth; Claude, Codex, Cursor and other agent environments are deployment
targets.

> **Every fact has one owner. Never copy — reference the owner.**

If a metric definition belongs to the metric-definition layer, it should
not be copied into five skills and three prompts. If executable logic
lives in a SQL recipe or code, other components reference it.

| Knowledge type             | Authoritative owner                         |
|----------------------------|---------------------------------------------|
| Field / table meaning      | Database metadata / semantic documentation  |
| Metric formula             | Metric definition                           |
| Analytical procedure       | Skill                                       |
| Canonical executable logic | SQL recipe / code                           |
| Routing / invariants       | Agent instructions                          |
| Access control             | Infrastructure / database configuration     |

Besides one owner per fact, the Harness follows **progressive
disclosure**. The agent does not need the whole knowledge base in every
context. A small always-on layer holds routing and invariants; domain
semantics, recipes and skills are loaded when needed. This reduces noise
and conflicting instructions.

---

# 10. R — RESTRICT & GOVERN

## Prepare the Analytical Capability for Secure Business Access

Until now the users have been trusted data specialists who often already
have broad access to warehouses and analytical systems. Business access
changes the threat model.

Product, Marketing, Finance, Risk, Operations and other teams have
different access rights. The organization cannot hand everyone a
connector with an analyst's privileges.

Each user should work through corporate identity and individual
credentials. Access follows least privilege and, where required, is
enforced through database roles, row- and column-level policies and the
enterprise controls already in place.

The organization also needs policies for PII and confidential data,
secrets management, auditability, user attribution, approved AI
environments and connector governance.

Keep **policy explanation** separate from **security enforcement**. A
model can be told that a user must not see something, but a prompt is
not a security boundary. A restriction that matters is enforced by
infrastructure, permissions and configuration.

> **Enforce by configuration. Explain by prompt.**

The test:

> **The agent should never give a user access to data they could not
> legitimately access without the agent.**

Minimum guardrails exist from CONNECT. At this stage the architecture has to support many users with
different permissions, at controlled scale.

---

# 11. E — EXPAND

## Bring Proven Analytical Capability Directly to Decision-Makers

Once analysts have validated the capability, the knowledge is structured
and differentiated access is in place, business users can be connected.

Do not start with everyone. Start with people who have high analytical
demand and real decision responsibility, often leaders and specialists in
Product, Marketing, Finance, Risk or Operations. Give them access through
familiar AI environments: Claude, Codex, an enterprise AI interface, a
Slack bot or another approved environment.

A connector alone does not create adoption. Users need basic **AI
literacy**: how LLMs work, why a confident answer can be wrong, how to
ask follow-up questions, how to check evidence, when to involve an
analyst and where human judgment is still required.

The most effective format is a hands-on workshop with the user's own
questions and real company data. It is not a prompting course: it shows
a new way of working, in which a business question can be investigated directly in a dialogue with the
analytical capability.

> **Democratization does not mean giving everyone access to everything.
> It means giving every decision-maker direct access to the analytical
> capability they are authorized to use.**

The learning does not stop at EXPAND. New users bring new questions and
edge cases; the gaps they expose are closed through verification,
analyst correction and Harness updates. CAPTURE is a rollout sequence and
a **continuous learning loop**.

---

# 12. What Changes After CAPTURE

Decision-makers can start an investigation when a question comes up,
without waiting for analyst capacity, and explore questions that were
too small or too exploratory for a formal request. Analysts spend less
time on routine execution and more on research, methodology, semantics
and the Harness. Expertise that one specialist used to apply to one
question is formalized and reused, so analytical capacity can grow faster
than headcount.

**Decision Velocity ↑**\
**Decision Quality ↑**

> **Analytics moves from a service delivered by a function towards a
> capability embedded across the organization.**

Analytics is also a practical place to start an AI-native
transformation, or a core capability to build alongside one that is
already underway: it has corporate data, experts, measurable outcomes and
a direct link to decisions. What a company learns here about delegating
work to agents, verifying it and giving agents governed access carries
over to Finance, Risk, Product and Operations.

---

# 13. Where to Start

The first step can be small. You do not need a new platform, a full
description of the company's semantics or hundreds of users on day one.

Start with one analyst who knows the data, an approved AI environment
and a connector to real corporate data. Take a real business question,
verify the answer, find the gap, teach the system, and repeat. Then
scale what works.

> **Start with one analyst. One connector. Real company data. Real
> business questions.**

**Connect. Play. Scale.**
