# What's Terraform?
***Terraform*** is an infrastructure as code tool that lets you define both cloud and on-prem resources in human-readable configuration files that you can version, reuse, and share. You can then use a consistent workflow to provision and manage all of your infrastructure throughout its lifecycle. Terraform can manage low-level components like compute, storage, and networking resources, as well as high-level components like DNS entries and SaaS features. For more information, visit the official **[Terraform](https://developer.hashicorp.com/terraform/intro)** website.


# Why use Terraform? 
Setting up your infrastructure can be a pain. Sure, you might say it’s just one click to create a virtual machine (VM) in Proxmox using a template, but what if you need to deploy **dozens of VMs**, each with unique configurations, custom setups, and specific networking or storage requirements? Doing this manually is time-consuming, error-prone, and simply not scalable.

This is where Terraform shines. Terraform automates the entire process, allowing you to define your **infrastructure as code (IaC)** and deploy it consistently and reliably. Whether you’re managing a handful of VMs or an entire cluster, Terraform ensures that every resource is provisioned exactly as intended, every time.

# What Makes Terraform Special?
The true power of Terraform lies in its **plugin-based architecture**, which makes it an **elastic and extensible tool**. Plugins enable Terraform to integrate with virtually any infrastructure provider, service, or tool, making it a universal solution for infrastructure automation. Here’s why plugins are a game-changer:
 1. **Provider Plugins:**  
     Terraform uses provider plugins to interact with external APIs. For example:
       * The `telmate/proxmox` plugin enables Terraform to manage `Proxmox` VMs, storage, and networks.
       * The `aws` plugin allows Terraform to provision EC2 instances, S3 buckets, and more.
       * The `kubernetes` plugin lets Terraform manage Kubernetes clusters and resources.
     
     This means you can manage **multi-cloud and hybrid infrastructure** from a single Terraform configuration.
 2. **Custom Plugins:**  
     If a provider plugin doesn’t exist for your specific use case, you can develop your own. _Terraform’s plugin SDK_ makes it easy to create custom providers, enabling you to automate any API-driven system.

 3. **Modularity:**  
     Plugins are loaded dynamically, so you only need to include the ones you need. This keeps Terraform lightweight and efficient.

 4. **Versioning and Updates:**  
     Plugins are versioned independently of Terraform itself. This means you can update a provider (e.g., `telmate/proxmox`) without waiting for a new Terraform release.

# Terraform + Cloud-Init: A Powerful Combo
While Terraform handles the provisioning of VMs, **[Cloud-Init](https://github.com/Benmeddour/PFE2025-RSD/wiki/Cloud%E2%80%90Init)** takes care of the post-deployment customization. For example, you can use Cloud-Init to:
* Set up users and SSH keys.
* Install software packages.
* Configure network settings.
* Run custom scripts.

This combination ensures that your VMs are not only provisioned but also fully configured and ready to use immediately after deployment.

#Why Terraform is a Game-Changer
* **Automation**: Replace manual processes with automated workflows.
* **Scalability**: Deploy and manage hundreds of VMs with ease.
* **Flexibility**: Customize each VM to meet specific requirements.
* **Consistency**: Ensure identical setups across environments.
* **Cost Efficiency**: Optimize resource usage and avoid overprovisioning.

# Example: Proxmox Plugin in Action
Below is an example Terraform script that provisions a VM in Proxmox using the `telmate/proxmox` provider. This script demonstrates how to create a VM with specific configurations, including Cloud-Init for post-deployment customization.
```hcl
# provider sepecification 
terraform {
  required_version = ">= 0.14"
  required_providers {
    proxmox = {
      source  = "telmate/proxmox"
      version = ">=3.0.1-rc6"
    }
  }
}

provider "proxmox" {
  pm_api_url          = "https://192.168.253.179:8006/api2/json" # Proxmox API endpoint
  pm_api_token_id     = "terraform@pam!terraformAPI" # API token ID
  pm_api_token_secret = "68e2fe93-34a7-44e0-bc03-f6684f1d8e69" # API token secret
  pm_tls_insecure     = true # Allow insecure connections

}

resource "proxmox_vm_qemu" "vm_terraform" {
  count       = 1
  vmid        = 107
  name        = "vm-terraform1"
  target_node = "pmox01"        # Target Proxmox node
  clone       = "k8s-template"  # Template to clone from
  full_clone  = true            # Create a full clone
  agent       = 1               # Enable QEMU guest agent
  cores       = 1               # Number of CPU cores
  sockets     = 1               # Number of CPU sockets
  memory      = 1024            # Memory in MB
  cpu_type    = "host"          # CPU type
  numa        = false           # Disable NUMA
  scsihw      = "virtio-scsi-pci" # SCSI controller type
  os_type     = "cloud-init"    # Use Cloud-Init for OS configuration

  # Serial console configuration
  serial {
    id = 0
  }

  # Disk configuration
  disks {
    scsi {
      scsi0 {
        disk {
          size    = 16          # Disk size in GB
          storage = "local-lvm" # Storage pool
          discard = false       # Disable discard
        }
      }
    }
    ide {
      ide0 {
        cloudinit {
          storage = "local-lvm" # Storage pool for Cloud-Init
        }
      }
      ide2 {
        cdrom {}                # Empty CD-ROM drive
      }
    }
  }

  # Network configuration
  network {
    id        = 0
    model     = "virtio"    # Network model
    bridge    = "vmbr0"     # Network bridge
    firewall  = false       # Disable firewall
    link_down = false       # Keep link up
  }

  # Cloud-Init configuration
  ipconfig0 = "ip=dhcp"     # Use DHCP for IP configuration

  # SSH keys for Cloud-Init
  sshkeys = <<EOF
  ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP8mGrP9ceX0JmrTXkVp7x/nsaLiyxPF68paem0zOu55 admin-ubt
  EOF
}
```
For more details about the `telmate/proxmox` provider, check out the official documentation here: [Telmate/Proxmox Documentation](https://github.com/Telmate/terraform-provider-proxmox/tree/master/docs/guides). 

Also, there are other Proxmox providers you can explore, such as the [BGP/Proxmox Provider](https://github.com/bpg/terraform-provider-proxmox). I found the `telmate/proxmox` provider helpful for my first try, but feel free to experiment with others to find the one that best suits your needs.

# To Summarize 
**Terraform** is a powerful tool that transforms infrastructure management from a tedious, error-prone task into a streamlined, automated process. Its **plugin-based** architecture makes it highly flexible and extensible, enabling integration with a wide range of providers and tools. When combined with **Proxmox** and **Cloud-Init**, Terraform becomes an indispensable solution for **automated and scalable infrastructure deployment**.

Whether you’re managing a single VM or an entire cluster, Terraform ensures that your infrastructure is consistent, scalable, and easy to manage. By leveraging its capabilities, you can focus on building and innovating, rather than manually configuring resources.
***
# References
**vidioes:**
* [Terraform Explained](https://youtu.be/HmxkYNv1ksg)
* [Terraform explained in 15 mins | Terraform Tutorial for Beginners](https://youtu.be/l5k1ai_GBDE) or this [What is infrastructure as code? // Terraform Tutorial](https://youtu.be/fEIIxZUf4co)
* [Automate Homelab Deployment With Terraform & Proxmox](https://www.youtube.com/watch?v=ZGWn6xREdDE)
* [Provisioning Virtual Machines in Proxmox with Terraform – Full Walkthrough](https://www.youtube.com/watch?v=1kFBk0ePtxo&ab_channel=LearnLinuxTV)
* [Create VMs on Proxmox in Seconds!](https://www.youtube.com/watch?v=1nf3WOEFq1Y&t=180s)


**Blogs:** 
* [How to Deploy VMs in Proxmox with Terraform](https://austinsnerdythings.com/2021/09/01/how-to-deploy-vms-in-proxmox-with-terraform/)
* [Automate VM Provisioning Using Terraform](https://phiptech.com/automate-vm-provisioning-using-terraform/)
* [Using Terraform with Proxmox](https://tcude.net/using-terraform-with-proxmox/)
* [How to use Terraform and Proxmox to Deploy a VM](https://spacelift.io/blog/terraform-proxmox-provider)
* [use Terraform to automatically provision VMs on Proxmox - here's how](https://www.xda-developers.com/use-terraform-with-proxmox/)
* [Deploying Proxmox resources with Terraform](https://medium.com/@dcyberguy6/deploying-proxmox-resources-with-terraform-22367efcded7)

