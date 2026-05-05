# Build AI Q&A Chatbot — วันที่ 2: สร้าง RAG โดยไม่ใช้ Framework

**หลักสูตร: สร้างระบบถาม-ตอบอัจฉริยะจากข้อมูลจริง (UXO Laos)**
**วันที่ 2: Building RAG (Without Framework)**
วันที่: 5 พฤษภาคม 2569 | เวลา 09:00–16:00 น. | NRA Training Room

---

## 🎯 วัตถุประสงค์การเรียนรู้ประจำวัน

เมื่อจบการอบรมวันที่ 2 ผู้เรียนจะสามารถ:

1. อธิบาย Flow การทำงานของ RAG (Retrieval-Augmented Generation) ได้อย่างละเอียด
2. เขียนฟังก์ชัน `get_embedding()`, `search_similar()`, `generate_answer()` ได้ด้วยตัวเอง
3. จัดการ Context สำหรับส่งให้ AI ได้อย่างมีประสิทธิภาพ
4. ติดตั้งและใช้งาน Chainlit สร้าง Chat UI ได้
5. เชื่อมต่อ RAG Pipeline เข้ากับ Chainlit ได้
6. จัดการบทสนทนาแบบ Multi-turn ได้

---

## 📚 Section 3: สร้างสมอง AI ด้วยมือเปล่า

### เวลา 09:00–12:00 น.

---

### 3.1 RAG คืออะไร? และทำไมไม่ใช้ Framework?

#### RAG (Retrieval-Augmented Generation)

**RAG** คือเทคนิคที่ทำให้ AI สามารถตอบคำถามจากข้อมูลของเราได้ โดยการ **ดึงข้อมูลที่เกี่ยวข้อง (Retrieve)** มาเป็นบริบท แล้วค่อย **สร้างคำตอบ (Generate)**

```
โดยไม่มี RAG:
ผู้ใช้: "แขวงไหนในลาวมีการเก็บกู้ UXO มากที่สุด?"
AI: "ผมไม่มีข้อมูลเกี่ยวกับ UXO ในลาวครับ..." ❌

โดยมี RAG:
ผู้ใช้: "แขวงไหนในลาวมีการเก็บกู้ UXO มากที่สุด?"
RAG: [ค้นหาข้อมูลจาก pgvector → ดึงบริบทที่เกี่ยวข้อง]
AI: "จากข้อมูล NRA แขวง Xiengkhuang มีการเก็บกู้มากที่สุดด้วย
     12,345 รายการ รองลงมาคือ Savannakhet..." ✅
```

#### ทำไมไม่ใช้ LangChain หรือ LlamaIndex?

Framework เหล่านี้ทำงานได้ แต่มีข้อเสีย:

| ข้อเสียของ Framework | ทำไมเราสร้างเอง |
|---------------------|----------------|
| ซ่อนกลไกจริง ไม่รู้ว่าทำอะไร | เข้าใจทุกขั้นตอน |
| Debug ยากมากเมื่อผิดพลาด | แก้ Bug ได้เองทันที |
| Update บ่อย API เปลี่ยน | Code มีความเสถียร |
| Dependency มากเกินไป | Code เบาและเร็ว |
| เรียนรู้ตาม Framework ไม่ได้ความรู้จริง | ได้ความรู้พื้นฐานจริง |

**💡 เคล็ดลับ:** เปรียบเหมือนการเรียนคำนวณ — ต้องเข้าใจหลักการก่อน ค่อยใช้เครื่องคิดเลข ถ้าใช้เครื่องคิดเลขตั้งแต่แรกก็จะไม่เข้าใจจริงๆ

---

### 3.2 Flow การทำงานของ RAG แบบละเอียด

#### ภาพรวม RAG Pipeline

