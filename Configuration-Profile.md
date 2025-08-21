# Accessing the Dashboard

Only system administrators can access the Configuration Profile section of the DESM tool.

From the home page, click on the "Dashboard" icon at the top right corner of the screen.

<kbd>![image](https://user-images.githubusercontent.com/2940423/180464174-83419389-57ae-414b-b34b-d33cafe39d77.png)</kbd>

The dashboard landing page will be displayed with a variety of statistics about the existing configuration profiles.

To view the individual profiles, click the Configuration Profiles icon on the left side of the screen:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180465564-7a64c75b-77f0-42de-a35c-82f3f2be8d48.png)</kbd>

A list of all configuration profiles in the system will be displayed.  Users can click on an individual profile to view the setup details.

<kbd>![image](https://user-images.githubusercontent.com/2940423/180466768-2f29d09d-7d8f-4825-99b1-297867cc966a.png)</kbd>

# Creating a New Profile

To create a new configuration profile, click the "Add a Configuration Profile" button at the bottom of the list of profiles:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180468843-8f8a20df-9c01-414c-b017-01edfe0713e9.png)</kbd>

## Step 1: Enter the General Information About the Profile

Enter the profile name, description, and if desired, manually update the created and updated date fields. Click "Next".

<kbd><img width="1063" height="878" alt="step1 screenshot" src="https://github.com/user-attachments/assets/cffd8a70-0608-4a4c-920c-df2224a519dc" /></kbd>


## Step 2: Enter the Mapping Predicates

Enter the file name, version, and description.  Then enter the URL of the origin file.  The URL should point to a valid SKOS file containing the mapping predicates for the profile.  


<kbd><img width="1063" height="790" alt="step2 screenshot" src="https://github.com/user-attachments/assets/1d9643bb-0f75-4c53-a2b0-a449c23ab0f8" /></kbd>


After entering the URL of the origin, click the "Fetch" button to retrieve the list of predicates.

The list of predicates found in the SKOS file will be displayed beneath the URL.  Select the predicate that indicates the strongest possible match between two properties from the list of available predicates.  The value selected here will be used when adding synthetic properties to the spine.

<kbd><img width="785" height="388" alt="step2_predicates_list" src="https://github.com/user-attachments/assets/33d3f758-253f-40bf-977d-ab0da8a3aeb6" /></kbd>

Click "Next"

### 2.1:  Recommended DESM mapping predicates

**Note:** DESM provides a canonical set of mapping predicates. We recommend choosing from the predicates below when creating an alignment; each predicate is listed with its preferred label and short definition. If you want DESM to present these as the default predicate choices, point the Step 2 "Origin URL" to `https://desmsolutions.org/concepts/mappingPredicates.ttl` and click **Fetch**; DESM will display the predicates from that file.  

**DESM recommended predicates**

- **Identical:** "The definition is identical in wording and intent."  

- **Reworded:** "The definition is identical in intent but reworded; the properties are equivalent."  

- **Inverse:** "The spine term and the term being mapped are exact inverses of each other."  

- **Similar:** "The definition is similar in intent, but with significant wording differences."  

- **Transformed:** "A simple data transform will yield a value for the spine term; for example, concatenating values from several properties being mapped. Describe the transform in a comment on the alignment."  

- **Has sub-property:** "The term in the spine has a broader definition, covering all of the cases where the term being mapped would be used and more."  

- **Sub-property Of:** "The term in the spine has a narrower definition, covering a subset of the cases where the term being mapped would be used."  

- **Concept:** "The definition is related only at a conceptual level, no simple transformation can render the data from one to the other."  

- **No Match:** "There is no match for the spine term in the schema being mapped."  

## Step 3: Enter the Abstract Classes

Enter the file name, version, and description.  Then enter the URL of the origin file.  The URL should point to a valid SKOS file containing the abstract classes for the profile.  

<kbd><img width="1063" height="788" alt="step3" src="https://github.com/user-attachments/assets/ef99220f-3ea0-4aa1-bd0a-61907be2e6cf" /></kbd>

After entering the URL of the origin, click the "Fetch" button to retrieve the list of abstract classes.

