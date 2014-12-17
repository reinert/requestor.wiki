Requestor is the main class for using Requestor API. It acts as a manageable container, responsible for providing useful instances (mostly [Requests](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestDispatcher.html)) according to the conditions it has been configured. In it, you can register elements like [Serializers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/Serializer.html), [Deserializers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/Deserializer.html), [Request Filters](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestFilter.html), [Response Filters](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/ResponseFilter.html) and [Providers](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Provider.html). Also, you can set some configurations like the default media-type of all requests and responses.

In order to obtain an instance of Requestor, you must resort to deferred binding:
```java
Requestor requestor = GWT.create(Requestor.class);
```

Because Requestor is a manageable container and a expensive object you should use it as a singleton.

### Registrations
* [**addRequestFilter**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addRequestFilter(io.reinert.requestor.RequestFilter)) - Register a RequestFilter to enhance all outgoing requests from this Requestor. You could, e.g., add an authentication header in every request automatically.
* [**addResponseFilter**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addResponseFilter(io.reinert.requestor.ResponseFilter)) - Register a ResponseFilter to enhance all incoming responses from this Requestor. You could, e.g., handle token expiration by checking for every response if the authentication token has expired and then automatically submitting a new request for authentication followed by the same previous request.
* [**addRequestInterceptor**](#) - Register a RequestInterceptor so it can transform the payload of the request before it is sent to the server.
* [**addResponseInterceptor**](#) - Register a ResponseInterceptor so it can transform the payload as soon the response is received from the server, before it is passed to the deserialization process.
* [**addDeserializer**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addDeserializer(io.reinert.requestor.serialization.Deserializer)) - Register a deserializer to perform deserialization of response payloads according to its rules of java type and media-type pattern.
* [**addSerializer**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addSerializer(io.reinert.requestor.serialization.Serializer)) - Register a serializer to perform serialization of request payloads according to its rules of java type and media-type pattern.
* [**addSerdes**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#addSerdes(io.reinert.requestor.serialization.Serdes)) - Register a serdes (serializer/deserializer) to perform both serialization and deserialization from requests and responses coming this Requestor.
* [**bindProvider**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#bindProvider(java.lang.Class, io.reinert.requestor.Provider)) - Register an instance provider of some type which will be available for other components like the [DeserializationContext](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/serialization/DeserializationContext.html).

Every registration made in the Requestor returns a [HandlerRegistration](http://www.gwtproject.org/javadoc/latest/com/google/web/bindery/event/shared/HandlerRegistration.html) object, allowing you to later undo this operation by calling `handlerRegistration.removeHandler()`.

### Configurations
* [**setDefaultMediaType**](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Requestor.html#setDefaultMediaType(java.lang.String)) - Set the default media-type for the content-type and accept header of every request. The content-type header in a request affects the requestor's serializer matching process. When setting the accept header, you are telling the server to give you back a response with that content-type, which will affect the requestor's deserializer matching process.

### Initial Configuration
You can define how you want the Requestor to be configured by default when getting an instance from `GWT.create(Requestor.class)`. This is possible due to the `RequestorInitializer` interface. It is a simple callback that is instantiated via deferred binding in the Requestor construction. The callback method is `RequestorInitializer#configure(Requestor)` which receives the Requestor being initialized and is able to perform the desired configurations.

```java
class RequestorInitializerImpl implements RequestorInitializer {

    @Override
    public void configure(Requestor requestor) {
        // perform initial configuration
        requestor.addSerializer(SomeSerializer.getInstance());
        requestor.setDefaultMediaType("application/json");
        ...
    }
}
```

Requestor API provides two initializers: `RequestorInitializerClean` and `RequestorInitializerForJson`.

`RequestorInitializerClean` performs the minimal configuration in order to have a Requestor prepared to work. Two simple SerDes are added by default: VoidSerdes (java type = `Void`; media-type pattern = `*/*`) and TextSerdes (java type = `String`; media-type pattern = `*/*`), so you can work with the Void type and String type independent  from the content-type being exchanged.

`RequestorInitializerForJson` in addition to the clean settings, configures the Requestor to work with the Json content-type in both sides. SerDes with media-type pattern `application/json` for basic Java types (String, Boolean, Number, Integer, Double, Long, Short, BigDecimal and BigInteger) are added. Also a SerDes for the type `JavaScriptObject` is provided, which allows you to serialize and deserialize any Overlay Type. Finally, the default media type is set to `application/json` so all requests are enhanced with this Content-Type and Accept header by default.

Requestor API sets the default initializer to `RequestorInitializerClean`. On the other hand, if you are using Requestor with AutoBeans, then the default initializer is set to `RequestorInitializerForJson`. You should always check which initializer is configured by the module you are inheriting.

### Customize Initial Configuration
If you want to configure the Requestor in a custom way, you can define your own initializer and set it via deferred binding.

First create the initializer.
```java
class MyRequestorInitializer implements RequestorInitializer {

    @Override
    public void configure(Requestor requestor) {
        // perform custom configuration
        ...
    }
}
```

Then, bind it in your module descriptor.
```xml
<module>
  ...
  <replace-with class="my.domain.MyRequestorInitializer">
    <when-type-is class="io.reinert.requestor.RequestorInitializer"/>
  </replace-with>
  ...
</module>
```