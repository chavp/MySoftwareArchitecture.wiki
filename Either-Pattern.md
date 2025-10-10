**Either Pattern** เป็นรูปแบบการจัดการผลลัพธ์ที่มี 2 ทางเลือก: **สำเร็จ (Right)** หรือ **ล้มเหลว (Left)** โดยไม่ต้องใช้ exceptions ทำให้เราสามารถบอกสาเหตุของความล้มเหลวได้อย่างชัดเจน

## ปัญหาของการใช้ Exceptions

```csharp
// แบบเดิมที่มีปัญหา
public User GetUserById(int id)
{
    var user = database.Users.Find(id);
    if (user == null)
        throw new UserNotFoundException($"User {id} not found");
    
    if (!user.IsActive)
        throw new UserInactiveException("User is inactive");
    
    return user;
}

// เมื่อใช้งาน - ต้อง try-catch ทุกที่
try
{
    var user = GetUserById(123);
    Console.WriteLine(user.Name);
}
catch (UserNotFoundException ex) { /* ... */ }
catch (UserInactiveException ex) { /* ... */ }
catch (Exception ex) { /* ... */ }
```

## การสร้าง Either Type## Railway Oriented Programming

Either Pattern ช่วยให้เราสร้าง "Railway" ของการทำงานที่ปลอดภัย:

```
Success Track:  ──[Step1]──[Step2]──[Step3]──✅
                     ↓         ↓         ↓
Failure Track:  ────[Error]──[Error]──[Error]──❌
```

```csharp
// ถ้า step ใดล้มเหลว จะข้ามไปที่ failure track
var result = GetUser(id)
    .Bind(ValidateUser)      // ถ้าล้มเหลวไปที่ failure track
    .Bind(ProcessPayment)    // ข้ามถ้าอยู่ใน failure track แล้ว
    .Bind(SendEmail)         // ข้ามถ้าอยู่ใน failure track แล้ว
    .Match(
        failure: err => $"Failed: {err}",
        success: val => $"Success: {val}"
    );
```

## เปรียบเทียบกับวิธีอื่น

### 1. **Either vs Exceptions**

```csharp
// Exceptions (ไม่ชัดเจน, มี overhead)
public User GetUser(int id)
{
    if (!exists) throw new NotFoundException();
    if (!active) throw new InactiveException();
    return user;
}

// Either (ชัดเจน, type-safe)
public Either<string, User> GetUser(int id)
{
    if (!exists) return "Not found";
    if (!active) return "Inactive";
    return user;
}
```

### 2. **Either vs Nullable**

```csharp
// Nullable (ไม่บอกสาเหตุ)
public User? GetUser(int id); // null = ทำไม?

// Either (บอกสาเหตุชัดเจน)
public Either<string, User> GetUser(int id); // Left = เพราะอะไร
```

### 3. **Either vs Tuple**

```csharp
// Tuple (ไม่บังคับให้ตรวจสอบ)
public (bool success, string error, User user) GetUser(int id);
var result = GetUser(1);
var name = result.user.Name; // อาจเกิด NullReferenceException!

// Either (บังคับให้ตรวจสอบ)
public Either<string, User> GetUser(int id);
var result = GetUser(1);
// ต้อง Match หรือ Map ก่อนเข้าถึงค่า
```

## ข้อดีของ Either Pattern

✅ **Type Safety** - Compiler บังคับให้จัดการ error  
✅ **ชัดเจน** - บอกได้ว่ามีโอกาสล้มเหลว  
✅ **มีข้อมูล Error** - บอกสาเหตุได้ชัดเจน  
✅ **Composable** - Chain operations ได้  
✅ **ไม่มี Exception Overhead** - ประสิทธิภาพดีกว่า  
✅ **Functional Style** - เขียนโค้ดสะอาดขึ้น

## ข้อจำกัด

❌ **Learning Curve** - ต้องเรียนรู้ functional concepts  
❌ **Verbose** - อาจยาวกว่า try-catch ในบางกรณี  
❌ **ไม่ใช่ Standard** - C# ไม่มี built-in (ต้องสร้างเอง)  
❌ **Integration** - ยากกับ code ที่ใช้ exceptions

## Libraries ที่มี Either/Result

- **LanguageExt** - `Either<L, R>`, `Validation<FAIL, SUCCESS>`
- **CSharpFunctionalExtensions** - `Result<T>`, `Result<T, E>`
- **ErrorOr** - `ErrorOr<T>`
- **OneOf** - discriminated unions

Either Pattern เป็นเครื่องมือที่ทรงพลังสำหรับการเขียน error handling แบบ functional ที่ปลอดภัยและชัดเจน!

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// ========================================
// Either Type Implementation
// ========================================

