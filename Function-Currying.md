**Function Currying** คือเทคนิคการแปลงฟังก์ชันที่รับหลาย parameters พร้อมกัน ให้เป็นชุดของฟังก์ชันที่รับ parameter ทีละตัว

## แนวคิดหลัก

```csharp
// ฟังก์ชันปกติ
int Add(int a, int b, int c) => a + b + c;
Add(1, 2, 3); // 6

// Curried function
Func<int, Func<int, Func<int, int>>> CurriedAdd = 
    a => b => c => a + b + c;
    
CurriedAdd(1)(2)(3); // 6
```

การเรียกใช้แบบ Currying:
```
f(a, b, c)  →  f(a)(b)(c)
```

## ทำไมต้องใช้ Currying?

### 1. **Partial Application** - สร้างฟังก์ชันใหม่จากฟังก์ชันเดิม

```csharp
// สร้าง "add 10" function
var add10 = CurriedAdd(10);
add10(5)(3); // 18

// สร้าง "add 10 and 5" function  
var add10And5 = CurriedAdd(10)(5);
add10And5(3); // 18
```

### 2. **Function Composition** - ประกอบฟังก์ชันเข้าด้วยกัน

### 3. **Reusability** - ลด code ซ้ำซ้อน## การทำงานของ Currying

### แนวคิด

```
ฟังก์ชันปกติ:     f(a, b, c) → result
Curried function: f(a) → g(b) → h(c) → result
```

แต่ละขั้นคืนฟังก์ชันใหม่ที่รอ parameter ถัดไป

### Visualization

```csharp
Func<int, int, int> add = (a, b) => a + b;

// Currying แปลงเป็น:
Func<int, Func<int, int>> curriedAdd = a => b => a + b;

// เมื่อเรียก curriedAdd(5):
var partialAdd = curriedAdd(5);  // คืน: b => 5 + b

// เมื่อเรียก partialAdd(3):
var result = partialAdd(3);      // คำนวณ: 5 + 3 = 8
```

## ข้อดีของ Currying

### 1. **Partial Application**
สร้างฟังก์ชันเฉพาะเจาะจงจากฟังก์ชันทั่วไป

```csharp
// ฟังก์ชันทั่วไป
var multiply = Curry((int a, int b, int c) => a * b * c);

// สร้างฟังก์ชันเฉพาะ
var double = multiply(2);
var triple = multiply(3);
```

### 2. **Configuration/Dependency Injection**
แยก configuration ออกจาก business logic

```csharp
var buildUrl = Curry((string protocol, string domain, string path) 
    => $"{protocol}://{domain}/{path}");

var httpsUrl = buildUrl("https");
var apiUrl = httpsUrl("api.example.com");
```

### 3. **ลด Code ซ้ำซ้อน**
เขียนครั้งเดียว ใช้หลายที่

```csharp
var log = Curry((string level, string category, string message) 
    => $"[{level}] [{category}] {message}");

var logError = log("ERROR");
var logDbError = logError("Database");
```

## ข้อควรระวัง

### 1. **Readability**
Currying อาจทำให้โค้ดอ่านยากขึ้นสำหรับคนที่ไม่คุ้นเคย

```csharp
// อาจสับสน
var result = func(a)(b)(c)(d);

// ชัดเจนกว่า
var step1 = func(a);
var step2 = step1(b);
var step3 = step2(c);
var result = step3(d);
```

### 2. **Performance**
Currying สร้าง intermediate functions ซึ่งมี overhead เล็กน้อย

### 3. **Type Inference**
C# บางครั้งอาจต้องระบุ type ชัดเจน

```csharp
// อาจต้องระบุ type
Func<int, Func<int, int>> curriedAdd = x => y => x + y;
```

## เมื่อไหร่ควรใช้ Currying

✅ **ควรใช้เมื่อ:**
- ต้องการสร้าง specialized functions
- มี configuration ที่ต้องการแยกออก
- ต้องการ partial application
- เขียนโค้ดแบบ functional

