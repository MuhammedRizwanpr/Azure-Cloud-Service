This report is created through reading the one of document that hand on practical. I cant do hand on practical because of create the Microsoft Azure account need credit card i don't have so i just look on the document and understand it hand on experience on the AWS, here concept are same just different platform and name of the service 

**implementation of Microsoft Azure infrastructure** using:

- Azure Virtual Machines (VM-1 & VM-2)
- Azure Virtual Network (VNet)
- Subnets
- Network Security Groups (NSG)
- Public IP Addresses
- Azure Standard Load Balancer
- Health Probes
- Load Balancing Rules

#### What things doing 

- Create a Virtual Network (VNet) with custom address space\
- Configure public subnets\
- Deploy two Linux virtual machines\
- Configure SSH access securely\
- Install and configure Apache Web Server\
- Create and configure Network Security Group (NSG) rules\
- Create and configure Azure Standard Load Balancer\
- Configure Backend Pool, Health Probe, and Load Balancing Rule\
- Verify high availability through Load Balancer Public IP

### Service using 

- **Azure Virtual Machines** -- Compute instances\
- **Azure Virtual Network (VNet)** -- Private network isolation\
- **Subnets** -- Network segmentation\
- **Network Security Group (NSG)** -- Layer 4 firewall\
- **Public IP Address** -- Internet connectivity\
- **Azure Standard Load Balancer** -- Traffic distribution\
- **Health Probe** -- Backend health monitoring\
- **Backend Pool** -- VM grouping for traffic distribution

# Step-by-Step Procedure

## Step 1: Create Resource Group

- Resource Group Name: RG-Azure-Lab\
- Region: Central India
## Step 2: Create Virtual Network

- Name: Lab-VNet\
- Address Space: 10.0.0.0/16

## Step 3: Create Subnet

- Subnet Name: Public-Subnet-1\
- Address Range: 10.0.1.0/24

## Step 4: Create Network Security Group (Web-NSG)

Inbound Rules:

Priority Port Protocol Source Action

## Step 5: Create VM-1

- Name: VM-1\
- OS: Ubuntu 24.04 LTS\
- Public IP: Enabled\
- NSG: Web-NSG\
- Subnet: Public-Subnet-1

## Step 6: Create VM-2

- Name: VM-2\
- OS: Ubuntu 24.04 LTS\
- Public IP: Enabled\
- NSG: Web-NSG\
- Subnet: Public-Subnet-1

## Step 7: SSH into Virtual Machines

Command used:

```
chmod 400 VM_key.pem
ssh azureuser@<Public-IP> -i VM_key.pem
```

---

## Step 8: Install Apache Web Server

Commands executed:

```
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

---

## Step 9: Create Custom Web Pages

For VM-1:

```
echo "This is VM-1" | sudo tee /var/www/html/index.html
```

For VM-2:

```
echo "This is VM-2" | sudo tee /var/www/html/index.html
```

## Step 10: Create Azure Standard Load Balancer

- Type: Public\
- SKU: Standard\
- Region: Central India

## Step 11: Configure Backend Pool

- Backend Pool Name: BackendPool\
- Added VM-1 and VM-2

## Step 12: Configure Health Probe

- Protocol: HTTP\
- Port: 80\
- Path: /

# Result

A secure and highly available Azure web infrastructure was successfully designed and deployed using:

- Virtual Machines\
- Virtual Network\
- Network Security Groups\
- Azure Standard Load Balancer