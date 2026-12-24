# 1. Build the honeypot

[Home](../README.md) | [Next: Connect Microsoft Sentinel](02-connect-sentinel.md)

The goal is a Windows machine that anyone on the internet can reach.

## Create the resource group and virtual network

After signing up for a free Azure subscription, I created a resource group called `RG-SOC-Lab` to hold every resource, so the whole lab can be deleted in one go.

I then created a virtual network, `Vnet-1`, in East US.

![Virtual network basics](../images/01-vnet-basics.png)

It uses the address space `10.0.0.0/16` with one `/24` subnet named `default`.

![Virtual network IP addressing](../images/02-vnet-ip-addressing.png)

Azure Bastion and Azure Firewall stay disabled, since the VM is meant to be exposed.

![Virtual network validation passed](../images/03-vnet-review-create.png)

![Vnet-1 in the resource group](../images/04-resource-group-with-vnet.png)

## Create the virtual machine

I first started a VM in East US.

![First VM attempt in East US](../images/05-vm-basics-first-attempt.png)

The VM I deployed was `NURALNG-1`, in **East US 2**, availability zone 3. The name doesn't give away that it's a honeypot. Azure warns that RDP is open to the internet, which is what this lab needs.

![VM review and create](../images/06-vm-review-create.png)

> [!NOTE]
> A VM can only join a virtual network in its own region. `Vnet-1` is in East US and the VM is in East US 2, so the VM uses a second network, `NURALNG-1-vnet`. To avoid the extra network, choose the VM's region before you create the virtual network.

The resource group now holds the VM, its public IP, NSG, network interface, disk and both virtual networks.

![Resource group after creating the VM](../images/07-resource-group-after-vm.png)

## Open the network security group

The NSG is the cloud firewall in front of the VM. I left only the built-in rules, which Azure doesn't let you delete, and added one inbound rule that allows everything:

| Setting | Value |
|---|---|
| Source | Any |
| Source port ranges | `*` |
| Destination | Any |
| Destination port ranges | `*` |
| Protocol | Any |
| Action | Allow |
| Priority | 100 |

![Adding the inbound rule](../images/08-nsg-add-inbound-rule.png)

NSG rules run from the lowest priority number to the highest, so rule 100 takes effect before the built-in `DenyAllInBound` rule at 65500.

![Allow-all rule in place](../images/09-nsg-allow-all-rule.png)

## Connect over RDP

The VM's overview page shows its public IP address and operating system, Windows Server 2025 Datacenter.

![VM overview](../images/10-vm-overview.png)

I connected with Remote Desktop using that IP. On a Mac, use Microsoft's remote desktop client.

![Remote Desktop connection](../images/11-rdp-connect.png)

The certificate warning is expected here: the VM uses a self-signed certificate, and the name shown matches the VM.

![RDP certificate warning](../images/12-rdp-certificate-warning.png)

![Honeypot desktop](../images/13-vm-desktop.png)

## Turn off Windows Firewall

Opening the NSG isn't enough, because Windows has its own firewall. Inside the VM:

1. Open `wf.msc`.
2. Select **Windows Defender Firewall Properties**.
3. Set **Firewall state** to **Off** on the Domain, Private and Public profiles.

![Windows Firewall turned off](../images/14-windows-firewall-off.png)

## Check that it's reachable

I pinged the public IP from my own computer. The first attempt timed out. A later one got four replies, confirming that the VM could be reached from the internet.

![Ping timing out, then succeeding](../images/15-ping-before-and-after.png)

## Generate a test event

I made some failed logins on purpose and looked for them in Event Viewer on the VM, under **Windows Logs > Security**. Failed logons appear as **Event ID 4625**, the event the rest of the lab is built on.

[Next: Connect Microsoft Sentinel](02-connect-sentinel.md)
