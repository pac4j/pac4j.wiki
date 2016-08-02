The [`Authenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/Authenticator.java) is the interface to implement to validate credentials: it works with a [`ProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/creator/ProfileCreator.java) which is responsible for building the user profile.

Generally, the `Authenticator` also creates the user profile during the credentials validation and saves it in the credentials, so that the default `AuthenticatorProfileCreator` defined in clients can retrieve it. So, in most cases, it's not necessary to define a `ProfileCreator`, but this is perfectly feasible.

### Available authenticators:

| Mechanism | Module | Class
|--------------------------|--------|--------
| IP regexp authentication | pac4j-http | [`IpRegexpAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/authorizer/IpRegexpAuthorizer.java)
| JWT validation | pac4j-jwt | [`JwtAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-jwt/src/main/java/org/pac4j/jwt/credentials/authenticator/JwtAuthenticator.java)
| LDAP authentication | pac4j-ldap | [`LdapAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-ldap/src/main/java/org/pac4j/ldap/credentials/authenticator/LdapAuthenticator.java)
| Relational DB authentication | pac4j-sql | [`DbAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-sql/src/main/java/org/pac4j/sql/credentials/authenticator/DbAuthenticator.java)
| MongoDB authentication | pac4j-mongo | [`MongoAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-mongo/src/main/java/org/pac4j/mongo/credentials/authenticator/MongoAuthenticator.java)
| Stormpath authentication | pac4j-stormpath | [`StormpathAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-stormpath/src/main/java/org/pac4j/stormpath/credentials/authenticator/StormpathAuthenticator.java)

There is also a specific [`LocalCachingAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/LocalCachingAuthenticator.java) available in the `pac4j-core` module which does not actually perform any credentials validation, but caches the resulted user profile depending on the provided credentials.

For direct clients, credentials are passed and validated for each request, which may lead to performance issues so the use of a cache is generally recommended and this can be done using the `LocalCachingAuthenticator`:

**Example:**

```java
authenticator = new LocalCachingAuthenticator(new JwtAuthenticator(secret), 10000, 15, TimeUnit.MINUTES);
```

#### Password encoders:

For the `UsernamePasswordAuthenticator` types of authenticators, the root implementation: [`AbstractUsernamePasswordAuthenticator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/authenticator/AbstractUsernamePasswordAuthenticator.java) allows you to define a `PasswordEncoder` which may be used in the authenticators: the password will be encoded before being checked against the source of the credentials.

By default, no encoding is performed (`NopPasswordEncoder`), but you can use the default implementation: [`BasicSaltedSha512PasswordEncoder`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/credentials/password/BasicSaltedSha512PasswordEncoder.java) or create your own.


### Available profile creators:

Currently, the [`AuthenticatorProfileCreator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/profile/creator/AuthenticatorProfileCreator.java) is the only available profile creator.
