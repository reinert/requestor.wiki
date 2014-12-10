Requestor API provides a UriBuilder to make it easy to build target URIs. Although it is working very well, it's still experimental because there's room for design improvements (contribuitions are welcome!). Checkout some nice features from UriBuilder.

### Fluent Building

```java
String uri = UriBuilder.newInstance()
        .scheme("http")
        .user("user")
        .password("pwd")
        .host("host")
        .port(8888)
        .path("server")
        .segment("resource")
        .fragment("first")
        .build().toString();

// Produces "http://user:pwd@host:8888/server/resource#first"
```

### Query Parameters

```java
String uri = UriBuilder.fromPath("server")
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
String uri = UriBuilder.fromPath("server/{res}/{id}")
        .build("resource", 1).toString();

// Produces "/server/resource/1"
```

### Multivalued Parameters Composition Strategy

Requestor API provides an abstraction called `MultivaluedParamComposition` that enables you to define how you want multivalued parameters to be composed. By default UriBuilder uses the `RepeatedParamStrategy` that repeats the parameter name with each value (as seen in above examples). There is another strategy called `CommaSeparatedValueStrategy` (see below). You can define your own too.

```java
String uri = UriBuilder.fromPath("server")
        .multivaluedParamComposition(MultivaluedParamComposition.COMMA_SEPARATED_VALUE)
        .queryParam("fieldB", 1, 2, 3)
        .build().toString();

// Produces "/server/?fieldB=1,2,3"
```

**NOTE:** ***All produced Strings are correctly escaped.***

See more complex cases in the [unit tests](/reinert/requestor/blob/master/requestor/core/requestor-api/src/test/java/io/reinert/requestor/uri/UriBuilderTest.java)