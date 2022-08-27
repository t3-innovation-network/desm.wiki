The process of creating a new mapping involves the following steps:

* [2.1. Uploading a specification file](#21-uploading-a-specification-file)
  * [2.1.1 Selecting a domain](#211-selecting-a-domain)
  * [2.1.2 Selecting a file](#212-selecting-a-file)
  * [2.1.3 Selecting classes](#213-selecting-classes)
  * [2.1.4 Previewing the file](#214-previewing-the-file)
* [2.2. Uploading additional vocabularies](#22-uploading-additional-vocabularies-optional)
* [2.3. Domain mapping](#23-domain-mapping)
* [2.4. Property alignment]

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

The tool supports CSV, RDF, JSON, XML or JSON-LD formats. The user can either upload a single file or multiple at once. Each time the `browse` button is clicked, the already attached files are replaced by the new ones.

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

If it is necessary to upload additional concept schemes to include in this mapping, proceed to the next section [2.2. Uploading additional vocabularies](#22-uploading-additional-vocabularies-optional) for instructions on how to do this. Otherwise click `Looks Good` and then proceed to the [2.3. Domain mapping](#23-domain-mapping) section.

### 2.2. Uploading additional vocabularies (optional)

If the specification file does not contain all2.3. Domain mapping concept schemes that you wish to include in the mapping, you may upload additional vocabulary files by clicking the `Add Vocabulary` label. If you don't need to upload any additional vocabulary files, you can skip this step and proceed to [2.3. Domain mapping](#23-domain-mapping).

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007225-d374a717-7c5b-431c-ac4d-5cb8ed2a5ead.png)</kbd>

Enter a name for the file, and click `Browse` to select the desired file.  The file details will be shown below the file selector box after a file has been selected.  Once satisfied, click `Upload` to upload your vocabulary file:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007142-0c6ab1c5-b507-4c39-ba15-c1e4e1ea307f.png)</kbd>

Alternatively, users may upload vocabulary files via a direct link to a URL by clicking the `Fetch by URL` link:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187007809-1ea05544-8e40-44a5-b8e0-26a43f043d8a.png)</kbd>

Enter the Name and URL and then click `Fetch`. Any concept schemes found in the link will be displayed below.  Click `Upload` when finished.

![image](https://user-images.githubusercontent.com/2940423/187007573-d87f83b4-86ae-4d2e-a197-5989fefddf99.png)

## 2.3. Domain mapping

Now that the classes and concept schemes have been determined, it is time to select the properties that will be mapped to the domain.  In this screen we are not doing fine grained mapping of one property to another. We are simply selecting the properties that we wish to include in the mapping. We do this in order to keep the detail mapping screens manageable in size.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187008288-57bc8221-e700-462e-b70a-d6f84345b737.png)</kbd>

The properties available for mapping will be displayed on the right side of the screen. Each of the desired properties should be selected and dragged to the left side of the screen and dropped in the section that displays "Drag a matching property here".

A search box at the top of the screen can be used to filter the properties on the right.

Multiple properties can be selected at one time. A single click marks a property as selected, and it will be highlighted in orange and moved to the top of the list on the right. When all desired properties have been selected, clicking on any one of them and dragging the entire list to the left will cause all selected properties to be moved at one time.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187008640-9c73c85d-254c-4772-80b1-431562be2f44.png)</kbd>

After dragging and dropping some of the properties to the left, the number of properties added will be displayed at the top left of the screen.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187008778-5fa52ef8-f2bd-4e3e-b47f-d08520e96d9b.png)</kbd>

Additionally, the `Hide mapped properties` checkbox at the top right corner of the screen can be used to hide any properties that have already been added. This keeps the list of properties easier to manage.