```
                     [ RAG Pipeline ]
                     
ผู้ใช้ถาม: "แขวงไหนมี UXO เยอะ?"
     │
     ▼
Step 1: แปลง Query เป็น Embedding
     │  get_embedding("แขวงไหนมี UXO เยอะ?")
     │  → [0.23, -0.45, 0.78, ...]  (Vector)
     │
     ▼
Step 2: ค้นหาข้อมูลที่เกี่ยวข้อง
     │  search_similar(query_vector, top_k=5)
     │  → ดึง 5 เอกสารที่ใกล้เคียงที่สุดจาก pgvector
     │
     ▼
Step 3: สร้าง Context (บริบท)
     │  รวม content_text ของเอกสาร 5 ชิ้น
     │  → "เอกสาร 1: ... เอกสาร 2: ... เอกสาร 3: ..."
     │
     ▼
Step 4: ส่งให้ AI สร้างคำตอบ
     │  generate_answer(query, context)
     │  → ส่ง Prompt ที่มีบริบทให้ OpenAI
     │
     ▼
ผลลัพธ์: "จากข้อมูล NRA แขวง Xiengkhuang มีการเก็บกู้..."
```

#### ทำความเข้าใจแต่ละ Step

**Step 1: Query Embedding**

```python
# ขั้นตอนนี้เราทำไปแล้วในวันที่ 1!
query = "แขวงไหนในลาวมีการเก็บกู้ UXO มากที่สุด?"
query_embedding = get_embedding(query)
# ได้ Vector ขนาด 1536 มิติ
```

**Step 2: Vector Search**

```python
# ค้นหาเอกสารที่คล้ายกับ query มากที่สุด
similar_docs = search_similar(query, top_k=5)
# ได้เอกสาร 5 ชิ้นที่เกี่ยวข้องมากที่สุด
```

**Step 3: Context Building**

```python
# รวมข้อมูลจากเอกสารที่ค้นพบ
context_parts = []
for doc in similar_docs:
    context_parts.append(doc['content_text'])
context = "\n\n---\n\n".join(context_parts)
# บริบทที่สร้างได้จะถูกส่งให้ AI ต่อไป
```

**Step 4: AI Generation**

```python
# ส่งให้ OpenAI ตอบคำถามโดยอ้างอิงบริบท
answer = generate_answer(query, context)
```

---

### 3.3 การเขียน Python Pipeline

#### โครงสร้างโปรเจกต์วันที่ 2

```
uxo-chatbot/
├── .env
├── create_tables.py        (จากวันที่ 1)
├── import_data.py          (จากวันที่ 1)
├── embedding_utils.py      (จากวันที่ 1)
├── store_embeddings.py     (จากวันที่ 1)
├── similarity_search.py    (จากวันที่ 1)
├── rag_pipeline.py         ← ใหม่! RAG Pipeline หลัก
├── chatbot.py              ← ใหม่! Chainlit App
└── requirements.txt        ← ใหม่! Dependencies
```

#### สร้าง RAG Pipeline หลัก

