Requests and Responses are subject to a processing cycle  that can modify them.

#### Request Processing Cycle
1. Filter
2. Serialize
3. Intercept
4. Authenticate (asynchronous)

#### Response Processing Cycle
1. Filter
2. Intercept
3. Deserialize

All these processing steps are synchronous except the authentication.