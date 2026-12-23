# uipath-agent-lab

Learning UiPath's agent tooling (Cartographer, Maestro, Orchestrator, coded agents, agent evaluations) in about 10 focused days,
by porting an error-discovery loop to UiPath and running it on a public benchmark, Sierra's
[τ²-bench](https://github.com/sierra-research/tau2-bench).

*Not affiliated with UiPath. Notes from a forward-deployed engineer learning the tools; corrections welcome.*

**The goal:** learn to spec a process, graph an agent workflow and deploy it on UiPath, from the CLI where
possible. **The method being ported:** error analysis as taught by Hamel Husain and Shreya Shankar (open coding,
grouping notes into failure modes, reading until saturation), from their
[evals-skills](https://github.com/ai-evals-course/evals-skills).

## The mental model (draft)

```mermaid
flowchart TD
  C["Cartographer<br/>the spec: PDD, SDD"] -->|SDD| A["Coding agent<br/>Claude Code + UiPath skills"]
  A -->|calls| CLI["uip CLI"]
  CLI -->|publishes, starts| M
  subgraph M["Maestro: a durable workflow, on Temporal"]
    direction LR
    S1["agent step"] --> S2["person step<br/>Action Center"] --> S3["robot step"]
  end
  M -->|"automated steps = jobs"| O["Orchestrator<br/>jobs, queues, secrets, logs"]
  O -->|runs on| R["Robot<br/>serverless container or VM"]
  R -->|runs| G["LangGraph agent<br/>Python SDK"]
  E["Agent Evaluations<br/>offline, on evaluation sets"] -.->|scores| G
```

| UiPath | Like |
|---|---|
| Maestro | AWS Step Functions, with Temporal underneath |
| Orchestrator | the Lambda service; or Celery with RabbitMQ |
| Robot | a Lambda container; a Celery worker |
| Agent Evaluations | CI tests |


- **Orchestrator is the Lambda service, not the container.** It schedules jobs and holds queues, secrets and
  logs; robots are what run. Unlike Lambda, a robot can also be a long-lived machine inside the customer's network,
  for desktop UI automation or systems the cloud can't reach.
- **The CLI deploys and starts; it doesn't run anything itself.** Triggers and Maestro also start jobs, without the
  CLI.
- **Durability is at step boundaries.** A Maestro process survives crashes and waits for days; a robot that crashes
  mid-job is retried, not resumed mid-step (by analogy with Temporal workflows and activities; not yet confirmed).
- **Evals are offline, as far as seen so far:** they score the agent before a change ships, not inside each
  production run.

### Orchestrator compared with Celery and RabbitMQ

For running jobs, Celery with RabbitMQ is a closer fit than Lambda:

| Celery and RabbitMQ | Orchestrator |
|---|---|
| Celery workers | robots |
| RabbitMQ queues | queues |
| Celery beat | triggers |
| Flower | monitoring and logs |

Two differences:

- **Its queues hold business transactions, not broker messages.** Each item has a status, a deadline (SLA) and
  retries. One process adds items (the dispatcher), another works through them (the performer).
- **It does what Celery leaves to you:** deploying the code to the workers (packages), storing secrets (assets),
  managing machines, permissions and audit.

## The tools

**Focus:** Cartographer, Maestro, Orchestrator. **To build and test:** `uip` CLI, Python SDK, Agent Evaluations.
All six are in the diagram above. **Later:** Agent Builder, Context Grounding, Action Center, Integration Service,
Solutions Management.

### Cartographer

**Cartographer** launched at FUSION 2026. It replaces the interviews, slide decks and process documents that come
before an automation project with a governed "Map of Work": who does the work, which systems it touches, the rules
it follows, what happens when something goes wrong, and how it's measured. It can draft the Process Design Document
(PDD) from the confirmed future process, and it ships prebuilt maps for 100+ industry processes (e.g. healthcare
claims review). It runs on the UiPath Platform's identity and permissions, is built on Delegate (a desktop
assistant), and does not replace Process Mining. Pricing not published.

It specs both the business process and the system, in two documents:

- **PDD (Process Design Document):** the business-reviewable design. Cartographer maps how the work runs today
  (from documents, transcripts, recordings), designs the change (the TO-BE), and writes the PDD.
- **SDD (Solution Design Document):** generated from the PDD, "the build-ready specification that developers and
  coding agents use to build the automation and orchestration on the UiPath platform". It walks through the main
  architecture decisions and names the UiPath product that runs each automated or agent step, with a reason. You
  choose **autonomously** or **interactively** (pauses at design checkpoints). It uses the `uipath-planner` skill
  from UiPath's skills plugin; both documents can be sent to Automation Hub for the build team.

Cartographer itself works like a coding agent: skills, plugins, MCP servers, hooks, and approval modes (Restricted
access, Full access, Auto with Smart approvals). Not yet confirmed: how much field-level data flow the SDD
specifies.

## 1. Why push an agent to UiPath at all

On a laptop, a pipeline runs only when you run it, and only you can use it. On UiPath:

- it runs without your laptop, on a trigger or a schedule (Orchestrator);
- the human steps land in named people's task inboxes (Action Center), not on `localhost`;
- secrets, logs, permissions and audit sit in one governed place;
- long processes with several people (Maestro) stay alive for days and show where each case stands.

For an FDE: customers who already run UiPath want the agent delivered inside their UiPath, governed like their
other automations. A customer that doesn't run UiPath gives little reason to.

## 2. Under the hood: Temporal

Maestro runs on [Temporal](https://temporal.io/). UiPath's Automation Suite docs call the engine
["Temporal as a Service"](https://docs.uipath.com/maestro/automation-suite/2.2510/user-guide/temporal-as-a-service),
renamed in newer docs the
["Durable Execution Service"](https://docs.uipath.com/maestro/automation-suite/2.2610/user-guide/durable-execution-service.md):
"built on the open-source Temporal engine"; "you can't connect your own Temporal SDK workers to it". For
Automation Cloud, UiPath's CEO has said UiPath hosts Temporal and its BPMN interpreter "translates into Temporal
primitives", and the Maestro Flow page mentions "Temporal-based durable execution". Some UiPath messaging calls
the engine UiPath-built without naming Temporal.

Why it helps: it's LangGraph's checkpointer and `interrupt()` one level up. Temporal keeps the whole process
alive, LangGraph keeps one agent's state.

## 3. Where to start (day 1, from the CLI)

Two CLIs overlap, which is most of the confusion: `uip` (npm `@uipath/cli`, general, GA July 2026) and `uipath`
(from the Python SDK). The hello world exists but is scattered.

1. **A tenant.** Free tier: <https://www.uipath.com/agentpath>.
2. **The `uip` CLI:**
   ```bash
   npm install -g @uipath/cli      # needs Node 22+
   uip login                       # in WSL, add --no-browser if no browser opens
   uip login status --output table
   uip skills install              # adds UiPath's skills to coding agents such as Claude Code
   ```
3. **The Python hello world** (their LangChain quick start):
   ```bash
   uv init hello-uipath && cd hello-uipath && uv add uipath-langchain
   uipath new my-agent                          # scaffolds a LangGraph agent
   uipath run agent '{"topic": "UiPath"}'       # runs locally
   uipath pack && uipath publish                # appears in Orchestrator; then run it from the web
   ```
   The loop to learn: run locally, publish, run in the cloud. The quick start uses UiPath's LLM gateway, so no
   model key. The newer form is `uip codedagent new | run | pack | publish`.
4. **Then** an Action app for the human step, then Maestro (designed in the browser; the CLI deploys it).
5. The SDK's samples (20+, incl. human-in-the-loop and guardrails), after the hello world works.

## 4. The error-discovery loop in UiPath pieces

| The loop | In UiPath |
|---|---|
| The whole loop, as a graph and a spec | **Maestro** process in BPMN 2.0: lanes for robot, agent, person, SME |
| Dataset and pick (traces → cluster → score) | A **coded agent** (Python), `uip codedagent pack` / `publish` |
| A bench memo: Claude's notes on a trace, checked against the policy | An **agent** with Context Grounding on the policy document |
| Open coding (the person writes every note in their own words); the SME checkpoint | An **Action app**: the agent's outputs, the memo collapsed, a box for the note |
| Grouping notes into failure modes, then the report | An agent, then a simple app or report |
| Judging each failure mode | **Agent evaluations**: evaluation sets, LLM-judge and trajectory evaluators |

## 5. The saturation loop as a LangGraph agent

The one real judgment in the loop is **what the person reads next**, because novelty is relative to the failure
modes found so far, and those change every turn. That step is an agent; the rest is a fixed workflow.

```
pick_next (agent: reads the loop's state, picks from a shortlist, says why) → bench_memo (LLM)
→ open_code (interrupt: the person) → group (Husain and Shankar's step) → update_saturation (rules)
→ stop? → report | back to pick_next
```

| Part of the score | Changes when | Re-score |
|---|---|---|
| Novelty | each new note or failure mode | every turn (LLM) |
| Impact radius | a failure mode is found: similar traces count more | every turn (cheap) |
| Ambiguity | the SME rules: a settled question is no longer ambiguous | on each ruling |
| Human pain | barely: it's in the trace | once |

**Guardrails:** code makes a shortlist (the formula's top 20 plus one trace per unread cluster); the agent picks
from it and writes its reason, shown beside the bench memo; a fixed share of picks stays random; every pick and
reason is logged; the person can override.

**Holes found:**
1. Targeted picks break the saturation estimate (Good–Turing assumes random samples): measure it on the random
   share only.
2. The novelty score is an unchecked LLM call that decides what people see: log it, sample-check it.
3. The person sets the pace, not the agent: `interrupt()` and a checkpointer, or Temporal underneath.
4. Don't re-implement Husain and Shankar's grouping loop: only the pick is new.
5. At ~100 traces it matters little; at 100k it matters.
6. Re-scoring every trace each turn costs too much: LLM on the shortlist, embeddings for the rest.

## 6. Experiments

**Claude Code (xhigh effort) against the picker agent.** A backtest can only score traces already coded, so use
**interleaving**: merge both pickers' choices into one queue, the person doesn't know who picked which, and the
picker whose trace yields a new failure mode gets the credit. Measure new failure modes per trace read (the main
number), consistency (same pick twice on the same state?), cost and time per pick, and how often the person agreed
with the pick's reason. τ²-bench's pass/fail outcomes give something a real deployment lacks: a check that the
failure modes found are real.

**Ask the SME yes/no questions when ambiguity is high.** Seconds instead of minutes; one answer can settle a whole
cluster ("Does the policy allow this exception?"); answers are binary, which is what judges need as labels.
Guardrails: neutral wording with the evidence shown; **Yes / No / Unsure** plus a one-line comment; a ruling is not
an open code; a budget of about 5 questions a session, the ones that settle the most traces first. In LangGraph an
`ask_sme` interrupt; in UiPath a three-button Action app (a good first Action app); in Claude Code its question
tool.

## 7. The example: τ²-bench

An agent that must follow a written policy, with tools, tasks, a simulated customer and a pass/fail outcome per
task (airline, retail, telecom). MIT-licensed. Check results against
[τ²-bench Verified](https://github.com/amazon-agi/tau2-bench-verified), which fixes wrong tasks: wrong answers
would mislead error discovery.

Alternatives considered:

| Benchmark | Licence | Fit |
|---|---|---|
| [MedAgentBench](https://github.com/stanfordmlgroup/MedAgentBench) (Stanford) | MIT | 300 clinician-written tasks in a FHIR virtual health record; no written policy, no simulated user. A second, healthcare example later. |
| [CRMArena-Pro](https://github.com/SalesforceAIResearch/CRMArena) (Salesforce) | custom | Enterprise CRM over several turns, incl. a data-confidentiality rule; check licence and setup. |
| [AppWorld](https://github.com/StonyBrookNLP/appworld) | Apache 2.0 | Strong state-based checks, no policy document. |
| [WorkArena](https://github.com/ServiceNow/WorkArena) (ServiceNow) | custom | UI-driven, closest to RPA, but needs a ServiceNow instance. |

## 8. Plan: 10 focused days

1. **Access:** tenant and licences; hello-world coded agent published and run. If Maestro or Action Center isn't
   available by the end of day 1, reshape the plan.
2. **Spec:** the loop mapped in Cartographer, then drawn in Maestro BPMN, model only; read the docs on building
   with coding agents.
3. **Data step:** τ²-bench airline runs; a coded agent reads 5 traces and stores them.
4. **Pick step:** the picker agent (section 5).
5. **Bench memo agent**, with the policy document.
6. **Action apps:** open coding, and the three-button SME question.
7. **Maestro end to end** on 5 traces, with an SME task.
8. **Grouping and report** (cut if behind).
9. **Evals:** UiPath's agent evaluations on the picker and the memo agent; interleaving against Claude Code.
10. **Write-up and demo:** what mapped, what didn't.

Stretch, only after day 7: deploy the τ²-bench agent itself as a coded agent.

## 9. Open questions

1. Which of Maestro, Agents and Action Center does the free tier include?
2. Spec: Cartographer's Map of Work first, then Maestro BPMN? How does a Cartographer map hand over to Maestro?
3. Which LLM: UiPath's gateway or a bring-your-own key?

## Glossary

### The UiPath platform

- **Automation Cloud:** UiPath's hosted platform. **Automation Suite:** the same platform, run by the customer on
  their own Kubernetes.
- **Organization, tenant:** your account, and an isolated environment inside it (e.g. dev, prod).
- **Folder:** Orchestrator's unit of permissions; processes, queues and assets live in one.
- **RPA (robotic process automation):** software robots that work applications the way a person would.
- **Studio, Studio Web:** UiPath's low-code designers, desktop and browser.
- **Robot:** what runs a job. **Unattended:** runs alone on a machine. **Attended:** works beside a person, through
  **Assistant** (the desktop app). **Serverless:** hosted by UiPath, started for each job.
- **Package:** a versioned bundle of an automation's code. **Process:** a package deployed to a folder, ready to run.
- **Job:** one run of a process on a robot. **Trigger:** starts jobs on a schedule or an event.
- **Queue, queue item (transaction):** a list of work items, each with a status, a deadline (SLA) and retries.
  **Dispatcher:** the process that adds items. **Performer:** the process that works them.
- **REFramework:** UiPath's standard template for robots that work through queue items.
- **Asset:** a value or credential stored in Orchestrator.
- **Action Center:** the inbox of tasks for people. **Action app:** a task's form. **Escalation:** an agent handing a
  decision to a person.
- **Agent Builder:** the low-code agent designer, in Studio Web. **Coded agent:** an agent written in code (e.g. a
  LangGraph agent in Python) and deployed to UiPath.
- **Context Grounding:** UiPath's retrieval (RAG): agents look things up in indexed documents.
- **Integration Service:** connectors to other applications (Salesforce, ServiceNow, email), with event triggers.
- **AI Trust Layer:** UiPath's governed access to LLMs (the **LLM gateway**), with model policies and audit.
- **Solutions Management:** packages a use case's resources to move them between tenants.
- **Automation Hub:** where automation ideas and their documents (PDD, SDD) go to the build team.
- **Automation Ops:** governance policies, source control and CI/CD for automations.

### Spec and orchestration

- **Cartographer:** UiPath's tool that maps a process and writes its spec. Built on **Delegate**, UiPath's desktop
  assistant.
- **Map of Work:** Cartographer's governed map of a process: people, systems, rules, exceptions, measures.
- **AS-IS, TO-BE:** how the work runs today; how it should run after the change.
- **PDD (Process Design Document):** the business-reviewable design of the TO-BE process.
- **SDD (Solution Design Document):** the build-ready spec for developers and coding agents: architecture, and which
  UiPath product runs each step.
- **Maestro:** UiPath's orchestration of agents, robots and people. **Maestro Orchestrate:** long-running processes.
  **Maestro Automate:** workflows that finish within 24 hours.
- **BPMN 2.0 (Business Process Model and Notation):** a standard diagram language for processes that engines can run:
  **tasks** (steps), **events** (start, end, timers, messages), **gateways** (branches), **lanes** (who does a step).
- **DMN (Decision Model and Notation):** a standard for decision tables, e.g. "if amount > X and region = Y, then …".
- **Case (Maestro Case):** case management, for flexible processes full of exceptions (claims, onboarding). In preview.
- **Flow (Maestro Flow):** a developer-first canvas for coding agents.
- **Durable execution:** a process keeps its state across crashes, restarts and long waits.
- **Temporal:** an open-source durable-execution engine. **Workflow:** the durable orchestration. **Activity:** a unit
  of work it runs and retries.
- **Temporal as a Service, Durable Execution Service:** the Temporal that UiPath hosts under Maestro.

### Building

- **uip:** UiPath's CLI (npm `@uipath/cli`). **uipath:** the Python SDK's own, older CLI.
- **uipath-langchain:** the SDK package that turns a LangGraph agent into a UiPath coded agent.
- **LangGraph:** a library for agents as a graph of steps sharing state. **Checkpointer:** saves that state between
  steps. **interrupt():** pauses the graph for a person's input.
- **Coding agent:** an AI that writes and runs code for you (Claude Code, Codex, Copilot).
- **Skill:** a packaged set of instructions a coding agent loads for a task (e.g. `uipath-planner`).
- **MCP (Model Context Protocol):** a standard way to give an AI agent tools.

### Evals

- **Agent Evaluations:** UiPath's evals for agents. **Evaluation set:** inputs with expected outputs. **Evaluator:**
  the check run on each output.
- **LLM-as-judge:** an LLM grades an output. UiPath's kinds: **semantic similarity** (same meaning as expected),
  **faithfulness** (supported by the sources), **context precision** (retrieved the right passages).
- **Trajectory evaluator:** an LLM grades the whole run, including the steps and tool calls, not just the answer.
- **Deterministic evaluator:** a rule check, e.g. exact match; no LLM.
- **Error analysis:** reading an agent's traces to find how it fails, before writing evals (Husain and Shankar).
- **Trace:** the record of one agent run: inputs, steps, outputs.
- **Open coding, open code:** a person's own-words note on what went wrong in one trace.
- **Failure mode:** a group of open codes with the same cause, e.g. "the reason doesn't tell the customer what to do".
- **Saturation:** reading more traces stops turning up new failure modes.
- **Good–Turing estimate:** the chance the next trace shows something new: (modes seen once) / (all sightings).
- **Bench memo:** an AI's notes on a trace for the person to read first; the person still writes the open code.
- **Active learning:** choosing which example a person labels next, to learn the most per label.
- **Interleaving:** comparing two rankers live by merging their picks into one list and crediting whichever's pick
  pays off.
- **SME (subject-matter expert):** the person whose rulings count, e.g. on what a policy means.
- **τ²-bench:** Sierra's benchmark: an agent with tools follows a written policy while talking to a **simulated
  user** (an LLM playing the customer). **pass^k:** the share of tasks passed in all k tries, a measure of
  reliability.

### Analogies and roles

- **FDE (forward-deployed engineer):** an engineer who builds and deploys at the customer's side.
- **AWS Lambda:** runs a function in a container started on demand. **AWS Step Functions:** a durable workflow over
  Lambda calls.
- **Celery:** a Python task queue: **workers** run tasks, **Celery beat** schedules them, **Flower** monitors them.
  **RabbitMQ:** the message broker that carries the tasks.

## Sources

- Cartographer: [docs](https://docs.uipath.com/cartographer/standalone/latest/user-guide/),
  [CIO.com](https://cio.com/article/4226112/uipaths-new-tool-could-unlock-a-much-bigger-wave-of-automated-business-processes.html),
  [The Next Web](https://thenextweb.com/news/uipath-cartographer-daniel-dines-fusion-keynote),
  [diginomica](https://diginomica.com/uipath-maps-missing-layer-enterprise-ai-cartographer.md),
  [Generating an SDD](https://docs.uipath.com/cartographer/standalone/latest/user-guide/generating-an-sdd)
- Maestro: [introduction](https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/value-proposition),
  [Temporal as a Service](https://docs.uipath.com/maestro/automation-suite/2.2510/user-guide/temporal-as-a-service),
  [Durable Execution Service](https://docs.uipath.com/maestro/automation-suite/2.2610/user-guide/durable-execution-service.md),
  [Maestro Flow](https://www.uipath.com/product/maestro/flow),
  [Maestro Flow launch](https://www.uipath.com/newsroom/uipath-launches-maestro-flow),
  [diginomica on the engine](https://diginomica.com/determinism-all-the-way-down-how-uipaths-market-bet-and-engine-beneath-it-turn-out-be-same-idea)
- CLI: [about](https://docs.uipath.com/uipath-cli/standalone/latest/user-guide/about-uipath-cli),
  [install](https://docs.uipath.com/uipath-cli/standalone/latest/user-guide/installing-uipath-cli),
  [quick start](https://docs.uipath.com/uipath-cli/standalone/latest/user-guide/quickstart),
  [uip codedagent](https://docs.uipath.com/uipath-cli/standalone/latest/user-guide/uip-codedagent)
- Coding agents: [install and set up](https://docs.uipath.com/coding-agents/standalone/latest/user-guide/install-and-set-up),
  [your first build](https://docs.uipath.com/coding-agents/standalone/latest/user-guide/your-first-build.md),
  [building coded agents with coding agents](https://docs.uipath.com/agents/automation-cloud/latest/user-guide/building-coded-agents-with-coding-agents)
- Python SDK: [LangChain quick start](https://uipath.github.io/uipath-python/langchain/quick_start),
  [uipath-langchain](https://pypi.org/project/uipath-langchain/),
  [LangGraph developer guide](https://docs.uipath.com/getting-started/other/latest/developer-guide/agents-langgraph),
  [building and deploying coded agents](https://docs.uipath.com/agents/automation-cloud/latest/user-guide/building-and-deploying-coded-agents)
- Evals and people: [agent evaluations](https://docs.uipath.com/agents/automation-cloud/latest/user-guide/agent-evaluations),
  [agent escalations](https://docs.uipath.com/agents/automation-cloud/latest/user-guide/agent-escalations),
  [Action Center quick start](https://docs.uipath.com/action-center/automation-cloud/latest/user-guide/quick-start-guide-for-app-actions-and-agents)
- Benchmarks: [τ²-bench](https://github.com/sierra-research/tau2-bench),
  [τ-bench paper](https://arxiv.org/abs/2406.12045)
