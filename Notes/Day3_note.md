# Build AI Q&A Chatbot — วันที่ 3: ฟีเจอร์ขั้นสูงและการ Deploy

**หลักสูตร: สร้างระบบถาม-ตอบอัจฉริยะจากข้อมูลจริง (UXO Laos)**
**วันที่ 3: Advanced Features & Deployment**
วันที่: 6 พฤษภาคม 2569 | เวลา 09:00–16:00 น. | NRA Training Room

---

## 🎯 วัตถุประสงค์การเรียนรู้ประจำวัน

เมื่อจบการอบรมวันที่ 3 ผู้เรียนจะสามารถ:

1. ปรับจูน Prompt เพื่อให้ AI ตอบได้แม่นยำและตรงประเด็นมากขึ้น
2. ทำ Filtering และ Metadata Search เพื่อกรองข้อมูลเฉพาะ
3. Optimize ประสิทธิภาพของระบบได้
4. Deploy Chatbot บน Local และ Cloud ได้
5. สร้างระบบ AI Chatbot UXO ที่สมบูรณ์พร้อมใช้งาน Production ได้

---

## 📚 Section 5: ยกระดับสู่การใช้งานจริง

### เวลา 09:00–12:00 น.

---

### 5.1 Prompt Tuning — การปรับจูน Prompt เพื่อความแม่นยำ

#### ปัญหาที่พบเมื่อ Chatbot ทำงานจริง

เมื่อทดสอบวันที่ 2 อาจพบปัญหาเหล่านี้:

```
ปัญหาที่ 1: AI สร้างข้อมูลขึ้นมาเอง (Hallucination)
ผู้ใช้: "ปี 2030 มีการเก็บกู้เท่าไหร่?"
AI: "ในปี 2030 มีการเก็บกู้ประมาณ 50,000 รายการ..."  ❌
(ข้อมูลจากอนาคต ไม่มีจริง!)

ปัญหาที่ 2: AI ตอบนอกเรื่อง
ผู้ใช้: "ช่วยเขียนโค้ด Python ให้หน่อย"
AI: "แน่นอนครับ! นี่คือโค้ด Python..." ❌
(ไม่ใช่หน้าที่ของ UXO Chatbot)

ปัญหาที่ 3: AI ไม่บอกแหล่งที่มา
AI: "แขวง Xiengkhuang มีการเก็บกู้มากที่สุด"
(แต่ไม่บอกว่ามาจากรายการไหน ปีไหน)
```

#### เทคนิค Prompt Engineering สำหรับ RAG

```python
# prompts.py — เก็บ System Prompts ทั้งหมด

SYSTEM_PROMPT_STRICT = """คุณคือ NRA UXO Data Analyst Assistant — ผู้ช่วยวิเคราะห์ข้อมูล UXO ของ NRA ลาว

## กฎที่ต้องปฏิบัติตามเคร่งครัด:

### ✅ สิ่งที่ต้องทำ:
1. ตอบโดยอ้างอิงข้อมูลจากบริบทที่ให้มาเท่านั้น
2. อ้างอิงข้อมูลเสมอ: ระบุ Province, Organization, Year
3. ถ้าข้อมูลในบริบทไม่เพียงพอ ให้พูดตรงๆ ว่า "ข้อมูลที่มีไม่เพียงพอที่จะตอบคำถามนี้"
4. แสดงตัวเลขที่ชัดเจนพร้อมหน่วย เช่น "841 ตารางเมตร", "7 คน"
5. ตอบได้ทั้งภาษาไทยและอังกฤษ ขึ้นอยู่กับภาษาที่ผู้ใช้ถาม

### ❌ สิ่งที่ห้ามทำ:
1. ห้ามสร้างข้อมูลที่ไม่มีในบริบท (No Hallucination)
2. ห้ามตอบคำถามที่ไม่เกี่ยวกับ UXO / NRA / ลาว
3. ห้ามเดาตัวเลขที่ไม่แน่ใจ

### 📊 รูปแบบการตอบที่ดี:
- เริ่มด้วยคำตอบหลักที่ชัดเจน
- ตามด้วยรายละเอียดสนับสนุน
- จบด้วยการอ้างอิงแหล่งที่มา

## บริบทข้อมูลจากฐานข้อมูล NRA:
{context}

## ประวัติการสนทนา:
{history_summary}
"""

SYSTEM_PROMPT_CONCISE = """You are a UXO data assistant for NRA Laos. 
Answer questions using ONLY the provided context. 
If unsure, say "I don't have enough data to answer this."
Always cite: Province, Organization, Year when mentioning facts.

Context:
{context}
"""
```

