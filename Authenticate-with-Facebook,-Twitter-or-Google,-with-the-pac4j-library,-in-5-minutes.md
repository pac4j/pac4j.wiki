Modern web sites authenticate their users through local forms but also through services like Facebook or Gmail. But, having multiples solutions makes life harder for the developers who need to implement all these protocols. Fortunately, there is the pac4j library. It provides a simple interface to authenticate against the most popular providers, just in a few lines of source code. Let's see how we can do it in 5 minutes.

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

The second step is to define, for each identity provider, the right client to perform the authentication. For Facebook, Twitter and Google (OAuth providers), you need to create an OAuth application for every identity provider to be able to authenticate with it. For each OAuth application, a key and a "secret" is provided by the identity provider. So we will create a specific class to define all these clients:

**MyClientsFactory.java**

    public class MyClientsFactory implements ClientsFactory {
      @Override
      public Clients build() {
        final FacebookClient facebookClient = new FacebookClient("fbKey", "fbSecret");
        final TwitterClient twitterClient = new TwitterClient("twKey", "twSecret");
        final Google2Client googleClient = new Google2Client("gooKey", "gooSecret");
        return new Clients("http://localhost:8080/callback", facebookClient, twitterClient, googleClient);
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

In this example, the application will intercept all requests starting with "/facebook" and proceed them in the appropriate filter. This filter will let the user go through it (if the user is already authenticated) or redirect him to the Facebook login page.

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

# Protect your Spring Security application

Spring-Security is certainly one of the most famous libraries to manage the security of a web site. In this part, we will see how to mix pac4j and Spring-Security, because it's a bit specific.

The first step to integrate the Facebook authentication in a Spring-Security application is to add (once again) the required dependencies:
- pac4j-oauth (protocol used by Facebook);
- spring-security-pac4j (because it's a Spring-Security application).

For Maven for example, you would need to add the following dependencies to the pom.xml file:

**pom.xml**

    <dependency>
      <groupId>org.pac4j</groupId>
      <artifactId>spring-security-pac4j</artifactId>
      <version>1.2.2</version>
    </dependency>
    <dependency>
      <groupId>org.pac4j</groupId>
      <artifactId>pac4j-oauth</artifactId>
      <version>1.5.0</version>
    </dependency>

In a Spring-Security application, the clients are defined in the Spring context:

**beans.xml**

    <bean id="facebookClient" class="org.pac4j.oauth.client.FacebookClient">
      <property name="key" value="fbKey" />
      <property name="secret" value="fbSecret" />
    </bean>
    <bean id="twitterClient" class="org.pac4j.oauth.client.TwitterClient">
      <property name="key" value="twKey" />
      <property name="secret" value="twSecret" />
    </bean>
    <bean id="googleClient" class="org.pac4j.oauth.client.Google2Client">
      <property name="key" value="gooKey" />
      <property name="secret" value="gooSecret" />
    </bean>
    <bean id="clients" class="org.pac4j.core.client.Clients">
      <property name="callbackUrl" value="http://localhost:8080/callback" />
      <property name="clients">
        <list>
            <ref bean="facebookClient" />
            <ref bean="twitterClient" />
            <ref bean="googleClient" />
        </list>
      </property>
    </bean>

To protect all the urls starting with "/facebook", a "security:http" section must be defined with the appropriate entry point and filter in the Spring security context:

**beans.xml**

    <security:http entry-point-ref="facebookEntryPoint">
      <security:custom-filter after="CAS_FILTER" ref="clientFilter" />
      <security:intercept-url pattern="/facebook/**"     access="IS_AUTHENTICATED_FULLY" />
    </security:http>
    <bean id="facebookEntryPoint" class="org.pac4j.springframework.security.web.ClientAuthenticationEntryPoint">
      <property name="client" ref="facebookClient" />
    </bean>

To make the authentication process works (by defining the callback url), it's required to define the "ClientAuthenticationFilter" filter and the "ClientAuthenticationProvider" provider in the Spring security context:

**beans.xml**

    <bean id="clientFilter" class="org.pac4j.springframework.security.web.ClientAuthenticationFilter">
      <constructor-arg value="/callback"/>
      <property name="clients" ref="clients" />
      <property name="authenticationManager" ref="authenticationManager" />
    </bean>
    <bean id="clientProvider" class="org.pac4j.springframework.security.authentication.ClientAuthenticationProvider">
      <property name="clients" ref="clients" />
    </bean>

# Protect other applications

You can also protect applications built on Shiro, Play framework or Ratpack like the way we did for J2E and Spring-Security using the dedicated library (buji-pac4j for Shiro, play-pac4j for Play and ratpack-pac4j for Ratpack).

The CAS server also uses the pac4j library through the cas-server-support-pac4j module to delegate authentication.

If you want to use an identity provider which does not exist, you can create it by yourself. Or if you use a Java framework for which no pac4j implementation exists, you can also create it by yourself. All the protocols implemented by pac4j follow the flow:

<a href="http://www.pac4j.org/img/cinematique.png" target="_blank"><img src="http://www.pac4j.org/img/cinematique.png" /></a>

When a user accesses a protected application, 1) he is redirected to the identity provider for authentication, 2) after a successful authentication, he is redirected back to the application with specific information and 3) the application uses these information to validate the authentication and retrieve the user profile.