public readonly struct Either<TLeft, TRight>
{
    private readonly TLeft _left;
    private readonly TRight _right;
    private readonly bool _isRight;

    // Private constructors
    private Either(TLeft left)
    {
        _left = left;
        _right = default;
        _isRight = false;
    }

    private Either(TRight right)
    {
        _left = default;
        _right = right;
        _isRight = true;
    }

    // Static factory methods
    public static Either<TLeft, TRight> Left(TLeft value) => new Either<TLeft, TRight>(value);
    public static Either<TLeft, TRight> Right(TRight value) => new Either<TLeft, TRight>(value);

    // Properties
    public bool IsLeft => !_isRight;
    public bool IsRight => _isRight;

    // ========================================
    // Core Methods
    // ========================================

    // Match: จัดการทั้งสองกรณี
    public TResult Match<TResult>(
        Func<TLeft, TResult> left,
        Func<TRight, TResult> right)
    {
        return _isRight ? right(_right) : left(_left);
    }

    // Match แบบ void
    public void Match(Action<TLeft> left, Action<TRight> right)
    {
        if (_isRight)
            right(_right);
        else
            left(_left);
    }

    // Map: แปลงค่า Right (ไม่กระทบ Left)
    public Either<TLeft, TResult> Map<TResult>(Func<TRight, TResult> mapper)
    {
        return _isRight
            ? Either<TLeft, TResult>.Right(mapper(_right))
            : Either<TLeft, TResult>.Left(_left);
    }

    // MapLeft: แปลงค่า Left (ไม่กระทบ Right)
    public Either<TResult, TRight> MapLeft<TResult>(Func<TLeft, TResult> mapper)
    {
        return _isRight
            ? Either<TResult, TRight>.Right(_right)
            : Either<TResult, TRight>.Left(mapper(_left));
    }

    // Bind (FlatMap): ใช้เมื่อ mapper คืน Either
    public Either<TLeft, TResult> Bind<TResult>(Func<TRight, Either<TLeft, TResult>> binder)
    {
        return _isRight ? binder(_right) : Either<TLeft, TResult>.Left(_left);
    }

    // Do: ทำอะไรบางอย่างกับ Right
    public Either<TLeft, TRight> Do(Action<TRight> action)
    {
        if (_isRight)
            action(_right);
        return this;
    }

    // DoLeft: ทำอะไรบางอย่างกับ Left
    public Either<TLeft, TRight> DoLeft(Action<TLeft> action)
    {
        if (!_isRight)
            action(_left);
        return this;
    }

    // GetRightOrDefault: ดึงค่า Right หรือคืน default
    public TRight GetRightOrDefault(TRight defaultValue = default)
    {
        return _isRight ? _right : defaultValue;
    }

    // GetLeftOrDefault: ดึงค่า Left หรือคืน default
    public TLeft GetLeftOrDefault(TLeft defaultValue = default)
    {
        return !_isRight ? _left : defaultValue;
    }

    // Implicit conversions
    public static implicit operator Either<TLeft, TRight>(TLeft left) => Left(left);
    public static implicit operator Either<TLeft, TRight>(TRight right) => Right(right);

    public override string ToString()
    {
        return _isRight ? $"Right({_right})" : $"Left({_left})";
    }
}

// ========================================
// Result Type (Specialized Either for errors)
// ========================================

// Result<T> เป็น Either<string, T> แบบเฉพาะเจาะจง
public readonly struct Result<T>
{
    private readonly Either<string, T> _either;

    private Result(Either<string, T> either)
    {
        _either = either;
    }

    public static Result<T> Success(T value) => new Result<T>(Either<string, T>.Right(value));
    public static Result<T> Failure(string error) => new Result<T>(Either<string, T>.Left(error));

    public bool IsSuccess => _either.IsRight;
    public bool IsFailure => _either.IsLeft;

    public TResult Match<TResult>(Func<string, TResult> failure, Func<T, TResult> success)
        => _either.Match(failure, success);

    public void Match(Action<string> failure, Action<T> success)
        => _either.Match(failure, success);

    public Result<TResult> Map<TResult>(Func<T, TResult> mapper)
        => new Result<TResult>(_either.Map(mapper));

    public Result<TResult> Bind<TResult>(Func<T, Result<TResult>> binder)
    {
        return _either.Match(
            left: error => Result<TResult>.Failure(error),
            right: value => binder(value)
        );
    }

    public Result<T> Do(Action<T> action)
    {
        _either.Do(action);
        return this;
    }

    public T GetOrDefault(T defaultValue = default)
        => _either.GetRightOrDefault(defaultValue);

    public T GetOrThrow()
        => _either.Match(
            left: error => throw new InvalidOperationException(error),
            right: value => value
        );

    public static implicit operator Result<T>(T value) => Success(value);
    public static implicit operator Result<T>(string error) => Failure(error);

    public override string ToString() => _either.ToString();
}

