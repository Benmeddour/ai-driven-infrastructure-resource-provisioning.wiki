## Introduction

Recently, especially after VMware discontinued its free ESXi hypervisor, many users and organizations have been exploring alternative virtualization platforms. Among the leading open-source options is **Proxmox VE (Virtual Environment)**, a powerful hypervisor platform for bare-metal virtualization.

Widely adopted in data centers, home labs, and research labs, Proxmox is known for its ease of use, comprehensive feature set, **scalability**, and free licensing model. The platform is mature and actively developed, continually incorporating advanced technologies to meet modern infrastructure demands. One such advanced capability is **Software-Defined Networking (SDN)**.

This document delves into Proxmox SDN, explaining what it is, its key components, primary use cases, and the benefits it provides.

## What is Proxmox SDN?

Proxmox SDN is a feature that enables advanced networking capabilities within the Proxmox VE ecosystem. It allows users to define and manage virtual networks, zones, and subnets, providing flexibility and **scalability** for modern infrastructure needs.

## Key Components

Proxmox SDN consists of several key components, including zones, virtual networks (VNets), subnets, controllers, IPAM, DNS, and DHCP integration. These components work together to provide a comprehensive software-defined networking solution.

![SDN Key Components](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_Key_Components.png)

## Support Status (as of Proxmox VE 8.1+)

- **Fully Supported:** Core SDN functionality, including VNet management and integration with the Proxmox VE stack.
- **Tech Preview:** IPAM (including DHCP management for guests), complex routing via FRRouting, and controller integration.

_(Note: SDN was experimental before Proxmox VE 8.1, but has matured significantly.)_

## Prerequisites

While SDN components are preloaded in Proxmox VE 8.1 and later, earlier versions (like 7.x) or upgrades from older versions might require manual installation of packages on **all nodes** in the cluster:

1.  **Ensure `ifupdown2` is installed** (Default since 7.0, but check if upgraded from older versions):
    ```bash
    apt update
    apt install ifupdown2
    ```
2.  **Install Core SDN Package (if needed):**
    ```bash
    apt update
    apt install libpve-network-perl
    ```
3.  **Update Network Interfaces:** Ensure the following line exists at the end of `/etc/network/interfaces` on all nodes:
    ```
    source /etc/network/interfaces.d/*
    ```
4.  **Install `dnsmasq` (Optional - for DHCP IPAM):**
    ```bash
    apt update
    apt install dnsmasq
    # Disable the default instance as Proxmox SDN manages it
    systemctl disable --now dnsmasq
    ```
5.  **Install FRRouting (Optional - for advanced routing like BGP EVPN):**
    ```bash
    apt update
    apt install frr-pythontools
    ```

## Configuration Overview & Technology

- **Configuration Location:** SDN configurations reside in `/etc/pve/sdn`, synchronized across the cluster via the Proxmox Cluster File System (pmxcfs).
- **Underlying Tech:** Proxmox SDN primarily uses standard Linux networking tools (like `ifupdown2`, `dnsmasq`, `frr`) to minimize external dependencies. Configurations are translated into the native formats for these tools.
- **Applying Changes:** Changes made in the GUI are staged first. They must be explicitly applied via the main SDN overview panel to become active cluster-wide. This allows bundling multiple changes into a single atomic update. The state is tracked in `.running-config` and `.version` files within `/etc/pve/sdn`.
- **GUI Sections:** Configuration is managed at the Datacenter level in the web UI:

  - **SDN:** Overview, status, and apply pending changes.
    ![SDN Overview](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_Overview.png)

  - **Zones:** Create and manage network zones.
    ![SDN Zone](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_Zone.png)

  - **VNets:** Create virtual network bridges and manage subnets.
    ![SDN VNets](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_VNets.png)

  - **Options (Controllers, DHCP, DNS):** Manage additional services.
    ![SND Options](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SND_Options.png)

  - **IPAM:** Manage IP address allocations and view mappings for the built-in PVE IPAM.
    ![SDN IPAM](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_IPAM.png)

  - **VNet Firewall:** Configure firewall rules specifically for individual VNets, controlling traffic flow in and out of the virtual network.
    ![SDN VNets Firewall](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_VNets_Firewall.png)

## Zone Types & Configuration Details

Proxmox SDN offers several zone types. Common options for all zones include restricting to specific `Nodes`, and optionally configuring `IPAM`, `DNS`, `ReverseDNS`, and `DNSZone`.

- **Simple:**
  - **Description:** Creates an isolated Layer 3 routed bridge (NAT) for simple network isolation. Not linked to a physical interface; traffic is node-local unless NAT/routing is configured.
  - **Use Case:** Basic isolation, NAT setups.
- **VLAN:**
  - **Description:** Uses traditional 802.1q VLAN tagging on an existing Linux or OVS bridge connected to a physical NIC. Allows segmenting traffic based on VLAN IDs defined in the VNet.
  - **Specific Options:** `Bridge` (the existing local bridge to use).
  - **Use Case:** Standard VLAN segmentation across nodes.
