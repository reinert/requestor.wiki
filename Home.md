[detailed description, goals and highlights]

Design Goals:
* Fluent API
* Extensibility
* Favor good design to magic (code generation)
* Enable external implementation of underlying services (serialization, communication)

Summary
--
* Getting Started
* [[The Requestor]]
* [[Requesting]]
* URI Building (MultivaluedParamComposition)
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