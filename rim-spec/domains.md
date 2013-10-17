Organising your source
----------------------

The Resource Interaction Model (RIM) language provides a scoping and reuse facility to help you organise your interaction model.  Once you have identified `events`, `commands` or `resource`s that you want to isolate or reuse you can simply wrap them in a `domain` and then `use` your model in a number of other source files.

<pre>
domain Common {
	rim Global {
		command NoopGET {
			description: "A command that does nothing"
			type: safe
		}
		resourceType collection {
			description: "Declares a type of resource that contains a collection of entities"
		}
	}
}

domain TestDomain {
    use Common.Global.*
    use ONE.*
    
    rim ONE {
        initial resource A {
			type: collection
			entity: ENTITY
			query: NoopGET
			GET -> TestDomain.TWO.B
		}
    }
    rim TWO {
        initial resource B {
			type: collection
			entity: ENTITY
			query: NoopGET
			GET -> ONE.A
			GET -> A
        end
    }
}
</pre>

## domain

The RIM language uses the `domain` nomenclature to define a container for one or more `rim` objects.  e.g. the example domain TestDomain above defines a `domain` with one resource interaction model (`rim`).

A `domain` MUST be given a unique name, it MUST define at least one `rim`.


## rim

The RIM language uses the `rim` nomenclature to define a container for one or more `resource` objects.  e.g. the example `rim` TestDomain.TWO above defines one `resource` called B.

A `rim` MUST be given a unique name, it MUST define at least one `events`, `commands`, or `resource`.
