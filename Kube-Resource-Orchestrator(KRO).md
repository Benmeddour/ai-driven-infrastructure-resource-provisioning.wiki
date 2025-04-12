## Introduction
Deploying and managing modern Kubernetes applications can be complex. Defining the relationships and dependencies between multiple resources like Pods, Services, Deployments, and CRDs is often time-consuming and error-prone, especially at scale.

**Kro (Kube Resource Orchestrator)** is an open-source Kubernetes controller designed to simplify this process. Developed collaboratively by AWS and Google Cloud, Kro enables a more declarative, modular, and flexible approach to defining and deploying Kubernetes applications.

## What's Kube Resource Orchestrator(KRO)
**Kro** is a Kubernetes controller that uses [**Custom Resource Definitions (CRDs)**](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) to orchestrate multiple Kubernetes resources as a single unit. At its core, Kro acts as an **application orchestrator** that enables users to declare their applications using high-level YAML specs, which Kro then interprets and translates into Kubernetes-native resources.
## How Kro Simplifies the Developer Experience
Kro removes much of the manual work involved in managing Kubernetes resources. Instead of writing and maintaining multiple YAML files for Deployments, Services, Ingresses, and other components, developers simply define their application in a single **Kro specification**.

This high-level spec describes the application’s desired state, and **Kro handles the rest—creating** and managing all the necessary Kubernetes resources behind the scenes.

![kro how it work in high level abstraction](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_oVHxwcn.max-1200x1200.jpg)
**Figure 1: Kro Architecture – High-level Overview**

Developers interact with Kro using a simple, declarative YAML. Kro then interprets this spec and creates all the required resources, including native Kubernetes objects and CRDs. This makes application delivery faster, more reliable, and consistent across environments.
## How does kro work?
### Developer interface
When the end user applies a YAML spec to the cluster using the **Custom API**, the API creates a set of resources within the cluster. These resources can include both **native Kubernetes** resources and any C**ustom Resource Definitions (CRDs)** installed in the cluster. Some of these resources may create additional resources outside of your cluster.

![Fugure 2: End user interface - Custom API](https://kro.run/assets/images/KRO-Dev-Interface-fd5678326238378842cdac2fc5861848.png)  
   **Fugure 2: End user interface - Custom API**

### ResourceGraphDefinition
When you install **Kro** in your cluster, it installs a Custom Resource Definition (CRD) called **ResourceGraphDefinition (RG)**. The **Platform, Security**, and **Compliance** teams can collaborate to create custom APIs by defining Custom Resources for the ResourceGraphDefinition CRD.

![Fugure 3: ResourceGraphDefinition (RG) - Platform Team Interface](https://kro.run/assets/images/KRO-Platform-Team-b03b6c07257680295eebfd9f61dc22c5.png)
**Fugure 3: ResourceGraphDefinition (RG) - Platform Team Interface**

### ResourceGraphDefinition Instance
Developer teams can create multiple instances of the **Application Stack**, each tailored to their specific requirements. As shown, **Dev Team A** and **Dev Team B** have both instantiated their own Application Stacks. While the underlying resources are similar, **Dev Team A** has chosen to expose their service externally, leveraging the Ingress option, while **Dev Team B** has opted to keep their service internal to the cluster. This flexibility allows each development team to customize their application stack based on their specific requirements.

![Fugure 4: ResourceGraphDefinition Instance (RGI)](https://kro.run/assets/images/KRO-Instance-3ca3c95acf4a6b41a3cc2563ac2acbcb.png)
**Fugure 4: ResourceGraphDefinition Instance (RGI)**

## Why Kro and What Makes It the Killer of Other Tools
Traditional tools like **Helm, Kustomize**, and custom [**Operators**](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) simplify Kubernetes, but each has limitations. **Kro** combines their strengths into a single, declarative, controller-based approach that simplifies development, governance, and automation.
### Manage Any Group of Resources as One Unit
With Kro, platform teams can define app stacks once, and developers can deploy and manage them as a single unit. This includes everything the app needs—deployments, services, configs, and more.
### Collaborate Across Teams
Kro makes it easy for **Platform, Security**, and **Compliance** teams to work together. They can build safe and reusable APIs for developers, so apps stay secure and compliant without adding extra work.
### Standardize
Using Kro, teams can enforce best practices across all environments. This helps every app meet the same standards—making things more consistent and easier to manage.
### Why Kro Stands Out
Why Kro Stands Out
* ✅ **No coding**– just use YAML, no Go required

* ✅ **Keeps apps in sync**– built-in reconciliation

* ✅ **Understands dependencies**– no need for extra templating

* ✅ **Live config references**– use live Secrets or ConfigMaps

* ✅ **Reusable APIs**– platform teams create, dev teams use

* ✅ **Flexible + Secure**– devs customize without breaking rules

### In Short
Kro simplifies Kubernetes for everyone—from platform teams to developers—making it a smart and modern alternative to Helm, Kustomize, and Operators.

## Example use cases
Below, you’ll find some examples of kro being used with Google Cloud. You can find additional examples on the [kro website](https://kro.run/).
### 🚀 Example 1: Self-Service GKE Cluster Creation
A platform team wants to let users create **GKE clusters** without dealing with all the details.
* They define a `GKECluster` CRD using Kro.
* Behind the scenes, it handles things like node pools, IAM roles, and policies.
* Users just fill in a few fields: cluster name, size, location.

**Result**: Fast, self-service cluster creation—secure and consistent.

![GKE Cluster Creation](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_USrR93Y.max-1600x1600.jpg)

### Example 2: Web App Deployment
A DevOps engineer wants to make it easy to deploy a full web app.

* They create a `WebApp` CRD with Kro.

* It includes everything: deployments, services, storage, monitoring.

* Developers only set what’s needed—like app name or version.

**Result**: One simple spec = full app environment, ready to go.

![Web App Deployment](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_xKqAYzs.max-1600x1600.jpg)

## References
### Official
* [kro Website](https://kro.run/)
* [kro Documentation](https://kro.run/docs/overview)
### Blogs
* [Simplify the developer experience on Kubernetes with KRO – Google](https://cloud.google.com/blog/products/containers-kubernetes/introducing-kube-resource-orchestrator)
* [Introducing kro: Kube Resource Orchestrator – AWS](https://aws.amazon.com/blogs/opensource/introducing-open-source-kro-kube-resource-orchestrator/)
* [Introducing Kube Resource Orchestrator (KRO)](https://platformengineering.org/blog/introducing-kubernetes-resource-orchestrator-kro)
### Videos
* [Kro Explained | Kubernetes Resource Orchestrator | Simplify K8s APIs](https://youtu.be/WXFMElZGfdI)
* ["KRO" Kubernetes Resource Orchestrator - FULL DEMO - The End of Helm & Kustomize?](https://youtu.be/oCGHDbARTg0)
* [Introducing Kubernetes Resource Orchestrator (KRO)](https://youtu.be/0kCeqRMO7aU)
