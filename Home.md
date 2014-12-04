Requestor is a powerful library for HTTP communication in GWT. Carefully designed to grow safely, it brings many features while expects many other without breaking backwards compatibility. You can rely on it to your next GWT project.

Requestor focuses on HTTP consumption and its management throughout your application.

Design Goals:
* Fluent API
  * Fluent APIs improves code's readability and writability and make the programming experience softer.
* Extensibility
  * Enable external implementation of underlying services (serialization, communication)
* Favor good design to magic (code generation)
  * Sometimes code generation make it hard to trace and maintain the code. The recommendation is to try to design a good solution without code generation first.

Summary
--
* Getting Started
* [[The Requestor]]
* [[Requesting]]
* [[URI Building (Experimental)]]
* Response Handling (Promise)
  - onDone
  - onFail
  - onProgress
  - onAlways
  - Filtering Result
  - Piping Result
  - Deferring Multiple Requests
  - Accessing the HTTP Response
  - Retrieving the Raw Payload
* JSON Auto Serialization
  - POJOs (gwt-jackson)
  - JavaBean Interfaces (AutoBeans)
    - Remember about Providers!
  - Overlays
  - JsInterop
* Custom Serialization
  - Defining a Serializer
  - Defining a Deserializer
  - Defining a SerDes
  - Custom JSON Serialization
    - JsonSerdes
    - JsonObjectSerdes
    - Collection Providers
  - Binding Abstract Types to Impls (check instanceof in de/serialization)
  - Multi-Content Serialization per Type
* Form Requests
* Advanced Headers
* Filters and Interceptors
  - Filters
  - Interceptors
  - Processing Cycle 
* Upload
  - Uploading Files
  - Monitoring Upload Progress
* Customizing Dispatch Implementation
  - RequestDispatcher
* Tutorials
  - General Recommendations
  - Handling Token Authentication in REST APIs
  - Offline-First Apps with Requestor


Installation
--
[maven]


Usage
--
[Requestor gwt module import]
[RequestorWithGwtJackson gwt module import]
[RequestorWithAutoBean gwt module import]