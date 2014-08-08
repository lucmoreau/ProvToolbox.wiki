# Requirements
To build ProvToolbox, you need the following to be available in your executable PATH:
* `xmllint`: the xmllint, xml schema validator, needs to be in the path for prov-xml to compile
* `dot`: the dot executable (graphiz) needs to be in the path for prov-dot to compile


# Building from source

To install from source, you need to checkout the source code and compile, by running
`mvn clean install`. 

## Building on MacOSX

Installation on MacOSX requires the following configuration:

````
$ export MAVEN_OPTS=-Xmx512m
$ mvn install
````

Thanks to Satra (see https://github.com/lucmoreau/ProvToolbox/issues/44#issuecomment-11319862)



# Installing Binary Release
Latest release `0.6.0`. Details from [[Releases]].

There is no installation procedure per se, but there is a zip archive, containing a binary executable. The latest binary release can be found at:
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/toolbox/0.6.1/toolbox-0.6.1-release.zip
* http://openprovenance.org/java/maven-releases/org/openprovenance/prov/toolbox/0.6.0/toolbox-0.6.0-release.zip

In the toolbox subproject, an executable `provconvert` will be generated in subdirectory `toolbox/target/appassembler/bin/`.


Man pages: https://github.com/lucmoreau/ProvToolbox/wiki/provconvert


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

Further explanation can be found in the tutorials: https://github.com/lucmoreau/ProvToolbox/#tutorials

# Javadoc

http://openprovenance.org/java/site/0_6_0/apidocs/


# Key Dependencies
* For the XML representation, ProvToolbox relies on JAXB converting beans to xml and vice-versa.
* For the RDF representation, ProvToolbox relies on Sesame
* For the PROV-N representation, ProvToolbox relies on ANTLR, a parser generator converting a [Grammar for PROV-N] (https://github.com/lucmoreau/ProvToolbox/blob/master/prov-n/src/main/antlr3/org/openprovenance/prov/notation/PROV_N.g) into a Java parser.
* For the JSON conversion, ProvToolbox relies on GSON to convert to prov-json, further a [JSON Schema](https://github.com/lucmoreau/ProvToolbox/blob/master/prov-json/schema/prov-json-schema-v4.js) has been developed.