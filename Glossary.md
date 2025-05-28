DESM uses some specialist terminology:

**Abstract model:** an entity-relationship model that seeks to encompass the domain covered by all the schemas being mapped.

**Abstract class:** a class in the abstract model.

**Class:** part of a data model specifying what type of thing an entity is, described according to a schema of properties.

**Conceptual Transformation:** A description of how a value or structure must be reinterpreted to align with another data model’s expectations. Conceptual transformations can involve changing object references to literals, or mapping between semantically equivalent but structurally different constructs (e.g., object vs. string, nested structure vs. flat property).

**Data model:** a view of a domain showing the type of entity to be described, their key characteristics and the relationships that are possible between different types of entity.

**Domain mapping:** the process of selecting terms relevant to an abstract class from relevant classes and entity types in the schemas being mapped.

**GREL (General Refine Expression Language):** A scripting language used in OpenRefine to transform and manipulate data values. GREL provides functions for string operations, type conversions, date parsing, and more.

**JsonPath:** A syntax for navigating and extracting parts of JSON data structures. Similar in purpose to XPath but for JSON.

**Literal Transformation:** The process of modifying a data value’s literal content to match the expected format or semantics of a different property. This may involve parsing, reformatting, cleaning, or applying logic to the original value (e.g., trimming whitespace, changing case, reordering components).

**Property:** an element, attribute, or other part of a schema used to describe a characteristic of an entity or its relationship to something else. Properties may represent simple values (e.g., a name or date of birth) or more complex relationships (e.g., an associated organization). Examples: "fullName", "birthDate", "hasCredential".

**Property mapping:** the process of expressing the semantic relationship between a property in a schema and one in the synthetic spine.

**Schema:** a technical definition of classes and properties drawn from a data model.

**Synthetic spine:** a set of properties drawn from the schema being mapped (that is, a synthesis from those schema) for an abstract class. 

**Value:** The content assigned to a property. For example, "DOE, JOHN" is the value for the property "fullName".

**XPath:** A syntax for navigating XML documents. Useful for locating values within structured XML data.
