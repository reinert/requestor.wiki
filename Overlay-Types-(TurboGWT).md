Overlay types serialization and deserialization is automatic in Requestor. The serialization is done using the `JSON#stringify` method from the browser. The deserialization uses the `JsonUtils#safeEval` or `JsonUtils#unsafeEval` depending on the value of the public static boolean variable `USE_SAFE_EVAL` present in the `OverlaySerdes` class. You can set the approach you want in your app.

Although Overlays deserialization is faster than normal objects deserialization, because it only requires the evaluation of the serialized payload, it is not so fast when dealing with collections. The deserialization of Overlays to collection requires the iteration of each object in the evaluated json array to later accumulate in the collection instance. To improve this performance gap, the **requestor-turbogwt** extension uses a special type - `JsArrayList` from TurboGWT - to hold the results of json arrays. 

`JsArrayList` is a `List` implementation that wraps a JsArray. It does not requires one to iterate over all items and accumulate them into the list. `TurboOverlaySerdes` will use the `JsArrayList` to hold the result whenever a collection of overlays is asked using the `Collection.class` or the `List.class`. 

Additionally, the `JsArrayList` exposes its underlying JsArray through the `JsArrayList#asJsArray()` method. It helps incresing the serialization speed a little bit, since the whole array can be submitted to the stringify method, instead of iterating one by one and accumulate in a string builder. If you send a `JsArrayList` as the payload of a request, the `TurboOverlaySerdes` will obtain the underlying `JsArray` and serialize it faster. 

So if you want to work with Overlay types, it is recommended that you use the requestor-turbogwt extension and the `JsArrayList` wherever possible. This will make you app as fast as using native json objects.

### Set-up

To enable the requestor-turbogwt extension in your project you must add the following dependencies.

```xml
<dependencies>
  ...
  <dependency>
    <groupId>org.turbogwt.core</groupId>
    <artifactId>turbogwt-core</artifactId>
    <version>${turbogwt.version}</version>
  </dependency>
  <dependency>
    <groupId>io.reinert.requestor.ext</groupId>
    <artifactId>requestor-turbogwt</artifactId>
    <version>${requestor.version}</version>
  <dependency>
  ...
</dependencies>
```

Next, inherit the `RequestorWithTurboGwt` GWT module:

```xml
<module>
  ...
  <!-- inherit some Requestor API impl -->
  <inherits name="io.reinert.requestor.RequestorByGDeferred"/> 
  <!-- inherit Requestor-TurboGWT integration -->
  <inherits name="io.reinert.requestor.RequestorWithTurboGwt"/>
  ...
</module>
```

Now you're ready to go.