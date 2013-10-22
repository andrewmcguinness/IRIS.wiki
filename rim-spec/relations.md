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
		description: "See 'item' in http://www.iana.org/assignments/link-relations/link-relations.xhtml"
	}

}
</pre>


### fqn

(required)

Fully qualified link relation name.  Where this relation defines an IANA registered link relation it may appear in a shortened form such as 'collection', 'item', 'edit', etc rather than the fully qualified form such as `<protocol>:<host>/rels/<relation name>`


### method

(optional)

The HTTP method expected to be used on this resource.


### description

(optional)

The description element is a free form text field where you should describe how you intend a User-Agent to interact with this type of resource.


## Usage

See [resource relations](https://github.com/temenostech/IRIS/wiki/rim-spec/resources.md#relations)