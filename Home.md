Rejigs is a fluent, intuitive builder for regular expressions in C#

Rejigs makes creating complex regular expressions simple and readable by providing a fluent API that builds patterns step by step. No more cryptic regex syntax - write patterns that are easy to understand and maintain!

## Getting Started

### Installation

Install Rejigs via NuGet Package Manager:

```bash
dotnet add package Rejigs
```

Or via Package Manager Console:
```
Install-Package Rejigs
```

### Basic Usage

```csharp
using Rejigs;

// Simple text matching
var regex = Rejigs.Create()
                  .AtStart()
                  .Text("hello")
                  .AtEnd()
                  .Build();

Console.WriteLine(regex.IsMatch("hello")); // True
Console.WriteLine(regex.IsMatch("hello world")); // False
```

### Phone Number Formatting
```csharp
var phoneRegex = Rejigs.Create()
                       .AtStart()
                       .Optional("(")
                       .Exactly(3).AnyDigit()  // Area code
                       .Optional(")")
                       .Optional(r => r.AnyOf(" -"))
                       .Exactly(3).AnyDigit()  // Exchange
                       .Optional(r => r.AnyOf(" -"))
                       .Exactly(4).AnyDigit()  // Number
                       .AtEnd()
                       .Build();

Console.WriteLine(phoneRegex.IsMatch("(555) 123-4567")); // True
Console.WriteLine(phoneRegex.IsMatch("555-123-4567")); // True
Console.WriteLine(phoneRegex.IsMatch("5551234567")); // True
```

### URL Validation
```csharp
var urlRegex = Rejigs.Create()
                     .AtStart()
                     .Either(
                         r => r.Text("http"),
                         r => r.Text("https")
                     )
                     .Text("://")
                     .OneOrMore(r => r.AnyLetterOrDigit().Or().AnyOf(".-"))  // Domain
                     .Optional(r => r.Text(":").OneOrMore(c => c.AnyDigit())) // Port
                     .ZeroOrMore(r => r.Text("/").ZeroOrMore(c => c.AnyExcept(" "))) // Path
                     .AtEnd()
                     .Build();

Console.WriteLine(urlRegex.IsMatch("https://example.com/path")); // True
Console.WriteLine(urlRegex.IsMatch("http://localhost:8080")); // True
```

### Credit Card Number
```csharp
var creditCardRegex = Rejigs.Create()
                            .AtStart()
                            .Exactly(4).AnyDigit()
                            .Optional(r => r.AnyOf(" -"))
                            .Exactly(4).AnyDigit()
                            .Optional(r => r.AnyOf(" -"))
                            .Exactly(4).AnyDigit()
                            .Optional(r => r.AnyOf(" -"))
                            .Exactly(4).AnyDigit()
                            .AtEnd()
                            .Build();

Console.WriteLine(creditCardRegex.IsMatch("1234 5678 9012 3456")); // True
Console.WriteLine(creditCardRegex.IsMatch("1234-5678-9012-3456")); // True
```

## Reusable Pattern Fragments

One of Rejigs' most powerful features is the ability to create reusable pattern fragments. This helps keep your code DRY and makes complex patterns more maintainable.

### Basic Fragment Usage
```csharp
// Create a reusable domain pattern
var domainPattern = Rejigs.Fragment()
                          .Group(g => g.OneOrMore(r => r.AnyLetterOrDigit().Or().AnyOf(".-")));

// Use the fragment in multiple places
var emailPattern = Rejigs.Create()
                         .Use(domainPattern)  // Local part
                         .Text("@")
                         .Use(domainPattern)  // Domain part
                         .Text(".")
                         .AnyInRange('a', 'z')
                         .Between(2, 6)
                         .Build();
```

### Advanced Fragment Example - Building a Complex URL Parser
```csharp
// Define reusable fragments
var protocolFragment = Rejigs.Fragment()
                             .Group(g => g.Either(
                                           r => r.Text("http"),
                                           r => r.Text("https"),
                                           r => r.Text("ftp")
                             ));

var domainFragment = Rejigs.Fragment()
                           .OneOrMore(r => r.AnyLetterOrDigit().Or().AnyOf(".-"));

var portFragment = Rejigs.Fragment()
                         .Text(":")
                         .OneOrMore(r => r.AnyDigit());

var pathFragment = Rejigs.Fragment()
                         .Text("/")
                         .ZeroOrMore(r => r.AnyExcept(" ?#"));

// Compose them into a complete URL pattern
var urlPattern = Rejigs.Create()
                       .AtStart()
                       .Use(protocolFragment)
                       .Text("://")
                       .Use(domainFragment)
                       .Optional(r => r.Use(portFragment))  // Optional port
                       .ZeroOrMore(r => r.Use(pathFragment)) // Optional paths
                       .AtEnd()
                       .Build();

Console.WriteLine(urlPattern.IsMatch("https://example.com:8080/api/users")); // True
Console.WriteLine(urlPattern.IsMatch("ftp://files.company.com/downloads")); // True
```

