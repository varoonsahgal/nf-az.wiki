<html><head></head><body><hr><h1><strong>Lab 1: Creating and Understanding Resource Groups in Azure</strong></h1><hr><h2><strong>1. Introduction: Why Resource Groups Matter</strong></h2><p>Before creating anything, it’s important to understand <strong>what problem resource groups solve</strong>.</p><p>In Azure, you rarely deploy a single resource in isolation. A typical application might include:</p><ul><li><p>Virtual machines</p></li><li><p>Storage accounts</p></li><li><p>Databases</p></li><li><p>Networking components</p></li></ul><p>A <strong>Resource Group</strong> is a <strong>logical container</strong> that holds all these related resources together.</p><h3><strong>Think of it like this:</strong></h3><ul><li><p><strong>Resource Group = Project folder</strong></p></li><li><p><strong>Resources = Files inside the folder</strong></p></li></ul><p>This allows you to:</p><ul><li><p>Manage everything <strong>as a unit</strong></p></li><li><p>Apply permissions consistently</p></li><li><p>Track costs more easily</p></li><li><p>Delete everything cleanly when done</p></li></ul><hr><h2><strong>2. Key Concepts to Understand First</strong></h2><h3><strong>1. Resource Groups Are Logical, Not Physical</strong></h3><ul><li><p>They do <strong>not store data themselves</strong></p></li><li><p>They simply <strong>organize resources</strong></p></li></ul><h3><strong>2. Resources Can Be in Different Regions</strong></h3><ul><li><p>The <strong>resource group has a region</strong>, but:</p><ul><li><p>Resources inside it can be in <strong>different regions</strong></p></li></ul></li><li><p>The RG region mainly affects:</p><ul><li><p>Metadata storage</p></li><li><p>Some compliance scenarios</p></li></ul></li></ul><h3><strong>3. Lifecycle Management</strong></h3><ul><li><p>Deleting a resource group = <strong>deletes EVERYTHING inside it</strong></p></li><li><p>This makes it perfect for:</p><ul><li><p>Labs</p></li><li><p>Dev/test environments</p></li></ul></li></ul><hr><h2><strong>3. Real-World Example</strong></h2><p>Imagine you're deploying a simple web app:</p>
Component | Example Resource
-- | --
Compute | Virtual Machine
Storage | Azure Storage Account
Database | Azure SQL
Networking | Virtual Network

