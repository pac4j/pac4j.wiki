Adding or extending a provider is not as easy as using ScribeUP so if you don't feel comfortable with it, **don't hesitate to ask me** (email: leleuj@gmail.com). If I have time and for a reusable need, I will be happy to extend or add the provider !

If you want to do it on your own, follow the guide...

***
To add a new OAuth provider to ScribeUP, you have to follow the steps :
- check if there is an Api in Scribe to work with your provider
- create an attributes definition with the right converters
- create a profile based on the previous attributes definition and with the appropriate getters
- create a provider to return this profile.