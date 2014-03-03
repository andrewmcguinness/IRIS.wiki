## 0.0.1 (20120815)

* interaction-sdk to create basic JPA mockresponders from an EDMX
* OData Provider based on [OData4j](http://code.google.com/p/odata4j/) jax-rs Provider
* OData Commands
* OData Bridge Commands
* interaction-odata-notes example that demonstrates a simple one to many relationship
* HAL Provider using [HalBuilder](https://github.com/HalBuilder)
* interaction-hateoas-simple example that drives an interaction with Hypermedia
* DOT graph output to display interaction graph

## 0.0.2 (20121011)

* interaction-sdk support for Edm.DECIMAL, Edm.DATETIME, Edm.STRING, Edm.INT16, Edm.INT32 types
* interaction-sdk support for parsing navigation properties from the edmx
* interaction-mashup-twitter mashup example that uses Twitter4J library
* Improved DOT graph output to show state transitions
* Added support for links from each element in a collection

## 0.1.0  (November 2012)

* Added support for deployment in JBoss 5.1
* Introduced IRIS entity metadata for use at runtime
* Created jax-rs Atom (OData) Provider based on Apache Abdera
* Introduced XText based domain specific language to define the Resource Interaction Model

## 0.2.0 (Feb 2013)
* HTML5 User-Agent that uses ODataJS client library to navigate an IRIS OData service.
* Improved support for OData link relations including 'edit' relation for CRUD interactions.
* Created jax-rs XHTML Provider
* Added maven plugin to interaction SDK (interaction-rim-plugin) to generate interaction behaviour from RIM
(planned)
* Initial runtime support for conditional link evaluation

## 0.3.0 (September 2013)
* RIM exception resource for error responses
* Interaction SDK Adapters interface
* Upgraded OData4J dependency to 0.7.0
* OData support for Bag via an extension
* Mule integration commands
* Sync callout workflow [Resource actions](https://github.com/temenostech/IRIS/wiki/resources#wiki-actions) 

## 0.4.0 (March 2014)
* RIM namespaces and imports
* ETAG support
* Create the SDK as a standalone package that includes various 'adapters'
* OData / EDMX adapter
* Maven dependency to include additional adapters
* Support for HAL dereferencable link relation documentation
* Resource aggregation [Embedded transitions](https://github.com/temenostech/IRIS/wiki/transitions#wiki-embedded)

## 0.5.0 (development - Aug 2014)
* URI templates
* Compact URI's (curie)
* Dynamic resource transitions
* Generic Eclipse plugin to facilitate authoring and usage of custom adapters
* Resource cache TTL and modified since support

0.6.0 (Feb 2015)
* .NET IRIS runtime
