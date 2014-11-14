One of the goals of Requestor is to provide a Fluent-Style API benefiting us with a better programming experience and more readable codes.

[`RequestBuilder`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestBuilder.html) interface is designed to be fluent and reusable. You can sweetly construct your request through chaining methods:

```java
Requestor.request("uri")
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

When calling `Requestor#request(String)` you actually receive a [`RequestDispatcher`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestDispatcher.html) which inherits from `RequestBuilder` and has dispatching capabilities. It can dispatch the constructed request with one of the following HTTP methods: `GET`, `POST`, `PUT`, `DELETE` and `HEAD`.

After calling a dispatch method, the `RequestDispatcher` gives you back a [`RequestPromise`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestPromise.html) which will enable you to handle the possible results in many ways. See [Handling Responses with Promises](#) for more details.

Dispatch methods can have up to three overloads:

1. `{http-method}()`: The no-arg signature provides a `RequestPromise<Void>`. It's then assumed that no payload will be received in the response.
2. `{http-method}(Class<T>)`: The one-arg signature provides a `RequestPromise<T>`. It's expected that a response with a single serialized object T will be received.
2. `{http-method}(Class<T>, Class<C>)`: The two-arg signature provides a `RequestPromise<Collection<T>>`, thus expecting a response with a serialized array of T in the payload. The type C is the collection which will hold the elements in the deserialization process.


[Write about holding a RequestDispatcher instance and using it in different times for dispatching different methods]
