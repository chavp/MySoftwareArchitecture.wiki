## Higher-Order Functions คืออะไร?

**Higher-Order Functions** คือฟังก์ชันที่มีคุณสมบัติอย่างน้อยหนึ่งข้อต่อไปนี้:
1. **รับฟังก์ชันเป็นพารามิเตอร์** (Function as Parameter)
2. **ส่งคืนฟังก์ชันเป็นผลลัพธ์** (Function as Return Value)

Higher-Order Functions เป็นแนวคิดสำคัญใน Functional Programming ที่ช่วยให้โค้ดมีความยืดหยุ่น กระชับ และนำกลับมาใช้ใหม่ได้ง่าย

---

## ตัวอย่างใน C#

### 1. ฟังก์ชันที่รับฟังก์ชันเป็นพารามิเตอร์

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    // Higher-Order Function ที่รับ Func<int, bool> เป็นพารามิเตอร์
    static List<int> FilterNumbers(List<int> numbers, Func<int, bool> predicate)
    {
        List<int> result = new List<int>();
        foreach (int num in numbers)
        {
            if (predicate(num))  // เรียกใช้ฟังก์ชันที่ส่งเข้ามา
            {
                result.Add(num);
            }
        }
        return result;
    }

    static void Main()
    {
        List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

        // ส่งฟังก์ชันเป็นพารามิเตอร์ - กรองเลขคู่
        var evenNumbers = FilterNumbers(numbers, n => n % 2 == 0);
        Console.WriteLine("เลขคู่: " + string.Join(", ", evenNumbers));
        
        // ส่งฟังก์ชันอื่น - กรองเลขที่มากกว่า 5
        var greaterThanFive = FilterNumbers(numbers, n => n > 5);
        Console.WriteLine("มากกว่า 5: " + string.Join(", ", greaterThanFive));
    }
}
```

**ผลลัพธ์:**
```
เลขคู่: 2, 4, 6, 8, 10
มากกว่า 5: 6, 7, 8, 9, 10
```

---

### 2. ฟังก์ชันที่ส่งคืนฟังก์ชัน

```csharp
using System;

class Program
{
    // Higher-Order Function ที่ส่งคืนฟังก์ชัน
    static Func<int, int> CreateMultiplier(int multiplier)
    {
        return (int x) => x * multiplier;
    }

    static void Main()
    {
        // สร้างฟังก์ชันคูณ 2
        var multiplyByTwo = CreateMultiplier(2);
        Console.WriteLine($"5 × 2 = {multiplyByTwo(5)}");

        // สร้างฟังก์ชันคูณ 10
        var multiplyByTen = CreateMultiplier(10);
        Console.WriteLine($"5 × 10 = {multiplyByTen(5)}");
    }
}
```

**ผลลัพธ์:**
```
5 × 2 = 10
5 × 10 = 50
```

---

### 3. ตัวอย่างการใช้งาน Built-in Higher-Order Functions

C# มี Higher-Order Functions ที่พร้อมใช้งานใน LINQ:

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        List<string> fruits = new List<string> 
        { 
            "Apple", "Banana", "Cherry", "Date", "Elderberry" 
        };

        // Where - กรองข้อมูล
        var longNames = fruits.Where(f => f.Length > 5);
        Console.WriteLine("ชื่อยาวกว่า 5 ตัว: " + string.Join(", ", longNames));

        // Select - แปลงข้อมูล
        var upperCaseNames = fruits.Select(f => f.ToUpper());
        Console.WriteLine("ตัวพิมพ์ใหญ่: " + string.Join(", ", upperCaseNames));

        // OrderBy - เรียงข้อมูล
        var sortedFruits = fruits.OrderBy(f => f.Length);
        Console.WriteLine("เรียงตามความยาว: " + string.Join(", ", sortedFruits));

        // Aggregate - รวมค่า
        List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
        int sum = numbers.Aggregate((total, next) => total + next);
        Console.WriteLine($"ผลรวม: {sum}");
    }
}
```

**ผลลัพธ์:**
```
ชื่อยาวกว่า 5 ตัว: Banana, Cherry, Elderberry
ตัวพิมพ์ใหญ่: APPLE, BANANA, CHERRY, DATE, ELDERBERRY
เรียงตามความยาว: Date, Apple, Banana, Cherry, Elderberry
ผลรวม: 15
```

---

### 4. ตัวอย่างการทำ Function Composition

```csharp
using System;

class Program
{
    // Higher-Order Function สำหรับ compose ฟังก์ชัน
    static Func<T, TResult> Compose<T, TMiddle, TResult>(
        Func<T, TMiddle> first,
        Func<TMiddle, TResult> second)
    {
        return x => second(first(x));
    }

    static void Main()
    {
        // ฟังก์ชันบวก 5
        Func<int, int> addFive = x => x + 5;
        
        // ฟังก์ชันคูณ 2
        Func<int, int> multiplyByTwo = x => x * 2;

        // รวมฟังก์ชัน: บวก 5 แล้วคูณ 2
        var addThenMultiply = Compose(addFive, multiplyByTwo);
        Console.WriteLine($"(10 + 5) × 2 = {addThenMultiply(10)}");

        // รวมฟังก์ชันในลำดับตรงกันข้าม
        var multiplyThenAdd = Compose(multiplyByTwo, addFive);
        Console.WriteLine($"(10 × 2) + 5 = {multiplyThenAdd(10)}");
    }
}
```

**ผลลัพธ์:**
```
(10 + 5) × 2 = 30
(10 × 2) + 5 = 25
```

---

## ประโยชน์ของ Higher-Order Functions

1. **โค้ดกระชับและอ่านง่าย** - ลดการเขียนโค้ดซ้ำซ้อน
2. **ความยืดหยุ่นสูง** - สามารถปรับเปลี่ยนพฤติกรรมได้ง่าย
3. **นำกลับมาใช้ใหม่ได้** - ฟังก์ชันสามารถใช้ในหลายบริบท
4. **แยกความกังวล** - แยก logic หลักออกจาก logic เฉพาะ
5. **ทดสอบง่าย** - แต่ละฟังก์ชันทดสอบแยกกันได้

Higher-Order Functions เป็นเครื่องมือที่ทรงพลังในการเขียนโค้ดที่สะอาด มีประสิทธิภาพ และบำรุงรักษาง่ายใน C#!