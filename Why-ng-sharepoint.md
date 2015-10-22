##Introduction

In version 2010 of SharePoint, Microsoft incorporated a new client object model (CSOM). With version 2013, a new REST interface was added. It provides a complete API to access data and perform almost all the operations available on the server data objects.

With all of these improvements, [Microsoft has been recommending the use of client side technologies](https://msdn.microsoft.com/en-us/library/fp179930.aspx) (Javascript) to develop platform applications. This strategy points to avoid deployment of server solutions that can damage performance or even cause undesired server resets.

This development model is widely spread and adopted by the community for develop of web and mobile applications. Thanks to that, there are an extensive list of open source libraries and frameworks that can be used to develop our applications.

##Why ng-SharePoint
ng-SharePoint is developed with AngularJS and his ultimate goal is to simplify and make it easier to develop client-side applications over SharePoint platform.

This library pretends:

 - Use modern development techniques based on standard patterns (MVC).
 - Leverage the power and capabilities of one of the most popular frameworks that currently exists (AngularJS).
	 - Two-way data bindings
	 - Dependency injection
	 - Reusable components using directives
	 - Routing
	 - Third-Party Modules
 - Use REST api of SharePoint to allow to create platform independent solutions (Phonegap)
 - Simplify the development process, avoiding compilations, deployments of solutions, hight privileges over the server, IIS resets, ... 
 - Facilitate future SharePoint migrations. Our applications simply must be copied to the new environments and with minimal adaptations will continue running properly.
 - Allow to create modern UI's and good user experiences that improve standard SharePoint UX/UI.

Gif animated with a UI sample

##Architecture
Mainly, ng-SharePoint consists of a set of services that facilitate our access to the [SharePoint REST api](https://msdn.microsoft.com/en-us/library/office/jj860569.aspx), and a set of directives that allow us to create advanced forms to display and edit SharePoint list items.

###Services and Factories
A set of services that provides high-level functionality for access to SharePoint. There is a service for each of the main objects of SharePoint’s architecture (SPWeb, SPList, SPListItem, SPUser, …).

When specific instances of any of these proxy objects are created, they will be configured automatically to point to the specific REST API url for the object that represents. For example, if you instantiate an SPWeb object with a specific url:

    var web = new SPWeb(‘/foo-website’);

Internally the service is configured with a pointer to the corresponding REST API. In this case: http://foo-website/_api/web.

Next, when you call methods of this object, internally the object uses this API to make calls to the server and perform actions over the server element.

Continuing with previous example:

    var web = new SPWeb('/foo-website');
	web.getRootFolder().then(function(folder) {
		// ...
	});

The method `getRootFolder` causes a call to the server API to the url:

    http://foo-website/_api/web/rootfolder

and returns a object of type [`SPFolder`](http://kaldeera.github.io/ng-SharePoint/docs/#/api/ngSharePoint.SPFolder) initialized with the API url:

    http://foo-website/_api/web/GetFolderByServerRelativeUrl('/')

Each of these objects have a property called `apiUrl` that contains the url where the object will make the calls.

###Directives
One of the main features that AngularJS provides, is [data-binding](https://docs.angularjs.org/guide/databinding). Data-binding in Angular apps is the automatic synchronization of data between the model and view components. The way that Angular implements data-binding lets you treat the model as the single-source-of-truth in your application. The view is a projection of the model at all times. When the model changes, the view reflects the change, and vice versa.

Following this principle, ng-SharePoint includes a set of directives focused to create list item forms (new, edit and display). The framework includes high level directives to render each field of a list based on its definition. That allows to create new free form layouts in an easy way.

There are a lot of free and powerful [community components](http://ngmodules.org/) that you can use in combination with any [fresh responsive theme](https://www.google.es/?gws_rd=ssl#q=bootstrap%20responsive%20themes) to make new amazing user interfaces.

It is possible to create single page applications (using angular routing) to improve navigation and user experiences that really they adapt to new device capabilities (mobile, tablet and desktop).
