Relations
---------

## relation

A `relation` is a documentation mechanism and describes the resource interaction behaviour according to [RFC5988 Link Relations](http://tools.ietf.org/html/rfc5988#section-4)


<pre>
rim Common {
	relation collection {
		fqn: "collection"
		method: GET
		description: "See 'collection' in http://www.iana.org/assignments/link-relations/link-relations.xhtml"
	}

	relation item {
		fqn: "item"
		method: GET
		description: "See 'item' in http://www.iana.org/assignments/link-relations/link-relations.xhtml"
	}

	relation new {
		fqn: "http://www.temenos.com/rels/new"
		method: POST
		description: "Put your User-Agent, developer, and link relation documentation here"
	}

}
</pre>


### fqn

A `relation` MUST define a `fqn`.  The `fqn` element identifies this relation; it MAY use short form IANA registered [list](http://www.iana.org/assignments/link-relations/link-relations.xhtml) names for link relations or it MAY identify this relation with a fully qualified uri such as `<scheme name>:<domain>/rels/<relation name>`.  A User-Agent CAN attempt to dereference this `fqn`, but in accordance with [rfc5988](http://tools.ietf.org/html/rfc5988) this is only intended to be used as a globally unique name.


### method

A `relation` MAY define an HTTP method expected to be used on this resource.


### description

A `relation` MAY define a `description` element; `description` is a free form text field where you should describe how you intend a User-Agent to interact with this type of resource.


## Usage

See [resource relations](https://github.com/temenostech/IRIS/wiki/rim-spec/resources.md#relations)