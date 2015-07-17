Requestor is a powerful and extensible API for HTTP communication in GWT. Carefully designed to grow safely, it brings many features while expects many other without breaking backwards compatibility. You can rely on it for your next GWT project.

Requestor focuses on HTTP consumption and its management throughout your application. Also it aims to simplify your job of requesting and handling responses by doing all the hard work of low-level parsing, serialization, etc. You'll be able to communicate via HTTP using only elements that interest to your Domain. Finally, the use of concepts like Method Chaining and Promises drastically reduces the amount of code written. You'll have a more beautiful software with Requestor.

Design Goals:
* Fluent API
  * Fluent APIs improves code's readability and writability and make the programming experience softer.
* Extensibility
  * Enable external implementation of underlying services (like serialization and communication) and customization of external APIs (e.g. Promises)
* Favor good design to magic (code generation)
  * Sometimes code generation make it hard to trace and maintain the code. The recommendation is to try to design a good solution without code generation at first.

Important Note
--
Requestor is *primarily* a **HTTP Client API**. The Requestor API contains the core components closely related to HTTP management and communication. It does not provide more general features like promises or auto serialization. These issues were left to implementations/extensions to handle. 

In order to make it fully workable, an implementation is required to integrate a Promise library with the Requestor API. This is the only requirement for implementing it. What is really awesome, is that Requestor does not forces any implementation to follow a particular Promise API. The implementation is free to decide whether it will follow the default Promise interface provided by Requestor or expose one of your own.

Obviously, the Requestor project brings a default implementation for the API and some extensions with nice features like POJO JSON Auto-Serialization (powered by [gwt-jackson](https://github.com/nmorel/gwt-jackson)) and and fast deserialization of Overlay Types (powered by [TurboGWT](https://github.com/growbit/turbogwt)).

User Guide
--
* [[Getting Started]]
* [[The Requestor]]
* [[Requesting]]
* [[Promises with GDeferred]]
* [[URI Building]]
* [[URI Parsing]]
* [[Retrieving Special Types]]
  - [Response](Retrieving-Special-Types#response)
  - [Payload](Retrieving-Special-Types#payload)
  - [Headers](Retrieving-Special-Types#headers)
* JSON Serialization
  - [POJOs (gwt-jackson)](POJO-JSON-Serialization)
  - [JavaBean Interfaces (AutoBeans)](JavaBean-Interface-JSON-Serialization)
  - [[Overlay Types Serialization]]
  - JsInterop
* Custom Serialization
 - Defining a Serializer
  - Defining a Deserializer
  - Defining a SerDes
  - JSON
    - JsonSerdes
    - JsonObjectSerdes
* [[Serialization Matching Process]]
  - [Media Type](Serialization-Matching-Process#media-type)
  - [Java Type](Serialization-Matching-Process#java-type-handled-type)
  - [Sub-Types](Serialization-Matching-Process#sub-types)
  - [The Matching Process](Serialization-Matching-Process#the-matching-process)
* [[Form Requests]]
* [[Authentication]]
  - [[OAuth2]]
  - [Basic](Authentication#basic)
  - [Digest](Authentication#digest)
  - [CORS with Cookies](Authentication#cors-with-cookies)
  - [Custom](Authentication#custom)
* [[Headers API]]
* Request Processing
  - [[Filter]]
  - [[Intercept]]
  - [[Processing Cycle]]
* [[Files]]
  - [Upload](Files#upload)
  - [Download](Files#download)
* Request Dispatching Customization
* Tutorials
  - General Recommendations
  - Handling Token Authentication in REST APIs
  - Offline-First Apps with Requestor

Dev Guide
--
* [[Project Setup]]
* [[Run Showcase]]
* Creating a Requestor Implementation