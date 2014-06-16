Events
------

## event

Define/describe the semantics of a transition to a resource.

A runtime container is expected to understand at least the primitive HTTP methods `GET`, `PUT`, `POST`, `DELETE`, `HEAD`, and `OPTIONS`.  These events can be given an alias to aide understanding in a domain where HTTP is not the normal conversational way of describing an interaction.

<pre>
	event GET {
		method: GET
		description: "A safe operation that returns the resource without making any changes on the server"
	}
	event DELETE {
		method: DELETE
		description: "An unsafe destructive operation that removes a resource on the server"
	}
</pre>

### alias

To communicate effectively in a given domain it is sometimes desirable to alias the HTTP methods with an alternate name.

<pre>
	event SEE {
		method: GET
		description: "View a resource"
	}
	event REMOVE {
		method: DELETE
		description: "Delete a resource"
	}
</pre>
