# RIM _Resource Interaction Model_

The Resource Interaction Model (RIM) language allows you to quickly and easily create REST APIs for use by humans and machines.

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
	//view { GETHelloMessage }
	actions { GETHelloMessage }
end
</pre>

# Overview
