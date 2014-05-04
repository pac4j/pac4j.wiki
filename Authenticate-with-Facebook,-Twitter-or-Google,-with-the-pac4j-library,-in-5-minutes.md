Modern web sites authenticate their users through local forms but also through services like Facbeook or Gmail. But, having multiples solutions makes life harder for the developers who need to implement all these protocols. Fortunately, there is the pac4j library. It provides a simple interface to authenticate against the most popular providers, just in a few lines of source code. Let's see how we can do it in 5 minutes.

# Introduction

On web sites, users generally need to authenticate. While they could use a local authentication, users want to use more and more their favourite accounts (Facebook, Twitter or Google...)

Delegating authentication has become a major issue. Though, every identity provider (OAuth protocol for Facebook, OpenID for Google, ...) has various solutions and libraries, less or more complex, leading developers to relearn everything for every new development.

The pac4j library solves this problem by providing a simple and consistent solution for all identity providers, protocols and frameworks of the Java Virtual Machine (JVM).

This ecosystem is composed of:
- a set of modules (pac4j-core, pac4j-oauth, pac4j-openid…) which implements all the logic of the different protocols and identity providers: the developer will choose the appropriate modules for the requested identity providers;
- a set of libraries dedicated to different JVM frameworks: j2e-pac4j for a simple J2E application, spring-security-pac4j for a Spring-Security application, buji-pac4j for a Shiro application, play-pac4j for the Play framework... The developer will choose the appropriate library for his application;
- a set of web application demos (for JEE, Spring-Security, Shiro, Play, ...) showing the most common use cases.

<a href="http://www.pac4j.org/img/vue_globale.png" target="_blank"><img src="http://www.pac4j.org/img/vue_globale.png" /></a>

At the moment, pac4j supports 5 protocols and 18 identity providers:
- OAuth : Facebook, GitHub, Google, LinkedIn, Twitter, Yahoo, Windows Live, WordPress, DropBox, PayPal, Vk.com, Foursquare, an OAuth wrapper for the CAS server;
- CAS : CAS servers;
- OpenID : Google;
- SAML : SAML 2 IdP;
- HTTP : authentication by form or basic auth.

# Protect your J2E application

The first step to add the Facebook authentication in a J2E application is to add the following dependencies:
- pac4j-oauth (protocol used by Facebook);
- j2e-pac4j (for a J2E application).

For Maven for example, you would need to add the following dependencies to the pom.xml file:

**pom.xml**

    <dependency>
      <groupId>org.pac4j</groupId>
      <artifactId>j2e-pac4j</artifactId>
      <version>1.0.2</version>
    </dependency>
    <dependency>
      <groupId>org.pac4j</groupId>
      <artifactId>pac4j-oauth</artifactId>
      <version>1.5.0</version>
    </dependency>

The second step is to define, for each identity provider, the right client to perform the authentication. For Facebook, Twitter and Google (OAuth providers), you need to create an OAuth application at every identity provider to be able to authenticate with it. For each OAuth application, a key and a "secret" is provided by the identity provider. So we will create a specific class to define all these clients:

**MyClientsFactory.java**

    public class MyClientsFactory implements ClientsFactory {
      @Override
      public Clients build() {
        final FacebookClient facebookClient = new FacebookClient("fbKey", "fbSecret");
        final TwitterClient twitterClient = new TwitterClient("twKey", "twSecret");
        final Google2Client googleClient = new Google2Client("gooKey", "gooSecret");
        return new Clients("http://localhost:8080/callback", facebookClient, twitterClient, googleClient);
        return clients;
      }
    }

In this example, the "http://localhost:8080/callback" url is the callback url inside the application, which will be used by the identity providers to finish the authentication process.

To protect all urls starting with "/facebook" and trigger an authentication with Facebook, we need to define the "RequiresAuthenticationFilter" filter in the "web.xml" file:

**web.xml**

    <filter>
      <filter-name>FacebookFilter</filter-name>
      <filter-class>org.pac4j.j2e.filter.RequiresAuthenticationFilter</filter-class>
      <init-param>
        <param-name>clientsFactory</param-name>
        <param-value>org.leleuj.config.MyClientsFactory</param-value>
      </init-param>
      <init-param>
        <param-name>clientName</param-name>
        <param-value>FacebookClient</param-value>
      </init-param>
    </filter>
    <filter-mapping>
      <filter-name>FacebookFilter</filter-name>
      <url-pattern>/facebook/*</url-pattern>
      <dispatcher>REQUEST</dispatcher>
    </filter-mapping>

In this example, the application will intercept all requests starting with "/facebook" and proceed them in the appropriate filter. This filter will let the user go through it (if the user is already authenticated) or redirect him to a login page.

To make the authentication works (by defining the callback url), we need to add the "CallbackFilter" in the "web.xml" file:

**web.xml**

    <filter>
      <filter-name>CallbackFilter</filter-name>
      <filter-class>org.pac4j.j2e.filter.CallbackFilter</filter-class>
      <init-param>
        <param-name>clientsFactory</param-name>
        <param-value>org.leleuj.config.MyClientsFactory</param-value>
      </init-param>
      <init-param>
        <param-name>defaultUrl</param-name>
        <param-value>/</param-value>
      </init-param>
    </filter>
    <filter-mapping>
      <filter-name>CallbackFilter</filter-name>
      <url-pattern>/callback</url-pattern>
      <dispatcher>REQUEST</dispatcher>
    </filter-mapping>

We must notice that the user can start willingly or not the authentication process. He starts an authentication when he tries to access a protected area, but he can also start it by clicking on a "Login" button. By the way, for a lot of web sites (Gmail, Hotmail, ...), it's often the only possible action.

If we want to start the authentication process (for Facebook for example), we just need to compute the appropriate redirection url (to Facbeook):

**Redirection computation**

    FacebookClient facebookClient = (FacebookClient) clients.findClient("FacebookClient");
    String redirectionUrl = facebookClient.getRedirectAction(context, false, false).getLocation();
