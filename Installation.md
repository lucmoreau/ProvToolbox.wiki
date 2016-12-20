# 1. Requirements
To build ProvToolbox, you need the following to be available in your executable PATH:
* `xmllint`: the xmllint, xml schema validator, needs to be in the path for prov-xml to compile
* `dot`: the dot executable (graphviz) needs to be in the path for prov-dot to compile

On linux:
* `rpm`: to create rpm files
* `genisoimage`: to create dmg image for macos x

The Travis configuration file lists explicit dependencies for a successful build https://github.com/lucmoreau/ProvToolbox/blob/master/.travis.yml

# 2. Building from source

To install from source, you need to checkout the source code and compile, by running
`mvn clean install`. 

## 2.1 Building on MacOSX

Installation on MacOSX requires the following configuration:

````
$ export MAVEN_OPTS=-Xmx512m
$ mvn install
````

Thanks to Satra (see https://github.com/lucmoreau/ProvToolbox/issues/44#issuecomment-11319862)



# 3. Installing Binary Release
Latest release `0.7.3`. 

Details from [[Releases]].

## 3.1 RPM (Red-Hat Package Manager)  binary release

```
rpm -U https://oss.sonatype.org/content/repositories/releases/org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3-rpm.rpm
```
or
```
rpm -U https://repo1.maven.org/maven2/org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3-rpm.rpm
```

## 3.2 Debian binary 

```
wget https://oss.sonatype.org/content/repositories/releases/org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3.deb

```
or
```
wget https://repo1.maven.org/maven2/org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3.deb
```
followed by:
```
dpkg --install provconvert-0.7.3.deb
```

## 3.3 MacOS X installer  

* http://openprovenance.org/java/installer/provconvert-0.7.3.dmg
* http://openprovenance.org/java/installer/provconvert-0.7.2.dmg

(Note that your setting should allow applications to be installed from anywhere.)

## 3.4 Other Platforms

Otherwise, there is no installer per se, but there is a zip archive, containing a binary executable  `provconvert` in the bin/ subdirectory. The latest binary release can be found at:
* https://oss.sonatype.org/content/repositories/releases/org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/provconvert/0.7.3/provconvert-0.7.3-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/provconvert/0.7.2/provconvert-0.7.2-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/toolbox/0.7.1/toolbox-0.7.1-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/toolbox/0.7.0/toolbox-0.7.0-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/toolbox/0.6.2/toolbox-0.6.2-release.zip
* http://search.maven.org/remotecontent?filepath=org/openprovenance/prov/toolbox/0.6.1/toolbox-0.6.1-release.zip
* http://openprovenance.org/java/maven-releases/org/openprovenance/prov/toolbox/0.6.0/toolbox-0.6.0-release.zip

# 4. Online Service

A service wrapping ProvToolbox and provconvert and offering a REST API to access the functionality
* https://provenance.ecs.soton.ac.uk/validator/view/translator.html

# 5. Man pages

https://github.com/lucmoreau/ProvToolbox/wiki/provconvert


# 6. Maven repository

ProvToolbox is now deployed on Maven central. There is no need to configure repositories.

# 7. Javadoc

* http://openprovenance.org/java/site/0_7_2/apidocs/
* http://openprovenance.org/java/site/0_7_1/apidocs/
* http://openprovenance.org/java/site/0_7_0/apidocs/
* http://openprovenance.org/java/site/0_6_2/apidocs/


# 8. Key Dependencies
* For the XML representation, ProvToolbox relies on JAXB converting beans to xml and vice-versa.
* For the RDF representation, ProvToolbox relies on Sesame
* For the PROV-N representation, ProvToolbox relies on ANTLR, a parser generator converting a [Grammar for PROV-N] (https://github.com/lucmoreau/ProvToolbox/blob/master/prov-n/src/main/antlr3/org/openprovenance/prov/notation/PROV_N.g) into a Java parser.
* For the JSON conversion, ProvToolbox relies on GSON to convert to prov-json, further a [JSON Schema](https://github.com/lucmoreau/ProvToolbox/blob/master/prov-json/schema/prov-json-schema-v4.js) has been developed.