- **QinQ:**
  - **Description:** Implements stacked VLANs (IEEE 802.1ad). The Zone defines the outer "Service VLAN" tag; the VNet defines the inner tag. Requires switch support.
  - **Specific Options:** `Bridge`, `Service VLAN` (outer tag ID), `Service VLAN Protocol` (802.1q or 802.1ad), `MTU` (reduced by 4 bytes, e.g., 1496 for physical 1500).
  - **Use Case:** Service provider scenarios, complex VLAN hierarchies.
- **VXLAN:**
  - **Description:** Creates a Layer 2 overlay network using UDP tunnels (default port 4789) over an existing IP network (underlay). Enables stretching networks across different physical locations or clusters. Does _not_ provide encryption by itself (use VPNs for security over public networks).
  - **Specific Options:** `Peers Address List` (IPs of all participating nodes), `MTU` (reduced by 50 bytes, e.g., 1450 for physical 1500).
  - **Use Case:** Overlay networks, connecting networks across locations.
- **EVPN (BGP EVPN):**
  - **Description:** A more advanced Layer 3 overlay network using VXLAN tunnels and BGP (via FRR) for routing control. Supports anycast IPs/MACs on VNets. Allows complex routing, often used with Controllers.
  - **Specific Options:** `VRF VXLANID` (for routing interconnect), `Controller` (EVPN controller instance), `VNet MAC Address` (anycast MAC), `Exit Nodes` (gateways to external network), `Primary Exit Node` (forces traffic through one exit node), `Exit Nodes Local Routing` (allow exit node to reach local VM services), `Advertise Subnets`, `Disable ARP ND Suppression` (for floating IPs), `Route-target Import` (for external EVPN interconnects), `MTU` (reduced by 50 bytes, default 1450).
  - **Use Case:** Scalable L3 overlays, multi-cluster networking, advanced routing.

![SDN Zone Types](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/SDN_Zone_Types.webp)

## VNets & Subnets

- **VNets (Virtual Networks):**
  - Represent a virtual network bridge within a specific Zone.
  - Created via the GUI, resulting in a local network interface (e.g., `vethX`, `vmbrX`) on each participating node.
  - Guests connect their virtual NICs to these VNet interfaces.
  - **Configuration:** `ID` (short identifier), `Comment`, `Zone` (link to parent zone), `Tag` (VLAN ID or VXLAN VNI), `VLAN Aware` (allow guest VLAN tagging), `Isolate Ports` (prevents direct guest-to-guest traffic on the same host bridge).
  ![Configuring the new VNet in Proxmox SDN](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/Configuring_the_new_VNet_in_Proxmox_SDN.webp)

- **Subnets:**
  - Define an IP address range (CIDR notation) within a VNet.
  - Used for IP address assignment validation, routing/gateway configuration in L3 zones (Simple, EVPN), enabling SNAT, and integration with IPAM/DNS/DHCP.
  - **Configuration:** `ID` (CIDR, e.g., 192.168.1.0/24), `Gateway` (IP assigned to VNet bridge in L3 zones), `SNAT` (enable NAT for outbound traffic), `DNSZone Prefix`.
  ![Creating a new subnet](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/Creating_a_new_subnet.webp)

## Controllers (for EVPN/BGP/ISIS)

Controllers manage the control plane for advanced zones like EVPN, typically using FRRouting.

![Looking at controllers and options available in Proxmox SDN](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/Looking_at_controllers_and_options_available_in_Proxmox_SDN.webp)

- **EVPN Controller:** Configures FRR for EVPN zones. Requires `frr` and `frr-pythontools` installed. Options include `ASN#` (BGP Autonomous System Number, use private range), `Peers` (IP list of participating nodes).
- **BGP Controller:** Configures FRR for general BGP peering, potentially exporting EVPN routes externally or defining different ASNs per node (EBGP). Options include `Node`, `ASN#`, `Peer` list, `EBGP` flag, `Loopback Interface`, `ebgp-mutltihop`, `bgp-multipath-as-path-relax`.
- **ISIS Controller:** Configures FRR to export EVPN routes into an ISIS routing domain. Options include `Node`, `Domain`, `Network Entity Title`, `Interfaces`, `Loopback`.

## IPAM (IP Address Management)

IPAM tools manage IP address allocation within SDN subnets. A single IPAM instance can serve multiple zones.

- **PVE IPAM (Built-in):** Default IPAM. Manages IP mappings, viewable/editable in the Datacenter -> SDN -> IPAM panel. Integrates with DHCP; allows creating/editing static DHCP leases.
- **NetBox IPAM Plugin:** Integrates with NetBox (open-source IPAM/DCIM). Requires NetBox `URL` and API `Token`.
- **phpIPAM Plugin:** Integrates with phpIPAM. Requires phpIPAM `URL`, API `Token`, and `Section` ID.

## DNS Integration

DNS plugins register guest hostnames and IPs with a DNS server. Associated with one or more zones.

- **PowerDNS Plugin:** Integrates with PowerDNS authoritative server via its API. Requires PowerDNS API `url`, API `key`, and optionally default `ttl`.

## DHCP Integration

