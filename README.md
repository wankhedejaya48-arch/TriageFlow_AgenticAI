# TriageFlow AI — Adaptive Emergency Triage Agent

**An explainable, agentic decision-support simulation developed for an Agentic AI hackathon.**

> **Simulation only:** TriageFlow AI is an educational prototype using synthetic patient scenarios. It is not a medical device, does not provide medical diagnosis, and must not be used for real patient assessment, emergency routing or treatment decisions. Its risk scoring thresholds have not been clinically validated.

## Overview

TriageFlow AI demonstrates how a goal-directed agent can adapt its decisions when information is incomplete, uncertain or changing. Instead of presenting a fixed questionnaire, the agent prioritizes the next question, updates a structured patient state, evaluates simulated risk, identifies contradictory information and reassesses its previous decisions.

The application combines a deterministic decision engine, an interactive reasoning dashboard, an evaluation suite and optional Supabase persistence.

## Problem statement

Fixed questionnaires can be inflexible when information is incomplete or changes during an interaction. This project explores an adaptive, transparent approach to simulated emergency triage, where question selection, state updates, uncertainty and decision revisions can be examined at each step.

## Objectives

- Demonstrate adaptive questioning based on a changing state.
- Model uncertainty, missing information and conflicting observations.
- Explain the factors that influence simulated risk and routing decisions.
- Reassess decisions as new information becomes available.
- Record a decision history for inspection and evaluation.
- Provide reproducible testing using synthetic scenarios.

## Key features

| Feature | Description |
| --- | --- |
| Adaptive questioning | Scores possible questions and selects the next relevant question based on the current state. |
| Patient state management | Maintains structured information, known and unknown fields, and state snapshots. |
| Simulated risk assessment | Uses deterministic rules to calculate and explain a prototype risk score. |
| Contradiction detection | Flags inconsistencies in supplied information. |
| Reassessment | Updates previous assessments as the scenario develops. |
| Routing and escalation | Demonstrates rule-based routing suggestions and escalation in simulated cases. |
| Explainable decision trace | Records the agent's decisions, supporting information and revisions. |
| Evaluation dashboard | Displays results from scripted synthetic scenarios and behavioral checks. |
| Optional persistence | Uses Supabase to store session history, state snapshots and audit events when configured. |
| Local simulation | The core decision engine can operate without a configured Supabase project. |

## Agentic workflow

```mermaid
flowchart TD
    A[Initialize synthetic case] --> B[Observe current state]
    B --> C[Identify missing information]
    C --> D[Select next question]
    D --> E[Receive response]
    E --> F[Update patient state]
    F --> G[Reassess simulated risk and contradictions]
    G --> H{Continue simulation?}
    H -->|More information needed| B
    H -->|Session complete| I[Show simulated routing or escalation]
    G --> J[Record decision trace]
    I --> J
```

The agent is implemented as a local, deterministic TypeScript engine. Its adaptive behavior comes from rule-based scoring, state transitions and feedback loops rather than an external large language model.

## System architecture

```mermaid
flowchart LR
    UI[React dashboard] --> CTX[Triage context]
    CTX --> AG[Agent controller]
    AG --> STATE[State manager]
    AG --> QS[Question selector]
    AG --> RISK[Risk engine]
    AG --> CHECK[Contradiction and reassessment engines]
    AG --> ROUTE[Routing and escalation engines]
    CTX --> REPO[Persistence services]
    REPO --> DB[(Optional Supabase database)]
    EVAL[Synthetic evaluation suite] --> AG
```

### Persistence and audit trail

The repository includes two SQL migrations defining eight tables for session data and reasoning history:

- `triage_sessions`
- `answers`
- `patient_state_snapshots`
- `risk_assessments`
- `routing_decisions`
- `patient_events`
- `contradictions`
- `decision_trace_entries`