The list of abstract classes found in the SKOS file will be displayed beneath the URL.

<kbd>![image](https://user-images.githubusercontent.com/2940423/180477680-9a726fb1-1345-47bb-a923-90b1b2551ef3.png)</kbd>

Click "Next"

## Step 4: Enter the DSOs

Repeat the steps below for each DSO that will be using the configuration profile.

### Add a New DSO
1. Click the blue "+" button to add a new DSO.

<kbd>![image](https://user-images.githubusercontent.com/2940423/180478651-c757a41a-f65e-41b0-9738-2adbd7fd8c86.png)</kbd>

2. Note that the 3 round icons at the top of the screen are the navigation menu allowing the user to input general information about the DSO, create agents (users), and optionally add schema files. Hover over each icon to see which area it links to.  Enter the DSO name and the primary email address associated with the DSO. Optionally enter the description, home page URL, and standards page URL for the DSO.

<kbd><img width="1063" height="826" alt="step4" src="https://github.com/user-attachments/assets/f481d600-c0ea-477b-a801-2b4aa87d44dc" /></kbd>
 
### Add New Agents (Users)

1. Click the "Agents" button to view and manage the list of users assigned to the DSO: 

<kbd>![image](https://user-images.githubusercontent.com/2940423/180502134-db1c65c4-eb7c-4d50-a424-bbac39b97735.png)</kbd>

2. Click the blue "+" button to add a new user.

<kbd>![image](https://user-images.githubusercontent.com/2940423/180502533-b8598f76-fdb9-4bc6-9418-2e810feaab11.png)</kbd>

3. Enter the user's full name and email address. Optionally enter the phone and GitHub handle.

4. Click the "+" button to add additional users:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180504468-f3399be7-65d4-4d16-a52e-fa794e962cbd.png)</kbd>

## Step 5: Completing a Profile

As soon as all required fields have been filled out, the status of the profile should automatically change from "Incomplete" to "Complete".  

In the example below, the profile is marked "Incomplete" because the agent's email address is missing:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180521360-154292d8-8709-43cd-88ee-f54d8ebce532.png)</kbd>

After entering in the agent's email address, the status automatically changes to "Complete" as shown below:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180523971-b7c42e53-7e27-430f-ace4-961b72cebe5a.png)</kbd>

**Note:** A profile that has been marked as "Complete" is not ready for use.  This simply means that there is sufficient information provided to create a configuration profile.  Activating the profile will create the profile and all users and DSOs.  See the section on Activating a Profile.

# Activating a Profile

Profiles cannot be activated until they are marked as "Complete" (See the section on Completing a Profile).

To activate a completed profile, click on the "Configuration Profiles" menu item on the left side of the screen, and then locate the desired profile.  Click on the three dots in the top right corner of the profile:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180543690-ef29ff27-914e-4dc9-8e81-0029e771d349.png)</kbd>

Select the "Activate" option from the dropdown menu:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180549007-4c84d269-3935-4c8b-a8aa-c1f91c192737.png)</kbd>

Click "Confirm" on the prompt:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180558508-f1fe3a68-7ac4-4de6-b9ad-41de1a4d71e1.png)</kbd>

The profile will be activated.  All agents (users) should receive emails allowing them to log in and begin uploading specifications and mapping.

# Deactivating a Profile

Deactivating a profile disables all user logins and allows the system administrator to make changes to the profile.  To deactivate a profile, 

To deactivate an active profile, click on the "Configuration Profiles" menu item on the left side of the screen, and then locate the desired profile.  Click on the three dots in the top right corner of the profile:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180562573-841dfac9-b914-4c1a-8694-6b2cd9b3cba0.png)</kbd>

Select the "Deactivate" option from the dropdown menu:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180564005-90989f65-1bbe-4ca4-97c8-6fd8e7044f48.png)</kbd>

Click "Confirm" on the prompt:

<kbd>![image](https://user-images.githubusercontent.com/2940423/180564370-986317d3-6ec2-47db-afce-d952c454c4c7.png)</kbd>

The profile will be deactivated.  No users will be able to use the profile.