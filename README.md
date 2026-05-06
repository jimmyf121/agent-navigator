# agent-navigator

An integrated framework for registering, routing, and managing the state of functional agents through dynamic execution timelines and context-aware inputs.

Agent-Navigator is a sophisticated system designed to manage the lifecycle and execution of functional agents. It provides the necessary infrastructure for registering agents, directing their workflows, tracking dynamic execution timelines, and managing the contextual inputs required for complex multi-step processes.

## ✨ Features

*   **Agent Registration & Management:** Framework for registering and managing the status of diverse functional agents.
*   **Dynamic Workflow Execution:** System supporting dynamic execution timelines to manage agent workflows.
*   **Context-Aware Routing:** Intelligent routing mechanisms that utilize context to direct tasks to the appropriate functional agent.
*   **State Management:** Robust system for managing and tracking the state of agents during execution.
*   **UI Visualization:** Tools for displaying execution timelines, agent status, and relevant data snapshots.
*   **AI Integration Points:** Structures designed to integrate with AI triggers and context-aware inputs for decision making.
*   **Core Utilities:** Utility functions for system functions including data indexing, request sanitization, and route configuration.

## 🚀 Getting Started

This project is built to serve as a backend and framework for agentic workflows. Since the core logic involves scheduling, networking, and detailed setup, dependencies usually require standard environment configuration.

### Prerequisites

*   Node.js environment (or similar runtime).

### Installation

Clone the repository and set up the required environment dependencies.

```bash
git clone https://github.com/jimmyf121/agent-navigator.git
cd agent-navigator
# Install dependencies (assuming npm/yarn setup exists elsewhere)
npm install
```

### Usage Philosophy

The framework centers around defining workflows and agent behaviors using YAML configuration (`workflow_build.yaml`, `system_prompt.yaml`).

1.  **Define Agents and Prompts:** Define the capabilities and operating rules for agents using configuration files.
2.  **Define Workflows:** Establish dynamic execution timelines for agent sequences using workflow files.
3.  **Manage State:** The system handles the routing and state transitions based on context and dynamic feedback.

## 📂 Repository Structure Highlights

The repository is structured to separate core operations, state management, UI components, and utility functions:

*   `src/core/`: Contains the core agent logic, including agent routing (`agents_router.ts`) and registration flows (`agent_registration_flow.ts`).
*   `src/ui/`: Handles all user interface elements, including visualizing the execution timeline (`live_timeline.tsx`) and file inputs.
*   `src/utils/`: Provides essential helper functions for text manipulation, data sanitization, and responsiveness.
*   `src/db/`: Interfaces for potential database/storage operations concerning command execution.
*   `workflow_build.yaml`, `workflow_test.yaml`, `system_prompt.yaml`: Configuration files defining agent behaviors and dynamic execution paths.