The Microsoft SQL Server statements used to make the table.

```sql
USE [SummerTimeBank]
GO

/****** Object:  Table [dbo].[comments]    Script Date: 12/30/2017 2:40:45 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[comments](
	[message] [nvarchar](50) NOT NULL
) ON [PRIMARY]

GO
```
* Files
1. AutomatedTellerMachine/Views/Home/Contact.cshtml
```html
<h3>@ViewBag.CustomerMessage</h3>
<form method="post">
    <div class="container">

        <div class="align-top">
            <textarea name="customerMessage"></textarea>
        </div>

        <div class="align-bottom">
            <input type="submit" value="Send" />
        </div>   
        
    </div>
</form>
```
2. AutomatedTellerMachine/Controllers/HomeController.cs
```c#
[HttpPost]
 public ActionResult Contact(string customerMessage)
 {

     SqlCommand cmd = new SqlCommand();

     ViewBag.CustomerMessage = "Thanks, we got your message !";

    string connectionString =
    "Data Source=DESKTOP-CV57V7N\\SQLEXPRESS;Initial Catalog=SummerTimeBank;"
     +"Integrated Security=True";

     cmd.CommandText = "INSERT INTO  dbo.comments (message) VALUES ('"
     + customerMessage + "')";

     using (SqlConnection conn =
     new SqlConnection(connectionString))
     {
                conn.Open();
                cmd.Connection = conn;

                try
                {
                    
                    cmd.ExecuteNonQuery();
                    conn.Close();

                }
                catch (Exception ex)
                {
                    Console.WriteLine(ex.Message);
                }
         }
        
        return View();
}
```
