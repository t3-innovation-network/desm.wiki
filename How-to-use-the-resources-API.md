# Description
**Current Status: Under Development.**
Please note: This feature is currently under development and may not function as expected. We are actively working to enhance its capabilities and stability.

All the resources in the DESM tool can be accessed as JSON-LD through the `resources api`. The following root endpoints are available to use:

## Abstract Class Sets
- `/resources/abstract-class-sets`

**Example response**
```
[
  {
      "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
      "concepts": [
          "https://desmsolutions.org/resources/abstract-classes/Current+Student",
          "https://desmsolutions.org/resources/abstract-classes/Non-Citizen",
          "https://desmsolutions.org/resources/abstract-classes/Non-Member",
          "https://desmsolutions.org/resources/abstract-classes/Full-Time"
      ]
  }
]
```

## Specific Abstract Class Set
`/resources/abstract-class-sets/Audience`

**Example response**

```
{
  "name": "Audience",
  "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
  "source_uri": "https://purl.org/ctdl/terms/Audience",
  "description": "If the resource is applicable or available for any type of audience, do not select anything.",
  "created_at": "2022-02-24T16:56:16.136Z",
  "concepts": [
        "https://desmsolutions.org/resources/abstract-classes/Citizen",
        "https://desmsolutions.org/resources/abstract-classes/Competency",
        "https://desmsolutions.org/resources/abstract-classes/Course",
  ]
}
```
## Specific Abstract Class
`/resources/abstract-classes/Citizen`

**Example response**
```
{
  "uri": "https://desmsolutions.org/resources/abstract-classes/Citizen",
  "source_uri": "https://purl.org/ctdl/vocabs/audience/Citizen",
  "pref_label": "Citizen",
  "definition": "Person who is a legally recognized subject of a particular nation, state, province, or commonwealth.",
  "spine": "https://desmsolutions.org/resources/specifications/Spec+2"
}
```

## Configuration Profiles List
`/resources/configuration-profiles`

**Example response**
```
[
    "https://desmsolutions.org/resources/configuration-profiles/Test+Configuration+Profile"
]
```

## Specific Configuration Profile
`/resources/configuration-profiles/Test+Configuration+Profile`

**Example Response**
```
{
  "name": "Medical",
  "createdAt": "12-18-2020",
  "updatedAt": "12-18-2020",
  "description": "This configuration profile is meant to hold mapping of specification related to the education area, with domains like student, organization, grade, etc.",
  "abstractClasses": {...},
  "mappingPredicates": {...},
  "profileAdministrator": {...},
  "standardsOrganizations": [...]
}
```

## Data Standards Organizations List
`/resources/organizations`

**Example Response**
```
[
    "https://desmsolutions.org/resources/organizations/Credential+Registry",
    "https://desmsolutions.org/resources/organizations/PESC",
]
```

## Specific Data Standards Organization
`/resources/organizations/Credential+Registry`

**Example Response**
```
{
    "uri": "https://desmsolutions.org/resources/organizations/Credential+Registry",
    "email": "info@dso.com",
    "configurationProfile": "https://desmsolutions.org/resources/configuration-profiles/Test+Configuration+Profile",
    "name": "Credential Registry",
    "created_at": "2022-02-24T16:56:22.358Z"
}
```

## Predicate Sets List
`/resources/predicate-sets`

**Example Response**
```
[
    {
        "uri": "https://desmsolutions.org/resources/predicate-sets/Organization+Type",
        "concepts": [
            "https://desmsolutions.org/resources/predicates/Aggregated",
            "https://desmsolutions.org/resources/predicates/Alternative-Non-Traditional+School",
            "https://desmsolutions.org/resources/predicates/Assessment+Body"
        ]
    }
]
```

## Specific Predicate Set
`/resources/predicates/Aggregated`

**Example Response**
```
{
  "name": "Organization Type",
  "uri": "https://desmsolutions.org/resources/predicate-sets/Organization+Type",
  "source_uri": "https://purl.org/ctdl/terms/OrganizationType",
  "description": null,
  "created_at": "2022-02-24T20:12:31.474Z",
  "concepts": [
        "https://desmsolutions.org/resources/predicates/Aggregated",
        "https://desmsolutions.org/resources/predicates/Alternative-Non-Traditional+School",
        "https://desmsolutions.org/resources/predicates/Assessment+Body",
  ]
}
```

## Specific Predicate
`/resources/predicates/Issue`

**Example Response**
```
{
    "uri": "https://desmsolutions.org/resources/predicates/Issue",
    "source_uri": "http://desmsolutions.org/concepts/concepts/issue",
    "pref_label": "Issue",
    "definition": "Annotation to explain alignment where necessary to clarify or to interpret the mapping."
}
```

## Specifications List
`/resources/specifications`

**Example Response**
```
[
    "https://desmsolutions.org/resources/specifications/Schema+file+1",
    "https://desmsolutions.org/resources/specifications/Schema+file+2",
    "https://desmsolutions.org/resources/specifications/Credential+Registry"
]
```

## Specific Specification
`/resources/specifications/Credential+Registry`

**Example Response**
```
{
  "name": "Credential Registry 1",
  "uri": "https://desmsolutions.org/resources/specifications/Credential+Registry",
  "version": "v1",
  "use_case": "",
  "domain": "https://desmsolutions.org/resources/abstract-classes/Former+Student+Alumni",
  "terms": [
      "https://desmsolutions.org/resources/terms/Ceterms+affiliation",
      "https://desmsolutions.org/resources/terms/Ceterms+approves",
      "https://desmsolutions.org/resources/terms/Ceterms+copyrightHolder"
  ]
}
```

## Specific Term
`/resources/terms/baseSalary`

**Example Response**
```
{
    "@id": "https://schema.org/baseSalary",
    "http://www.w3.org/2000/01/rdf-schema#comment": "The base salary of the job or of an employee in an EmployeeRole.",
    "http://www.w3.org/2000/01/rdf-schema#label": "baseSalary",
    "https://schema.org/domainIncludes": [
        {
            "@id": "https://schema.org/EmployeeRole"
        },
        {
            "@id": "https://schema.org/JobPosting"
        }
    ],
    "https://schema.org/rangeIncludes": [
        {
            "@id": "https://schema.org/MonetaryAmount"
        },
        {
            "@id": "https://schema.org/Number"
        },
        {
            "@id": "https://schema.org/PriceSpecification"
        }
    ],
    "@type": "http://www.w3.org/1999/02/22-rdf-syntax-ns#Property"
}
```