### Fragment Best Practices
- **Create semantic fragments**: Name your fragments based on what they represent (e.g., `emailLocalPart`, `phoneAreaCode`)
- **Keep fragments focused**: Each fragment should have a single responsibility
- **Combine fragments**: Build complex patterns by combining simpler fragments
- **Test fragments independently**: You can test fragments by calling `.Build()` on them directly

```csharp
// Good: Semantic, focused fragments
var usernameFragment = Rejigs.Fragment()
                             .AnyLetterOrDigit()
                             .Between(3, 20);

var passwordFragment = Rejigs.Fragment()
                             .AnyLetterOrDigit()
                             .Between(8, 50);

// Good: Combining fragments
var loginPattern = Rejigs.Create()
                         .Use(usernameFragment)
                         .Text(":")
                         .Use(passwordFragment);
```

## Validation

Rejigs provides built-in validation methods that throw exceptions on validation failure, making them ideal for scenarios where you need strict validation with immediate feedback.

### Validation Methods
| Method | Description | Returns | Exception |
|--------|-------------|---------|-----------|
| `Validate(string input, string? errorMessage = null)` | Validates input against the pattern and throws exception if validation fails | `bool` (always true on success) | `RejigsValidationException` |

### Basic Validation Usage
```csharp
var emailValidator = Rejigs.Create().Email();

try 
{
    emailValidator.Validate("user@example.com"); // Returns true
    Console.WriteLine("Email is valid!");
}
catch (RejigsValidationException ex)
{
    Console.WriteLine($"Validation failed: {ex.Message}");
}
```

### Using Custom Error Messages
```csharp
var phoneValidator = Rejigs.Create().PhoneNumber();

try 
{
    phoneValidator.Validate("invalid-phone", "Please enter a valid US phone number");
}
catch (RejigsValidationException ex)
{
    Console.WriteLine(ex.Message); // "Please enter a valid US phone number"
}
```

### Form Validation Example
```csharp
var passwordValidator = Rejigs.Create().StrongPassword();

string userPassword = GetUserInput();
try 
{
    passwordValidator.Validate(userPassword, 
        "Password must be at least 8 characters with uppercase, lowercase, digit, and special character");
    // Password is valid, proceed with registration
    ProcessValidPassword(userPassword);
}
catch (RejigsValidationException ex)
{
    // Show validation error to user
    DisplayError(ex.Message);
}
```

### Validation vs IsMatch()
For scenarios where you prefer handling validation results without exceptions, use the standard `Build().IsMatch()` pattern:

```csharp
// Exception-based validation (recommended for user input)
try 
{
    validator.Validate(input);
    // Handle valid input
}
catch (RejigsValidationException)
{
    // Handle invalid input
}

// Non-exception validation (recommended for flow control)
var regex = Rejigs.Create().Email().Build();
if (regex.IsMatch(input))
{
    // Handle valid input
}
else
{
    // Handle invalid input
}
```

### Performance Considerations
The `Validate()` method creates a new Regex instance each time it's called. For high-frequency validation scenarios, consider:

```csharp
// For better performance with repeated validation
var compiledValidator = Rejigs.Create().Email().Compiled();
// Use compiledValidator.Validate() multiple times

// Or cache the built regex for non-exception validation
var cachedRegex = Rejigs.Create().Email().Compiled().Build();
// Use cachedRegex.IsMatch() multiple times
```

## 🔧 Performance & Options

### Case-Insensitive Matching
Use `IgnoreCase()` for case-insensitive matching:

```csharp
var regex = Rejigs.Create()
                  .Text("hello")
                  .IgnoreCase()
                  .Build();

Console.WriteLine(regex.IsMatch("HELLO")); // True
Console.WriteLine(regex.IsMatch("Hello")); // True
```

### Performance Optimization
Use `Compiled()` for better performance when the regex will be used many times:

```csharp
var regex = Rejigs.Create()
                  .AtStart()
                  .OneOrMore(r => r.AnyDigit())
                  .Compiled()
                  .IgnoreCase()  // Can combine multiple options
                  .Build();
```

### Recommended Usage Patterns

**For simple, one-time use:**
```csharp
var regex = Rejigs.Create().Text("pattern").Build();
```

**For case-insensitive matching:**
```csharp
var regex = Rejigs.Create().Text("pattern").IgnoreCase().Build();
```

**For high-performance scenarios (repeated use):**
```csharp
var regex = Rejigs.Create().Pattern().Compiled().Build();
```

**For maximum flexibility:**
```csharp
var regex = Rejigs.Create()
                  .Pattern()
                  .IgnoreCase()
                  .Compiled()
                  .Build();
```