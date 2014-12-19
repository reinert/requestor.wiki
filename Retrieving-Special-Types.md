There are some special types you can retrieve from a request.

### Response

Some times you may want to retrieve the response to access the HTTP Status Code or the Headers.

```java
Requestor r = ...
r.req("/url")
        .get(Response.class)
        .done(new DoneCallback<Response>() {
            public void onDone(Response response) {
                int statusCode = response.getStatusCode();
                ...
            }
        });
```

### Payload

It is possible to skip the deserialization and retrieve the raw payload. In order to do this, you can ask for the `Payload` class. Payload can assume two types: `String` or `JavaScriptObject`. Depending on the responseType you requested, it will be one of the two. `ResponseType.DEFAULT` and `ResponseType.TEXT` will produce a text payload. `ResponseType.BLOB`, `ResponseType.ARRAY_BUFFER`, `ResponseType.DOCUMENT` and `ResponseType.JSON` will produce a javascript object payload.

```java
Requestor r = ...
r.req("/url")
        .get(Payload.class)
        .responseType(ResponseType.TEXT)
        .done(new DoneCallback<Payload>() {
            public void onDone(Payload payload) {
                String text = payload.isString();
            }
        });
```

```java
Requestor r = ...
r.req("/url")
        .get(Payload.class)
        .responseType(ResponseType.JSON)
        .done(new DoneCallback<Payload>() {
            public void onDone(Payload payload) {
                JavaScriptObject json = payload.isJavaScriptObject();
            }
        });
```

### Headers

Retrieving onlye the headers of the response is simple.

```java
Requestor r = ...
r.req("/url")
        .get(Headers.class)
        .done(new DoneCallback<Headers>() {
            public void onDone(Header headers) {
                String contentType = headers.get("Content-Type");
            }
        });
```
