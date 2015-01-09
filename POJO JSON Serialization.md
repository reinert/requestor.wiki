A common need for web developers is to serialize and deserialize POJOs to JSON. Requestor provides a great extension which enables auto-serialization of Java classes powered by [gwt-jackson](/nmorel/gwt-jackson). 

> gwt-jackson is a GWT JSON serializer/deserializer mechanism based on Jackson 2.x annotations.

Enabling auto-serialization of your POJOs is as easy as annotating them with `@Json`.

### Set up

POJO auto-serialization is provided by requestor-gwtjackson extension. So you first must ensure the jar is in your project dependencies. For maven users just add the depedency to the POM as follows:

```xml
<dependencies>
  ...
  <dependency>
    <groupId>com.github.nmorel.gwtjackson</groupId>
    <artifactId>gwt-jackson</artifactId>
    <version>${gwtjackson.version}</version>
  </dependency>
  <dependency>
    <groupId>io.reinert.requestor.ext</groupId>
    <artifactId>requestor-gwtjackson</artifactId>
    <version>${requestor.version}</version>
  <dependency>
  ...
</dependencies>
```

Moreover, the `requestor-annotations` dependency is required for the project containing the POJOs (which should be the shared).

```xml
<dependencies>
  ...
  <dependency>
    <groupId>io.reinert.requestor.core</groupId>
    <artifactId>requestor-annotations</artifactId>
    <version>${requestor.version}</version>
  <dependency>
  ...
</dependencies>
```

Then inherit the `RequestorWithGwtJackson` GWT module:

```xml
<module>
  ...
  <!-- inherit some Requestor API impl -->
  <inherits name="io.reinert.requestor.RequestorByGDeferred"/> 
  <!-- inherit Requestor-GwtJackson integration -->
  <inherits name="io.reinert.requestor.RequestorWithGwtJackson"/>
  ...
</module>
```

Now you're ready to go.

### Annotate the POJOs
Put the `@Json` annotation in the classes you want auto-serialization.

```java
@Json
public class MyClass {
    ...
}
```

### Enjoy it
Now when sending or retrieving the annotated classes in requests, they will be automatically serialized/deserialized.

Retrieve (auto-deserialization): 
```java
Requestor r = ...
r.req("/myclasses/1").get(MyClass.class)...
```

Send (auto-serialization):
```java
Requestor r = ...
r.req("/myclasses").payload(myClassInstance).post()...
```