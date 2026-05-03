# หลักสูตรอบรม: สร้าง AI Q&A Chatbot ระบบถาม-ตอบอัจฉริยะจากข้อมูลจริง (UXO Laos)

**Build AI Q&A Chatbot: สร้างระบบถาม-ตอบอัจฉริยะจากข้อมูลจริง (UXO Laos)**

| รายละเอียด | ข้อมูล |
|---|---|
| **หน่วยงานจัดอบรม** | บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด (IT Genius Engineering Co., Ltd.) |
| **หน่วยงานผู้รับการอบรม** | The National Regulatory Authority for the UXO/Mine Action Sector in the Lao PDR (NRA) |
| **ระยะเวลา** | 3 วัน (18 ชั่วโมง) |
| **วันที่อบรม** | 4–6 พฤษภาคม 2569 |
| **เวลา** | 09:00–16:00 น. |
| **วิทยากร** | อาจารย์สามิตร โกยม (Mr. Samit Koyom) |

---

## 📌 ภาพรวมหลักสูตร

ในยุคที่ AI ไม่ใช่แค่เครื่องมือ แต่คือ "ผู้ช่วยตัดสินใจ" การสร้างระบบที่สามารถตอบคำถามจากข้อมูลขององค์กรได้อย่างแม่นยำนั้นเป็นทักษะที่จำเป็นอย่างยิ่ง หลักสูตรนี้มุ่งเน้นการพัฒนา AI Chatbot โดยใช้ข้อมูลจริง (ข้อมูล UXO ในประเทศลาว) และเทคโนโลยีทันสมัยอย่าง Vector Database เพื่อให้ AI ค้นหาและตอบคำถามได้อย่างมีประสิทธิภาพจากข้อมูลจริง

ข้อมูล UXO ของ NRA มีลักษณะเป็น **Tabular Data** ขนาดใหญ่มาก (มากกว่า 300,000 แถว รวม ~240 MB) ซึ่งแตกต่างจาก Unstructured Text ทั่วไป ดังนั้นหลักสูตรนี้จึงเพิ่ม **ขั้นตอน Data Preprocessing สำหรับ Tabular Data** เป็นจุดสำคัญก่อนเข้าสู่กระบวนการ RAG โดยเฉพาะ

ผู้เรียนจะได้เรียนรู้ตั้งแต่การวิเคราะห์และเตรียมข้อมูล Tabular ขนาดใหญ่ การแปลงข้อมูลเชิงตารางเป็นข้อความ (Row-to-Text) การ Aggregate เพื่อลดปริมาณ Vector การสร้าง Embedding การจัดเก็บข้อมูลในฐานข้อมูล Vector ไปจนถึงการพัฒนา Chatbot ด้วย Python และ Chainlit โดยไม่พึ่งพา Framework ที่ซับซ้อน

---

## 🌟 จุดเด่นของหลักสูตร (ปรับปรุง v2)

- ✅ ใช้ Production-level Stack จริง: **PostgreSQL + pgvector**
- ✅ พัฒนา Chatbot ด้วย **Chainlit** อย่างเข้าใจทุกขั้นตอน
- ✅ **ไม่ใช้ LangChain / LangGraph** → เห็น "กลไกจริงของ AI" อย่างถ่องแท้
- ✅ ใช้ข้อมูล **UXO จริง** (~300,000 แถว) → เชื่อมโยงกับงาน NGO / ข้อมูลจริง
- ✅ **เพิ่ม: Tabular Data → RAG Pipeline** → เรียนรู้การแปลง Structured Data สำหรับ AI
- ✅ **เพิ่ม: Data Aggregation Strategy** → ลด Cost และเพิ่มประสิทธิภาพ Vector Search
- ✅ **เพิ่ม: Hybrid Search** → ผสาน SQL Filter + Vector Search ได้อย่างมืออาชีพ
- ✅ ได้ระบบ **AI Chatbot + Vector Search** ที่ใช้งานได้จริงครบถ้วน

---

## 🎯 วัตถุประสงค์ของหลักสูตร

เมื่อสำเร็จการอบรม ผู้เรียนจะสามารถ:

1. วิเคราะห์และเตรียมข้อมูล Tabular ขนาดใหญ่ให้พร้อมสำหรับ AI ได้
2. ออกแบบ Data Aggregation Strategy เพื่อลดต้นทุน Embedding ได้
3. แปลงข้อมูลเชิงตาราง (Tabular Data) เป็นข้อความที่ AI เข้าใจ (Row-to-Text) ได้
4. เข้าใจการทำงานของ Vector Database และ Embeddings
5. พัฒนา Backend ด้วย Python สำหรับ AI Q&A
6. สร้าง Chat UI ด้วย Chainlit
7. เชื่อมต่อ AI API และสร้างระบบ RAG โดยไม่ใช้ Framework สำเร็จรูป

---

## 👥 กลุ่มเป้าหมาย

