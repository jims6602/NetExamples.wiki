Filters in ASP.NET MVC are a way to apply cross-cutting logic at the controller level. Some examples of cross-cutting logic is Security and Logging. Security is a cross cutting concern because, once enabled, we need to apply it for all incoming requests in the web Application. 

# Action Filters  

An action filter is an attribute that you can apply to a controller action or an entire controller that modifies the way in which the action is executed. The ASP.NET MVC framework includes several action filters −

* OutputCache − Caches the output of a controller action for a specified amount of time.

* HandleError − Handles errors raised when a controller action is executed.

* Authorize − Enables you to restrict access to a particular user or role.

# Types of Filters  

The ASP.NET MVC framework supports four different types of filters −

* Authorization Filters − Implements the IAuthorizationFilter attribute.

* Action Filters − Implements the IActionFilter attribute.

* Result Filters − Implements the IResultFilter attribute.

* Exception Filters − Implements the IExceptionFilter attribute.