❌ **ไม่ควรใช้เมื่อ:**
- ฟังก์ชันเรียบง่าย ไม่ซับซ้อน
- ทีมไม่คุ้นเคยกับ functional programming
- Performance เป็นสิ่งสำคัญมาก
- Code readability สำคัญกว่า flexibility

## Currying vs Partial Application

**Currying**: แปลงฟังก์ชันให้รับ parameter ทีละตัว  
**Partial Application**: กำหนดค่าบาง parameters ไว้ก่อน

```csharp
// Currying - ต้องเรียกทีละ parameter
var curried = Curry((int a, int b, int c) => a + b + c);
curried(1)(2)(3);

// Partial Application - กำหนดบางค่าไว้
var partial = (int a, int b) => Add(1, a, b);
partial(2, 3);
```

Currying เป็นเครื่องมือที่ทรงพลังในการเขียนโค้ดแบบ functional และช่วยเพิ่มความยืดหยุ่นในการนำโค้ดกลับมาใช้ใหม่!

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// ========================================
// Currying Helper Methods
// ========================================

public static class CurryExtensions
{
    // Curry สำหรับ 2 parameters
    public static Func<T1, Func<T2, TResult>> Curry<T1, T2, TResult>(
        this Func<T1, T2, TResult> func)
    {
        return a => b => func(a, b);
    }

    // Curry สำหรับ 3 parameters
    public static Func<T1, Func<T2, Func<T3, TResult>>> Curry<T1, T2, T3, TResult>(
        this Func<T1, T2, T3, TResult> func)
    {
        return a => b => c => func(a, b, c);
    }

    // Curry สำหรับ 4 parameters
    public static Func<T1, Func<T2, Func<T3, Func<T4, TResult>>>> Curry<T1, T2, T3, T4, TResult>(
        this Func<T1, T2, T3, T4, TResult> func)
    {
        return a => b => c => d => func(a, b, c, d);
    }

    // Uncurry - แปลงกลับเป็นฟังก์ชันปกติ
    public static Func<T1, T2, TResult> Uncurry<T1, T2, TResult>(
        this Func<T1, Func<T2, TResult>> func)
    {
        return (a, b) => func(a)(b);
    }

    public static Func<T1, T2, T3, TResult> Uncurry<T1, T2, T3, TResult>(
        this Func<T1, Func<T2, Func<T3, TResult>>> func)
    {
        return (a, b, c) => func(a)(b)(c);
    }
}

// ========================================
// Basic Examples
// ========================================

public class BasicCurryingExamples
{
    public static void Run()
    {
        Console.WriteLine("=== ตัวอย่างที่ 1: Currying พื้นฐาน ===\n");

        // ฟังก์ชันปกติ
        Func<int, int, int> add = (a, b) => a + b;
        Console.WriteLine($"Normal: add(5, 3) = {add(5, 3)}");

        // แปลงเป็น Curried
        var curriedAdd = add.Curry();
        Console.WriteLine($"Curried: curriedAdd(5)(3) = {curriedAdd(5)(3)}");

        // Partial Application
        var add5 = curriedAdd(5);
        Console.WriteLine($"Partial: add5(3) = {add5(3)}");
        Console.WriteLine($"Partial: add5(10) = {add5(10)}");

        Console.WriteLine("\n=== ตัวอย่างที่ 2: Multiply ===\n");

        Func<int, int, int, int> multiply = (a, b, c) => a * b * c;
        var curriedMultiply = multiply.Curry();

        Console.WriteLine($"Normal: multiply(2, 3, 4) = {multiply(2, 3, 4)}");
        Console.WriteLine($"Curried: curriedMultiply(2)(3)(4) = {curriedMultiply(2)(3)(4)}");

        // สร้างฟังก์ชัน "คูณด้วย 2"
        var multiplyBy2 = curriedMultiply(2);
        Console.WriteLine($"multiplyBy2(3)(4) = {multiplyBy2(3)(4)}");

        // สร้างฟังก์ชัน "คูณด้วย 2 และ 3"
        var multiplyBy2And3 = curriedMultiply(2)(3);
        Console.WriteLine($"multiplyBy2And3(4) = {multiplyBy2And3(4)}");
        Console.WriteLine($"multiplyBy2And3(5) = {multiplyBy2And3(5)}");
    }
}

