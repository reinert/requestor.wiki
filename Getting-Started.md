### Add the required dependencies to your project

The jars are available at maven central. If you are not a maven user you can download the jars here, otherwise import the following dependencies to your POM.

```xml
  <project>
    ...
    <dependencies>
      <dependency>
        <groupId>io.reinert.gdeferred</groupId>
        <artifactId>gdeferred</artifactId>
        <version>0.9.0</version>
      </dependency>
      <dependency>
        <groupId>io.reinert.requestor.impl</groupId>
        <artifactId>requestor-gdeferred</artifactId>
        <version>0.2.0</version>
      </dependency>
      <dependency>
        <groupId>io.reinert.requestor.core</groupId>
        <artifactId>requestor-api</artifactId>
        <version>0.2.0</version>
      </dependency>
      <dependency>
        <groupId>io.reinert.requestor.core</groupId>
        <artifactId>requestor-annotations</artifactId>
        <version>0.2.0</version>
      </dependency>
      <!-- other dependencies including gwt -->
      <dependency>
        <groupId>com.google.gwt</groupId>
        <artifactId>gwt-user</artifactId>
        <version>2.7.0</version>
      </dependency>
    </dependencies>
    ...
  </project>
```

**!!! IMPORTANT !!! Requestor dependencies must be declared before the GWT ones.**  See the [Showcase POM](https://github.com/reinert/requestor/blob/master/examples/requestor-showcase/pom.xml#L34-L58) as an example.

### Import the required modules in your GWT module descriptor

```xml
<module>
  ...
  <inherits name="io.reinert.requestor.RequestorByGDeferred"/>
  ...
</module>
```

### Get an instance of Requestor

Use this single instance over all your application.

```java
Requestor r = GWT.create(Requestor.class);
```

### Make a request

```java
r.req("http://httpbin.org/get")
        .get(JavaScriptObject.class)
        .done(new DoneCallback<JavaScriptObject>() {
            public void onDone(JavaScriptObject result) {
                // do something with result
            }
        });
        
```

Now you are ready to go.