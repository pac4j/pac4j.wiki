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
