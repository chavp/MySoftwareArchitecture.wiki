**[Open Practice Library](https://openpracticelibrary.com/)** เป็น ชุมชนของคนที่มีความคิดเหมือนกันที่อุทิศตนให้กับการแบ่งปันแนวปฏิบัติที่ใช้ในการค้นพบและส่งมอบผลิตภัณฑ์อย่างเปิดเผย และเป็นไลบรารีแบบโอเพนซอร์สที่ขับเคลื่อนโดยชุมชน

## จุดประสงค์และเป้าหมาย

Open Practice Library ช่วยให้บุคคล ทีม และองค์กรทั้งหมดสามารถหาวิธีที่เหมาะสมที่สุดเพื่อให้ได้ผลลัพธ์ที่ดีที่สุด โดย "เลยผ่านคำศัพท์ที่ฟังดูดีไปสู่การส่งมอบมูลค่าทางธุรกิจที่แท้จริงอย่างรวดเร็ว"

## โครงสร้างและแนวคิด

Open Practice Library ถูกจัดระเบียบตาม Mobius Loop Model ซึ่งเป็นกระบวนการแบบวนซ้ำสำหรับการพัฒนาผลิตภัณฑ์ดิจิทัลอย่างรวดเร็ว โดยแบ่งออกเป็น 4 ส่วนหลัก: 

* [Discover (ค้นพบ)](https://github.com/chavp/MySoftwareArchitecture/wiki/Open-Practice-Library:-Discover-(%E0%B8%84%E0%B9%89%E0%B8%99%E0%B8%9E%E0%B8%9A))
* [Decide (ตัดสินใจ)](https://github.com/chavp/MySoftwareArchitecture/wiki/Open-Practice-Library:-Decide-(%E0%B8%95%E0%B8%B1%E0%B8%94%E0%B8%AA%E0%B8%B4%E0%B8%99%E0%B9%83%E0%B8%88))
* [Deliver (ส่งมอบ)](https://github.com/chavp/MySoftwareArchitecture/wiki/Open-Practice-Library:-Deliver-(%E0%B8%AA%E0%B9%88%E0%B8%87%E0%B8%A1%E0%B8%AD%E0%B8%9A))
* [Foundation (รากฐาน)](https://github.com/chavp/MySoftwareArchitecture/wiki/Open-Practice-Library:-Foundation-(%E0%B8%A3%E0%B8%B2%E0%B8%81%E0%B8%90%E0%B8%B2%E0%B8%99))

<p align="center">
<a href="https://www.mobiusloop.com/" target="_blank">
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/d92d741c-ab34-4b24-95db-c412b27102ab" />
</a>
</p>

```mermaid
graph TB
    subgraph Foundation["🏛️ FOUNDATION"]
        F1[["สร้างรากฐานทีม<br/>และองค์กร"]]
        F2["Team Formation<br/>Working Agreement<br/>Social Contract"]
        F3["Vision & Purpose<br/>Target Outcomes<br/>Definition of Done"]
    end

    subgraph Discover["🔍 DISCOVER"]
        D1[["ค้นพบและเข้าใจ<br/>ปัญหา"]]
        D2["User Research<br/>Empathy Mapping<br/>Event Storming"]
        D3["Impact Mapping<br/>User Story Mapping<br/>Personas"]
    end

    subgraph Decide["🎯 DECIDE"]
        DC1[["ตัดสินใจและ<br/>จัดลำดับความสำคัญ"]]
        DC2["Prioritization<br/>Design Sprint<br/>Lean Canvas"]
        DC3["Metrics Definition<br/>OKRs<br/>Success Criteria"]
    end

    subgraph Deliver["🚀 DELIVER"]
        DL1[["พัฒนาและส่งมอบ<br/>คุณค่า"]]
        DL2["CI/CD<br/>TDD/BDD<br/>Pair Programming"]
        DL3["Sprint Review<br/>Retrospective<br/>Continuous Improvement"]
    end

    F1 --> F2
    F2 --> F3
    F3 --> D1
    
    D1 --> D2
    D2 --> D3
    D3 --> DC1
    
    DC1 --> DC2
    DC2 --> DC3
    DC3 --> DL1
    
    DL1 --> DL2
    DL2 --> DL3
    DL3 -.->|"วนรอบซ้ำ<br/>(Iterate)"| D1
    
    F3 -.->|"รองรับทั้งกระบวนการ"| DL3

    style Foundation fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    style Discover fill:#fff3e0,stroke:#e65100,stroke-width:3px
    style Decide fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
    style Deliver fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px
    
    style F1 fill:#0288d1,color:#fff,stroke:#01579b,stroke-width:2px
    style D1 fill:#ff6f00,color:#fff,stroke:#e65100,stroke-width:2px
    style DC1 fill:#7b1fa2,color:#fff,stroke:#4a148c,stroke-width:2px
    style DL1 fill:#2e7d32,color:#fff,stroke:#1b5e20,stroke-width:2px
```

## เนื้อหาในไลบรารี

ไลบรารีประกอบด้วยแนวปฏิบัติหลากหลายประเภท เช่น:

**การจัดการโปรเจกต์และทีม:**
- Kanban, Daily Standup, Retrospectives
- Team Formation, Team Sentiment
- Definition of Done, Definition of Ready

**การพัฒนาผลิตภัณฑ์:**
- Design Sprint, User Story Mapping
- A/B Testing, Feature Toggles
- MVP (Minimum Viable Product)

**เทคนิคการทำงานร่วมกัน:**
- Brainstorming, Silent Brainstorming
- Priority Sliders, Impact & Effort Prioritization
- Empathy Mapping, Personas

**การพัฒนาซอฟต์แวร์:**
- Test Driven Development, Pair Programming
- Continuous Integration/Continuous Deployment
- Code Review

## ลักษณะเฉพาะ

ชุมชนมุ่งเน้นการเป็นมิตร เชื่อถือได้ และสร้างแรงบันดาลใจ โดยพยายามให้คำแนะนำและความเชี่ยวชาญที่สามารถนำไปใช้ในชีวิตการทำงานได้อย่างราบรื่น

ทุกคนสามารถมีส่วนร่วมได้โดยการเข้าสู่ระบบด้วย GitHub Account และสามารถปรับปรุงหรือเพิ่มแนวปฏิบัติใหม่ๆ ได้ นอกจากนี้ยังมี Podcast และช่องทางโซเชียลมีเดียต่างๆ เพื่อแบ่งปันความรู้และประสบการณ์

Open Practice Library เป็นทรัพยากรที่มีค่าสำหรับทีมที่ต้องการปรับปรุงวิธีการทำงาน เพิ่มประสิทธิภาพ และส่งมอบมูลค่าให้กับลูกค้าได้อย่างรวดเร็วและมีประสิทธิผล