Provides automatic DHCP services for subnets within a zone. Currently uses `dnsmasq` as the backend and requires it to be installed. Works in conjunction with an IPAM plugin.

- **Configuration:** Enabled via Zone settings (currently only supported for Simple Zones). DHCP ranges are configured per Subnet. A gateway must also be configured for the subnet.

![Enabling automatic DHCP](https://github.com/Benmeddour/PFE2025-RSD/blob/main/images/proxmox/SDN/Enabling_automatic_DHCP.webp)

- **Operation:** When a VM/CT NIC is added to a VNet in a DHCP-enabled zone, an IP is allocated from the configured range via the IPAM plugin. A mapping (MAC <-> IP) is created for `dnsmasq`. Leases are stored in `/var/lib/misc/dnsmasq.<zone>.leases`. Configuration files are auto-generated in `/etc/dnsmasq.d/<zone>/`. Custom configurations can be added (e.g., `90-custom.conf`).



## Use Cases

Proxmox SDN is suitable for various use cases, including isolated networks for testing, multi-tenant environments, scalable overlays for distributed systems, and advanced routing scenarios.

## Example: Simple Zone Configuration

This example creates a basic isolated network with automatic DHCP using the 'Simple' zone type (based on the #fetch guide):

1.  **Create Simple Zone:**
    - Navigate to `Datacenter -> SDN -> Zones -> Add`.
    - Select Type: `Simple`.
    - Give it an `ID` (e.g., `simplezone`).
    - Optionally enable `DHCP` in Advanced options if you installed `dnsmasq` and want automatic IP assignment.
    - Select the `Nodes` where this zone should be active.
    - Click `Create`.
2.  **Create VNet:**
    - Navigate to `Datacenter -> SDN -> VNets -> Create`.
    - Select the `Zone` created above (`simplezone`).
    - Give it an `ID` (e.g., `vnet10`).
    - Click `Create`. (No Tag/VLAN ID needed for Simple zone).
3.  **Create Subnet and DHCP Range:**
    - Select the newly created VNet (`vnet10`).
    - Go to the `Subnets` tab below and click `Create`.
    - Enter the `Subnet` in CIDR notation (e.g., `10.10.10.0/24`).
    - Enter the `Gateway` IP (e.g., `10.10.10.1`). The Proxmox host will use this IP on the VNet bridge.
    - Check `SNAT` if you want VMs on this network to reach external networks via the host's IP.
    - If DHCP was enabled for the zone, go to the `DHCP Ranges` tab and `Add` a range (e.g., Start: `10.10.10.100`, End: `10.10.10.200`).
    - Click `Create`.
4.  **Apply Configuration:**
    - Navigate to `Datacenter -> SDN`.
    - Review the pending changes.
    - Click `Apply Configuration`.
5.  **Connect VM/CT:**
    - When creating or editing a VM/CT, select the VNet (`vnet10`) for its network interface.
    - If DHCP is configured, the guest should automatically obtain an IP from the specified range.

For more details about creating a Simple Zone, you can visit: [Proxmox SDN Configuration Simple zone Step-by-Step](https://www.virtualizationhowto.com/2024/03/proxmox-sdn-configuration-step-by-step/)

## Comparison with VMware NSX

Proxmox SDN provides a free and open-source alternative to VMware NSX, offering similar capabilities for software-defined networking. While NSX is a commercial product with extensive enterprise features, Proxmox SDN focuses on simplicity, flexibility, and integration within the Proxmox VE ecosystem.

## Summary

Proxmox VE's Software-Defined Networking (SDN) offers a powerful and flexible way to manage complex virtual network configurations directly within the Proxmox environment. By abstracting the physical network, SDN enables the creation of isolated networks, overlay networks (like VXLAN and EVPN), and automated network provisioning through various zone types. While some advanced features like IPAM/DHCP and FRRouting integration are still in tech preview (as of Proxmox VE 8.1+), the core SDN functionality is fully supported and provides a robust, open-source solution for enhancing network management in virtualized environments.

## References

**Official Documentation**
*   [Proxmox VE Administration Guide - Chapter 12: Software-Defined Network](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_sdn) (Based on the provided `Chapter 12.txt`)

**Articles**
*   [Virtualization HowTo - Proxmox SDN Configuration Simple zone Step-by-Step](https://www.virtualizationhowto.com/2024/03/proxmox-sdn-configuration-step-by-step/)
*   [Setting Up Software-Defined Networking (SDN) in Proxmox 8.1](https://medium.com/@adaml.poniatowski/setting-up-software-defined-networking-sdn-in-proxmox-8-1-a795d2e0c5f1)

**Videos**
*   [Proxmox VE SDN Introduction](https://youtu.be/PyJXRwqg494)
*   [Software Defined Network Guide - SDN - How To Create](https://youtu.be/UZ9mfxNMyHw)
*   [Software-Defined Network (SDN) Setup in Proxmox](https://youtu.be/gYSxGCiLeto)
*   [Comprehensive Guide to Configuring Software-Defined Networking (SDN) in Proxmox VE](https://youtu.be/tzGaKtJ4WXo)

