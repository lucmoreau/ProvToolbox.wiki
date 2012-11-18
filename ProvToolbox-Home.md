# The PROV Toolbox

The ProvToolbox is a Java toolbox to create and convert W3C Provenance PROV representations between Java, RDF, XML,  PROV-ASN, JSON, and dot.

This toolbox is used by the author to explore ideas and write examples as the W3C specification is being developed by the W3C Provenance Working Group.

# Philosophy

The design of the PROV toolbox is "schema-driven". From schema, ontology or grammar specifications, Java code is generated automatically, and the converter exploits these Java representations. With this approach, the hope is to reduce human-errors in the conversion process.

# Toolkits
* For the XML representation, the PROV Toolbox relies on JAXB, converting a [PROV XML Schema](https://github.com/lucmoreau/ProvToolbox/blob/master/xml/src/main/resources/prov-20120110.xsd) into Java beans. 
* For the RDF representation, the PROV Toolbox relies on Sesame/Elmo, converting a [PROV OWL Ontology](https://github.com/lucmoreau/ProvToolbox/blob/master/rdf/src/main/resources/ProvenanceOntology.owl) into a JAVA API to create and query RDF representations
* For the ASN representation, the PROV Toolbox relies on ANTLR, a parser generator converting a [Grammar for PROV-ASN] (https://github.com/lucmoreau/ProvToolbox/blob/master/asn/src/main/antlr3/org/openprovenance/prov/asn/ASN.g)into a Java parser.
* For the JSON conversion, no code is generated automatically, but a [JSON Schema](https://github.com/lucmoreau/ProvToolbox/blob/master/json/schema/prov-json-schema.js) has been developed.


Conversion is by means of a generic traversal class, instantiated for the various kinds of conversion.

It is the intent that the schemas, ontologies and grammars are kept in sync with those developed at the [W3C PROV WG](http://www.w3.org/2011/prov/wiki/Main_Page). However, some delay is inevitable.

# Installation

To install from source, you need to checkout the source code and compile, by running
`mvn clean install`.  Note that the mvn build patches some generated files and assumes that unix utilities such as `sed` are in path.


# Binary Release
Latest release 0.0.2

Available from http://openprovenance.org/java/maven-releases/org/openprovenance/prov/toolbox/0.0.2/toolbox-0.0.2-release.zip


In the toolbox subproject, an executable `provconvert` will be generated in subdirectory `toolbox/target/appassembler/bin/`.


````
usage: prov-convert [-namespaces file] [-infile file] [-verbose]
       [-version] [-debug] [-help] [-logfile file] [-outfile file]
 -debug               print debugging information
 -help                print this message
 -infile <file>       use given file as input
 -logfile <file>      use given file for log
 -namespaces <file>   use given file as declaration of prefix namespaces
 -outfile <file>      use given file as output
 -verbose             be verbose
 -version             print the version information and exit
````


# Maven repository

A maven repository is available from http://openprovenance.org/java/maven-releases/

# Javadoc

http://openprovenance.org/java/site/prov/apidocs/