<p>All of these would go into:</p><pre><code>rg-webapp-dev-varoon
</code></pre><p>Now you can:</p><ul><li><p>Monitor costs for the whole app</p></li><li><p>Delete the entire environment in one click</p></li></ul><hr><h2><strong>4. Lab Objectives</strong></h2><p>By the end of this lab, you will:</p><ul><li><p>Understand what a resource group is and why it exists</p></li><li><p>Create a resource group in Azure</p></li><li><p>Make a basic decision about <strong>region selection</strong></p></li><li><p>Verify your deployment</p></li></ul><hr><h2><strong>5. Step-by-Step: Create a Resource Group</strong></h2><h3><strong>Step 1: Open Azure Portal</strong></h3><p>Go to:<br>👉 <a href="https://portal.azure.com/">https://portal.azure.com</a><br>Log in with your Azure account.</p><hr><h3><strong>Step 2: Navigate to Resource Groups</strong></h3><ul><li><p>In the top search bar, type: <strong>Resource groups</strong></p></li><li><p>Click on the service</p></li></ul><hr><h3><strong>Step 3: Create a New Resource Group</strong></h3><p>Click:<br>👉 <strong>+ Create</strong></p><hr><h3><strong>Step 4: Configure the Resource Group</strong></h3><p>Fill in the following:</p><ul><li><p><strong>Subscription</strong><br>Select your active subscription</p></li><li><p><strong>Resource Group Name</strong><br>Use this naming convention:</p><pre><code>rg-azure-labs-{your-initials}
</code></pre><p>Example:</p><pre><code>rg-azure-labs-vs
</code></pre></li><li><p><strong>Region</strong><br>Choose:</p><ul><li><p><strong>East US</strong> (recommended), OR</p></li><li><p>Region closest to you</p></li></ul></li></ul><hr><h3><strong>💡 How to Think About Region Selection</strong></h3><p>Choose a region based on:</p><ul><li><p><strong>Latency</strong> → closer to users = faster</p></li><li><p><strong>Compliance</strong> → some data must stay in certain geographies</p></li><li><p><strong>Cost</strong> → some regions are cheaper</p></li></ul><p>For this lab:</p><ul><li><p>Use <strong>East US</strong> for consistency</p></li></ul><hr><h3><strong>Step 5: Review and Create</strong></h3><ul><li><p>Click: <strong>Review + Create</strong></p></li><li><p>Then click: <strong>Create</strong></p></li></ul><hr><h2><strong>6. Verification</strong></h2><p>Once deployment completes:</p><h3><strong>Check 1: Resource Group Exists</strong></h3><ul><li><p>Go to <strong>Resource Groups</strong></p></li><li><p>Confirm your resource group appears in the list</p></li></ul><hr><h3><strong>Check 2: Validate Details</strong></h3><p>Click into the resource group and verify:</p><ul><li><p>Correct <strong>name</strong></p></li><li><p>Correct <strong>region</strong></p></li><li><p>No errors in <strong>Deployments</strong></p></li></ul><hr><h3><strong>Check 3: Empty State (Important Insight)</strong></h3><p>Notice:</p><ul><li><p>The resource group is <strong>empty</strong></p></li></ul><p>This reinforces:<br>👉 Resource groups are containers—not resources themselves</p><hr><h2><strong>7. Common Mistakes (and Why They Matter)</strong></h2><h3>❌ Wrong Naming Convention</h3><ul><li><p>Makes automation harder later</p></li><li><p>Hard to manage at scale</p></li></ul><h3>❌ Random Region Selection</h3><ul><li><p>Can cause:</p><ul><li><p>Higher latency</p></li><li><p>Higher costs</p></li><li><p>Compliance issues</p></li></ul></li></ul><h3>❌ Creating Too Many Resource Groups</h3><ul><li><p>Leads to fragmentation</p></li><li><p>Harder cost tracking</p></li></ul><hr><h2><strong>8. Key Takeaways</strong></h2><ul><li><p>Resource groups are <strong>organizational units</strong>, not actual infrastructure</p></li><li><p>They enable:</p><ul><li><p>Lifecycle management</p></li><li><p>Cost tracking</p></li><li><p>Access control</p></li></ul></li><li><p>They are the <strong>foundation for everything else you deploy</strong></p></li></ul><hr><h1>🔥 <strong>Ideas for Add-On Labs (High-Value Extensions)</strong></h1><p>These build progressively and introduce real-world thinking.</p><hr><h2><strong>Lab 2: Deploy Your First Resource into the Group</strong></h2><ul><li><p>Create a <strong>Storage Account</strong> inside your RG</p></li><li><p>Learn:</p><ul><li><p>Naming constraints</p></li><li><p>Region alignment</p></li><li><p>SKU choices</p></li></ul></li></ul><hr><h2><strong>Lab 3: Resource Group Lifecycle Management</strong></h2><ul><li><p>Add 2–3 resources</p></li><li><p>Then:</p><ul><li><p>Delete the resource group</p></li><li><p>Observe everything gets removed</p></li></ul></li></ul><p>👉 Reinforces <strong>blast radius thinking</strong></p><hr><h2><strong>Lab 4: Tagging for Cost Management</strong></h2><ul><li><p>Add tags:</p><ul><li><p><code inline="">Environment = Dev</code></p></li><li><p><code inline="">Owner = YourName</code></p></li></ul></li><li><p>Explore:</p><ul><li><p>Cost tracking by tag</p></li></ul></li></ul><p>👉 This is <strong>very real-world / enterprise-relevant</strong></p><hr><h2><strong>Lab 5: RBAC (Access Control) on Resource Groups</strong></h2><ul><li><p>Assign:</p><ul><li><p>Reader role to another user</p></li></ul></li><li><p>Observe:</p><ul><li><p>They can view but not modify</p></li></ul></li></ul><p>👉 Teaches <strong>security boundaries</strong></p><hr><h2><strong>Lab 6: Multi-Region Strategy</strong></h2><ul><li><p>Create 2 resource groups:</p><ul><li><p>East US</p></li><li><p>West US</p></li></ul></li><li><p>Discuss:</p><ul><li><p>Failover</p></li><li><p>Disaster recovery</p></li></ul></li></ul><hr><h2><strong>Lab 7: Infrastructure as Code (Terraform or Bicep)</strong></h2><ul><li><p>Create the same resource group using code</p></li></ul><p>Example (Bicep):</p><pre><code class="language-bicep">resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-azure-labs-vs'
  location: 'eastus'
}
</code></pre><p>👉 Bridges into <strong>DevOps + automation</strong></p><hr><h2><strong>Lab 8: Cost Exploration</strong></h2><ul><li><p>Navigate to:</p><ul><li><p>Cost Management + Billing</p></li></ul></li><li><p>Filter by:</p><ul><li><p>Resource Group</p></li></ul></li></ul><p>👉 Shows <strong>why RG design matters financially</strong></p><hr><h2><strong>Lab 9: Policy Enforcement</strong></h2><ul><li><p>Apply a policy:</p><ul><li><p>Only allow certain regions</p></li></ul></li></ul><p>👉 Introduces <strong>governance</strong></p><hr><h2><strong>Lab 10: Design Challenge (Best One)</strong></h2><p>Prompt:</p><blockquote><p>Design a resource group strategy for:</p><ul><li><p>Dev</p></li><li><p>Test</p></li><li><p>Prod</p></li></ul></blockquote><p>Discuss:</p><ul><li><p>Separate RGs vs shared</p></li><li><p>Naming conventions</p></li><li><p>Cost isolation</p></li></ul><hr><p>If you want, I can turn this into a <strong>full multi-lab Azure course flow (2–3 days)</strong> that builds from RG → networking → compute → security → IaC.</p></body></html>Here’s a **much stronger, more “teachable” version** of your lab—adds context, mental models, decision-making, and a bit of real-world thinking. Then I’ll give you **high-quality follow-on lab ideas**.

