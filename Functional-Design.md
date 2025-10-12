**Functional Design** คือแนวทางในการออกแบบซอฟต์แวร์ที่เน้นการใช้ **functions (ฟังก์ชัน)** เป็นหน่วยพื้นฐานในการสร้างโปรแกรม โดยมีหลักการสำคัญคือ:

1. **Pure Functions** - ฟังก์ชันที่ไม่มี side effects
2. **Immutability** - ข้อมูลไม่เปลี่ยนแปลงหลังสร้าง
3. **Function Composition** - ประกอบฟังก์ชันเล็กๆ เป็นฟังก์ชันใหญ่
4. **Declarative Style** - บอกว่า "ต้องการอะไร" ไม่ใช่ "ทำอย่างไร"

## 🎯 หลักการสำคัญ

### 1. Pure Functions (ฟังก์ชันบริสุทธิ์)

```csharp
// ❌ Impure Function - มี side effect
public class Calculator
{
    private int total = 0;
    
    public int Add(int value)
    {
        total += value;  // แก้ไข state ภายนอก
        return total;
    }
}

// ✅ Pure Function - ไม่มี side effect
public static class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;  // output ขึ้นกับ input เท่านั้น
    }
}
```

### 2. Immutability (ความไม่เปลี่ยนแปลง)

```csharp
// ❌ Mutable
public class Order
{
    public decimal Total { get; set; }
    
    public void AddDiscount(decimal amount)
    {
        Total -= amount;  // แก้ไขค่าเดิม
    }
}

// ✅ Immutable
public record Order(decimal Total)
{
    public Order AddDiscount(decimal amount)
    {
        return this with { Total = Total - amount };  // สร้าง object ใหม่
    }
}
```

### 3. Function Composition

```csharp
// ✅ Composition - ประกอบฟังก์ชันเล็กๆ
public static class StringTransform
{
    public static string ToUpper(string input) => input.ToUpper();
    public static string Trim(string input) => input.Trim();
    public static string RemoveSpaces(string input) => input.Replace(" ", "");
    
    // Compose functions
    public static string Normalize(string input)
    {
        return RemoveSpaces(Trim(ToUpper(input)));
    }
}

// หรือใช้ Pipe pattern
public static string Pipe(this string input, params Func<string, string>[] functions)
{
    return functions.Aggregate(input, (current, func) => func(current));
}

// Usage
var result = "  hello world  "
    .Pipe(StringTransform.Trim, 
          StringTransform.ToUpper, 
          StringTransform.RemoveSpaces);
// Result: "HELLOWORLD"
```

## 🏗️ ตัวอย่างการออกแบบ

### A. Order Processing System

```csharp
// ========== Value Objects (Immutable) ==========
public record Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException("Currency mismatch");
        return new Money(Amount + other.Amount, Currency);
    }
    
    public Money Multiply(decimal factor)
    {
        return new Money(Amount * factor, Currency);
    }
}

public record OrderItem(string ProductId, int Quantity, Money UnitPrice)
{
    public Money Total => UnitPrice.Multiply(Quantity);
}

public record Order(string Id, IReadOnlyList<OrderItem> Items)
{
    public Money Subtotal => Items
        .Select(item => item.Total)
        .Aggregate((a, b) => a.Add(b));
}

// ========== Pure Functions ==========
public static class OrderFunctions
{
    // Calculate tax
    public static Money CalculateTax(Money amount, decimal taxRate)
    {
        return amount.Multiply(taxRate);
    }
    
    // Apply discount
    public static Money ApplyDiscount(Money amount, decimal discountPercent)
    {
        var discount = amount.Multiply(discountPercent / 100);
        return new Money(amount.Amount - discount.Amount, amount.Currency);
    }
    
    // Calculate final total
    public static Money CalculateTotal(Order order, decimal taxRate, decimal discountPercent)
    {
        var subtotal = order.Subtotal;
        var afterDiscount = ApplyDiscount(subtotal, discountPercent);
        var tax = CalculateTax(afterDiscount, taxRate);
        return afterDiscount.Add(tax);
    }
}

// ========== Usage ==========
var order = new Order(
    "ORD-001",
    new List<OrderItem>
    {
        new("PROD-1", 2, new Money(100, "USD")),
        new("PROD-2", 1, new Money(50, "USD"))
    }
);

var total = OrderFunctions.CalculateTotal(order, taxRate: 0.07m, discountPercent: 10m);
Console.WriteLine($"Total: {total.Amount} {total.Currency}");
```

### B. Data Pipeline with Function Composition

```csharp
// ========== Pure Functions ==========
public static class DataPipeline
{
    // Filter functions
    public static IEnumerable<T> Where<T>(
        this IEnumerable<T> source, 
        Func<T, bool> predicate)
    {
        return source.Where(predicate);
    }
    
    // Transform functions
    public static IEnumerable<TResult> Map<T, TResult>(
        this IEnumerable<T> source, 
        Func<T, TResult> selector)
    {
        return source.Select(selector);
    }
    
    // Aggregate functions
    public static TResult Reduce<T, TResult>(
        this IEnumerable<T> source, 
        TResult seed, 
        Func<TResult, T, TResult> func)
    {
        return source.Aggregate(seed, func);
    }
}

// ========== Domain Functions ==========
public record Product(string Id, string Name, decimal Price, string Category);

public static class ProductFunctions
{
    public static bool IsExpensive(Product product) => product.Price > 1000;
    
    public static bool IsElectronics(Product product) => 
        product.Category == "Electronics";
    
    public static decimal GetPrice(Product product) => product.Price;
    
    public static Product ApplyDiscount(Product product, decimal percent)
    {
        return product with 
        { 
            Price = product.Price * (1 - percent / 100) 
        };
    }
}

// ========== Usage: Compose pipeline ==========
var products = new List<Product>
{
    new("P1", "Laptop", 1500, "Electronics"),
    new("P2", "Mouse", 25, "Electronics"),
    new("P3", "Desk", 800, "Furniture"),
    new("P4", "Monitor", 1200, "Electronics")
};

// Functional pipeline
var result = products
    .Where(ProductFunctions.IsElectronics)
    .Where(ProductFunctions.IsExpensive)
    .Map(p => ProductFunctions.ApplyDiscount(p, 10))
    .Map(ProductFunctions.GetPrice)
    .Reduce(0m, (sum, price) => sum + price);

Console.WriteLine($"Total: {result}");
```

