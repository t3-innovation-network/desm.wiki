# Welcome to the DESM Tool Wiki

**The Data Ecosystem Mapping Tool (DESM) is a specialized tool for creating, editing, maintaining and viewing crosswalks between data standards from two or more Data Standard Organizations (DSOs).** The crosswalks are based on pairwise mapping of terms from the different standards to a "synthetic spine," a schema-neutral synthesis of terms that is created during the mapping. The "synthetic spine" acts as a neutral framework that helps to understand and relate data across different systems. The conceptual crosswalk diagram below illustrates how properties from different schemas are mapped to the spine. 

![image](https://github.com/user-attachments/assets/c89a7bfa-a7cf-4004-99be-b1d8fdbf7a15)


## How the DESM Tool Works
The DESM Tool assists in mapping data terms from different standards to a synthetic spine. Organizing terms in this way allows for a clearer understanding of how different terms are connected across various systems, ensuring that data from one standard can seamlessly integrate with another. When terms from one standard are mapped to the synthetic spine, and terms from another standard are also mapped to the same points on this spine, it can be inferred that the terms from both standards are related. This relationship is based on their shared connections to the spine, which acts as a common reference point. 

A single DESM installation can support multiple mapping projects, with each project describing various domains according to different standards. In this context, "domain" refers to the specific category or type of information being described, such as a group of related data classes or associated properties. Multiple spines can be created within a single project, but only one spine can be created for each domain being mapped.

## Getting Started with DESM
Follow these step-by-step instructions to begin your data mapping project:

1. [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In), starting with what to do when you receive an invite to set up an account for mapping, 
2. [Start a New Mapping](https://github.com/t3-innovation-network/desm/wiki/2---Start-a-New-Mapping) Uploading the schema files for what you are mapping, 
3. [Domain Mapping](https://github.com/t3-innovation-network/desm/wiki/3---Domain-Mapping) selecting relevant classes and properties from you schema, 
4. [Property Mapping](https://github.com/t3-innovation-network/desm/wiki/4---Property-Mapping) mapping your properties to the spine, and where necessary extending the spine, and 
5. [Viewing the Mappings](https://github.com/t3-innovation-network/desm/wiki/5---Viewing-the-mappings) for the various domains.

In cases where more than one person is mapping a given standard not all mappers will have to perform all these tasks. The sidebar on the right allows navigation to any section that is relevant. 

This workflow assumes that the tool is installed and a mapping project is configured. 

## Additional Resources
* **Installation Guide:** For information on installing the DESM Tool, see the [README](https://github.com/t3-innovation-network/desm#readme) in our code repository.
* **Configuring Projects:** [Configuration](https://github.com/t3-innovation-network/desm/wiki/Configuration-Profile) details are provided at the end of this guide.
* **API Access:** Learn about using the [API](https://github.com/t3-innovation-network/desm/wiki/How-to-use-the-resources-API/) for programmatically accessing mappings in JSON-LD format.

Next: [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In)