- Python Developer
- Data Engineer / Data Analyst
- นักวิจัย / NGO / องค์กรที่ขับเคลื่อนด้วยข้อมูล
- ผู้ที่ต้องการสร้าง AI Chatbot จากข้อมูลขององค์กร

---

## 📋 ความรู้พื้นฐานที่ควรมี

- พื้นฐาน Python เบื้องต้น
- ความเข้าใจพื้นฐานเรื่องฐานข้อมูล (SQL)
- ความเข้าใจเรื่อง JSON / API
- (ไม่บังคับ) ความเข้าใจเรื่องการประมวลผลข้อมูลจะเป็นประโยชน์อย่างมาก

---

## ⚠️ ความท้าทายพิเศษของหลักสูตรนี้: Tabular Data RAG

ข้อมูล UXO ของ NRA มีลักษณะพิเศษที่ต้องจัดการก่อนเข้า RAG Pipeline:

| ปัญหา | รายละเอียด | วิธีแก้ |
|-------|-----------|---------|
| ข้อมูลเป็น Tabular ไม่ใช่ Text | ~300,000 แถว ตัวเลขและโค้ด | แปลง Row → Text Template |
| จำนวนแถวมหาศาล | 300K embeddings = ~$15 + เวลาหลายชั่วโมง | Aggregate ระดับหมู่บ้าน/อำเภอ |
| Encoding ภาษาลาว | อักษรแสดงเป็น ???? | ตรวจสอบ Encoding UTF-8 |
| คอลัมน์มากกว่า 40 คอลัมน์ | ข้อมูลซ้ำซ้อนและไม่จำเป็น | เลือกเฉพาะคอลัมน์สำคัญ |

---

## 📅 กำหนดการและเนื้อหาการอบรม

---

### 📆 วันที่ 1 — วันจันทร์ที่ 4 พฤษภาคม 2569
## การเตรียมข้อมูล Tabular และการออกแบบฐานข้อมูล
## (Tabular Data Preparation & Database Design for RAG)

| เวลา | หัวข้อ |
|------|--------|
| 09:00–10:30 น. | **Section 1A: วิเคราะห์และทำความเข้าใจข้อมูล UXO** |
| | - โครงสร้างข้อมูล UXO ของ NRA ลาว (38+ คอลัมน์) |
| | - ความท้าทายของ Tabular Data ขนาดใหญ่กับ RAG |
| | - ตรวจสอบ Encoding, NULL Values, Data Quality |
| | - Workshop: สำรวจข้อมูล CSV ด้วย Pandas |
| 10:30–12:00 น. | **Section 1B: Data Preprocessing สำหรับ RAG (หัวข้อใหม่)** |
| | - ปัญหา: ทำไม Tabular Data ไม่สามารถใส่ RAG ได้โดยตรง |
| | - **Strategy 1: Row-to-Text Template** — แปลงทุกแถวเป็นประโยค |
| | - **Strategy 2: Data Aggregation** — รวมระดับหมู่บ้าน/อำเภอ |
| | - **Strategy 3: Column Selection** — เลือกเฉพาะคอลัมน์ที่มีความหมาย |
| | - เปรียบเทียบ: ทำไม Aggregation ดีกว่า Raw Import สำหรับ Vector Search |
| | - **Workshop:** เขียน `preprocess_uxo.py` — ทั้ง 3 Strategy |
| 12:00–13:00 น. | พักกลางวัน |
| 13:00–14:00 น. | **Section 1C: ออกแบบ Schema สำหรับ RAG** |
| | - ออกแบบตาราง `uxo_documents` ที่รองรับ Aggregated Data |
| | - ออกแบบตาราง `uxo_embeddings` สำหรับ pgvector |
| | - ออกแบบ Metadata Columns สำหรับ Hybrid Search |
| | - การติดตั้งและใช้งาน PostgreSQL + pgvector |
| | - **Workshop:** สร้างตารางและ Extension ด้วย `create_tables.py` |
| 14:00–16:00 น. | **Section 1D: นำเข้าข้อมูลที่ผ่าน Preprocessing แล้ว** |
| | - นำเข้าข้อมูล Aggregated เข้า PostgreSQL |
| | - ตรวจสอบและ Validate ข้อมูล |
| | - **Workshop:** รัน `import_data.py` และตรวจสอบผลใน pgAdmin |

---

### 📆 วันที่ 1 (ต่อ) — บ่าย Section 2
## แปลงข้อความเป็นตัวเลขที่ AI เข้าใจ (Embeddings)

| เวลา | หัวข้อ |
|------|--------|
| 14:30–16:00 น. | **Section 2: แปลงข้อความเป็นตัวเลขที่ AI เข้าใจ** |
| | - แนวคิด Embedding คืออะไร |
| | - การใช้ OpenAI API สร้าง Embeddings |
| | - การจัดเก็บ Vectors ลงใน pgvector |
| | - การทำ Similarity Search (cosine distance) |
| | - **Workshop:** แปลงข้อมูล UXO Aggregated → Embeddings |
| | - **Workshop:** เขียน Query ค้นหาข้อมูลที่คล้ายกัน |

---

