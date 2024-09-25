# Middleware
At its core, middleware in ASP.NET Core is a series of components that form a pipeline through
which every HTTP request and response flows. Each middleware component can:
1. Examine the incoming request.
2. Modify the request or response (if needed).
3. Invoke the next middleware in the pipeline or short-circuit the process and generate a
response itself.
This pipeline allows you to modularize your application's logic and add features like authentication,
logging, error handling, routing, and more in a clean and maintainable way.

## app.Use(async (context, next) => { ... })
* Non-Terminal Middleware: This type of middleware typically performs some action
and then calls the next delegate to pass control to the next middleware in the
pipeline.
* Can Modify Request/Response: It can change the request or response before
passing it along.
* Examples: Authentication, logging, custom headers, etc.

## app.Run(async (context) => { ... })
* Terminal Middleware: This middleware doesn't call next; it ends the pipeline and
generates the response itself.
* Often Used for the Final Response: It's commonly used for handling requests that
don't need further processing (e.g., returning a simple message). 

## Key Points to Remember
• Middleware Order is Crucial: The order in which you register middleware matters, as they
are executed in sequence.
• Use app.Use for Non-Terminal Actions: Use it for tasks like authentication, logging, or
modifying headers/bodies.
• Use app.Run to Terminate the Pipeline: Employ it when you want to generate the final
response.
• Short-Circuiting: Middleware can choose to short-circuit the pipeline (not call next) and
return a response early if needed.

## Anatomy of a Custom Middleware Class
1. Implement IMiddleware: This interface requires a single method: InvokeAsync(HttpContext
context, RequestDelegate next). This is the heart of your middleware's logic.
2. **InvokeAsync** or Invoke Method:
o context: The **HttpContext** provides access to the **request and response objects**.
o next: The **RequestDelegate** allows you to **call the next middleware** in the pipeline.

```
public class MyCustomMiddleware : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
       await context.Response.WriteAsync("My Custom Middleware - Starts\n");
       await next(context);
       await context.Response.WriteAsync("My Custom Middleware - Ends\n");
    }
}

// Extension method for easy registration
public static class CustomMiddlewareExtension
{
    public static IApplicationBuilder UseMyCustomMiddleware(this IApplicationBuilder app)
    {
    return app.UseMiddleware<MyCustomMiddleware>();
    }
}
```

**CustomMiddlewareExtension Class**: This provides a convenient extension method
**UseMyCustomMiddleware** to register your middleware in the Startup.Configure method

In Program.cs
```
builder.Services.AddTransient<MyCustomMiddleware>(); // Register as transient

app.Use(async (HttpContext context, RequestDelegate next) => {
   await context.Response.WriteAsync("From Midleware 1\n");
   await next(context);
});

app.UseMyCustomMiddleware(); // Use the extension method`
```

1. Registration: You register MyCustomMiddleware as a transient service so that ASP.NET Core can create instances of it when needed.
2. Pipeline Integration: The app.UseMyCustomMiddleware() extension method seamlessly adds your middleware to the pipeline.

## The Ideal Order of Middleware Pipeline
1. **Exception/Error Handling:**
o Purpose: Catches and handles exceptions that occur anywhere in the pipeline.
o Examples: UseExceptionHandler, UseDeveloperExceptionPage (for development
environments).
2. **HTTPS Redirection:**
* Purpose: Redirects HTTP requests to HTTPS for security.
* Example: UseHttpsRedirection.
3. **Static Files:**
* Purpose: Serves static files like images, CSS, and JavaScript directly to the client.
* Example: UseStaticFiles.
4. **Routing:**
* Purpose: Matches incoming requests to specific endpoints based on their URLs.
* Examples: UseRouting, UseEndpoints.
5. **CORS (Cross-Origin Resource Sharing):**
* Purpose: Enables secure cross-origin requests from different domains.
* Example: UseCors.
6. **Authentication:**
* Purpose: Verifies user identities and establishes a user principal.
* Example: UseAuthentication.
7. **Authorization:**
* Purpose: Determines whether a user is allowed to access a particular resource or perform a certain action.
* Example: UseAuthorization.
8. **Custom Middleware:**
* Purpose: Your application-specific middleware components to handle tasks like logging, feature flags, etc.

## Reasoning Behind the Order
* Early Exception Handling: Catching exceptions early prevents them from propagating and causing further issues down the pipeline.• Security First: HTTPS redirection, authentication, and authorization are essential for securing your application.
* Performance Optimization: Static files, response caching, and compression are placed early to optimize the response generation process.
* Routing as a Foundation: Routing determines how requests are handled by your application's core logic.
* CORS for Flexibility: CORS allows your application to be consumed by a wider range of clients.
* Custom Middleware: Your custom middleware can be placed strategically within the pipeline to apply logic at the appropriate stage.

## Example (Program.cs or Startup.cs):
```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();// ... your custom middleware ...
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers(); // Or MapRazorPages(), MapGet(), etc.
});

```

## UseWhen()
UseWhen() is a powerful extension method in ASP.NET Core's IApplicationBuilder interface. It allows you to conditionally add middleware to your request pipeline based on a predicate (a condition).
This means you can create dynamic pipelines where specific middleware components are executed only when certain conditions are met.

```
app.UseWhen(
   context => context.Request.Query.ContainsKey("username"),
   app => {
      app.Use(async (context, next) =>
            {
               await context.Response.WriteAsync("Hello from Middleware branch");
               await next();
            });
   });
app.Run(async context =>
  {
     await context.Response.WriteAsync("Hello from middleware at main chain");
  });
```