# What's Terraform?
***Terraform*** is an infrastructure as code tool that lets you define both cloud and on-prem resources in human-readable configuration files that you can version, reuse, and share. You can then use a consistent workflow to provision and manage all of your infrastructure throughout its lifecycle. Terraform can manage low-level components like compute, storage, and networking resources, as well as high-level components like DNS entries and SaaS features. For more information, visit the official [Terraform](https://developer.hashicorp.com/terraform/intro) website.


# Why use Terraform? 
Setting up your infrastructure can be a pain. Sure, you might say it’s just one click to create a virtual machine (VM) in `Proxmox` using a template, but what if you need to deploy **dozens of VMs**, each with unique configurations, custom setups, and specific networking or storage requirements? Doing this manually is time-consuming, error-prone, and simply not scalable.

This is where Terraform shines. Terraform automates the entire process, allowing you to define your **infrastructure as code (IaC)** and deploy it consistently and reliably. Whether you’re managing a handful of VMs or an entire cluster, Terraform ensures that every resource is provisioned exactly as intended, every time.

# What Makes Terraform Special?
The true power of Terraform lies in its **plugin-based architecture**, which makes it an **elastic and extensible tool**. Plugins enable Terraform to integrate with virtually any infrastructure provider, service, or tool, making it a universal solution for infrastructure automation. Here’s why plugins are a game-changer:
 1. **Provider Plugins:**  Terraform uses provider plugins to interact with external APIs. For example:
* The `telmate/proxmox` plugin enables Terraform to manage `Proxmox` VMs, storage, and networks.
* The `aws` plugin allows Terraform to provision EC2 instances, S3 buckets, and more.
* The `kubernetes` plugin lets Terraform manage Kubernetes clusters and resources.
This means you can manage multi-cloud and hybrid infrastructure from a single Terraform configuration.
