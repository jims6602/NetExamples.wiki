In C Sharp Selectors or Java Annotation the concept of get the compiler additional information about certain segment of code. In C Sharp of example of Selectors in Action Selectors. Action selector is the attribute that can be applied to the action methods. It helps routing engine to select the correct action method to handle a particular request. MVC 5 includes the following action selector attributes:

1. ActionName 
2. NonAction 
3. ActionVerbs 

## ActionName  
ActionName attribute allows us to specify a different action name than the method name. Consider the following example. 

```c#
public class StudentController : Controller
{
    public StudentController()
    {
    }
       
    [ActionName("find")]
    public ActionResult GetById(int id)
    {
        // get student from the database 
        return View();
    }
}
```

In the above example, we have applied ActioName("find") attribute to GetById action method. So now, action name is "find" instead of "GetById". This action method will be invoked on http://localhost/student/find/1 request instead of http://localhost/student/getbyid/1 request. 

# Example of C Sharp Selectors in Automated Teller Machine Project
Action selectors are attributes that can be applied to action methods and are used to influence which action method gets invoked in response to a request. 

* File: 
1.  AutomatedTellerMachine/Controllers/HomeController.cs 
```c#
        [HttpGet]
        public ActionResult Contact()
        {
            ViewBag.CustomerMessage = "Having trouble? Send us a message.";

            return View();
        }
        [HttpPost]
        public ActionResult Contact(string message)
        {
            ViewBag.CustomerMessage = "Thanks, we got your message !";
        
          return View();
        }
```

2.  AutomatedTellerMachine/Views/Home/Contact.cshtml 
```html
<h3>@ViewBag.CustomerMessage</h3>
<form method="post">
    <div class="container">

        <div class="align-top">
            <textarea name="message"></textarea>
        </div>

        <div class="align-bottom">
            <input type="submit" value="Send" />
        </div>   
        
    </div>
</form>
```
