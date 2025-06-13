Mappings that have been published are viewable by anyone by clicking on the view shared mappings button and selecting the mapping project. It is also possible to download machine-readable versions of the mappings. Accessing the mapping data via API is covered in a [separate section](../How-to-use-the-resources-API) of this wiki.

# Spine property mappings

This screen shows a list of spine properties by domain. There are a few sections to understand it.

![T3 Innovation Network Logo](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609270825/t3-desm/view-specification_vkybsg.png)

## Domain tabs

At the top, a tabs bar can be seen. It contain a single tab per each domain available in the tool (see [here](https://github.com/t3-innovation-network/desm/tree/master/walkthrough/2-uploading-a-file.md#the-available-domains)). Switching between tabs, will change the list below to reflect the information about the proper spine properties.

![Domain Tabs](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609287623/t3-desm/domain-tabs_ppexpt.png)

## Filters

![Sort options](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609287896/t3-desm/sortoptions_bstjtq.gif)

The information can be filtered and ordered by different criteria

- There's a search bar, to filter the spine properties
- There are also options to sort both the spine and the alignments
- The user can hide the spine rows without results (taking the filter values)
- The information can be filtered by organization, and predicate values

## Spine and alignment cards

The information the user worked with in the edit term and during all the mapping process, is displayed in the cards.

# Machine Readable Output

Mapping outputs can be exported in a machine readable format by clicking on the ![image](https://github.com/user-attachments/assets/a2ca2b9c-b341-4956-923e-74c89c6fd88c) icon in the control bar on the View Mappings page.  The mappings may be exported for any or all of the abstract classes in JSON-LD or Turtle (ttl, Terse Triple Language) RDF, or in CSV format. 

The RDF data model that is used for the JSON-LD and Turtle is [documented on the DESM Solutions](https://desmsolutions.org/ns/) site, which also hosts RDF vocabulary definition files for the terms used. 
