**Authorizers** are meant to check authorizations to access a resource (an url):

* either on the authenticated user profile: has the user the appropriate role?
* or on the web context: can you call this resource in an iframe?

Notice that this concept of `Authorizer` has a broader meaning than generally in the security field.


### Available **authorizers** for the user profile:

To check roles and permissions on the user profile, you first need to compute them by creating an [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/generator/AuthorizationGenerator.java) and attaching it to the appropriate `Client` (using the `addAuthorizationGenerator` method).

- [`RequireAnyRoleAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/RequireAnyRoleAuthorizer.java) checks that a user profile has at least one of the expected roles

- [`RequireAllRolesAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/RequireAllRolesAuthorizer.java) checks that a user profile has all the expected roles

- [`RequireAnyPermissionAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/RequireAnyPermissionAuthorizer.java) checks that a user profile has at least one of the expected permissions

- [`RequireAllPermissionsAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/RequireAllPermissionsAuthorizer.java) checks that a user profile has all the expected permissions

- [`CheckProfileTypeAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/CheckProfileTypeAuthorizer.java) checks the current profile type of the authenticated user


### Available **authorizers** for the web context:

All pac4j implementations using authorizers (except Jooby and Ratpack) use the [`DefaultAuthorizationChecker`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/checker/DefaultAuthorizationChecker.java) component and thus, some of the following `Authorizer` are automatically available via the short names described below. You can even use the following shortcuts: `securityheaders` for `hsts,nosniff,noframe,xssprotection,nocache` and `csrf` for `csrfToken,csrfCheck`.

- [`IpRegexpAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/authorizer/IpRegexpAuthorizer.java) checks the incoming IP address

- [`CheckHttpMethodAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/CheckHttpMethodAuthorizer.java) checks that the request was performed with the appropriate HTTP method

- [`CsrfTokenGeneratorAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/csrf/CsrfTokenGeneratorAuthorizer.java) generates a CSRF token based on a provided `CsrfTokenGenerator` and adds it to the current request (`pac4jCsrfToken` attribute) and saves it in the `pac4jCsrfToken` cookie. Default authorizer available as `csrfToken`

- [`CsrfAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/csrf/CsrfAuthorizer.java) check sthat the web context has the appropriate CSRF token in order to protect against CSRF attacks. Using the [`DefaultCsrfTokenGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/csrf/DefaultCsrfTokenGenerator.java) or the `csrfToken` authorizer, you can get the CSRF token and send it as a parameter or as a header. The `CsrfAuthorizer` checks that the request is a POST and has a CSRF token (found in a parameter or header). Default authorizer available as `csrfCheck`

- [`XFrameOptionsHeader`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XFrameOptionsHeader.java) checks that the website is not called in a Iframe. Default authorizer available as `noframe`

- [`XSSProtectionHeader`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XSSProtectionHeader.java) protects against XSS attacks. Default authorizer available as `xssprotection`

- [`XContentTypeOptionsHeader`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XContentTypeOptionsHeader.java) prevents the browser from doing MIME-type sniffing. Default authorizer available as `nosniff`

- [`StrictTransportSecurityHeader`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/StrictTransportSecurityHeader.java) enforces the browser that it should only be communicated with using HTTPS. Default authorizer available as `hsts`

- [`CacheControlHeader`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/CacheControlHeader.java) enforces the browser that it should only be communicated with using HTTPS. Default authorizer available as `nocache`


### Creating your own authorizer

Creating an authorizer is very easy: you just need to implement the `Authorizer` interface and define the check logic inside the `isAuthorized` method.
