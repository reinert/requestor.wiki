Requestor provides the `FormData` class to deal with form requests.

### Building FormData
You can create it in two ways:

Fluently build FormData
```java
Requestor r = ...
FormData data = FormData.builder().append("id", 1).append("name", "John").build();
r.req("/server").payload(data).post()...
```

Wrap a FormElement into a FormData
```java
Requestor r = ...
FormElement form = Document.get().getElementById("myForm");
FormData data = FormData.wrap(form);
r.req("/server").payload(data).post()...
```

### Configuring the Serializer
There are two serializers for FormData: `FormDataSerializerUrlEncoded` and `FormDataSerializerNative`. 

The first is capable for serializing simple form data to a url encoded payload (chained key-value pairs).  
It has the limitation of not serializing Blobs, Files or ArrayBuffers.  
This serializer automatically set the content-type header to `application/x-www-form-urlencoded`.

The second relies on native FormData object, thus supporting complex multipart form data, including File/Blob/ArrayBuffer.  
Note, however, that, for IE, native FormData object is only supported by IE10. So if you aim to support IE9 and older, you must use `FormDataSerializerUrlEncoded`.  
This serializer automatically set the content-type header to `multipart/form-data`.

Requestor API is configured with `FormDataSerializerNative` by default. If you need to use `FormDataSerializerUrlEncoded` instead, then add the following snippet to your module descriptor:
```xml
<module>
  ...
  <replace-with class="io.reinert.requestor.form.FormDataSerializerUrlEncoded">
    <when-type-is class="io.reinert.requestor.form.FormDataSerializer"/>
  </replace-with>
  ...
</module>
```