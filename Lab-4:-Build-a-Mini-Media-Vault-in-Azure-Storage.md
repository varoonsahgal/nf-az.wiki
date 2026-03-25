# Lab 4: Build a Mini Media Vault in Azure Storage

## Objective

In this lab, you will set up a simple Azure Storage solution for a fictional company. You will create a storage account, add a blob container, upload a few files, assign storage tiers based on how often those files are used, and generate a temporary sharing link using a Shared Access Signature (SAS). Azure Blob Storage is Azure’s object storage service for unstructured data such as images, PDFs, and other files. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction?utm_source=chatgpt.com)][1])


<img width="537" height="357" alt="Screenshot 2026-03-25 at 10 01 46 AM" src="https://github.com/user-attachments/assets/17d457dd-2d9a-48ae-9acd-0ee3aba20b3b" />

NOTE: Azure storage is not a database service unlike Azure SQL DB, Azure Cosmos DB, etc...

## Scenario

You are helping a small company organize its files in the cloud.

* Marketing needs fast access to website images
* Finance needs occasional access to reports
* Compliance needs a safe place for files that are rarely used

Your job is to create a simple “media vault” and make a few smart storage decisions.

## Estimated Time

25–35 minutes.

## Prerequisites

* An active Azure subscription
* Access to the Azure portal
* A few local files to upload, such as:

  * one image
  * one PDF or Word file
  * one CSV or text file

---

# Before You Begin: Simple Mental Models

## What is a storage account?

A storage account is the top-level Azure resource that holds your storage services and data. You create the account first, then put containers and files inside it. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?utm_source=chatgpt.com)][2])

## What is a blob container?

A blob container is like a folder in the cloud for storing files in Azure Blob Storage. In Azure language, those files are called blobs. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal?utm_source=chatgpt.com)][3])

## What are storage tiers?

Azure Blob Storage supports Hot, Cool, Cold, and Archive tiers. Hot is for frequently used data. Cool and Cold are for less frequently used data, with lower storage cost but higher access cost. Archive is for rarely used data with retrieval latency measured in hours. Cool has a 30-day minimum storage duration, Cold has a 90-day minimum, and Archive has a 180-day minimum. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)][4])

## What are redundancy options?

Redundancy is Azure’s way of storing multiple copies of your data for durability and resilience. Common options include LRS, ZRS, GRS, RA-GRS, GZRS, and RA-GZRS. LRS keeps copies in one datacenter and is the lowest-cost option. ZRS stores data across availability zones in a region. GRS and GZRS add replication to a secondary region, and the RA versions allow read access to that secondary region. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)][5])

## What is SAS?

A Shared Access Signature, or SAS, is a temporary link or token that gives limited access to specific storage resources for a limited time. Microsoft recommends user delegation SAS where possible because it uses Microsoft Entra credentials instead of the account key. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)][6])

---

# Part 1: Create a Storage Account

## Goal

Create the cloud storage “home” for your files.

## Steps

1. Sign in to the Azure portal.
2. Search for **Storage accounts**.
3. Click **+ Create**.
4. Enter:

   * **Subscription**: your active subscription
   * **Resource group**: use your existing lab resource group, or create a new one if needed
   * **Storage account name**: choose a globally unique name, such as `mediavault<yourinitials><randomdigits>`
   * **Region**: choose a region close to you
   * **Preferred Storage Type**: Azure Blob Storage
   * **Primary workload**: Other
   * **Performance**: Standard
   * **Redundancy**: choose **LRS** for this lab

For this lab, choose **LRS** because it is the simplest and lowest-cost redundancy option. Azure documents LRS as the lowest-cost redundancy option and notes that it stores multiple copies within a single datacenter. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance?utm_source=chatgpt.com)][7])

5. Click **Review + create**.
6. Click **Create**.

## Reflection

You just created your cloud storage account. Think of it as the main locker that will hold your containers and files.

---

# Part 2: Create a Blob Container

## Goal

Create a simple place inside the storage account to hold uploaded files.

## Steps

