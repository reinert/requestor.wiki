Requestor is a powerful and extensible API for HTTP communication in GWT. Carefully designed to grow safely, it brings many features while expects many other without breaking backwards compatibility. You can rely on it to your next GWT project.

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

In order to make it fully workable, an implementation is required to integrate a Promise library with the Requestor API. This is the only requirement for implementing it. What is really awesome, is that Requestor does not forces any implementation to follow a particular Promise API. The implementation is free to decide whether it will follow the default Promise interface provided by Requestor or expose one of your own. [LINK FOR TECHNICAL DETAILS]

Obviously, the Requestor project brings a default implementation for the API and some extensions with nice features like POJO JSON Auto-Serialization (powered by [gwt-jackson](https://github.com/nmorel/gwt-jackson)) and and fast deserialization of Overlay Types (powered by [TurboGWT](https://github.com/growbit/turbogwt)).

Topics
--
* [[Getting Started]]
* [[The Requestor]]
* [[Requesting]]
* [[URI Building (Experimental)]]
* [[Promises with GDeferred]]
* [[Retrieving Special Types]]
  - [Response](reinert/requestor/wiki/Retrieving-Special-Types#response)
  - [Payload](reinert/requestor/wiki/Retrieving-Special-Types#payload)
  - [Headers](reinert/requestor/wiki/Retrieving-Special-Types#headers)
* JSON Auto Serialization
  - [POJOs (gwt-jackson)](/reinert/requestor/wiki/JSON-Auto-Serialization-by-GwtJackson)
  - [JavaBean Interfaces (AutoBeans)](/reinert/requestor/wiki/JSON-Auto-Serialization-by-AutoBeans)
  - [[Overlay Types (TurboGWT)]]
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
* [[Form Requests]]
* [[Authentication]]
  - [Basic](/reinert/requestor/wiki/Authentication#basic)
  - [CORS with Cookies](/reinert/requestor/wiki/Authentication#cors-with-cookies)
  - [Custom Authentication](/reinert/requestor/wiki/Authentication#custom-authentication)
* Advanced Headers
* Request Processing
  - [[Filter]]
  - [[Intercept]]
  - [[Processing Cycle]]
* [[Files]]
  - [Upload](/reinert/requestor/wiki/Files#upload)
  - [Download](/reinert/requestor/wiki/Files#download)
* Customizing Dispatch Implementation
  - RequestDispatcher
* Tutorials
  - General Recommendations
  - Handling Token Authentication in REST APIs
  - Offline-First Apps with Requestor
