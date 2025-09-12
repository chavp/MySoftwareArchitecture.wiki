**SOLID** เป็นหลักการออกแบบซอฟต์แวร์ 5 ข้อที่ช่วยให้โค้ดมีคุณภาพดี บำรุงรักษาง่าย และขยายได้ โดยแต่ละตัวอักษรย่อมาจาก:

## S - Single Responsibility Principle (SRP)
คลาสหนึ่งควรมีเหตุผลในการเปลี่ยนแปลงเพียงอย่างเดียว กล่าวคือ ควรมีหน้าที่รับผิดชอบเพียงอย่างเดียว

**ตัวอย่างที่ผิด:**
```java
class User {
    public void saveToDatabase() { ... }
    public void sendEmail() { ... }
    public void validateData() { ... }
}
```

**ตัวอย่างที่ถูก:**
```java
class User { ... }
class UserRepository { public void save(User user) { ... } }
class EmailService { public void sendEmail(User user) { ... } }
class UserValidator { public boolean validate(User user) { ... } }
```

## O - Open/Closed Principle (OCP)
คลาสควรเปิดสำหรับการขยาย (extension) แต่ปิดสำหรับการแก้ไข (modification)

**ตัวอย่าง:**
```java
// ใช้ interface เพื่อให้ขยายได้
interface Shape {
    double calculateArea();
}

class Rectangle implements Shape {
    public double calculateArea() { return width * height; }
}

class Circle implements Shape {
    public double calculateArea() { return Math.PI * radius * radius; }
}
```

## L - Liskov Substitution Principle (LSP)
อ็อบเจ็กต์ของคลาสลูกควรสามารถแทนที่อ็อบเจ็กต์ของคลาสแม่ได้โดยไม่ทำให้โปรแกรมเสีย

**ตัวอย่างที่ผิด:**
```java
class Bird {
    public void fly() { ... }
}

class Penguin extends Bird {
    public void fly() {
        throw new UnsupportedOperationException(); // ผิด LSP
    }
}
```

## I - Interface Segregation Principle (ISP)
ไม่ควรบังคับให้คลาสต้องขึ้นต่อ interface ที่มันไม่ใช้

**ตัวอย่างที่ผิด:**
```java
interface Worker {
    void work();
    void eat(); // Robot ไม่ต้องกิน
}
```

**ตัวอย่างที่ถูก:**
```java
interface Workable { void work(); }
interface Eatable { void eat(); }

class Human implements Workable, Eatable { ... }
class Robot implements Workable { ... }
```

## D - Dependency Inversion Principle (DIP)
โมดูลระดับสูงไม่ควรขึ้นต่อโมดูลระดับต่ำ ทั้งคู่ควรขึ้นต่อ abstraction

**ตัวอย่างที่ผิด:**
```java
class OrderService {
    private MySQLDatabase database; // ขึ้นต่อ concrete class
}
```

**ตัวอย่างที่ถูก:**
```java
class OrderService {
    private DatabaseInterface database; // ขึ้นต่อ interface
}
```

## ประโยชน์ของ SOLID:
- **บำรุงรักษาง่าย** - โค้ดแยกหน้าที่ชัดเจน
- **ทดสอบง่าย** - แต่ละส่วนทดสอบแยกได้
- **ขยายได้** - เพิ่มฟีเจอร์ใหม่โดยไม่แก้โค้ดเดิม
- **ลดการเชื่อมโยง** - ส่วนต่างๆ ไม่ผูกติดกันมาก
- **เพิ่มความยืดหยุ่น** - ปรับเปลี่ยนได้ง่าย

SOLID เป็นรากฐานสำคัญของการเขียนโค้ดคุณภาพสูงและเป็นแนวทางหลักใน Object-Oriented Programming