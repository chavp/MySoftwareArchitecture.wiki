# Railway-Oriented Programming (ROP) คืออะไร

## 📖 คำนิยาม

**Railway-Oriented Programming** เป็น design pattern ใน Functional Programming ที่ออกแบบโดย **Scott Wlaschin** เปรียบเทียบการจัดการ error flow กับระบบรางรถไฟที่มี **2 เส้นทาง**:

- 🟢 **Success Track (Happy Path)** - เส้นทางที่ทุกอย่างสำเร็จ
- 🔴 **Failure Track (Error Path)** - เส้นทางที่เกิด error

## 🚂 แนวคิดหลัก

```
Input ──→ [Function 1] ──→ [Function 2] ──→ [Function 3] ──→ Output
           ✅ Success       ✅ Success       ✅ Success       
           ❌ Error    ────→────────────────→────────────→ Error Output
```

เมื่อเกิด error ที่ไหนก็ตาม จะ "เปลี่ยนรางไฟ" ไปสู่ failure track ทันที และข้าม functions ที่เหลือทั้งหมด

## 🎯 ปัญหาที่แก้

### ❌ Traditional Error Handling (Try-Catch Hell)

```csharp
public class OrderService
{
    public OrderResult CreateOrder(OrderRequest request)
    {
        try
        {
            // Step 1: Validate
            if (string.IsNullOrEmpty(request.CustomerId))
                return OrderResult.Fail("Customer ID is required");
            
            try
            {
                // Step 2: Check inventory
                var inventory = _inventoryService.Check(request.ProductId);
                if (inventory < request.Quantity)
                    return OrderResult.Fail("Insufficient inventory");
                
                try
                {
                    // Step 3: Process payment
                    var payment = _paymentService.Process(request.Amount);
                    if (!payment.Success)
                        return OrderResult.Fail($"Payment failed: {payment.Error}");
                    
                    try
                    {
                        // Step 4: Create order
                        var order = _orderRepository.Create(request);
                        return OrderResult.Success(order);
                    }
                    catch (Exception ex)
                    {
                        return OrderResult.Fail($"Order creation failed: {ex.Message}");
                    }
                }
                catch (Exception ex)
                {
                    return OrderResult.Fail($"Payment error: {ex.Message}");
                }
            }
            catch (Exception ex)
            {
                return OrderResult.Fail($"Inventory error: {ex.Message}");
            }
        }
        catch (Exception ex)
        {
            return OrderResult.Fail($"Validation error: {ex.Message}");
        }
    }
}
```

## ✅ Solution: Railway-Oriented Programming

### 1. สร้าง Result Type

```csharp
// Result type แบบ Generic
public class Result<T>
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public T Value { get; }
    public string Error { get; }

    private Result(bool isSuccess, T value, string error)
    {
        IsSuccess = isSuccess;
        Value = value;
        Error = error;
    }

    public static Result<T> Success(T value) => 
        new Result<T>(true, value, null);

    public static Result<T> Failure(string error) => 
        new Result<T>(false, default, error);

    // Railway method: Bind (>>=)
    public Result<TNext> Bind<TNext>(Func<T, Result<TNext>> func)
    {
        if (IsFailure)
            return Result<TNext>.Failure(Error); // Stay on failure track
        
        return func(Value); // Continue on success track
    }

    // Railway method: Map
    public Result<TNext> Map<TNext>(Func<T, TNext> func)
    {
        if (IsFailure)
            return Result<TNext>.Failure(Error);
        
        return Result<TNext>.Success(func(Value));
    }

    // Railway method: Match
    public TResult Match<TResult>(
        Func<T, TResult> onSuccess,
        Func<string, TResult> onFailure)
    {
        return IsSuccess ? onSuccess(Value) : onFailure(Error);
    }
}
```

### 2. เขียน Functions แบบ Railway

