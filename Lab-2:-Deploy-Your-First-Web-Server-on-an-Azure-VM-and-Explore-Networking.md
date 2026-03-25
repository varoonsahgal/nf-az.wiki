# Lab 2: Deploy Your First Web Server on an Azure VM and Explore Networking

## Objective

In this lab, you will:

* Create a Linux Virtual Machine (VM) in Microsoft Azure
* Connect to it using SSH
* Install a web server
* Publish a simple website
* Test access from a browser
* Modify the Network Security Group (NSG) to intentionally break access
* Restore the NSG rule to make the site reachable again

---

## Prerequisites

* An active Azure account
* Access to the Azure Portal: [https://portal.azure.com/](https://portal.azure.com)
* A terminal application

  * macOS/Linux: Terminal
  * Windows: PowerShell, Windows Terminal, or PuTTY
* Basic familiarity with web browsers and command-line tools

---

## Estimated Time

* Core lab: 20-25 minutes
* Add-on exercises: 15-20 minutes

---

## What You Will Learn

By the end of this lab, you should understand:

* How to create and access an Azure VM
* How SSH is used to remotely administer a Linux server
* How a web server can be installed and exposed to the internet
* How NSG rules control traffic to a VM
* How a networking change can break access, and how to fix it

---

# Part 1: Create the Resource Group

## Why this matters

Technically you have already done this in the last lab - no need to do it again!

A Resource Group is a logical container for related Azure resources.

For example, your VM, disk, public IP, and networking components can all live inside the same Resource Group.

One of the biggest advantages is lifecycle management:

* Delete the Resource Group
* Everything inside it is deleted together

This makes cleanup much easier.

Every Azure Virtual Machine (VM) must belong to a Resource Group.

Without a resource group, Azure has no way to organize or control the VM and its associated resources (disks, NICs, public IP, NSG, etc.).

WIth resource groups, we get automatic lifecycle grouping

This is the biggest difference with AWS (in case you were wondering).

Azure:

Delete resource group → everything gone

AWS:

There is no single delete-all button

You must:

terminate EC2 (AWS equivalent of an Azure VM) delete EBS volumes delete Elastic IPs delete security groups delete load balancers

👉 This is why beginners often leave resources running in AWS

In AWS, the closest thing to resource groups is tags, which are a much weaker "boundary".


---

# Part 2: Create the Virtual Machine

## Why this matters

A Virtual Machine is a software-based computer running in Azure. You will use it as your web server.

## Steps

1. In the search bar, type `Virtual Machines`.
2. Click `+ Create > Azure virtual machine`.

## On the Basics tab, enter:

* Subscription: your active subscription
* Resource Group: select `StudentLabRG-<YourName>`
* Virtual machine name: `WebVM-<YourName>`

  * Example: `WebVM-Maya`
* Region: same as your Resource Group
* Availability options: leave default
* Security type: `Standard`
* Image: `Ubuntu Server 24.04 LTS`
* VM architecture: `x64`
* Size: choose a small size appropriate for class, such as:

  * `Standard B2s` or
  * `Standard D2s v3` if instructed
* Authentication type: `Password`
* Username: `azureuser`
* Password: create a strong password

## Inbound port rules

For this lab, allow:

* `SSH (22)`
* `HTTP (80)`

If Azure only gives you a quick way to select SSH during creation, that is fine. You can add HTTP later in Networking.

3. Click `Review + Create`.
4. Click `Create`.

Wait for deployment to finish.

<img width="936" height="644" alt="Screenshot 2026-03-24 at 8 49 11 PM" src="https://github.com/user-attachments/assets/19d3d33a-4a6c-4372-9024-96e5ae0cf586" />



---

# Part 3: Confirm Public IP Address

## Why this matters

The public IP is how you will:

* connect to the VM using SSH
* open the website in your browser

## Steps

1. Open your VM in the Azure Portal.
2. On the Overview page, locate the `Public IP address`.
3. Copy it somewhere safe.

Example:

`20.84.110.25`

---

# Part 4: Review the Network Security Group (NSG)

## Why this matters

An NSG acts like a firewall for Azure networking.

Note that if you create a VM in the Azure portal, Azure automatically creates an NSG and associates it to the NIC that the portal creates. 
Microsoft’s networking overview says the portal-created NSG is typically named after the VM with -nsg appended

It controls which traffic is allowed in or out.

For this lab, your VM needs:

* Port `22` open for SSH
* Port `80` open for web traffic

## Steps

1. In your VM page, click `Networking` -> `Network Settings`
2. Review the inbound rules:


<img width="1478" height="723" alt="Screenshot 2026-03-24 at 9 00 27 PM" src="https://github.com/user-attachments/assets/6dc8531d-93da-4570-9cc6-414ab0a3f556" />


3. Confirm that:

   * SSH on port 22 is allowed
   * HTTP on port 80 is allowed

If port 80 is missing:

1. Click `+ Add inbound port rule`
2. Enter:

   * Source: `Any`
   * Source port ranges: `*`
   * Destination: `Any`
   * Service: `HTTP`
   * Action: `Allow`
   * Priority: use the default suggested value or a number such as `320`
   * Name: `Allow-HTTP`
3. Click `Add`

---

# Part 5: Connect to the VM Using SSH

## Why this matters

SSH is the standard secure way to remotely log in to a Linux server.

## SSH command

Open your terminal in your datacouch virtual machine and run:

```bash
ssh azureuser@<your-public-ip>
```

Example:

```bash
ssh azureuser@20.84.110.25
```

## When prompted

* Type `yes` if asked whether you trust the host
* Enter the password you created

If successful, you should see a Linux shell prompt on the VM.

---

# Part 6: Update the VM

Run:

```bash
sudo apt update
sudo apt upgrade -y
```

This refreshes package information and installs available updates.

---

# Part 7: Install Nginx

## Why this matters

Nginx is a popular web server that can host websites and web apps.

Run:

```bash
sudo apt install nginx -y
```

Check that it is running:

```bash
systemctl status nginx
```

You should see something like `active (running)`.

To exit the status screen, press:

```bash
q
```

---

# Part 8: Test the Default Website

## Steps

1. Open a browser.
2. Go to:

`http://<your-public-ip>`

Example:

`http://20.84.110.25`

You should see the default Nginx welcome page.

If the page does not load:

* verify the VM is running
* verify the public IP is correct
* verify the NSG allows port 80

---

# Part 9: Replace the Default Page with Your Own Homepage

## Why this matters

The default Nginx page proves the web server works. Now you will publish your own site.

## Navigate to the web root

In your SSH session, run:

```bash
cd /var/www/html
```

## Edit the homepage

```bash
sudo nano index.html
```

Delete the existing contents and replace them with this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Azure Web Server</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0f172a, #1d4ed8, #38bdf8);
      color: white;
      text-align: center;
    }

    .hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 40px;
    }

    .card {
      background: rgba(255,255,255,0.12);
      padding: 40px;
      border-radius: 18px;
      max-width: 800px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.25);
      backdrop-filter: blur(6px);
    }

    h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.2rem;
      line-height: 1.6;
    }

    .tag {
      display: inline-block;
      margin-top: 20px;
      padding: 10px 18px;
      background: white;
      color: #1d4ed8;
      border-radius: 999px;
      font-weight: bold;
    }

    .footer {
      margin-top: 25px;
      font-size: 0.95rem;
      opacity: 0.9;
    }
  </style>
