# Welcome to the DESM Tool Wiki

**The Data Ecosystem Mapping Tool (DESM) is a specialized tool for creating, editing, maintaining and viewing crosswalks between data standards from two or more Data Standard Organizations (DSOs).** The crosswalks are based on pairwise mapping of terms from the different standards to a "synthetic spine," a schema-neutral synthesis of terms that is created during the mapping. The "synthetic spine" acts as a neutral framework that helps to understand and relate data across different systems. The conceptual crosswalk diagram below illustrates how properties from different schemas are mapped to the spine. 

![Images-04](https://github.com/user-attachments/assets/82928555-5798-4df6-8a32-a3ee6f82509e)


## How the DESM Tool Works
The DESM Tool assists in mapping data terms from different standards to a synthetic spine. Organizing terms in this way allows for a clearer understanding of how different terms are connected across various systems, ensuring that data from one standard can seamlessly integrate with another. When terms from one standard are mapped to the synthetic spine, and terms from another standard are also mapped to the same points on this spine, it can be inferred that the terms from both standards are related. This relationship is based on their shared connections to the spine, which acts as a common reference point. 

A single DESM installation can support multiple mapping projects, with each project describing various domains according to different standards. In this context, "domain" refers to the specific category or type of information being described, such as a group of related data classes or associated properties. Multiple spines can be created within a single project, but only one spine can be created for each domain being mapped.

## Getting Started with DESM
Follow these step-by-step instructions to begin your data mapping project:

1. [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In):
   * **Receive an Invite:** Check your email for an invitation to join a DESM mapping project.
   * **Set Up Your Account:** Click on the link in your email to create your account. Follow the instructions to set up your login details.
   * **Access the Tool:** Once your account is set up, log in to start using the DESM tool.

2. [Start a New Mapping](https://github.com/t3-innovation-network/desm/wiki/2---Start-a-New-Mapping):
   * **Initiate a Project:** Select 'New Mapping' from the main menu at the top.
   * **Name Your Project:** Provide a name for your mapping project to keep your work organized.
   * **Upload Files:** Upload the schema files relevant to your mapping. These files contain the data standards you will be mapping.

3. [Domain Mapping](https://github.com/t3-innovation-network/desm/wiki/3---Domain-Mapping):
   * **Select Domains:** Choose the data domains relevant to your standards. These are categories like 'Person,' 'Organization,' etc.
   * **Map to Spine:** Begin mapping the properties from your uploaded files to the synthetic spine, identifying relationships between different standards.

4. [Property Mapping](https://github.com/t3-innovation-network/desm/wiki/4---Property-Mapping):
   * **Detailed Mapping:** Map individual properties within each domain to the spine. This detailed step ensures each term's relationship is clearly defined.
   * **Extend the Spine:** If necessary, add new terms to the synthetic spine to accommodate unique properties from your standards.

5. [Viewing the Mappings](https://github.com/t3-innovation-network/desm/wiki/5---Viewing-the-mappings):
   * **Review Your Work:** Once mappings are complete, review them to ensure accuracy and completeness.
   * **Edit as Needed:** Make any adjustments to improve the mappings and better align the data standards.


### **Notes:**

1. **Collaborative Mapping:** When multiple people are involved in mapping the same standard, not everyone needs to perform every task. Different team members can navigate to and work on different sections that are relevant to their role, using the sidebar on the right.

2. **Setup Assumption:** These instructions assume that the DESM tool has already been installed and a mapping project has been properly configured and set up.


## Additional Resources
* **Installation Guide:** For information on installing the DESM Tool, see the [README](https://github.com/t3-innovation-network/desm#readme) in our code repository.
* **Configuring Projects:** [Configuration](https://github.com/t3-innovation-network/desm/wiki/Configuration-Profile) details are provided at the end of this guide.
* **API Access:** Learn about using the [API](https://github.com/t3-innovation-network/desm/wiki/How-to-use-the-resources-API/) for programmatically accessing mappings in JSON-LD format.


### Next: [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In)