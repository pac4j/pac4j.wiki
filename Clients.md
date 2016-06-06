A [`Client`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/Client.java) represents an authentication mechanism. It performs the login process and returns (if successful) a user profile ([`UserProfile`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/UserProfile.java)) whose roles and permissions can be computed via the appropriate [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/generator/AuthorizationGenerator.java).

It can be of two kinds:
- a **direct client** is for web services: credentials are passed for each and every HTTP request and the authentication (credentials validation) occurs for each HTTP request. The returned user profile is only available during the HTTP request, it's a stateless mechanism (by default)
- an **indirect client** is for UI interactions: when trying to access a protected url, the user is redirected to the external identity provider (or a local form or basic auth), logs in and is finally redirected back to the application. The authentication happens once and lasts until the user explicitly logs out or the web session expires. The returned user profile is available for all subsequent requests, it is stored in the web session, it's a stateful mechanism.

See the [authentication flows](https://github.com/pac4j/pac4j/wiki/Authentication-flows).

For most indirect clients, the credentials validation and the user profile retrieval are done by the remote identity provider. For local form and basic auth as well as for all direct clients, it's not the case and the way to validate credentials must be defined via an [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/credentials/authenticator/Authenticator.java) and the way to create a user profile must be defined via a [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/profile/creator/ProfileCreator.java). Generally, no profile creator is necessary as the user retrieved by the `Authenticator` during the validation credentials is returned by the default [`AuthenticatorProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/profile/creator/AuthenticatorProfileCreator.java).

So we have two main families of direct / indirect clients:
- [`DirectClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/DirectClient.java) and [`IndirectClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/IndirectClient.java) are base classes to be overriden and implemented as a whole to build direct / indirect clients
- [`DirectClientV2`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/DirectClientV2.java) and [`IndirectClientV2`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/IndirectClientV2.java) are base classes to be overriden and built with small components: [`RedirectActionBuilder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/redirect/RedirectActionBuilder.java), [`CredentialsExtractor`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/extractor/CredentialsExtractor.java), [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/credentials/authenticator/Authenticator.java) and [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/profile/creator/ProfileCreator.java).

### CAS (pac4j-cas module)

To login with a CAS server, an indirect [`CasClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-cas/src/main/java/org/pac4j/cas/client/CasClient.java) must be defined and optionally a [`CasProxyReceptor`](https://github.com/pac4j/pac4j/blob/master/pac4j-cas/src/main/java/org/pac4j/cas/client/CasProxyReceptor.java) to deal with proxies. For example: `CasClient casClient = new CasClient("https://mycasserver/login");`

=> [More information](#cas-support)

The [`CasRestFormClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-cas/src/main/java/org/pac4j/cas/client/rest/CasRestFormClient.java) and [`CasRestBasicAuthClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-cas/src/main/java/org/pac4j/cas/client/rest/CasRestBasicAuthClient.java) are direct clients which can be used to interact with the REST API of a CAS server. For performance reasons, a `LocalCachingAuthenticator` should be used to avoid sending the credentials for each request. Example: `CasRestFormClient casRestClient = new CasRestFormClient(new LocalCachingAuthenticator(new CasRestAuthenticator("https://mycasserver/"), 100, 10, TimeUnit.SECONDS));`. 

### OAuth (pac4j-oauth module)

Use the following clients to login with their corresponding identity providers:

[BitBucket](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/BitbucketClient.java) - [CAS server using OAuth protocol](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/CasOAuthWrapperClient.java) - [DropBox](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/DropBoxClient.java) - [Facebook](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/FacebookClient.java) - [Foursquare](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/FoursquareClient.java) - [Github](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/GitHubClient.java) - [Google](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/Google2Client.java) - [LinkedIn](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/LinkedIn2Client.java) - [Odnoklassniki](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/OkClient.java) - [ORCiD](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/OrcidClient.java) - [Paypal](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/PayPalClient.java) - [Strava](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/StravaClient.java) - [Twitter](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/TwitterClient.java) - [Vk](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/VkClient.java) - [Windows Live](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/WindowsLiveClient.java) - [Word Press](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/WordPressClient.java) - [Yahoo](https://github.com/pac4j/pac4j/blob/master/pac4j-oauth/src/main/java/org/pac4j/oauth/client/YahooClient.java)

### SAML (pac4j-saml module)

The [`SAML2Client`](https://github.com/pac4j/pac4j/blob/master/pac4j-saml/src/main/java/org/pac4j/saml/client/SAML2Client.java) allows to login with a SAML 2 identity provider => [More information](#saml-support)

### OpenID Connect (pac4j-oidc module)

You can use the following clients for:

[Any OpenID Connect provider](https://github.com/pac4j/pac4j/blob/master/pac4j-oidc/src/main/java/org/pac4j/oidc/client/OidcClient.java) - [Google](https://github.com/pac4j/pac4j/blob/master/pac4j-oidc/src/main/java/org/pac4j/oidc/client/GoogleOidcClient.java) - [Azure Active Directory](https://github.com/pac4j/pac4j/blob/master/pac4j-oidc/src/main/java/org/pac4j/oidc/client/AzureAdClient.java)

=> [More information](#openid-connect-support)
### HTTP clients (pac4j-http module)

You can use the following clients depending on the way the credentials are passed to the HTTP request:

[Form (indirect)](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/indirect/FormClient.java) - [Basic auth (indirect)](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/indirect/IndirectBasicAuthClient.java) - [Basic auth (direct)](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/direct/DirectBasicAuthClient.java) - [IP](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/direct/IpClient.java) - [Cookie](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/direct/CookieClient.java) - [Header](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/direct/HeaderClient.java) - [Parameter](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/client/direct/ParameterClient.java)

They require an `Authenticator` (and optionally a `ProfileCreator`):

| Mechanism | Module | Class
|--------------------------|--------|--------
| IP regexp authentication | pac4j-http | [`IpRegexpAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/authorizer/IpRegexpAuthorizer.java)
| Cache | pac4j-core | [`LocalCachingAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/LocalCachingAuthenticator.java)
| JWT generation / authentication | pac4j-jwt | [`JwtAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-jwt/src/main/java/org/pac4j/jwt/credentials/authenticator/JwtAuthenticator.java)
| LDAP authentication | pac4j-ldap | [`LdapAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-ldap/src/main/java/org/pac4j/ldap/credentials/authenticator/LdapAuthenticator.java)
| Relational DB authentication | pac4j-sql | [`DbAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-sql/src/main/java/org/pac4j/sql/credentials/authenticator/DbAuthenticator.java)
| MongoDB authentication | pac4j-mongo | [`MongoAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-mongo/src/main/java/org/pac4j/mongo/credentials/authenticator/MongoAuthenticator.java)
| Stormpath authentication | pac4j-stormpath | [`StormpathAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-stormpath/src/main/java/org/pac4j/stormpath/credentials/authenticator/StormpathAuthenticator.java)

### Google App Engine (pac4j-gae module)

Use the [`GaeUserServiceClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-gae/src/main/java/org/pac4j/gae/client/GaeUserServiceClient.java) to login with the UserService of the Google App Engine.

### OpenID: pac4j-openid module

The OpenID protocol is not used very much, but you can still login with Yahoo using the [`YahooOpenIdClient`](https://github.com/pac4j/pac4j/blob/master/pac4j-openid/src/main/java/org/pac4j/openid/client/YahooOpenIdClient.java).


==

### CAS support

To integrate an application with a CAS server, you should use the `org.pac4j.cas.client.CasClient`:

```java
CasClient client = new CasClient("https://casserverpac4j.herokuapp.com/login");
```

The url provided in the constructor must be the login url of the CAS server. you can also configure your CAS server only from its prefix url:

```java
CasClient client = new CasClient();
client.setCasPrefixUrl("https://casserverpac4j.herokuapp.com");
```

Or you can define the CAS protocol you want to support (`CasProtocol.CAS30` by default):

```java
CasClient client = new CasClient("https://casserverpac4j.herokuapp.com/login", CasProtocol.CAS20);
```

For proxy support, the `org.pac4j.cas.client.CasProxyReceptor` class must be used (on the same or new callback url) and declared within the `CasClient` class:

```java
casClient.setCasProxyReceptor(new CasProxyReceptor());
// casClient.setAcceptAnyProxy(false);
// casClient.setAllowedProxyChains(proxies);
// casClient.setCasProtocol(CasProtocol.CAS20);
```

In this case, a `org.pac4j.cas.profile.CasProxyProfile` is returned after a successful authentication and it can be used to get proxy tickets for other CAS services:

```java
CasProxyProfile casProxyProfile = (CasProxyProfile) casProfile;
String proxyTicket = casProxyProfile.getProxyTicketFor(anotherCasService);
```

==

### SAML support

To integrate an application with a SAML2 Identity Provider server, you should use the `org.pac4j.saml.client.SAML2ClientConfiguration` and the `org.pac4j.saml.client.SAML2Client`.

First, you need to generate a keystore for all signature and encryption operations:

```bash
keytool -genkeypair -alias pac4j-demo -keypass pac4j-demo-passwd -keystore samlKeystore.jks -storepass pac4j-demo-passwd -keyalg RSA -keysize 2048 -validity 3650
```

Then, define the SAML configuration:

```java
SAML2ClientConfiguration cfg = new SAML2ClientConfiguration("resource:samlKeystore.jks", "pac4j-demo-passwd", "pac4j-demo-passwd", "resource:testshib-providers.xml");
```

The first parameter (`keystorePath`) should point to your keystore:
- using the `resource:` prefix, the following file path will be searched in as a resources stream (`CommonHelper.class.getResourceAsStream`)
- using the `classpath:` prefix, the following file path will be searched in as a resources stream (`Thread.currentThread().getContextClassLoader().getResourceAsStream`)
- using `file:` prefix means the keystore is accessible on the following file path
- it can also be an url (starting with `http:` or `https:`)
- otherwise, it is considered to be a file path.

The second parameter (`keystorePassword`) is the value of the `-storepass` option for the keystore generation while the third parameter (`privateKeyPassword`) is the value of the `-keypass` option.

The fourth parameter (`identityProviderMetadataPath`) should point to your IdP metadata, assuming you can use the same syntax than for the keystore.

Finally, you need to declare the `SAML2Client` based on the previous configuration:

```java
Saml2Client client = new Saml2Client(cfg);
```

#### Additional configuration:

Once you have an authenticated web session on the Identity Provider, usually it won't prompt you again to enter your credentials and it will automatically generate you a new assertion. By default, the SAML pac4j client will accept assertions based on a previous authentication for one hour. If you want to change this behaviour, set the maximumAuthenticationLifetime parameter:

```java
// Lifetime in seconds
client.setMaximumAuthenticationLifetime(600);
```

By default, the entity ID of your application (the Service Provider) will be equals to the pac4j callback url. This can lead to problems with some IDP because of the query string not being accepted (like ADFS2.0). You can force your own entity ID with the serviceProviderEntityId parameter:

```java
// custom SP entity ID
cfg.setServiceProviderEntityId("http://localhost:8080/callback?client_name=SAML2Client");
```

To configure the supported algorithms and digest methods for the initial authentication request, specify what is supported via the configuration object:

```java
cfg.setBlackListedSignatureSigningAlgorithms(...);
cfg.setSignatureAlgorithms(...);
cfg.setSignatureReferenceDigestMethods(...);
cfg.setSignatureCanonicalizationAlgorithm(...);
```

By default, assertions must be signed, but this may be disabled using:

```java
cfg.setWantsAssertionsSigned(false);
```

The final result will be determined based on the IdP metadata and the configuration above. The IdP metadata will always be chosen in favor of the Pac4j configuration, so if you need to purely rely on Pac4j, you need to modify the metadata. 

You can generate the SP metadata in two ways:
- either programmatically using the `SAML2Client`: `String spMetadata = client.getServiceProviderMetadataResolver().getMetadata();`
- or by defining the appropriate configuration: `cfg.setServiceProviderMetadataPath("/tmp/sp-metadata.xml");`

In case you use the library against Microsoft ADFS (Active Directory Federation Services), a SAML Identity Provider server, please have a look into file README-ADFS.txt for details on how to setup your client.

==

### OpenID Connect support

To integrate an application with an OpenID Connect Provider server, you should use the `org.pac4j.oidc.client.OidcClient`:

```java
final OidcClient client = new OidcClient();
client.setClientID("xxx.apps.googleusercontent.com");
client.setSecret("yyy");
client.setDiscoveryURI("https://accounts.google.com/.well-known/openid-configuration");
```

The `clientID` and `secret` will be provided by the OpenID Connect provider, as well as the discovery URI (to read the metadata of the provider).

#### Additional configuration:

You can request to use the `nonce` parameter to reinforce security via:

```java
client.setUseNonce(true);
```

You can also choose your preferred algorithm to sign the JSON web tokens:

```java
client.setPreferredJwsAlgorithm(JWSAlgorithm.RS256);
```

You can finally set additional parameters by using the `addCustomParam(String key, String value)` method:

```java
// select display mode: page, popup, touch, and wap
client.addCustomParam("display", "popup");
// select prompt mode: none, consent, select_account
client.addCustomParam("prompt", "none");
```

==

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