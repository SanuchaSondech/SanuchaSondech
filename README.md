# Sanucha Sondech

Computer Engineering and Artificial Intelligence student at Panyapiwat Institute of Management (PIM), with 6 months of internship experience at MFEC. My long-term goal is to work in the Data field, and right now I am building stronger software engineering skills through real projects.

นักศึกษาวิศวกรรมคอมพิวเตอร์และปัญญาประดิษฐ์ (PIM) เคยฝึกงานที่ MFEC 6 เดือน ปัจจุบันกำลังฝึกพัฒนาทักษะสายซอฟต์แวร์ให้แข็งแรงขึ้น โดยมีเป้าหมายระยะยาวในสาย Data

---

## Core Strengths

- **Database & SQL (MFEC Internship):** Designed relational schemas with 30-40+ tables (many-to-many mapping, Master vs Transaction separation) for 1,000+ users. Wrote PostgreSQL queries using 10+ `LEFT JOIN`s, subqueries, CTEs, SQL Views, and Indexes. *(ออกแบบฐานข้อมูล 30-40+ ตารางและเขียน SQL คิวรีซับซ้อนจากงานจริง)*
- **Architecture & Team Workflow:** Separated code layers, defined shared TypeScript interfaces (`src/types/`), managed Git teamwork, and led a 7-person NLP project team (`ProjectScamDetec`). *(แยกโครงสร้างโค้ด วาง interface และแบ่งงานทีมผ่าน Git)*
- **Web, SEO & Internal Tools:** Built Astro and React web apps, applied Technical SEO (`canonical`, `hreflang`, `noindex`, Google Search Console), and built enterprise dashboards in Appsmith with n8n workflows. *(ทำเว็บ SEO และระบบภายในด้วย Appsmith / n8n)*
- **AI, NLP & Math Modeling:** Formulated traffic flow conservation equations, multi-period feature design, Thai SMS scam preprocessing (word+char TF-IDF + `<TAG>` rules), and Genetic Algorithms (`sports_day`). *(ออกแบบสมการ ฟีเจอร์ NLP และ Genetic Algorithm)*

---

## Private Projects Showcase

These repositories stay private because they contain client data or ongoing graduation research, so source files are not open for download. You can check the live website and read how each system works below.

เรโปกลุ่มนี้ตั้งเป็น Private เพื่อป้องกันข้อมูลลูกค้าและงานวิจัยก่อนสอบจบ แต่สามารถดูหน้าเว็บจริงและอ่านสรุปโครงสร้างระบบได้ที่นี่ครับ

### 1. present_for_you (Web Gift Storefront & Private Client Pages)

- **Live Storefront:** https://presentforyou-studio.pages.dev
- **What it does:** A gift website service with two separate Astro sites. The public storefront (`landing_page/`) focuses on speed, Technical SEO, and AI search readability (`robots.txt`, `llms.txt`, JSON-LD). Customer gift pages (`code/`) stay hidden from search engines using `X-Robots-Tag: noindex`, random 16-character IDs, and a 6-digit PIN lock (`SHA-256` with salt at build time).
- **คำอธิบาย:** เว็บขายของขวัญออนไลน์ที่แยกหน้าร้าน (ทำ SEO/GEO ให้คนค้นหาเจอ) ออกจากหน้าของขวัญลูกค้า (ใส่ `noindex` และล็อกรหัส PIN เพื่อความเป็นส่วนตัว)

### 2. final_project (Mycelium Traffic Intelligence)

- **Status:** Private graduation research project (kept private until final defense).
- **What it does:** Studies traffic flow prediction and traffic signal control across 22 intersections. I wrote the mathematical equations based on flow conservation ($A_{\text{in}} - A_{\text{out}} = 0$) and traffic density ($q = k \cdot v$), reduced the number of variables the model needs to predict for intersections without cameras, and designed multi-period lookback features (recent steps, previous day, previous week, previous year) with hop-distance loss weighting.
- **คำอธิบาย:** โปรเจกต์จบด้านการพยากรณ์และควบคุมไฟจราจร 22 แยก โดยวางสมการอนุรักษ์การไหล ลดจำนวนตัวแปรสำหรับแยกที่ไม่มีกล้อง และออกแบบชุดข้อมูลย้อนหลังหลายช่วงเวลา

