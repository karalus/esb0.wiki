Name: **validate**
***
Description:
Validates an XML against a schema. If not valid an exception is thrown interrupting the execution.
***
Attributes:
* **schemaURI**(required): A relative URI pointing to a schema artifact (WSDL or XSD) in the esb0 filesystem
* **expression**(default="."): An XPath pointing to a node in the contextItem
* **contextItem**: A variable containing the XML node to be validated. If ommitted the ESBMessage body is the target.
***
Elements:
* **nsDecl**(0..n): Used for the expression XPath
***
Side effects:

Attributes the schema to the ESBMessage thus it can be used for Fastinfoset or XOP serialization.
***
Technology:

It's using Java built-in schema validation (based on Apache Xerces).
If an Xpath expression (more complex than '.' and '*') is given, the validation is achieved by using the XQuery implementation.
***
More details:
