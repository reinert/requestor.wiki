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
In order to dispatch a request, you must call a **dispatch method** - method named similarly to the *HTTP Method*. E.g, you can call `req.get()`, `req.post()`, `req.put()` and so on. `RequestInvoker` currently enables you to dispatch the *HTTP Methods* `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `PATCH` and `OPTIONS`.

After calling a dispatch method, the `RequestInvoker` gives you back a [`RequestPromise`](http://reinert.github.io/requestor/javadoc/apidocs/io/reinert/requestor/RequestPromise.html) which will enable you to handle the possible results of the request flexibly. See [Handling Responses with Promises](#) for more details.

Dispatch methods can have up to three overloads:

**1)** `{http-method}()`: The no-arg signature provides a `RequestPromise<Void>`. It's then assumed that no payload will be received in the response.

```java
RequestPromise<Void> promise = requestor.request("/server/books/1").delete(); // here delete has no args
promise.done(new DoneCallback<Void>() {
        public void onDone(Void result) {
            ...
        }
});
```

**2)** `{http-method}(Class<T>)`: The one-arg signature provides a `RequestPromise<T>`. It's expected that a response with a single serialized object T will be received.

```java
RequestPromise<Book> promise = requestor.request("/server/books").post(Book.class); // here post has one class arg
promise.done(new DoneCallback<Book>() {
        public void onDone(Book result) {
            ...
        }
});
```

**3)** `{http-method}(Class<T>, Class<C>)`: The two-arg signature provides a `RequestPromise<Collection<T>>`, thus expecting a response with a serialized array of T in the payload. The type C is the collection which will hold the elements in the deserialization process.

```java
RequestPromise<Collection<Book>> p = requestor.request("/server/books").get(Book.class, Collection.class); // get has two class args
p.done(new DoneCallback<Collection<Book>>() {
        public void onDone(Collection<Book> result) {
            ...
        }
});
```

In the two-arg overload, the second argument can be any class extending from `Collection`. Notice that this method will always return a `PromiseCallback<Collection<T>>`, regardless of the second class passed. That happens because it's not possible to declare "generics of generics" in Java. However there is a simple solution to improve our programmability...

### Auto-casting collection callbacks (ListDoneCallback and SetDoneCallback)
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

[Write about holding a RequestInvoker instance and using it in different times for dispatching different methods]