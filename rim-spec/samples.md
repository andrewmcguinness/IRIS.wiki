## HelloWorld

A very trivial example that contains no transitions and is indeed too trivial to be called an hypermedia API, but is a useful introduction to the RIM syntax.

<pre>

rim HelloWorld {

	command GetUsingQueryParameters {
		description: "Use the query parameters to populate our Message entity"
		type: safe
	}

	resource Echo {
		entity: Message
		view: GetUsingQueryParameters
	}

}


</pre>


## HelloSomeone

A very trivial example that contains one transition and is quite probably the simplest example of an hypermedia API.

<pre>

rim HelloSomeone {

	event GET {
		method: GET
		description: "Fetch a resource"
	}

	command GetUsingQueryParameters {
		description: "Use the query parameters to populate our Message entity"
		type: safe
	}

	resource Root {
		GET -> Echo {
			parameter name {
				value: "Aaron"
			}
		}
	}

	resource Echo {
		queryParameter name {
			description: "The name of a person to say hello to."
		}
		entity: Message
		view: GetUsingQueryParameters
	}

}


</pre>

## Notes

A simple CRUD (Create, Read, Update, Delete) type example that creates an hypermedia api with links from a collection to individual items; deletes items; creates new items; and updates items.

<pre>

// This is what a comment looks like
domain SimpleModel {
rim Common {

	event CREATE {
		method: POST
		description: "Create a resource"
	}
	event UPDATE {
		method: PUT
		description: "Replace a resource"
	}
	event DELETE {
		method: DELETE
		description: "Remove resource"
	}
	event GET {
		method: GET
		description: "Fetch a resource"
	}

	command CreateEntity {
		description: "Create an entity"
		type: unsafe
	}
	command GetEntity {
		description: "Fetch a single entity"
		type: safe
	}
	command GetEntities {
		description: "Fetch a collection of entities"
		type: safe
	}
	command UpdateEntity {
		description: "Update an entity"
		type: unsafe
	}
	command DeleteEntity {
		description: "Delete an entity"
		type: unsafe
		// an example of specifying command properties in the RIM, typically logical configuration e.g. hosts, ports, etc. would be an implementation concern and be specified in the hypermedia servers configuration files
		properties [
			abc: "123", xyz: "blah"
		]
	}
	command NoopGetOK {
		description: "Implement a query, but do nothing and always return success result"
		type: safe
	}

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
		identifier pathParameter id {
			description: "An identifier path parameter, and will form the id part of the logical uri"
			path: "/{id}"
		}
	}

} // end Common


rim Notes {
	use SimpleModel.Common.*

	// all resources in this 'rim' will be based from '/notes'
	path: "/notes"

	resource notes {
		type: collection
		entity: Note
		view: GetEntities
		POST -> newNote
		// TODO could this dot notation e.g. 'entity.id' be removed?  Parameters could be made implicitly available if the entity property or query/path parameter of the same name is available
		GET *-> note {
			parameter id {
				value: entity.id
			}
		}
		GET *-> noteDocument
		DELETE *-> deletedNote {
			title: "Delete a note"
			parameter noteID {
				value: "{id}"
			}
			// 'test' parameter:  it is not essential for parameters to exist on the target resource to be passed
			parameter test {
				value: "test"
			}
			// can only delete if signed in
			condition: OK(UserProfile)
		}
	}

	resource UserProfile {
		view: NoopGetOK
	}

	resource note {
		type: item
		entity: Note
		view: GetEntity
		DELETE -> deletedNote {
			parameter noteID {
				value: "{id}"
			}
			// can only delete if signed in
			condition: OK(UserProfile)
		}
	}

	resource deletedNote {
		type: item
		entity: Note
		actions [ DELETENote ]
		GET --> notes
	}

	resource newNote {
		type: item
		entity: ID
		relations [{ fqn: "http://www.temenos.com/rels/new" }]
		actions [ CreateEntity ]
		path: "/new"
		PUT --> note {
			title: "Update the note"
		}
	}

}
}

</pre>


## External

A example that creates an hypermedia api with links to external, non RIM, resources and blob/streaming type resources.

<pre>

domain External {
rim Common {

	event GET {
		method: GET
		description: "Fetch a resource"
	}

	command NoopGET {
		description: "Implement a query, but do nothing"
		type: safe
	}
	command GetPDFDocument {
		description: "Implement a fetch from document server that only returns PDF files"
		type: safe
	}

	resourceType collection {
		description: "Declares a type of resource that contains a collection of entities"
	}
	resourceType item {
		description: "Declares a type of resource that contains an individual entity"
		identifier pathParameter id {
			description: "An identifier path parameter, and will form the id part of the logical uri"
			path: "/{id}"
		}
	}

} // end Common

rim CompanyNotes {
	use External.Common.*

	// Each resource in this RIM is made available within the context of a specific company
	basepath: "/{companyid}"

	resource Root {
		GET -> Echo {
			parameter name {
				value: "Aaron"
			}
		}
	}

	// logically this resources path is /{companyid}/documents
	resource documents {
		type: collection
		entity: Document
		view: GetEntities
		path: "/documents"
		GET *-> originalDocument {
			parameter docID {
				value: entity.gdocid
			}
		}
		GET *-> signedDocument {
			parameter docID {
				value: entity.id
			}
		}
	}

	// this resource is just a place holder for an external link
	// logically this resources uri is https://docs.google.com/document/d/{docID}
	external resource originalDocument {
		entity: Empty
		view: NoopGet
		mediaTypes: "application/pdf", "application/msword"
		baseUri: "https://docs.google.com/document/d"
		path: "/{docID}"
		queryParameter docID {
			description: "The document identifier"
			binding: required
		}
	}

	// this hits a document server
	// logically this resources path is /documents/{docID}
	external resource signedDocument {
		entity: Note
		view: GetPDFDocument
		mediaTypes: "application/pdf"
		baseUri: ""
		path: "/documents/{docID}"
		pathParameter docID {
			description: "The document identifier"
			binding: required
		}
	}

}
}

</pre>