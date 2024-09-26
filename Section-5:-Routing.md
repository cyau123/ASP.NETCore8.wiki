# UseRouting vs. UseEndpoints

## UseRouting
* It's responsible for route matching - finding the right endpoint for a given request.
* It adds route data to the HttpContext, which subsequent middleware can use to make decisions.
* It must come before UseEndpoints.

## UseEndpoints
* It's responsible for endpoint execution - invoking the code (the delegate) associated with the matched endpoint.
* It also lets you configure the endpoints (e.g., define policies, filters) using lambda expressions.

## Map* Methods: Creating Endpoints
ASP.NET Core provides a family of Map* extension methods on the IEndpointRouteBuilder interface
that simplify endpoint creation:
• MapGet: Creates an endpoint that only handles GET requests.
• MapPost: Creates an endpoint that only handles POST requests.
• MapPut, MapDelete: Create endpoints for PUT and DELETE requests, respectively.
• MapMethods: Creates an endpoint that handles multiple HTTP methods.
• MapControllerRoute, MapAreaControllerRoute: Used for configuring MVC/Razor Pages
controllers.
• MapFallbackToFile: Used to specify a default file to serve when no other endpoint matches.

```
//enable routing
app.UseRouting();
//creating endpoints
app.UseEndpoints(endpoints =>
{
//add your endpoints here
endpoints.MapGet("map1", async (context) => {
   await context.Response.WriteAsync("In Map 1");
});
endpoints.MapPost("map2", async (context) => {
   await context.Response.WriteAsync("In Map 2");
});
});
app.Run(async context => {
   await context.Response.WriteAsync($"Request received at {context.Request.Path}");
});
```

1. app.UseRouting();: This line activates routing middleware. It sets up the machinery to
**analyze incoming requests** and match them against your defined endpoints.
2. app.UseEndpoints(endpoints => { ... });: This lambda expression configures the endpoints of
your application:
o endpoints.MapGet("map1", ...);: **Registers a GET endpoint** that responds to the path
"/map1" with the text "In Map 1".
o endpoints.MapPost("map2", ...);: Registers a POST endpoint for the path "/map2",
responding with "In Map 2".
3. app.Run(async context => { ... });: This is a f**allback terminal middleware**. If no other
endpoint matches the request (e.g., if you visit "/map3"), it will execute this code, writing
the requested path to the response.

## GetEndpoint()
In ASP.NET Core, the GetEndpoint() method is a powerful tool for retrieving information about the specific endpoint that was selected to handle an incoming HTTP request. This method is an
extension method available on the HttpContext object.
* Purpose: It allows you to access details about the matched endpoint, such as its display name, route pattern, metadata, and more.
* When to Use It: You typically use GetEndpoint() within middleware components to make
decisions based on the selected endpoint or to extract information that's relevant to your
custom logic.
* Middleware Placement: The GetEndpoint() method will return a valid Endpoint object only
after the UseRouting middleware has executed and successfully matched the request to an
endpoint.

```
// Middleware 1: Before Routing
app.Use(async (context, next) =>
{
Microsoft.AspNetCore.Http.Endpoint? endPoint = context.GetEndpoint();
if (endPoint != null)
{
   await context.Response.WriteAsync($"Endpoint: {endPoint.DisplayName}\n");
}
await next(context);
});
// Enable Routing Middleware
app.UseRouting();
// Middleware 2: After Routing
app.Use(async (context, next) =>
{
   Microsoft.AspNetCore.Http.Endpoint? endPoint = context.GetEndpoint();
   if (endPoint != null)
   {
      await context.Response.WriteAsync($"Endpoint: {endPoint.DisplayName}\n");
   }
await next(context);
});
```

1. Middleware 1 (Before Routing):
* Here, GetEndpoint() will return null because routing hasn't happened yet. The
request hasn't been matched to any specific endpoint.
2. app.UseRouting();
* This enables the routing middleware, which is responsible for m**atching the request**
**to an endpoint.**
3. Middleware 2 (After Routing):
* Now, GetEndpoint() will return the matched endpoint object (if a match was found).
You can access its DisplayName (or other properties) to get information about the
selected endpoint.

##
Route Parameters
Route parameters are placeholders within your URL patterns that capture values from incoming
requests. These values can then be used within your endpoint handlers to customize the response or
perform specific actions.
Types of Route Parameters
1. Required Parameters:
o Syntax: Enclosed in curly braces {}.
o Behavior: Must be provided in the URL for the route to match. If not present, the
request won't match this endpoint.
o Example: /products/{id} (The id parameter is required).

