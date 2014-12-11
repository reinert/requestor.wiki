Requestor provides the FormData class for dealing with form requests. There are two ways of creating a FormData:

Fluently build FormData
```java
FormData data = FormData.builder().append("id", 1).append("name", "John").build();
requestor.request("/server").payload(data).post()...
```

Create a FormData from a FormElement
```java
FormElement form = Document.get().getElementById("myForm");
FormData data = FormData.wrap(form);
requestor.request("/server").payload(data).post()...
```

There are two serializers for FormData: `FormDataSerializerUrlEncoded` and `FormDataSerializerNative`. The first is capable for serializing simple form data to a url encoded payload. The second relies on native FormData object, thus supporting complex multipart form data, including files. Note, however, that native FormData object is only supported by IE10. So if you aim to support IE9 and below, you must use `FormDataSerializerUrlEncoded`.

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