The process of creating a new mapping involves the following steps:

* [2.1. Uploading a specification file](#21-uploading-a-specification-file)
  * [2.1.1 Selecting a domain](#211-selecting-a-domain)
  * [2.1.2 Selecting a file](#212-selecting-a-file)
  * [2.1.3 Selecting classes](#213-selecting-classes)
  * [2.1.4 Previewing the file](#214-previewing-the-file)
* [2.2. Uploading additional vocabularies](#22-uploading-additional-vocabularies-optional)
* [2.3. Completing the upload](#23-completing-the-upload)


These steps are outlined below.

## 2.1 Uploading a specification file

The user can start by pressing the "New Mapping" button in the top navigation bar or the bottom left side of the screen.

<kbd>![image](https://user-images.githubusercontent.com/2940423/186999631-8ec4efcc-c48c-4b2f-ae56-e12bc5ea744f.png)</kbd>

On the following screen, fill in the information for the following fields:

* Name of your specification
* Version
* Use case (must be a valid URL)

<kbd>![image](https://user-images.githubusercontent.com/2940423/187000877-09f9597c-fb9f-430b-88aa-aad4af1701da.png)</kbd>

### 2.1.1 Selecting a domain

Next, select the domain that you are mapping your specification to.

In the image below, we have selected "Credential" as the domain we are mapping to.  This image also shows "Organization" in green which indicates that a synthetic spine has previously been created for that domain.

**Please note:**  A synthetic spine is the aggregation of all properties from all specifications across all DSOs.  When a wants to map a property to the spine, and no suitable match exists, the user may then create a new synthetic property in the spine and map directly to it. In cases where no spine has previously been created, all properties in the specification will automatically be added to the spine (essentially creating a spine which is a duplicate of the specification being uploaded).  In this case, all elements that were added to the spine will automatically be mapped to the spine using the closest match mapping predicate (in most cases "Identical"). 

<kbd>![image](https://user-images.githubusercontent.com/2940423/187001228-992ef7b5-72e5-401b-b017-3fd617869c48.png)</kbd>


The list of domains to be selected, depends on the configuration of the DESM which was set up by your system administrator.

### 2.1.2 Selecting a file

The tool supports data models based on XML, JSON, RDF and tabular/relational data bases. The schema file can be uploaded as  XSD, JSON-Schema, one of several RDF serializations (including JSON-LD, turtle/TTL, and RDF/XML) or CSV. JSON-Schema must be uploaded as a zip archive that should include all relevant files so that any `$ref` dependencies can be resolved. CSV files can be used as a fallback for any data model so long as they have the column headings defined in this [Google spreadsheet](https://docs.google.com/spreadsheets/d/1YXD6wAnpzoWxsv2aw9zrzTY6NmLwmKB-KmmfQMd0Ftw/edit?usp=sharing). 

The user can either upload a single file or multiple at once. Each time the `browse` button is clicked, the already attached files are replaced by the new ones.


Once the files are selected, the user can preview the details to validate these are the intended ones:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187003322-6b4e6596-7fbc-4a5d-a5a4-06cc5e29aa8f.png)</kbd>

After selecting the file(s) to be uploaded, click the rounded orange button with a right arrow to start the upload process:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187003552-c3d441c9-d6af-49a2-ac21-ed6e18458e4c.png)</kbd>

### 2.1.3 Selecting classes

Once the file/s has been uploaded, the tool will perform a check on the detected properties and classes found in the uploaded file in order to determine whether there are more than one [rdfs:Class](https://www.w3.org/TR/rdf-schema/#ch_class) in the uploaded file/s. If multiple classes are found, the user will be prompted to select one or more of these classes to include in the mapping.

If the number of classes is very large, the search box at the top may be used to filter the list.  Once the desired classes have been selected, click "Done Selection" to continue.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187004940-90fbcca0-aaf2-43b1-bf33-9052d5f808bc.png)</kbd>

If only 1 class is found in the file, the above step will be skipped.

### 2.1.4 Previewing the file

After the classes in the previous step are selected, the tool will then convert those classes, their properties, and any concept schemes found in the file into JSON-LD and display a preview. (The preview is in JSON-LD regardless of the original format of the source file.)

<kbd>![image](https://user-images.githubusercontent.com/2940423/187005799-d46047b0-6bc4-4258-9041-dfdb9a27eb2a.png)</kbd>

There is a radio button above the preview area where users can select which part of the imported file they wish to view: The specification and its properties, or one of the imported concept schemes.  The JSON displayed in the preview screen will change depending on which item is selected.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187005851-dcb0ff0b-ed77-4a20-ad96-2d065aff4b69.png)</kbd>

In the image above the Publication Status Concept Scheme has been selected. If the user does not wish to import this concept scheme, it may be deleted by clicking the trash can icon on the right side of the screen.

If it is necessary to upload additional concept schemes to include in this mapping, proceed to the next section [2.2. Uploading additional vocabularies](#22-uploading-additional-vocabularies-optional) for instructions on how to do this. Otherwise click `Looks Good` and then proceed to [2.3. Completing the upload](#23-completing-the-upload).

### 2.2. Uploading additional vocabularies (optional)

**Current Status: Under Development.**
Please note: This feature is currently under development and may not function as expected. We are actively working to enhance its capabilities and stability.

If the specification file does not contain all2.3. Domain mapping concept schemes that you wish to include in the mapping, you may upload additional vocabulary files by clicking the `Add Vocabulary` label. If you don't need to upload any additional vocabulary files, you can skip this step and proceed to [2.3. Domain mapping](#23-domain-mapping).

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007225-d374a717-7c5b-431c-ac4d-5cb8ed2a5ead.png)</kbd>

Enter a name for the file, and click `Browse` to select the desired file.  The file details will be shown below the file selector box after a file has been selected.  Once satisfied, click `Upload` to upload your vocabulary file:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007142-0c6ab1c5-b507-4c39-ba15-c1e4e1ea307f.png)</kbd>

Alternatively, users may upload vocabulary files via a direct link to a URL by clicking the `Fetch by URL` link:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007809-1ea05544-8e40-44a5-b8e0-26a43f043d8a.png)</kbd>

Enter the Name and URL and then click `Fetch`. Any concept schemes found in the link will be displayed below.  Click `Upload` when finished.

![image](https://user-images.githubusercontent.com/2940423/187007573-d87f83b4-86ae-4d2e-a197-5989fefddf99.png)

When you are finished uploading any additional vocabulary files, click `Looks Good` and then proceed to [2.3. Completing the upload](#23-completing-the-upload).

## 2.3. Completing the upload

Upon completing the prior steps, the desired properties and concept schemes will be imported into the DESM tool, and the new mapping has been created. The mapping will have been marked "Uploaded" in the "View Mappings" screen of the tool indicating that the mapping is ready to proceed with Domain Mapping.  If you exit the tool at this point, your work will be saved and you can resume editing later by visiting the "View Mappings" screen.

You are now ready to proceed to [Domain Mapping](3---Domain-Mapping).