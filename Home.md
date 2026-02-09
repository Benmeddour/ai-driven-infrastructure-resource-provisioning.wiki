# Welcome to the ai-driven-infrastructure-resource-provisioning Wiki
### What is this project about?
This project, **"AI-Driven Infrastructure Automation for Proxmox,"** is a Master's Thesis research initiative (Academic Year 2024–2025). It explores the integration of **Multi-Agent AI Systems** with **Infrastructure as Code (IaC)** to automate the lifecycle of virtualized environments. 

By leveraging the **Google Agent Development Kit (ADK)** and the **Gemini 2.5 Pro** model, the system interprets natural language intent to provision, configure, and monitor resources on a Proxmox VE cluster.

### How is the documentation structured?
To manage the complexity of modern datacenters, this wiki is organized according to an **8-Layer Architecture**. Each layer represents a critical component of the stack, from the AI "Brain" down to the bare-metal storage and networking.

---

# 🏗️ The 8-Layer Knowledge Base

## 🧠 Layer 1: AI Intelligence & Logic
The "Brain" of the system that handles reasoning, validation, and manifest generation.
*   **[AI Agent](AI-Agent)**: Overview of the Multi-Agent System (MAS) and autonomous logic.
*   **[Google Agent Development Kit (ADK)](./wiki/Google-Agent-Development-Kit-(ADK))**: The framework used to build and orchestrate our AI agents.
*   **[Imperative vs. Declarative Programming](./Imperative-vs-Declarative-Programming)**: Understanding the shift from "How" to "What" in automation.

## ☁️ Layer 2 & 3: Virtualization & Storage
The physical and virtual foundations of the cluster.
*   **[Proxmox SDN: Advanced Virtual Networking](Proxmox-SDN:-The-Comprehensive-Guide-to-Advanced-Virtual-Networking)**: Guide to software-defined networking in Proxmox.
*   **[Ceph Distributed Storage](./Ceph)**: Deep dive into the hyper-converged, self-healing storage layer.
*   **[Packer & Cloud-Init](./Packer-and-Cloud%E2%80%90Init:-Revolutionizing-Template-Creation-for-Scalable,-Seamless-Deployments)**: Revolutionizing VM template creation for rapid, repeatable deployments.

## 🎡 Layer 4 & 5: Orchestration & Automation
The tools used to manage containers and provision resources.
*   **[Kubernetes (K8s)](./Kubernetes)**: The core container orchestration engine.
*   **[Helm](./Helm)**: The package manager for Kubernetes applications.
*   **[Kube Resource Orchestrator (KRO)](./Kube-Resource-Orchestrator(KRO))**: Advanced resource management within K8s.
*   **[Talos Linux](./Talos-Linux)**: The modern, secure, and immutable OS for Kubernetes.
*   **[Terraform](./Terraform)**: The primary IaC tool used for provisioning resources.

## 🛡️ Layer 6: Networking & Security
Securing the perimeter and managing traffic flow.
*   **[pfSense vs. OPNsense](./pfSense-vs.-OPNsense:-A-Comparison-of-Open%E2%80%90Source-Firewalls)**: Comparison of open-source firewalls used in the stack.

## 📊 Layer 7 & 8: Monitoring & Management
*   **[Documentation in IT](./Documentation-in-IT)**: Best practices for technical documentation standards.
*   **Monitoring**: (Coming Soon) Integration of Prometheus and Grafana.

---

# 🚀 Getting Started
### Where should I begin?
1.  **For AI Enthusiasts**: Start with the **[AI Agent](./AI-Agent)** page to understand how Gemini 2.5 Pro manages the cluster.
2.  **For DevOps Engineers**: Head to the **[Terraform](./Terraform)** and **[Packer](./Packer-and-Cloud%E2%80%90Init:-Revolutionizing-Template-Creation-for-Scalable,-Seamless-Deployments)** sections.
3.  **For SysAdmins**: Review the **[Ceph](./Ceph)** and **[Proxmox SDN](./Proxmox-SDN:-The-Comprehensive-Guide-to-Advanced-Virtual-Networking)** guides.

##
### Project Mission Statement
> *"To bridge the gap between human intent and machine execution through autonomous AI orchestration, ensuring infrastructure is scalable, self-healing, and intelligently provisioned."*

---
**Maintained by:** [Benmeddour](https://github.com/Benmeddour)  
**Academic Year:** 2024–2025  
**Research Topic:** AI-Driven Infrastructure Resource Provisioning 

# References:
*   [Main Repository](https://github.com/Benmeddour/ai-driven-infrastructure-resource-provisioning)
*   [Thesis Documents](./Documentation-in-IT)