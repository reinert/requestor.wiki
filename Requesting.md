One of the goals of Requestor is to provide a Fluent-Style API benefiting us with a better programming experience and more readable codes.

[`RequestBuilder`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestBuilder.html) interface is designed to be fluent and reusable. You can sweetly construct your request through chaining methods:

```java
requestor.request("url")
        .contentType("application/json")
        .accept("application/json")
        .header("Cache-Control", "no-cache")
        .timeout(500)
        .user("bob")
        .password("v1rUs")
        .payload(new Object())
        .post()
        ...
```

When calling `Requestor#request(String)` you actually receive a [`RequestInvoker`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestInvoker.html) which is a `RequestBuilder` but with additional dispatching capabilities.

### HTTP Dispatch Methods
In order to dispatch a request, you must call a **dispatch method** - method named similarly to the HTTP Method. E.g, you can call `req.get()`, `req.post()`, `req.put()` and so on. `RequestInvoker` currently enables you to send the methods *GET*, *POST*, *PUT*, *DELETE*, *HEAD*, *PATCH* and *OPTIONS*.

After calling a dispatch method, the `RequestInvoker` gives you back a [`RequestPromise`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestPromise.html) which will enable you to handle the possible results of the request flexibly. See [Handling Responses with Promises](#) for more details.

Dispatch methods can have up to three overloads:

**1)** `{http-method}()`: The no-arg signature provides a `RequestPromise<Void>`. It's then assumed that no payload will be received in the response.

```java
requestor.request("/server/books/1")
        .delete(); //here delete has no args
        .done(new DoneCallback<Void>() {
            public void onDone(Void result) {
                ...
            }
        });
```

**2)** `{http-method}(Class<T>)`: The one-arg signature provides a `RequestPromise<T>`. It's expected that a response with a single serialized object T will be received.

```java
requestor.request("/server/books")
        .post(Book.class); //here post has one class arg
        .done(new DoneCallback<Book>() {
            public void onDone(Book result) {
                ...
            }
        });
```

**3)** `{http-method}(Class<T>, Class<C>)`: The two-arg signature provides a `RequestPromise<Collection<T>>`, thus expecting a response with a serialized array of T in the payload. The type C is the collection which will hold the elements in the deserialization process.

```java
requestor.request("/server/books")
        .get(Book.class, Collection.class); //get has two class args
        .done(new DoneCallback<Collection<Book>>() {
            public void onDone(Collection<Book> result) {
                ...
            }
        });
```

In the two-arg overload, the second argument can be any class extending from `Collection`. Notice that this method will always return a `PromiseCallback<Collection<T>>`, regardless of the second class passed. That happens because it's not possible to declare "generics of generics" in Java. However there is a simple solution to improve our programmability...

### Auto-casting collection callbacks
Two callbacks are provided to help us not perform typecasts all the time: [`ListDoneCallback`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/ListDoneCallback.html) and [`SetDoneCallback`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/SetDoneCallback.html). These two callbacks automatically casts the `Collection<T>` result to `List<T>` or `Set<T>`. Consider the following examples:

```java
// ListDoneCallback - automatically casts Collection<T> to List<T>
requestor.request("/server/books").get(Book.class, List.class)
        .done(new ListDoneCallback<Book>() {
                public void onDone(List<Book> result) {
                    ...
                }
        });

// SetDoneCallback - automatically casts Collection<T> to Set<T>
requestor.request("/server/books").get(Book.class, Set.class)
        .done(new SetDoneCallback<Book>() {
                public void onDone(Set<Book> result) {
                    ...
                }
        });

// You can use them with any Set or List implementations
requestor.request("/server/books").get(Book.class, LinkedList.class)
        .done(new ListDoneCallback<Book>() {
                public void onDone(List<Book> result) {
                    ...
                }
        });

requestor.request("/server/books").get(Book.class, TreeSet.class)
        .done(new SetDoneCallback<Book>() {
                public void onDone(Set<Book> result) {
                    ...
                }
        });
```

### Reusing RequestInvoker instances
When calling a dispatch method, the RequestInvoker builds a completely new request instance from the request under construction. It means that you can safely reuse a RequestInvoker instance to send several http requests without worrying if it can be modified by later processing (link to Filters and Interceptors).

### Headers
In order to enhance your request with custom headers, you can resort to the `RequestBuilder#header(String, String)` or the `RequestBuilder#header(Header)` method. Using the [`Header`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/header/Header.html) class is particularly useful as Requestor API offers some [handful implementations](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/header/package-summary.html).

`RequestBuilder#contentType` and RequestBuilder#accept` are shortcuts to setting Content-Type and Accept headers respectively.

###  Timeout
By calling `RequestBuilder#timeout` you can set the max time *in milliseconds* to wait the request to respond. If the request exceeds this time, then the fail callbacks will be fired with a [`RequestTimeoutException`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestTimeoutException.html). You can only set positive values for timeout. The default value is Zero, which means there is no timeout. Negative values are disregarded.

### Basic Authentication
Requestor API enables you to easily perform HTTP Basic Authentication in your requests. You shoud just provide the correct credentials in `RequestBuilder#user` and `RequestBuilder#password`.

### Payload (the HTTP Body)
Filling out a request with body content was carefully designed to be simple and powerful. Requestor has an underlying serialization mecanism that facilitates the request construction. 

RequestBuilder's contract flexibly allows you to put any object in the `RequestBuilder#payload` method. After dispatching the request, the serialization of this payload will be delegated to the [`SerializationEngine`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/SerializationEngine.html). It will find the best suited serializer by matching both java type (class of the instance) and media-type (request's content-type header) with registered serializers. After finding the serializer, the payload is serialized and the request proceeds in the dispatching process. If no serializer was found, then a `SerializationException` is thrown indicating the class and media-type required for serialization. The exception is thrown because the nonexistence of a required serializer is an unacceptable error in your software.

It's possible though to skip serialization process. In order to do it, you must give a [`Payload`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/Payload.html) instance to the request. The Payload is faced as a serialized object in Requestor API, and it can be both a String or a JavaScriptObject (a Blob, File, BufferedArray, or even a Json). You may find it useful when uploading files (link to Upload).