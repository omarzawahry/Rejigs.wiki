### Creating a Builder
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `Rejigs.Create()` | Creates a new regex builder instance | - |
| `Rejigs.Fragment()` | Creates a new reusable fragment instance | - |

### Fragments
| Method | Description | Returns |
|--------|-------------|---------|
| `Use(Rejigs fragment)` | Incorporates a fragment into the current pattern | `Rejigs` |

### Anchors
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `AtStart()` | Match at the beginning of string | `^` |
| `AtEnd()` | Match at the end of string | `$` |
| `AtWordBoundary()` | Match at word boundary | `\b` |
| `NotAtWordBoundary()` | Match at non-word boundary | `\B` |

### Character Classes
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `AnyDigit()` | Match any digit (0-9) | `\d` |
| `AnyNonDigit()` | Match any non-digit | `\D` |
| `AnyLetterOrDigit()` | Match any word character (letters, digits, underscore) | `\w` |
| `AnyNonLetterOrDigit()` | Match any non-word character | `\W` |
| `AnySpace()` | Match any whitespace character | `\s` |
| `AnyNonSpace()` | Match any non-whitespace character | `\S` |
| `AnyCharacter()` | Match any character except newline | `.` |
| `AnyOf(string chars)` | Match any character from the specified set | `[chars]` |
| `AnyInRange(char from, char to)` | Match any character in the specified range | `[from-to]` |
| `AnyExcept(string chars)` | Match any character except those specified | `[^chars]` |

### Text Matching
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `Text(string text)` | Match exact text (automatically escaped) | `text` (escaped) |
| `Pattern(string pattern)` | Insert raw regex pattern | `pattern` (as-is) |

### Quantifiers
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `Optional(string text)` | Match text zero or one time | `text?` |
| `Optional(Func<Rejigs, Rejigs> pattern)` | Match pattern zero or one time | `(pattern)?` |
| `ZeroOrMore(Func<Rejigs, Rejigs> pattern)` | Match pattern zero or more times | `(pattern)*` |
| `OneOrMore(Func<Rejigs, Rejigs> pattern)` | Match pattern one or more times | `(pattern)+` |
| `Exactly(int count)` | Match exactly n times | `{count}` |
| `AtLeast(int count)` | Match at least n times | `{count,}` |
| `Between(int min, int max)` | Match between min and max times | `{min,max}` |

### Grouping and Alternation
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `Grouping(Func<Rejigs, Rejigs> pattern)` | Create non-capturing group | `(?:pattern)` |
| `Or()` | Alternation operator | `\|` |
| `Either(params Func<Rejigs, Rejigs>[] patterns)` | Match any of the provided patterns | `(?:pattern1\|pattern2\|...)` |

### Options
| Method | Description | Regex Equivalent |
|--------|-------------|------------------|
| `IgnoreCase()` | Enable case-insensitive matching | `RegexOptions.IgnoreCase` |
| `Compiled()` | Compile regex for better performance | `RegexOptions.Compiled` |

### Building
| Method | Description | Returns |
|--------|-------------|---------|
| `Expression` | Get the regex pattern as string | `string` |
| `Build()` | Build a Regex object with current options | `Regex` |
| `Build(RegexOptions options)` | Build a Regex object with custom options | `Regex` |

### Common Patterns
Rejigs includes predefined methods for common regex patterns:

| Method | Description |
|--------|-------------|
| `Email()` | Match a valid email address pattern |
| `Url()` | Match a URL pattern (http/https) |
| `IPv4()` | Match an IPv4 address pattern |
| `PhoneNumber()` | Match a US phone number pattern (various formats) |
| `CreditCard()` | Match a credit card number pattern |
| `StrongPassword()` | Match a strong password pattern (at least 8 chars, uppercase, lowercase, digit, special char) |
| `HexColor()` | Match a hexadecimal color code (#RGB or #RRGGBB) |
| `DateMMDDYYYY()` | Match a date in MM/DD/YYYY format |
| `DateDDMMYYYY()` | Match a date in DD/MM/YYYY format |
| `DateISO()` | Match a date in YYYY-MM-DD format (ISO 8601) |
| `Time24Hour()` | Match time in 24-hour format (HH:MM) |
| `Time12Hour()` | Match time in 12-hour format with AM/PM |
| `ZipCode()` | Match a US ZIP code (5 digits or 5+4 format) |
| `SSN()` | Match a US Social Security Number (XXX-XX-XXXX format) |
| `DateUTC()` | Match a UTC date pattern in ISO 8601 format with timezone |
| `MacAddress()` | Match a MAC address pattern |