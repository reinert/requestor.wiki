Interceptors are part of the [[Processing Cycle]] of requests and responses and can modify their payloads.
RequestInterceptors are triggered immediately before already serialized requests are sent to server.
ResponseInterceptors are triggered when the responses arrive, soon after the filters.
Interceptors affect only serialized requests and responses.

### Registering a RequestInterceptor
```java
requestor.addRequestInterceptor(new RequestInterceptor() {
    public void Interceptor(RequestInterceptorContext request) {
        // Do something with request
    }
});
```

### Registering a ResponseInterceptor

```java
requestor.addResponseInterceptor(new ResponseInterceptor() {
    public void Interceptor(Request request, ResponseInterceptorContext response) {
        // Check some data of the request and/or modify the response
    }
});
```