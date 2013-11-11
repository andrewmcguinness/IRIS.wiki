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


### onerror

The `onerror` keyword declares an error handler which enables resources to delegate the error handling to other resources. 
<pre>
resource flights {
	type: collection
	entity: Flight
	query: GETEntities
	uri: "/Flight"
	GET *-> flight {
		parameter id {
			value: "{flightID}"
		}
	}
	onerror --> flightError
}

resource flightError {
	type: item
	entity: FlightError
	query: GETFlightError
}
</pre>
The result of executing the view action on the error resource will be returned as the response of the current request. It may be desirable to return a link to an error details resource in case the current request should return something else such as e.g. a summary of errors.
<pre>
resource flights {
        ...
	onerror --> flightErrorSummary
}

resource flightErrorSummary {
	type: item
	entity: FlightErrorSummary
	query: GETFlightErrorSummary
	GET -> flightErrors
}

resource flightErrors {
	type: item
	entity: FlightError
	query: GETFlightErrors
}
</pre>
The additional complexity involved in this step is that a user will have to access flightErrors with a separate request. It is therefore the responsibility of the GETFlightErrorSummary command to store the errors details and GETFlightErrors to retrieve it from intermediate storage. This storage area could be the resource manager, an in-memory database or a cache.
