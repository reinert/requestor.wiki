One of the goals of Requestor is to provide a Fluent-Style API benefiting us with a better programming experience and more readable codes.

[`RequestBuilder`] interface is designed to be fluent and reusable. You can sweetly construct your request through chaining methods:

```java
Requestor r = ...
r.req("/url")
        .contentType("application/json")
        .accept("application/json")
        .header("Cache-Control", "no-cache")
        .timeout(500)
        .payload(new Object())
        .post()
        ...
```

When calling `Requestor#req(String)` you actually receive a [`RequestSender`] which is a `RequestBuilder` but with additional dispatching capabilities.

### HTTP Send Methods
In order to send a request, you must call a **http send method** - method named similarly to the HTTP Method. E.g, you can call `req.get()`, `req.post()`, `req.put()` and so on. The available HTTP Methods are: *GET*, *POST*, *PUT*, *DELETE*, *HEAD*, *PATCH* and *OPTIONS*.

After calling a send method, the `RequestSender` gives you back a `Promise` which will enable you to handle the possible results of the request flexibly. The Promise interface returned depends on the Requestor API implementation you are using. Requestor-GDeferred, e.g., returns an own [`RequestPromise`] exposing GDeferred's Promise API.

Http Send Methods can have up to three overloads:

**1)** `{http-method}()`: The no-arg signature provides a `Promise<Void>`. It's then assumed that no payload will be received in the response.

```java
r.req("/server/books/1")
        .delete() //here delete has no args
        .done(new DoneCallback<Void>() {
            public void onDone(Void result) {
                ...
            }
        });
```

**2)** `{http-method}(Class<T>)`: The one-arg signature provides a `Promise<T>`. It's expected that a response with a single serialized object T will be received.

```java
r.req("/server/books")
        .post(Book.class) //here post has one class arg
        .done(new DoneCallback<Book>() {
            public void onDone(Book result) {
                ...
            }
        });
```

**3)** `{http-method}(Class<T>, Class<C>)`: The two-arg signature provides a `Promise<Collection<T>>`, thus expecting a response with a serialized array of T in the payload. The type C is the collection which will hold the elements in the deserialization process.

```java
r.req("/server/books")
        .get(Book.class, Collection.class) //get has two class args
        .done(new DoneCallback<Collection<Book>>() {
            public void onDone(Collection<Book> result) {
                ...
            }
        });
```

In the two-arg overload, the second argument can be any class extending from `Collection`. Notice that this method will always return a `Promise<Collection<T>>`, regardless of the second class passed. That happens because it's not possible to declare "generics of generics" in Java. 

### Reusing Request Builders
When calling a http send method, the RequestSender builds a completely new request instance from the request under construction. It means that you can safely reuse a RequestSender instance to send several http requests without worrying if it can be modified by [later processing](Processing-Cycle).

### Headers
In order to enhance your request with custom headers, you can resort to the `RequestBuilder#header(String, String)` or the `RequestBuilder#header(Header)` method. Using the [`Header`] class is particularly useful as Requestor API offers some [handful implementations](http://reinert.github.io/requestor/latest/javadoc/apidocs/io/reinert/requestor/header/package-summary.html).

`RequestBuilder#contentType` and RequestBuilder#accept` are shortcuts to setting Content-Type and Accept headers respectively.

### Timeout
By calling `RequestBuilder#timeout` you can set the max time *in milliseconds* to wait the request to respond. If the request exceeds this time, then the fail callbacks will be fired with a [`RequestTimeoutException`]. You can only set positive values for timeout. The default value is Zero, which means there is no timeout. Negative values are disregarded.

### Payload (the HTTP Body)
Filling out a request with body content was carefully designed to be simple and powerful. Requestor has an underlying serialization mechanism that facilitates the request construction. 

RequestBuilder's contract flexibly allows you to put any object in the `RequestBuilder#payload` method. After dispatching the request, the serialization of this payload will be delegated to the [`SerializationEngine`]. It will find the best suited serializer by matching both java type (class of the instance) and media-type (extracted from request's content-type header) with registered serializers. After finding the serializer, the payload is serialized and the request proceeds in the dispatching process. If no serializer was found, then a `SerializationException` is thrown notifying the class and media-type required for serialization. The exception is thrown because the nonexistence of a required serializer is an unacceptable error in your software.

It's possible though to skip serialization process. In order to do it, you must give a [`Payload`] instance to the request. The Payload is faced as a serialized object in Requestor API, and it can be both a String or a JavaScriptObject (a Blob, File, BufferedArray, or even a Json or Xml Document). You may find it useful when [uploading files](Files#upload).

### ResponseType
The responseType of the request will determine how the response entity body will be parsed. It is useful when you want to retrieve other data type than text.

The #responseType method accepts a value from the ResponseType enumeration. The possible values are: ARRAY_BUFFER, BLOB, DOCUMENT, JSON, TEXT and DEFAULT. The first four, will produce a JavaScriptObject Payload, the last two, a String Payload.

If you want to retrieve a JavaScriptObject Payload, you should then request for the Payload.class to [skip the deserialization process](Retrieving-Special-Types#payload) when the response comes. It's normally used for [downloading files](Files#download).

### Auth (Authentication)
Used for setting the authentication method of the request. The #auth method receives an Authentication object, which is a asynchronous callback for performing the necessary steps for setting the auth credentials in the request. See more details in the [[Authentication]] page.
