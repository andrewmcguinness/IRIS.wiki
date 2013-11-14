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


### commandproperties

A `command` MAY define `properties` that will be provided to the logical command implementation that is bound in the hypermedia server.  These commands can be used for anything such as messages or flow control in generic commands, but it is recommended that any physical configuration details e.g. hosts or ports are configured only within the deployed environment.
<pre>
command GETHelloMessage {
	description: "Fetch a simple greeting message"
	type: safe
	properties [ greeting="Hey" ]
}
</pre>