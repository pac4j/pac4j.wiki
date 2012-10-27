Adding or extending a provider is not as easy as using scribe-up so if you don't feel comfortable with it, **don't hesitate to ask me** (leleuj@gmail.com). If you want to do it on your own, follow the guide...

***
## Add a new OAuth provider

To do this in scribe-up, you have to follow the steps :
* check if there is an api in Scribe to work with your provider
* create an attributes definition with the right converters
* create a profile based on the previous attributes definition and with the appropriate getters
* create a provider to return this profile.

The OAuth provider must have the regular OAuth urls : the _request token url_ (for OAuth version 1.0), the _authorize url_ and the _access token url_. In addition, the OAuth provider must have _a specific url to retrieve the profile of the authenticated user_.


### Check if there is an api in Scribe to work with your provider

In the [scribe-java](https://github.com/fernandezpablo85/scribe-java) project, in the **org.scribe.builder.api** package, there are all the available OAuth apis supported by Scribe. If you find your provider, you have nothing to do at this step.<br />
If you don't find it, you will have to create a specific api which inherits from **org.scribe.builder.api.DefaultApi10** (OAuth version 1.0) or **org.scribe.builder.api.DefaultApi20** (OAuth version 2.0) : it's not very complicated but the easy way to do that is to copy/paste an already existing api (in the same OAuth version) and adapt it according to the specific urls (request token, authorization and access token urls) of the targeted provider. You may encounter some troubles with OAuth version 2.0 provider as the Scribe library needs and will be refactored for this version.<br />
There are some specific OAuth api in scribe-up (not exiting in Scribe), for example : the **org.scribe.up.addon_to_scribe.GitHubApi** class.<br />


### Create an attributes definition with the right converters

The user profile retrieved at the specific url of the OAuth provider has several attributes. You have to create an attributes definition of the attributes you want to retrieve and expose. An attributes definition is defined in the **org.scribe.up.profile.<i>providerName</i>** package and is a class which inherits from **org.scribe.up.profile.OAuthAttributesDefinition** and whose constructor calls the addAttribute method to define an attribute and its associated converter. All the attributes names are defined as constants in this class. You must add this new attributes definition class to the global **org.scribe.up.profile.AttributesDefinitions**.<br />
The common converters are available in the **org.scribe.up.profile.converter.Converters** class. But you can add new necessary converters specific to the provider in a specific "static" class : **org.scribe.up.profile.<i>providerName.ProviderName</i>Converters** (like **org.scribe.up.profile.facebook.FacebookConverters**, **org.scribe.up.profile.twitter.TwitterConverters**...)<br />
You may need also to add new specific objects for the OAuth provider in the **org.scribe.up.profile<i>providerName</i>** package (like **org.scribe.up.profile.facebook.FacebookObject**, **org.scribe.up.profile.yahoo.YahooAddress**...)<br />


### Create a profile based on the previous attributes definition and with the appropriate getters

For the user profile, you must create a **org.scribe.up.<i>providerName.ProfiderName</i>Profile** class which inherits from the **org.scribe.up.profile.OAuthUserProfile** and implements the **org.scribe.up.profile.CommonProfile**.<br />
You have to add the three constructors from the parent, override the getAttributesDefinition method to return the previous attributes definition : **AttributesDefinitions.<i>providerName</i>Definition**.<br />
You must also have the appropriate getters to retrieve the attributes of the user profile (use the constants defined in the attributes definition for the names of the attributes).<br />

### Create a provider to return this profile

You have to create a specific provider in the **org.scribe.up.provider.impl** package. This specific provider inherits from **org.scribe.up.provider.BaseOAuth10Provider** (OAuth version 1.0) or **org.scribe.up.provider.BaseOAuth20Provider** (OAuth version 2.0).<br />
The getProfileUrl method is overriden by the url of the OAuth provider to retrieve the user profile.<br />
The init method must initialize the service (**org.scribe.oauth.OAuthService**) parameter for OAuth communication.
The extractUserProfile method is dedicated to parse the retrieved response from the OAuth provider and transformed it into a specific user profile (like in **org.scribe.up.provider.impl.TwitterProvider**, **org.scribe.up.provider.impl.GoogleProvider**...)<br />

***
## Extend an existing provider

It's generally less work than adding a new one : it's all about extending the specific attributes definition and enhancing the retrieval and creation of the specific user profile in the specific provider (look at the previous steps).