The Supabase integration includes anonymous authentication and row-level security policies designed to restrict records to the owning session user. Database configuration and deployed policies must be verified separately before use.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript |
| Styling | Tailwind CSS |
| Build tooling | Vite, npm |
| Charts and visualization | Recharts |
| Icons | Lucide React |
| Decision engine | Local deterministic TypeScript modules |
| Optional backend and storage | Supabase, PostgreSQL, SQL migrations |
| Evaluation | Scripted synthetic cases and TypeScript evaluation runner |

## Project structure

```text
TriageFlow_AgenticAI/
├── src/
│   ├── components/      # Shared UI and application navigation
│   ├── context/         # Session and persistence coordination
│   ├── data/            # Synthetic patient cases
│   ├── domain/          # Domain models and types
│   ├── engine/          # Adaptive agent and decision modules
│   ├── evaluation/     # Evaluation suite and verification
│   ├── screens/        # Dashboard, triage and reasoning screens
│   └── services/       # Supabase, authentication and persistence
├── supabase/
│   └── migrations/     # Core schema and audit trail
├── docs/               # Architecture and evaluation reports
├── package.json
├── vite.config.ts
└── README.md
```

## Getting started

### Prerequisites

- Git
- A recent Node.js 22 release compatible with the Vite toolchain
- npm

### Local simulation

```bash
git clone https://github.com/wankhedejaya48-arch/TriageFlow_AgenticAI.git
cd TriageFlow_AgenticAI
npm ci
npm run dev -- --host 127.0.0.1
```

Open the local URL displayed in the terminal. Select a synthetic scenario to explore the adaptive questionnaire, patient state and decision trace.

The local simulation does not require a Supabase account.

### Optional Supabase configuration

For a dedicated development database containing synthetic data only:

1. Set up a separate Supabase development project.
2. Apply the SQL migrations in order: `001_initial_triage_core.sql`, then `002_agent_audit_trail.sql`.
3. Enable anonymous sign-ins for the demo environment.
4. Create a local `.env` file in the repository root:

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Use only the public client key in the browser configuration. Never insert a service-role key or other privileged credential into frontend environment variables. Do not commit local environment files or connect this prototype to real patient records.

Restart the development server after changing the configuration.

### Build and evaluation

```bash
npm run build
npm run evaluate
```

The evaluation command uses a TypeScript runner invoked through npx and may require an available package download. These setup and execution commands are taken from the project configuration; independent runtime verification remains necessary.

## Evaluation methodology

The repository includes six synthetic patient scenarios covering different simulated risk levels, contradictions, incomplete information and changing observations.

The evaluation harness checks the expected routing outcomes, question selection, contradiction detection, escalation behavior, decision-state transitions and runtime invariants.

The historical [evaluation report](docs/EVALUATION.md) documents results on the six scripted scenarios. These results are limited to the specified synthetic benchmark and do not establish clinical accuracy, safety or generalization to real patients.

## Documentation

- [Agent architecture](docs/ARCHITECTURE.md)
- [Evaluation report](docs/EVALUATION.md)
- [Supabase architecture design](docs/SUPABASE_ARCHITECTURE.md)

## Current limitations

- All included patient cases are synthetic.
- The agent is rule-based and has not been clinically validated.
- Evaluation coverage is limited to a small scripted benchmark.
- Supabase persistence is optional and depends on correct configuration and verified access policies.
- The project is not intended for clinical deployment, real-world emergency routing or storing sensitive health information.

## Future scope

- Extend the synthetic evaluation suite and measure uncertainty handling.
- Improve trace visualization and explainability.
- Test session isolation, persistence recovery and database access policies.
- Add accessibility checks and additional automated regression tests.
- Explore expert-reviewed evaluation methods without using the prototype for real medical decisions.

## Project status

TriageFlow AI was developed collaboratively as an Agentic AI hackathon project. It is an educational demonstration of adaptive agent design, structured reasoning, explainable decision-making and software architecture.
