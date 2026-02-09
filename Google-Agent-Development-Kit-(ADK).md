# Agent Development Kit (ADK)

# ADK Overview
### What is the Google ADK?
The **Agent Development Kit (ADK)** is a high-level framework developed by Google to simplify the creation, management, and orchestration of AI agents. It provides the "scaffolding" required to turn a Large Language Model (like Gemini) into a functional agent capable of using tools, maintaining state, and collaborating with other agents. In this project, the ADK serves as the backbone that connects the **Gemini 2.5 Pro** brain to the physical **Proxmox/Terraform** infrastructure.

### What problems does the ADK solve?
Building a multi-agent system from scratch is extremely complex. The ADK solves:
*   **Tool Integration**: It provides a standardized way to give AI "tools" (Python functions) to interact with the real world (API calls, file system, etc.).
*   **Orchestration Complexity**: It manages how different agents (Chat Validator, Manifest Generator, etc.) pass information to one another without losing context.
*   **Prompt Management**: It abstracts the complex system prompting required to keep agents on track and prevent "hallucinations."
*   **Consistency**: It ensures that the output from the AI (like Terraform HCL) follows a structured format that the rest of the automation pipeline can understand.

### What features does the ADK offer?
The ADK provides several "primitive" building blocks essential for this project:
*   **Function Calling**: Seamlessly translates LLM intent into executed Python code.
*   **Session Management**: Keeps track of the conversation history and the state of the infrastructure deployment.
*   **Model Agnostic Logic**: While optimized for Gemini, it allows for structured reasoning that can be scaled across different model versions (Flash vs. Pro).
*   **Error Handling**: Built-in mechanisms to handle cases where a tool call fails or the model returns an unexpected response.

### The Role of ADK in Infrastructure Automation
Before frameworks like ADK, AI was "trapped" in a chat box. You could ask it for code, but you had to copy-paste it yourself. 
1.  **Standard LLM**: Gives you a code snippet.
2.  **ADK-Powered Agent**: Writes the code, checks the Proxmox cluster, realizes there is a conflict, fixes the code, and then triggers the deployment.
**The ADK is the engine** that moves this project from "AI-assisted" to "AI-driven."

![ADK Framework Logic](https://raw.githubusercontent.com/Benmeddour/ai-driven-infrastructure-resource-provisioning/main/diagrams/adk_framework_logic.png)

# ADK Architecture and Main Components

### The ADK Building Blocks
The ADK structure in our 8-layer model acts as the **Integration Layer**, sitting between the AI Models and the Automation tools:

### 1. Tools (The Capabilities)
In ADK, a "Tool" is a Python function decorated to be readable by the AI. In our project, these include:
*   `get_cluster_status()`: Interacts with Proxmox API via Python scripts.
*   `generate_terraform_file()`: Handles file I/O for HashiCorp HCL scripts.
*   `execute_ansible_playbook()`: Triggers post-provisioning configuration.

### 2. The Agent Definition
This is where we define the "persona" and the "mission" of the agent. Using ADK, we define:
*   **The System Instruction**: "You are a specialized Proxmox Architect capable of managing Ceph storage and VM lifecycles..."
*   **Allowed Tools**: Restricting the agent so the "Chat Validator" cannot accidentally trigger a "Delete VM" command.

##
### Key Abstractions
*   **The Orchestrator**: The logic that decides which agent speaks next in the multi-agent squadron.
*   **Tool Registry**: A central library where all available Proxmox and Terraform functions are stored for the agents to "borrow."
*   **Schema Validation**: ADK ensures that when an agent wants to create a VM, it provides all required variables (Node, ID, Storage) in the correct format before calling the API.

# How It Works (The ADK Lifecycle)
The ADK manages the "Reasoning Loop" of our agents through these steps:

1.  **Instruction Injection**:
    *   The ADK loads the specialized prompts for the **Manifest Generator**. It defines the "Rules of Engagement" for writing Terraform code.
2.  **Reasoning & Tool Selection**:
    *   The agent receives the user's request. It realizes it doesn't know the cluster state. It "calls" a tool via the ADK to fetch Proxmox data.
3.  **Observation**:
    *   The ADK executes the Python tool, retrieves the cluster JSON, and feeds it back into the Gemini model's context window.
4.  **Action Execution**:
    *   The model decides on the best configuration. The ADK facilitates the writing of the `.tf` file to the local directory.
5.  **Refinement Loop**:
    *   The ADK passes the generated file to the **Reviewer Agent**. If the Reviewer finds an error, the ADK manages the "re-prompting" until the code is corrected.

##
### Key Takeaways
Using the Google ADK ensures that:
*   **Safety**: Agents are constrained by the tools we provide them—they cannot take actions outside of their defined Python functions.
*   **Scalability**: Adding a new capability (e.g., managing Cloudflare DNS or S3 buckets) is as simple as adding a new tool to the ADK registry.
*   **Intelligence**: It leverages Gemini's native ability to understand context, knowing exactly when to fetch data and when to generate code.
Ultimately, the ADK is what makes our **Multi-Agent System** more than just a group of chatbots—it makes them a functional, automated workforce.

# References:
For more information on the framework used:
### Official Resources:
*   [Google AI Agent SDK (ADK) GitHub](https://github.com/google/ai-agent-sdk)
*   [Gemini Function Calling Guide](https://ai.google.dev/docs/function_calling)

### Project Implementation:
*   [Proxmox Tool Definitions in Python](https://github.com/Benmeddour/ai-driven-infrastructure-resource-provisioning/tree/main/ai_agent/Proxmox-Smart-Provisioning-Agent-withADK)
*   [Multi-Agent Workflow Diagrams](https://github.com/Benmeddour/ai-driven-infrastructure-resource-provisioning/tree/main/diagrams)