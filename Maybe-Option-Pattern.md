**Maybe/Option Pattern** เป็นรูปแบบการจัดการค่าที่อาจมีหรือไม่มีอย่างปลอดภัย โดยไม่ต้องพึ่งพา `null` ซึ่งมักเป็นสาเหตุของ `NullReferenceException`

## ปัญหาของการใช้ null

```csharp
// แบบเดิมที่มีปัญหา
public User FindUserById(int id)
{
    var user = database.Users.FirstOrDefault(u => u.Id == id);
    return user; // อาจเป็น null
}

// เมื่อใช้งาน
var user = FindUserById(123);
Console.WriteLine(user.Name); // อาจเกิด NullReferenceException!
```

## การสร้าง Maybe/Option Type## ข้อดีของ Maybe Pattern

### 1. **ปลอดภัยจาก Null Reference**
- บังคับให้จัดการกรณีไม่มีค่าอย่างชัดเจน
- ลด `NullReferenceException`

### 2. **โค้ดชัดเจนขึ้น**
```csharp
// ชัดเจนว่าอาจไม่มีค่า
public Maybe<User> FindUser(int id);

// ไม่ชัดเจนว่าอาจเป็น null
public User FindUser(int id);
```

### 3. **Functional Chaining**
```csharp
var result = repo.FindById(1)
    .Map(u => u.Email)
    .Map(e => e.ToUpper())
    .Filter(e => e.Contains("@"))
    .GetOrElse("INVALID");
```

### 4. **Type Safety**
- Compiler ช่วยตรวจสอบ
- ป้องกันการลืมตรวจสอบ null

## เมื่อไหร่ควรใช้

✅ **ควรใช้เมื่อ:**
- ฟังก์ชันอาจไม่มีค่าคืน (เช่น การค้นหา)
- ต้องการ chain operations
- ต้องการความปลอดภัยจาก null

❌ **ไม่ควรใช้เมื่อ:**
- ค่าต้องมีเสมอ
- ใช้ร่วมกับ API ภายนอกที่ไม่รองรับ
- ทีมไม่คุ้นเคยกับ functional patterns

## ทางเลือกใน C#

C# มีทางเลือกอื่นที่คล้ายกัน:
- **Nullable Reference Types** (C# 8+): `string?`
- **Nullable Value Types**: `int?`
- **LanguageExt Library**: มี `Option<T>` ที่สมบูรณ์

Maybe Pattern เป็นเครื่องมือที่ทรงพลังสำหรับการเขียนโค้ดที่ปลอดภัยและบำรุงรักษาง่ายขึ้น!

***

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// ========================================
// Maybe/Option Type Implementation
// ========================================

public readonly struct Maybe<T>
{
    private readonly T _value;
    private readonly bool _hasValue;

    // Constructor สำหรับกรณีมีค่า
    private Maybe(T value)
    {
        _value = value;
        _hasValue = true;
    }

    // Constructor สำหรับกรณีไม่มีค่า
    private Maybe()
    {
        _value = default;
        _hasValue = false;
    }

    // Static factory methods
    public static Maybe<T> Some(T value)
    {
        if (value == null)
            throw new ArgumentNullException(nameof(value));
        return new Maybe<T>(value);
    }

    public static Maybe<T> None() => new Maybe<T>();

    // Properties
    public bool HasValue => _hasValue;
    public bool IsNone => !_hasValue;

    // ดึงค่าออกมา (unsafe - ควรใช้เฉพาะเมื่อแน่ใจว่ามีค่า)
    public T Value
    {
        get
        {
            if (!_hasValue)
                throw new InvalidOperationException("Maybe does not have a value");
            return _value;
        }
    }

    // ========================================
    // Core Methods
    // ========================================

    // Map: แปลงค่าภายใน Maybe
    public Maybe<TResult> Map<TResult>(Func<T, TResult> mapper)
    {
        if (!_hasValue)
            return Maybe<TResult>.None();
        
        var result = mapper(_value);
        return result != null 
            ? Maybe<TResult>.Some(result) 
            : Maybe<TResult>.None();
    }

    // Bind (FlatMap): ใช้เมื่อ mapper คืน Maybe
    public Maybe<TResult> Bind<TResult>(Func<T, Maybe<TResult>> binder)
    {
        return _hasValue ? binder(_value) : Maybe<TResult>.None();
    }

    // Match: จัดการทั้งสองกรณี
    public TResult Match<TResult>(Func<T, TResult> some, Func<TResult> none)
    {
        return _hasValue ? some(_value) : none();
    }

    // GetOrElse: คืนค่าหรือค่า default
    public T GetOrElse(T defaultValue)
    {
        return _hasValue ? _value : defaultValue;
    }

    // GetOrElse with lazy evaluation
    public T GetOrElse(Func<T> defaultValueFactory)
    {
        return _hasValue ? _value : defaultValueFactory();
    }

    // Do: ทำอะไรบางอย่างถ้ามีค่า
    public Maybe<T> Do(Action<T> action)
    {
        if (_hasValue)
            action(_value);
        return this;
    }

    // Filter: กรองค่าตามเงื่อนไข
    public Maybe<T> Filter(Func<T, bool> predicate)
    {
        if (!_hasValue)
            return this;
        
        return predicate(_value) ? this : Maybe<T>.None();
    }

    // Implicit conversion จาก T
    public static implicit operator Maybe<T>(T value)
    {
        return value != null ? Some(value) : None();
    }

    public override string ToString()
    {
        return _hasValue ? $"Some({_value})" : "None";
    }
}

// ========================================
// Extension Methods สำหรับความสะดวก
// ========================================

public static class MaybeExtensions
{
    // แปลง nullable เป็น Maybe
    public static Maybe<T> ToMaybe<T>(this T value)
    {
        return value != null ? Maybe<T>.Some(value) : Maybe<T>.None();
    }

    // สำหรับ IEnumerable
    public static Maybe<T> FirstOrNone<T>(this IEnumerable<T> source)
    {
        var first = source.FirstOrDefault();
        return first != null ? Maybe<T>.Some(first) : Maybe<T>.None();
    }

    public static Maybe<T> FirstOrNone<T>(this IEnumerable<T> source, Func<T, bool> predicate)
    {
        var first = source.FirstOrDefault(predicate);
        return first != null ? Maybe<T>.Some(first) : Maybe<T>.None();
    }
}

// ========================================
// ตัวอย่างการใช้งาน
// ========================================

public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public int? Age { get; set; }
}

