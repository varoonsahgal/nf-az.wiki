# Lab 3: Extend Your Azure Environment with a Private Subnet and Private VM

## Objective

In this lab, you will build on the environment from the previous lab.

You already created:

* a Resource Group
* a Virtual Network (VNet)
* a public-facing Linux VM
* a website running on that VM

Now you will extend that environment by:

* creating a **private subnet**
* deploying a **private VM** into that subnet
* proving that it **cannot be reached directly from the internet**
* connecting to it **from the existing public VM**

This lab introduces one of the most important ideas in cloud networking:

**Not every server should be public.**

Some systems should be reachable from the internet, while others should live only inside your private cloud network.

---

## Estimated Time

25-35 minutes

---

## Prerequisites

Before starting this lab, you should already have:

* the Resource Group from Lab 2
* the VNet from Lab 2
* the public VM from Lab 2
* SSH access to that public VM
* the private key or password needed to connect to it

---

# What You Will Learn

By the end of this lab, you should be able to:

* explain what a **Virtual Network (VNet)** is
* explain what a **subnet** is
* describe what **CIDR notation** means
* explain the difference between a **public VM** and a **private VM**
* create a new private subnet inside an existing VNet
* deploy a private VM with **no public IP**
* connect to that private VM from the existing public VM

---

# Big Picture Concepts

## What is a VNet?

A **Virtual Network**, or **VNet**, is your private network in Azure.

It is similar to creating your own network inside the cloud.

Inside a VNet, Azure resources can communicate using **private IP addresses**.

You can think of a VNet as the cloud equivalent of an office network or a home network.

### Simple analogy

* **VNet** = your whole neighborhood
* **Subnet** = individual streets or zones within that neighborhood
* **VMs** = houses on those streets

---

## What is a Subnet?

A **subnet** is a smaller network carved out of a larger VNet.

Subnets let you organize and separate resources.

For example:

* one subnet for web servers
* one subnet for application servers
* one subnet for databases

This makes the network easier to design, secure, and scale.

### Why use subnets?

Subnets help you:

* group similar resources
* separate public and private systems
* apply different security rules
* design more realistic architectures

---

## What is CIDR?

**CIDR** stands for **Classless Inter-Domain Routing**.

It is the notation used to define IP address ranges.

Examples:

* `10.0.0.0/16`
* `10.0.1.0/24`
* `192.168.1.0/24`

The number after the slash tells you how much of the address defines the network.

For this lab, you do not need to memorize the binary math. What matters is understanding the pattern:

* a **larger network** can be split into **smaller subnet ranges**
* each subnet must use a **unique, non-overlapping range**

### Example

If your VNet uses:

`10.0.0.0/16`

You might split it into subnets like:

* `10.0.1.0/24`
* `10.0.2.0/24`
* `10.0.3.0/24`

That means all of those smaller subnet ranges belong to the larger VNet.

### Easy way to think about it

* `10.0.0.0/16` = the whole campus
* `10.0.1.0/24` = one building
* `10.0.2.0/24` = another building

---

# Scenario

In Lab 2, your public VM acted like a public-facing machine:

* it had a public IP
* you could SSH into it
* you could reach its website from a browser

Now imagine you want to add a second VM that should **not** be public.

Maybe it is:

* an internal application server
* a private admin box
* a backend service
* a database host

That machine should live in a **private subnet** and should **not** get a public IP.

That is what you will build now.

---

# Target Architecture

You will reuse your existing environment and add one new subnet and one new VM.

## Existing resources from Lab 2

* Resource Group: `StudentLabRG-<YourName>`
* Existing VNet
* Existing public subnet
* Existing public VM

## New resources for this lab

* New subnet: `private-subnet`
* New VM: `private-vm-<YourName>`

## End state

* **Public VM**

  * sits in the original subnet
  * has a public IP
  * reachable from your laptop
* **Private VM**

  * sits in `private-subnet`
  * has no public IP
  * reachable only from inside the VNet

---

# Part 1: Inspect Your Existing Network

## Goal

Before extending the network, identify the VNet and subnet already being used by your public VM.

## Steps

1. Sign in to the Azure Portal.
2. Open **Virtual Machines**.
3. Select your existing public VM from Lab 2.
4. In the left menu, click **Networking**.
5. Note the following:

   * VNet name
   * existing subnet name
   * public IP
   * NIC name

Write them down:

* Existing VNet name: `________________________`
* Existing subnet name: `________________________`
* Existing public VM name: `________________________`

## Reflection

This confirms that your public VM is already connected to a VNet.

