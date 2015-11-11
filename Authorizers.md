**Authorizers** are made to check authorizations on the user profile and/or the web context.

To check roles and permissions on the user profile, you first need to compute them by creating an [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/AuthorizationGenerator.java) and attaching it to the appropriate `Client` (using the `addAuthorizationGenerator` method).

### Available **authorizers**:

- [`RequireAnyRoleAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyRoleAuthorizer.java): check that a user profile has at least one of the expected roles

- [`RequireAllRolesAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllRolesAuthorizer.java): check that a user profile has all the expected roles

- [`RequireAnyPermissionAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyPermissionAuthorizer.java): check that a user profile has at least one of the expected permissions

- [`RequireAllPermissionsAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllPermissionsAuthorizer.java): check that a user profile has all the expected permissions

- [`CsrfAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/CsrfAuthorizer.java): check that the web context has the appropriate CSRF token in order to protect against CSRF attacks. Using the [`DefaultCsrfTokenGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/DefaultCsrfTokenGenerator.java), you can get the CSRF token and send it as a parameter (POST request) or as a header. The `CsrfAuthorizer` checks that the request has a CSRF token (found in a parameter or header)

- [`IpRegexpAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/authorizer/IpRegexpAuthorizer.java): checks the incoming IP address

- [`XFrameOptionsAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XFrameOptionsAuthorizer.java): checks that the website is not called in a Iframe

- [`XSSProtectionAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XSSProtectionAuthorizer.java): protects against XSS attacks

- [`XContentTypeOptionsAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/XContentTypeOptionsAuthorizer.java): prevents the browser from doing MIME-type sniffing

- [`StrictTransportSecurityAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/StrictTransportSecurityAuthorizer.java): enforces the browser that it should only be communicated with using HTTPS

- [`CheckHttpMethodAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/CheckHttpMethodAuthorizer.java): checks the HTTP method of the current request

- [`CheckProfileTypeAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/authorizer/CheckProfileTypeAuthorizer.java): checks the current profile type of the authenticated user

### Creating your own authorizer

Creating an authorizer is very easy: you just need to implement the `Authorizer` interface and define the check logic inside the `isAuthorized` method.