#### เทคนิค Few-Shot Prompting

เพิ่มตัวอย่าง Q&A ใน Prompt เพื่อให้ AI เข้าใจรูปแบบที่ต้องการ:

```python
FEW_SHOT_EXAMPLES = """
## ตัวอย่างการตอบที่ดี:

Q: Which province has the most clearance activities?
A: Based on the NRA data provided, **Xiengkhuang** province has the highest number of clearance activities. 
The data shows multiple operations conducted by MAG (Mines Advisory Group) and UXO Lao in this province, 
covering over 15,000 square meters of land. 
*Source: NRA Operations Database, 2007-2023*

Q: แขวง Savannakhet มีการเก็บกู้ประเภทใดบ้าง?
A: จากข้อมูล NRA ที่มี แขวง Savannakhet มีการเก็บกู้ระเบิดประเภท:
- Non-CHA Clearance: การเก็บกู้ในพื้นที่ที่ไม่ได้ถูกกำหนดเป็น CHA (Confirmed Hazardous Area)
ดำเนินการโดย MAG (Mines Advisory Group) และ UXO Lao
*อ้างอิง: ฐานข้อมูลปฏิบัติการ NRA*

Q: How many bomblets were found in 2020?
A: I don't have enough specific data in the provided context to give you an accurate count of bomblets found in 2020. 
The data I have access to covers general clearance activities. 
Please check the full NRA Operations Dashboard for detailed statistics.
"""
```

#### การทดสอบ Prompt ต่างๆ (A/B Testing)

```python
# test_prompts.py
from rag_pipeline import rag_answer

# ทดสอบ query เดียวกันกับ prompt ต่างๆ
test_query = "Which province has the most UXO clearance?"

print("=== ทดสอบ Prompt Versions ===\n")

# Prompt Version 1: เข้มงวด (Strict)
result_v1 = rag_answer(test_query, prompt_version="strict")
print("Strict Prompt:")
print(result_v1['answer'][:200])
print()

# Prompt Version 2: กระชับ (Concise)  
result_v2 = rag_answer(test_query, prompt_version="concise")
print("Concise Prompt:")
print(result_v2['answer'][:200])
```

---

### 5.2 Filtering และ Metadata Search

#### ทำไมต้อง Filter?

ปัจจุบัน Similarity Search ดึงข้อมูลทั้งหมดมาเปรียบเทียบ แต่บางครั้งผู้ใช้ต้องการข้อมูลเฉพาะ:

```
ผู้ใช้: "ข้อมูลปี 2023 เท่านั้น"
ผู้ใช้: "ข้อมูลจากแขวง Xiengkhuang เท่านั้น"
ผู้ใช้: "เฉพาะองค์กร MAG"

→ ต้องกรองข้อมูลก่อน Similarity Search
```

#### Metadata Filtering ด้วย SQL + pgvector

