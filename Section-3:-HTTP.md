HTTP Response Message Format
Response Message Format:
• **Start Line**: Contains the HTTP version, status code, and status message.
• **Headers**: Key-value pairs providing information about the response.
• **Body**: Optional, contains the actual data (e.g., HTML, JSON).
Example:
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 137
<html>
<body>
<h1>Hello, World!</h1>
</body>
</html>
Commonly Used Response Headers:
• Content-Type: Specifies the media type of the resource.
• Content-Length: The size of the response body in bytes.
• Server: Provides information about the server handling the request.
• Set-Cookie: Sets cookies to be stored by the client.
• Cache-Control: Directives for caching mechanisms in both requests and responses.
Default Response Headers in Kestrel
• Content-Type: Typically defaults to text/html or application/json depending on the content
being served.
• Server: Indicates the server software (e.g., Kestrel).
• Date: The date and time when the response was generated

# Setting Status Codes and Response Headers in ASP.NET Core
```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
   context.Response.StatusCode = 200;
   context.Response.Headers]"MyKey"] = "my value";
   await context.Response.WriteAsync("<h1>Hello</h1>");
   await context.Response.WriteAsync("<h2>World</h2>");
});

app.Run();
```

# Query Strings: Passing Parameters in URLs
A query string is a way to **pass parameters to a server within the URL itself**. It starts with a question
mark (?) and follows the path in the URL. Each parameter is a key-value pair, separated by an equals
sign (=), and multiple parameters are separated by ampersands (&).

Example:
https://example.com/products?category=electronics&brand=apple
In this example, category=electronics and brand=apple are parameters being passed to the server.

## Handling GET Requests with Query Parameters
```
app.Run(async (HttpContext context) => {
   if (context.Request.Method == "GET" && context.Request.Query.ContainsKey("id"))
   {
    string id = context.Request.Query["id"]
   }
}
);
```

Note!!!

Query is a Dictionary<string, StringValues>
so for example, need to use string id = context.Request.Query["id"][0] if there is more than one value of id