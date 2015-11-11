A [`Client`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/client/Client.java) is an authentication mechanism. It can be of two kinds:
- a **direct / stateless client** is for web services: credentials are passed with the HTTP request and an [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/credentials/authenticator/Authenticator.java) must be defined to validate the credentials (a specific [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/profile/creator/ProfileCreator.java) must also be defined if the user profile is not created by the authenticator)
- a **stateful / indirect client** is for UI interactions: the user is redirected to the external identity provider, logs in and is finally redirected back to the application.

Here are all available authentication mechanisms **clients** and **authenticators**:

| Authentication mechanism | Type of mechanism | Module | Classes
|--------------------------|-------------------|--------|--------
| CAS server | Indirect | pac4j-cas | CasClient & CasProxyReceptor / CasProfile & CasProxyProfile
| CAS server using OAuth Wrapper | Indirect | pac4j-oauth | CasOAuthWrapperClient / CasOAuthWrapperProfile
| DropBox | pac4j-oauth | DropBoxClient / DropBoxProfile
| Facebook | Indirect | pac4j-oauth | FacebookClient / FacebookProfile
| Odnoklassniki | Indirect | pac4j-oauth | OkClient/ OkProfile
| GitHub | Indirect | pac4j-oauth | GitHubClient / GitHubProfile
| Google | Indirect | pac4j-oauth | Google2Client / Google2Profile
| LinkedIn | Indirect | pac4j-oauth | LinkedIn2Client / LinkedIn2Profile
| Twitter | Indirect | pac4j-oauth | TwitterClient / TwitterProfile
| Windows Live | Indirect | pac4j-oauth | WindowsLiveClient / WindowsLiveProfile
| WordPress | Indirect | pac4j-oauth | WordPressClient / WordPressProfile
| Yahoo | Indirect | pac4j-oauth | YahooClient / YahooProfile
| PayPal | Indirect | pac4j-oauth | PayPalClient / PayPalProfile
| Vk | Indirect | pac4j-oauth | VkClient / VkProfile
| Foursquare | Indirect | pac4j-oauth | FoursquareClient / FoursquareProfile
| Bitbucket | Indirect | pac4j-oauth | BitbucketClient / BitbucketProfile
| ORCiD | Indirect | pac4j-oauth | OrcidClient / OrcidProfile
| Strava | Indirect | pac4j-oauth | StravaClient / StravaProfile
| Basic authentication (websites) | Indirect | pac4j-http | IndirectBasicAuthClient / HttpProfile
| Form authentication (webistes) | Indirect | pac4j-http | FormClient / HttpProfile
| Yahoo | Indirect | pac4j-openid | YahooOpenIdClient / YahooOpenIdProfile
| SAML Identity Provider | Indirect | pac4j-saml | Saml2Client / Saml2Profile
| Google App Engine User Service | Indirect | pac4j-gae | GaeUserServiceClient / GaeUserServiceProfile
| OpenID Connect Provider | Indirect | pac4j-oidc | OidcClient / OidcProfile
| Basic auth (web services) | Direct | pac4j-http | DirectBasicAuthClient / HttpProfile
| IP address based authentication (web services) | Direct | pac4j-http | IpClient / HttpProfile
| Cookie based authentication (web services) | Direct | pac4j-http | CookieClient / HttpProfile
| IP regexp authentication | Direct | pac4j-http | IpRegexpAuthenticator
| Header based authentication (web services) | Direct | pac4j-http | HeaderClient / HttpProfile
| Request parameter based authentication (web services) | Direct | pac4j-http | ParameterClient / HttpProfile
| JWT generation / authentication (web services) | Direct | pac4j-jwt | JwtGenerator / JwtAuthenticator
| LDAP authentication | Direct | pac4j-ldap | LdapAuthenticator / LdapProfile
| Relational DB authentication | Direct | pac4j-sql | DbAuthenticator / DbProfile
| MongoDB authentication | Direct | pac4j-mongo | MongoAuthenticator / MongoProfile
| Stormpath authentication | Direct | pac4j-stormpath | StormpathAuthenticator / StormpathProfile

