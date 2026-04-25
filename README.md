# Lab 01- Creating Our First Azure Recourse

##Overview
In this lab I navigated the Azure Portal, created a Resource Group and Storage Account, uploaded and edited the file, and properly cleaned up all resources to avoid charges.

## Steps Completed 

###Step 1 - Observed the Azure Portal 
- Navigated the Azure Portal and indented core services
- Key services observed: Resource Groups, Virtual Machines, EntryID
![Azure Portal Overview](step1-azure-portal-overview.png)

###Step 2 - Created a Resource Group
- Created a Resource Group named 'lab-01-rg' in the West US region 
- Resource Groups are logical containers that hold relates Azure resources
- ![Resource Group Creation](step2-rg-creation.png)
- ![Resource Group Confirmed](step2-rg-comfirmed.png)

### Step 3 - Create a Storage Account and Container
- Created a Storage Account named 'alexcoursecareers' inside 'lab-01-rg
- Selected Azure Blob Storage as the storage type 
- Created a container named 'lab-01-test' organize files
- ![Storage Account Created](step3-sa-creation.png)
- ![Storage Account Confirmed](step3-sa-comfirmed.png)
- ![Container Created](step3-container-created.png)

### Step 4 - Created a Text File 
- Created a plain text =file name 'lab-01-test'
- ![Text File](step4-text-file.png)

### Step 5 - Uploaded the Text File
- Uploaded 'lab-01-test.txt' to the 'lab-01-test' container 
- ![File Upload](step5-file-upload.png)
- ![File Upload Confirmed](step5-upload-comfirned.png)

### Step 6 - Edited File in the Azure Portal
- Opened and edited the file directly inside the Azure Portal 
- Added a line confirming the edit was made within Azure 
- ![File Editing](step6-file-editing.png)
- ![File Edit Confirmed](step6-edit-comfirmed.png)

Step 7 - Download and Verified the File 
- Download the file back to the local computer 
- Opened it to confirm the Azure edits were saved successfully
- ![Download File](step7-file-dowmload-open.png)

### Step 8 - Deleted the Resource Group 
- Deleted 'lab-01-rg' and all resources to avoid charges 
- Verified Resource Group no longer appears in the portal
- ![Delete Confirmation](step8-rg-deleted.png)
- ![Delete Verified](step8-deletion-verified.png)

### Step 9 - Veriefied No Charges in Cost Analysis
- Navigated to Cost Management -> Cost Analysis 
- confirmed no shared were incurred from this lab
- ![Cost Analysis](step9-cost-analysis.png)

## Key Takeaways
- Leaned how to navigate the Azure Portal 
- Created and managed cloud resources including Resource Groups, Storage Accounts, and Containers
- Practiced uploading, editing, and downloading files in Azure
- Understood the importance of cleaning up resources to avoid charges 
	