---

## Public Repositories

### Featured Software & Web Projects

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [winest-landing-page](https://github.com/SanuchaSondech/winest-landing-page) | Astro, CSS, SEO | Bilingual (TH/EN) VTuber studio website with Technical SEO (`canonical`, `hreflang`, JSON-LD). Live at https://winest.vercel.app/ *(เว็บค่าย VTuber สองภาษาเน้น SEO)* |
| [winestapp2](https://github.com/SanuchaSondech/winestapp2) | React, Vite, Tailwind, Supabase | Internal management dashboard with 3 user roles, PostgreSQL schema (`database_schema.sql`), and a manual code audit (`BUG_RISK_REPORT.md`). *(เว็บจัดการงานภายในค่าย + ตรวจจุดเสี่ยงโค้ด)* |
| [the_arkom](https://github.com/SanuchaSondech/the_arkom) | TypeScript, Phaser | Team roguelite survival game built by 2 developers. Features 4-layer architecture, shared `src/types/` contracts, and Object Pooling. *(เกมทำร่วมกับเพื่อน แยกชั้นโค้ดและใช้ Object Pooling)* |
| [the_balloon](https://github.com/SanuchaSondech/the_balloon) | TypeScript, Phaser 4, Python | My first narrative game with hand-drawn art and custom story. Structured by Acts/Screens and `texts.json` to scale content easily. *(เกมแรกที่วาดรูปและวางโครงสร้างไฟล์ให้ขยายต่อได้ง่าย)* |
| [master_activity_app](https://github.com/SanuchaSondech/master_activity_app) | Flutter, Dart, Riverpod, SQLite, Supabase | Mobile activity and calendar planner designed in Figma with offline-first SQLite sync flow and Supabase backup. *(แอปมือถือวางแผนกิจกรรม รองรับใช้งานออฟไลน์)* |
| [my_spring_boot](https://github.com/SanuchaSondech/my_spring_boot) | Java 21, Spring Boot, JPA, MySQL | Four hand-coded backend practice projects progressing from REST endpoints to a 3-table library borrowing system. *(โปรเจกต์ฝึก Spring Boot และฐานข้อมูลด้วยมือ 4 ขั้น)* |

### Group Projects (CurveQz) & Learning Archives

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [CurveQz/ProjectScamDetec](https://github.com/CurveQz/ProjectScamDetec) | Python, TF-IDF, FastAPI, Astro, React | 7-person team project for Thai SMS scam detection. I led task planning (`idea.md`, Issues), system split, and Thai `<TAG>` + TF-IDF pipeline design. *(คุมทีม 7 คนและออกแบบระบบคัดแยก SMS มิจฉาชีพ)* |
| [CurveQz/sports_day](https://github.com/CurveQz/sports_day) | Python, NumPy, Pandas, SciPy | Team assignment tool using a Genetic Algorithm (chromosome, crossover, mutation, Wasserstein fitness) to balance teams across multiple attributes. *(ใช้ Genetic Algorithm จัดทีมให้สมดุล)* |
| [my_mini_project](https://github.com/SanuchaSondech/my_mini_project) | Python, Java, Vanilla JS | Six early hand-coded practice projects including a restaurant VIP queue (`Queue` + CSV), score analyzer, Java MVC app, and JS typing game. *(รวม 6 มินิโปรเจกต์ฝึกเขียนด้วยมือ)* |
| [my_learning](https://github.com/SanuchaSondech/my_learning) | Python, Java, JS, HTML/CSS, ML/NLP | Archive of coursework, language exercises, web homework (`MyWebPage`, `MyResume`), and class ML/NLP notebooks. *(คลังแบบฝึกหัดและการบ้านทั้งหมด)* |

---

## Contact

- Email: sanucha.son@gmail.com
- LinkedIn: Coming soon
