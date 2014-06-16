Transitions
-----------

## transition

Transitions are mostly commonly represented as [links](http://tools.ietf.org/html/rfc5988) through a given [media type](http://tools.ietf.org/html/rfc4288).  They are the main way we provide state or context to our application interactions and they define how a User-Agent can interact with our service.

### Individual

**`->` transition**

Single transition.

<pre>
initial resource root {
	type: item
	entity: ROOT
	actions [ Noop ]
	path: "/"
	GET -> messages
}

resource messages {
	type: collection
	entity: Message
	view: GETHelloMessage
}
</pre>


### ForEach

**`*->` transition**

For each item transition.


### Auto

**`-->` transition**

Defines an auto transition.  An auto transition allows processing of a request with one resource and producing a response from another.  A typical use case for create may require the request to be processed and use an auto transition to the created resource item.

<pre>
resource create {
	type: item
	entity: Note
	actions [ CreateEntity ]
	path: "/notes"
	GET --> note
}

resource note {
	type: item
	entity: Note
	view: GETEntity
	path: "/notes/{id}"
}
</pre>


### Redirect

**`->>` transition**

Defines a redirect transition.  A redirect transition informs the User-Agent that the resource they are seeking can be found somewhere else.  At 0.5.0 these transitions cannot be conditional (this means exactly one redirect transition for one a resource) and pass all query parameters.


### Embedded

**`+->` transition**

Defines an embedded transition.  An embedded transition eagerly fetches the target resource and makes the resulting EntityResource or CollectionResource available to the representation stage (the ResourceProvider in jax-rs).

<pre>
initial resource root {
	type: item
	entity: ROOT
	actions [ Noop ]
	path: "/"
	GET +-> profile
}

resource profile {
	type: item
	entity: UserProfile
	view: GETEntity
}
</pre>


### Dynamic

**`-> "literal"` transition**

Defines a dynamic transition.  A dynamic transition can use a string literal resource name or a property of the fetched entity to define a transition to a target resource.  At runtime the `"literal"` value will be used during a resource lookup while creating the link, failure to resolve the target resource MUST result in a runtime exception i.e. a 500 error.

<pre>
resource profile {
	type: item
	entity: UserProfile
	view: GETEntity
	// Menu is a property of the UserProfile entity
	GET -> "{Menu}"
}
</pre>


### Linkage

A transition from one `resource` to another may be loosely defined, dynamic or transient in nature.  In such cases it is necessary to define the transition linkage parameters.  e.g. the _flights_ resource in the following example uses the _flightID_ field from the _Flight_ entity to transition to the _flight_ resource, where _flight_ requires an _id_ path parameter. 
<pre>
resource flights {
	type: collection
	entity: Flight
	view: GETEntities
	path: "/Flight"
	GET *-> flight {
		parameter id {
			value: "{flightID}"
		}
	}
}

resource flight {
	type: item
	entity: Flight
	view: GETEntity
	path: "/Flight({id})"
}
</pre>


### MultiLinkage

A transition from one `resource` to another may require more than one parameter.  The syntax for defining a transition between these resource can use many `parameter` elements as above e.g.
<pre>
resource flights {
	type: collection
	entity: Flight
	view: GETEntities
	path: "/Flight"
	GET *-> flight {
		parameter id {
			value: "{flightID}"
		}
		parameter abc {
			value: "somevalue"
		}
	}
}
</pre>

or a short form as follows
<pre>
resource flights {
	type: collection
	entity: Flight
	view: GETEntities
	path: "/Flight"
	GET *-> flight {
		parameters [ id="{flightID}", abc="somevalue" ]
	}
}
</pre>




### Conditionals

A transition from one `resource` to another may be conditional on the existence or non-existence of another resource.  For example, a successful update may transition to the `item` whereas an unsuccessful update may remove the resource and require a transition to the `collection`.  In such cases it is possible to define conditional link expressions using the `OK()` and `NOT_FOUND()` functions.  It is possible to use these transition conditions on all types of transitions.
<pre>
initial resource A {
	type: collection
	entity: ENTITY
	view: GetEntities
	GET *-> B
}
resource B {
	type: item
	entity: ENTITY
	view: GetEntity
	PUT -> B_pseudo
}
resource B_pseudo {
	type: item
	entity: ENTITY
	actions [ PutEntity ]
	GET --> A {
		condition: NOT_FOUND(B)
	}
	GET --> B {
		condition: OK(B)
	}
}
</pre>
