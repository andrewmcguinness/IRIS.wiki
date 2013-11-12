RIM:  Resource Interaction Model
================================

Abstract
--------

The Resource Interaction Model (RIM) is a language that describes Hypermedia APIs.  This specification provides all the information necessary to describe an Hypermedia API; create API server implementations; and to create API user documentation from RIM API definitions.

Introduction
------------

This specification describes RIM.  RIM is a conceptual level language that allows you to quickly and easily create REST APIs for use by humans and machines.

Conventions
-----------

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [RFC2119].

Overview
--------

The RIM language uses resources and transitions to define RESTful services; this manner of defining a service is very similar to a state machine or directional graph.  Resources are identified by name and all resources must be addressable from at least one other resource.  To create a RESTful service, as defined by Roy Fielding, resources must conform to four Uniform Interface constraints:  _identification of resources; manipulation of resources through representations; self-descriptive messages; and, hypermedia as the engine of application state_.  The RIM language ensures these constraints can be met at runtime by enforcing the resource naming, transition, metadata, and action semantics.


_HelloWorld.rim_
<pre>
rim HelloWorld {
// Define the HTTP methods your intend to use and a nice name if you prefer [alias] [HTTP method]
event SEE {
	method: GET
}

// Define a set of commands available to your resources.
// Generally a small set of commands will be reused for a number of resources.
command	GETEntities
command Noop {
	properties [ configuration_props="optional" ]
}

// Define a resource that is nothing more than a link to some messages
initial resource root {
	type: item
	entity: ROOT
	view: Noop
	path: "/"
	SEE -> messages
}

// Define a resource that will show a collection of messages
resource messages {
	type: collection
	entity: Message
	view: GETEntities
}
}
</pre>


Grammar
-------

The RIM grammar in EBNF notation can be found here [RIMDsl.xtext](https://github.com/aphethean/IRIS/blob/master/interaction-dsl/com.temenos.interaction.rimdsl/src/com/temenos/interaction/rimdsl/RIMDsl.xtext).  This grammar when used with XText can provide an Eclipse based editor for the RIM language.