### 📆 วันที่ 2 — วันอังคารที่ 5 พฤษภาคม 2569
## การสร้าง RAG (โดยไม่ใช้ Framework) — Building RAG Without Framework

| เวลา | หัวข้อ |
|------|--------|
| 09:00–12:00 น. | **Section 3: สร้างสมอง AI ด้วยมือเปล่า** |
| | - แนวคิด RAG (Retrieval-Augmented Generation) |
| | - Flow: คำถาม → Embedding → ค้นหา → บริบท → คำตอบ AI |
| | - การเขียน Python Pipeline |
| | - การจัดการบริบท (Context Management) |
| | - **เพิ่ม: Hybrid Search** — SQL Metadata Filter + Vector Search |
| | - **Workshop:** เขียนฟังก์ชัน `get_embedding()`, `search_similar()`, `generate_answer()` |
| 12:00–13:00 น. | พักกลางวัน |
| 13:00–16:00 น. | **Section 4: ทำให้ AI สนทนากับมนุษย์ได้** |
| | - การใช้งาน Chainlit |
| | - การสร้าง Chat Interface |
| | - การเชื่อมต่อ RAG เข้ากับ Chat |
| | - การจัดการบทสนทนา (Conversation Management) |
| | - **Workshop:** สร้าง Chatbot (รับคำถาม → ส่งเข้า RAG → แสดงคำตอบ) |

---

### 📆 วันที่ 3 — วันพุธที่ 6 พฤษภาคม 2569
## ฟีเจอร์ขั้นสูงและการ Deploy — Advanced Features & Deployment

| เวลา | หัวข้อ |
|------|--------|
| 09:00–12:00 น. | **Section 5: ยกระดับสู่การใช้งานจริง** |
| | - การปรับจูน Prompt เพื่อความแม่นยำ |
| | - การทำ Filtering / Metadata Search บน Aggregated Data |
| | - การ Optimize ประสิทธิภาพ |
| | - **เพิ่ม: เปรียบเทียบผล Search ระหว่าง Raw Data vs Aggregated Data** |
| 12:00–13:00 น. | พักกลางวัน |
| 13:00–16:00 น. | **Final Project: โปรเจกต์สุดท้าย** |
| | - การ Deploy (Local / Cloud) |
| | - สร้างระบบ AI Chatbot UXO ครบสมบูรณ์ |
| | - ค้นหาข้อมูลจาก Vector DB |
| | - พร้อมใช้งานใน Production |

---

## 🏆 ผลลัพธ์การเรียนรู้

ผู้เรียนจะได้ระบบที่สามารถ:

- รับคำถามเช่น **"พื้นที่ใดในลาวมีการเก็บกู้ UXO มากที่สุด?"**
- ระบบจะดำเนินการ:
  1. ค้นหาข้อมูลจาก pgvector (Vector Similarity)
  2. กรองด้วย SQL Metadata (Hybrid Search)
  3. ดึงบริบทที่เกี่ยวข้องมา
  4. ให้ AI สรุปคำตอบ
  5. แสดงผลลัพธ์ในรูปแบบที่อ่านง่ายสำหรับการใช้งานต่อ

เปรียบเสมือนการมี **"นักวิเคราะห์ข้อมูล + นักวิจัย + AI Assistant"** รวมอยู่ในระบบเดียวกัน

---

## 🛠️ Tech Stack ที่ใช้ในหลักสูตร

| เทคโนโลยี | บทบาท |
|---|---|
| **Python 3.11+** | ภาษาหลักในการพัฒนา |
| **Pandas** | Data Cleaning และ Aggregation (ใหม่) |
| **PostgreSQL 18** | ฐานข้อมูลหลัก |
| **pgvector** | Extension สำหรับจัดเก็บและค้นหา Vector |
| **OpenAI API** | สร้าง Embeddings และตอบคำถาม |
| **Chainlit** | สร้าง Chat UI |
| **Python-dotenv** | จัดการ Environment Variables |
| **psycopg2** | Python Connector สำหรับ PostgreSQL |

---

## 💰 ประมาณการต้นทุน OpenAI API

| กลยุทธ์ | จำนวน Embeddings | ค่าใช้จ่าย | เวลาประมาณ |
|---------|----------------|-----------|-----------|
| Raw Import ทั้งหมด | ~300,000 | ~$15 USD | 8-10 ชั่วโมง |
| Aggregate ระดับหมู่บ้าน | ~5,000–8,000 | ~$0.25 USD | 10–15 นาที |
| Aggregate ระดับอำเภอ | ~1,000–2,000 | ~$0.05 USD | 3–5 นาที |
| **แนะนำ: ระดับหมู่บ้าน** | **~5,000–8,000** | **~$0.25 USD** | **~15 นาที** |

---

## 📞 ติดต่อผู้จัดอบรม

**บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด**
- โทร: 02-570-8449 | มือถือ: 088-807-9770
- Line ID: @itgenius
- Email: contact@itgenius.co.th
- เว็บไซต์: www.itgenius.co.th
