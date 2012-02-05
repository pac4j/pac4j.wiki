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

### Class OAuthProvider

This interface represents a provider using OAuth protocol. It's the main contract of the project. A provider has to have a name accessible by _getName()_ method and could be initialized throught the _init()_ method. A provider also supports the OAuth authentication process through the _getAuthorizationUrl(UserSession session)_ and _getAccessToken(UserSession session, OAuthCredential credential)_ methods. A provider can extract an **OAuthCredential** from a map of parameters : _extractCredentialFromParameters(Map<String, String[]> parameters)_ method and get a user profile from an OAuth access token : _getUserProfile(Token accessToken)_ method.
