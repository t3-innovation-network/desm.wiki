Starting a new mapping involves a series of steps outlined below. Follow this guide to initiate a new mapping project.
## Step 1: Initiate New Mapping

1. **Access New Mapping**: Start by navigating to the "New Mapping" button located in the top navigation bar or at the bottom left side of your screen.

<kbd>![Screenshot1](https://github.com/user-attachments/assets/b4de8d00-1a66-466b-ae96-4fc100b744b9)</kbd>

##  Step 2: Enter Mapping Details
1. **Fill in Mapping Information**: On the next screen, enter the necessary details for your new mapping:
* **Name of Specification**: Enter a unique name for this mapping.
* **Version**: Specify the version of the specification you are working on.

<kbd>![Screenshot3](https://github.com/user-attachments/assets/1e833f74-43d4-43c2-979d-35c405efe651)</kbd>

## Step 3: Select Domain
1. **Choose Domain**: Select the domain you are mapping your specification to, such as "Credential" or "Organization." Green highlighting indicates that a synthetic spine has previously been created for that domain.

**Note**: A synthetic spine aggregates all properties from specifications across all DSOs. If no suitable match exists for a property, you may create a new synthetic property and map directly to it.

* If no synthetic spine exists for the selected domain, the DESM tool will automatically create one using all properties from your uploaded specification. This newly created spine essentially mirrors the specification being uploaded.
* Upon creation of the spine, all elements within it will be automatically mapped to the closest matching properties, typically using the "Identical" mapping predicate. This automatic mapping simplifies the initial setup and ensures that every property is accounted for in the spine.
 
<kbd>![Screenshot4](https://github.com/user-attachments/assets/2d76a01a-8ce5-4e47-a5ed-9a4bfc10a695)</kbd>


The domains available for selection are determined by the DESM configuration set by your system administrator.

## Step 4: Upload Specification File
1. **File Selection**: You can upload data models based on XML, JSON, RDF, or tabular/relational databases. Acceptable formats include XSD, JSON-Schema, various RDF serializations (including JSON-LD, turtle/TTL, and RDF/XML), or CSV. 
* **JSON-Schema Uploads**: JSON-Schema files must be uploaded as a zip archive to include all related files. This is necessary to resolve any $ref dependencies effectively.
* **CSV as a Fallback**: CSV files can serve as a fallback for any data model, provided they include column headings as defined in this [Google spreadsheet](https://docs.google.com/spreadsheets/d/1YXD6wAnpzoWxsv2aw9zrzTY6NmLwmKB-KmmfQMd0Ftw/edit?usp=sharing) 

2. **File Upload**: Click the `Browse` button to select and upload your schema file(s). You can upload a single file or multiple files at once. (Note that clicking the `Browse` button again will replace any previously attached files with the new selection.) After selecting your files, review the file details to confirm that the correct files have been uploaded before proceeding. 

<kbd>![Screenshot5](https://github.com/user-attachments/assets/3d7a3241-1d99-49c2-b8ae-ef416cab4725)</kbd>

To start the upload process, click the round red button with a right arrow.

 
<kbd>![Screenshot6](https://github.com/user-attachments/assets/6d4e07f5-34a2-4d47-a676-93da3fd60051)</kbd>


## Step 5: Select Domains/Classes for Mapping
After uploading your specification files, the DESM tool automatically detects and lists the domains (or classes, depending on the structure of the data standards being used) found within those files. Follow these steps to select the domains (or classes, as applicable) you wish to include in your mapping:

1. **View Detected Domains/Classes**: The list shows all domains/classes detected in your uploaded files (e.g., domains such as "Competency," "Concept Scheme," etc.; or, classes, such as C200001, C200002, etc.).  
 
<kbd>![Screenshot7a](https://github.com/user-attachments/assets/b591edf4-54a9-4bc7-9f6a-72ae3335f82f)</kbd>

2. **Choose Domains/Classes**: Select one or more domains/classes from the list that are relevant to your mapping project. This selection determines which data elements you will work with in subsequent mapping steps. 

* **Use the Search Box**: If the list of classes is extensive, use the search box to filter and quickly find specific classes.
Once you have selected the desired classes, click `Done Selecting` to continue.

<kbd>![Screenshot8](https://github.com/user-attachments/assets/6894fad0-82ca-4c5c-960b-34a9100676a0)</kbd>

This step will be omitted if only one domain/class is found in the file.

## Step 6: Complete File Setup
1. **Preview**: The tool will convert the selected domains/classes and their properties into JSON-LD and display a preview. (The preview is in JSON-LD regardless of the original format of the source file.) 
 
<kbd>![Screenshot9a](https://github.com/user-attachments/assets/cdb4f6d8-ce98-48be-a6d3-7643c5a79625)</kbd>

## Step 7: Uploading Additional Vocabularies (Optional)
**Current Status: Under Development.**
Please note: This feature is currently under development and may not function as expected. We are actively working to enhance its capabilities and stability.

If the specification file does not contain all Domain mapping concept schemes that you wish to include in the mapping, you may upload additional vocabulary files by clicking the `Add Vocabulary` label. If you don't need to upload any additional vocabulary files, you can skip this step and proceed to [Step 8: Finalize the Upload and Proceed to Domain Mapping](https://github.com/t3-innovation-network/desm/wiki/2---Start-a-New-Mapping#step-8-finalize-the-upload-and-proceed-to-domain-mapping).

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007225-d374a717-7c5b-431c-ac4d-5cb8ed2a5ead.png)</kbd>

Enter a name for the file, and click `Browse` to select the desired file.  The file details will be shown below the file selector box after a file has been selected.  Once satisfied, click `Upload` to upload your vocabulary file:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007142-0c6ab1c5-b507-4c39-ba15-c1e4e1ea307f.png)</kbd>

Alternatively, users may upload vocabulary files via a direct link to a URL by clicking the `Fetch by URL` link:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007809-1ea05544-8e40-44a5-b8e0-26a43f043d8a.png)</kbd>

Enter the Name and URL and then click `Fetch`. Any concept schemes found in the link will be displayed below.  Click `Upload` when finished.

![image](https://user-images.githubusercontent.com/2940423/187007573-d87f83b4-86ae-4d2e-a197-5989fefddf99.png)

## Step 8: Finalize the Upload and Proceed to Domain Mapping
1. **Confirm Mapping**: Once all settings are adjusted and validated, click `Looks Good` to finalize the upload.

<kbd>![Screenshot10](https://github.com/user-attachments/assets/774f91ee-3788-4075-bade-ba9615c945ef)</kbd>

* **Completion**: The mapping is now marked as "Uploaded" on the "View Mappings" screen, indicating it is ready for further action. 

 
<kbd>![Screenshot12](https://github.com/user-attachments/assets/53ed3730-b7b2-4646-a828-9a162b3aaa59)</kbd>

2. **Next Steps**: With the mapping uploaded, you are ready to proceed to the [Domain Mapping](https://github.com/t3-innovation-network/desm/wiki/3---Domain-Mapping) phase. Your work will be saved if you exit the tool at this point, and you can resume editing at a later time by visiting the "View Mappings" screen.