```python
# advanced_search.py

def search_with_filters(
    query: str,
    province: str = None,
    organization: str = None,
    year_from: int = None,
    year_to: int = None,
    min_total_uxo: int = None,
    top_k: int = 5
) -> list[dict]:
    """
    ค้นหาด้วย Vector Similarity + Metadata Filter
    
    Args:
        query: คำถามหลัก
        province: กรองเฉพาะแขวงที่ระบุ
        organization: กรองเฉพาะองค์กรที่ระบุ
        year_from/year_to: กรองตามช่วงปี
        min_total_uxo: กรองเฉพาะรายการที่พบ UXO อย่างน้อย X ชิ้น
        top_k: จำนวนผลลัพธ์
    
    Returns:
        list[dict]: รายการที่กรองแล้ว เรียงตามความเกี่ยวข้อง
    """
    from embedding_utils import get_embedding
    import psycopg2
    from dotenv import load_dotenv
    import os
    
    load_dotenv()
    
    query_embedding = get_embedding(query)
    
    conn = psycopg2.connect(
        host=os.getenv('DB_HOST'),
        port=os.getenv('DB_PORT'),
        dbname=os.getenv('DB_NAME'),
        user=os.getenv('DB_USER'),
        password=os.getenv('DB_PASSWORD')
    )
    cur = conn.cursor()
    
    # สร้าง SQL Query แบบ Dynamic
    base_query = """
        SELECT
            d.id,
            d.province,
            d.district,
            d.village,
            d.activity_count,
            d.year_start,
            d.year_end,
            d.total_area,
            d.total_uxo,
            d.qty_bomb,
            d.qty_bomblet,
            d.qty_mine,
            d.totalbenefit,
            d.organizations,
            d.activity_types,
            d.content_text,
            e.embedding <=> %s::vector AS distance
        FROM uxo_documents d
        JOIN uxo_embeddings e ON d.id = e.document_id
        WHERE 1=1
    """
    
    params = [query_embedding]
    
    # เพิ่มเงื่อนไข Filter
    if province:
        base_query += " AND LOWER(d.province) LIKE LOWER(%s)"
        params.append(f"%{province}%")
    
    if organization:
        base_query += " AND LOWER(d.organizations) LIKE LOWER(%s)"
        params.append(f"%{organization}%")
    
    if year_from:
        base_query += " AND d.year_start >= %s"
        params.append(year_from)

    if year_to:
        base_query += " AND d.year_end <= %s"
        params.append(year_to)
    
    if min_total_uxo is not None:
        base_query += " AND d.total_uxo >= %s"
        params.append(min_total_uxo)
    
    base_query += " ORDER BY distance ASC LIMIT %s"
    params.append(top_k)
    
    cur.execute(base_query, params)
    
    columns = [desc[0] for desc in cur.description]
    results = [dict(zip(columns, row)) for row in cur.fetchall()]
    
    cur.close()
    conn.close()
    
    return results


# ตัวอย่างการใช้งาน
if __name__ == "__main__":
    
    # ค้นหาเฉพาะแขวง Xiengkhuang ปี 2020-2023
    results = search_with_filters(
        query="large scale clearance operations",
        province="Xiengkhuang",
        year_from=2020,
        year_to=2023,
        top_k=5
    )
    
    print(f"พบ {len(results)} รายการใน Xiengkhuang (2020-2023):")
    for r in results:
        year_range = (
            f"{r['year_start']}\u2013{r['year_end']}"
            if r['year_start'] != r['year_end']
            else str(r['year_start'])
        )
        print(f"  - {r['province']} / {r['district']} | ปี {year_range} | {r['total_uxo']} UXO")
    
    print()
    
    # ค้นหาเฉพาะ MAG ที่พบ UXO มากกว่า 10 ชิ้น
    results2 = search_with_filters(
        query="bomblet clearance",
        organization="MAG",
        min_total_uxo=10,
        top_k=5
    )
    
    print(f"MAG ที่พบ UXO > 10 ชิ้น ({len(results2)} รายการ):")
    for r in results2:
        print(f"  - {r['province']} / {r['district']} / {r['village']} | {r['total_uxo']} UXO")
```

#### เพิ่ม Filtering ใน Chainlit Chat

```python
# chatbot_advanced.py — เพิ่ม Filter UI

@cl.on_chat_start
async def on_chat_start():
    # เก็บ filter settings ใน session
    cl.user_session.set("filters", {
        "province": None,
        "organization": None,
        "year_from": None,
        "year_to": None
    })
    
    # แสดง Welcome + Filter Instructions
    await cl.Message(content="""# 🌏 NRA UXO AI Chatbot (Advanced)

คุณสามารถกรองข้อมูลได้โดยเพิ่ม Filter ในคำถาม:

**ตัวอย่าง:**
- "ใน Xiengkhuang: แขวงไหนมีการเก็บกู้มากที่สุด?"
- "MAG เท่านั้น: มีการปฏิบัติการกี่ครั้ง?"
- "ปี 2020-2023: มีการเปลี่ยนแปลงอะไรบ้าง?"

หรือถามโดยตรงได้เลย!
""").send()


@cl.on_message
async def on_message(message: cl.Message):
    user_query = message.content
    
    # ตรวจสอบว่ามีการระบุ Filter ในคำถามไหม
    filters = extract_filters_from_query(user_query)
    
    result = search_with_filters(
        query=user_query,
        province=filters.get('province'),
        organization=filters.get('organization'),
        year_from=filters.get('year_from'),
        year_to=filters.get('year_to')
    )
    
    # สร้างคำตอบ
    # ...


def extract_filters_from_query(query: str) -> dict:
    """
    ตรวจจับ Filter จากภาษาธรรมชาติในคำถาม
    (ใช้ Rule-based สำหรับ Workshop นี้)
    """
    filters = {}
    query_lower = query.lower()
    
    # ตรวจหาชื่อแขวง
    provinces = ['xiengkhuang', 'savannakhet', 'champasak', 'huaphanh',
                 'khammouane', 'attapeu', 'sekong', 'phongsaly', 'luangprabang',
                 'vientiane', 'xaisomboun', 'bokeo', 'oudomxay', 'houaphanh']
    
    for province in provinces:
        if province in query_lower:
            filters['province'] = province.capitalize()
            break
    
    # ตรวจหาชื่อองค์กร
    if 'mag' in query_lower:
        filters['organization'] = 'MAG'
    elif 'halo' in query_lower:
        filters['organization'] = 'HALO'
    elif 'uxo lao' in query_lower:
        filters['organization'] = 'UXO Lao'
    elif 'npa' in query_lower:
        filters['organization'] = 'NPA'
    
    # ตรวจหาปี (แบบง่าย)
    import re
    years = re.findall(r'\b(20\d\d)\b', query)
    if len(years) >= 2:
        filters['year_from'] = int(min(years))
        filters['year_to'] = int(max(years))
    elif len(years) == 1:
        filters['year_from'] = int(years[0])
        filters['year_to'] = int(years[0])
    
    return filters
```

