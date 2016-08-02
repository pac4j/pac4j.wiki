pac4j comes with a huge set of components for various needs, so before any customization, you should carefully read the [Clients](/pac4j/pac4j/wiki/Clients), [Authenticators](/pac4j/pac4j/wiki/Authenticators) and [Authorizers](/pac4j/pac4j/wiki/Authorizers) pages to check what is already provided.

### Customizing components:

Be sure to clearly understand what the roles of the different components are:

- a [`Client`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/Client.java) is a whole login process: it's is indirect for UI ([`IndirectClientV2`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/IndirectClientV2.java)) and direct for web services ([`DirectClientV2`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/DirectClientV2.java). It redirects to the identity provider (indirect one only), extracts the user credentials, validates the user credentials and creates a user profile for the authenticated user
- a [`RedirectActionBuilder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/redirect/RedirectActionBuilder.java) redirects the user to the identity provider for login (indirect clients)
- a [`CredentialsExtractor`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/extractor/CredentialsExtractor.java) extracts the user credentials from the HTTP request (indirect and direct clients)
- an [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/Authenticator.java) validates the user credentials (indirect and direct clients)
- a [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/creator/ProfileCreator.java) creates a user profile for the authenticated user (indirect and direct clients)
- an [`Authorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/Authorizer.java) allows access based on the user profiles or on the web context
- a [`Matcher`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/matching/Matcher.java) defines if the security must apply on the web context
- an [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/generator/AuthorizationGenerator.java) generates the appropriate roles and permissions for a given user profile.

Overriding or creating new components should be straightforward. Notice that:

- some indirect clients implement the deprecated [`IndirectClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/IndirectClient.java) interface when the redirection, authentication process and profile retrieval are closely linked to the authentication mechanism. Other implement the `IndirectClientV2` and defines the appropriate `RedirectActionBuilder`, `CredentialsExtractor`, `Authenticator` and `ProfileCreator`.

- 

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
