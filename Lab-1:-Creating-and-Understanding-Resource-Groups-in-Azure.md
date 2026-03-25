# Lab 1: Creating and Understanding Resource Groups in Azure

---

## 1. Introduction: Why Resource Groups Matter
<img width="1238" height="649" alt="Screenshot 2026-03-24 at 2 59 01 PM" src="https://github.com/user-attachments/assets/e6000bcd-9335-476b-abf3-0017ea16eb9d" />

Before creating anything, it’s important to understand what problem resource groups solve.

In Azure, you rarely deploy a single resource in isolation. A typical application might include:

* Virtual machines
* Storage accounts
* Databases
* Networking components

A Resource Group is a logical container that holds all these related resources together.

Think of it like this:

* Resource Group = Project folder
* Resources = Files inside the folder

This allows you to:

* Manage everything as a unit
* Apply permissions consistently
* Track costs more easily
* Delete everything cleanly when done

---

## 2. Key Concepts to Understand First

Resource groups are simple, but there are a few important nuances.

Resource Groups Are Logical, Not Physical
They do not store data themselves. They simply organize resources.

Resources Can Be in Different Regions
The resource group has a region, but resources inside it can be deployed in different regions. The resource group’s region mainly affects metadata and certain compliance scenarios.

Lifecycle Management
Deleting a resource group deletes everything inside it. This makes resource groups especially useful for labs, testing, and temporary environments.

---

## 3. Real-World Example

Imagine you are deploying a simple web application:

* Compute: Virtual Machine
* Storage: Azure Storage Account
* Database: Azure SQL
* Networking: Virtual Network

All of these would be placed into a single resource group, such as:

rg-webapp-dev-vs

This allows you to:

* Monitor cost for the entire application
* Manage permissions centrally
* Delete the entire environment in one action

---

## 4. Lab Objectives

By the end of this lab, you will:

* Understand what a resource group is and why it exists
* Create a resource group in Azure
* Make a basic decision about region selection
* Verify your deployment

---

## 5. Step-by-Step: Create a Resource Group

Step 1: Open Azure Portal
Go to: [https://portal.azure.com/](https://portal.azure.com)
Log in with your Azure account.

---

Step 2: Navigate to Resource Groups
In the top search bar, type “Resource groups” and select it.

---

Step 3: Create a New Resource Group
Click “+ Create”.

---

Step 4: Configure the Resource Group

Fill in the following:

Subscription
Select your active subscription.

Resource Group Name
Use the naming convention:
rg-azure-labs-{your-initials}

Example:
rg-azure-labs-vs

Region
Choose:

* West US (recommended), or
* The region closest to you

How to think about region selection:

* Latency: closer to users means faster performance
* Compliance: some data must stay in specific regions
* Cost: some regions are cheaper than others

For this lab, use West US for consistency.

---

Step 5: Review and Create
Click “Review + Create”, then click “Create”.

---

## 6. Verification

Once deployment completes:

Check 1: Resource Group Exists
Go to Resource Groups and confirm your resource group appears in the list.

---

Check 2: Validate Details
Click into the resource group and verify:

* The name is correct
* The region is correct
* There are no deployment errors

---

Check 3: Observe the Empty State
Notice that the resource group is empty.

This reinforces an important concept:
Resource groups are containers, not actual resources.

---

## 7. Common Mistakes (and Why They Matter)

Wrong Naming Convention
Inconsistent naming makes automation and management harder as environments grow.

Random Region Selection
Choosing regions without thinking can lead to higher latency, increased cost, or compliance issues.

Creating Too Many Resource Groups
Too many small, fragmented groups can make cost tracking and management more difficult.

---

## 8. Key Takeaways

* Resource groups are organizational units, not infrastructure
* They enable lifecycle management, cost tracking, and access control
* They are the foundation for everything you deploy in Azure

---