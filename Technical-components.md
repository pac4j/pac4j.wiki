The `pac4j` Maven project is composed of 13 modules.

#### pac4j-core:

This is the core module of the project with the core classes/interfaces:

* the `Client` interface is the **main API of the project** as it defines the mechanism that all clients must follow: `redirect(WebContext,boolean, boolean)`, `getCredentials(WebContext)` and `getUserProfile(Credentials,WebContext)`
* the `Clients` class is used to gather all clients (on the same callback url for stateful / indirect clients)
* the `Credentials` class is the base class for all credentials
* the `UserProfile` class is the base class for all user profiles (it is associated with attributes definition and converters)
* the `CommonProfile` class inherits from the `UserProfile` class and implements all the common getters that profiles must have (`getFirstName()`, `getEmail()`...)
* the `ProfileManager` class manages the user profile using the web context
* the `WebContext` interface represents a web context which can be implemented in a J2E or another environment
* the `AuthorizationGenerator` is an interface to implement to compute roles and permissions from a user profile
* the `Authorizer` class is a generic interface to implement to grant check if a user profile is authorized or not.

#### pac4j-oauth:

This module is dedicated to OAuth client support:

* the `FacebookClient`, `TwitterClient`... classes are the clients for all the providers: Facebook, Twitter...
* the `OAuthCredentials` class is the credentials for OAuth support
* the `FacebookProfile`, `TwitterProfile`... classes are the associated profiles, returned by the clients.

This module is based on the `pac4j-core` module, the [scribe-java](https://github.com/fernandezpablo85/scribe-java) library for OAuth protocol support, the [Jackson](https://github.com/FasterXML/jackson-core) library for JSON parsing and the [commons-lang3](http://commons.apache.org/lang/) library.

#### pac4j-cas:

This module is dedicated to CAS client support:

* the `CasClient` class is the client for a CAS server (the `CasProxyReceptor` is dedicated to CAS proxy support)
* the `CasCredentials` class is the credentials for CAS support
* the `CasProfile` class is the user profile returned by the `CasClient`.

This module is based on the `pac4j-core` module and the [Jasig CAS client](https://github.com/Jasig/java-cas-client).

#### pac4j-http:

This module is dedicated to HTTP protocol support:

* the `FormClient` & `IndirectBasicAuthClient` classes are the clients for the stateful form and basic auth authentications
* the `BasicAuthClient`, `HeaderClient`, `ParameterClient` and `IpClient` classes are the clients for direct / stateless authentications based on basic auth, HTTP header, GET/POST parameter or the IP address
* the `BasicAuthExtractor`, `FormExtractor`, `IpExtractor`, `HeaderExtractor` and `ParameterExtractor` are the classes used by the clients to extract the right credentials from the HTTP request
* the `UsernamePasswordCredentials` class is the username/password credentials while the `TokenCredentials` class represents a String credentials (both inherit from `HttpCredentials`)
* the `IpAuthenticator` class validate the IP address based on a regexp (it inherits from `Authenticator`)
* the `AuthenticatorProfileCreator` class retrieves the user profile saved by an `Authenticator` (it inherits from the `ProfileCreator`)
* the `HttpProfile` class is the user profile returned by all HTTP clients.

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

In case you use the library against Microsoft ADFS (Active Directory Federation Services), a SAML Identity Provider server, please have a look into file README-ADFS.txt for details on how to setup your client.

#### pac4j-gae:

This module is dedicated to Gae connexion login mechanism support:

* the `GaeUserServiceClient` is the client for Gae
* the `GaeUserServiceCredentials` class is the credentials for gae support
* the `GaeUserServiceProfile` class is the associated profile, returned by the client.

This module is based on the `pac4j-core` module and the [Google App Engine API](http://appengine.google.com) library.

#### pac4j-oidc:

This module is dedicated to OpenID Connect 1.0 support:

* the `OidcClient` class is the client for integrating with an OpenID Connect compliant Provider
* the `OidcCredentials` class is the credentials for OpenID Connect support
* the `OidcProfile` class is the user profile returned by the *OidcClient*.

This module is based on the `pac4j-core` module and the excellent [Nimbus OAuth 2.0 SDK with OpenID Connect extensions](http://connect2id.com/products/nimbus-oauth-openid-connect-sdk).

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

#### pac4j-test-cas

This module is made to test CAS support in `pac4j`.

Learn more by browsing the [Javadoc](https://pac4j.github.io/pac4j/apidocs/pac4j/index.html).
