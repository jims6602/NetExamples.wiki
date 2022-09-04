# Routing Files in Automated Teller Machine Project

![Routing File Location](https://github.com/jims6602/ImageForWiki/blob/main/AutomatedTellerMachine/RoutingFileLocation.png)

* Global.asax

System.Web.Routing is used by the MVC framework, but it's also used by ASP.NET Dynamic Data. The MVC framework leverages routing to direct a request to a controller. The Global.asax file is that part of your application, where you will define the route for your application.

* RouteConfig.cs 

You as the developer will define the routes and those routes will map URLs to a specific controller action. An action is just a method on the controller. It can also pick parameters out of that URL and pass them as parameters into the method.

So this route that is defined in the application is the default route. As seen in the above code, when you see a URL arrive in the form of (something)/(something)/(something), then the first piece is the controller name, the second piece is the action name, and the third piece is an ID parameter.

* File :
1. AutomatedTellerMachine\App_Start\RouteConfig.cs  

While **Home** is the name of the controller and **Serial** is the name of the executable method in the HomeController class. The **upper** is the default variable if no parameter is given in Uniform Resource Locator (URL). 

```C#
 routes.MapRoute( 
       name: "Serial number", 
       url: "serial/{letterCase}", 
       defaults: new { controller = "Home", action = "Serial", letterCase="upper" } 
 ); 
```