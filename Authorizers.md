`Authorizer`s are made to check authorizations on the user profile and/or the web context.

To check roles and permissions on the user profile, you first need to compute them by creating an [`AuthorizationGenerator`](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/AuthorizationGenerator.java) and attaching it to the appropriate `Client` (using the addAuthorizationGenerator method).

Available `Authorizer`s:

- [RequireAnyRoleAuthorizer](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyRoleAuthorizer.java): check that a user profile has at least one of the expected roles

- [RequireAllRolesAuthorizer](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllRolesAuthorizer.java): check that a user profile has all the expected roles

- [RequireAnyPermissionAuthorizer](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAnyPermissionAuthorizer.java): check that a user profile has at least one of the expected permissions

- [RequireAllPermissionsAuthorizer](https://github.com/pac4j/pac4j/blob/master/pac4j-core/src/main/java/org/pac4j/core/authorization/RequireAllPermissionsAuthorizer.java): check that a user profile has all the expected permissions