// ========================================
// Practical Examples
// ========================================

public class PracticalCurryingExamples
{
    // ตัวอย่าง: String Operations
    public static void StringOperations()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 3: String Operations ===\n");

        // ฟังก์ชัน Replace
        Func<string, string, string, string> replace = 
            (text, oldValue, newValue) => text.Replace(oldValue, newValue);

        var curriedReplace = replace.Curry();

        // สร้างฟังก์ชันเฉพาะสำหรับแต่ละข้อความ
        var replaceInHello = curriedReplace("Hello World");
        Console.WriteLine($"Original: 'Hello World'");
        Console.WriteLine($"Replace 'Hello' with 'Hi': {replaceInHello("Hello")("Hi")}");
        Console.WriteLine($"Replace 'World' with 'C#': {replaceInHello("World")("C#")}");

        // สร้างฟังก์ชัน "แทนที่ Hello"
        var replaceHello = curriedReplace("Hello, Hello, Hello")("Hello");
        Console.WriteLine($"\nReplace all 'Hello':");
        Console.WriteLine($"  with 'Hi': {replaceHello("Hi")}");
        Console.WriteLine($"  with 'Goodbye': {replaceHello("Goodbye")}");
    }

    // ตัวอย่าง: Filtering
    public static void FilteringOperations()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 4: Filtering with Currying ===\n");

        var numbers = new[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

        // ฟังก์ชัน filter แบบ curried
        Func<Func<int, bool>, IEnumerable<int>, IEnumerable<int>> filter =
            (predicate, list) => list.Where(predicate);

        var curriedFilter = filter.Curry();

        // สร้างฟังก์ชันกรองเลขคู่
        var filterEven = curriedFilter(x => x % 2 == 0);
        Console.WriteLine($"Even numbers: {string.Join(", ", filterEven(numbers))}");

        // สร้างฟังก์ชันกรองเลขคี่
        var filterOdd = curriedFilter(x => x % 2 != 0);
        Console.WriteLine($"Odd numbers: {string.Join(", ", filterOdd(numbers))}");

        // สร้างฟังก์ชันกรองเลขมากกว่า 5
        var filterGreaterThan5 = curriedFilter(x => x > 5);
        Console.WriteLine($"Greater than 5: {string.Join(", ", filterGreaterThan5(numbers))}");
    }

    // ตัวอย่าง: Configuration
    public static void ConfigurationExample()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 5: Configuration with Currying ===\n");

        // ฟังก์ชันสร้าง URL
        Func<string, string, string, string, string> buildUrl =
            (protocol, domain, path, query) => $"{protocol}://{domain}/{path}?{query}";

        var curriedBuildUrl = buildUrl.Curry();

        // สร้างฟังก์ชันสำหรับ HTTPS
        var httpsUrl = curriedBuildUrl("https");
        
        // สร้างฟังก์ชันสำหรับ domain ของเรา
        var myDomainUrl = httpsUrl("api.example.com");
        
        // สร้างฟังก์ชันสำหรับ users endpoint
        var usersUrl = myDomainUrl("users");

        Console.WriteLine($"Get all users: {usersUrl("page=1")}");
        Console.WriteLine($"Search users: {usersUrl("search=john")}");
        Console.WriteLine($"Filter users: {usersUrl("status=active")}");

        // สร้าง products endpoint
        var productsUrl = myDomainUrl("products");
        Console.WriteLine($"Get products: {productsUrl("category=electronics")}");
    }
}

// ========================================
// Advanced Examples
// ========================================

public class AdvancedCurryingExamples
{
    // ตัวอย่าง: Validation
    public static void ValidationExample()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 6: Validation with Currying ===\n");

        // ฟังก์ชัน validate
        Func<string, Func<string, bool>, string, bool> validate =
            (fieldName, validator, value) =>
            {
                var isValid = validator(value);
                if (!isValid)
                    Console.WriteLine($"❌ {fieldName} validation failed");
                else
                    Console.WriteLine($"✅ {fieldName} is valid");
                return isValid;
            };

