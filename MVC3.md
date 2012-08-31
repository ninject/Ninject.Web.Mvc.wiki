## Introduction
Ninject.Web.Mvc3 provides a base infrastructure for MVC3 applications based on Ninject. 

## Binaries
* Current release: [http://code.google.com/p/ninject2/downloads/list?q=Ninject.Web.MVC3](http://code.google.com/p/ninject2/downloads/list?q=Ninject.Web.MVC3)
* Latest build: [http://teamcity.codebetter.com/viewLog.html?buildTypeId=bt293&buildId=lastSuccessful&tab=artifacts](http://teamcity.codebetter.com/viewLog.html?buildTypeId=bt293&buildId=lastSuccessful&tab=artifacts)

## Sample Application
The source code comes with a sample application that demonstrates most of the features of the MVC3 extension. It can be found [here](https://github.com/ninject/ninject.web.mvc/zipball/master) or download it with a git client.

## Documentation: 
* [[Setting up an MVC3 application]]
* [[Dependency Injection for Controllers]]
* [[Dependency Injection for filters]]
* [[Conditional bindings for filters]]
* [[Filter Configurations]]
* [[Injection of Filter Attributes]]
* [[Injection of Validators]]
* [[Unit of work pattern with NHibernate]]

## MVC 4 Support

Ninject.MVC3 also supports MVC 4 RTM (and RC) also as none of the ASP.NET MVC interfaces have changed significantly

Note that ASP.NET Web Api (which ships with MVC 4 but is actually on a parallel stack actually) interacts with dependency injection containers using a different interface hence requires additional work. This support is not yet in the production `Ninject.MVC3` package at the present time. Here is a [blog post showing one way of achieving integration in MVC 4 RTM](http://www.strathweb.com/2012/05/using-ninject-with-the-latest-asp-net-web-api-source/)