```csharp
// Domain Models
public record OrderRequest(
    string CustomerId, 
    string ProductId, 
    int Quantity, 
    decimal Amount);

public record ValidatedRequest(
    string CustomerId, 
    string ProductId, 
    int Quantity, 
    decimal Amount);

public record InventoryChecked(
    ValidatedRequest Request, 
    int AvailableStock);

public record PaymentProcessed(
    InventoryChecked Data, 
    string PaymentId);

public record Order(
    string Id, 
    string CustomerId, 
    string ProductId, 
    int Quantity, 
    decimal Amount, 
    string PaymentId);

// Railway Functions
public static class OrderPipeline
{
    // Step 1: Validate
    public static Result<ValidatedRequest> Validate(OrderRequest request)
    {
        if (string.IsNullOrEmpty(request.CustomerId))
            return Result<ValidatedRequest>.Failure("Customer ID is required");
        
        if (string.IsNullOrEmpty(request.ProductId))
            return Result<ValidatedRequest>.Failure("Product ID is required");
        
        if (request.Quantity <= 0)
            return Result<ValidatedRequest>.Failure("Quantity must be greater than 0");
        
        if (request.Amount <= 0)
            return Result<ValidatedRequest>.Failure("Amount must be greater than 0");
        
        return Result<ValidatedRequest>.Success(
            new ValidatedRequest(
                request.CustomerId, 
                request.ProductId, 
                request.Quantity, 
                request.Amount));
    }

    // Step 2: Check Inventory
    public static Result<InventoryChecked> CheckInventory(
        ValidatedRequest request, 
        IInventoryService inventoryService)
    {
        var stock = inventoryService.GetStock(request.ProductId);
        
        if (stock < request.Quantity)
            return Result<InventoryChecked>.Failure(
                $"Insufficient inventory. Available: {stock}, Required: {request.Quantity}");
        
        return Result<InventoryChecked>.Success(
            new InventoryChecked(request, stock));
    }

    // Step 3: Process Payment
    public static Result<PaymentProcessed> ProcessPayment(
        InventoryChecked data, 
        IPaymentService paymentService)
    {
        var payment = paymentService.Process(
            data.Request.CustomerId, 
            data.Request.Amount);
        
        if (!payment.IsSuccess)
            return Result<PaymentProcessed>.Failure(
                $"Payment failed: {payment.ErrorMessage}");
        
        return Result<PaymentProcessed>.Success(
            new PaymentProcessed(data, payment.TransactionId));
    }

    // Step 4: Create Order
    public static Result<Order> CreateOrder(
        PaymentProcessed data, 
        IOrderRepository repository)
    {
        try
        {
            var order = new Order(
                Guid.NewGuid().ToString(),
                data.Data.Request.CustomerId,
                data.Data.Request.ProductId,
                data.Data.Request.Quantity,
                data.Data.Request.Amount,
                data.PaymentId);
            
            repository.Save(order);
            
            return Result<Order>.Success(order);
        }
        catch (Exception ex)
        {
            return Result<Order>.Failure($"Failed to create order: {ex.Message}");
        }
    }
}
```

### 3. เชื่อมต่อ Railway Pipeline

```csharp
public class OrderService
{
    private readonly IInventoryService _inventoryService;
    private readonly IPaymentService _paymentService;
    private readonly IOrderRepository _orderRepository;

    public OrderService(
        IInventoryService inventoryService,
        IPaymentService paymentService,
        IOrderRepository orderRepository)
    {
        _inventoryService = inventoryService;
        _paymentService = paymentService;
        _orderRepository = orderRepository;
    }

    // ✅ Clean Railway Pipeline
    public Result<Order> CreateOrder(OrderRequest request)
    {
        return OrderPipeline.Validate(request)
            .Bind(validRequest => 
                OrderPipeline.CheckInventory(validRequest, _inventoryService))
            .Bind(inventoryChecked => 
                OrderPipeline.ProcessPayment(inventoryChecked, _paymentService))
            .Bind(paymentProcessed => 
                OrderPipeline.CreateOrder(paymentProcessed, _orderRepository));
    }

    // Usage
    public IActionResult PlaceOrder(OrderRequest request)
    {
        var result = CreateOrder(request);
        
        return result.Match(
            onSuccess: order => Ok(new { OrderId = order.Id, Message = "Order created successfully" }),
            onFailure: error => BadRequest(new { Error = error })
        );
    }
}
```

