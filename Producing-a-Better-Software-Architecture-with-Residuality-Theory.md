**[Residuality Theory สำหรับสถาปัตยกรรมซอฟต์แวร์ (Producing a Better Software Architecture with Residuality Theory)](https://www.infoq.com/news/2025/10/architectures-residuality-theory/)**

Barry O'Reilly นำเสนอแนวคิด "Residuality Theory" ในงาน Goto Copenhagen โดยเสนอวิธีการทดสอบสถาปัตยกรรมแบบเบื้องต้นด้วยการจำลองความเครียดแบบสุ่ม เพื่อค้นหา "attractors" ที่ซ่อนอยู่ในระบบธุรกิจที่ซับซ้อน

**ปัญหาของสถาปัตยกรรมซอฟต์แวร์แบบดั้งเดิม:**
สถาปัตยกรรมซอฟต์แวร์มักกลายเป็นสิ่งที่ล้าสมัยเพราะความซับซ้อนของสภาพแวดล้อมทางธุรกิจที่เปลี่ยนแปลงตลอดเวลา วิธีการแบบดั้งเดิมอย่างการจัดการความเสี่ยงหรือการตอบสนองต่อการเปลี่ยนแปลงมักไม่เพียงพอ

**แนวคิดหลักของ Residuality Theory:**
- ระบบธุรกิจที่ซับซ้อนจะถูกจำกัดให้อยู่ในจำนวนสถานะที่น้อยมาก เรียกว่า "[attractors](#Attractors)"
- สถาปัตยกรรมต้องสามารถอยู่รอดในสภาวะของ attractors เหล่านี้
- การจำลองความเครียดแบบสุ่มช่วยค้นหา attractors ที่ซ่อนอยู่

**กระบวนการทำงาน:**
เริ่มจากสถาปัตยกรรมแบบเบื้องต้นที่แก้ปัญหาเชิงหน้าที่ จากนั้นทดสอบด้วยการเปลี่ยนแปลงที่อาจเกิดขึ้นในสภาพแวดล้อม ค้นหา attractors ผ่านการสนทนากับผู้เชี่ยวชาญ ระบุ "residue" (สิ่งที่เหลืออยู่) และปรับปรุงสถาปัตยกรรมให้อยู่รอดได้ดีขึ้น

**ประโยชน์:**
- ช่วยสร้างสถาปัตยกรรมได้เร็วขึ้นในสภาพแวดล้อมที่มีความไม่แน่นอน
- ให้เหตุผลเชิงทฤษฎีสำหรับแนวปฏิบัติที่สถาปนิกรุ่นพี่ใช้อยู่แล้ว และสร้างคำศัพท์ร่วมสำหรับทีม
- ทำให้สถาปัตยกรรมชัดเจน กำหนดได้ดี และสอนง่ายขึ้น

แสดงเป็นภาพ:

```mermaid
---
config:
  layout: elk
---
graph TB
    subgraph traditional["❌ วิธีแบบดั้งเดิม (ล้มเหลว)"]
        REQ["Requirements<br/>Engineering"]
        RISK["Risk<br/>Management"]
        REACT["React to<br/>Change"]
        FAIL["❌ ล้าสมัย/ไม่เกี่ยวข้อง"]
        
        REQ --> FAIL
        RISK --> FAIL
        REACT --> FAIL
    end
    
    subgraph residuality["✅ Residuality Theory Process"]
        direction TB
        
        NAIVE["<b>1. Naive Architecture</b><br/>สถาปัตยกรรมเบื้องต้น<br/>แก้ปัญหาพื้นฐาน"]
        
        STRESS["<b>2. Random Stress Testing</b><br/>ทดสอบความเครียดแบบสุ่ม<br/>🔴 🟠 🟡 🟢 🔵"]
        
        ATTRACT["<b>3. Discover Attractors</b><br/>ค้นหาสถานะที่ระบบมักจะอยู่<br/>(Complex System States)"]
        
        RESIDUE["<b>4. Identify Residue</b><br/>ระบุ 'เศษที่เหลือ'<br/>ในแต่ละ Attractor"]
        
        IMPROVE["<b>5. Improve Architecture</b><br/>ปรับปรุงสถาปัตยกรรม<br/>ให้อยู่รอดได้ดีขึ้น"]
        
        FINAL["<b>✓ Residual Architecture</b><br/>สถาปัตยกรรมที่รวม<br/>ทุก Residue เข้าด้วยกัน"]
        
        NAIVE --> STRESS
        STRESS --> ATTRACT
        ATTRACT --> RESIDUE
        RESIDUE --> IMPROVE
        IMPROVE --> FINAL
        IMPROVE -.->|ทำซ้ำหลายรอบ| NAIVE
    end
    
    subgraph benefits["💡 ประโยชน์"]
        B1["✓ สร้างได้รวดเร็ว"]
        B2["✓ อยู่รอดได้ดีกับ<br/>ความไม่แน่นอน"]
        B3["✓ มีทฤษฎีรองรับ"]
        B4["✓ สอนง่าย ชัดเจน"]
        B5["✓ ติดตามการตัดสินใจได้"]
    end
    
    FINAL -.-> benefits
    
    style traditional fill:#fef3c7,stroke:#f59e0b,stroke-width:3px
    style residuality fill:#dbeafe,stroke:#3b82f6,stroke-width:3px
    style benefits fill:#fef3c7,stroke:#f59e0b,stroke-width:2px
    
    style NAIVE fill:#bfdbfe,stroke:#2563eb,stroke-width:2px
    style STRESS fill:#93c5fd,stroke:#2563eb,stroke-width:2px
    style ATTRACT fill:#60a5fa,stroke:#2563eb,stroke-width:2px
    style RESIDUE fill:#60a5fa,stroke:#2563eb,stroke-width:2px
    style IMPROVE fill:#93c5fd,stroke:#2563eb,stroke-width:2px
    style FINAL fill:#86efac,stroke:#16a34a,stroke-width:3px
    
    style FAIL fill:#fecaca,stroke:#dc2626,stroke-width:2px
    
    style B1 fill:#fbbf24,stroke:#d97706
    style B2 fill:#fbbf24,stroke:#d97706
    style B3 fill:#fbbf24,stroke:#d97706
    style B4 fill:#fbbf24,stroke:#d97706
    style B5 fill:#fbbf24,stroke:#d97706
```

**ส่วนบน** - วิธีแบบดั้งเดิมที่มักล้มเหลว (Requirements, Risk Management, React to Change)

**ส่วนกลาง** - กระบวนการของ Residuality Theory แบบวงจร:
1. เริ่มจาก Naive Architecture (สถาปัตยกรรมเบื้องต้น)
2. ทดสอบด้วย Random Stress (ความเครียดแบบสุ่ม)
3. ค้นหา Attractors (สถานะที่ระบบมักจะอยู่)
4. ระบุ Residue (เศษที่เหลือในแต่ละสถานการณ์)
5. ปรับปรุงสถาปัตยกรรม
6. ทำซ้ำหลายรอบ จนได้ Residual Architecture ที่สมบูรณ์

**ด้านขวา** - แสดงประโยชน์ต่างๆ ที่ได้รับ

**ข้อท้าทาย:**
นักพัฒนาบางคนอาจประสบปัญหาในการเปลี่ยนจากความคิดแบบเชิงเส้นและตรรกะไปสู่เทคนิคที่ต้องใช้จินตนาการมากขึ้น

แนวคิดสำคัญคือการ "ฝึก" สถาปัตยกรรมด้วยการทดสอบแบบสุ่ม แทนที่จะแค่ออกแบบแบบตายตัว เหมือนการฝึก Machine Learning model ด้วย training data นั่นเองครับ

***

## **Attractors** 

คือแนวคิดสำคัญจาก Complex Systems Theory ที่ Barry O'Reilly นำมาใช้ใน Residuality Theory

ความหมาย

Attractors คือสถานะ (states) จำนวนน้อยมากที่ระบบซับซ้อนมักจะอยู่ แม้ว่าระบบจะมีองค์ประกอบหลายอย่างที่สามารถรวมกันได้หลายล้านแบบ แต่การมีปฏิสัมพันธ์ของแต่ละองค์ประกอบจะจำกัดให้ระบบอยู่ในสถานะเพียงไม่กี่แบบเท่านั้น

## ตัวอย่างเปรียบเทียบ

**ระบบธุรกิจ E-commerce:**
- **สถานะที่เป็นไปได้ทางทฤษฎี:** หลายล้านแบบ (ลูกค้าหลายประเภท × สินค้าหลายชนิด × ช่องทางการชำระเงินหลายแบบ × ฯลฯ)
- **Attractors (สถานะที่เกิดจริง):** อาจมีแค่ 3-5 แบบ เช่น:
  - การซื้อแบบปกติ (80% ของกรณี)
  - การคืนสินค้า (10%)
  - การยกเลิกคำสั่งซื้อก่อนจัดส่ง (5%)
  - การร้องเรียน/แก้ไขที่อยู่ (3%)
  - กรณีพิเศษอื่นๆ (2%)

## ทำไม Attractors สำคัญ

เมื่อสร้างสถาปัตยกรรม มันคือ attractors เหล่านี้ที่สถาปัตยกรรมต้องสามารถอยู่รอดได้ Attractors จึงให้วิธีที่ง่ายและใช้งานได้จริงกว่ามากในการรับมือกับความซับซ้อนของสภาพแวดล้อม

## ปัญหา

ปัญหาคือเราไม่รู้ว่า attractors คืออะไร แต่การจำลองความเครียดแบบสุ่มช่วยให้เราค้นพบมันได้หลายตัว และสถาปัตยกรรมที่ล้มเหลวส่วนใหญ่ล้มเหลวเพราะพลาด attractors ไป

## สรุป

Attractors = **"รูปแบบพฤติกรรมหลัก"** ที่ระบบธุรกิจจริงๆ แสดงออกมา ไม่ใช่ทุกกรณีที่เป็นไปได้ทางทฤษฎี แต่เป็นกรณีที่เกิดขึ้นบ่อยๆ ในโลกจริง ซึ่งสถาปัตยกรรมต้องรองรับให้ได้