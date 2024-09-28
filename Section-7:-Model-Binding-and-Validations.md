# Model Binding
Automates the process of extracting data from various parts of an HTTP request (form data, route values, query strings) and converting it
into strongly typed C# objects that you can use directly in your action methods.

# Order of Model Binding
ASP.NET Core model binding follows a specific order when looking for data sources:
1. **Form Data (POST requests):** Values submitted through HTML forms.
2.** Route Data:** Values extracted from the URL route template (e.g., /products/{id}).
3. **Query String: **Values appended to the URL after a question mark (?).

# Model Binding with Model Classes
Model binding with model classes simplifies the process of populating your model objects with data from incoming HTTP requests. Instead of manually extracting values from query strings, route data, or form data, you can directly use the model class as a parameter in your action method.

# URL Encoding
URL encoding (or percent-encoding) is a mechanism to encode special characters in URLs that are not allowed in their raw form. This encoding is essential to ensure that URLs are transmitted correctly and that the server interprets them correctly.
* Special Characters: Characters like spaces, ampersands (&), question marks (?), and nonASCII characters need to be encoded.
* Encoding Format: Special characters are replaced with a percent sign (%) followed by two hexadecimal digits representing their ASCII code.
* Example: A space is encoded as %20, and an ampersand is encoded as %26.

# Model State in Controllers
The ModelState object in your controllers is crucial for validation. It tracks the validation state of your model after the model binder has attempted to populate it from the request.
* ModelState.IsValid: A boolean property that indicates whether all validation rules passed
(true) or if there were any errors (false).
* ModelState.AddModelError: Manually add a model error for a specific property.
* Error Messages: Retrieve error messages associated with specific properties

```
// Person.cs (Model)
public class Person
{
// ... other properties
[Required(ErrorMessage = "{0} can't be blank")]
[Compare("Password", ErrorMessage = "{0} and {1} do not match")]
[Display(Name = "Re-enter Password")]
public string? ConfirmPassword { get; set; }
// ... other properties
}

// (In your controller action)
public IActionResult Create(Person person)
{
if (!ModelState.IsValid)
{
return View(person); // Return to the view with validation errors
}
// Model is valid, proceed with saving data
}
```

# Custom Validation with ValidationAttribute
While ASP.NET Core's built-in validation attributes cover a wide range of scenarios, you'll inevitably encounter validation rules specific to your application's business logic. Custom validation attributes, derived from the ValidationAttribute class, empower you to create these tailored validations.
## Key Steps
1. Inherit from ValidationAttribute: Create a class that inherits from ValidationAttribute.
2. Override IsValid: The core of your custom validation logic lies in the **IsValid **method. This method receives the** value to be validated** and a **ValidationContext object (containing additional information about the model)**.
3. Return **ValidationResult**:
* If the value is valid, return ValidationResult.Success.
* If the value is invalid, return a new ValidationResult object with your custom error
message.

```
public class DateRangeValidatorAttribute : ValidationAttribute
{
public string OtherPropertyName { get; set; }
// Constructor
public DateRangeValidatorAttribute(string otherPropertyName)
{
OtherPropertyName = otherPropertyName;
}
protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
{
if (value != null)
{
// Get the "to_date"
DateTime toDate = Convert.ToDateTime(value);
// Get the "from_date"
var otherProperty = validationContext.ObjectType.GetProperty(OtherPropertyName);
if (otherProperty != null)
{
DateTime fromDate =
Convert.ToDateTime(otherProperty.GetValue(validationContext.ObjectInstance));
if (fromDate > toDate)
{
return new ValidationResult(ErrorMessage, new string[] { OtherPropertyName,
validationContext.MemberName }); // Indicate the specific properties involved in the error
}
else
{
return ValidationResult.Success;
}
}
return null; // Return null if otherProperty is null
}
return null; // Return null if value is null
}
}

```
```
public class MinimumYearValidatorAttribute : ValidationAttribute
{
public int MinimumYear { get; set; } = 2000;
public string DefaultErrorMessage { get; set; } = "Year should not be less than {0}";
// ... (constructors) ...
protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
{
if (value != null)
{
DateTime date = (DateTime)value;
if (date.Year >= MinimumYear)
{
return ValidationResult.Success;
}
else
{
return new ValidationResult(string.Format(ErrorMessage ?? DefaultErrorMessage,
MinimumYear)); // Use custom or default error message
}
}
return null;
}
}
```

# IValidatableObject
While data annotations ([Required], [StringLength], etc.) provide a concise way to define validation rules on individual model properties, the IValidatableObject interface allows you to perform more complex, model-level validation logic that spans multiple properties or depends on the entire model's state.
Notes
* Interface: IValidatableObject is an interface with a single method: **Validate(ValidationContext context)**.
* Validate Method: This method is called by the model binder after individual property-level validations (data annotations) have been checked.
* Yielding Errors: Within the Validate method, you can yield ValidationResult objects for any errors you find. This allows you to report multiple errors for the entire model at once.
* Model State Integration: The errors you yield are automatically added to the ModelState object, making them available for error display in your views.

```
// Person.cs (Model)
public class Person : IValidatableObject
{
// ... (properties with data annotations) ...
public DateTime? DateOfBirth { get; set; }
public int? Age { get; set; } // New property
// ... (other properties and methods) ...
public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
{
if (DateOfBirth.HasValue == false && Age.HasValue == false)
{
yield return new ValidationResult("Either of Date of Birth or Age must be supplied", new[] {
nameof(Age) }); // Yield an error
}
}
}
```

# [Bind] and [BindNever] Attributes
Model binding is powerful, but sometimes you want more granular control over which properties
get populated from incoming request data. This is where [Bind] and [BindNever] come in.

```
[HttpPost]
public IActionResult Create([Bind("Title", "Description")] Product product)
{
// Only the Title and Description properties will be bound from the request.
}
```

[BindNever] Attribute
• Purpose: Exclude specific properties from model binding.
• Usage: Apply this attribute directly to model properties that you never want to be bound
from the request.
• Example:
```
public class Product
{
// ... other properties
[BindNever]
public DateTime CreatedAt { get; set; } // Never bind from request
}
```

# [FromBody] Attribute
The [FromBody] attribute is a crucial tool in ASP.NET Core MVC's model binding arsenal, designed to handle scenarios where the incoming data is contained within the body of an HTTP request. This is especially common when working with APIs and modern web applications that frequently exchange
data in formats like JSON or XML.