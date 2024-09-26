```
// HomeController.cs
namespace ControllersExample.Controllers
{
[Controller] // Marks the class as a controller
public class HomeController
{
[Route("home")] // Routes for this action
[Route("/")]
public string Index()
{
   return "Hello from Index";
}
[Route("about")]
public string About()
{
   return "Hello from About";
}
[Route("contact-us/{mobile:regex(^\\d{10}$)}")] // Route with constraint
public string Contact()
{
   return "Hello from Contact";
}
}
}
// Program.cs (or Startup.cs)
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers(); // Enables MVC controllers
var app = builder.Build();
app.UseRouting();
app.MapControllers(); // Connects controllers to the routing system
app.Run();

```

* HomeController: This is your controller class.
* Index, About, Contact: These are action methods within the controller, each with a corresponding route.
* [Route] Attributes: Define the routes for each action method.
* [Controller] Attribute: Marks the class as a controller, making it discoverable by the
framework.
* builder.Services.AddControllers();: Registers MVC services and makes controllers available
for dependency injection.
* **app.MapControllers()**;: Connects the routing system to your controllers, enabling them to
handle requests.

## ContentResult

```
// HomeController.cs (modified)
[Route("home")]
[Route("/")]
public ContentResult Index()
{
   return Content("<h1>Welcome</h1> <h2>Hello from Index</h2>", "text/html");
}
```
## JsonResult
```
// HomeController.cs
[Route("person")]
public JsonResult Person()
{
Person person = new Person()
{
Id = Guid.NewGuid(),
FirstName = "James",
LastName = "Smith",
Age = 25
};
return Json(person);
}
```

## FileResults
Types of File Results
1. VirtualFileResult:
* Purpose: Serves a file from the application's web root directory (wwwroot by default) or a virtual path.
* Parameters:
* virtualPath: The path to the file within the web root or the virtual path.
* contentType: The MIME type of the file (e.g., application/pdf).
o Usage:
* return new VirtualFileResult("/sample.pdf", "application/pdf");
* return File("/sample.pdf", "application/pdf"); (Shorthand version)
* Benefits: Provides security by restricting file access to the web root or configured
virtual paths.
2. PhysicalFileResult:
* Purpose: Serves a file from an absolute file path on the server's file system.
* Parameters:
* physicalPath: The absolute path to the file.
* contentType: The MIME type of the file.
* Usage:
* return new PhysicalFileResult(@"c:\aspnetcore\sample.pdf", "application/pdf");
* return PhysicalFile(@"c:\aspnetcore\sample.pdf", "application/pdf");
(Shorthand version)
* Benefits: Allows serving files from locations outside the web root, but requires
careful handling due to potential security risks.
3. FileContentResult:
* Purpose: Serves a file from an in-memory byte array.
* Parameters:
* fileContents: The file contents as a byte array.
* contentType: The MIME type of the file.
* Usage:
* byte[] bytes = System.IO.File.ReadAllBytes(@"c:\aspnetcore\sample.pdf");
* return new FileContentResult(bytes, "application/pdf");
* return File(bytes, "application/pdf"); (Shorthand version)
* Benefits: Useful for dynamically generated files or when you don't want to expose
the file's actual path.

### Key Considerations
* Security: Be extremely cautious when using PhysicalFileResult to prevent unauthorized
access to your server's file system. Validate paths rigorously and avoid exposing sensitive
information.
* Performance: Consider caching file results to improve performance, especially for larger files
or frequently requested content.
* Content Disposition: Use the FileDownloadName property of the file result to suggest a
filename for the browser when the user downloads the file.
Choosing the Right File Result
* VirtualFileResult: When the file resides within your web root and you don't need to expose
its absolute path.
* PhysicalFileResult: When you need to serve a file from an arbitrary location on the server's
file system (use with caution).
* FileContentResult: When you have the file content in memory (e.g., dynamically generated)
or when you don't want to reveal the file's actual path.

## IActionResult
The IActionResult interface is a core concept in ASP.NET Core MVC. It serves as the r**eturn type for action methods in your controllers**, providing flexibility and enabling you to return different types of responses depending on the context of the request.
Essentially, it's a contract that defines a single method:
`Task ExecuteResultAsync(ActionContext context);`
This method is responsible for executing the specific logic associated with the action result,
generating the appropriate HTTP response that's sent back to the client.

```
// HomeController.cs
[Route("book")]
public IActionResult Index(){
// Book id should be applied
if (!Request.Query.ContainsKey("bookid"))
{
   Response.StatusCode = 400; // Setting status code manually
   return Content("Book id is not supplied");
}
// ... other validation checks ...
// If all checks pass
   return File("/sample.pdf", "application/pdf");
}
```
## Status Code Results
In web communication, it's crucial to inform the client about the outcome of their request. Status
codes provide a standardized way to convey this information. ASP.NET Core MVC offers a range of
action results designed specifically to return these status codes along with optional messages.
Common Status Code Results
• OkResult: Indicates a successful request (HTTP 200).
• BadRequestResult: Indicates a client error (HTTP 400). Often used for invalid input.
• NotFoundResult: Indicates that the requested resource was not found (HTTP 404).
• UnauthorizedResult: Indicates that the request requires authentication (HTTP 401).
• ForbiddenResult: Indicates that the user is not authorized to access the resource (HTTP
403).
• StatusCodeResult: Allows you to return any arbitrary HTTP status code.

```
[Route("book")]
public IActionResult Index()
{
// ... (validation checks similar to the previous example) ...
if (bookId <= 0)
{
return BadRequest("Book id can't be less than or equal to zero");
}
// Note the use of NotFound here
if (bookId > 1000)
{
return NotFound("Book id can't be greater than 1000");
}
if (Convert.ToBoolean(Request.Query["isloggedin"]) == false)
{
return StatusCode(401); // Customizable status code
}
return File("/sample.pdf", "application/json");
}
```
## Redirect Results
Redirect results are action results in ASP.NET Core MVC that instruct the client's browser to navigate to a new URL. This is commonly used after actions like form submissions, logins, or other operations where you want to transition the user to a different page.
Types of Redirect Results
1. RedirectResult:

* return Redirect("/home"); (Temporary)
* return RedirectPermanent("/home"); (Permanent)

2. RedirectToActionResult:
* Purpose: Redirects to a specific action method within a controller.
* Parameters:
* actionName: The name of the action method.
* controllerName: The name of the controller (optional, defaults to the
current controller).
* routeValues: An object containing route values to pass to the action
(optional).
* permanent: A boolean indicating whether the redirect is permanent (301) or
temporary (302).
* Usage:
* return RedirectToAction("Index"); (Temporary, same controller)
* return RedirectToAction("Details", "Products", new { id = 123 }); (Temporary,
with route values)
* return RedirectToActionPermanent("About"); (Permanent)

3. LocalRedirectResult:
* Purpose: Redirects to a local URL within the same application.
* return LocalRedirect("/products/details/456"); (Temporary)
* return LocalRedirectPermanent("/about"); (Permanent)
```
// HomeController.cs
[Route("bookstore")]
public IActionResult Index()
// ... validation logic (same as previous example) ...
// Conditional Redirects
if (someConditionIsTrue)
{
return RedirectToAction("Books", "Store", new { id = bookId }); // Temporary, to a different
action
}
else
{
return LocalRedirectPermanent($"store/books/{bookId}"); // Permanent, local redirect
}
// ... other redirect examples ...
}
{
```