This flow is represented by the "Client" interface which must be implemented by all clients:

**Client.java**

    public interface Client<C extends Credentials, U extends UserProfile > {

      void redirect(WebContext context, boolean protectedTarget, boolean ajaxRequest) throws RequiresHttpAction;

      C getCredentials(WebContext context) throws RequiresHttpAction;

      U getUserProfile(C credentials, WebContext context);
    }

Therefore, all clients like Facebook, Twitter, Google, ... (defined by the FacebookClient, TwitterClient, Google2Client, ... classes) implement this interface. In fact, there is a complete hierarchy of classes under the root implementation "org.pac4j.core.client.BaseClient":

<img src="http://www.pac4j.org/img/hierarchie_clients.png" />

To start the authentication process with Facebook for example, the "redirect" method of the FacebookClient client must be called to redirect the user to the identity provider for authentication. After a successful authentication, the user is redirected back to the callback url of the application on which the "getCredentials" must be called to retrieve some specific information ("credentials") returned by the identity provider. There are different types of "credentials" depending on the protocols:

<img src="http://www.pac4j.org/img/hierarchie_credentials.png" />

With these "credentials", the application finally retrieves the profile of the authenticated user by calling the "getUserProfile" method. Here again, we have a complete hierarchy of profiles:

<img src="http://www.pac4j.org/img/hierarchie_profils.png" />

All user profiles inherit from the same "org.pac4j.core.profil.CommonProfile" class, which gathers all the common methods: getEmail, getFirstName, getLastName...

A user profile is defined by an identifier, a list of attributes, roles, permissions and a "remember-me" status. These attributes are retrieved from the identity provider and may be defined with accuracy by implementing the "org.pac4j.core.profile.AttributesDefinition" interface which gives the conversions to perform for each of the retrieved attribute. For example, here is the Facebook attributes definition:

**For Facebook**

    public class FacebookAttributesDefinition extends OAuthAttributesDefinition {
      
      public static final String NAME = "name";
      public static final String FIRST_NAME = "first_name";
      public static final String MIDDLE_NAME = "middle_name";
      public static final String LAST_NAME = "last_name";
      public static final String GENDER = "gender";
      public static final String LOCALE = "locale";
      public static final String LANGUAGES = "languages";
      
      ...
      
      public FacebookAttributesDefinition() {
        final String[] names = new String[] { 
          NAME, FIRST_NAME, MIDDLE_NAME, LAST_NAME, LINK, USERNAME, THIRD_PARTY_ID, 
          BIO, EMAIL, POLITICAL, QUOTES, RELIGION, WEBSITE };
        
        for (final String name : names) {
          addAttribute(name, Converters.stringConverter);
        }
        addAttribute(TIMEZONE, Converters.integerConverter);
        addAttribute(VERIFIED, Converters.booleanConverter);
        addAttribute(GENDER, Converters.genderConverter);
        addAttribute(LOCALE, Converters.localeConverter);
        addAttribute(UPDATED_TIME, Converters.dateConverter);
        addAttribute(BIRTHDAY, FacebookConverters.birthdayConverter);
        addAttribute(RELATIONSHIP_STATUS, FacebookConverters.relationshipStatusConverter);
        addAttribute(LANGUAGES, FacebookConverters.listObjectConverter);
        
        ...

Thus, for any new identity provider, you need to create your "MyProviderClient", handling the "MyProviderCredentials" specific information and returning the "MyProviderProfile" user profile...

If you have all the required identity providers, but that your framework does not have any pac4j implementation available, you can still create your "myframework-pac4j" library.

This library will be built on the last version of the "pac4j-core" module, which is the core (independent from protocols) of pac4j. For Maven, you would have the following dependencies in your pom.xml file:

**pom.xml**

    <dependency>
      <groupId>org.pac4j</groupId>
      <artifactId>pac4j-core</artifactId>
      <version>1.5.0</version>
    </dependency>

You will need to use the "org.pac4j.core.client.Clients" class (notice the "s" at the end of the name) which allows to gather several clients on the same callback url (otherwise we would need several callback urls: /callbackFacebook, /callbackTwitter, /callbackGoogle,.. which would make things more complicated).

The pac4j library interacts with the HTTP requests/responses through the "org.pac4j.core.context.WebContext" interface, which represents the current web context. The J2E implementation is provided by the "org.pac4j.core.context.J2EContext" class, but you may need to create your own implementation, like for example:
- the "io.buji.pac4j.ShiroWebContext" context dedicated to Shiro;
- the "org.pac4j.play.java.JavaWebContext" specific to the Play framework using the Java language.

So, by using the "Clients" class, the appropriate web context and the "redirect" method of the chosen client, you can secure an url and redirect the user to the identity provider for authentication.

Protecting an url depends on the capabilities of the current framework. For J2E, the "RequiresAuthenticationFilter" filter does the job:

    protected void internalFilter(final HttpServletRequest request, final HttpServletResponse response, final HttpSession session, final FilterChain chain) throws IOException, ServletException {

      final CommonProfile profile = UserUtils.getProfile(request);
      logger.debug("profile : {}", profile);

      // profile not null, already authenticated -> access
      if (profile != null) {
        chain.doFilter(request, response);

      } else {
        // no authentication tried -> redirect to provider
        // keep the current url
        String requestedUrl = request.getRequestURL().toString();
        String queryString = request.getQueryString();
        if (CommonHelper.isNotBlank(queryString)) {
          requestedUrl += "?" + queryString;
        }
        logger.debug("requestedUrl : {}", requestedUrl);
        session.setAttribute(ORIGINAL_REQUESTED_URL, requestedUrl);

        // compute and perform the redirection
        final WebContext context = new J2EContext(request, response);
        Client<Credentials, CommonProfile> client = ClientsConfiguration.getClients().findClient(this.clientName);

        try {
          client.redirect(context, true, false);
        } catch (RequiresHttpAction e) {
          logger.debug("extra HTTP action required : {}", e.getCode());
        }
      }
    }

For Spring Security, the "ClientAuthenticationEntryPoint" entry point (called when an authentication is required) is in charge of this:

    public final class ClientAuthenticationEntryPoint implements AuthenticationEntryPoint, InitializingBean {

      private Client<Credentials, UserProfile> client;

      public void commence(final HttpServletRequest request, final HttpServletResponse response, final AuthenticationException authException) throws IOException, ServletException {
        logger.debug("client : {}", this.client);
        final WebContext context = new J2EContext(request, response);

        try {
          this.client.redirect(context, true, false);
        } catch (final RequiresHttpAction e) {
          logger.debug("extra HTTP action required : {}", e.getCode());
        }
      }

After a successful authentication, the user is redirected to the callback url of the application where the appropriate pac4j implementation must retrieve the "credentials" and the user profile by using the "Clients" and the "getCredentials" and "getUserProfile" methods.

For J2E, it's the "CallbackFilter" filter which performs these actions and initializes the security context (with the user profile):

    public class CallbackFilter extends ClientsConfigFilter {
    
      protected void internalFilter(final HttpServletRequest request, final HttpServletResponse response, 
                        final HttpSession session, final FilterChain chain) throws IOException,    ServletException {
        
        final WebContext context = new J2EContext(request, response);
        final Client client = ClientsConfiguration.getClients().findClient(context);
        logger.debug("client : {}", client);
        
        final Credentials credentials;
        try {
          credentials = client.getCredentials(context);
        } catch (final RequiresHttpAction e) {
          logger.debug("extra HTTP action required : {}", e.getCode());
          return;
        }
        logger.debug("credentials : {}", credentials);
        
        // get user profile
        final CommonProfile profile = (CommonProfile) client.getUserProfile(credentials,     context);
        logger.debug("profile : {}", profile);
        
        if (profile != null) {
          // only save profile when it's not null
          UserUtils.setProfile(session, profile);
        }
        
        final String requestedUrl = (String) session.getAttribute(RequiresAuthenticationFilter.ORIGINAL_REQUESTED_URL);
        logger.debug("requestedUrl : {}", requestedUrl);
        if (CommonHelper.isNotBlank(requestedUrl)) {
          response.sendRedirect(requestedUrl);
        } else {
          response.sendRedirect(this.defaultUrl);
        }
      }
    }

For Spring Security, the retrieval of the "credentials" and the "user profile" is done in two steps through the appropriate filter and provider.

To create your own pac4j implementation for your framework, you must therefore provide the required mechanisms to protect urls and finish the authentication process.

# Conclusion

It's always pretty complicated to secure an application with the latest "modern" protocols (OAuth, OpenID, ...), and it's even harder with many protocols involved. And the various identity providers like Google, LinkedIn, Yahoo (and many more) does not make this integration easy enough, despite their efforts.

Get your life easier and use pac4j to handle all your authentications for all your platforms.

So? Did we did integrate with OAuth, OpenID... in less than 5 minutes? With all the required identifiers and urls, I think it's completely feasible. But now it's time to do it yourself.

In all cases, the pac4j team is very reactive and will be happy to answer any question. Don't hesitate to browse the site and open a ticket.


Translated from: http://thierry-leriche-dessirier.developpez.com/tutoriels/java/pac4j-5-min/
