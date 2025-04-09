# Introduction
Deploying applications to Kubernetes – the powerful and popular container-orchestration system – can be complex. Setting up a single application often involves creating multiple interdependent Kubernetes resources such as **Pods**, **Services**, **Deployments**, and **ReplicaSets**, each requiring detailed YAML manifest files.

**Helm** simplifies this process. As the package manager for Kubernetes, Helm enables developers and operators to more easily package, configure, and deploy applications and services onto Kubernetes clusters.



# What is Helm?
**Helm** is a package manager for Kubernetes that streamlines the deployment and management of applications and their dependencies. It uses **"Charts"** — bundles of predefined Kubernetes resources — to define, install, and upgrade applications in a consistent and repeatable way.

Helm provides:
- A simple **CLI** for interacting with Kubernetes
- Support for **versioning** and **rollback** of releases
- Integration with **chart repositories** for easy sharing and reuse of charts

With Helm, deploying even complex applications becomes much more manageable.



# How Does Helm Work?
In earlier versions, Helm had two main components:
- **Helm CLI** (client-side tool)
- **Tiller** (server-side component)

With the release of **Helm 3**, Tiller was removed to improve **security** and simplify the architecture. Now, Helm relies solely on the **CLI** to interact with the Kubernetes API server.

**Workflow Overview:**
1. The user runs a command via the Helm CLI.
2. Helm fetches the desired **chart** (either local or from a repository).
3. The chart templates are rendered into Kubernetes YAML manifests.
4. These manifests are applied to the cluster using the Kubernetes API.

Helm also tracks each release, making **upgrades**, **rollbacks**, and **uninstalls** easy.

![Helm Architecture](https://media.geeksforgeeks.org/wp-content/uploads/20230317133926/Helm-2.png)



# Why Use Helm in Kubernetes?
Helm provides several powerful benefits:

### ✅ Simplifies Deployment
By using reusable, pre-configured **charts**, Helm reduces the manual effort of defining YAML files and ensures best practices are followed.

### ✅ Version Control and Rollbacks
Helm keeps track of versions for each release, allowing quick rollbacks in case of failure or bugs.

### ✅ Consistency Across Environments
Teams can standardize their deployments, reduce configuration drift, and improve operational efficiency.

### ✅ Reusability and Collaboration
Helm charts can be easily shared within and between teams via repositories, promoting collaboration and faster onboarding.



# Using Helm: Basic Commands
Here is a basic workflow to get started with Helm:

```bash
# Create a new Helm chart
helm create my-chart

# Package your chart
tar -czvf my-chart-0.1.0.tgz my-chart/

# Push to a chart repository (requires plugin)
helm push my-chart-0.1.0.tgz oci://my-registry.io/helm

# Search for charts
helm search repo nginx

# Install a chart
helm install my-release my-chart/

# Upgrade a release
helm upgrade my-release my-chart/

# Rollback a release
helm rollback my-release 1

# Uninstall a release
helm uninstall my-release
```



# References

### Official
- [Helm Website](https://helm.sh/)
- [Helm Documentation](https://helm.sh/docs/)

### Blogs
- [Intro to Helm – DigitalOcean](https://www.digitalocean.com/community/tutorials/an-introduction-to-helm-the-package-manager-for-kubernetes)
- [Helm Basics – Codefresh](https://codefresh.io/learn/kubernetes-management/kubernetes-helm/#:~:text=Quick%20Tutorial%3A%20Getting%20Started%20With%20Helm%20in%20Kubernetes,...%204%20Step%204%3A%20Managing%20Helm%20Releases%20)
- [Helm 101 – GeeksforGeeks](https://www.geeksforgeeks.org/helm-101-an-introduction-to-package-manager-for-kubernetes/)

### Videos
- [Helm Mini Course](https://www.youtube.com/watch?v=x77NzZxj670&list=PLSwo-wAGP1b8svO5fbAr7ko2Buz6GuH1g)
- [What is Helm?](https://www.youtube.com/watch?v=fy8SHvNZGeE&pp=ygUEaGVsbQ%3D%3D)
- [Helm Tutorial](https://youtu.be/zka4lJbA-y4)

