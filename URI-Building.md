Requestor API provides a UriBuilder to make it easy to build target URIs. Although it is working very well, it's still experimental because there's room for design improvements (contribuitions are welcome!). Checkout some nice features from UriBuilder.

### Fluent Building

```java
Uri uri = UriBuilder.newInstance()
        .scheme("http")
        .user("user")
        .password("pwd")
        .host("host")
        .port(8888)
        .path("server")
        .segment("resource")
        .fragment("first")
        .build();

uri.toString(); // Uri#toString generates a correctly escaped uri string

// Produces "http://user:pwd@host:8888/server/resource#first"
```

### Query Parameters

```java
UriBuilder.fromPath("server")
        .segment("resource")
        .queryParam("fieldA", "stringValue")
        .queryParam("fieldB", 1, 2, 3)
        .build().toString();

// Produces "/server/resource?fieldA=stringValue&fieldB=1&fieldB=2&fieldB=3"
```

### Matrix Parameters

```java
String uri = UriBuilder.fromPath("server")
        .segment("resource")
        .matrixParam("fieldA", "stringValue")
        .segment("sub-resource")
        .matrixParam("fieldB", 1, 2, 3)
        .build().toString();

// Produces "/server/resource;fieldA=stringValue/sub-resource;fieldB=1;fieldB=2;fieldB=3"
```

### Template Parameters

```java
UriBuilder.fromPath("server/{res}/{id}")
        .build("resource", 1).toString();

// Produces "/server/resource/1"
```

**NOTE:** ***All produced Strings are correctly escaped.***

See more complex cases in the [unit tests](/reinert/requestor/blob/master/requestor/core/requestor-api/src/test/java/io/reinert/requestor/uri/UriBuilderTest.java)