Now that the properties to be mapped have been determined in the prior steps, it is time to map each property to a property in the synthetic spine.  

**There are two ways to access the screen for mapping properties to the synthetic spine:**

1. Automatically upon [3.4 Finalizing the domain mapping](3---Domain-Mapping#34-finalizing-the-domain-mapping).
2. By navigating to the "View Mappings" screen and clicking the <kbd>![image](https://user-images.githubusercontent.com/2940423/187082860-9b7a92ac-67f0-4597-b613-2bf40c15aff6.png)</kbd> icon.

**There are 5 steps involved in property mapping:**

* [4.1 Dragging and dropping properties](#41-dragging-and-dropping-properties)
  * [4.1.1 Selecting a property](#411-selecting-a-property)
  * [4.1.2 Deselecting a property](#412-deselecting-a-property)
  * [4.1.3 Moving properties](#413-moving-properties)
  * [4.1.4 Removing a mapped property](#414-removing-a-mapped-property)
* [4.2 Selecting a mapping predicate](#42-selecting-a-mapping-predicate)
  * [4.2.1 Adding a comment (optional)](#421-adding-a-comment-optional)
  * [4.2.2 Changing a mapping predicate](#422-changing-a-mapping-predicate)
* [4.3 Adding synthetic elements to the spine](#43-adding-synthetic-elements-to-the-spine)
* [4.4 Saving changes](#44-saving-changes)
* [4.5 Finalizing the property mapping](#45-finalizing-the-property-mapping)

## 4.1 Dragging and dropping properties
When starting to map properties to the spine, the following screen is displayed. The properties in the spine will be listed on the left side of the screen, and any properties available for mapping will be displayed on the right side of the screen. Each of the desired properties should be selected and dragged from the right side of the screen to the matching property on the left side of the screen and dropped in the section that displays `Drag a matching property here`.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187100228-25511230-5f59-4cc0-ba89-6679f08b0a47.png)</kbd>


Two search boxes at the top of the screen can be used to filter the properties on the left or right side of the screen.

Additionally, two `Hide mapped properties` checkboxes at the top of the screen can be used to hide any properties that have already been added. The box on the left controls the elements in the spine while the box on the right controls the elements in the specification being mapped. This keeps the list of properties easier to manage.

**Important note when uploading a specification to an empty spine:**

When the DESM tool is initially configured, the spine for each domain is empty because no specifications have been uploaded.  Hence, the first time that someone uploads a specification to an empty spine, the DESM tool will automatically add all elements to the synthetic spine and select the default "closest match" mapping predicate to each mapping (as defined by the system administrator).  See the screenshot below for an example.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187100792-a8320033-35db-4fb7-bfd1-383726cc9d1a.png)</kbd>


## 4.1.1 Selecting a property

Properties on the right side of the screen can be selected the same way as in the [3.1.1 Selecting a property](3---Domain-Mapping#311-selecting-a-property) screen. Users may select one or more properties at a time.

** Important Note: ** Multiple properties on the right can be mapped to a single element on the left.  See image below.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187101425-e92f612d-f521-4098-a13a-2667b90da028.png)</kbd>

## 4.1.2 Deselecting a property
Properties on the right side of the screen can be deselected the same way as in the [3.1.2 Deselecting a property](3---Domain-Mapping#312-deselecting-a-property) screen.

## 4.1.3 Moving properties

For each spine term, now there's a row with three cards. The first one with information about the spine property, the second, with information about the predicates, and the last one, with a drop zone, available to receive property card/s.

The user can select one or more properties from the list in the right side of the screen, and drop into one of these drop zones to indicate that the selected property is going to be mapped against the spine term in the same row as the drop zone in which the property was dropped.

Note that selecting, dragging and dropping more than one properties from the list to one of the drop zones is the only way to map more than one property from a schema to a single spine property. If one or more have already been mapped and the user wishes to add more, it is necessary to remove any previously mapped properties before adding them all in one go.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187101322-e3aa9d00-a0ae-4e73-91ef-4f15f2c667f6.png)</kbd>

## 4.1.4 Removing a mapped property

In order to remove a property that has been mapped, simply click the `X` icon at the left side of the property name.  The image below shows the `X` icon and an example of a property mapping that has been removed.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187101601-05fb05b4-cb6b-4306-b29a-d916551e47ff.png)</kbd>

## 4.2 Selecting a mapping predicate

When creating or editing an alignment in DESM, you will need to select a mapping predicate to describe the relationship between the source schema property and the spine property. 

The following mapping predicates are available:

* **Identical** – The definition is identical in wording and intent.

* **Reworded** – The definition is identical in intent but reworded; the properties are equivalent.

* **Inverse** – The spine term and the term being mapped are exact inverses of each other.

* **Similar** – The definition is similar in intent, but with significant wording differences.

* **Transformed** – A simple data transform will yield a value for the spine term. For example, values from multiple source fields may need to be concatenated or reformatted. When using this predicate, you should describe the transformation logic using the Transform to Spine and/or Transform from Spine fields in the transformation pop-up window.

* **Has sub-property** – The spine term has a broader definition that includes the mapped term as a specific case.

* **Sub-property** – The spine term has a narrower definition than the mapped term.

* **Concept** – The relationship is only conceptual; no direct or simple transformation is possible.

* **No Match** – No appropriate match exists in the spine for the property being mapped.<br/>

A mapping predicate must be chosen for every property in the spine even if there is not a match in the specification being mapped. In cases where there is no match, select the "No Match" mapping predicate.<br/>

Select a mapping predicate for each property in the spine using the dropdown in the center of the screen:

<kbd>![image](https://github.com/user-attachments/assets/c3f3e82e-1c66-43f1-8ea1-e0a5875b678e)</kbd>


### Using the Transformed Predicate
If you select Transformed, you are expected to describe how the value needs to be adjusted to align with the spine term. This can take the form of either:

A **literal transformation**, such as reformatting a string, changing case, or combining multiple values using a transformation language like [OpenRefine GREL](https://openrefine.org/docs/manual/grelfunctions).

A **conceptual transformation**, where the source and spine properties differ structurally or semantically (e.g., one expects a literal string, the other a reference object).

### ↔️ Transform to/from Spine

In the transformation pop-up window:

Use Transform to Spine to describe how to convert the source value into the spine format.

Use Transform from Spine if needed to describe how to convert a spine value into the expected format of the target schema.    

**🔹 Literal Transformation**

Because data may be stored in various formats (e.g., JSON, XML, CSV), there is no single ideal syntax for all use cases. We suggest the following approach:

•	Use **JsonPath** (for JSON) or **XPath** (for XML) to locate and extract the values that require transformation.  
•	Use [OpenRefine GREL functions](https://openrefine.org/docs/manual/grelfunctions) to define the operations that transform the extracted values.

**Example:**

Suppose your source JSON object is:
```
{
  "fullName": "DOE, JOHN"
}
```

To extract and transform the name to proper case:  

•	**JsonPath** expression: `$.fullName`  
•	**GREL** transformation: `value.toLowercase().split(",").reverse().join(" ").toTitlecase()`  
•	**Result**: "John Doe"  

This transformation can now populate a target property like personName in the correct format.

**🔹 Conceptual Transformation**

Because mappings may involve different data formats or semantics, there is no single transformation language that fits all cases. 
We suggest the following:  

•	Use **JsonPath** (for JSON) or **XPath** (for XML) to locate values, if working with actual data structures.  
•	Use [OpenRefine GREL functions](https://openrefine.org/docs/manual/grelfunctions) when literal transformation logic is needed (e.g., string reformatting).  
•	For conceptual transformations, such as those between ontologies, use a narrative or structured expression to describe the logic of the transformation needed for semantic alignment.  

**Example:**  
Explains how a structured reference (an object) is conceptually transformed into a flat literal string to meet the CTDL expectation.

**Context:**

Mapping from CEDS Ontology → CTDL, for the property:  
•	Source: Has Organization Name (an object)  
•	Target: ceterms:name (expects rdf:langString)  

**Transformation Expression:**  
Locate the organization name using `$.organization.OrganizationName.Name` and convert it to proper case using `value.toTitlecase()` before assigning to `ceterms:name`.  

**Transformation Logic**:  

Extract the value of the OrganizationName object (e.g., its "Name" field) and supply it as a plain language string for ceterms:name.  

- **_JsonPath Expression (to locate the source value)_**:  

`$.organization.OrganizationName.Name`  

This assumes the source structure has an embedded OrganizationName object with a Name field.  

- **_GREL Expression (to perform the transformation)_**:  

`value.toTitlecase()`

- **Result**: "Doe High School"  


This GREL expression converts the string to proper case, useful if the original value was stored as uppercase or inconsistent formatting (e.g., "DOE HIGH SCHOOL" → "Doe High School").   <br/><br/>

## 4.2.1 Adding a comment (optional)

The user can add a comment to an alignment by clicking on the comment button which is made visible by clicking the `down arrow` icon on the mapping predicate. This will open a modal window to allow the user add a text which will be saved along with the alignment.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187102657-47951094-5e14-47b8-a95c-7494068258f8.png)</kbd>

The following screen will be opened allowing the user to enter a comment:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187102729-cbf8cc1f-9742-4af1-b46d-e7ec887af524.png)</kbd>

After saving the comment, a green dot will appear to the left of the mapping predicate to indicate the presence of a comment.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187102804-05b85deb-8b93-450c-86cb-123fb5facc1a.png)</kbd>

## 4.2.2 Changing a mapping predicate

The user can change the mapping predicate previously assigned to an alignment by clicking on the edit button which is made visible by clicking the `down arrow` icon on the mapping predicate. This will open a modal window to allow the user select a different mapping predicate.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187103102-e265714c-6105-4001-a55f-781cbadd5262.png)</kbd>

## 4.3 Adding elements to the synthetic spine

If there are properties in your specification that do not map to any existing property in the spine, then it is necessary to add your elements to the spine.  

Click the `Add Synthetic` button:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187103352-aff257ea-182a-42c7-bc2c-16e79f3eb64c.png)</kbd>

A new row will be added to the mapping screen.  The properties on the left and right will be blank, but the "closest match" predicate will be automatically pre-selected.  The "closest match" predicate was determined by the administrator during system installation.  In the example below, "Identical" is the closest match.  When adding a new synthetic element to the spine, the element on the left will always be identical to the element on the right.  See below.

<kbd>![image](https://user-images.githubusercontent.com/2940423/187103476-953b7f41-d493-464a-944f-78a5ca674eab.png)</kbd>

The next step is for the user to drag and drop the desired property from the list of available properties and drop it in the "drop zone" on the new row:

<kbd>![image](https://user-images.githubusercontent.com/2940423/187103704-6084e509-4a4a-40dd-af25-23cbe9cfddaf.png)</kbd>

## 4.4 Saving changes

The user can always click on `Save Changes` and continue mapping later. Doing so does not change the status of the mapping.

## 4.5 Finalizing the property mapping

Once the user is confident with the mapping work, the mapping can be marked as `Mapped` by clicking on the `Done Mapping` button.

The `Done Mapping` button will be disabled until the following conditions have been met:

* All spine properties have a mapping predicate assigned.
* All specification properties have been dragged into the mapping.

If either of the above conditions is not met, it will not be possible finalize the mapping.


## Specifications List

The user will be redirected to the list of specifications uploaded by the user itself and/or (depending on the filter) the ones belonging to the same organization.

![Specifications List](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609270826/t3-desm/specifications-list_ry5m5x.png)

## Changelog

If the mapping is marked as `Mapped`, it still can be edited, and the changes since then will appear in a changelog blue box at the top of the properties list.

![Changelog](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609287113/t3-desm/changelog_bspwvi.gif)

## And that's it!

Now mapping properties will appear in the mapping properties list, to be explained in the next section.