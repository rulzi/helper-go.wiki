# Helper-Go: Complete Usage Examples

**helper-go** is a collection of helper functions for Golang, ported from Laravel, designed to help developers build more efficient and readable Go applications.

## Table of Contents

- [Installation](#installation)
- [Array Helpers (`arr`)](#array-helpers-arr)
- [String Helpers (`str`)](#string-helpers-str)
- [Number Helpers (`number`)](#number-helpers-number)
- [Real-World Use Cases](#real-world-use-cases)
- [Best Practices](#best-practices)
- [Advanced Patterns](#advanced-patterns)

---

## Installation

```bash
go get github.com/rulzi/helper-go
```

Import packages as needed:

```go
import (
    "github.com/rulzi/helper-go/arr"
    "github.com/rulzi/helper-go/str"
    "github.com/rulul/helper-go/number"
)
```

---

## Array Helpers (`arr`)

### Basic Array Operations

#### 1. Access & Manipulation with Dot Notation

```go
// Get nested data from map using dot notation
userData := map[string]interface{}{
    "user": map[string]interface{}{
        "profile": map[string]interface{}{
            "name": "John Doe",
            "email": "john@example.com",
        },
        "settings": map[string]interface{}{
            "theme": "dark",
            "notifications": true,
        },
    },
}

// Get with default value
name := arr.Get(userData, "user.profile.name", "Unknown User")
fmt.Println(name) // John Doe

// Set value using dot notation
arr.Set(userData, "user.profile.phone", "+1234567890")

// Check if key exists
hasEmail := arr.HasOne(userData, "user.profile.email")
fmt.Println(hasEmail) // true
```

#### 2. Filtering & Searching

```go
// Filter even numbers
numbers := []interface{}{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
evens := arr.Where(numbers, func(n interface{}) bool {
    return n.(int)%2 == 0
})
fmt.Println(evens) // [2 4 6 8 10]

// Find first element that meets condition
firstEven := arr.First(numbers, func(n interface{}) bool {
    return n.(int)%2 == 0
}, nil)
fmt.Println(firstEven) // 2

// Find last element
lastEven := arr.Last(numbers, func(n interface{}) bool {
    return n.(int)%2 == 0
}, nil)
fmt.Println(lastEven) // 10
```

#### 3. Transformation & Mapping

```go
// Transform each element
numbers := []interface{}{1, 2, 3, 4, 5}
squared := arr.Map(numbers, func(n interface{}) interface{} {
    return n.(int) * n.(int)
})
fmt.Println(squared) // [1 4 9 16 25]

// Extract data from array of structs
users := []interface{}{
    map[string]interface{}{"id": 1, "name": "Alice", "age": 25},
    map[string]interface{}{"id": 2, "name": "Bob", "age": 30},
    map[string]interface{}{"id": 3, "name": "Charlie", "age": 35},
}

names := arr.Pluck(users, "name", "id")
fmt.Println(names) // map[1:Alice 2:Bob 3:Charlie]

// Map with keys
usersById := arr.KeyBy(users, func(u interface{}) interface{} {
    return u.(map[string]interface{})["id"]
})
```

#### 4. Sorting & Shuffling

```go
// Sort ascending
numbers := []interface{}{5, 2, 8, 1, 9}
sorted := arr.Sort(numbers, func(a, b interface{}) bool {
    return a.(int) < b.(int)
})
fmt.Println(sorted) // [1 2 5 8 9]

// Sort descending
sortedDesc := arr.Sort(numbers, func(a, b interface{}) bool {
    return a.(int) > b.(int)
})
fmt.Println(sortedDesc) // [9 8 5 2 1]

// Shuffle array
shuffled := arr.Shuffle(numbers)
fmt.Println(shuffled) // random order
```

#### 5. Array Operations

```go
// Flatten multi-dimensional array
nested := []interface{}{
    []interface{}{1, 2},
    []interface{}{3, 4},
    []interface{}{5, 6},
}
flattened := arr.Flatten(nested, -1)
fmt.Println(flattened) // [1 2 3 4 5 6]

// Take random elements
numbers := []interface{}{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
randomThree, _ := arr.Random(numbers, 3, false)
fmt.Println(randomThree) // [3 random elements]

// Cross join two arrays
arr1 := []interface{}{"a", "b"}
arr2 := []interface{}{1, 2}
crossJoined := arr.CrossJoin(arr1, arr2)
fmt.Println(crossJoined) // [[a 1] [a 2] [b 1] [b 2]]
```

#### 6. Map-Specific Operations

```go
// Select only specific fields
userData := map[string]interface{}{
    "name": "John",
    "email": "john@example.com",
    "age": 30,
    "role": "admin",
    "active": true,
}

// Only get name and email
selected := arr.Only(userData, []string{"name", "email"})
fmt.Println(selected) // map[email:john@example.com name:John]

// Except - get all except specific fields
publicData := arr.Except(userData, []string{"role", "active"})
fmt.Println(publicData) // map[email:john@example.com name:John age:30]

// Dot notation for nested maps
flat := arr.Dot(userData)
fmt.Println(flat) // map[email:john@example.com name:John age:30 role:admin active:true]
```

---

## String Helpers (`str`)

### Case Conversion

```go
// CamelCase
camel := str.Camel("hello_world_test")
fmt.Println(camel) // helloWorldTest

// snake_case
snake := str.Snake("HelloWorld", "_")
fmt.Println(snake) // hello_world

// kebab-case
kebab := str.Kebab("Hello World Test")
fmt.Println(kebab) // hello-world-test

// StudlyCase
studly := str.Studly("hello_world")
fmt.Println(studly) // HelloWorld

// PascalCase
pascal := str.Pascal("hello_world")
fmt.Println(pascal) // HelloWorld
```

### String Manipulation

```go
// Extract substrings
text := "Hello World, welcome to Go!"
after := str.After(text, ",")
fmt.Println(after) // " welcome to Go!"

before := str.Before(text, ",")
fmt.Println(before) // "Hello World"

between := str.Between("Hello [World] Test", "[", "]")
fmt.Println(between) // "World"

// Replace
replaced := str.Replace("Hello World", "World", "Gopher", true)
fmt.Println(replaced) // "Hello Gopher"

replacedFirst := str.ReplaceFirst("Hello Hello", "Hello", "Hi")
fmt.Println(replacedFirst) // "Hi Hello"

replacedLast := str.ReplaceLast("Hello Hello", "Hello", "Hi")
fmt.Println(replacedLast) // "Hello Hi"

// Reverse
reversed := str.Reverse("Hello")
fmt.Println(reversed) // "olleH"

// Repeat
repeated := str.Repeat("Go ", 3)
fmt.Println(repeated) // "Go Go Go "
```

### Validation & Checking

```go
// String contains
contains := str.Contains("Hello World", []string{"World", "Test"}, false)
fmt.Println(contains) // true

// Starts with
startsWith := str.StartsWith("Hello World", []string{"Hello", "Hi"})
fmt.Println(startsWith) // true

// Ends with
endsWith := str.EndsWith("Hello World", []string{"World", "Test"})
fmt.Println(endsWith) // true

// Validation
isUrl := str.IsUrl("https://example.com", []string{"http", "https"})
fmt.Println(isUrl) // true

isUuid := str.IsUuid("550e8400-e29b-41d4-a716-446655440000")
fmt.Println(isUuid) // true

isJson := str.IsJson(`{"name":"John","age":30}`)
fmt.Println(isJson) // true
```

### Formatting & Truncation

```go
// Limit characters
longText := "This is a very long text that needs to be truncated"
limited := str.Limit(longText, 20, "...", false)
fmt.Println(limited) // "This is a very long..."

// Limit words
text := "This is a sentence with many words"
wordsLimited := str.Words(text, 3, "...")
fmt.Println(wordsLimited) // "This is a sentence..."

// Substring
substr := str.Substr("Hello World", 0, 5)
fmt.Println(substr) // "Hello"

// Slug for URLs
title := "How to Build a REST API with Go"
slug := str.Slug(title, "-", "en", nil)
fmt.Println(slug) // "how-to-build-a-rest-api-with-go"
```

### Padding & Trimming

```go
// Padding
paddedLeft := str.PadLeft("42", 5, "0")
fmt.Println(paddedLeft) // "00042"

paddedRight := str.PadRight("42", 5, "0")
fmt.Println(paddedRight) // "42000"

paddedBoth := str.PadBoth("42", 6, "0")
fmt.Println(paddedBoth) // "004200"

// Trimming
trimmed := str.Trim("  Hello World  ")
fmt.Println(trimmed) // "Hello World"

squished := str.Squish("  Hello    World  ")
fmt.Println(squished) // "Hello World"
```

### Encoding & Hashing

```go
// Base64 encoding/decoding
encoded := str.ToBase64("Hello World")
fmt.Println(encoded) // "SGVsbG8gV29ybGQ="

decoded, err := str.FromBase64(encoded, true)
if err == nil {
    fmt.Println(decoded) // "Hello World"
}

// Random string generation
randomStr := str.Random(16)
fmt.Println(randomStr) // "aB3dE5fG7hI9jK1lM"

// Extract numbers
withNumbers := "Phone: 123-456-7890"
numbers := str.Numbers(withNumbers)
fmt.Println(numbers) // "1234567890"
```

---

## Number Helpers (`number`)

### Formatting Numbers

```go
// Basic formatting
num := 1234567.89
formatted := number.Format(num, nil, nil, nil)
fmt.Println(formatted) // "1234567.89"

// With precision
precision := 2
formattedWithPrecision := number.Format(num, &precision, nil, nil)
fmt.Println(formattedWithPrecision) // "1234567.89"

// With locale (Indonesia)
locale := "id"
formattedID := number.Format(num, &precision, nil, &locale)
fmt.Println(formattedID) // "1.234.567,89"
```

### Currency Formatting

```go
// USD Currency
amount := 1234.56
usd := number.Currency(amount, "USD", nil, nil)
fmt.Println(usd) // "$1,234.56"

// IDR Currency
idrAmount := 1500000
idr := number.Currency(idrAmount, "IDR", nil, nil)
fmt.Println(idr) // "Rp 1.500.000,00"

// Custom locale for currency
number.UseLocale("id")
idrFormatted := number.Currency(amount, "IDR", nil, nil)
fmt.Println(idrFormatted) // "Rp 1.234,56"
```

### File Size & Human Readable

```go
// File size formatting
fileSize := 1024 * 1024 * 5 // 5 MB
formattedSize := number.FileSize(fileSize, 2, nil)
fmt.Println(formattedSize) // "5.00 MB"

// Human readable numbers
readable := number.ForHumans(1500000, 1, nil, true)
fmt.Println(readable) // "1.5M"

readableFull := number.ForHumans(1500000, 1, nil, false)
fmt.Println(readableFull) // "1.5 million"

// Abbreviated
abbreviated := number.Abbreviate(2500000, 1, nil)
fmt.Println(abbreviated) // "2.5M"
```

### Ordinal & Percentage

```go
// Ordinal numbers
for i := 1; i <= 5; i++ {
    ordinal := number.Ordinal(i, nil)
    fmt.Printf("%d -> %s\n", i, ordinal)
}
// 1 -> 1st
// 2 -> 2nd
// 3 -> 3rd
// 4 -> 4th
// 5 -> 5th

// Percentage
percentage := number.Percentage(75.5, 2, nil, nil)
fmt.Println(percentage) // "0.7550%"
```

### Number Operations

```go
// Clamp numbers
clamped := number.Clamp(150, 0, 100)
fmt.Println(clamped) // 100

clamped2 := number.Clamp(-10, 0, 100)
fmt.Println(clamped2) // 0

// Remove trailing zeros
trimmed := number.Trim(123.45000)
fmt.Println(trimmed) // 123.45

// Number pairs
pairs := number.Pairs(100, 25, 0)
fmt.Println(pairs) // [[0 25] [25 50] [50 75] [75 100]]
```

### Custom Units

```go
// Custom units for summarize
customUnits := map[int]string{
    3: "K",
    6: "M", 
    9: "B",
    12: "T",
}

summarized := number.Summarize(1500000, 1, nil, customUnits)
fmt.Println(summarized) // "1.5M"

// Locale context
number.WithLocale("id", func() {
    formatted := number.Format(1234.56, &precision, nil, nil)
    fmt.Println("Indonesian format:", formatted) // "1.234,56"
})
```

---

## Real-World Use Cases

### 1. API Response Formatting

```go
type User struct {
    ID       int     `json:"id"`
    Name     string  `json:"name"`
    Email    string  `json:"email"`
    Salary   float64 `json:"salary"`
    JoinDate string  `json:"join_date"`
}

func FormatUserResponse(user User) map[string]interface{} {
    return map[string]interface{}{
        "id":       user.ID,
        "name":     str.Title(str.Replace("_", " ", user.Name, true)),
        "email":    str.Lower(user.Email),
        "salary":   number.Currency(user.Salary, "USD", nil, nil),
        "join_date": user.JoinDate,
        "active":   true,
    }
}

// Usage
user := User{
    ID:     1,
    Name:   "john_doe",
    Email:  "JOHN@EXAMPLE.COM",
    Salary: 75000.50,
}

formatted := FormatUserResponse(response)
fmt.Println(formatted)
/*
map[email:john@example.com 
     id:1 
     join_date:2024-01-01 
     name:John Doe 
     salary:$75,000.50 
     active:true]
*/
```

### 2. Data Processing Pipeline

```go
func ProcessOrders(orders []map[string]interface{}) []map[string]interface{} {
    // Process each order
    processed := arr.Map(orders, func(order interface{}) interface{} {
        orderMap := order.(map[string]interface{})
        
        // Format customer name
        if name, exists := orderMap["customer_name"]; exists {
            orderMap["customer_name"] = str.Title(str.Squish(name.(string)))
        }
        
        // Format order total
        if total, exists := orderMap["total"]; exists {
            orderMap["total_formatted"] = number.Currency(total.(float64), "USD", nil, nil)
        }
        
        // Generate order slug
        if orderID, exists := orderMap["order_id"]; exists {
            orderMap["order_slug"] = str.Slug(fmt.Sprintf("order-%d", orderID), "-", "en", nil)
        }
        
        return orderMap
    })
    
    // Filter active orders only
    activeOrders := arr.Where(processed, func(order interface{}) bool {
        return order.(map[string]interface{})["status"].(string) == "active"
    })
    
    // Sort by date
    sortedOrders := arr.Sort(activeOrders, func(a, b interface{}) bool {
        dateA := a.(map[string]interface{})["order_date"].(string)
        dateB := b.(map[string]interface{})["order_date"].(string)
        return dateA > dateB
    })
    
    return sortedOrders.([]interface{})
}
```

### 3. Configuration Management

```go
type AppConfig struct {
    Name        string                 `json:"name"`
    Version     string                 `json:"version"`
    Database    map[string]interface{} `json:"database"`
    Cache       map[string]interface{} `json:"cache"`
    Features    []interface{}          `json:"features"`
}

func LoadConfig(rawConfig map[string]interface{}) *AppConfig {
    // Extract with defaults
    name := arr.Get(rawConfig, "app.name", "MyApp")
    version := arr.Get(rawConfig, "app.version", "1.0.0")
    
    // Process database config
    dbConfig := arr.Get(rawConfig, "database", map[string]interface{}{})
    if host := arr.Get(dbConfig.(map[string]interface{}), "host", nil); host != nil {
        arr.Set(&dbConfig, "host", str.Lower(host.(string)))
    }
    
    // Validate features
    features := arr.Get(rawConfig, "features", []interface{}{})
    validFeatures := arr.Where(features, func(feature interface{}) bool {
        return str.IsMatch(`^[a-z0-9_]+$`, feature.(string))
    })
    
    return &AppConfig{
        Name:     name.(string),
        Version:  version.(string),
        Database: dbConfig.(map[string]interface{}),
        Features: validFeatures.([]interface{}),
    }
}
```

### 4. URL & Slug Generation

```go
type BlogPost struct {
    ID      int    `json:"id"`
    Title   string `json:"title"`
    Content string `json:"content"`
    Author  string `json:"author"`
}

func (post *BlogPost) GenerateSlug() string {
    // Clean title
    cleanTitle := str.Squish(post.Title)
    
    // Generate URL-friendly slug
    slug := str.Slug(cleanTitle, "-", "en", nil)
    
    // Add ID for uniqueness
    return fmt.Sprintf("%s-%d", slug, post.ID)
}

func FormatBlogPost(post *BlogPost) map[string]interface{} {
    return map[string]interface{}{
        "id":         post.ID,
        "title":      str.Title(post.Title),
        "slug":       post.GenerateSlug(),
        "excerpt":    str.Words(post.Content, 25, "..."),
        "author_url": str.Slug(post.Author, "-", "en", nil),
        "word_count": str.WordCount(post.Content),
    }
}
```

### 5. Form Validation & Processing

```go
type UserRegistration struct {
    Username string `json:"username"`
    Email    string `json:"email"`
    Password string `json:"password"`
    Age      int    `json:"age"`
}

func ValidateRegistration(data map[string]interface{}) map[string]interface{} {
    errors := make(map[string]interface{})
    
    // Username validation
    username := arr.Get(data, "username", "").(string)
    if len(username) < 3 {
        errors["username"] = "Username must be at least 3 characters"
    } else if !str.IsMatch(`^[a-zA-Z0-9_]+$`, username) {
        errors["username"] = "Username can only contain letters, numbers, and underscores"
    }
    
    // Email validation
    email := arr.Get(data, "email", "").(string)
    if !str.IsMatch(`^[^\s@]+@[^\s@]+\.[^\s@]+$`, email) {
        errors["email"] = "Invalid email format"
    }
    
    // Age validation
    age := arr.Get(data, "age", 0).(int)
    if age < 13 {
        errors["age"] = "Must be at least 13 years old"
    } else if age > 120 {
        errors["age"] = "Invalid age"
    }
    
    return errors
}

func ProcessRegistration(data map[string]interface{}) map[string]interface{} {
    // Clean and format data
    cleaned := make(map[string]interface{})
    
    cleaned["username"] = str.Lower(str.Trim(arr.Get(data, "username", "").(string)))
    cleaned["email"] = str.Lower(str.Trim(arr.Get(data, "email", "").(string)))
    cleaned["age"] = arr.Get(data, "age", 0)
    cleaned["created_at"] = time.Now().Format("2006-01-02 15:04:05")
    
    return cleaned
}
```

---

## Best Practices

### 1. Error Handling

```go
// Always check for errors in operations that might fail
encoded := str.ToBase64("Hello World")
if encoded != "" {
    decoded, err := str.FromBase64(encoded, true)
    if err != nil {
        log.Printf("Failed to decode base64: %v", err)
    } else {
        fmt.Println("Decoded:", decoded)
    }
}

// Handle type assertions safely
value := arr.Get(data, "some.nested.value", nil)
if value != nil {
    if strValue, ok := value.(string); ok {
        // Use string value
        fmt.Println(strValue)
    } else if intValue, ok := value.(int); ok {
        // Use int value
        fmt.Println(intValue)
    }
}
```

### 2. Performance Considerations

```go
// Pre-define functions for repeated use
var isEven = func(n interface{}) bool {
    return n.(int)%2 == 0
}

numbers := []interface{}{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
evens := arr.Filter(numbers, isEven) // More efficient than inline function

// Reuse compiled regex patterns
var emailRegex = `^[^\s@]+@[^\s@]+\.[^\s@]+$`
func isValidEmail(email string) bool {
    return str.IsMatch(emailRegex, email)
}
```

### 3. Chaining Operations

```go
// Chain multiple array operations
result := arr.
    Map(filteredData, transformFunc).
    Sort(sortFunc).
    Take(10)

// Combine string operations
cleanText := str.
    Trim(input).
    Squish().
    Lower().
    Limit(100, "...", false)
```

### 4. Configuration & Defaults

```go
// Provide sensible defaults
func formatPrice(price float64, currency string) string {
    validCurrencies := []string{"USD", "IDR", "EUR"}
    if !arr.Contains(validCurrencies, []string{currency}, false) {
        currency = "USD"
    }
    
    precision := 2
    return number.Currency(price, currency, &precision, nil)
}
```

---

## Advanced Patterns

### 1. Functional Programming Style

```go
// Pipeline processing
func ProcessUserData(users []map[string]interface{}) []map[string]interface{} {
    pipeline := []func([]map[string]interface{}) []map[string]interface{}{
        func(data []map[string]interface{}) []map[string]interface{} {
            // Filter active users
            filtered := arr.Where(data, func(u interface{}) bool {
                return u.(map[string]interface{})["active"].(bool)
            })
            return filtered.([]map[string]interface{})
        },
        func(data []map[string]interface{}) []map[string]interface{} {
            // Map to clean format
            mapped := arr.Map(data, func(u interface{}) interface{} {
                user := u.(map[string]interface{})
                user["name"] = str.Title(user["name"].(string))
                user["email"] = str.Lower(user["email"].(string))
                return user
            })
            return mapped.([]map[string]interface{})
        },
        func(data []map[string]interface{}) []map[string]interface{} {
            // Sort by name
            sorted := arr.Sort(data, func(a, b interface{}) bool {
                return a.(map[string]interface{})["name"].(string) < 
                       b.(map[string]interface{})["name"].(string)
            })
            return sorted.([]map[string]interface{})
        },
    }
    
    // Execute pipeline
    result := make([]map[string]interface{}, len(users))
    copy(result, users)
    
    for _, step := range pipeline {
        result = step(result)
    }
    
    return result
}
```

### 2. Builder Pattern

```go
type ResponseBuilder struct {
    data map[string]interface{}
}

func NewResponseBuilder() *ResponseBuilder {
    return &ResponseBuilder{
        data: make(map[string]interface{}),
    }
}

func (b *ResponseBuilder) SetStatus(status string) *ResponseBuilder {
    b.data["status"] = str.Lower(status)
    return b
}

func (b *ResponseBuilder) SetMessage(message string) *ResponseBuilder {
    b.data["message"] = str.Title(message)
    return b
}

func (b *ResponseBuilder) SetData(data interface{}) *ResponseBuilder {
    b.data["data"] = data
    return b
}

func (b *ResponseBuilder) SetPagination(total, page, perPage int) *ResponseBuilder {
    b.data["pagination"] = map[string]interface{}{
        "total":     total,
        "page":      page,
        "per_page":  perPage,
        "total_pages": int(math.Ceil(float64(total) / float64(perPage))),
    }
    return b
}

func (b *ResponseBuilder) Build() map[string]interface{} {
    return b.data
}

// Usage
response := NewResponseBuilder().
    SetStatus("success").
    SetMessage("user_created").
    SetData(userData).
    SetPagination(totalUsers, page, perPage).
    Build()
```

### 3. Validation Chain

```go
type ValidationRule struct {
    Field   string
    Valid   func(interface{}) bool
    Message string
}

func ValidateUser(userData map[string]interface{}) []string {
    rules := []ValidationRule{
        {
            Field:   "username",
            Valid:   func(v interface{}) bool { return str.Length(v.(string)) >= 3 },
            Message: "Username must be at least 3 characters",
        },
        {
            Field:   "email",
            Valid:   func(v interface{}) bool { return str.IsMatch(`^[^\s@]+@[^\s@]+\.[^\s@]+$`, v.(string)) },
            Message: "Invalid email format",
        },
        {
            Field:   "age",
            Valid:   func(v interface{}) bool { return v.(int) >= 13 && v.(int) <= 120 },
            Message: "Age must be between 13 and 120",
        },
    }
    
    var errors []string
    for _, rule := range rules {
        value := arr.Get(userData, rule.Field, nil)
        if value != nil && !rule.Valid(value) {
            errors = append(errors, fmt.Sprintf("%s: %s", rule.Field, rule.Message))
        }
    }
    
    return errors
}
```

---

## Tips & Tricks

### 1. Working with JSON

```go
// Parse JSON and use helpers
jsonData := `{"user":{"profile":{"name":"john doe","email":"JOHN@EXAMPLE.COM"}}}`
var data map[string]interface{}
json.Unmarshal([]byte(jsonData), &data)

// Clean and format
name := arr.Get(data, "user.profile.name", "").(string)
cleanName := str.Title(str.Replace("_", " ", name, true))

email := arr.Get(data, "user.profile.email", "").(string)
cleanEmail := str.Lower(str.Trim(email, " "))
```

### 2. URL Generation

```go
func GenerateAPIUrl(baseURL string, resource string, id int, params map[string]interface{}) string {
    // Build path
    path := str.Kebab(resource)
    if id > 0 {
        path = fmt.Sprintf("%s/%d", path, id)
    }
    
    // Add query parameters
    if len(params) > 0 {
        queryParts := make([]string, 0)
        for key, value := range params {
            cleanKey := str.Slug(key, "_", "en", nil)
            queryParts = append(queryParts, fmt.Sprintf("%s=%v", cleanKey, value))
        }
        if len(queryParts) > 0 {
            path = fmt.Sprintf("%s?%s", path, str.Join(queryParts, "&"))
        }
    }
    
    return str.Finish(str.Trim(baseURL, " "), "/") + path
}
```

### 3. Text Processing

```go
func ProcessArticleContent(content string) map[string]interface{} {
    // Clean content
    cleanContent := str.Squish(content)
    
    // Generate excerpt
    excerpt := str.Words(cleanContent, 50, "...")
    
    // Count words and characters
    wordCount := str.WordCount(cleanContent)
    charCount := str.Length(cleanContent)
    
    // Generate slug
    firstLine := str.Before(cleanContent, "\n")
    if firstLine == "" {
        firstLine = str.Limit(cleanContent, 100, "", false)
    }
    slug := str.Slug(firstLine, "-", "en", nil)
    
    return map[string]interface{}{
        "content":    cleanContent,
        "excerpt":    excerpt,
        "word_count": wordCount,
        "char_count": charCount,
        "slug":       slug,
        "reading_time": int(math.Ceil(float64(wordCount) / 200)), // 200 words per minute
    }
}
```

---

## Common Pitfalls & Solutions

### 1. Type Assertions

```go
// ❌ Bad - can panic
value := data["key"].(string)

// ✅ Good - safe type assertion
value, ok := data["key"].(string)
if !ok {
    value = "" // default value
}

// ✅ Good - use Get with default
value := arr.Get(data, "key", "").(string)
```

### 2. Nil Checks

```go
// ❌ Bad - doesn't handle nil
result := arr.Get(data, "nested.key", "default").(string)

// ✅ Good - handle potential nil
result := arr.Get(data, "nested.key", nil)
if result != nil {
    strResult := result.(string)
    // use strResult
}
```

### 3. Performance with Large Arrays

```go
// ❌ Bad - multiple passes through array
filtered := arr.Filter(data, condition)
mapped := arr.Map(filtered, transform)
sorted := arr.Sort(mapped, comparator)

// ✅ Good - single pass when possible
processed := arr.Map(data, func(item interface{}) interface{} {
    if condition(item) {
        return transform(item)
    }
    return nil
})
filtered := arr.Filter(processed, func(item interface{}) bool {
    return item != nil
})
```

---

## Conclusion

Helper-go provides various utility functions that are very useful for Go development. By using these helpers, you can:

- **Reduce boilerplate code** - No need to write utility functions yourself
- **Improve readability** - Code is cleaner and more expressive
- **Save development time** - Focus on business logic
- **Follow best practices** - Functions already follow Go conventions

For complete documentation and latest updates, please visit:
- [GoDoc](https://pkg.go.dev/github.com/rulzi/helper-go)
- [GitHub Repository](https://github.com/rulzi/helper-go)

---

**Happy Coding with Go! 🚀**