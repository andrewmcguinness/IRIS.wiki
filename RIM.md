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

The RIM language uses resources and transitions to define RESTful services; this manner of defining a service is very similar to a state machine or directional graph.  Resources are identified by name and all resources must be addressable from at least one other resource.  To create a RESTful service, as defined by Roy Fielding, resources must conform to four Uniform Interface constraints:  _identification of resources; manipulation of resources through representations; self-descriptive messages; and, hypermedia as the engine of application state_.  The RIM language ensures these constraints can be met at runtime by enforcing the resource naming, transition, metadata, and action semantics.


## resource

<pre>
resource messages
	collection Message
	view { GETHelloMessage }
end
</pre>

A `resource` MUST be given a unique name, it MUST provide a `view` `command` or _workflow_, and it MUST  represent either an `item` or a `collection` of an _entity_.  

To be considered valid, a RIM definition MUST define exactly one **initial** resource; all other resources MUST have at least one transition from other resource.


### view

A `command` or _workflow_ that will be executed when a safe transition to a state is issued.
<pre>
resource messages
	collection Message
	view { GETHelloMessage }
end
</pre>

NB - prior to 0.0.4 the first action was used as the view command. e.g.
<pre>
resource messages
	collection Message
	actions { GETHelloMessage }
end
</pre>




### actions

A list of `command` or _workflow_ that will be executed when an unsafe transition to a state is made.


### Transitions

**`->` transition**

Single transition.


**`*->` transition**

For each item transition.


**`-->` transition**

An auto transition.


## event

Define/describe the semantics of a transition to a resource.


## command

Define a command for use in an action, view, or workflow.


# Grammar

The RIM grammar in EBNF notation can be found here [RIMDsl.xtext](https://github.com/aphethean/IRIS/blob/master/interaction-dsl/com.temenos.interaction.rimdsl/src/com/temenos/interaction/rimdsl/RIMDsl.xtext).  This grammar when used with XText can provide an Eclipse based editor for the RIM language.