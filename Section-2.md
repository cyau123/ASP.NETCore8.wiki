```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");
```

The builder sets up the default configuration, logging, and dependency injection (DI) services

**builder.Build()**:
▪ Finalizes the app's configuration and prepares it for running.
▪ Compiles all middleware components added during the build
process.
▪ Creates the WebApplication object that will handle HTTP requests.

`app.MapGet("/", () => "Hello World!");`
Sets up a route that maps HTTP GET requests to a specific path (in this
case, the root URL)

# Kestrel Server and Reverse Proxy Servers
## Kestrel Server
Overview:
• Kestrel is the cross-platform web server for ASP.NET Core.
• It is lightweight and suitable for serving dynamic content.

Responsibilities:
• HTTP Requests Handling: Handles incoming HTTP requests and responses.
• Hosting: Hosts the ASP.NET Core application.
• Configuration: Supports various configurations such as HTTP/2, HTTPS, etc.

Use Case:
• Ideal for development and internal networks.
• Typically used in conjunction with a reverse proxy for production environments.

## Reverse Proxy Servers
Overview:
• A reverse proxy server forwards client requests to backend servers and returns the
responses to the clients.
• Common reverse proxy servers include Nginx, Apache, and IIS.

Responsibilities:
• Load Balancing: Distributes incoming requests across multiple servers.
• SSL Termination: Handles SSL/TLS encryption and decryption.
• Caching: Caches responses to improve performance.
• Security: Provides additional security features like request filtering, IP whitelisting, and rate
limiting.

Use Case:• Used in front of Kestrel to enhance security, load balancing, and other enterprise-level
requirements.

Responsibilities of Kestrel and Reverse Proxy Servers
Kestrel:
• Serves HTTP requests directly.
• Provides efficient request processing.
• Should be used behind a reverse proxy for additional security and stability.
Reverse Proxy:
• Acts as an intermediary between clients and Kestrel.
• Provides SSL termination, load balancing, and security features.
• Enhances the overall performance and security of the application.