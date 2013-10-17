Resources
---------

## resource

The RIM language uses the `resource` nomenclature to define a container for an entity or multiple entities.  e.g. the example resource below represents a `collection` of _Message_ entities.
<pre>
resource messages {
	type: collection
	entity: Message
	query: GETHelloMessage
}
</pre>

A `resource` MUST be given a unique name, it MUST provide a `view` `command` or _workflow_, and it MUST  represent either an `item` or a `collection` of an _entity_.  

To be considered valid, a RIM definition MUST define exactly one **initial** resource; all other resources MUST have at least one transition from another resource.


### view

A `command` or _workflow_ that will be executed when a safe transition to a state is issued.
<pre>
resource messages {
	type: collection
	entity: Message
	query: GETHelloMessage
}
</pre>


### actions

A list of `command` or _workflow_, separated by `;`, that will be executed when an unsafe transition to a state is made.
<pre>
resource messages {
	type: collection
	entity: Message
	actions: GETHelloMessage; UpdateMessage
}
</pre>


### relations

A list of relations that will be used in any links to this state.
<pre>
resource messages {
	type: collection
	entity: Message
	query: GETHelloMessage
	relations: "mylinkrelation"
}
</pre>


### type (deprecated at 0.4.0)

A `resource` can define one of two [types](http://tools.ietf.org/html/rfc6573) of resource; they are either an `item` or a `collection` 

**item**

An individual.

**collection**

A collection of individuals.



### initial resource

An `initial resource` is a special resource state that identifies a logical entry point to the interaction model.  It MAY be used by a runtime container to understand the starting point(s) of the resource graph, a runtime container MAY only bind resources to paths when they exist in the graph from this `initial` starting point.
<pre>
initial resource Root {
	type: item
	entity: ServiceDocument
	query: GETServiceDocument
}
</pre>

A set of resource interaction models MUST define one `initial` `resource`.


### exception resource

An `exception resource` is a special resource state used to catch interaction errors for resources which do not have an `onerror` handler.
<pre>
exception resource AirlineException {
	type: item
	entity: AirlineError
	query: GETException
}
</pre>


## resourceType

A `resourceTypes` defines a class of resource and the uri parameters / query paramters that it will accept.  NB - This feature replaces `item` and `collection` `type`s.

<pre>
rim Common {
	resourceType collection {
		description: "Declares a type of resource that contains a collection of entities"
		queryParameter page {
			description: "Supply a positive integer to request a subset of the Entities in the Collection."
		}
		queryParameter pageSize {
			description: "Supply a positive integer to request a limited number of rows be returned."
		}
	}

	resourceType item {
		description: "Declares a type of resource that contains an individual entity"
		identifier uriParameter id {
			description: "An identifier uri parameter, and the id part of the uri"
			uri: "/{id}"
		}
	}
}
</pre>