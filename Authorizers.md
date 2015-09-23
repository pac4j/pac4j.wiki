**Authorizers** are made to check authorizations on the user profile and/or the web context.

To check roles and permissions on the user profile, you first need to compute them by creating an [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/AuthorizationGenerator.java) and attaching it to the appropriate `Client` (using the `addAuthorizationGenerator` method).

Available **authorizers**:

- [`RequireAnyRoleAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyRoleAuthorizer.java): check that a user profile has at least one of the expected roles

- [`RequireAllRolesAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllRolesAuthorizer.java): check that a user profile has all the expected roles

- [`RequireAnyPermissionAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyPermissionAuthorizer.java): check that a user profile has at least one of the expected permissions

- [`RequireAllPermissionsAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllPermissionsAuthorizer.java): check that a user profile has all the expected permissions

- [`CsrfAuthorizer`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/CsrfAuthorizer.java): check that the web context has the appropriate CSRF token in order to protect against CSRF attacks. Using the [`DefaultCsrfTokenGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-http/src/main/java/org/pac4j/http/authorization/DefaultCsrfTokenGenerator.java), you can get the CSRF token and send it as a parameter (POST request) or as a header. The `CsrfAuthorizer` checks that the request has a CSRF token (found in a parameter or header)