1. Open your new storage account.
2. In the left menu, find **Data storage**.
3. Click **Containers**.
4. Click **+ Add Container**.
5. Enter:

   * **Name**: `media`
   * **Anonymous access level**: keep it private or the default setting
6. Click **Create**.

Azure’s portal flow for containers is Storage account → Containers → + Container. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal?utm_source=chatgpt.com)][3])

## Reflection

You can understand this simply as:

* storage account = cloud storage home
* container = cloud folder

---

# Part 3: Upload Files

## Goal

Upload a few files so you have real objects to work with.

## Suggested files

Upload:

* one image
* one PDF or document
* one CSV or text file

## Steps

1. Open the `media` container.
2. Click **Upload**.
3. Select your files.
4. Complete the upload.

note that “containers” in Azure Storage means Blob Storage containers specifically, not all storage types. A storage account can hold blobs, files, queues, and tables, but the “container” term is the Blob Storage object that holds blobs.

Azure’s portal quickstart for blobs includes creating a container and uploading block blobs through the portal. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal?utm_source=chatgpt.com)][8])

## Reflection

These uploaded files are now stored as blobs in Azure Blob Storage.

---

# Part 4: Match Files to the Right Tier

## Goal

Use simple business thinking to decide how often each file will be used.

## Suggested choices

Use these examples:

* Website image or active marketing file → **Hot**
* Monthly report or occasional reference file → **Cool**
* Rarely used historical file → **Cold**

Azure describes Hot as optimized for data accessed or modified frequently, Cool for infrequently accessed data, Cold for rarely accessed data that still needs fast retrieval, and Archive for very rarely accessed data with flexible latency. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)][4])

## Steps

1. In the `media` container, select one blob.
2. Look for an option to change its **Access tier**.
3. Set the appropriate tier.
4. Repeat for the other uploaded files.

Azure allows tiers to be set on upload or changed after upload. Storage account default tier can be Hot or Cool, while Archive is set per blob rather than as the account default. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-online-manage?utm_source=chatgpt.com)][9])

Look for the change tier option after you select an item:
<img width="1433" height="738" alt="Screenshot 2026-03-25 at 10 32 11 AM" src="https://github.com/user-attachments/assets/1f1eab5c-8a35-43c3-ba48-c17593dfc5bd" />

## Reflection Questions

* Which file should stay in Hot because people use it often?
* Which file could move to Cool or Cold because it is only used occasionally?
* Why would Archive be a bad choice for something you need quickly?

---

# Part 5: Compare Redundancy Options Without Going Too Deep

## Goal

Build intuition about resilience choices.

## Simple guidance

For each scenario below, choose the redundancy option that feels most appropriate.

### Scenario A

Practice files for a classroom or demo
Likely choice: **LRS**

### Scenario B

Important files that should stay available even if one zone in a region has problems
Likely choice: **ZRS**

### Scenario C

Critical business files that need regional disaster recovery protection
Likely choice: **GRS** or **GZRS**

Azure documents that ZRS replicates synchronously across availability zones in the primary region, while GRS and GZRS add asynchronous replication to a secondary region. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)][5])

## Reflection

This part is less about memorizing acronyms and more about asking:

“How important is this data, and how much protection do we want?”

---

# Part 6: Find the Access Keys

## Goal

See where full-power storage credentials live.

## Steps

1. In your storage account, find **Access keys** by going to Security and Networking.
2. Open that page.
3. Notice that Azure provides account keys and connection strings.

Storage account access keys provide broad access to the account, which is why they should be handled carefully. Microsoft’s SAS guidance contrasts SAS-based delegated access with account-key-based approaches and recommends more limited sharing methods where possible. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)][6])

## Important note

Do not casually share storage account keys. They are powerful credentials.

## Reflection

Think of an access key like a master key to the whole storage account.

---

# Part 7: Create a SAS Link for One File

## Goal

Create a temporary, limited sharing link instead of sharing full account credentials.

## Steps