```python
# rag_pipeline.py
from openai import OpenAI
from embedding_utils import get_embedding
from similarity_search import search_similar
from dotenv import load_dotenv
import os

load_dotenv()

client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))

# =========================================
# ฟังก์ชันหลัก 3 ตัวที่ RAG ต้องการ
# =========================================

def get_embedding_for_query(query: str) -> list[float]:
    """
    Step 1: แปลง Query เป็น Embedding Vector
    (ใช้ฟังก์ชันเดียวกับที่สร้าง Embedding ของเอกสาร)
    """
    return get_embedding(query)


def search_relevant_documents(query: str, top_k: int = 5) -> list[dict]:
    """
    Step 2: ค้นหาเอกสารที่เกี่ยวข้องกับ Query มากที่สุด
    
    Args:
        query: คำถามจากผู้ใช้
        top_k: จำนวนเอกสารที่ต้องการดึงมา
    
    Returns:
        list[dict]: รายการเอกสารที่เกี่ยวข้อง
    """
    return search_similar(query, top_k=top_k)


def build_context(documents: list[dict]) -> str:
    """
    Step 3: สร้าง Context จากเอกสารที่ค้นพบ
    
    Args:
        documents: รายการเอกสารจาก search_relevant_documents()
    
    Returns:
        str: บริบทที่รวมกันแล้ว
    """
    if not documents:
        return "ไม่พบข้อมูลที่เกี่ยวข้อง"
    
    context_parts = []
    for i, doc in enumerate(documents, 1):
        part = f"""[เอกสาร {i}]
จำนวนกิจกรรม: {doc.get('activity_count', 0)} ครั้ง
แขวง: {doc['province']} | เมือง: {doc['district']}
องค์กร: {doc.get('organizations', 'N/A')}
ช่วงปี: {doc.get('year_start', '')}–{doc.get('year_end', '')}
ข้อมูล: {doc['content_text']}
"""
        context_parts.append(part)
    
    return "\n".join(context_parts)


def generate_answer(query: str, context: str, chat_history: list = None) -> str:
    """
    Step 4: ให้ AI สร้างคำตอบโดยอ้างอิงบริบท
    
    Args:
        query: คำถามจากผู้ใช้
        context: บริบทที่ดึงมาจากฐานข้อมูล
        chat_history: ประวัติการสนทนา (สำหรับ Multi-turn)
    
    Returns:
        str: คำตอบจาก AI
    """
    # System Prompt — กำหนดบทบาทและวิธีตอบของ AI
    system_prompt = """คุณคือผู้ช่วยนักวิเคราะห์ข้อมูล UXO (Unexploded Ordnance) ของ NRA ลาว

บทบาทของคุณ:
- ตอบคำถามโดยอ้างอิงข้อมูลจาก NRA เท่านั้น
- ถ้าข้อมูลในบริบทไม่เพียงพอ ให้บอกว่าไม่มีข้อมูลเพียงพอ
- ตอบทั้งภาษาไทยและภาษาอังกฤษได้
- อ้างอิงแหล่งข้อมูลเสมอ (เช่น แขวง องค์กร ปีที่ดำเนินการ)
- ถ้ามีตัวเลข ให้แสดงตัวเลขที่ชัดเจน
- ห้ามสร้างข้อมูลที่ไม่มีในบริบทขึ้นมา (No Hallucination)"""

    # สร้าง Messages สำหรับส่งให้ OpenAI
    messages = [{"role": "system", "content": system_prompt}]
    
    # เพิ่มประวัติการสนทนา (ถ้ามี)
    if chat_history:
        messages.extend(chat_history)
    
    # เพิ่ม User Message พร้อม Context
    user_message = f"""บริบทข้อมูลจากฐานข้อมูล NRA:
{context}

คำถาม: {query}

กรุณาตอบคำถามโดยอ้างอิงข้อมูลจากบริบทด้านบน"""
    
    messages.append({"role": "user", "content": user_message})
    
    # เรียก OpenAI API
    response = client.chat.completions.create(
        model="gpt-4o-mini",  # ใช้ gpt-4o-mini ประหยัดค่าใช้จ่าย
        messages=messages,
        temperature=0.1,      # ค่าต่ำ = ตอบสม่ำเสมอ ไม่สร้างเพ้อฝัน
        max_tokens=1000
    )
    
    return response.choices[0].message.content


def rag_answer(query: str, top_k: int = 5, chat_history: list = None) -> dict:
    """
    ฟังก์ชันหลัก: รวม RAG Pipeline ทั้งหมด
    
    Args:
        query: คำถามจากผู้ใช้
        top_k: จำนวนเอกสารที่ดึงมาเป็นบริบท
        chat_history: ประวัติการสนทนา
    
    Returns:
        dict: {answer, sources, query}
    """
    # Step 2: ค้นหาเอกสาร
    documents = search_relevant_documents(query, top_k=top_k)
    
    # Step 3: สร้าง Context
    context = build_context(documents)
    
    # Step 4: สร้างคำตอบ
    answer = generate_answer(query, context, chat_history)
    
    # รวบรวม Sources สำหรับแสดงผู้ใช้
    sources = [
        {
            "province":       doc.get('province', 'N/A'),
            "district":       doc.get('district', 'N/A'),
            "village":        doc.get('village', 'N/A'),
            "organizations":  doc.get('organizations', 'N/A'),
            "year_start":     doc.get('year_start', ''),
            "year_end":       doc.get('year_end', ''),
            "activity_count": doc.get('activity_count', 0),
            "distance":       doc.get('distance', 0)
        }
        for doc in documents
    ]
    
    return {
        "query":        query,
        "answer":       answer,
        "sources":      sources,
        "context_used": context,
        "mode":         "rag"
    }


# ทดสอบ
if __name__ == "__main__":
    # ทดสอบ RAG Pipeline
    test_queries = [
        "Which province in Laos has the most UXO clearance activities?",
        "What organizations are working on UXO clearance?",
        "แขวงไหนในลาวได้รับการเคลียร์ระเบิดมากที่สุด?"
    ]
    
    for query in test_queries:
        print(f"\n{'='*60}")
        print(f"❓ คำถาม: {query}")
        print('='*60)
        
        result = rag_answer(query, top_k=5)
        
        print(f"\n💬 คำตอบ:\n{result['answer']}")
        print(f"\n📚 แหล่งข้อมูล ({len(result['sources'])} รายการ):")
        for s in result['sources']:
            year_range = (
                f"{s['year_start']}\u2013{s['year_end']}"
                if s['year_start'] != s['year_end']
                else str(s['year_start'])
            )
            print(f"  - {s['province']} / {s['district']} | {s['organizations']} | ปี {year_range}")
```

