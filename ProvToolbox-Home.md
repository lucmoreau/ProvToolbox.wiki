# The PROV Toolbox

The ProvToolbox is a Java toolbox to create and convert W3C Provenance PROV representations between Java, RDF, XML,  PROV-ASN, JSON, and dot.

This toolbox is used by the author to explore ideas and write examples as the W3C specification is being developed by the W3C Provenance Working Group.

# Philosophy

The design of the PROV toolbox is "schema-driven". From schema, ontology or grammar specifications, Java code is generated automatically, and the converter exploits these Java representations. With this approach, the hope is to reduce human-errors in the conversion process.

# Toolkits
For the XML representation, the PROV Toolbox relies on JAXB, converting an XML schema into Java beans. 
For the RDF representation, the PROV Toolbox relies on Sesame/Elmo, converts an OWL ontology into a JAVA API to create and query RDF representations
