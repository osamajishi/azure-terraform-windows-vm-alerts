# Provisioning a Windows Virtual Machine with Azure Monitor Alerts Using Terraform

## Objective

Define a Windows virtual machine and its networking in Terraform, add an Azure Monitor action group and metric alert, and apply the configuration to Azure.

## Resources Created

- Virtual network `app-network` with address space `10.0.0.0/16` in East US
- Subnet `SubnetA` with address prefix `10.0.0.0/24`
- Network interface `app-interface` with dynamic private IP allocation
- Windows virtual machine `app-vm`, Standard B2s, Windows Server 2019 Datacenter
- Action group `email-alert` for administrator email notifications
- Metric alert `Network-Threshold-alert` for Network Out Total greater than 70 bytes

## Implementation

### 1. Write the provider and network configuration

Defined the HashiCorp `azurerm` provider, virtual network, subnet, and network interface in `main.tf`.

![Terraform provider and network configuration](images/01-terraform-provider-and-network.png)

### 2. Define the virtual machine and alert resources

Configured the Windows virtual machine, the `email-alert` action group with an email receiver, and the `Network-Threshold-alert` metric alert scoped to the virtual machine.

![Terraform alert configuration](images/02-terraform-alert-configuration.png)

### 3. Initialize Terraform

Uploaded `main.tf` and ran `terraform init` to download the provider plugins.

![Terraform init](images/03-terraform-init.png)

### 4. Apply the configuration

Ran `terraform apply` to provision the network, virtual machine, action group, and metric alert.

![Terraform apply](images/04-terraform-apply.png)

## Validation

Reviewed the resource group in the Azure Portal and confirmed the network interface, virtual network, virtual machine, disk, action group, and metric alert rule were created.

![Resource group resources](images/05-resource-group-resources.png)

## Key Learnings

- Terraform `azurerm` provider and resource configuration
- Provisioning Windows virtual machines and networking with Terraform
- Azure Monitor action groups and email receivers
- Metric alert criteria for virtual machine network traffic