---

### 3.4 Context Management — การจัดการบริบท

#### ปัญหาของ Context

AI มี Context Window จำกัด (จำนวน Token สูงสุดที่รับได้) ดังนั้นต้องระวัง:

```
gpt-4o-mini Context Window: 128,000 tokens
text-embedding-3-small: ไม่มี limit

ปัญหาที่อาจเกิด:
- ถ้าดึงเอกสารมามากเกินไป Context จะเกิน limit
- ถ้าดึงมาน้อยเกินไป AI อาจไม่มีข้อมูลเพียงพอ
```

#### กลยุทธ์จัดการ Context

```python
def smart_context_builder(documents: list[dict], max_tokens: int = 3000) -> str:
    """
    สร้าง Context อย่างชาญฉลาด — ไม่เกิน Token limit
    
    Strategy:
    1. เรียงตาม distance (ใกล้ที่สุดก่อน)
    2. เพิ่มทีละชิ้นจนถึง limit
    3. ตัด Context ที่ไกลออก
    """
    context_parts = []
    total_chars = 0
    max_chars = max_tokens * 4  # ประมาณ 4 chars ต่อ token
    
    for doc in documents:
        content = doc['content_text']
        if total_chars + len(content) > max_chars:
            break  # หยุดถ้าจะเกิน limit
        
        context_parts.append(content)
        total_chars += len(content)
    
    return "\n\n---\n\n".join(context_parts)


def filter_by_relevance(documents: list[dict], threshold: float = 0.5) -> list[dict]:
    """
    กรองเฉพาะเอกสารที่มีความเกี่ยวข้องเพียงพอ
    
    ถ้า distance > threshold = ไม่เกี่ยวข้องพอ ตัดออก
    """
    return [doc for doc in documents if doc['distance'] <= threshold]
```

---

### 🔧 Workshop 3: เขียนฟังก์ชัน get_embedding, search_similar, generate_answer

#### แบบฝึกหัด: ทดสอบ RAG Pipeline กับคำถามจริง

```python
# workshop3_test.py — ทดสอบด้วยคำถามที่เกี่ยวกับข้อมูล UXO จริง

from rag_pipeline import rag_answer

# คำถามชุดที่ 1: คำถามทั่วไปเกี่ยวกับ UXO
questions_set1 = [
    "Which provinces in Laos have the highest number of UXO clearance activities?",
    "What types of UXO (bombs, bomblets, mines) are most commonly found?",
    "Which organizations conduct the most clearance operations?"
]

# คำถามชุดที่ 2: คำถามเฉพาะเจาะจง
questions_set2 = [
    "Tell me about UXO clearance in Xiengkhuang province",
    "What has MAG (Mines Advisory Group) done in 2020?",
    "How many beneficiaries benefited from clearance in Savannakhet?"
]

# คำถามชุดที่ 3: ภาษาไทย
questions_set3 = [
    "แขวง Xiengkhuang มีการเก็บกู้ระเบิดมากแค่ไหน?",
    "องค์กรใดทำงานในลาวมากที่สุด?",
    "มีประชาชนได้รับประโยชน์จากการเก็บกู้ระเบิดเท่าไหร่?"
]

print("=== ทดสอบ RAG Pipeline ===\n")
for q in questions_set1[:2]:  # ทดสอบ 2 คำถามแรก
    result = rag_answer(q)
    print(f"Q: {q}")
    print(f"A: {result['answer'][:300]}...")  # แสดง 300 ตัวอักษรแรก
    print(f"Sources: {len(result['sources'])} เอกสาร\n")
```

---

## 📚 Section 4: ทำให้ AI สนทนากับมนุษย์ได้

### เวลา 13:00–16:00 น.

---

### 4.1 Chainlit คืออะไร?

