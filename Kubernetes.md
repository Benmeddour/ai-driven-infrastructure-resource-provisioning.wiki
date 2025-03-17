# Kubernetes Overview
### what is k8s?
**Kubernetes** (often abbreviated as **k8s**) is an open-source **container orchestration platform** originally developed by Google. It automates the deployment, scaling, and management of containerized applications across various environments, such as physical machines, virtual machines, cloud platforms, or hybrid setups. Kubernetes provides a robust framework for running distributed systems efficiently, ensuring high availability, scalability, and resilience.

### What problems does Kubernetes solve?
**K8s** was created to address the challenges of managing containerized applications, especially those built using microservices. It automates tasks like deploying, scaling, and maintaining apps across different environments. Kubernetes ensures high availability by automatically balancing traffic, restarting failed containers, and adjusting the number of containers based on demand. It also handles updates and rollbacks with minimal downtime, provides secure configuration management, and simplifies running applications across multiple clouds or hybrid environments.
### What features do orchestration tools offer?
An orchestration tool like Kubernetes offers key features such as container scheduling, automatic scaling, service discovery, load balancing, and health monitoring. It ensures efficient resource management, handles deployment and rollback processes, and enables secure management of configurations and secrets across environments. These features work together to provide high availability, resilience, and reliability for containerized applications, making it easier to manage complex distributed systems.

### Historical context for Kubernetes
Let's take a look at why Kubernetes is so useful by going back in time.
Before Kubernetes, running apps at scale was messy:
1. **Traditional Servers**: Apps ran directly on physical machines—hard to scale and update.
2. **Virtual Machines (VMs)**: Improved isolation but were resource-heavy.
3. **Containers**: Lightweight and portable, but managing thousands of them manually was impossible.  

**Kubernetes emerged as the solution** to automate container management, inspired by Google’s internal system, Borg. The figure below illustrates how containers revolutionized application deployment, with Kubernetes evolving to manage them at scale.

![Container evolution](https://kubernetes.io/images/docs/Container_Evolution.svg)


# Kubernetes Architecture and Main Components
### Kubernetes Cluster Basics
A Kubernetes cluster is like a team of robots working together:

![k8s cluster component example](https://kubernetes.io/images/docs/components-of-kubernetes.svg)

And it has two main "squadrons":  
### 1. Control Plane (The "Managers")  
Manages the cluster and ensures it matches your instructions:  
* [**API Server**](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver) 🚦: The "front desk" of Kubernetes. You (or your tools) talk to the cluster here.  
* [**Scheduler**](https://kubernetes.io/docs/concepts/architecture/#kube-scheduler) 📅: Decides where to run your apps (e.g., "Put this on Node 2!").  
* [**Controller Manager**](https://kubernetes.io/docs/concepts/architecture/#kube-controller-manager) 🔄: Makes sure the cluster is doing what you asked (e.g., restarting failed apps).  
* [**etcd**](https://kubernetes.io/docs/concepts/architecture/#etcd) 💾: A secure "notebook" storing all cluster data (settings, passwords, etc.).  

### 2. Worker Nodes (The "Workers")
Each node is a machine (physical/virtual) that runs your apps:  
* [**Kubelet**](https://kubernetes.io/docs/concepts/architecture/#kubelet) 🤖: The node’s "foreman." Ensures containers are running and healthy.
* [**kube-proxy**](https://kubernetes.io/docs/concepts/architecture/#kube-proxy) 🌐: Handles networking (like traffic rules) so Pods can communicate.
* [**Container Runtime**](https://kubernetes.io/docs/concepts/architecture/#container-runtime) 📦: Software (e.g., Docker) that actually runs containers.

##

### Key Abstractions (What You Interact With)
* [**Pod**](https://kubernetes.io/docs/concepts/workloads/pods/) 🛌: The smallest unit. A "room" where 1+ containers live (they share resources).
* [**Deployment**](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) 🔄: Manages Pods (e.g., "Run 3 copies of this app, and update them without downtime").
* [**Service**](https://kubernetes.io/docs/concepts/services-networking/service/) 🔗: A stable "phone number" for Pods (so other apps can find them).
* [**ConfigMap/Secret**](https://kubernetes.io/docs/concepts/configuration/secret/) 🔑: Store settings (e.g., database URLs) and secrets (e.g., passwords) safely.
* [**Persistent Volume**](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) 💿: Provides long-term storage for Pods (data survives Pod restarts).


## Add-Ons (Optional Helpers)
* [**DNS (CoreDNS)**](https://kubernetes.io/docs/concepts/architecture/#dns) 📡: Gives names to Services (e.g., `backend-service` → `backend.cluster.local`).
* [Ingress Controller](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) 🚪: Routes external traffic to your apps (like a website’s front door).
* [Dashboard](https://kubernetes.io/docs/concepts/architecture/#web-ui-dashboard) 📊: A web UI to view and manage your cluster.
* [CNI Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) 🌍: Manages networking between Pods (e.g., Calico, Flannel).

***

How It All Works
1. You tell the API Server what you want (e.g., "Run 5 copies of my app").

2. The Scheduler picks nodes for your Pods.

3. Kubelet on each node starts the containers.

4. kube-proxy sets up networking so Pods can talk.

5. The Controller Manager constantly checks if everything matches your request (and fixes issues).

and this figure shows how they work:
![more detail k8s cluster ex](https://kubernetes.io/images/docs/kubernetes-cluster-architecture.svg)
Kubernetes automates the boring stuff so your apps run smoothly, scale when busy, and heal if they crash. 🚀

For more information, you can visit the official: 
* [k8s concepts](https://kubernetes.io/docs/concepts/)
* [k8s Overview](https://kubernetes.io/docs/concepts/overview/)
* [k8s Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
* [k8s full course in Arabic](https://github.com/Benmeddour/PFE2025-RSD/blob/main/Kubernetes_full_course_in_arabic_by_Ahmed_Mohey.pdf)
and for those who likes videos: 
* [تعلم Kubernetes في 5 ساعات [دورة كاملة] - Learn Kubernetes in 5 hours [Full Course]](https://youtu.be/-LF0O8T5sOI)
* [

DZ

تخطي ارتباطات التنقل




إنشاء

1

الأفاتار
Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours]](https://youtu.be/X48VuDVv0do)