</head>
<body>
  <div class="hero">
    <div class="card">
      <h1>🚀 Hello from Azure!</h1>
      <p>This website is running on a Linux Virtual Machine in Microsoft Azure.</p>
      <p>I connected with SSH, installed Nginx, and deployed this homepage myself.</p>
      <div class="tag">Student Web Server Lab</div>
      <div class="footer">Deployed by: Your Name Here</div>
    </div>
  </div>
</body>
</html>
```

## Save and exit nano

* Press `Ctrl + O`
* Press `Enter`
* Press `Ctrl + X`

## Refresh the browser

Go back to:

`http://<your-public-ip>`

You should now see your custom homepage.

---

# Part 10: Add-On Exercise — Break Access by Modifying the NSG

## Goal

You will intentionally block access to your website, confirm that it stops working, then restore the rule and verify that it works again.

This exercise reinforces the idea that cloud networking rules directly control reachability.

---

## Exercise A: Remove HTTP Access

1. In the Azure Portal, go to your VM.
2. Click `Networking`.
3. Find the inbound rule that allows HTTP on port 80.

   * It may be named `Allow-HTTP`
4. Delete that rule, or edit it so traffic to port 80 is denied.

## Test what happens

1. Open your browser
2. Refresh:

`http://<your-public-ip>`

Expected result:

* the page should no longer load
* your VM still exists
* Nginx may still be running
* the problem is now in the network path, not the web server

## Reflection

Even though the server is on and Nginx is installed, users cannot reach it because the NSG is blocking the traffic.

---

## Exercise B: Restore HTTP Access

1. Go back to `Networking`
2. Re-create the inbound rule for HTTP

Suggested values:

* Source: `Any`
* Source port ranges: `*`
* Destination: `Any`
* Service: `HTTP`
* Action: `Allow`
* Priority: use a valid number such as `320`
* Name: `Allow-HTTP`

3. Click `Add`

## Test again

Refresh:

`http://<your-public-ip>`

Expected result:

* your site should load again

---

## 10.1 Restrict Website Access to Your Own IP Address

### Goal

In this exercise, you will prove that your website is publicly reachable, then tighten the rule so only your own public IP address can access it.

This shows how an NSG can be used to control who can reach a web server.

