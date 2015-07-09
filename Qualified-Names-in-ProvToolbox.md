The topic of "qualified names" is complex, since it involves the notion of [QName](http://www.w3.org/TR/2009/REC-xml-names-20091208/#NT-QName) in XML, the notion of [PrefixedName](http://www.w3.org/TR/rdf-sparql-query/#rPrefixedName) in Sparql/turtle, and the notion of [prov:QUALIFIED_NAME](http://www.w3.org/TR/prov-n/#prod-QUALIFIED_NAME) in PROV-N.

ProvToolbox uses the class [org.openprovenance.prov.model.QualifiedName](http://openprovenance.org/java/site/latest/apidocs/org/openprovenance/prov/model/QualifiedName.html) to represent qualified names.

## Default XSD namespace

[PROV-DM](http://www.w3.org/TR/prov-dm/#namespaces), [PROV-N](http://www.w3.org/TR/prov-n/#notational-conventions), [PROV-O](http://www.w3.org/TR/prov-o/#namespaces) all use http://www.w3.org/2000/10/XMLSchema# as the XML Schema Namespace URI.  Since 0.7.0, it is also the default in ProvToolbox.




## Encoding of type as a prov:QUALIFIED_NAME

## Handling of xsd:QName

