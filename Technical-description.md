## Package org.scribe.builder.api
### Class GitHubApi
This class represents the OAuth API implementation for GitHub. It should be implemented natively in Scribe in further release.

## Package org.scribe.up.credential
### Class OAuthCredential
This class represents an OAuth credential : a token and a verifier.

## Package org.scribe.up.profile
### Class UserProfile
This class is the user profile retrieved from an OAuth provider after authentication : it's an identifier (string) and attributes (objects).
### Class UserProfileHelper
This class is an helper with some basic methods to parse profile response or build the user profile.

## Package org.scribe.up.provider
### Interface OAuthProvider
This interface represents a provider using OAuth protocol. It's the main contract of the project. A provider has to have a name accessible by the _getName()_ method and could be initialized throught the _init()_ method. A provider supports off course the OAuth authentication process through the _getAuthorizationUrl(UserSession session)_ and _getAccessToken(UserSession session, OAuthCredential credential)_ methods, **UserSession** is the session of the current user. A provider can extract an **OAuthCredential** from a map of parameters : _extractCredentialFromParameters(Map<String, String[]> parameters)_ method and get a user profile from an OAuth access token : _getUserProfile(Token accessToken)_ method.
### Class BaseOAuthProvider
This class is a default implementation of an OAuth protocol provider based on the Scribe library. It should work for all OAuth providers. In subclasses, some methods are to be implemented / customized for specific needs depending on the provider.
### Class BaseOAuth10Provider
This class is the common implementation for provider supporting OAuth protocol v1.0.
### Class BaseOAuth20Provider
This class is the common implementation for provider supporting OAuth protocol v2.0.

## Package org.scribe.up.provider.impl
### Class FacebookProvider
This class is the Facebook provider to authenticate user in Facebook. It extends the **BaseOAuth20Provider** class.
### Class GitHubProvider
This class is the GitHub provider to authenticate user in GitHub. It extends the **BaseOAuth20Provider** class.
### Class GoogleProvider
This class is the Google provider to authenticate user in Google. It extends the **BaseOAuth10Provider** class.
### Class LinkedInProvider
This class is the LinkedIn provider to authenticate user in LinkedIn. It extends the **BaseOAuth10Provider** class.
### Class TwitterProvider
This class is the Twitter provider to authenticate user in Twitter. It extends the **BaseOAuth10Provider** class.
### Class YahooProvider
This class is the Yahoo provider to authenticate user in Yahoo. It extends the **BaseOAuth10Provider** class.

## Package org.scribe.up.session
### Interface UserSession
This interface is the contract the session of a user has to follow : store and retrieve attributes. It's something like the HTTP session.