// ========================================
// Domain Models
// ========================================

public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public bool IsActive { get; set; }
    public decimal Balance { get; set; }
}

public class ValidationError
{
    public string Field { get; set; }
    public string Message { get; set; }

    public ValidationError(string field, string message)
    {
        Field = field;
        Message = message;
    }

    public override string ToString() => $"{Field}: {Message}";
}

// ========================================
// Service Examples
// ========================================

public class UserService
{
    private List<User> _users = new List<User>
    {
        new User { Id = 1, Name = "Alice", Email = "alice@example.com", IsActive = true, Balance = 1000 },
        new User { Id = 2, Name = "Bob", Email = "bob@example.com", IsActive = false, Balance = 500 },
        new User { Id = 3, Name = "Charlie", Email = "charlie@example.com", IsActive = true, Balance = 0 }
    };

    // ใช้ Either<string, User>
    public Either<string, User> GetUserById(int id)
    {
        var user = _users.FirstOrDefault(u => u.Id == id);
        
        if (user == null)
            return Either<string, User>.Left($"User with ID {id} not found");
        
        if (!user.IsActive)
            return Either<string, User>.Left($"User {user.Name} is inactive");
        
        return Either<string, User>.Right(user);
    }

    // ใช้ Result<T>
    public Result<User> GetUserByIdResult(int id)
    {
        var user = _users.FirstOrDefault(u => u.Id == id);
        
        if (user == null)
            return Result<User>.Failure($"User with ID {id} not found");
        
        if (!user.IsActive)
            return Result<User>.Failure($"User {user.Name} is inactive");
        
        return Result<User>.Success(user);
    }

    // Railway Oriented Programming
    public Result<decimal> TransferMoney(int fromId, int toId, decimal amount)
    {
        return GetUserByIdResult(fromId)
            .Bind(from => ValidateBalance(from, amount))
            .Bind(from => GetUserByIdResult(toId).Map(to => (from, to)))
            .Map(tuple => PerformTransfer(tuple.from, tuple.to, amount));
    }

    private Result<User> ValidateBalance(User user, decimal amount)
    {
        if (user.Balance < amount)
            return Result<User>.Failure($"Insufficient balance. Required: {amount}, Available: {user.Balance}");
        
        return Result<User>.Success(user);
    }

    private decimal PerformTransfer(User from, User to, decimal amount)
    {
        from.Balance -= amount;
        to.Balance += amount;
        return amount;
    }
}

public class ValidationService
{
    // ใช้ Either กับ custom error type
    public Either<ValidationError, string> ValidateEmail(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return Either<ValidationError, string>.Left(
                new ValidationError("Email", "Email is required"));
        
        if (!email.Contains("@"))
            return Either<ValidationError, string>.Left(
                new ValidationError("Email", "Invalid email format"));
        
        return Either<ValidationError, string>.Right(email);
    }

    public Either<ValidationError, int> ValidateAge(int age)
    {
        if (age < 0)
            return Either<ValidationError, int>.Left(
                new ValidationError("Age", "Age cannot be negative"));
        
        if (age > 150)
            return Either<ValidationError, int>.Left(
                new ValidationError("Age", "Age is unrealistic"));
        
        return Either<ValidationError, int>.Right(age);
    }
}

// ========================================
// Program Examples
// ========================================

