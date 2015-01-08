Serializers and Deserializers are selected according to two variables: a class instance, denoted by the term handledType, and a mediaType string. The former represents the Java Type the (de)serializer handle, and the latter, the Media Type of the raw data being transferred.

### Media Type
When defining a Serializer, one must implement the `#mediaType` method. It returns a string array. These strings are patterns of media types that the (de)serializer understand. By patterns, it's meant that not necessarily full media types must be informed. Instead, wildcards (\*) are acceptable to cover a wider range of media types with only one string. E.g., if one want to support any media type which the sub-type is json, she could return the pattern "\*/json". The only requirement is that the string must follow the template "{word}/{word}", in which each word can have one or more wildcards.

### Java Type (Handled Type)
Another required definition by Serializers and Deserializers is the `#handledType`, which is a method that returns a Class instance. This must be the class of the Java Type the (de)serializer handle. 

### Sub-Types
Sometimes, (de)serializers are meant to handle not only one Java type, but some other extensions too. It happens that the handledType returns only one class instance, not many. So, by the normal definition it's not possible to create one (de)serializer for many java types. But an additional solution is provided to overcome this limitation. 

In the serialization package, there's an interface called `HasImpl` which requires the implementation of the `#implTypes` method returning an array of classes. When registering a (de)serializer, the `SerdesManager` checks if the element being registered implements the `HasImpl` class. If so, the manager binds the (de)serializer to these classes too, besides the handledType.

So, if binding a (de)serializer to additional subtypes is desired, it must add the `HasImpl` interface to the (de)serializer and inform the subtypes handled by it.

### The Matching Process
As stated early in this article, the (de)serializers are selected by matching both the java type and the media type. It's important for the Requestor users to know how this process occurs in both outgoing and incoming ways.

#### Serializer Matching
When a request is being dispatched, it will pass trough the serialization process, in which it's payload will be serialized into a `Payload` object - it represents a serialized payload. If any custom object is present in the payload of the request, then the SerializationEngine will look for a Serializer capable of serializing this payload into a textual content of certain media type. To select the right Serializer for the object, the SerializationEngine extracts the class of the object, (or, if the object is a collection, the class of the first non-null element), and the media type from the Content-Type header of the request. If no Content-Type header is present in the request, a generic "\*/*" media type is passed to the matching process. After collecting these two arguments, the SerializationEngine queries the SerdesManager for a Serializer. If no Serializer was found, a SerializationException is thrown, otherwise the object is serialized to a string and the Payload object is created from this string.

#### Deserializer Matching
By the time a response arrives, if a custom class was requested in the [http send method](Requesting#http-send-methods), it's payload is submitted to a deserialization. Similar to the serialization process, the Deserializer is matched by combining both the requested class and the media type of the response. The media type is extracted from the Content-Type header of the response. If such header isn't present in the response, then a generic "\*/*" media type is considered. If no Deserializer is found, then a SerializationException is thrown. On the other hand, the deserialization process is completed by submitting the textual payload to the Deserializer and obtaining a instance of the requested type.