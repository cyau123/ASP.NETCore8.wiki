# Services
In ASP.NET Core MVC, services are classes responsible for implementing the core business logic of
your application. They are designed to be reusable, self-contained, and independent of specific
controllers or views. Services are the backbone of your application, handling tasks like data access,
calculations, communication with external systems, and any other operations that involve the "how" of your application's functionality.
Key Purposes of Services
1. **Encapsulation of Business Logic**: Services provide a clean way to encapsulate complex
operations and keep them separate from your presentation layer (controllers and views).
2. **Reusability:** A single service can be used by multiple controllers, promoting DRY (Don't
Repeat Yourself) principles and making your code more maintainable.
3. **Testability:** Services can be easily unit tested in isolation, allowing you to verify the
correctness of your business logic without the overhead of running the entire application.
4. **Dependency Injection (DI):** Services are typically** registered in the DI container**, making them easily accessible to controllers and other components within your application.

```
// Program.cs (or Startup.cs)
builder.Services.Add(new ServiceDescriptor(
typeof(ICitiesService), // Interface to register
typeof(CitiesService), // Concrete implementation
ServiceLifetime.Transient // Lifetime of the service (more on this later)
));
// HomeController.cs (Controller)
public class HomeController : Controller
{
private readonly ICitiesService _citiesService; // Dependency on the interface
// Constructor injection
public HomeController(ICitiesService citiesService)
{
_citiesService = citiesService;
}
// ... (Action methods) ...
}
```
1. Service Registration: The CitiesService is registered in the DI container using the Add
method. The ServiceDescriptor specifies:
* The interface type (ICitiesService) that other components will request.
* The concrete implementation type (CitiesService) that the container will create.
* The lifetime of the service (ServiceLifetime.Transient means a new instance is
created for each request).
2. **Constructor Injection**: The HomeController** constructor has a parameter of type**
**ICitiesService**. This means the **DI container will automatically provide an instance of**
**CitiesService when the controller is created**.

Three Main Lifetime Options
1. Transient:
* Creation: A new instance is created each time the service is requested (injected).
* Lifetime: The instance lives only as long as it's needed to fulfill the current request.
* Usage: Ideal for lightweight, stateless services where each request requires a fresh
instance.
* Example: Database context, logger, helper classes.
2. Scoped:
* Creation: A single instance is created per HTTP request (or scope) within your
application.
* Lifetime: The instance is shared throughout the request and disposed of when the
request ends.
* Usage: The most common lifetime for web applications. Ensures consistency within
a request while avoiding long-lived objects.
* Example: User-specific data, transaction handling, shopping carts.
3. Singleton:
* Creation: A single instance is created for the entire lifetime of your application.
* Lifetime: The instance is shared across all requests and components.
* Usage: Suitable for stateless services, caches, background tasks, or configurations
that you want to load once and share globally.
* Example: Application-wide configuration settings, shared caches, singleton design
pattern implementations.

Choosing the Right Lifetime
The lifetime you choose for a service depends on its purpose and how you intend to use it:
* State: If your service holds state that needs to be unique per request, use Scoped. If the
state needs to be shared globally, use Singleton. If state is irrelevant, Transient is often
sufficient.
* Resource Usage: Singleton services consume memory for the entire application lifetime, so
use them judiciously.
* Concurrency: Be mindful of concurrency issues when using singleton services in multithreaded environments.
Registration Examples
// Startup.cs (or Program.cs)
builder.Services.AddTransient<ITransientService, TransientService>();
builder.Services.AddScoped<IScopedService, ScopedService>();
builder.Services.AddSingleton<ISingletonService, SingletonService>();
Lifetime Best Practices
* Prefer Scoped for Web Apps: In most cases, Scoped is the recommended lifetime for
services in web applications.
* Avoid Captive Dependencies: Don't inject a shorter-lived service (e.g., Transient) into a
longer-lived one (e.g., Singleton). This can lead to unexpected behavior and memory leaks.
* Consider Thread Safety: If you use a singleton service, ensure it's thread-safe if it will be
accessed concurrently.

# Best Practices of DI

3. Avoid Service Locator Anti-Pattern
* Why: The Service Locator pattern involves directly accessing the DI container from within
your classes (e.g., using IServiceProvider.GetService()). This tightly couples your code to the
DI container and makes testing harder.

* How: Instead, have the DI container inject dependencies directly into your classes.

4. Register Dependencies at the Composition Root
* Why: The composition root (typically the Program.cs or Startup.cs file) is where you should
configure your DI container. This centralizes dependency registration and makes it easier to
manage and understand your application's structure.
* How: Use the IServiceCollection.Add* methods (e.g., AddTransient, AddScoped,
AddSingleton) to register your services and their lifetimes.

5. Choose the Appropriate Service Lifetime
* Transient: A new instance is created each time the service is requested.
* Scoped: A single instance is created per request.
* Singleton: A single instance is created for the entire application lifetime.

6. Avoid Captive Dependencies
* Why: A captive dependency occurs when you inject a shorter-lived service (e.g., Transient)
into a longer-lived service (e.g., Singleton). This can lead to unexpected behavior and
memory leaks.

• How: Ensure that your service lifetimes are compatible and that you don't inadvertently
capture a transient instance within a singleton.

7. Use Decorators to Add Cross-Cutting Concerns
• Why: Decorators wrap existing services and allow you to add additional behavior (e.g.,
logging, caching) without modifying the original service.
• How: Implement the same interface as the service you want to decorate and inject the
original service into the decorator.

8. Leverage Options Pattern for Configuration
• Why: The Options pattern provides a strongly typed way to access configuration settings in
your services.
• How: Create classes that represent your configuration sections and use the IOptions
interface to inject them.

9. Consider Pure DI for Testability
• Why: Pure DI (avoiding the IServiceProvider altogether) makes your classes more testable,
as you can easily provide mock dependencies during unit testing.
• How: Design your classes so that all their dependencies are passed through the constructor
or other injection points.

Types in ASP.NET Core:
o Constructor Injection: Dependencies are passed as constructor parameters (most
common).
o Property Injection: Dependencies are assigned to properties with the [FromServices]
attribute.
o Method Injection: Dependencies are passed as method parameters