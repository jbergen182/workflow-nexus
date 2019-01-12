# Workflow Nexus

A framework for managing agent-based workflows, automated task routing, system analysis, and plugin functionality across unified CLI and application environments.

Workflow Nexus provides a centralized nervous system for orchestrating complex, agent-driven operations. It bridges command-line management and rich graphical applications, allowing users to define, monitor, and extend sophisticated workflows and service interactions with specialized integrations.

## Features

### Agent Workflow Management
*   **Agent Mesh Orchestration:** Tools for managing connections and coordinating multi-agent flows (AgentMesh), providing end-to-end testing and process verification.
*   **Automated Task Routing:** System for automatically directing workflows and tasks based on system analysis and configured rules.
*   **Task Queue Handling:** Management of pending and ongoing tasks, ensuring efficient processing and execution flow.

### System & Data Analysis
*   **Deep System Analysis:** Capabilities for analyzing system metrics and conducting benchmarks to assess workflow performance.
*   **Service Monitoring:** Integration with service clients (e.g., Tautulli client) to monitor external integrations and health status.
*   **Data Structuring:** Utilities for handling input data, generating JSON arguments, and managing configuration data through `.toml` files.

### Plugin and Extensibility
*   **Dynamic Plugin System:** A core module enabling the registration, loading, and creation of custom plugins, extending the framework's capabilities.
*   **Custom Logic Hooks:** Mechanisms for defining custom logic hooks and routing decisions within agents.

### Unified Interface (CLI & Application)
*   **Command Line Interface (CLI):** A unified command-line environment for managing workflows, executing commands, and routing actions (e.g., email routing rule execution).
*   **Rich Application Interface:** GUI components for interactive user input, session management, agent monitoring, and visual data representation (e.g., area charts, task views).

## Setup

### Prerequisites
*   Node.js environment.
*   Docker (required for environment orchestration).

### Installation
Clone the repository and configure the dependencies:
```bash
git clone https://github.com/jbergen182/workflow-nexus.git
cd workflow-nexus

# Setup environments (if using containerized environment)
docker build -t workflow-nexus .
```

### Configuration
Configuration is managed through environment-specific files, primarily `config.toml` and `zero_native.toml`, which define system parameters, agent configurations, and routing rules.

## Usage

### Running Workflows
Initiate workflows either via the CLI for scripting complex multi-step tasks or through the primary application interface for monitoring and real-time interaction.

### Implementing Plugins
Develop new functionalities by creating a custom plugin following the provided API definitions. Plugins are loaded dynamically upon startup, allowing for seamless extension of core agent capabilities.

### System Debugging
Use the built-in analysis tools to perform system health checks, benchmark performance, and trace the execution path of automated tasks through system output and command handler logs.