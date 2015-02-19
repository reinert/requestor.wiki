Requestor supports parsing uri string through the UriParser. It makes trivial to read individual uri components.

### Examples

```java
final UriParser parser = UriParser.newInstance();

parser.parse("/server/resource?age=12&name=Aa&name=Zz");

final Uri uri = parser.getUri();

uri.getPath(); // Produces "/server/resource"
uri.getFirstQueryValue("age"); // Produces "12"
uri.getQueryValues("name"); // Produces the string array {"Aa", "Zz"}

uri.toString(); // Produces the original uri "/server/resource?age=12&name=Aa&name=Zz"
```