---

### Why this matters

Right now, your HTTP rule likely allows traffic from `Any`, which means anyone on the internet can try to load your website.

A more restrictive rule allows only requests coming from your own public IP address.

---

### Step 1: Prove the Website Is Public

1. Copy your VM’s public IP address.
2. Share it with another person.
3. Have them open this in their browser:

```text
http://<your-vm-public-ip>
```

Expected result:

* They should be able to load your website

This proves the site is publicly reachable.

---

### Step 2: Find Your Public IP Address

On your own computer, open a browser and search:

```text
what is my ip
```

Copy the public IP address shown.

Example:

```text
73.201.44.18
```

---

### Step 3: Restrict the HTTP Rule in the NSG

1. In the Azure Portal, open your VM
2. Click **Networking**
3. Find the inbound rule for **HTTP (port 80)**
4. Edit the rule
5. Change:

   * **Source**: `IP Addresses`
   * **Source IP addresses/CIDR ranges**: `<your-public-ip>`

If Azure expects CIDR notation, use:

```text
<your-public-ip>/32
```

Example:

```text
73.201.44.18/32
```

6. Save the rule

---

### Step 4: Test Access Again from Your Own Computer

Open your browser and go to:

```text
http://<your-vm-public-ip>
```

Expected result:

* The website should still load for you

---

### Step 5: Have Another Person Test Again

Ask the same person to refresh the page or try again:

```text
http://<your-vm-public-ip>
```

Expected result:

* The website should no longer load for them

This proves the HTTP rule is now restricted to your IP only.

---

### Reflection

1. What did the first test prove when another person could load your site?
2. Why is allowing HTTP from only your IP more restrictive than allowing it from anywhere?
3. What changed: the VM, the web server, or the network rule?

---

### Key takeaway

When the HTTP rule allows `Any`, the site is public. When you limit the source to your own IP, the website becomes reachable only from your machine.
---

# Part 11: Optional Challenge — Break SSH, Then Fix It

## Important

This section is optional and should be done carefully.

If you block SSH, you will not be able to reconnect to the VM from your terminal until the rule is restored in Azure.

## Goal

Temporarily remove or disable the SSH rule for port 22, confirm SSH access fails, then restore it.

## Steps

1. In the Azure Portal, go to `Networking`
2. Locate the inbound rule for SSH on port 22
3. Delete or disable it

## Test from your terminal

Try connecting again:

```bash
ssh azureuser@<your-public-ip>
```

Expected result:

* connection should fail or time out

## Fix it

1. Return to `Networking`
2. Re-add the SSH rule

Suggested values:

* Source: `Any`
* Source port ranges: `*`
* Destination: `Any`
* Service: `SSH`
* Action: `Allow`
* Priority: use a valid number such as `300`
* Name: `Allow-SSH`

3. Wait a minute
4. Try SSH again

You should be able to reconnect.

---

# Part 12: Optional Add-On — Restart Nginx

Run:

```bash
sudo systemctl restart nginx
```

Refresh the browser to confirm the site still works.

---

# Part 13: Optional Add-On — Stop and Start the VM

## Goal

Observe what happens when the VM is stopped and restarted.

## Steps

1. In Azure Portal, go to the VM
2. Click `Stop`
3. Wait until the VM shows as stopped
4. Click `Start`

## Check

* Can you still SSH into it?
* Does the website still load?
* Did the public IP change?

Note: depending on configuration, a public IP may change when a VM is stopped and started unless it is set to remain static.

---

# Troubleshooting Tips

## SSH does not work

Check:

* the VM is running
* the public IP is correct
* the NSG allows port 22
* you used the correct username and password

## Website does not load

Check:

* Nginx is installed
* Nginx is running
* the NSG allows port 80
* you used `http://` and not `https://`

## Nginx status check

Run:

```bash
systemctl status nginx
```

If needed, restart it:

```bash
sudo systemctl restart nginx
```

---

# Key Takeaways

* A VM is a remote computer in Azure
* SSH is used to administer a Linux VM
* Nginx serves web content from the VM
* A public IP makes the VM reachable from outside Azure
* NSG rules act like a firewall
* Opening or blocking a port can immediately make a service reachable or unreachable

---

# Reflection Questions

1. What role did the public IP play in this lab?
2. Why did you need port 22 for SSH and port 80 for the website?
3. What changed when you removed the HTTP rule from the NSG?
4. Why is it useful to test both breaking and restoring access?
5. What is the difference between a server problem and a network access problem?

---

# Cleanup

To avoid charges when finished:

## Option 1: Delete the Resource Group

1. Go to `Resource Groups`
2. Select `StudentLabRG-<YourName>`
3. Click `Delete resource group`

This removes the VM and everything associated with it.

## Option 2: Stop the VM

If you want to keep the resources for later, you can stop the VM instead, but remember some related resources may still incur small costs.