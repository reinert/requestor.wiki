## TODO

### Resources for writing

See:
#### https://github.com/miguelgrinberg/REST-auth
Once the token expires it cannot be used anymore and the client needs to request a new one. Note that in this last example the password is arbitrarily set to x, since the password isn't used for token authentication.

An interesting side effect of this implementation is that it is possible to use an unexpired token as authentication to request a new token that extends the expiration time. This effectively allows the client to change from one token to the next and never need to send username and password after the initial token was obtained.

#### http://www.django-rest-framework.org/api-guide/authentication#tokenauthentication

#### https://developer.atlassian.com/display/FECRUDEV/Authenticating+REST+Requests
User token login
You can use the REST Authentication Service to get a login token which you can then use in other requests. The token should be passed as a parameter named FEAUTH, e.g. http://host:port/context/rest-service/reviews-v1?FEAUTH=admin:1:ac577aa07753052c09c25b4f88fb2c15.

The advantages of token login over basic authentication are:

Only the login request contains your password. Further requests just contain the token, which does not contain your password.
A token can be revoked by logging out of FishEye/Crucible.
You don't need to add headers to requests.