#### แนะนำ Chainlit

**Chainlit** คือ Framework Python สำหรับสร้าง **Chat UI** ได้อย่างรวดเร็ว ไม่ต้องเขียน HTML/CSS/JavaScript

```
ปกติสร้าง Chat UI ต้องทำ:
- HTML + CSS (ออกแบบหน้าตา)
- JavaScript (จัดการ User Input)
- WebSocket (Real-time communication)
- Backend API (รับ-ส่งข้อมูล)
→ ใช้เวลา 1-2 สัปดาห์

ด้วย Chainlit:
- เขียน Python ไม่กี่บรรทัด
- รัน chainlit run app.py
→ ได้ Chat UI ทันที!
```

#### ติดตั้ง Chainlit

```bash
pip install chainlit
```

#### Hello World กับ Chainlit

```python
# app_hello.py — Chatbot แรกสุด
import chainlit as cl

@cl.on_message
async def main(message: cl.Message):
    """ฟังก์ชันนี้จะถูกเรียกทุกครั้งที่ผู้ใช้ส่งข้อความ"""
    
    # message.content คือข้อความจากผู้ใช้
    user_input = message.content
    
    # ตอบกลับ
    await cl.Message(
        content=f"คุณพูดว่า: {user_input}"
    ).send()

# รันด้วย: chainlit run app_hello.py
```

---

### 4.2 สร้าง Chat Interface สำหรับ UXO Chatbot

#### โครงสร้าง Chainlit App ที่สมบูรณ์

```python
# chatbot.py — UXO AI Chatbot ด้วย Chainlit
import chainlit as cl
from rag_pipeline import rag_answer

# =========================================
# Event Handlers ของ Chainlit
# =========================================

@cl.on_chat_start
async def on_chat_start():
    """ทำงานเมื่อผู้ใช้เริ่มการสนทนาใหม่"""
    
    # เก็บ chat history ไว้ใน session
    cl.user_session.set("chat_history", [])
    
    # ส่งข้อความต้อนรับ
    await cl.Message(
        content="""# 🌏 NRA UXO AI Chatbot

ยินดีต้อนรับสู่ระบบ AI ถาม-ตอบข้อมูล UXO ของ NRA ลาว!

ฉันสามารถตอบคำถามเกี่ยวกับ:
- 📍 พื้นที่เก็บกู้ระเบิดทั่วลาว
- 🏢 องค์กรที่ดำเนินการเก็บกู้
- 📊 สถิติและตัวเลขการปฏิบัติการ
- 👥 จำนวนประชาชนที่ได้รับประโยชน์

**ตัวอย่างคำถาม:**
- "Which province has the most UXO clearance?"
- "แขวงไหนมีการเก็บกู้ระเบิดมากที่สุด?"
- "What has MAG done in Xiengkhuang?"

ถามได้เลยครับ! 🤖
"""
    ).send()


@cl.on_message
async def on_message(message: cl.Message):
    """ทำงานทุกครั้งที่ผู้ใช้ส่งข้อความ"""
    
    user_query = message.content
    
    # ดึง Chat History จาก Session
    chat_history = cl.user_session.get("chat_history", [])
    
    # แสดง Thinking indicator
    async with cl.Step(name="🔍 กำลังค้นหาข้อมูล...") as step:
        step.output = f"กำลังค้นหาข้อมูลที่เกี่ยวข้องกับ: '{user_query}'"
    
    # เรียก RAG Pipeline
    try:
        result = rag_answer(
            query=user_query,
            top_k=5,
            chat_history=chat_history
        )
        
        answer = result['answer']
        sources = result['sources']
        
        # สร้าง Sources Text
        sources_text = ""
        if sources:
            sources_text = "\n\n---\n**📚 แหล่งข้อมูล:**\n"
            for i, s in enumerate(sources[:3], 1):  # แสดงแค่ 3 อันแรก
                year_range = (
                    f"{s['year_start']}\u2013{s['year_end']}"
                    if s.get('year_start') != s.get('year_end')
                    else str(s.get('year_start', 'N/A'))
                )
                sources_text += f"{i}. {s['province']} / {s['district']} | {s['organizations']} | ปี {year_range}\n"
        
        # ส่งคำตอบ
        await cl.Message(
            content=answer + sources_text
        ).send()
        
        # อัพเดต Chat History
        chat_history.append({"role": "user", "content": user_query})
        chat_history.append({"role": "assistant", "content": answer})
        
        # เก็บแค่ 10 รอบล่าสุด (เพื่อไม่ให้ Context เกิน)
        if len(chat_history) > 20:
            chat_history = chat_history[-20:]
        
        cl.user_session.set("chat_history", chat_history)
        
    except Exception as e:
        await cl.Message(
            content=f"❌ เกิดข้อผิดพลาด: {str(e)}\n\nกรุณาลองใหม่อีกครั้ง"
        ).send()
```

