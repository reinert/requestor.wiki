# Authentication

Authentication is a common need for API consumers. We are often asked to provide credentials for accessing web services. Requestor provides some authentication mechanisms by default and easily allows the implementation of custom ones.

## Basic

[HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication) is the most common and simple way of authenticating against web servers.

In order to provide basic access credentials for your request you simply put a `BasicAuth` instance in your building request.

```java
Requestor r = ...
r.req("/url").auth(new BasicAuth("user", "passwd"))...
```

If you're using CORS and need to persist cookies, then you must set the optional `withCredentials` boolean argument to `true`.

```java
Requestor r = ...
r.req("/url").auth(new BasicAuth("user", "passwd", true))...
```

## Digest

[HTTP Digest Auth](http://en.wikipedia.org/wiki/Digest_access_authentication) is another popular method of authentication. It is safer than Basic Auth but requires an additional round-trip.

Fortunately, Requestor encapsulates all the necessary complexity, leaving us to only inform username and password to authenticate.

```java
Requestor r = ...
r.req("/url").auth(new DigestAuth("user", "passwd"))...
```

Similarly to BasicAuth, if you're making CORS requests and need to persist cookies, then you must set the `withCredentials` argument to `true`.

```java
Requestor r = ...
r.req("/url").auth(new DigestAuth("user", "passwd", true))...
```

## CORS with Cookies
Standard CORS requests does not support cookies traffic between client and server. It is a security rule that requires additional configuration in server and client to work. While the server is required to put the header `Access-Control-Allow-Credentials=true` in the responses, the client must set the property `withCredentials` to true. Only by doing this, the authentication by cookies will work. ([see additional information](http://www.html5rocks.com/en/tutorials/cors/#toc-withcredentials))

Requestor provides a solution for this kind of authentication. Just pass a new `CorsAuth` to your request and you are a ready to go.

```java
Requestor r = ...
r.req("/url").auth(new CorsAuth())...
```

## Custom

It is very easy to create a custom authentication in the Requestor API. To do this, just implement the `Authentication` interface which has only one method: `#authenticate(RequestOrder)`.

Some kind of authentication requires additional round-trips to validate the user authenticity. The `Authentication` interface was designed asynchrounously in order to make it possible to authenticate even in these cases. This is how you should implement your custom authentication.

```java
public class MyCustomAuth implements Authentication {
    public void authenticate(RequestOrder requestOrder) {
        // Do something with requestOrder like setting a header
        requestOrder.setHeader("Authorization", "Custom mySpecialKey");
        
        // After applying the credentials, send the requestOrder
        // This is the final mandatory step, or your request will never be sent
        requestOrder.send(); 
    }
}
```

The `RequestOrder#send()` MUST be finally called to pass back the execution to the request dispatcher.