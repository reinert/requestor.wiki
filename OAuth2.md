OAuth2 is a protocol that lets external apps request authorization to private details in a user’s account without getting their password. It's a safe way to interact with service providers. But it comes with a cost: OAuth2 requires complex round-trips, including prompting third-part screens to provide crendentials.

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

Choose the one which is more appropriate according to your service provider. Working examples are shown in the [AuthenticationActivity](https://github.com/reinert/requestor/blob/master/examples/requestor-showcase/src/main/java/io/reinert/requestor/examples/showcase/activity/AuthenticationActivity.java#L116-208) of the showcase sample.

### OAuth2 configuration

There are some steps you must take in order to be qualified to execute OAuth2 requests. You must first register your app in the service provider. A *Redirect URI* will be requested to get the registration done. After registering, you'll a *Client ID* and Secret. As we're seeking to perform OAuth2 on the client side, you won't use the secret, only the id. Check the API docs of your service provider to find the exact endpoint you will authenticate against, i.e. the *Auth URL*, and the *Scopes* which you'll need access in order to consume the desired services.

#### Redirect URI

This is the exact URL which the service provider will redirect to after the user authenticates. This URL is registered in your app's informed and is provided by you.

The redirect URL provided by the gwt-oauth2 library is **oauthWindow.html**, and is hosted at the base path of your GWT app. Remember to add this URL to your auth provider's redirect URLs whitelist, otherwise you will only receive errors indicating "the redirect URI does not match."

For example, if your app is hosted at https://myapp.com and loads in the root of the domain, you should register the redirect uri as https://myapp.com/oauthWindow.html. If you want to test in your local machine you can add the redirect uri http://127.0.0.1/oauthWindow.html (or http://localhost/oauthWindow.html - remember it must be **exact**). If you're testing your app in a different port then you must specify it. If your service provider doesn't allow you to register redirect uris with a different root domain, you should map the domain to localhost in the net service of your machine (see this [question](http://stackoverflow.com/questions/16881051/using-localhost-at-microsoft-apps-as-a-redirect-domain)).

#### Client ID

The client id is obtained in your app's profile and you can use it as a constant in the application.

#### Scopes

The scopes are listed by the service provider somewhere in the api docs. You should familiarize yourself well with the documentation before you start using the api. Every service is included in some scope. The docs will list the scope(s) each service belongs.

#### Auth URL

This is the authentication endpoint. It's required to start the OAuth2 process.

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
* **Twitter** and **GitHub** have custom authentication workflows and are not supported by gwt-oauth2 by default.
 