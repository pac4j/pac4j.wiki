Things are fairly simple and always the same for each and new version:

1. we upgrade / improve the core: `pac4j-*` libraries -> [pac4j](https://github.com/pac4j/pac4j)
2. we / specific developer communities update the implementation libraries: `*-pac4j` libraries -> [play-pac4j](https://github.com/pac4j/play-pac4j), [spark-pac4j](https://github.com/pac4j/spark-pac4j), [j2e-pac4j](https://github.com/pac4j/j2e-pac4j)... based on the new `pac4j-core` library.

The core will always be managed by me (@leleuj) and the pac4j core developers.

**My wish is that communities will take the lead on their specific implementations**, like it's already the case for the [ratpack-pac4j](https://github.com/ratpack/ratpack/tree/master/ratpack-pac4j), [jooby-pac4j](https://github.com/jooby-project/jooby/tree/master/jooby-pac4j), [buji-pac4j](https://github.com/bujiio/buji-pac4j) and [cas-server-support-pac4j](https://github.com/Jasig/cas/tree/master/cas-server-support-pac4j) libraries.

Between versions 1.0 and 1.7, `pac4j` has gained more and more supports for various protocols: CAS, OAuth, SAML, OpenId (Connect), HTTP and GAE which all follow the same mechanism: redirect the user to the identity provider for authentication and finish the authentication process when the user is redirected back to the application.

Currently, we are working on the **new version 1.8 which will support REST calls and authorizations**, meaning that direct credentials are provided along the HTTP request (no redirection to an identity provider). JWT support is done and LDAP, database supports will be added soon. The first implementation libraries will be upgraded to this new version 1.8.

Any help on the core or on any implementation library will be appreciated.
