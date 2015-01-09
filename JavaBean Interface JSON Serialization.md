AutoBeans is a GWT core feature that help us with JSON serialization of Java Bean interfaces. Quoting original documentation:

> The GWT AutoBean framework provides automatically-generated implementations of bean-like interfaces and a low-level serialization mechanism for those interfaces. 

Requestor API provides a nice facility for those using AutoBeans in their backend, or just using Java Bean interfaces as shared code. By annotating interfaces with `@Json`, you can have auto-serialization for these.  Requestor automatically generates serializers and deserializers for the annotated types. Even better, you can request instances of the interfaces to the Requestor, as it also offers auto-generated Providers for the interfaces.

*Note that AutoBean framework does not provide serialization for java classes (concrete or abstract), __only interfaces__!*  
If you're looking for auto-serialization of POJOs, refer to [gwt-jackson integration](/reinert/requestor/wiki/JSON-Auto-Serialization-by-GwtJackson).

### Set up
In order to use the AutoBeans integration you must import the `requestor-annotations` dependency for the project containing the JavaBean interfaces (usually where your shared code is located).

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

In your GWT module descriptor, inherit the `RequestorWithAutoBean` module.

```xml
<module>
  ...
  <!-- inherit some Requestor API impl -->
  <inherits name="io.reinert.requestor.RequestorByGDeferred"/> 
  <!-- inherit Requestor-AutoBean integration -->
  <inherits name="io.reinert.requestor.RequestorWithAutoBean"/>
  ...
</module>
```

### Annotate the Beans
For each bean you want to transfer through the wire, annotate it with `@Json`.

```java
@Json
public interface MyJavaBean {
    // getters and setters...
}
```

### Enjoy it
Now you can make requests without worrying about writing and registering serializers for your beans.

Get a bean from the server (auto-deserialization): 
```java
Requestor requestor = GWT.create(Requestor.class);
requestor.request("/myjavabeans/1").get(MyJavaBean.class)...
```

Send a bean to the server (auto-serialization):
```java
Requestor requestor = GWT.create(Requestor.class);
requestor.request("/myjavabeans").payload(myJavaBeanInstance).post()...
```

### Getting instances of the interfaces

Requestor has a great integration to the AutoBean framework, providing even the creation of instances of the annotated types. This feature prevents you to declare a factory interface (required by AutoBeans) to obtain instances of the interfaces.

To get an instance of an annotated interface, just call `Requestor#getInstance`.
```java
MyJavaBean myInstance = requestor.getInstance(MyJavaBean.class);
```

Requestor has underlying providers for each instance. So, optionally, you can get a provider of the type to later get instances of it.
```java
Provider<MyJavaBean> provider = requestor.getProvider(MyJavaBean.class);
MyJavaBean myInstance = provider.get();
```