# ProvToolbox

ProvToolbox is a Java toolbox to create and convert W3C Provenance PROV representations between Java, RDF, PROV-XML,  PROV-N, PROV-JSON, and dot.


# Philosophy

See blog: http://lucmoreau.wordpress.com/2013/11/24/what-is-in-provtoolbox-0-4-0/ 



# Requirements
To build ProvToolbox, you need the following to be available in your executable PATH:
* `xmllint`: the xmllint, xml schema validator, needs to be in the path for prov-xml to compile
* `dot`: the dot executable (graphiz) needs to be in the path for prov-dot to compile


# Installation

To install from source, you need to checkout the source code and compile, by running
`mvn clean install`. 

## Installation on MacOSX

Installation on MacOSX requires the following configuration:

````
$ export MAVEN_OPTS=-Xmx512m
$ mvn install
````

Thanks to Satra (see https://github.com/lucmoreau/ProvToolbox/issues/44#issuecomment-11319862)



# Binary Release
Latest release `0.5.0`. Details from [[Releases]].

Past binary releases:
* http://openprovenance.org/java/maven-releases/org/openprovenance/prov/toolbox/0.5.0/toolbox-0.5.0-release.zip

In the toolbox subproject, an executable `provconvert` will be generated in subdirectory `toolbox/target/appassembler/bin/`.


See https://github.com/lucmoreau/ProvToolbox/wiki/provconvert


# Maven repository

A maven repository is available from http://openprovenance.org/java/maven-releases/
Configure your pom.xml with the following repository:

````
<repository>
	<id>mvn.prov.toolbox</id>
	<name>maven repository for PROV toolbox</name>
	<url>http://openprovenance.org/java/maven-releases/</url>
</repository>
````

# Javadoc

http://openprovenance.org/java/site/0_6_0/apidocs/


# Key Dependencies
* For the XML representation, ProvToolbox relies on JAXB converting beans to xml and vice-versa.
* For the RDF representation, ProvToolbox relies on Sesame
* For the PROV-N representation, ProvToolbox relies on ANTLR, a parser generator converting a [Grammar for PROV-N] (https://github.com/lucmoreau/ProvToolbox/blob/master/prov-n/src/main/antlr3/org/openprovenance/prov/notation/PROV_N.g) into a Java parser.
* For the JSON conversion, ProvToolbox relies on GSON to convert to prov-json, further a [JSON Schema](https://github.com/lucmoreau/ProvToolbox/blob/master/prov-json/schema/prov-json-schema-v4.js) has been developed.