---

### 4.3 การเชื่อมต่อ RAG เข้ากับ Chat

#### ทำความเข้าใจ Flow ของ Chainlit + RAG

```
ผู้ใช้พิมพ์ข้อความ
      │
      ▼
@cl.on_message ถูกเรียก
      │
      ▼
ดึง chat_history จาก session
      │
      ▼
เรียก rag_answer(query, history)
      │    ├── search_similar() → pgvector
      │    ├── build_context() → รวมเอกสาร
      │    └── generate_answer() → OpenAI
      │
      ▼
ได้ answer + sources
      │
      ▼
ส่งกลับให้ผู้ใช้ผ่าน cl.Message
      │
      ▼
อัพเดต chat_history ใน session
```

#### การรัน Chainlit

```bash
# รัน Chatbot
chainlit run chatbot.py

# หรือ รันพร้อม watch (auto-reload เมื่อแก้โค้ด)
chainlit run chatbot.py --watch

# เปิดเบราว์เซอร์ไปที่:
# http://localhost:8000
```

---

### 4.4 Conversation Management — การจัดการบทสนทนา

#### Multi-turn Conversation

ผู้ใช้มักถามต่อเนื่อง เช่น:

```
ผู้ใช้: "แขวงไหนมี UXO เยอะที่สุด?"
AI: "แขวง Xiengkhuang ครับ"

ผู้ใช้: "องค์กรไหนทำงานที่นั่นบ้าง?"
               ↑
        "ที่นั่น" = Xiengkhuang ← AI ต้องจำบริบทนี้ได้!
```

#### การเก็บ Chat History

```python
# ระบบเก็บ Chat History ใน Chainlit Session

# รูปแบบของ chat_history:
chat_history_example = [
    {
        "role": "user",
        "content": "แขวงไหนมี UXO เยอะที่สุด?"
    },
    {
        "role": "assistant", 
        "content": "จากข้อมูล NRA แขวง Xiengkhuang มีมากที่สุด..."
    },
    {
        "role": "user",
        "content": "องค์กรไหนทำงานที่นั่นบ้าง?"  # "ที่นั่น" = Xiengkhuang
    }
    # AI จะเห็น history ทั้งหมดนี้เมื่อตอบคำถามล่าสุด
]
```

#### ข้อควรระวัง: History ที่ยาวเกินไป

```python
def trim_history(history: list, max_turns: int = 10) -> list:
    """
    จำกัดความยาวของ History เพื่อไม่ให้ Context เกิน
    
    ทุก turn = user + assistant = 2 messages
    max_turns = 10 → เก็บแค่ 20 messages ล่าสุด
    """
    max_messages = max_turns * 2
    if len(history) > max_messages:
        # เก็บแค่ข้อความล่าสุด
        return history[-max_messages:]
    return history
```

---

### 🔧 Workshop 4: สร้าง Chatbot สมบูรณ์

#### แบบฝึกหัด: ทดสอบ Chatbot ด้วยสถานการณ์จริง

เมื่อ Chatbot รันแล้ว ให้ทดสอบด้วยคำถามชุดนี้ตามลำดับ:

**ชุดที่ 1: ค้นหาข้อมูลทั่วไป**

```
1. "What is UXO and why is it important to clear?"
2. "Which organizations work on UXO clearance in Laos?"
3. "How many years of data does NRA have?"
```

**ชุดที่ 2: คำถามต่อเนื่อง (Multi-turn)**

```
1. "Tell me about clearance in Xiengkhuang"
2. "How many UXO items were found there?"    ← "there" = Xiengkhuang
3. "Which organization did most of the work?" ← ต่อจากบทสนทนาก่อน
```

**ชุดที่ 3: ภาษาไทย-อังกฤษผสม**

