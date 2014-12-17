Filters are part of the [[processing cycle]] of requests and responses and can modify their headers.
RequestFilters enhance the request before they are sent to the server.
ResponseFilters enhance the response as soon they are received (before any other processing).

### Registering a RequestFilter

```java
requestor.addRequestFilter(new RequestFilter() {
    public void filter(RequestFilterContext request) {
        // do something with request
    }
});
```

### Registering a ResponseFilter

```java
requestor.addResponseFilter(new ResponseFilter() {
    @Override
    public void filter(Request request, ResponseFilterContext response) {
        // Check some data of the request and/or modify the response
    }
});
```