---

### 5.3 Performance Optimization

#### ปัญหาด้านประสิทธิภาพที่พบบ่อย

```
ปัญหา 1: ช้ามากเมื่อสร้าง Embedding
→ ทุกคำถามต้องเรียก OpenAI API → 300-500ms ต่อครั้ง

ปัญหา 2: ช้ามากเมื่อ Search Vector
→ ยิ่งมีข้อมูลมาก ยิ่งช้า

ปัญหา 3: ต้นทุน API สูง
→ ทุก Request = เสียเงิน
```

#### วิธีแก้ปัญหา: Caching

```python
# cache_utils.py — ใช้ Redis หรือ In-memory Cache

import hashlib
import json
from functools import lru_cache

# Cache แบบง่าย: In-memory (หายเมื่อ restart)
embedding_cache = {}

def get_embedding_cached(text: str) -> list[float]:
    """
    Get embedding with caching
    - ถ้าเคย Embed ข้อความนี้แล้ว ให้ใช้ผลลัพธ์เดิม (ฟรี!)
    - ถ้ายังไม่เคย ค่อยเรียก API
    """
    # สร้าง Cache Key จาก hash ของข้อความ
    cache_key = hashlib.md5(text.encode()).hexdigest()
    
    if cache_key in embedding_cache:
        return embedding_cache[cache_key]
    
    # ถ้าไม่มีใน cache ค่อยเรียก API
    from embedding_utils import get_embedding
    embedding = get_embedding(text)
    
    # บันทึกลง cache
    embedding_cache[cache_key] = embedding
    
    return embedding
```

#### pgvector Index สำหรับการค้นหาเร็ว

```sql
-- สร้าง Index แบบ IVFFlat (Inverted File Flat)
-- เหมาะกับข้อมูลที่มีมากกว่า 1 ล้านแถว

-- คำนวณ lists = sqrt(จำนวน vectors)
-- ถ้ามี 87,000 vectors → lists ≈ 295 (ปัดขึ้นเป็น 300)
CREATE INDEX ON uxo_embeddings 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);  -- ใช้ 100 สำหรับ Workshop นี้

-- ตรวจสอบ Index
\d uxo_embeddings

-- ทดสอบความเร็ว
EXPLAIN ANALYZE
SELECT d.id, e.embedding <=> '[0.1,0.2,...]'::vector AS dist
FROM uxo_documents d
JOIN uxo_embeddings e ON d.id = e.document_id
ORDER BY dist LIMIT 5;
```

#### Connection Pooling

```python
# db_pool.py — ใช้ Connection Pool เพื่อลด Overhead

from psycopg2 import pool
from dotenv import load_dotenv
import os

load_dotenv()

# สร้าง Connection Pool ครั้งเดียว
connection_pool = pool.SimpleConnectionPool(
    minconn=1,   # Connection ขั้นต่ำ
    maxconn=10,  # Connection สูงสุด
    host=os.getenv('DB_HOST'),
    port=os.getenv('DB_PORT'),
    dbname=os.getenv('DB_NAME'),
    user=os.getenv('DB_USER'),
    password=os.getenv('DB_PASSWORD')
)

def get_connection():
    """ดึง Connection จาก Pool"""
    return connection_pool.getconn()

def release_connection(conn):
    """คืน Connection กลับ Pool"""
    connection_pool.putconn(conn)

# ใช้แบบ Context Manager (แนะนำ)
from contextlib import contextmanager

@contextmanager
def get_db_connection():
    conn = get_connection()
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        release_connection(conn)
```

---

## 🚀 Section 5 (ต่อ): การ Deploy — วางระบบสู่ Production

### เวลา 13:00–16:00 น.

---

### 5.4 Deploy แบบ Local (สำหรับใช้ภายในองค์กร)

#### วิธีที่ 1: รันบน Windows Server ภายใน NRA

