current work

* xx

`0.3.0`
* significant refactoring in view of ORM based persistence
* introduced package prov-model specifying the interface of beans, and core factory functionality
* prov-xml (and future prov-sql) to implement these interfaces
* redefined the interface to location/value/role/typ. Instead of returning arbitrary objects, they return instances of Location/Value/Role/Type, all subclasses of TypedValue
* minimized patching of auto-generated beans by configuring bindings.xjc
* nice accessors to statements in bundles/documents
* better alignment with w3c schema (though no support for extensions)
* using IDRef instead of XXRef

`0.2.3`

* display of bundles in prov-dot
* title option in prov-dot

`0.2.2`

* aligned schema for prov-dictionary

`0.2.1`

* bug fix

`0.2.0`

* support for latest prov-xml schema
* support for prov-dictionary in Java, prov-n, prov-json, and prov-xml
* conversion of prov-dictionary from Java to rdf
* Various bug fixes

`0.1.3` 

* in prov-convert, support for namespace prefix declaration
* in prov-convert, pdf output
* prov-dot improvements

`0.1.2` (CR implementation release)

* support for ProvValidator http://provenance.ecs.soton.ac.uk/

`0.1.1` (Xmas release)

* Refactor converters to/from Rdf 
* Aligned xml schema for specialization/alternate
* Membership support in rdf

 
`0.1.0`

* Refactored converters
* Deprecated old traversal classes. They will be deleted in next release.

`0.3.0`

* Version included in prov-translator service, launched on Dec 17th