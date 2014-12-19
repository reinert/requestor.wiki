HTML5 support manipulating files. It is increasingly common to use files in web applications. Requestor allows the upload and download of the JavaScript types File, Blob and ArrayBuffer.

> This document considers you are using the GDeferred impl of Requestor.

### Upload

In order to upload a file you can wrap it in a `Payload` object and set it as the request's payload.

```java
// get some png image
JavaScriptObject aPngImage = ... 
Requestor r = ...
RequestPromise<Void> p = r.req("/url")
        .contentType("image/png")
        .payload(new Payload(aPngImage))
        .post();
```

> When wrapping any content in a `Payload` object, you are escaping the serializing process.

You can even monitor the progress of the upload.

```java
p.upProgress(new ProgressCallback<RequestProgress>() {
    public void onProgress(RequestProgress p) {
        if (p.isLengthComputable()) {
            double pctCompleted = p.loaded() / p.total();
            // Update the progress bar
        }
    }
})
```

### Download

In order to download a file from the server you must specify the responseType of the request you expect. There are two types you can use `ResponseType.BLOB` or `ResponseType.ARRAY_BUFFER`.

```java
Requestor r = ...
RequestPromise<Payload> p = r.req("/url")
        .responseType(ResponseType.BLOB)
        .get(Payload.class)
        .done(new DoneCallback<Payload>() {
            public void onDone(Payload result) {
                JavaScriptObject blob = payload.isJavaScriptObject()
            }
        });
```

> When asking for a `Payload` object in the request, you retrieve the raw payload, instead of a deserialized one. [See more details](/reinert/requestor/wiki/Retrieving-Special-Types#payload).

It is possible to monitor the download progress.

```java
p.progress(new ProgressCallback<RequestProgress>() {
    public void onProgress(RequestProgress p) {
        if (p.isLengthComputable()) {
            double pctCompleted = p.loaded() / p.total();
            // Update the progress bar
        }
    }
})
```