```
app.UseEndpoints(endpoints =>
{
// Required Parameters
endpoints.Map("files/{filename}.{extension}", async context =>
{
string? fileName = Convert.ToString(context.Request.RouteValues["filename"]);
string? extension = Convert.ToString(context.Request.RouteValues["extension"]);
await context.Response.WriteAsync($"In files - {fileName} - {extension}");
});
```
2. Optional Parameters:
o Syntax: Enclosed in curly braces {} and followed by a question mark ?.
o Behavior: Can be omitted from the URL. If not present, the parameter's value will be
null.
o Example: /products/details/{id?} (The id parameter is optional).
3. Parameters with Default Values:
o Syntax: Enclosed in curly braces {}, followed by an equals sign =, and then the
default value.
o Behavior: If not provided in the URL, the parameter will take the specified default
value.
o Example: /employee/profile/{EmployeeName=harsha} (The EmployeeName
parameter defaults to "harsha").

## Route Constraints
Route constraints are an essential tool in ASP.NET Core routing that allows you to add extra
validation to your route parameters. They define rules that restrict the values a parameter can
accept, helping you filter out invalid requests before they reach your endpoint handlers.

### Common Route Constraints
ASP.NET Core provides a variety of built-in route constraints:
• int: Requires the parameter value to be an integer.
• bool: Requires the parameter value to be a boolean (true or false).
• datetime: Requires the parameter value to be a valid date and time string.
• decimal, double, float, long: Require the parameter value to be of the specified numeric
type.
• guid: Requires the parameter value to be a valid GUID (Globally Unique Identifier).
• alpha: Requires the parameter value to consist only of alphabetic characters (a-z, A-Z).
• regex: Requires the parameter value to match a regular expression pattern.
• length: Requires the parameter value to have a specific length or within a specified range.
• min, max, range: Require the parameter value to be greater than or equal to the minimum
(min), less than or equal to the maximum (max), or within a specific range (range).

```
// Alphabetic and Length Constraint
endpoints.Map("employee/profile/{EmployeeName:length(4,7):alpha=harsha}", async context =>
{
// ...
});
// Integer, Range, and Optional Constraint
endpoints.Map("products/details/{id:int:range(1,1000)?}", async context => {
// ...
});
```

## Endpoint Selection Algorithm
1. Precedence:
o Explicit Matches: Endpoints defined with more specific patterns (e.g.,
/products/{id}) take precedence over those with broader patterns (e.g., /products).
o Order of Registration: If multiple endpoints with equally specific patterns could
match, the endpoint that was registered first wins.
2. HTTP Method:
o Exact Match: If the request method (GET, POST, etc.) exactly matches the method
specified for an endpoint, that endpoint is preferred.
3. Route Constraints:
o More Specific Constraints: Endpoints with more restrictive route constraints (e.g.,
id:int:range(1,100) vs. id:int) are favored.
4. Catch-All (Fallback):
o If no other endpoint matches, and you have a catch-all endpoint (defined using
MapFallback), it will be selected.

## Static Files in ASP.NET Core
Static files are the assets that make up the visual presentation and functionality of your web
application:
• HTML Files: The structure of your web pages.
• CSS Stylesheets: The styling and appearance of your content.
• JavaScript Files: The interactive elements and logic of your application.
• Images: Visual elements that enhance the user experience.

### WebRoot: The Default Location
The WebRoot property in ASP.NET Core specifies the default directory from which static files are served. By default, this directory is named "wwwroot" and is located at the root of your project. However, you can customize this location if needed.

### UseStaticFiles() Middleware: Enabling Static File Serving
• Basic Usage: Calling **app.UseStaticFiles();** with no arguments will serve static files from the default WebRoot directory.
• Customization: You can customize the behavior of UseStaticFiles() by passing a
StaticFileOptions object:
o FileProvider: Specify a different file provider (e.g., PhysicalFileProvider) to serve files
from a custom location.
o RequestPath: Configure the base URL path for your static files (e.g., /static).
o ContentTypeProvider: Customize how content types are determined for different file
extensions.
o OnPrepareResponse: Perform additional actions on the response before it's sent to
the client.

```
using Microsoft.Extensions.FileProviders;
// ...
var builder = WebApplication.CreateBuilder(new WebApplicationOptions()
{
   WebRootPath = "myroot"
});
var app = builder.Build();
// Serve from the specified WebRoot ("myroot" in this case)
app.UseStaticFiles();// Serve from a custom directory ("mywebroot") located within the project's ContentRootPath
app.UseStaticFiles(new StaticFileOptions()
{
   FileProvider = new PhysicalFileProvider(
   Path.Combine(builder.Environment.ContentRootPath, "mywebroot")
)
});
// ... (rest of your middleware and endpoints) ...
```