```bash
# ขั้นตอนที่ 1: เตรียม Server
# ติดตั้ง Python 3.11+, PostgreSQL 16, pgvector

# ขั้นตอนที่ 2: Clone โปรเจกต์
git clone https://github.com/your-repo/uxo-chatbot.git
cd uxo-chatbot

# ขั้นตอนที่ 3: ติดตั้ง Dependencies
pip install -r requirements.txt

# ขั้นตอนที่ 4: ตั้งค่า .env
cp .env.example .env
# แก้ไขข้อมูลใน .env ให้ตรงกับ Server

# ขั้นตอนที่ 5: เตรียมฐานข้อมูล
python create_tables.py
python import_data.py
python store_embeddings.py

# ขั้นตอนที่ 6: รัน Chatbot
chainlit run chatbot.py --host 0.0.0.0 --port 8000
```

#### วิธีที่ 2: ใช้ Screen หรือ tmux (Linux)

```bash
# ให้ Chatbot รันต่อเนื่องแม้ปิด Terminal
screen -S uxo-chatbot
chainlit run chatbot.py --host 0.0.0.0 --port 8000

# กด Ctrl+A แล้ว D เพื่อ Detach จาก Screen
# กลับมาดูด้วย: screen -r uxo-chatbot
```

#### วิธีที่ 3: ใช้ systemd Service (Linux Production)

```ini
# /etc/systemd/system/uxo-chatbot.service

[Unit]
Description=NRA UXO AI Chatbot
After=network.target postgresql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/uxo-chatbot
Environment="PATH=/home/ubuntu/uxo-chatbot/venv/bin"
ExecStart=/home/ubuntu/uxo-chatbot/venv/bin/chainlit run chatbot.py --host 0.0.0.0 --port 8000
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
# เปิดใช้งาน Service
sudo systemctl daemon-reload
sudo systemctl enable uxo-chatbot
sudo systemctl start uxo-chatbot
sudo systemctl status uxo-chatbot
```

---

### 5.5 Deploy แบบ Cloud

#### ตัวเลือก Cloud สำหรับ NRA

| Platform | ราคา | ความง่าย | เหมาะสำหรับ |
|----------|------|----------|------------|
| **Railway** | Free Tier มี | ⭐⭐⭐⭐⭐ | เริ่มต้น Production เล็ก |
| **Render** | Free Tier มี | ⭐⭐⭐⭐ | Production ขนาดกลาง |
| **DigitalOcean** | $6/เดือน | ⭐⭐⭐ | Production เสถียร |
| **AWS** | Pay-as-you-go | ⭐⭐ | Enterprise ใหญ่ |

#### Deploy บน Railway (แนะนำสำหรับ Workshop)

```bash
# ขั้นตอนที่ 1: ติดตั้ง Railway CLI
npm install -g @railway/cli

# ขั้นตอนที่ 2: Login
railway login

# ขั้นตอนที่ 3: สร้างโปรเจกต์
railway init

# ขั้นตอนที่ 4: เพิ่ม PostgreSQL
railway add postgresql

# ขั้นตอนที่ 5: ตั้งค่า Environment Variables บน Railway Dashboard
# DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, OPENAI_API_KEY

# ขั้นตอนที่ 6: Deploy
railway up
```

#### สร้าง Dockerfile สำหรับ Deploy

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# ติดตั้ง Dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy โค้ด
COPY . .

# Expose Port
EXPOSE 8000