public class Program
{
    public static void Main()
    {
        var userService = new UserService();
        var validationService = new ValidationService();

        Console.WriteLine("=== ตัวอย่างที่ 1: Either พื้นฐาน ===\n");
        
        var result1 = userService.GetUserById(1);
        result1.Match(
            left: error => Console.WriteLine($"❌ Error: {error}"),
            right: user => Console.WriteLine($"✅ Found: {user.Name}")
        );

        var result2 = userService.GetUserById(999);
        result2.Match(
            left: error => Console.WriteLine($"❌ Error: {error}"),
            right: user => Console.WriteLine($"✅ Found: {user.Name}")
        );

        Console.WriteLine("\n=== ตัวอย่างที่ 2: Map และ Chain ===\n");

        var emailResult = userService.GetUserById(1)
            .Map(u => u.Email)
            .Map(e => e.ToUpper())
            .Match(
                left: error => $"Failed: {error}",
                right: email => $"Email: {email}"
            );
        Console.WriteLine(emailResult);

        Console.WriteLine("\n=== ตัวอย่างที่ 3: Result Type ===\n");

        var user1 = userService.GetUserByIdResult(1);
        user1.Match(
            failure: err => Console.WriteLine($"❌ {err}"),
            success: u => Console.WriteLine($"✅ User: {u.Name}, Balance: {u.Balance:C}")
        );

        var user2 = userService.GetUserByIdResult(2); // Inactive user
        user2.Match(
            failure: err => Console.WriteLine($"❌ {err}"),
            success: u => Console.WriteLine($"✅ User: {u.Name}")
        );

        Console.WriteLine("\n=== ตัวอย่างที่ 4: Do (Side Effects) ===\n");

        userService.GetUserByIdResult(1)
            .Do(u => Console.WriteLine($"Processing user: {u.Name}"))
            .Map(u => u.Balance)
            .Do(b => Console.WriteLine($"Balance: {b:C}"))
            .Match(
                failure: err => Console.WriteLine($"Failed: {err}"),
                success: b => Console.WriteLine($"Final balance: {b:C}")
            );

        Console.WriteLine("\n=== ตัวอย่างที่ 5: Validation ===\n");

        var email1 = validationService.ValidateEmail("test@example.com");
        email1.Match(
            left: err => Console.WriteLine($"❌ {err}"),
            right: email => Console.WriteLine($"✅ Valid email: {email}")
        );

        var email2 = validationService.ValidateEmail("invalid-email");
        email2.Match(
            left: err => Console.WriteLine($"❌ {err}"),
            right: email => Console.WriteLine($"✅ Valid email: {email}")
        );

        var age1 = validationService.ValidateAge(25);
        age1.Match(
            left: err => Console.WriteLine($"❌ {err}"),
            right: age => Console.WriteLine($"✅ Valid age: {age}")
        );

        var age2 = validationService.ValidateAge(-5);
        age2.Match(
            left: err => Console.WriteLine($"❌ {err}"),
            right: age => Console.WriteLine($"✅ Valid age: {age}")
        );

        Console.WriteLine("\n=== ตัวอย่างที่ 6: Railway Oriented Programming ===\n");

        // Transfer ที่สำเร็จ
        var transfer1 = userService.TransferMoney(1, 3, 100);
        transfer1.Match(
            failure: err => Console.WriteLine($"❌ Transfer failed: {err}"),
            success: amount => Console.WriteLine($"✅ Transferred: {amount:C}")
        );

        // Transfer ที่ล้มเหลว (insufficient balance)
        var transfer2 = userService.TransferMoney(3, 1, 1000);
        transfer2.Match(
            failure: err => Console.WriteLine($"❌ Transfer failed: {err}"),
            success: amount => Console.WriteLine($"✅ Transferred: {amount:C}")
        );

        // Transfer ที่ล้มเหลว (inactive user)
        var transfer3 = userService.TransferMoney(1, 2, 100);
        transfer3.Match(
            failure: err => Console.WriteLine($"❌ Transfer failed: {err}"),
            success: amount => Console.WriteLine($"✅ Transferred: {amount:C}")
        );

        Console.WriteLine("\n=== ตัวอย่างที่ 7: Bind (FlatMap) ===\n");

        var complexOperation = userService.GetUserByIdResult(1)
            .Bind(user => validationService.ValidateEmail(user.Email)
                .Map(email => new { user.Name, Email = email }))
            .Match(
                failure: err => $"Failed: {err}",
                right: data => $"User: {data.Name}, Email: {data.Email}"
            );
        Console.WriteLine(complexOperation);

        Console.WriteLine("\n=== ตัวอย่างที่ 8: GetOrDefault ===\n");

        var name1 = userService.GetUserByIdResult(1)
            .Map(u => u.Name)
            .GetOrDefault("Unknown");
        Console.WriteLine($"Name: {name1}");

        var name2 = userService.GetUserByIdResult(999)
            .Map(u => u.Name)
            .GetOrDefault("Unknown");
        Console.WriteLine($"Name: {name2}");

        Console.WriteLine("\n=== ตัวอย่างที่ 9: Multiple Validations ===\n");

        var validateUser = validationService.ValidateEmail("john@example.com")
            .Bind(email => validationService.ValidateAge(30)
                .Map(age => new { Email = email, Age = age }));

        validateUser.Match(
            left: err => Console.WriteLine($"❌ Validation failed: {err}"),
            right: data => Console.WriteLine($"✅ Valid user: {data.Email}, Age: {data.Age}")
        );

        Console.WriteLine("\n=== ตัวอย่างที่ 10: Error Handling แบบต่างๆ ===\n");

        // แบบที่ 1: Match
        userService.GetUserByIdResult(999).Match(
            failure: err => Console.WriteLine($"Match: {err}"),
            success: u => Console.WriteLine($"Match: {u.Name}")
        );

        // แบบที่ 2: GetOrDefault
        var user = userService.GetUserByIdResult(999).GetOrDefault();
        Console.WriteLine($"GetOrDefault: {(user == null ? "null" : user.Name)}");

        // แบบที่ 3: Map with default
        var userName = userService.GetUserByIdResult(999)
            .Map(u => u.Name)
            .Match(
                failure: _ => "Guest",
                success: name => name
            );
        Console.WriteLine($"Map with default: {userName}");
    }
}
```