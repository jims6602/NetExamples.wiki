# Types of Action  

Actions basically return different types of action results. The ActionResult class is the base for all action results. Following is the list of different kind of action results and its behavior.

1. ContentResult - Returns a string
2. FileContentResult - Returns file content
3. FilePathResult - Returns file content
4. FileStreamResult - Returns file content
5. EmptyResult -Returns nothing
6. JavaScriptResul - Returns script for execution
7. JsonResult -Returns JSON formatted data
8. RedirectToResult - Redirects to the specified URL
9. HttpUnauthorizedResult - Returns 403 HTTP Status code
10. RedirectToRouteResult - Redirects to different action/different controller action
11. ViewResult - Received as a response for view engine
12. PartialViewResult - Received as a response for view engine

# Example of ContentResult in Automated Teller Machine Project  

* Description: We are going send the string **STB 18.01.30.05** down from the controller to the view.  The below screenshot is common footer on all the pages.

![Footer](https://github.com/jims6602/ImageForWiki/blob/main/AutomatedTellerMachine/STBFooter.png)


* Files: 

1. AutomatedTellerMachine\Controllers\HomeController.cs  

The **return Content(serial.ToLower());** is example of ContentResult.

```c#
public ActionResult Serial(string letterCase)
{
       var serial = "STB 18.01.30.05";

        if( letterCase == "lower")
        {
            return Content(serial.ToLower());
        }

        return Content(serial);
}
```
2. AutomatedTellerMachine\Views\Shared\_Layout.cshtml

Using the  Razor  **Html.Action** method we parameters are **Serial** for the method we are going to call in the HomeController. The second parameter is **Home** for HomeController. We can added a third parameter called **letterCase** which is variable being passed to the Serial method in its parameter list. In this example, we do not have the third parameter.

```html
<div class="container body-content">
 @RenderBody()
  <hr />
   <footer>
      <p>&copy; @DateTime.Now.Year - Summer Time Bank - @Html.Action("Serial", "Home")</p>
    </footer>
</div>
```


