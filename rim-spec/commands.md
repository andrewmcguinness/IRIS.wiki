Commands
--------

## command

Define a command for use in an action, query, or workflow.

<pre>
	command GetEntity {
		description: "Fetch a single entity"
		type: safe
	}
	command GetEntities {
		description: "Fetch a collection of entities"
		type: safe
		properties [
			abc="123", xyz="blah"
		]
	}
</pre>