        var curriedValidate = validate.Curry();

        // สร้าง validators เฉพาะเจาะจง
        var validateEmail = curriedValidate("Email")(email => 
            !string.IsNullOrEmpty(email) && email.Contains("@"));

        var validatePassword = curriedValidate("Password")(pwd => 
            !string.IsNullOrEmpty(pwd) && pwd.Length >= 8);

        var validateAge = curriedValidate("Age")(age => 
            int.TryParse(age, out var a) && a >= 18);

        // ใช้งาน
        validateEmail("test@example.com");
        validateEmail("invalid-email");
        validatePassword("12345");
        validatePassword("SecurePass123");
        validateAge("25");
        validateAge("15");
    }

    // ตัวอย่าง: Logging
    public static void LoggingExample()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 7: Logging with Currying ===\n");

        // ฟังก์ชัน log
        Func<string, string, string, string> log =
            (level, category, message) => 
                $"[{DateTime.Now:HH:mm:ss}] [{level}] [{category}] {message}";

        var curriedLog = log.Curry();

        // สร้าง logger แยกตาม level
        var logError = curriedLog("ERROR");
        var logWarning = curriedLog("WARNING");
        var logInfo = curriedLog("INFO");

        // สร้าง logger แยกตาม category
        var logDatabaseError = logError("Database");
        var logApiError = logError("API");
        var logSecurityWarning = logWarning("Security");

        // ใช้งาน
        Console.WriteLine(logDatabaseError("Connection timeout"));
        Console.WriteLine(logDatabaseError("Query failed"));
        Console.WriteLine(logApiError("Invalid response"));
        Console.WriteLine(logSecurityWarning("Suspicious activity detected"));
        Console.WriteLine(logInfo("Application")("Application started"));
    }

    // ตัวอย่าง: Mathematical Operations
    public static void MathematicalExample()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 8: Mathematical Operations ===\n");

        // ฟังก์ชันคำนวณ
        Func<double, double, double, double, double> calculate =
            (a, b, c, d) => (a + b) * c - d;

        var curriedCalculate = calculate.Curry();

        // สร้างสูตรเฉพาะ
        var formula1 = curriedCalculate(10)(20); // (10 + 20) * c - d
        Console.WriteLine($"Formula (10 + 20) * 2 - 5 = {formula1(2)(5)}");
        Console.WriteLine($"Formula (10 + 20) * 3 - 10 = {formula1(3)(10)}");

        var formula2 = curriedCalculate(5)(15)(2); // (5 + 15) * 2 - d
        Console.WriteLine($"Formula (5 + 15) * 2 - 8 = {formula2(8)}");
        Console.WriteLine($"Formula (5 + 15) * 2 - 12 = {formula2(12)}");
    }
}

// ========================================
// Real-World Example: Discount Calculator
// ========================================

public class DiscountCalculator
{
    public static void Example()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 9: Discount Calculator (Real-World) ===\n");

        // ฟังก์ชันคำนวณราคาหลังหักส่วนลด
        Func<decimal, decimal, decimal, decimal, decimal> calculatePrice =
            (basePrice, discountPercent, taxRate, shippingCost) =>
            {
                var discountedPrice = basePrice * (1 - discountPercent / 100);
                var priceWithTax = discountedPrice * (1 + taxRate / 100);
                return priceWithTax + shippingCost;
            };

        var curriedCalculate = calculatePrice.Curry();

        // สร้างเครื่องคิดราคาสำหรับสินค้า ราคา 1000 บาท
        var product1000 = curriedCalculate(1000m);

        // ส่วนลด 10%
        var with10PercentOff = product1000(10m);

        // VAT 7%
        var with7PercentTax = with10PercentOff(7m);

        // คำนวณราคาสุดท้ายด้วยค่าจัดส่งต่างๆ
        Console.WriteLine($"Price 1000, 10% off, 7% tax:");
        Console.WriteLine($"  Free shipping: {with7PercentTax(0m):C}");
        Console.WriteLine($"  Standard shipping (50฿): {with7PercentTax(50m):C}");
        Console.WriteLine($"  Express shipping (150฿): {with7PercentTax(150m):C}");

