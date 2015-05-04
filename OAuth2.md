OAuth has become the preferred method of authentication for public APIs in the latest years. It's a very safe method to obtain user authorization to interact with service providers. But it comes with a cost: OAuth2 requires complex round-trips, including prompting third-part screens to authenticate.

Due to its extensible design, Requestor could provide OAauth2 support with the minimal effort. It's implemented in the `requestor-oauth2` extension, integrating the **gwt-oauth2** library. Thanks to this great lib, a smart cache system is provided too, automatically saving your app to always request new access tokens for each request. Requestor OAuth2 is intelligent and practical.

Authenticating requests with OAuth2 is as simple as:

```java
requestor.req(apiEndpoint)
        .auth(new OAuth2ByHeader(authUrl, appClientId, scope1, scope2, ...))
        ...
```

If the access tokens are not available yet, a popup by the service provider will prompt the user to grant access. After the user allows (or denies) the access, the popup closes and the request is submitted. If the user denies the access the request naturally fails.

There are two classes to authenticate OAuth2 requests in different ways:
* OAuth2ByHeader - authenticates the request by providing the access token in the Authorization header.
* OAuth2ByQueryParam - pass the access token as a query param (access_token) in the uri.

Choose the one which is more appropriate according to your service provider.


### Installation

Requestor OAuth2 support is present in the `requestor-oauth2` extension. Add it to your pom, along with the gwt-oauth2 dependency.

```xml
<dependencies>
  ...
  <dependency>
    <groupId>com.google.api</groupId>
    <artifactId>gwt-oauth2</artifactId>
    <version>${gwtoauth2.version}</version>
  </dependency>
  <dependency>
    <groupId>io.reinert.requestor.ext</groupId>
    <artifactId>requestor-oauth2</artifactId>
    <version>${requestor.version}</version>
  <dependency>
  ...
</dependencies>
```

You must also import the `io.reinert.requestor.RequestorOAuth2` module descriptor in your GWT module:

```xml
<module>
  ...
  <!-- inherit some Requestor API impl -->
  <inherits name="io.reinert.requestor.RequestorByGDeferred"/> 
  <!-- inherit Requestor-OAuth2 ext -->
  <inherits name="io.reinert.requestor.RequestorOAuth2"/>
  ...
</module>
```

### Known issues
* If the user closes the authorization popup instead of allowing or denying, gwt-oauth2 doesn't fails the auth request and requestor never gets an answer, causing the request to be stuck in the authentication phase. This issue can only be solved in the gwt-oauth2 lib, and efforts are being made to solve it.
 