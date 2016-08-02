The `pac4j` Maven project is composed of 14 modules.

#### pac4j-core:

This is the core module of the project with the core classes/interfaces:

##### `org.pac4j.core.authorization` package:

* the [`Authorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/Authorizer.java) interface defines the way to check the authorizations on the user profile(s) or on the web context. Several authorizers exist: `RequireAnyPermissionAuthorizer`, `IsAuthenticatedAuthorizer`, `XFrameOptionsHeader`, `CsrfTokenGenerator`...
* [`AuthorizationChecker`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/AuthorizationChecker.java) and its default implementation: [`DefaultAuthorizationChecker`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/DefaultAuthorizationChecker.java) are meant to check authorizations on a user profile and web context
* the [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/AuthorizationGenerator.java) is an interface to implement to compute roles and permissions from a user profile. Several implementations exist: `DefaultRolesPermissionsAuthorizationGenerator`, `FromAttributesAuthorizationGenerator` and `SpringSecurityPropertiesAuthorizationGenerator`

##### `org.pac4j.core.client` package:

* the [`Client`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/Client.java) interface is the **main API of the project** as it defines the contract that all clients must follow: `redirect(WebContext,boolean)`, `getCredentials(WebContext)` and `getUserProfile(Credentials,WebContext)`. A client is an authentication mechanism, it is responsible for starting the authentication process (indirect / stateful: `IndirectClient` / `IndirectClientV2`) and then getting the credentials and the user profile (UI use case) or directly (direct / stateless: `DirectClient` / `DirectClientV2`) getting and validating credentials and getting the user profile (web services use case). A hierarchy of clients exists: `FacebookClient`, `CasClient` in the other modules...
* the [`Clients`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/Clients.java) class is used to gather all clients (on the same callback url for stateful / indirect clients)
* [`ClientFinder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/ClientFinder.java) and its default implementation: [`DefaultClientFinder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/DefaultClientFinder.java) are meant to retrieve the current client(s) for an incoming request

##### `org.pac4j.core.config` package:

* [`Config`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/config/Config.java): it's the application configuration composed of clients and authorizers. It can be used with a `ConfigFactory`, a `ConfigBuilder` and a `ConfigSingleton` depending on the framework capabilities

##### `org.pac4j.core.context` package:

* the [`WebContext`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/context/WebContext.java) interface represents a web context which can be implemented in J2E or another environment: it represents the current HTTP request response and session, regardless of the framework. It internally relies on a [`SessionStore`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/context/session/SessionStore.java)

##### `org.pac4j.core.credentials` package:

* the [`Credentials`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/Credentials.java) class is the base class for all credentials. A hierarchy of credentials exists: `TokenCredentials`, `AnonymousCredentials`, `UsernamePasswordCredetials` as well as in the other modules: `CasCredentials`, `Saml2Credentials`, `UsernamePasswordCredentials`...
* the [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/Authenticator.java) defines the way to validate credentials / password. A hierarchy exists: `TokenAuthenticator`, `LocalCachingAuthenticator`, `UsernamePasswordAuthenticator`...
* the [`CredentialsExtractor`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/extractor/CredentialsExtractor.java) defines the way to extract credentials from a HTTP request. Several implementations exist: `BasicAuthExtractor`, `FormExtractor` and `HeaderExtractor`
* the [`PasswordEncoder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/password/PasswordEncoder.java) defines the way to encode password for authentication

##### `org.pac4j.core.engine` package:

* the [`SecurityLogic`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/engine/SecurityLogic.java) interface and its default implementation: `DefaultSecurityLogic` define the way to protect an url in the pac4j security model
* the [`CallbackLogic`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/engine/CallbackLogic.java) interface and its default implementations: `DefaultCallbackLogic` and `J2ERenewSessionCallbackLogic` define the way to finish a remote authentication login process in the pac4j security model
* the [`ApplicationLogoutLogic`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/engine/ApplicationLogoutLogic.java) interface and its default implementation: `DefaultApplicationLogoutLogic` define the way to perform the application logout in the pac4j security model

##### `org.pac4j.core.exception` package:

* the [`TechnicalException`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/exception/TechnicalException.java) is the root unchecked exception for pac4j from which most exception inherit: `CredentialsException`, `AccountNotFoundException`...
* the [`HttpAction`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/exception/HttpAction.java) is dedicated to request a specific HTTP action (and break the current logic / flow)

