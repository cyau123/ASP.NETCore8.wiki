Common Environments
* Development: Your local development environment. It's where you build and test your
application.
* Staging: A pre-production environment that closely mirrors your production setup. You use
it for final testing and validation.
* Production: Your live environment where users interact with your application.
Setting the Environment
ASP.NET Core reads the environment from the ASPNETCORE_ENVIRONMENT environment variable
when your application starts. The value of this variable determines the active environment.
How to Set the Environment
* launchSettings.json: For Visual Studio, you can set the ASPNETCORE_ENVIRONMENT
variable in the launchSettings.json file within your project's Properties folder.
* Environment Variables: Set the ASPNETCORE_ENVIRONMENT variable directly in your
system's environment variables.
* Command Line: When running your application from the command line, you can set the
environment variable using the --environment or -e flag:Bash
dotnet run --environment Staging

Using Environments in Program.cs
1. Retrieving the Environment:
var builder = WebApplication.CreateBuilder(args);
var environment = builder.Environment;
The environment object gives you access to the current environment's name and other properties.
2. Conditional Configuration: You can use conditional logic based on the environment name to
configure different settings or middleware.
````
if (app.Environment.IsDevelopment())
{
app.UseDeveloperExceptionPage(); // Use a detailed error page in development
}
else
{
app.UseExceptionHandler("/Error"); // Use a generic error page in production
}
``
3. Environment-Specific Configuration Files:
* You can create environment-specific configuration files like
appsettings.Development.json, appsettings.Staging.json, and
appsettings.Production.json.
* ASP.NET Core automatically loads the appropriate configuration file based on the
current environment.
* Use these files to store settings that vary between environments, such as database
connection strings or API keys.
* These files override the settings in the appsettings.json.

# IWebHostEnvironment Interface: Accessing Environment Information
The IWebHostEnvironment interface gives you access to information about the hosting environment
of your ASP.NET Core application. It includes properties like:
* EnvironmentName: The name of the current environment (Development, Staging,
Production, or a custom name).
* WebRootPath: The path to the application's web root directory.
* ContentRootPath: The path to the application's content root directory.

```
// HomeController.cs
public class HomeController : Controller
{
private readonly IWebHostEnvironment _webHostEnvironment; // Injected
public HomeController(IWebHostEnvironment webHostEnvironment)
{
_webHostEnvironment = webHostEnvironment;
}
[Route("/")]
public IActionResult Index()
{
ViewBag.CurrentEnviornment = _webHostEnvironment.EnvironmentName;
return View();
}
}
```
# Enabling the Developer Exception Page in Specific Environments
// Program.cs
if (app.Environment.IsDevelopment() || app.Environment.IsStaging() ||
app.Environment.IsEnvironment("Beta"))
{
app.UseDeveloperExceptionPage();
}
