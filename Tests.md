`pac4j` is tested by more than 400 tests:

1. Unit and bench tests launched by *mvn test*: they are standalone tests

2. Integration tests launched by *mvn verify*: they fully simulate authentication processes using external providers (Facebook, Twitter, local CAS server...) and based on the [HtmlUnit](http://htmlunit.sourceforge.net/) library)