##### `org.pac4j.core.http` package:

* the [`AjaxResolver`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/http/AjaxRequestResolver.java) interface and its default implementation: `DefaultAjaxResolver` define the way to detect that an HTTP request is an AJAX one
* the [`CallbackUrlResolver`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/http/CallbackUrlResolver.java) interface and its default implementations: `DefaultCallbackUrlResolver` and `RelativeCallbackUrlResolver` define the way to compute the callback url for an indirect client
* the [`HttpActionAdapter`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/http/HttpActionAdapter.java) interface and its default implementation: `J2ENopHttpActionAdapter` define the way to turn an action performed on the web context into a specific framework action

##### `org.pac4j.core.io` package:

* [`Resource`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/io/Resource.java) represents a resource

##### `org.pac4j.core.kryo` package:

* `ColorSerializer`, `FormattedDateSerializer` and `LocaleSerializer` are Kryo serializers for specific data types

##### `org.pac4j.core.matching` package:

* [`MatchingChecker`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/matching/MatchingChecker.java) and its default implementation: [`DefaultMatchingChecker`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/matching/DefaultMatchingChecker.java) are meant to check if the current request matches (regarding [`Matcher`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/matching/Matcher.java)) and must be enforced to security checks (it is used in some pac4j implementations).

##### `org.pac4j.core.profile` package:

* the [`UserProfile`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/UserProfile.java) class is the base class for all user profiles (it is associated with attributes definition and converters). A hierarchy of user profiles exists: `CommonProfile`, `OAuth20Profile`, `FacebookProfile`... The `CommonProfile` class inherits from the `UserProfile` class and implements all the common getters that profiles must have (`getFirstName()`, `getEmail()`...)
* [`AttributesDefinition`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/AttributesDefinition.java): it's the attributes definition for a specific type of profile
* the [`ProfileManager`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/ProfileManager.java) class manages the user profile using the web context: it gets/sets/removes the current user profile
* the [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/creator/ProfileCreator.java) interface defines the way to create a user profile. The `AuthenticatorProfileCreator` class retrieves the user profile saved by an `Authenticator`

##### `org.pac4j.core.redirect` package:

* The [`RedirectActionBuilder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/redirect/RedirectActionBuilder.java) defines the way to redirect a user for a specific indirect client, it is used by the `IndirectClientV2`

##### `org.pac4j.core.util` package:

* the [`CommonHelper`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/util/CommonHelper.java) gathers some useful methods
* the `InitializableObject` and `InitializableWebObject` abstract classes handle the initialization of the objects which implement them
* the `KryoSerializationHelper` and `JavaSerializationHelper` handle serialization


#### pac4j-oauth:

This module is dedicated to OAuth client support:

* the `FacebookClient`, `TwitterClient`... classes are the clients for all the providers: Facebook, Twitter...
* the `OAuthCredentials`, `OAuth10Credentials`... classes are the credentials for OAuth support
* the `FacebookProfile`, `TwitterProfile`... classes are the associated profiles, returned by the clients.

This module is based on the `pac4j-core` module, the [scribe-java](https://github.com/fernandezpablo85/scribe-java) library for OAuth protocol support and the [Jackson](https://github.com/FasterXML/jackson-core) library for JSON parsing.


#### pac4j-cas:

This module is dedicated to CAS client support:

* the `CasClient` class is the indirect client to login with a CAS server (the `CasProxyReceptor` is dedicated to CAS proxy support). The `DirectCasClient` does the same, in a stateless way. The `DirectCasProxyClient` validates proxy tickets (web services). They return a `CasProfile` generally and optionally a `CasProxyProfile` when proxy support 
* the `CasRestFormClient` and the `CasRestBasicAuthClient` are direct clients which perform authentication via the CAS REST API (and generates a `CasRestProfile`)
* the `CasLogoutHandler` defines how to handle CAS logouts requests. The `NoLogoutHandler` implementation does nothing while the default (J2E) `CasSingleSignLogout` logs out the user.

This module is based on the `pac4j-core` module and the [Apereo CAS client](https://github.com/apereo/java-cas-client).


#### pac4j-http:

This module is dedicated to HTTP protocol support:

* the `FormClient` & `IndirectBasicAuthClient` classes are the clients for the stateful form and basic auth authentications
* the `DirectBasicAuthClient`, `HeaderClient`, `ParameterClient`, `CookieClient` and `IpClient` classes are the clients for direct / stateless authentications based on basic auth, HTTP header, GET/POST parameter or the IP address
* the `IpExtractor`, `HeaderExtractor`, `CookieExtractor` and `ParameterExtractor` are the classes used by the clients to extract the right credentials from the HTTP request. They inherit from the `CredentialsExtractor`
* the `IpAuthenticator` class validate the IP address based on a regexp (it inherits from `Authenticator`, which is the interface to implement to validate user credentials).

This module is based on the `pac4j-core` module and the [commons-codec](http://commons.apache.org/codec/) library.


#### pac4j-openid:

This module is dedicated to OpenID protocol support:

* the `YahooOpenIdClient` is the client for Yahoo
* the `OpenIdCredentials` class is the credentials for OpenID support
* the `YahooOpenIdProfile` class is the associated profile, returned by the client.

This module is based on the `pac4j-core` module and the [openid4java](http://code.google.com/p/openid4java/) library.


#### pac4j-saml:

This module is dedicated to SAML support:

* the `Saml2Client` class is the client for integrating with a SAML2 compliant Identity Provider
* the `Saml2Credentials` class is the credentials for SAML2 support
* the `Saml2Profile` class is the user profile returned by the *Saml2Client*.

This module is based on the `pac4j-core` module and the [OpenSAML library](https://wiki.shibboleth.net/confluence/display/OpenSAML/Home).


#### pac4j-gae:

This module is dedicated to Google App Engine connexion login mechanism support:

* the `GaeUserServiceClient` is the client for GAE
* the `GaeUserServiceCredentials` class is the credentials for GAE support
* the `GaeUserServiceProfile` class is the associated profile, returned by the client.

This module is based on the `pac4j-core` module and the [Google App Engine API](http://appengine.google.com) library.


#### pac4j-oidc:

This module is dedicated to OpenID Connect 1.0 support:

* the `OidcClient`, `AzureAdClient` and ` GoogleOidcClient` classes are the generic client for an OpenID Connect compliant Provider, for Azure and for Google
* the `OidcCredentials` class is the credentials for OpenID Connect support
* the `OidcProfile`, `AzureAdProfile` and `GoogleOidcProfile` classes are the the user profiles returned by the previous clients.

This module is based on the `pac4j-core` module and the [Nimbus OAuth 2.0 SDK with OpenID Connect extensions](http://connect2id.com/products/nimbus-oauth-openid-connect-sdk).


#### pac4j-jwt:

This module is made for JWT generation and authentication:

* the `JwtGenerator` generates a JWT token from a user profile
* the `JwtAuthenticator` authenticates a JWT token and returns the corresponding user profile.

This module is based on the `pac4j-core` module and the [Nimbus JOSE JWT library](http://connect2id.com/products/nimbus-jose-jwt).

#### pac4j-ldap:

This module is made to authenticate users from a LDAP:

* the `LdapAuthenticator` class is an authenticator for username/password which validates the credentials in a LDAP according to a Ldaptive `Authenticator` configuration
* the `LdapProfile` class is returned for a user authenticated from a LDAP.

This module is based on the `pac4j-core` module and the [Ldaptive library](http://www.ldaptive.org).


#### pac4j-sql:

This module is made to authenticate users from a relational DB:

* the `DbAuthenticator` class is an authenticator for username/password which validates the credentials in a database according to datasource
* the `DbProfile` class is returned for a user authenticated from a database.

This module is based on the `pac4j-core` module and the [JDBI library](http://jdbi.org).


#### pac4j-mongo:

This module is made to authenticate users from MongoDB:

* the `MongoAuthenticator` class is an authenticator for username/password which validates the credentials in a MongoDB database according to a `MongoClient` definition
* the `MongoProfile` class is returned for a user authenticated from MongoDB.

This module is based on the `pac4j-core` module and the [Java MongoDB driver](http://docs.mongodb.org/ecosystem/drivers/java).


#### pac4j-stormpath:

This module is made to authenticate users via Stormpath:

* the `StormpathAuthenticator` class is an authenticator for username/password which validates the credentials t Stormpath
* the `StormpathProfile` class is returned for a user authenticated at Stormpath.

This module is based on the `pac4j-core` module and the [Stormpath SDK client](https://github.com/stormpath/stormpath-sdk-java).