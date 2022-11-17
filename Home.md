These pages provide information on how to use the DESM Tool once it is installed.

The Data Ecosystem Mapping Tool (DESM) is a specialized tool for creating, editing, maintaining and viewing crosswalks between data standards from two or more Data Standard Organizations (DSOs). The crosswalks are based on pairwise mapping of terms from the different standards to a "synthetic spine", a schema-neutral synthesis of terms that is created during the mapping. Mappings from terms in one standard to terms in another can then be inferred where their respective mappings to the spine are transitive. An instance of DESM can host several mapping projects and each mapping project can deal with how different standards describe several domains. "Domain" here relates to a type of entity being described, or one or more data classes to which the properties relate. Within a single project several different spines can be created, but only one for each domain being mapped.

The instructions here follow the logical workflow for someone working on a project that has already been set up: 
1. [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In), starting with what to do when you receive an invite to set up an account for mapping, 
2. [Start a New Mapping](https://github.com/t3-innovation-network/desm/wiki/2---Start-a-New-Mapping) Uploading the schema files for what you are mapping, 
3. [Domain Mapping](https://github.com/t3-innovation-network/desm/wiki/3---Domain-Mapping) selecting relevant classes and properties from you schema, 
4. [Property Mapping](https://github.com/t3-innovation-network/desm/wiki/4---Property-Mapping) mapping your properties to the spine, and where necessary extending the spine, and 
5. [Viewing the Mappings](https://github.com/t3-innovation-network/desm/wiki/5---Viewing-the-mappings) for the various domains.

In cases where more than one person is mapping a given standard not all mappers will have to perform all these tasks. The sidebar on the right allows navigation to any section that is relevant. 

This workflow assumes that the tool is installed and a mapping project is configured. 
* Information about how to install the DESM Tool is provided as the [README](https://github.com/t3-innovation-network/desm#readme) for the code repository.
* Information [about configuring](https://github.com/t3-innovation-network/desm/wiki/Configuration-Profile) a project is provided at the end of this guide.

There is also information here [about the API](../How-to-use-the-resources-API/) that allows programmatic access to JSON-LD representations of the mapping configuration and the mapping result.

Next: [Logging in](https://github.com/t3-innovation-network/desm/wiki/1-Logging-In)