## 🔧 Extension Methods สำหรับใช้งานง่ายขึ้น

```csharp
public static class ResultExtensions
{
    // Async version of Bind
    public static async Task<Result<TNext>> BindAsync<T, TNext>(
        this Result<T> result,
        Func<T, Task<Result<TNext>>> func)
    {
        if (result.IsFailure)
            return Result<TNext>.Failure(result.Error);
        
        return await func(result.Value);
    }

    // Tap - ทำ side effect แต่ไม่เปลี่ยน result
    public static Result<T> Tap<T>(
        this Result<T> result,
        Action<T> action)
    {
        if (result.IsSuccess)
            action(result.Value);
        
        return result;
    }

    // TapError - ทำ side effect เมื่อ error
    public static Result<T> TapError<T>(
        this Result<T> result,
        Action<string> action)
    {
        if (result.IsFailure)
            action(result.Error);
        
        return result;
    }

    // Ensure - เพิ่ม validation
    public static Result<T> Ensure<T>(
        this Result<T> result,
        Func<T, bool> predicate,
        string errorMessage)
    {
        if (result.IsFailure)
            return result;
        
        return predicate(result.Value)
            ? result
            : Result<T>.Failure(errorMessage);
    }

    // Combine multiple results
    public static Result<T> Combine<T>(params Result<T>[] results)
    {
        foreach (var result in results)
        {
            if (result.IsFailure)
                return result;
        }
        
        return results.Last();
    }
}
```

## 📊 ตัวอย่างการใช้งานขั้นสูง

### A. Pipeline with Logging and Validation

```csharp
public Result<Order> CreateOrderWithLogging(OrderRequest request)
{
    return OrderPipeline.Validate(request)
        .Tap(valid => _logger.LogInformation($"Validated order for customer {valid.CustomerId}"))
        .Bind(valid => OrderPipeline.CheckInventory(valid, _inventoryService))
        .Tap(checked => _logger.LogInformation($"Inventory checked: {checked.AvailableStock} available"))
        .Bind(checked => OrderPipeline.ProcessPayment(checked, _paymentService))
        .Tap(processed => _logger.LogInformation($"Payment processed: {processed.PaymentId}"))
        .Bind(processed => OrderPipeline.CreateOrder(processed, _orderRepository))
        .Tap(order => _logger.LogInformation($"Order created: {order.Id}"))
        .TapError(error => _logger.LogError($"Order creation failed: {error}"));
}
```

### B. Async Pipeline

```csharp
public static class AsyncOrderPipeline
{
    public static async Task<Result<ValidatedRequest>> ValidateAsync(OrderRequest request)
    {
        await Task.Delay(10); // Simulate async validation
        return OrderPipeline.Validate(request);
    }

    public static async Task<Result<InventoryChecked>> CheckInventoryAsync(
        ValidatedRequest request,
        IInventoryService service)
    {
        var stock = await service.GetStockAsync(request.ProductId);
        
        if (stock < request.Quantity)
            return Result<InventoryChecked>.Failure("Insufficient inventory");
        
        return Result<InventoryChecked>.Success(new InventoryChecked(request, stock));
    }
}

// Async usage
public async Task<Result<Order>> CreateOrderAsync(OrderRequest request)
{
    var result = await AsyncOrderPipeline.ValidateAsync(request)
        .BindAsync(valid => AsyncOrderPipeline.CheckInventoryAsync(valid, _inventoryService))
        .BindAsync(checked => AsyncOrderPipeline.ProcessPaymentAsync(checked, _paymentService))
        .BindAsync(processed => AsyncOrderPipeline.CreateOrderAsync(processed, _orderRepository));
    
    return result;
}
```

### C. Multiple Error Handling

