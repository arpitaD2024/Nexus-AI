# Nexus Autonomous Orchestrator

Nexus is a multi-agent orchestration system designed to automate enterprise workflows across procurement, IT, and logistics. It coordinates specialized agents to plan tasks, assess risks, execute actions, handle failures, and maintain an audit trail, with human approval required for certain operations.

## Overview

The system uses multiple agents to manage workflow execution and handle unexpected failures. It includes automated retries, recovery strategies, risk-based approval checks, and real-time monitoring.

Key features include:

- Multi-agent coordination for workflow planning and execution.
- Risk analysis for identifying potential SLA breaches and high-value transactions.
- Automated retries and recovery strategies for failed operations.
- Failure simulation through network jitter and increased failure probability.
- Human approval for transactions exceeding configured risk or value thresholds.
- Real-time monitoring of workflow and agent activity.
- Agent decision inspection through an interactive interface.

## Agent Architecture

The system consists of six specialized agents:

| Agent | Responsibility |
|---|---|
| Orchestrator | Plans workflow execution and categorizes tasks |
| Risk Analyst | Evaluates transaction risk and potential SLA breaches |
| Executor | Performs actions and checks execution constraints |
| System Monitor | Monitors failures, timeouts, and system activity |
| Self-Healer | Generates recovery strategies for failed workflow steps |
| Auditor | Records workflow decisions, actions, and outcomes |

The agents work together under the orchestrator. Tasks are planned, evaluated, and executed, with failed steps passed through the recovery process where applicable. Decisions and execution results are recorded for later review.

### Architecture Diagram

```mermaid
flowchart TD
    U[User] --> UI[React Dashboard]
    UI <-->|REST API / WebSocket| BE[Express Backend]
    BE --> O[Orchestrator]

    subgraph MAS[Multi-Agent System]
        direction LR
        R[Risk Analyst] --> E[Executor]
        M[System Monitor] --> S[Self-Healer]
        S --> E
        E --> M
        O --> R
        O --> E
        O --> A[Auditor]
        R --> A
        E --> A
        S --> A
    end

    R --> G{Approval Required?}
    G -->|Yes| H[Human Approval]
    H -->|Approved| E
    H -->|Rejected| A
    G -->|No| E

    E --> W[Workflow Execution]
    W --> M

    A --> L[Audit Log]
    BE --> DB[(In-Memory State)]
    A --> DB
    BE --> RT[Real-Time Updates]
```

## Workflow Execution

1. The Orchestrator receives a task and determines how it should be handled.
2. The Risk Analyst evaluates the task for risk and possible SLA issues.
3. The Executor carries out the operation while checking relevant constraints.
4. The System Monitor detects failures, timeouts, and execution issues.
5. The Self-Healer attempts to generate a recovery strategy for failed steps.
6. The Auditor records the actions and results.

Certain transactions are paused for human approval before execution, depending on the configured value and risk thresholds.

## Features

### Multi-Agent Orchestration
Agents handle different parts of the workflow, from planning and risk evaluation to execution, recovery, and auditing.

### Failure Recovery
Failed operations can be retried, with AI-assisted recovery strategies generated for execution errors.

### Chaos Mode
A testing mode introduces network jitter and increases failure probability to evaluate how the system handles unreliable execution conditions.

### Risk-Based Approval
Transactions exceeding configured thresholds are routed for human approval. The current demo uses a transaction value threshold of $5,000 and a risk threshold of 30%.

### Real-Time Monitoring
A WebSocket-powered interface displays workflow events, agent activity, execution status, and system health.

### Agent Decision Inspection
The interface includes an Ask Agent feature for examining individual agents' decisions and reasoning.

## Technical Architecture

| Component | Technology |
|---|---|
| LLM | Google Gemini 3 Flash |
| Backend | Node.js, Express |
| Real-time communication | WebSockets |
| Frontend | React, Vite, Tailwind CSS |
| Animations | Framer Motion |
| Data visualization | Recharts |
| Persistence | In-memory server-side storage |

Gemini is used for agent reasoning and recovery strategy generation. Structured JSON responses are used to keep model outputs consistent with the application's expected formats.

Workflow state and audit logs are stored in memory for the current demo session.

## Getting Started

### Prerequisites

- Node.js 18 or later
- Google Gemini API key

### Installation

Clone the repository and navigate to the project directory.

Install dependencies:

```bash
npm install
```

Create a `.env` file and configure the API key:

```env
GEMINI_API_KEY=your_api_key_here
```

### Running the Application

Start the development server:

```bash
npm run dev
```

The application will be available at:

`http://localhost:3000`

## Security and Approval Controls

- **Audit Logging:** Workflow decisions, actions, and results are recorded with timestamps.
- **Structured LLM Output:** JSON schema constraints are used to keep model responses within the expected format.
- **Human Approval:** Transactions exceeding the configured value or risk thresholds require authorization.
- **PII Handling:** A PII redaction layer is planned to reduce the exposure of sensitive information to the LLM.

These controls are part of the demo implementation. Additional security controls would be required before using the system with real enterprise workflows.

## Future Work

- **Document Processing:** Support for invoices and lead-time documents.
- **Workflow Memory:** Use historical recovery outcomes to improve future recovery strategies.
- **Enterprise Integrations:** Connectors for SAP, Oracle, Salesforce, and other enterprise systems.
- **Role-Based Access Control:** More granular permissions for approving and executing operations.

## Project Scope

Nexus currently demonstrates multi-agent workflow orchestration, risk-based intervention, automated recovery, and workflow monitoring in a demo environment. The current implementation uses in-memory storage and is intended for experimentation and demonstration rather than production deployment.