1. Go back to your `media` container.
2. Select one file.
3. Find the option to generate a **SAS** or **Shared access signature**.
4. Create a link with settings like:

   * **Permissions**: Read only
   * **Start time**: Now
   * **Expiry time**: 1 hour from now
5. Generate the SAS URL.
6. Copy the URL.

Microsoft describes SAS as a way to grant restricted access rights to storage resources for a specific time and permission set, and recommends user delegation SAS when possible. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)][6])

## Test it

1. Open an incognito or private browser window.
2. Paste the SAS URL.
3. Confirm that the file opens.

## Reflection

This is usually a much safer sharing pattern than giving someone your storage account key.

---

# Part 8: Basic Object Management

## Goal

Practice simple file management tasks in blob storage.

## Try these actions

Inside the `media` container:

* open a blob
* download a blob
* delete a blob you no longer need
* upload a replacement version if you want

Azure’s blob quickstart and container management docs cover portal-based upload, download, and listing operations. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal?utm_source=chatgpt.com)][8])

## Reflection

This is the day-to-day experience of working with object storage: upload, organize, share, and remove files when needed.

---

# Part 9: Make It Fun

Pretend your three uploaded files belong to different teams:

* Marketing image → Hot
* Finance report → Cool
* Old compliance document → Cold

Then answer:

* Which team needs the fastest access?
* Which team can tolerate slower or less frequent retrieval?
* Which file would you be most comfortable sharing through a temporary SAS link?

---

# Knowledge Check

1. What is the difference between a storage account and a container?
2. Why would a marketing image likely belong in Hot tier?
3. Why would a rarely used historical file be a better fit for Cold or Archive?
4. Why is a SAS link usually better for temporary sharing than handing someone an account key?
5. Which redundancy option would you choose for practice files? Which would you choose for critical business data?

---

# Key Takeaways

* A storage account is the main Azure storage resource that holds your data services. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?utm_source=chatgpt.com)][2])
* A blob container is a cloud folder for storing blobs. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal?utm_source=chatgpt.com)][3])
* Hot, Cool, Cold, and Archive tiers help you match storage cost and access patterns. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)][4])
* LRS is the simplest, lowest-cost redundancy option, while ZRS and the geo-redundant options add more resilience. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)][5])
* Access keys are broad credentials, while SAS lets you share limited access for a limited time. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)][6])

---

# Cleanup

To avoid charges:

1. Delete the uploaded test files, or
2. Delete the container, or
3. Delete the storage account if you no longer need it, or
4. Delete the entire resource group if this was a self-contained lab

---

# Helpful Links

These are good follow-up references for learners who want more detail:

* Azure Storage redundancy options: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)][5])
* Blob access tiers overview: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)][4])
* Create a storage account: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?utm_source=chatgpt.com)][2])
* Create containers and upload blobs in the portal: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal?utm_source=chatgpt.com)][8])
* SAS overview and security guidance: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com)][6])
* Set or change blob access tier: ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-online-manage?utm_source=chatgpt.com)][9])

For actual cost estimation, the most reliable next step is the official Azure pricing pages and calculator linked from Microsoft Learn’s storage pricing references. Microsoft Learn’s tiering and redundancy docs explain the tradeoffs, but pricing varies by region, redundancy, and operations volume. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)][4])

[1]: https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction?utm_source=chatgpt.com "Introduction to Azure Blob Storage"
[2]: https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?utm_source=chatgpt.com "Create an Azure storage account"
[3]: https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal?utm_source=chatgpt.com "Manage blob containers using the Azure portal"
[4]: https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com "Access tiers for blob data - Azure Storage"
[5]: https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?utm_source=chatgpt.com "Data redundancy - Azure Storage"
[6]: https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?utm_source=chatgpt.com "Grant limited access to data with shared access signatures ..."
[7]: https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance?utm_source=chatgpt.com "Azure storage disaster recovery planning and failover"
[8]: https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal?utm_source=chatgpt.com "Quickstart: Upload, download, and list blobs - Azure portal"
[9]: https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-online-manage?utm_source=chatgpt.com "Set a blob's access tier - Azure Storage"