```csharp
// Result with multiple errors
public class Result<T>
{
    public bool IsSuccess { get; }
    public T Value { get; }
    public List<string> Errors { get; }

    public static Result<T> Success(T value) => 
        new Result<T> { IsSuccess = true, Value = value, Errors = new List<string>() };

    public static Result<T> Failure(params string[] errors) => 
        new Result<T> { IsSuccess = false, Errors = errors.ToList() };

    public Result<T> AddError(string error)
    {
        Errors.Add(error);
        return this;
    }
}

// Validation with multiple errors
public static Result<ValidatedRequest> ValidateWithAllErrors(OrderRequest request)
{
    var errors = new List<string>();

    if (string.IsNullOrEmpty(request.CustomerId))
        errors.Add("Customer ID is required");
    
    if (string.IsNullOrEmpty(request.ProductId))
        errors.Add("Product ID is required");
    
    if (request.Quantity <= 0)
        errors.Add("Quantity must be greater than 0");
    
    if (request.Amount <= 0)
        errors.Add("Amount must be greater than 0");

    if (errors.Any())
        return Result<ValidatedRequest>.Failure(errors.ToArray());

    return Result<ValidatedRequest>.Success(
        new ValidatedRequest(
            request.CustomerId, 
            request.ProductId, 
            request.Quantity, 
            request.Amount));
}
```

## 🎨 Visual Representation

```
Success Path (Green Track):
═══════════════════════════════════════════════════════════
Input ──→ Validate ──→ CheckInventory ──→ ProcessPayment ──→ CreateOrder ──→ Output
         ✅           ✅                ✅                 ✅              Success!

Failure Path (Red Track):
═══════════════════════════════════════════════════════════
Input ──→ Validate ──→ CheckInventory ──→ ProcessPayment ──→ CreateOrder
         ❌                                                      
         Error ────────────────────────────────────────────────→ Error Output
                                                                 "Validation failed"

Input ──→ Validate ──→ CheckInventory ──→ ProcessPayment ──→ CreateOrder
         ✅           ❌                                          
                     Error ───────────────────────────────────→ Error Output
                                                                "Insufficient inventory"
```

## 📚 Libraries ที่รองรับ ROP

### C#
- **[[CSharpFunctionalExtensions](https://github.com/vkhorikov/CSharpFunctionalExtensions)](https://github.com/vkhorikov/CSharpFunctionalExtensions)** - Result type with Railway
- **[[LanguageExt](https://github.com/louthy/language-ext)](https://github.com/louthy/language-ext)** - Functional library
- **[[ErrorOr](https://github.com/amantinband/error-or)](https://github.com/amantinband/error-or)** - Discriminated unions for errors

### F#
- Built-in `Result<'T,'TError>` type
- Computation Expressions

## ✅ ข้อดี

1. **ชัดเจน** - Error flow เห็นชัด ไม่ซ่อนอยู่ใน try-catch
2. **Composable** - ประกอบ functions ได้ง่าย
3. **Type-Safe** - Compiler ช่วยตรวจสอบ
4. **Testable** - ทดสอบง่าย ไม่ต้อง mock exceptions
5. **Readable** - อ่านโค้ดเข้าใจง่าย เห็น flow ชัดเจน
6. **No Hidden Control Flow** - ไม่มี throw exception กระโดดข้าม code

## ❌ ข้อเสีย

1. **Learning Curve** - ต้องเรียนรู้แนวคิดใหม่
2. **Verbose** - โค้ดอาจยาวขึ้น
3. **Performance** - สร้าง Result objects บ่อย
4. **Team Adoption** - ทีมต้องเข้าใจและยอมรับร่วมกัน

## 🎯 Best Practices

1. **ใช้กับ Business Logic** - เหมาะกับ domain logic มากที่สุด
2. **Consistent Error Messages** - ข้อความ error ควรชัดเจนและเป็นมาตรฐาน
3. **Async Support** - รองรับ async/await
4. **Logging** - ใช้ Tap สำหรับ logging
5. **Don't Mix** - อย่าผสม ROP กับ try-catch ในที่เดียวกัน

---

**สรุป:** Railway-Oriented Programming เป็น pattern ที่ช่วยจัดการ error flow อย่างชัดเจนและ type-safe โดยเปรียบเปรยเหมือนรถไฟ 2 เส้นทาง (success และ failure) ทำให้โค้ดอ่านง่าย ทดสอบง่าย และบำรุงรักษาง่ายขึ้น เหมาะกับการใช้งานใน business logic ที่มีหลายขั้นตอนและต้องการจัดการ error อย่างเป็นระบบ