That means you do **not** need to create a brand-new VNet for this lab. You are simply extending the one you already have.

---

# Part 2: Add a Private Subnet to the Existing VNet

## Goal

Create a second subnet inside the same VNet.

## Why this matters

This shows that one VNet can contain multiple subnets, each serving a different purpose.

You are moving from:

* one flat network

to:

* a more realistic segmented network

## Steps

1. In the Azure Portal, search for **Virtual networks**.
2. Open the VNet used by your existing public VM.
3. In the left menu, click **Subnets**.
4. Click **+ Subnet**.

Enter the following:

Subnet Purpose -> DefaUlt
* **Name**: `private-subnet`
* **Subnet address range**: choose a non-overlapping range


You can copy these settings, check the box that says enable private subnet as well - all of the other settings below you can leave as default:

<img width="827" height="714" alt="Screenshot 2026-03-24 at 10 08 10 PM" src="https://github.com/user-attachments/assets/3129764f-7b72-4916-91cf-72ebaecc624d" />


### Example

If your existing subnet is something like:

* `10.0.0.0/24`

Then use:

* `10.0.1.0/24`

If your existing subnet is already:

* `10.0.1.0/24`

Then use:

* `10.0.2.0/24`

The important rule is:

**The new subnet CIDR range must not overlap with the existing subnet range.**

5. Leave the other settings at their defaults.
6. Click **Save**.

## Check your work

You should now see:

* the original subnet
* `private-subnet`

inside the same VNet.

---

# Part 3: Create the Private VM

## Goal

Deploy a new Linux VM into the private subnet with **no public IP**.

## Why this matters

This VM will be part of the private network only.

It will be accessible from inside Azure networking, but not directly from your laptop over the internet.

## Steps

1. Search for **Virtual machines**.
2. Click **+ Create > virtual machine**.

## Basics tab

Enter:

* **Subscription**: your active subscription
* **Resource group**: use the same Resource Group from Lab 2
* **Virtual machine name**: `private-vm-<YourName>`
* **Region**: same region as your existing VM
* **Availability options**: No infra redundancy required
* **Security type**: `Standard`
* **Image**: `Ubuntu Server 24.04 LTS`
* **VM architecture**: `x64`
* **Size**: use the same small size as before if available
* **Authentication type**: use `Password`
* **Username**: `azureuser`

* enter a strong password


## Inbound port rules

Do **not** intentionally expose extra public ports.

Set public inbound ports to `None`

Do NOT hit review and create yet.


---

## Networking tab

Do not hit review and create yet.  Scroll up a bit and got to the NEtworking tab

This is the most important section.

Set:

* **Virtual network**: select the same VNet from Lab 2
NOTE: the Virtual machine MUST have the same REGION as the VNET from earlier or you will not see the VNET as an option in the NEtworking section

Azure requires the VNet to be in the same subscription and same Azure region. If you pick a different region on the VM create screen, that VNet won’t appear in the dropdown.

* **Subnet**: select `private-subnet`. VERY IMPORTANT to get this right
* **Public IP**: **None**

Leave all other defaults alone.

Double-check this:
**Public IP must be set to None.**

That is what makes this VM private from an internet-access standpoint.

Then:

1. Click **Review + create**
2. Click **Create**

Wait for deployment to complete.

---

# Part 4: Record the Private VM's Private IP Address

## Goal

Find the internal IP address of the private VM.

## Steps

1. Open the newly created private VM.
2. On the **Overview** page, locate the **Private IP address**.
3. Write it down.

Private VM private IP: `________________________`

## Reflection

Notice that there is **no public IP** shown.

That means your laptop cannot reach this VM directly from the internet.

---

# Part 5: Prove the Private VM Is Not Publicly Reachable

## Goal

Try to connect directly from your laptop and observe the failure.

## Why this matters

This is the moment where the idea becomes real:

**No public IP = no direct path from the internet.**

## From your laptop, try this

If you are using password auth:

```bash
ssh azureuser@<private-vm-private-ip>
```

If you are using key auth:

```bash
ssh -i <path-to-private-key> azureuser@<private-vm-private-ip>
```

## Expected result

This should fail.

Why?

Because:

* the private IP only works inside the VNet
* your laptop is outside that private Azure network
* there is no public IP attached to the VM

## Reflection

The VM exists.
The OS is running.
But it is still unreachable from the internet.

That is the point of a private VM.

---

# Part 6: Connect to the Existing Public VM

## Goal

Use the public VM as your entry point into the private network.

## From your laptop

