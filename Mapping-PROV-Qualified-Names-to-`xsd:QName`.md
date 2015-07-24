# Mapping PROV Qualified Names to `xsd:QName`
## Introduction

PROV-DM defines a PROV Identifier as a [_Qualified Name_](http://www.w3.org/TR/prov-dm/#term-qualified-name) with the following definition: _A qualified name is a name subject to namespace interpretation. It consists of a namespace, denoted by an optional prefix, and a local name_. PROV-DM stipulates that a qualified name can be mapped into an IRI by concatenating the IRI associated with the prefix and the local part.

PROV-N provides a concrete syntax for [prov:QUALIFIED_NAME](http://www.w3.org/TR/prov-n/#prod-QUALIFIED_NAME), further noting that a PROV-N qualified name QUALIFIED_NAME can be mapped to a valid IRI [RFC3987] by concatenating the namespace denoted its local name to the local name, whose \-escaped characters have been unescaped by dropping the character '\' (backslash).

[PROV-XML](http://www.w3.org/TR/prov-xml/#identifier-conventions) defines the type of both the `prov:id` and `prov:ref` xml-attributes to be `xsd:QName` as that is the XSD datatype that most closely matches the qualified name definition by PROV-DM. Care should be taken when generating PROV identifier values in PROV-XML such that there is a known mapping to a URI.

A further note adds:
>The xsd:QName datatype is more restrictive than the QualifiedName defined in [PROV-N] (e.g. PROV-N allows >local names to start with numbers), therefore valid identifier values in [PROV-N] serializations have to >potential to not be valid identifier values in PROV-XML. It is recommended to enhance interoperability that >provenance users strive to always use identifier schemes that map to valid xsd:QNames and URIs.



##