---

# **Lab 1: Creating and Understanding Resource Groups in Azure**

---

## **1. Introduction: Why Resource Groups Matter**

Before creating anything, it’s important to understand **what problem resource groups solve**.

In Azure, you rarely deploy a single resource in isolation. A typical application might include:

* Virtual machines
* Storage accounts
* Databases
* Networking components

A **Resource Group** is a **logical container** that holds all these related resources together.

### **Think of it like this:**

* **Resource Group = Project folder**
* **Resources = Files inside the folder**

This allows you to:

* Manage everything **as a unit**
* Apply permissions consistently
* Track costs more easily
* Delete everything cleanly when done

---

## **2. Key Concepts to Understand First**

### **1. Resource Groups Are Logical, Not Physical**

* They do **not store data themselves**
* They simply **organize resources**

### **2. Resources Can Be in Different Regions**

* The **resource group has a region**, but:

  * Resources inside it can be in **different regions**
* The RG region mainly affects:

  * Metadata storage
  * Some compliance scenarios

### **3. Lifecycle Management**

* Deleting a resource group = **deletes EVERYTHING inside it**
* This makes it perfect for:

  * Labs
  * Dev/test environments

---

## **3. Real-World Example**

Imagine you're deploying a simple web app:

| Component  | Example Resource      |
| ---------- | --------------------- |
| Compute    | Virtual Machine       |
| Storage    | Azure Storage Account |
| Database   | Azure SQL             |
| Networking | Virtual Network       |

All of these would go into:

```
rg-webapp-dev-varoon
```

Now you can:

* Monitor costs for the whole app
* Delete the entire environment in one click

---

## **4. Lab Objectives**

By the end of this lab, you will:

* Understand what a resource group is and why it exists
* Create a resource group in Azure
* Make a basic decision about **region selection**
* Verify your deployment

---

## **5. Step-by-Step: Create a Resource Group**

### **Step 1: Open Azure Portal**

Go to:
👉 [https://portal.azure.com/](https://portal.azure.com)
Log in with your Azure account.

---

### **Step 2: Navigate to Resource Groups**

* In the top search bar, type: **Resource groups**
* Click on the service

---

### **Step 3: Create a New Resource Group**

Click:
👉 **+ Create**

---

### **Step 4: Configure the Resource Group**

Fill in the following:

* **Subscription**
  Select your active subscription

* **Resource Group Name**
  Use this naming convention:

  ```
  rg-azure-labs-{your-initials}
  ```

  Example:

  ```
  rg-azure-labs-vs
  ```

* **Region**
  Choose:

  * **East US** (recommended), OR
  * Region closest to you

---

### **💡 How to Think About Region Selection**

Choose a region based on:

* **Latency** → closer to users = faster
* **Compliance** → some data must stay in certain geographies
* **Cost** → some regions are cheaper

For this lab:

* Use **East US** for consistency

---

### **Step 5: Review and Create**

* Click: **Review + Create**
* Then click: **Create**

---

## **6. Verification**

Once deployment completes:

### **Check 1: Resource Group Exists**

* Go to **Resource Groups**
* Confirm your resource group appears in the list

---

### **Check 2: Validate Details**

Click into the resource group and verify:

* Correct **name**
* Correct **region**
* No errors in **Deployments**

---

### **Check 3: Empty State (Important Insight)**

Notice:

* The resource group is **empty**

This reinforces:
👉 Resource groups are containers—not resources themselves

---

## **7. Common Mistakes (and Why They Matter)**

### ❌ Wrong Naming Convention

* Makes automation harder later
* Hard to manage at scale

### ❌ Random Region Selection

* Can cause:

  * Higher latency
  * Higher costs
  * Compliance issues

### ❌ Creating Too Many Resource Groups

* Leads to fragmentation
* Harder cost tracking

---

## **8. Key Takeaways**

* Resource groups are **organizational units**, not actual infrastructure
* They enable:

  * Lifecycle management
  * Cost tracking
  * Access control
* They are the **foundation for everything else you deploy**

---