## 🆚 เปรียบเทียบกับ OOP Design

### Object-Oriented Design
```csharp
// OOP Style
public class ShoppingCart
{
    private List<CartItem> _items = new();
    private decimal _discountPercent = 0;
    
    public void AddItem(CartItem item)
    {
        _items.Add(item);
    }
    
    public void ApplyDiscount(decimal percent)
    {
        _discountPercent = percent;
    }
    
    public decimal GetTotal()
    {
        var subtotal = _items.Sum(i => i.Price * i.Quantity);
        return subtotal * (1 - _discountPercent / 100);
    }
}
```

### Functional Design
```csharp
// Functional Style
public record CartItem(string ProductId, decimal Price, int Quantity);
public record ShoppingCart(IReadOnlyList<CartItem> Items);

public static class CartFunctions
{
    public static ShoppingCart AddItem(ShoppingCart cart, CartItem item)
    {
        var newItems = cart.Items.Append(item).ToList();
        return new ShoppingCart(newItems);
    }
    
    public static decimal CalculateSubtotal(ShoppingCart cart)
    {
        return cart.Items.Sum(i => i.Price * i.Quantity);
    }
    
    public static decimal ApplyDiscount(decimal amount, decimal percent)
    {
        return amount * (1 - percent / 100);
    }
    
    public static decimal CalculateTotal(ShoppingCart cart, decimal discountPercent)
    {
        var subtotal = CalculateSubtotal(cart);
        return ApplyDiscount(subtotal, discountPercent);
    }
}
```

## ✅ ข้อดี

1. **ง่ายต่อการทดสอบ** - Pure functions ทดสอบง่าย
2. **ไม่มี Side Effects** - คาดการณ์ได้ง่าย
3. **Parallel Processing** - ทำงานแบบขนานได้ง่าย
4. **Debugging ง่าย** - ไม่มี hidden state
5. **Reusable** - ฟังก์ชันใช้ซ้ำได้ง่าย
6. **Composable** - ประกอบกันได้ง่าย

## ❌ ข้อเสีย

1. **Learning Curve** - ต้องเปลี่ยนวิธีคิด
2. **Performance** - การสร้าง object ใหม่อาจช้า
3. **Memory** - Immutable data ใช้ memory มากกว่า
4. **Not Natural** - บางปัญหาเหมาะกับ OOP มากกว่า

## 🎯 เมื่อไหร่ควรใช้

### ✅ เหมาะกับ:
- **Data Transformation** - ETL, data pipeline
- **Business Logic** - การคำนวณที่ซับซ้อน
- **Concurrent Processing** - ทำงานแบบขนาน
- **Mathematical Operations** - คำนวณทางคณิตศาสตร์
- **Stateless Operations** - API endpoints, pure functions

### ❌ ไม่เหมาะกับ:
- **UI State Management** - state เปลี่ยนบ่อย
- **I/O Operations** - มี side effects ตามธรรมชาติ
- **Game Development** - ต้องการ mutable state
- **Real-time Systems** - ต้องการ performance สูง

## 🛠️ ภาษาที่รองรับ

- **Pure Functional**: Haskell, Elm, PureScript
- **Functional-First**: F#, OCaml, Scala
- **Multi-Paradigm**: C#, JavaScript/TypeScript, Python, Kotlin

## 📚 Patterns ที่เกี่ยวข้อง

1. **[Railway-Oriented Programming](https://github.com/chavp/MySoftwareArchitecture/wiki/Railway%E2%80%90Oriented-Programming)** - จัดการ error แบบ functional
2. **[Maybe/Option Pattern](https://github.com/chavp/MySoftwareArchitecture/wiki/Maybe-Option-Pattern)** - จัดการ null แบบปลอดภัย
3. **[Either Pattern](https://github.com/chavp/MySoftwareArchitecture/wiki/Either-Pattern)** - จัดการ success/failure
4. **[Function Currying](https://github.com/chavp/MySoftwareArchitecture/wiki/Function-Currying)** - แปลงฟังก์ชันหลาย parameter เป็นชุดฟังก์ชัน
5. **[Higher-Order Functions](https://github.com/chavp/MySoftwareArchitecture/wiki/Higher%E2%80%90Order-Functions)** - ฟังก์ชันที่รับหรือคืนฟังก์ชัน

---

**สรุป:** Functional Design เป็นแนวทางที่เน้นใช้ pure functions, immutability และ composition เพื่อสร้างโค้ดที่คาดการณ์ได้ ทดสอบง่าย และบำรุงรักษาง่าย เหมาะกับงานที่เกี่ยวกับการแปลงข้อมูลและ business logic ที่ซับซ้อน