### CAS support

To integrate an application with a CAS server, you should use the `org.pac4j.cas.client.CasClient`:

    // declare the client
    CasClient client = new CasClient();
    // define the client application callback url
    client.setCallbackUrl("http://myserver/myapp/callbackUrl");

For proxy support, the `org.pac4j.cas.client.CasProxyReceptor` class must be used (on the same or new callback url) and declared within the `CasClient` class:

    casClient.setCasProxyReceptor(new CasProxyReceptor());
    // casClient.setAcceptAnyProxy(false);
    // casClient.setAllowedProxyChains(proxies);

In this case, the `org.pac4j.cas.profile.CasProxyProfile` must be used to get proxy tickets for other CAS services:

    CasProxyProfile casProxyProfile = (CasProxyProfile) casProfile;
    String proxyTicket = casProxyProfile.getProxyTicketFor(anotherCasService);

### SAML support

To integrate an application with a SAML2 Identity Provider server, you should use the `org.pac4j.saml.client.SAML2Client`:

    //Generate a keystore for all signature and encryption stuff:
    keytool -genkeypair -alias pac4j-demo -keypass pac4j-demo-passwd -keystore samlKeystore.jks -storepass pac4j-demo-passwd -keyalg RSA -keysize 2048 -validity 3650

    // define the configuration
    SAML2ClientConfiguration cfg = new SAML2ClientConfiguration("resource:samlKeystore.jks", "pac4j-demo-passwd", "pac4j-demo-passwd", "resource:testshib-providers.xml");
    cfg.setMaximumAuthenticationLifetime(3600);
    cfg.setServiceProviderEntityId("urn:mace:saml:pac4j.org");
    cfg.setServiceProviderMetadataPath(new File("target", "sp-metadata.xml").getAbsolutePath());
    // declare the client
    Saml2Client client = new Saml2Client(cfg);
    // Configure the callback url either directly or with the Clients container
    // The callback url will be the SP entity ID
    client.setCallbackUrl("http://localhost:8080/callback");

    // generate pac4j SAML2 Service Provider metadata to import on Identity Provider side
    String spMetadata = client.getServiceProviderMetadataResolver().getMetadata();

#### Additional configuration:

Once you have an authenticated web session on the Identity Provider, usually it won't prompt you again to enter your credentials and it will automatically generate you a new assertion. By default, the SAML pac4j client will accept assertions based on a previous authentication for one hour. If you want to change this behaviour, set the maximumAuthenticationLifetime parameter:

    // Lifetime in seconds
    client.setMaximumAuthenticationLifetime(600);

By default, the entity ID of your application (the Service Provider) will be equals to the pac4j callback url. This can lead to problems with some IDP because of the query string not being accepted (like ADFS2.0). You can force your own entity ID with the serviceProviderEntityId parameter:

    // custom SP entity ID
    client.setSpEntityId("http://localhost:8080/callback");


### OpenID Connect support

To integrate an application with an OpenID Connect Provider server, you should use the `org.pac4j.oidc.client.OidcClient`:

    // build the client
    final OidcClient client = new OidcClient();
    // set client ID
    client.setClientID("xxx.apps.googleusercontent.com");
    // set secret
    client.setSecret("yyy");
    // set discovery URI
    client.setDiscoveryURI("https://accounts.google.com/.well-known/openid-configuration");

#### Additional configuration:

You can set additional parameters by using the `addCustomParam(String key, String value)` method. For instance:

    // use nonce in authentication request
    client.addCustomParam("useNonce", "true");
    // select display mode: page, popup, touch, and wap
    client.addCustomParam("display", "popup");
    // select prompt mode: none, consent, select_account
    client.addCustomParam("prompt", "none");
