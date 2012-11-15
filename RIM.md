# Resource Interaction Model

The Resource Interaction Model (RIM) language allows you to quickly and easily create REST APIs for use by humans and machines.

_HelloWorld.rim_
<pre>
events
	GET
end

commands
	GETHelloMessage properties
	Noop properties
end

initial resource root
	item ROOT
	actions { Noop }
	path "/"
	GET -> messages
end

resource messages
	collection Message
	view { GETHelloMessage }
end
</pre>

# Overview

The RIM language composes RESTful services in a manner very similar to a state machine or directional graph.  Resources are defined by name and all resources must be addressable from at least one other resource.  The REST Uniform Interface constraints, as defined by Roy Fielding, lend themselves to defining resources in this way as a valid REST resource should be _identification of resources; manipulation of resources through representations; self-descriptive messages; and, hypermedia as the engine of application state._ 