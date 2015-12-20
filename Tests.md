`pac4j` is tested by more than 400 tests:

1. Unit and bench tests launched by *mvn test* (or *mvn clean install*): they are standalone tests and always enabled

2. Integration tests fully simulate authentication processes using external providers (Facebook, Twitter, local CAS server...) and based on the [HtmlUnit](http://htmlunit.sourceforge.net/) library. They are disabled by default as they are very fragile (external identity providers often change). They need to be launched manually