```
1. "แขวงไหนได้รับการเคลียร์มากที่สุด?"
2. "Tell me more about that province"        ← ต่อจากภาษาไทย
3. "จำนวนประชาชนที่ได้รับประโยชน์เป็นเท่าไหร่?"
```

---

### 4.5 การตกแต่ง Chainlit เพิ่มเติม

#### เพิ่ม Loading Indicator

```python
@cl.on_message
async def on_message(message: cl.Message):
    user_query = message.content
    
    # Thinking Steps — แสดงขั้นตอนการทำงาน
    async with cl.Step(name="Step 1: แปลง Query เป็น Embedding") as step1:
        step1.output = f"กำลังแปลง: '{user_query}'"
    
    async with cl.Step(name="Step 2: ค้นหาใน Vector Database") as step2:
        step2.output = "กำลังค้นหาเอกสารที่เกี่ยวข้อง..."
    
    async with cl.Step(name="Step 3: สร้างคำตอบด้วย AI") as step3:
        step3.output = "กำลังสร้างคำตอบ..."
    
    result = rag_answer(user_query)
    
    await cl.Message(content=result['answer']).send()
```

#### ตั้งค่า Chainlit ด้วยไฟล์ config

```toml
# chainlit.md — หน้าต้อนรับ (สร้างไฟล์นี้ใน folder เดียวกับ chatbot.py)
# เนื้อหาใน chainlit.md จะแสดงเป็น Welcome Screen
```

```yaml
# .chainlit/config.toml — ตั้งค่า Chainlit
[project]
name = "NRA UXO AI Chatbot"

[UI]
name = "NRA UXO Assistant"
description = "AI Chatbot for UXO data in Laos"
default_collapse_content = true
hide_cot = false
```

---

## 📝 สรุปประจำวันที่ 2

### สิ่งที่ได้เรียนรู้วันนี้

| หัวข้อ | สิ่งที่ทำได้แล้ว |
|--------|----------------|
| RAG Concept | เข้าใจ Flow: Query → Embedding → Search → Context → Answer |
| Python Pipeline | เขียน rag_pipeline.py ที่ทำงานได้จริง |
| Context Management | จัดการบริบทอย่างมีประสิทธิภาพ |
| Chainlit | ติดตั้งและสร้าง Chat UI ได้ |
| Multi-turn Chat | จัดการประวัติการสนทนาได้ |
| Complete Chatbot | Chatbot ทำงานได้ครบ End-to-End |

### โครงสร้างไฟล์วันที่ 2

```
uxo-chatbot/
├── .env
├── .chainlit/
│   └── config.toml         ← ตั้งค่า Chainlit
├── create_tables.py        (วันที่ 1)
├── import_data.py          (วันที่ 1)
├── embedding_utils.py      (วันที่ 1)
├── store_embeddings.py     (วันที่ 1)
├── similarity_search.py    (วันที่ 1)
├── rag_pipeline.py         ← ใหม่วันนี้
├── chatbot.py              ← ใหม่วันนี้ (Main App)
└── requirements.txt
```

### requirements.txt ที่สมบูรณ์

```txt
openai>=1.0.0
psycopg2-binary>=2.9.0
pandas>=2.0.0
python-dotenv>=1.0.0
chainlit>=1.0.0
pgvector>=0.2.0
```

### งานเตรียมสำหรับวันพรุ่งนี้

> ✅ ให้แน่ใจว่า:
> - Chatbot รันได้ที่ http://localhost:8000
> - ตอบคำถามภาษาอังกฤษและไทยได้
> - Multi-turn conversation ทำงานได้
> - แสดง Sources ที่อ้างอิงได้

---

**💡 คำคมประจำวัน:**

> "RAG ไม่ใช่เวทมนตร์ แต่คือลำดับขั้นตอนที่ชัดเจน: ถาม → ค้นหา → รวบรวม → ตอบ เมื่อเข้าใจทุกขั้นตอน คุณจะแก้ปัญหาได้เองเมื่อระบบทำงานผิดพลาด"

---

*เอกสารจัดทำโดย: อาจารย์สามิตร คยม | IT Genius Engineering Co., Ltd.*
*สำหรับการอบรมที่: NRA — The National Regulatory Authority for the UXO/Mine Action Sector in the Lao PDR*
