# Mapping PROV Qualified Names to `xsd:QName`
## 1. Introduction

PROV-DM defines a PROV Identifier as a [_Qualified Name_](http://www.w3.org/TR/prov-dm/#term-qualified-name) with the following definition: _A qualified name is a name subject to namespace interpretation. It consists of a namespace, denoted by an optional prefix, and a local name_. PROV-DM stipulates that a qualified name can be mapped into an IRI by concatenating the IRI associated with the prefix and the local part.

PROV-N provides a concrete syntax for [prov:QUALIFIED_NAME](http://www.w3.org/TR/prov-n/#prod-QUALIFIED_NAME), further noting that a PROV-N qualified name QUALIFIED_NAME can be mapped to a valid IRI [RFC3987] by concatenating the namespace denoted its local name to the local name, whose \-escaped characters have been unescaped by dropping the character '\' (backslash).

[PROV-XML](http://www.w3.org/TR/prov-xml/#identifier-conventions) defines the type of both the `prov:id` and `prov:ref` xml-attributes to be `xsd:QName` as that is the XSD datatype that most closely matches the qualified name definition by PROV-DM. Care should be taken when generating PROV identifier values in PROV-XML such that there is a known mapping to a URI.

A further note adds:
>The xsd:QName datatype is more restrictive than the QualifiedName defined in [PROV-N], e.g. PROV-N allows local names to start with numbers, therefore valid identifier values in [PROV-N] serializations have to potential to not be valid identifier values in PROV-XML. It is recommended to enhance interoperability that provenance users strive to always use identifier schemes that map to valid xsd:QNames and URIs.

While this suggestion may work well for applications that are in full control of the design of their identifiers, this suggestion is not workable for applications, such as ProvToolbox, expected to consume arbitrary provenance in arbitrary representations. Any form of URI needs to be mapped to a Qualified Name for PROV-N and to an `xsd:QName` for PROV-XML.

This limitation was recognized by the Provenance Working Group, a beginning of solution was outlined in [email discussions](https://lists.w3.org/Archives/Public/public-prov-wg/2013May/0036.html), but never made it to the PROV-XML specification.

The purpose of this document is to outline the mapping process of Qualified Names to `xsd:QName` adopted by ProvToolbox.   

## 2. A Reversible Encoding

The suggestion outlined in [email discussions](https://lists.w3.org/Archives/Public/public-prov-wg/2013May/0036.html) was escaping Qualified Names in an unspecified way, and was relying on a separate explicit URI representation, for converting PROV-XML representations back into other PROV formats.  Based on experience with ProvToolbox, we felt it would negatively affect the readability of PROV-XML. 

Instead, we have implemented a reversible encoding from Qualified Name to `xsd:QName`, which allows such `xsd:QName` to be converted back to Qualified Name.  

### 2.1 Underscore-encoding

There already exists an encoding scheme that is reversible: [Percent encoding](https://en.wikipedia.org/wiki/Percent-encoding) as used in URIs.  However, the character % is not valid in `xsd:QName`. So, instead, we had to choose a character that is valid in local names and was not too frequently used,  because itself would have to be escaped.

After consideration, it was decided to use _ (Underscore).



### 2.2 Start-escaping

The first character of an `xsd:QName` local name is expected to belong to a restricted subset of characters. For instance, a local name cannot start with a digit.  Therefore, after underscore-encoding a local name, we further escape the first character with a _ (Underscore) if it not a valid start character.

## 3. Examples

The following table illustrates a few conversions.

<table>
<tr><td>prov:QUALIFIED_NAME(*)</td><td>xsd:QName</td><td>Comment</td></tr>
<tr><td>ex:abc</td><td>ex:abc</td><td>Provly identifier, no escaping required</td></tr>
<tr><td>ex:abc01</td><td>ex:abc01</td><td>Provly identifier, no escaping required</td></tr>
<tr><td>ex:01</td><td>ex:_01</td><td>QName starting by a non PN_CHAR_START to be escaped with _</td></tr>
<tr><td>ex:</td><td>ex:_</td><td>empty local name mapped to _</td></tr>
<tr><td>ex:_</td><td>ex:___</td><td>_ escaped, and escaped again since at the start</td></tr>
<tr><td>ex:a01b_c</td><td>ex:a01b__c</td><td>Escape _</td></tr>
<tr><td>ex:a@b</td><td>ex:a_40b</td><td>Mapping of @ to _40</td></tr>
<tr><td>ex:a~b</td><td>ex:a_7Eb</td><td>Mapping of  ~ to _7E</td></tr>
<tr><td>ex:a&b</td><td>ex:a_26b</td><td>Mapping of  & to _26</td></tr>
<tr><td>ex:a+b</td><td>ex:a_2Bb</td><td>Mapping of + to _2B</td></tr>
<tr><td>ex:a*b</td><td>ex:a_2Ab</td><td>Mapping of * to _2A</td></tr>
<tr><td>ex:a#b</td><td>ex:a_23b</td><td>Mapping of # to _23</td></tr>
<tr><td>ex:a$b</td><td>ex:a_24b</td><td>Mapping of $ to _24</td></tr>
<tr><td>ex:a!b</td><td>ex:a_21b</td><td>Mapping of ! to _21b</td></tr>
<tr><td>ex:a01/bc</td><td>ex:a01_2Fbc</td><td>Mapping of / to _2F</td></tr>
<tr><td>ex:a01b\c</td><td>ex:a01b_5Cc</td><td>Mapping of \ to _5C</td></tr>
<tr><td>ex:a01b=c</td><td>ex:a01b_3Dc</td><td>Mapping of = to _3D</td></tr>
<tr><td>ex:a01b'c</td><td>ex:a01b_27c</td><td>Mapping of ' to _27</td></tr>
<tr><td>ex:a01b(c</td><td>ex:a01b_28c</td><td>Mapping of ( to _28</td></tr>
<tr><td>ex:a01b)c</td><td>ex:a01b_29c</td><td>Mapping of ) to _29</td></tr>
<tr><td>ex:a01b,c</td><td>ex:a01b_2Cc</td><td>Mapping of , to _2C</td></tr>
<tr><td>ex:a01b:c</td><td>ex:a01b_3Ac</td><td>Mapping of : to _3A</td></tr>
<tr><td>ex:a01b;c</td><td>ex:a01b_3Bc</td><td>Mapping of ; to _3B</td></tr>
<tr><td>ex:a01b[c</td><td>ex:a01b_5Bc</td><td>Mapping of [ to _5B</td></tr>
<tr><td>ex:a01b]c</td><td>ex:a01b_5Dc</td><td>Mapping of ] to _5D</td></tr>
<tr><td>ex:a01b.c</td><td>ex:a01b.c</td><td>. permitted in QName</td></tr>
<tr><td>ex:a01bc.</td><td>ex:a01bc.</td><td>. permitted at end of QName</td></tr>
<tr><td>ex:='(),_:;[].@~</td><td>ex:__3D_27_28_29_2C___3A _3B_5B_5D._40_7E</td><td>Escape them all except .</td></tr>
<tr><td>ex:?a\=b</td><td>ex:__3Fa_5C_3Db</td><td>Escape symbols</td></tr>
<tr><td>ex:55348dff-4fcc-4ac2-ab56-641798c64400</td><td>ex:_55348dff-4fcc-4ac2-ab56-641798c64400</td><td>Escaping of a UUID-like QualifiedName</td></tr>
<tr><td>ex:À-ÖØ-öø-˿Ͱͽ</td><td>ex:À-ÖØ-öø-˿Ͱͽ</td><td>Support for Unicode</td></tr>
</table>

(*) Note that the prov:QUALIFIED_NAME column displays unescaped Qualified Names. So, the correct syntax for `ex:a01bc.` is `ex:a01bc\.` since . is not allowed in final position.

## 4. Provly Identifiers 

[PROV-XML](http://www.w3.org/TR/prov-xml/#identifier-conventions) makes the following suggestion.
> It is recommended to enhance interoperability that >provenance users strive to always use identifier schemes > that map to valid xsd:QNames and URIs.

We call these "provly identifiers". For instance ex:ab01 is a "provly identifier", since it is both a PROV-N Qualified Name and a `xsd:QName`.

## 5. ProvToolbox support

The class [org.openprovenance.prov.model.QualifiedNameUtils](http://openprovenance.org/java/site/latest/apidocs/org/openprovenance/prov/model/QualifiedNameUtils.html) offers conversion methods implementing the encoding describe in this section.

The method [toQName()](http://openprovenance.org/java/site/prov/apidocs/org/openprovenance/prov/model/QualifiedName.html#toQName--) implements the encoding describes in Section 2.

## 6. Conclusion

We recognize that this solution is our own, and in a sense, is not inter-operable. Other solutions are possible.  But, one such solution  (or more) is required to support inter-operable conversions between PROV-XML and the other representations.

A consequence of releasing ProvToolbox 0.7.0 with support for this encoding is that PROV-XML documents previously generated may not be readable if they don't support this encoding.

A future version of PROV will have to specify the mapping between PROV representations, and specifically, will have to address the mapping of PROV-N identifier to xsd:QName, as mandated by PROV-XML. The solution presented here will be an input to this standardization effort.


##