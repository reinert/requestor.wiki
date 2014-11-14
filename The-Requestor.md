Requestor is the main class for using Requestor API. It acts as a manageable container, responsible for providing useful instances (mostly [Requests](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestDispatcher.html)) according to the conditions is has been configured. In it, you can register elements like [Serializers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/Serializer.html), [Deserializers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/Deserializer.html), [Request Filters](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestFilter.html), [Response Filters](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/ResponseFilter.html), [Providers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Provider.html), etc. Also you can set some configurations like the default content-type of all requests and responses.

In order to obtain an instance of Requestor, you must resort to deferred binding:
```java
Requestor requestor = GWT.create(Requestor.class);
```

Requestor is an expensive object, so you should use it as a singleton.

Every registration made in the Requestor returns a [HandlerRegistration](http://www.gwtproject.org/javadoc/latest/com/google/web/bindery/event/shared/HandlerRegistration.html) object, allowing you to later undo this operation by calling `handlerRegistration.removeHandler()`.

### Registrations
* [addRequestFilter](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addRequestFilter(io.reinert.requestor.RequestFilter)) - Register a RequestFilter to enhance all outgoing requests from this Requestor.
* [addResponseFilter](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addResponseFilter(io.reinert.requestor.ResponseFilter)) - Register a ResponseFilter to enhance all incoming responses from this Requestor.
* [addDeserializer](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addDeserializer(io.reinert.requestor.serialization.Deserializer)) - Register a deserializer to perform deserialization of response payloads according to its rules of java type and (accept) content-type pattern.
* [addSerializer](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addSerializer(io.reinert.requestor.serialization.Serializer)) - Register a serializer to perform serialization of request payloads according to its rules of java type and content-type pattern.
* [addSerdes](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addSerdes(io.reinert.requestor.serialization.Serdes)) - Register a serdes (serializer/deserializer) to perform both serialization and deserialization from requests and responses coming this Requestor.
* [bindProvider](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#bindProvider(io.reinert.requestor.Provider)) - Register an instance provider of some type which will be available for other components like the [DeserializationContext](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/DeserializationContext.html).