        // สร้างเครื่องคิดราคาสำหรับ VIP (ส่วนลด 20%, VAT 7%)
        var vipCalculator = curriedCalculate(1000m)(20m)(7m);
        Console.WriteLine($"\nVIP Price (1000, 20% off, 7% tax, free shipping): {vipCalculator(0m):C}");

        // สร้างเครื่องคิดราคาสำหรับลูกค้าทั่วไป (ส่วนลด 5%, VAT 7%)
        var regularCalculator = curriedCalculate(1000m)(5m)(7m);
        Console.WriteLine($"Regular Price (1000, 5% off, 7% tax, 50฿ shipping): {regularCalculator(50m):C}");
    }
}

// ========================================
// Comparison: Before and After Currying
// ========================================

public class BeforeAfterComparison
{
    public static void Example()
    {
        Console.WriteLine("\n=== ตัวอย่างที่ 10: Before vs After Currying ===\n");

        var users = new[]
        {
            new { Name = "Alice", Age = 25, Country = "USA" },
            new { Name = "Bob", Age = 30, Country = "USA" },
            new { Name = "Charlie", Age = 35, Country = "UK" },
            new { Name = "David", Age = 28, Country = "USA" }
        };

        Console.WriteLine("--- Before Currying (Repetitive) ---");
        var usaUsers1 = users.Where(u => u.Country == "USA");
        Console.WriteLine($"USA users: {string.Join(", ", usaUsers1.Select(u => u.Name))}");

        var usaUsersOver25 = users.Where(u => u.Country == "USA" && u.Age > 25);
        Console.WriteLine($"USA users over 25: {string.Join(", ", usaUsersOver25.Select(u => u.Name))}");

        var usaUsersOver30 = users.Where(u => u.Country == "USA" && u.Age > 30);
        Console.WriteLine($"USA users over 30: {string.Join(", ", usaUsersOver30.Select(u => u.Name))}");

        Console.WriteLine("\n--- After Currying (Reusable) ---");

        // สร้างฟังก์ชัน filter
        Func<string, Func<int, Func<IEnumerable<dynamic>, IEnumerable<dynamic>>>> filterUsers =
            country => minAge => users =>
                users.Where(u => u.Country == country && u.Age > minAge);

        // สร้าง filter สำหรับ USA
        var filterUSA = filterUsers("USA");

        Console.WriteLine($"USA users (age > 0): {string.Join(", ", filterUSA(0)(users).Select(u => u.Name))}");
        Console.WriteLine($"USA users (age > 25): {string.Join(", ", filterUSA(25)(users).Select(u => u.Name))}");
        Console.WriteLine($"USA users (age > 30): {string.Join(", ", filterUSA(30)(users).Select(u => u.Name))}");

        // สร้าง filter สำหรับ UK
        var filterUK = filterUsers("UK");
        Console.WriteLine($"UK users (age > 0): {string.Join(", ", filterUK(0)(users).Select(u => u.Name))}");
    }
}

// ========================================
// Main Program
// ========================================

public class Program
{
    public static void Main()
    {
        BasicCurryingExamples.Run();
        PracticalCurryingExamples.StringOperations();
        PracticalCurryingExamples.FilteringOperations();
        PracticalCurryingExamples.ConfigurationExample();
        AdvancedCurryingExamples.ValidationExample();
        AdvancedCurryingExamples.LoggingExample();
        AdvancedCurryingExamples.MathematicalExample();
        DiscountCalculator.Example();
        BeforeAfterComparison.Example();

        Console.WriteLine("\n=== สรุป ===");
        Console.WriteLine("Currying ช่วยให้:");
        Console.WriteLine("✅ สร้างฟังก์ชันใหม่จากฟังก์ชันเดิม (Partial Application)");
        Console.WriteLine("✅ ลด code ซ้ำซ้อน");
        Console.WriteLine("✅ เพิ่มความยืดหยุ่นและการนำกลับมาใช้ใหม่");
        Console.WriteLine("✅ เขียนโค้ดแบบ functional programming ได้ง่ายขึ้น");
    }
}
```