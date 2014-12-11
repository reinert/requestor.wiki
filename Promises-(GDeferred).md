The default implementation of Requestor API is [requestor-gdeferred](/reinert/requestor/tree/master/requestor/impl/requestor-gdeferred). It integrates Requestor with [GDeferred](/reinert/gdeferred).

By dispatching a request, Requestor-GDeferred returns a `RequestPromise`(/reinert/requestor/blob/master/requestor/impl/requestor-gdeferred/src/main/java/io/reinert/requestor/gdeferred/RequestPromise.java) wich exposes the GDeferred Promise API to handle the future result.

### Dealing with the Promise
GDeffered gives many options to manipulate the Promise.
You can register many different callbacks to handle the possible outcomes.
The methods are all chainable, so you can register one callback after another fluently.
The following is a list of the register methods.

#### #done
The `done` method expects a `DoneCallback` to receive the result. The callbacks registered in this method will only be triggered if the response is received and successful (status 2xx).

```java
RequestPromise<Book> promise = ...
promise.done(new DoneCallback<Book>() {
    public void onDone(Book result) {
        ...
    }
});
```

### Auto-cast collection callbacks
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


