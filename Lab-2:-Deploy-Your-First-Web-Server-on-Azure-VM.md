# Lab 2: Deploy Your First Web Server on Azure VM 

## Objective:

In this lab, you will create a Virtual Machine (VM) in Microsoft Azure, install a web server, and publish a simple web page accessible over the Internet—using **Azure Bastion** for secure access and unique resource names to avoid conflicts in a multi-student environment.

---

## Prerequisites:

* An active Azure account
* Access to the Azure Portal: [https://portal.azure.com/](https://portal.azure.com)
* Basic familiarity with web browsers and command-line tools

---

## Estimated Time: 15-20 minutes

---

## Step 1: Sign In to Azure Portal

1. Go to [https://portal.azure.com/](https://portal.azure.com)
2. Sign in using your Azure account credentials.

---

## Step 2: Create a Resource Group (Unique Name)

Every Azure Virtual Machine (VM) must belong to a Resource Group.

Without a resource group, Azure has no way to organize or control the VM and its associated resources (disks, NICs, public IP, NSG, etc.).


WIth resource groups, we get automatic lifecycle grouping

This is the biggest difference with AWS (in case you were wondering).

Azure:

Delete resource group → everything gone

AWS:

There is no single delete-all button

You must:

terminate EC2 (AWS equivalent of an Azure VM)
delete EBS volumes
delete Elastic IPs
delete security groups
delete load balancers

👉 This is why beginners often leave resources running in AWS

In AWS, the closest thing to resource groups is tags, which are a much weaker "boundary".

now, let's create our RG:

1. In the search bar, type **Resource Groups** and select it.
2. Click **+ Create**.
3. Use a unique name: `StudentLabRG-<YourName>` (Example: `StudentLabRG-John`)
4. Select a region (e.g., **West US 3**).
5. Click **Review + Create** > **Create**.

---

## Step 3: Create a Virtual Machine (Unique Name)

1. In the search bar, type **Virtual Machines** and select it.
2. Click **+ Create > Azure virtual machine**.

### Basics:

* **Subscription**: Your active subscription
* **Resource Group**: Select the one you created (e.g., `StudentLabRG-John`)
* **Virtual Machine Name**: Use something unique like `WebVM-<YourName>` (Example: `WebVM-Sarah`)
* **Region**: Same as the resource group (e.g., `West US 3`)
* **Availability options**: No infra redundancy required
* **Security Type**: Standard
* **Image**: **Ubuntu Server 24.04 LTS**
* **VM Architecture**: **x64**

* **Size**: **Standard D2s V3**
* **Authentication Type**: Choose **Password**
* **Username**: e.g., `azureuser`
* **Password**: Choose a strong password

<img width="1185" height="650" alt="Screenshot 2026-03-24 at 5 05 01 PM" src="https://github.com/user-attachments/assets/de8b53e5-aa51-4157-ba6c-e6db9ce271c4" />


### Inbound Ports:

* **No public inbound ports** (important for Bastion)

3. Click **Next: Disks >** (leave defaults).
4. Click **Next: Networking >** (leave defaults).
5. Click **Review + Create** then **Create**.

---

## Step 4: Deploy Azure Bastion

1. In the **Virtual Machine Overview page**, click **Connect** > **Bastion**.
2. If no Bastion exists, click **Deploy Bastion**.
3. Use the same **Resource Group** and **Virtual Network** as the VM.
4. Keep default settings and click **Review + Create > Create**.

⏳ Wait for deployment to finish (\~2-3 minutes).

---

## Step 5: Connect to VM Using Bastion

1. Once Bastion is ready, go back to your VM.
2. Click **Connect** > **Bastion**.
3. Enter your VM's **username** and **password**.
4. A browser-based terminal will open—no SSH client required.

---

## Step 6: Install Apache Web Server

1. In the Bastion terminal, update package lists:

   ```bash
   sudo apt update
   ```
2. Install Apache:

   ```bash
   sudo apt install apache2 -y
   ```
3. Confirm Apache is running:

   ```bash
   systemctl status apache2
   ```

   Press `q` to exit.

---

## Step 7: Adjust Network Security Group (NSG) for HTTP

1. In the Azure Portal, go to your VM's **Networking** tab.
2. Under **Inbound Port Rules**, click **Add inbound port rule**:

* **Destination port ranges**: `80`
* **Protocol**: TCP
* **Action**: Allow
* **Priority**: Leave default
* **Name**: `Allow-HTTP`
* Click **Add**.

---

## Step 8: Test Your Web Server

1. In your browser, visit:

   ```
   http://<YourPublicIP>
   ```
2. You should see the default Apache2 Ubuntu page.

---

## Step 9: Customize Your Web Page

1. In the Bastion terminal:

   ```bash
   echo "<h1>Hello from Azure Web VM!</h1>" | sudo tee /var/www/html/index.html
   ```
2. Refresh the browser—you should see your custom page.

---

## Step 10: Clean Up

1. Go to **Resource Groups**.
2. Find and select your group (e.g., `StudentLabRG-John`).
3. Click **Delete Resource Group** to avoid ongoing charges.

---

## Lab Completed!

✅ You have successfully:

* Created a VM with unique naming to avoid conflicts
* Used Azure Bastion for secure browser-based access
* Installed and tested a web server
* Managed Azure network security

---

## Key Learning Points:

* Unique resource naming for large teams
* Secure access via Azure Bastion (no SSH needed)
* Basic VM and web server deployment
* Resource cleanup to control cost

---