public class UserRepository
{
    private List<User> _users = new List<User>
    {
        new User { Id = 1, Name = "Alice", Email = "alice@example.com", Age = 25 },
        new User { Id = 2, Name = "Bob", Email = "bob@example.com", Age = null },
        new User { Id = 3, Name = "Charlie", Email = "charlie@example.com", Age = 30 }
    };

    // คืน Maybe แทน null
    public Maybe<User> FindById(int id)
    {
        return _users.FirstOrNone(u => u.Id == id);
    }

    public Maybe<User> FindByEmail(string email)
    {
        return _users.FirstOrNone(u => u.Email == email);
    }
}

public class Program
{
    public static void Main()
    {
        var repo = new UserRepository();

        Console.WriteLine("=== ตัวอย่างที่ 1: การใช้งานพื้นฐาน ===\n");
        
        // หาผู้ใช้ที่มีอยู่
        var user1 = repo.FindById(1);
        Console.WriteLine($"User 1: {user1}"); // Some(User)
        
        // หาผู้ใช้ที่ไม่มี
        var user999 = repo.FindById(999);
        Console.WriteLine($"User 999: {user999}"); // None
        
        Console.WriteLine("\n=== ตัวอย่างที่ 2: GetOrElse ===\n");
        
        var name1 = repo.FindById(1)
            .Map(u => u.Name)
            .GetOrElse("Unknown");
        Console.WriteLine($"Name: {name1}"); // Alice
        
        var name999 = repo.FindById(999)
            .Map(u => u.Name)
            .GetOrElse("Unknown");
        Console.WriteLine($"Name: {name999}"); // Unknown
        
        Console.WriteLine("\n=== ตัวอย่างที่ 3: Map และ Chain ===\n");
        
        var emailUpper = repo.FindById(1)
            .Map(u => u.Email)
            .Map(e => e.ToUpper())
            .GetOrElse("NO EMAIL");
        Console.WriteLine($"Email (uppercase): {emailUpper}");
        
        Console.WriteLine("\n=== ตัวอย่างที่ 4: Match Pattern ===\n");
        
        var message = repo.FindById(2).Match(
            some: u => $"Found user: {u.Name} ({u.Email})",
            none: () => "User not found"
        );
        Console.WriteLine(message);
        
        Console.WriteLine("\n=== ตัวอย่างที่ 5: Do (Side Effects) ===\n");
        
        repo.FindById(3)
            .Do(u => Console.WriteLine($"Processing user: {u.Name}"))
            .Map(u => u.Email)
            .Do(e => Console.WriteLine($"Email: {e}"));
        
        Console.WriteLine("\n=== ตัวอย่างที่ 6: Filter ===\n");
        
        var adultUser = repo.FindById(1)
            .Filter(u => u.Age.HasValue && u.Age.Value >= 18)
            .Match(
                some: u => $"{u.Name} is an adult",
                none: () => "Not an adult or user not found"
            );
        Console.WriteLine(adultUser);
        
        Console.WriteLine("\n=== ตัวอย่างที่ 7: Bind (FlatMap) ===\n");
        
        // ต่อ Maybe หลายชั้น
        var userEmail = Maybe<string>.Some("alice@example.com")
            .Bind(email => repo.FindByEmail(email))
            .Map(u => u.Name)
            .GetOrElse("Not found");
        Console.WriteLine($"User by email: {userEmail}");
        
        Console.WriteLine("\n=== ตัวอย่างที่ 8: Complex Chain ===\n");
        
        var result = repo.FindById(1)
            .Filter(u => u.Age.HasValue)
            .Map(u => new { u.Name, Age = u.Age.Value })
            .Map(x => $"{x.Name} is {x.Age} years old")
            .Do(msg => Console.WriteLine($"Message: {msg}"))
            .Map(msg => msg.Length)
            .Match(
                some: len => $"Message length: {len}",
                none: () => "No message"
            );
        Console.WriteLine(result);

        Console.WriteLine("\n=== ตัวอย่างที่ 9: การจัดการ null ที่ซับซ้อน ===\n");
        
        // แบบเดิม (อาจเกิด NullReferenceException)
        // var age = repo.FindById(2)?.Age?.ToString() ?? "Unknown";
        
        // แบบใช้ Maybe (ปลอดภัย)
        var age = repo.FindById(2)
            .Bind(u => u.Age.HasValue 
                ? Maybe<int>.Some(u.Age.Value) 
                : Maybe<int>.None())
            .Map(a => a.ToString())
            .GetOrElse("Unknown");
        Console.WriteLine($"Age: {age}");
    }
}
```