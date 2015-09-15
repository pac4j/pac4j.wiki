Here are all available authentication mechanisms (`Client`s and `Authenticator`s):

| Authentication mechanism | Module | Classes
|--------------------------|--------|--------
| CAS server | pac4j-cas | CasClient & CasProxyReceptor / CasProfile
| CAS server using OAuth Wrapper | pac4j-oauth | CasOAuthWrapperClient / CasOAuthWrapperProfile
| DropBox | pac4j-oauth | DropBoxClient / DropBoxProfile
| Facebook | pac4j-oauth | FacebookClient / FacebookProfile
| Odnoklassniki | pac4j-oauth | OkClient/ OkProfile
| GitHub | pac4j-oauth | GitHubClient / GitHubProfile
| Google | pac4j-oauth | Google2Client / Google2Profile
| LinkedIn | pac4j-oauth | LinkedInClient & LinkedIn2Client / LinkedInProfile & LinkedIn2Profile
| Twitter | pac4j-oauth | TwitterClient / TwitterProfile
| Windows Live | pac4j-oauth | WindowsLiveClient / WindowsLiveProfile
| WordPress | pac4j-oauth | WordPressClient / WordPressProfile
| Yahoo | pac4j-oauth | YahooClient / YahooProfile
| PayPal | pac4j-oauth | PayPalClient / PayPalProfile
| Vk | pac4j-oauth | VkClient / VkProfile
| Foursquare | pac4j-oauth | FoursquareClient / FoursquareProfile
| Bitbucket | pac4j-oauth | BitbucketClient / BitbucketProfile
| ORCiD | pac4j-oauth | OrcidClient / OrcidProfile
| Strava | pac4j-oauth | StravaClient / StravaProfile
| Web sites with basic auth authentication | pac4j-http | IndirectBasicAuthClient / HttpProfile
| Web sites with form authentication | pac4j-http | FormClient / HttpProfile
| Yahoo | pac4j-openid | YahooOpenIdClient / YahooOpenIdProfile
| SAML Identity Provider | pac4j-saml | Saml2Client / Saml2Profile
| Google App Engine User Service | pac4j-gae | GaeUserServiceClient / GaeUserServiceProfile
| OpenID Connect Provider | pac4j-oidc | OidcClient / OidcProfile
| Web sites supporting direct basic auth authentication | pac4j-http | BasicAuthClient / HttpProfile
| Web sites with IP address authentication | pac4j-http | IpClient / HttpProfile
| IP regexp authentication | pac4j-http | IpRegexpAuthenticator
| Web sites supporting header authentication | pac4j-http | HeaderClient / HttpProfile
| Web sites supporting parameter authentication | pac4j-http | ParameterClient / HttpProfile
| JWT generation / authentication | pac4j-jwt | JwtGenerator / JwtAuthenticator
| LDAP authentication | pac4j-ldap | LdapAuthenticator / LdapProfile
| Relational DB authentication | pac4j-sql | DbAuthenticator / DbProfile
| MongoDB authentication | pac4j-mongo | MongoAuthenticator / MongoProfile
| Stormpath authentication | pac4j-stormpath | StormpathAuthenticator / StormpathProfile