If using password auth:

```bash
ssh azureuser@<public-vm-public-ip>
```

If using key auth:

```bash
ssh -i <path-to-private-key> azureuser@<public-vm-public-ip>
```

Expected result:

* you should successfully log in

You are now inside the VNet through the public VM.

---

# Part 7: Connect from the Public VM to the Private VM

## Goal

From inside the public VM, connect to the private VM using its private IP.

This is the key proof that:

* the private VM is not internet-facing
* but it is reachable internally inside the VNet

---

## If you are using password authentication

From the public VM, run:

```bash
ssh azureuser@<private-vm-private-ip>
```

Enter the private VM password when prompted.

Expected result:

* connection succeeds

---

## If you are using SSH key authentication

You need the key available on the public VM.

### Option A: Use SCP to copy the key to the public VM

From your laptop, run:

```bash
scp -i <path-to-private-key> <path-to-private-key> azureuser@<public-vm-public-ip>:~/.ssh/private-vm-key.pem
```

Then SSH into the public VM and secure the file:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/private-vm-key.pem
```

Then connect to the private VM:

```bash
ssh -i ~/.ssh/private-vm-key.pem azureuser@<private-vm-private-ip>
```

Expected result:

* connection succeeds

---

# Part 8: Verify Where You Are

Once connected to the private VM, run:

```bash
hostname
ip a
```

## What to look for

* `hostname` shows you are on the private VM
* `ip a` shows a private IP address in the private subnet range

This proves you are now logged into a machine that is internal to the VNet.

---

# Part 9: Make It Memorable

Give each machine a role in a pretend company setup:

* **Public VM** = Front Door Server
* **Private VM** = Secret Backend Server

Now answer:

1. Why is the Front Door Server reachable from your laptop?
2. Why is the Secret Backend Server hidden from direct public access?
3. Why might a real company design its environment this way?

Possible answers:

* web servers may need to be public
* backend systems often should not be exposed directly
* segmentation improves security

---

# Part 10: Quick Knowledge Check

1. What is the purpose of a VNet?
2. What is the purpose of a subnet?
3. Why must subnet CIDR ranges not overlap?
4. Why could you not SSH directly from your laptop to the private VM?
5. Why could you SSH to the private VM from the public VM?

---

# Part 11: Optional Mini Challenge

Once you are connected to the private VM, create a file:

```bash
echo "Hello from the private VM" > secret-message.txt
cat secret-message.txt
```

Then answer:

* Which machine contains this file?
* Can your laptop access this VM directly?
* Why or why not?

---

# Part 12: Troubleshooting

## I do not know which VNet my public VM is using

Open the public VM and go to:

* **Networking**
* then inspect the attached network details

## I cannot create the subnet

Check that:

* the subnet CIDR range does not overlap with the existing subnet
* you are creating it inside the correct VNet

## I cannot connect to the public VM

Check:

* the public VM is running
* the public IP is correct
* port 22 is allowed in the NSG
* you are using the correct username and auth method

## I cannot connect from the public VM to the private VM

Check:

* the private VM is running
* you are using the private VM’s **private IP**
* you are on the public VM when you try
* SSH is allowed between the VMs
* you used the right password or key

---

# Key Takeaways

* A **VNet** is your private network in Azure
* A **subnet** is a smaller section inside that VNet
* **CIDR** defines the IP range used by the VNet or subnet
* A **public VM** has a public IP and can be reached from the internet
* A **private VM** has no public IP and cannot be reached directly from your laptop
* Machines inside the same VNet can communicate privately using private IPs

---

# Why This Matters in Real Life

This is how real cloud environments are often designed.

Examples:

* web servers in a public subnet
* application servers in a private subnet
* databases in an even more restricted subnet

This helps organizations:

* reduce exposure
* protect internal systems
* separate roles within the network
* build safer architectures

You are no longer just creating VMs.

You are starting to design a real cloud network.

---

# Cleanup

When you are done, you have two choices.

## Option 1: Keep the environment for the next lab

Leave everything running if instructed.

## Option 2: Clean up to avoid charges

Delete the entire Resource Group:

1. Go to **Resource groups**
2. Select your lab Resource Group
3. Click **Delete resource group**

This removes:

* both VMs
* NICs
* public IPs
* the VNet
* subnets
* other related resources

---

# Final Reflection

Complete these sentences:

* A VNet is ______________________________________
* A subnet is _____________________________________
* CIDR is used to __________________________________
* A public VM differs from a private VM because __________________________
* In this lab, the private VM was reachable only when _____________________
