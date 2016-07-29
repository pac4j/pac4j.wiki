Work in progress...

### Creating your own authorizer

Creating an authorizer is very easy: you just need to implement the `Authorizer` interface and define the check logic inside the `isAuthorized` method.
Notice that advanced use cases can be at worst implemented by throwing a `HttpAction`.


### Creating your own client

First, check that the client or authenticator you want does not already exist on the above lists.

A client generates credentials and returns a user profile. So you may need to create a new credentials class to store specific data for the authentication mechanism (inherited from `Credentials`). It's generally a good practice to create a new profile for a new client (whether this profile will have or not specific data) to be able to distinguish between all user profiles.

You need to understand what kind of authentication mechanism you want to support: is it for UI (credentials are provided once and authentication almost always occurs at an external identity provider) or for web services (credentials are passed for every request)?

- for the first case (UI = indirect client), you need to understand what protocol is implemented by this authentication mechanism: OAuth, OpenID Connect, ... as your client will inherit from the base client of this protocol support (for example: inherit from `BaseOAuh10Client` in the `pac4j-oauth` module for an authentication mechanism using OAuth protocol version 1.0)  
You may need new credentials inheriting from the base credentials of the supported protocol (like `OAuthCredentials`).  
Generally, the new user profile must also inherit from the base profile of the protocol support, like `OAuth20Profile`. At least, it must inherit from `CommonProfile`. The data returned by the identity provider may need to be converted (a single string into a Java enumeration for example) and for that, converters (classes extending `AttributeConverter`) and an `AttributesDefinition` are necessary

- for the second case (web services = direct client), you must understand if you need a full client which will extract the credentials from the request, validate credentials and create the user profile or just an authenticator to validate credentials. Given the fact we already have many direct clients and thus many ways to extract credentials from the request (header, IP, parameter...), you certainly want to only create a new authenticator to validate credentials from a specific data source. Thus, you just need to implement the `Authenticator` interface and provide the necessary logic. A new client would go into the `pac4j-http` module while a new authenticator would certainly go into a new module.  
It's unlikely you need new credentials as `UsernamePasswordCredentials` and `TokenCredentials` (a simple string) already exist, but it can be done by inheriting from `HttpCredentials`.  
The new user profile would inherit from `CommonProfile`.

In all cases, there is nothing better than taking a look at other clients and authenticators as examples. Don't hesitate to ask any questions on the [pac4j-dev mailing list](https://groups.google.com/forum/?fromgroups#!forum/pac4j-dev).
