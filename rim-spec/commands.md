Commands
--------

## command

Define a command for use in an action, view, or workflow.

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
