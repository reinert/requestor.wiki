Requestor has a useful [Headers API](http://reinert.io/requestor/latest/javadoc/apidocs/io/reinert/requestor/header/package-summary.html). Some base types are provided to make it easy to implement Headers as handful Java Types.

The base types are:
* Header - The root class of the package. Declares two abstract methods: getName and getValue.
* SimpleHeader - Header with only one value (may have parameters separated by semicolon).
* MultivaluedHeader - Header with multiple values separated by comma (each value may have parameters).
* QualityFactorHeader - MultivaluedHeader that accepts doubles as relative quality factors for each value.

Some common headers are already implemented in the API:
* ContentTypeHeader (extends SimpleHeader)
* AcceptHeader (extends QualityFactorHeader)
* LinkHeader (extends MultivaluedHeader) - Provides access to the Link Header attributes listed by [official spec](https://tools.ietf.org/html/rfc5988#section-5): uri, rel, title, rev, hrefLang, anchor, media and type. It's useful for consuming hypermedia APIs.

Whenever Requestor receives a HTTP response, it parses the HTTP headers using its API. If the header being parsed is one of the already implemented, then the header is parsed as so. E.g., if an HTTP response comes with the Link header, then this header will be parsed as the LinkHeader java type. This is done by the [factory method located in the Header class](https://github.com/reinert/requestor/blob/master/requestor/core/requestor-api/src/main/java/io/reinert/requestor/header/Header.java#L26). This way Requestor allows you to work over the HTTP protocol without worrying about dirty parsing.