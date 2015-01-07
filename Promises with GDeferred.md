The default implementation of Requestor API is [requestor-gdeferred](/reinert/requestor/tree/master/requestor/impl/requestor-gdeferred). It integrates Requestor with [GDeferred](/reinert/gdeferred).

By dispatching a request, Requestor-GDeferred returns a [`RequestPromise`](/reinert/requestor/blob/master/requestor/impl/requestor-gdeferred/src/main/java/io/reinert/requestor/gdeferred/RequestPromise.java) wich exposes the GDeferred Promise API to handle the future result.

### Dealing with the Promise
GDeffered gives many options to manipulate the Promise.
You can register many different callbacks to handle the possible outcomes.
The methods are all chainable, so you can register one callback after another fluently.
The following is a list of the register methods.

GDeferred has default callbacks for the methods, but Requestor-GDeferred has its own extensions with more features. It's recommended the use of the callbacks located in `io.reinert.requestor.gdeferred` package.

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

##### Auto-cast collection callbacks
When requesting collections of objects, you will receive a `RequestPromise<Collection<T>>` despite of the collection class you passed. That's because Java doesn't allow "generics of generics". So it can be annoying always having to perform type casts. In order to avoid this, two callbacks are provided to help us not perform typecasts all the time: `ListDoneCallback` and `SetDoneCallback`. These two callbacks automatically casts the `Collection<T>` result to `List<T>` or `Set<T>`. Consider the following examples:

```java
// ListDoneCallback - automatically casts Collection<T> to List<T>
requestor.req("/server/books").get(Book.class, List.class)
        .done(new ListDoneCallback<Book>() {
                public void onDone(List<Book> result) {
                    ...
                }
        });

// SetDoneCallback - automatically casts Collection<T> to Set<T>
requestor.req("/server/books").get(Book.class, Set.class)
        .done(new SetDoneCallback<Book>() {
                public void onDone(Set<Book> result) {
                    ...
                }
        });

// You can use them with any Set or List implementations
requestor.req("/server/books").get(Book.class, LinkedList.class)
        .done(new ListDoneCallback<Book>() {
                public void onDone(List<Book> result) {
                    ...
                }
        });

requestor.req("/server/books").get(Book.class, TreeSet.class)
        .done(new SetDoneCallback<Book>() {
                public void onDone(Set<Book> result) {
                    ...
                }
        });
```

##### Retrieving the whole Response
Instead of getting only the payload `T`, it's possible to get the actual `Response<T>`. It is useful when you want to access the Headers of the response, or the Http Status Code. To get the response you can implement the overload `DoneCallback#onDone(Response<T>)` of io.reinert.requestor.gdeferred.DoneCallback.

```java
requestor.req("/server/books/1").get(Book.class)
        .done(new DoneCallback<Book>() {
                public void onDone(Response<Book> response) {
                    int statusCode = response.getStatusCode();
                    String contentType = response.getHeader("Content-Type");
                    Book book = response.getPayload();
                    ...
                }
        });
```

*Note: Auto-casting collection callbacks do not support this overload. Instead use Done\<Collection\<T\>\>.*

#### #fail
The `fail` method receives a `FailCallback` which will be triggered if the request could not be sent or if the response was not successful (other status than 2xx). The argument of the callback is a Throwable, which will be any of the `RequestException` childs [LINK]. You can check the instance type of the throwable and execute some logic depending on it.

```java
promise.fail(new FailCallback() {
    public void onFail(Throwable error) {
        if (error instanceof UnsuccessfulResponseException) {
            UnsuccessfulResponseException e = (UnsuccessfulResponseException) error;
            Response resp = e.getResponse();
            // use resp.getStatusCode() or resp.getPayload()...
        } else if (error instanceof RequestTimeoutException) {
            // ...
        } else ...
    }
});
```

#### #always
The callbacks registered in `always` are executed every time a promise is resolved (either successfuly or with error). This method expects an `AlwaysCallback` which give us access to both resolved result or failure.

```java
RequestPromise<Book> promise = ...
promise.always(new AlwaysCallback<Book>() {
    public void onAlways(State state, Book result, Throwable error) {
        if (state == State.RESOLVED) {
            // do something with result
        } else {
            // do something with error
        }
    }
});
```

#### #progress
The `progress` method allows you to monitor the progress of the *download*. By passing a `ProgressCallback` you are given a `RequestProgress` and can have access to instantaneous status of the request download. The progress event is fired every 25ms approximately.

```java
promise.progress(new ProgressCallback() {
    @Override
    public void onProgress(RequestProgress p) {
        if (p.isLengthComputable()) {
            double pctCompleted = (p.loaded() / p.total()) * 100;
            // Update the progress bar
        }
    }
})
```

#### #upProgress
As above, you can monitor the progress of the *upload*. The progress event is fired every 25ms approximately.

```java
promise.upProgress(new ProgressCallback() {
    @Override
    public void onProgress(RequestProgress p) {
        if (p.isLengthComputable()) {
            double pctCompleted = p.getCompletedFraction(100); // equivalent to above
            // Update the progress bar
        }
    }
})
```

### Filtering
// TODO

### Piping
// TODO

### Racing
// TODO