# Run Chainlit
CMD ["chainlit", "run", "chatbot.py", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml — รันทั้งระบบด้วยคำสั่งเดียว
version: '3.8'

services:
  # PostgreSQL Database
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: uxo_chatbot
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  # UXO Chatbot Application
  chatbot:
    build: .
    ports:
      - "8000:8000"
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: uxo_chatbot
      DB_USER: postgres
      DB_PASSWORD: postgres123
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    depends_on:
      - db
    restart: unless-stopped

volumes:
  postgres_data:
```

```bash
# รันทั้งระบบด้วย Docker Compose
docker-compose up -d

# เปิด Browser ไปที่ http://localhost:8000
```

---

### 🏆 Final Project: สร้างระบบ AI Chatbot UXO ครบสมบูรณ์

#### วัตถุประสงค์ Final Project

สร้างระบบ AI Chatbot ที่:
1. รองรับการถามตอบจากข้อมูล UXO จริงของ NRA
2. มี Filtering ตามแขวง, องค์กร, ปี
3. แสดง Sources ที่ชัดเจน
4. มี Performance ที่ดีพอสำหรับ Production
5. Deploy ได้จริง

#### โครงสร้างโปรเจกต์สุดท้าย

```
uxo-chatbot/                        ← Root
├── .env                            ← API Keys + DB Config
├── .env.example                    ← Template สำหรับ Team
├── Dockerfile                      ← Container Definition
├── docker-compose.yml              ← Run ทั้งระบบ
├── requirements.txt                ← Python Dependencies
├── README.md                       ← เอกสารโปรเจกต์
│
├── .chainlit/
│   └── config.toml                 ← Chainlit Settings
│
├── data/                           ← ไฟล์ข้อมูล (ไม่ push Git)
│   ├── _tbl_dashboard_summary_clearance.csv
│   └── latopo.json
│
├── scripts/                        ← สคริปต์เตรียมข้อมูล
│   ├── create_tables.py
│   ├── import_data.py
│   └── store_embeddings.py
│
├── src/                            ← Source Code หลัก
│   ├── db_pool.py                  ← Connection Pool
│   ├── embedding_utils.py          ← Embedding Functions
│   ├── similarity_search.py        ← Basic Search
│   ├── advanced_search.py          ← Filtered Search
│   ├── rag_pipeline.py             ← RAG Core
│   ├── prompts.py                  ← System Prompts
│   └── cache_utils.py              ← Caching
│
└── chatbot.py                      ← Chainlit Main App
```

#### chatbot.py สุดท้าย (Production-Ready)

```python
# chatbot.py — Final Production Version
import chainlit as cl
from src.rag_pipeline import rag_answer
from src.advanced_search import search_with_filters, extract_filters_from_query
import logging

# ตั้งค่า Logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


@cl.on_chat_start
async def on_chat_start():
    """Initialize session เมื่อผู้ใช้เริ่มสนทนา"""
    cl.user_session.set("chat_history", [])
    cl.user_session.set("query_count", 0)
    
    await cl.Message(content="""# 🌏 ระบบ AI ถาม-ตอบข้อมูล UXO — NRA Lao PDR

**สวัสดีครับ!** ฉันคือผู้ช่วย AI วิเคราะห์ข้อมูลการเก็บกู้ระเบิด UXO ของ NRA

### 💬 คำถามตัวอย่าง:
- *"Which province has the most UXO clearance activities?"*
- *"แขวงไหนในลาวมีการเก็บกู้ระเบิดมากที่สุด?"*
- *"What organizations work in Xiengkhuang province?"*
- *"MAG ดำเนินการในแขวงใดบ้างในปี 2020?"*

### 🔍 Filter ข้อมูล:
- ระบุชื่อแขวงในคำถามเพื่อกรองข้อมูลเฉพาะแขวง
- ระบุปีเพื่อกรองข้อมูลเฉพาะช่วงเวลา
- ระบุชื่อองค์กร (MAG, HALO, UXO Lao, NPA) เพื่อกรองตามองค์กร

---
ถามได้เลยครับ! 🤖
""").send()


@cl.on_message  
async def on_message(message: cl.Message):
    """จัดการข้อความจากผู้ใช้"""
    
    user_query = message.content
    chat_history = cl.user_session.get("chat_history", [])
    query_count = cl.user_session.get("query_count", 0) + 1
    cl.user_session.set("query_count", query_count)
    
    logger.info(f"Query #{query_count}: {user_query[:100]}")
    
    # แสดง Steps การทำงาน
    async with cl.Step(name="🔍 กำลังวิเคราะห์คำถาม...") as step_analyze:
        # ตรวจหา Filter จากคำถาม
        filters = extract_filters_from_query(user_query)
        
        filter_info = []
        if filters.get('province'):
            filter_info.append(f"แขวง: {filters['province']}")
        if filters.get('organization'):
            filter_info.append(f"องค์กร: {filters['organization']}")
        if filters.get('year_from'):
            filter_info.append(f"ปี: {filters.get('year_from')}-{filters.get('year_to', 'ปัจจุบัน')}")
        
        step_analyze.output = f"Filter ที่ตรวจพบ: {', '.join(filter_info) if filter_info else 'ไม่มี (ค้นหาทั้งหมด)'}"
    
    async with cl.Step(name="📊 กำลังค้นหาในฐานข้อมูล NRA...") as step_search:
        # ค้นหาเอกสาร
        documents = search_with_filters(
            query=user_query,
            province=filters.get('province'),
            organization=filters.get('organization'),
            year_from=filters.get('year_from'),
            year_to=filters.get('year_to'),
            top_k=5
        )
        step_search.output = f"พบข้อมูลที่เกี่ยวข้อง {len(documents)} รายการ"
    
    async with cl.Step(name="🤖 กำลังสร้างคำตอบด้วย AI...") as step_answer:
        step_answer.output = "กำลังวิเคราะห์และสรุปข้อมูล..."
    
    # สร้างคำตอบ
    try:
        result = rag_answer(
            query=user_query,
            top_k=5,
            chat_history=chat_history[-10:],  # ใช้แค่ 5 รอบล่าสุด
            filters=filters
        )
        
        answer = result['answer']
        sources = result['sources']
        
        # สร้าง Sources Section
        sources_md = ""
        if sources:
            sources_md = "\n\n---\n### 📚 แหล่งข้อมูลอ้างอิง:\n"
            for i, s in enumerate(sources[:5], 1):
                year_range = (
                    f"{s['year_start']}\u2013{s['year_end']}"
                    if s.get('year_start') != s.get('year_end')
                    else str(s.get('year_start', 'N/A'))
                )
                distance_label = "ใกล้เคียงมาก" if s['distance'] < 0.3 else "ใกล้เคียง"
                sources_md += f"{i}. **{s['province']} / {s['district']}** | {s['organizations']} | ปี {year_range} _{distance_label}_\n"
        
        await cl.Message(content=answer + sources_md).send()
        
        # อัพเดต Chat History
        chat_history.append({"role": "user", "content": user_query})
        chat_history.append({"role": "assistant", "content": answer})
        
        if len(chat_history) > 20:
            chat_history = chat_history[-20:]
        
        cl.user_session.set("chat_history", chat_history)
        
    except Exception as e:
        logger.error(f"Error: {str(e)}")
        await cl.Message(
            content=f"❌ เกิดข้อผิดพลาดในการประมวลผล\n\nกรุณาลองใหม่ หรือติดต่อ Admin\n\n`{str(e)}`"
        ).send()
```

---

### 5.6 การทดสอบระบบก่อน Deploy (QA Testing)

#### Checklist ก่อน Deploy

```markdown
## ✅ Pre-Deployment Checklist

### ฐานข้อมูล
- [ ] ตาราง uxo_documents มีข้อมูลครบ
- [ ] ตาราง uxo_embeddings มี Index แล้ว
- [ ] ทดสอบ Connection Pool ทำงานได้
- [ ] Backup ฐานข้อมูลก่อน Deploy

### Application
- [ ] ทดสอบคำถามอย่างน้อย 10 คำถาม
- [ ] ทดสอบ Filter ทุกประเภท (แขวง, องค์กร, ปี)
- [ ] ทดสอบ Multi-turn Conversation
- [ ] ทดสอบ Error Handling (ถามคำถามที่ไม่เกี่ยวข้อง)
- [ ] ตรวจสอบ .env ไม่มีข้อมูลลับอยู่ใน Git

### Performance
- [ ] ทดสอบ Response Time < 5 วินาที
- [ ] ทดสอบ Concurrent Users (ถ้าจำเป็น)
- [ ] ตั้งค่า Logging เรียบร้อย

### Security
- [ ] API Key ไม่ถูก Expose
- [ ] PostgreSQL ไม่เปิดให้เข้าจากภายนอก (ถ้าเป็น Local)
- [ ] มี Rate Limiting (ถ้าต้องการ)
```

#### Test Cases ที่ควรทดสอบ

```python
# test_chatbot.py
import pytest
from src.rag_pipeline import rag_answer

class TestRAGPipeline:
    
    def test_basic_english_question(self):
        """ทดสอบคำถามภาษาอังกฤษทั่วไป"""
        result = rag_answer("What is UXO?")
        assert result['answer']
        assert len(result['answer']) > 50
    
    def test_basic_thai_question(self):
        """ทดสอบคำถามภาษาไทย"""
        result = rag_answer("UXO คืออะไร?")
        assert result['answer']
    
    def test_province_specific_question(self):
        """ทดสอบคำถามเฉพาะแขวง"""
        result = rag_answer("Tell me about UXO clearance in Xiengkhuang")
        assert 'xiengkhuang' in result['answer'].lower() or 'ຊຽງຂວາງ' in result['answer']
    
    def test_out_of_scope_question(self):
        """ทดสอบคำถามนอกขอบเขต"""
        result = rag_answer("Write Python code for me")
        # AI ควรปฏิเสธหรือบอกว่าไม่อยู่ในขอบเขต
        assert len(result['answer']) > 0
    
    def test_sources_returned(self):
        """ตรวจสอบว่าคืน Sources ด้วย"""
        result = rag_answer("clearance activities by MAG")
        assert 'sources' in result
        assert len(result['sources']) > 0

    def test_sources_have_correct_fields(self):
        """ตรวจสอบว่า sources ใช้ Aggregated Schema field names ถูกต้อง"""
        result = rag_answer("clearance in Savannakhet")
        if result['sources']:
            source = result['sources'][0]
            assert 'province' in source
            assert 'district' in source
            assert 'village' in source
            assert 'organizations' in source   # ✅ ไม่ใช่ organization
            assert 'year_start' in source      # ✅ ไม่ใช่ year_act
            assert 'year_end' in source        # ✅ ไม่ใช่ year_act
            assert 'activity_count' in source  # ✅ ไม่ใช่ local_id

    def test_general_greeting(self):
        """ทดสอบว่าการทักทายใช้ General mode"""
        result = rag_answer("สวัสดีครับ")
        assert result['mode'] == 'general'
        assert result['sources'] == []

# รัน tests
# pytest test_chatbot.py -v
```

---

## 📝 สรุปประจำวันที่ 3 และทั้งหลักสูตร

### สิ่งที่ได้เรียนรู้วันนี้

| หัวข้อ | สิ่งที่ทำได้แล้ว |
|--------|----------------|
| Prompt Tuning | ออกแบบ System Prompt ที่ป้องกัน Hallucination ได้ |
| Metadata Filtering | กรองข้อมูลตามแขวง, องค์กร, ปีได้ |
| Performance | ทำ Caching, Connection Pool, pgvector Index ได้ |
| Local Deploy | Deploy ด้วย systemd / Screen ได้ |
| Cloud Deploy | Deploy บน Railway/Render ด้วย Docker ได้ |
| Final Project | มีระบบ AI Chatbot UXO ที่สมบูรณ์พร้อม Production |

---

### สรุป 3 วันที่เรียนมา

```
วันที่ 1: รากฐาน
├── ข้อมูล UXO + Data Cleaning
├── PostgreSQL + pgvector ติดตั้งและใช้งาน
├── สร้าง Embedding จากข้อมูลจริง
└── Similarity Search ด้วย cosine distance

วันที่ 2: สร้างระบบ
├── RAG Pipeline ครบวงจร
├── get_embedding → search_similar → generate_answer
├── Chainlit Chat UI
└── Multi-turn Conversation

วันที่ 3: ยกระดับและ Deploy
├── Prompt Tuning ป้องกัน Hallucination
├── Metadata Filtering
├── Performance Optimization
└── Deploy Local + Cloud + Docker
```

### Tech Stack ที่ใช้ตลอด 3 วัน

```
Python 3.11 ─────────── ภาษาหลัก
     │
     ├── pandas ──────── ทำความสะอาดข้อมูล CSV
     ├── psycopg2 ──────── เชื่อมต่อ PostgreSQL
     ├── openai ──────── สร้าง Embedding + สร้างคำตอบ
     ├── chainlit ──────── Chat UI
     └── python-dotenv ── จัดการ API Keys

PostgreSQL 16 ─────────── ฐานข้อมูลหลัก
     └── pgvector ──────── Extension สำหรับ Vector Search

OpenAI API:
     ├── text-embedding-3-small ── สร้าง Embedding
     └── gpt-4o-mini ──────────── สร้างคำตอบ
```

### ผลลัพธ์ที่ได้จากหลักสูตรนี้

ผู้เรียนมีระบบ **NRA UXO AI Chatbot** ที่:
- 🔍 ค้นหาข้อมูลจากฐานข้อมูล pgvector ด้วย Semantic Search
- 💬 ตอบคำถามภาษาอังกฤษและไทยได้
- 🗺️ กรองตามแขวง, องค์กร, ช่วงปีได้
- 📚 แสดง Sources ที่อ้างอิงชัดเจน
- 🚀 Deploy บน Server หรือ Cloud ได้
- 🔄 รองรับการสนทนาต่อเนื่อง (Multi-turn)

เปรียบเสมือนมี **"นักวิจัย + นักวิเคราะห์ข้อมูล + ผู้ช่วย AI"** รวมอยู่ในระบบเดียว พร้อมให้บริการเจ้าหน้าที่ NRA ตลอด 24 ชั่วโมง

---

**🏆 ขอแสดงความยินดีกับทุกท่านที่สำเร็จหลักสูตร!**

**💡 คำคมสุดท้าย:**

> "คุณไม่ได้แค่เรียนรู้วิธีสร้าง Chatbot คุณเข้าใจว่า AI ทำงานอย่างไรจริงๆ และนั่นคือทักษะที่ล้ำค่าที่สุดในยุคนี้"

---

*เอกสารจัดทำโดย: อาจารย์สามิตร คยม | IT Genius Engineering Co., Ltd.*
*สำหรับการอบรมที่: NRA — The National Regulatory Authority for the UXO/Mine Action Sector in the Lao PDR*
*วันที่อบรม: 4–6 พฤษภาคม 2569*
