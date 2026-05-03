# Build AI Q&A Chatbot — วันที่ 1: เตรียมข้อมูล Tabular และออกแบบฐานข้อมูล

**หลักสูตร: สร้างระบบถาม-ตอบอัจฉริยะจากข้อมูลจริง (UXO Laos)**
**วันที่ 1: Tabular Data Preparation & Database Design for RAG**
วันที่: 4 พฤษภาคม 2569 | เวลา 09:00–16:00 น. | NRA Training Room

---

## 🎯 วัตถุประสงค์การเรียนรู้ประจำวัน

เมื่อจบการอบรมวันที่ 1 ผู้เรียนจะสามารถ:

1. อธิบายได้ว่า Tabular Data ต่างจาก Unstructured Text อย่างไร และทำไมจึงต้องมีขั้นตอน Preprocessing พิเศษก่อนเข้า RAG
2. เลือก Data Aggregation Strategy ที่เหมาะสมกับปริมาณและลักษณะข้อมูล UXO ได้
3. เขียนโค้ด Python แปลงข้อมูล Tabular เป็นข้อความ (Row-to-Text) ได้
4. ออกแบบ Schema ฐานข้อมูลสำหรับ RAG ที่รองรับ Aggregated Data และ Hybrid Search ได้
5. ติดตั้งและใช้งาน PostgreSQL พร้อม pgvector ได้
6. นำเข้าข้อมูล Preprocessed เข้าสู่ PostgreSQL ได้
7. อธิบายแนวคิด Embedding และสร้าง Embedding จากข้อมูล UXO ได้
8. ทำ Similarity Search ด้วย cosine distance ได้

---

## 📚 Section 1A: วิเคราะห์และทำความเข้าใจข้อมูล UXO

### เวลา 09:00–10:30 น.

---

### 1.1 UXO คืออะไร และทำไมต้องมี AI Chatbot?

#### UXO (Unexploded Ordnance) คืออะไร?

**UXO** ย่อมาจาก **Unexploded Ordnance** หมายถึง **วัตถุระเบิดที่ยังไม่ระเบิด** ที่ยังคงตกค้างอยู่ในพื้นที่ต่างๆ หลังสงคราม

ประเทศลาวเป็นหนึ่งในประเทศที่ได้รับผลกระทบจาก UXO มากที่สุดในโลก จากการทิ้งระเบิดในช่วงสงคราม ค.ศ. 1964–1973 มีระเบิดตกลงมากกว่า 270 ล้านลูก และคาดว่ายังมีอีกประมาณ 30% ที่ยังไม่ระเบิด

**NRA (National Regulatory Authority)** คือหน่วยงานระดับชาติของลาวที่ทำหน้าที่กำกับดูแลและประสานงานการเก็บกู้ UXO ทั่วประเทศ มีข้อมูลการปฏิบัติการเก็บกู้ระเบิดสะสมมานานกว่า 20 ปี

#### ปัญหาที่เกิดขึ้นกับข้อมูลของ NRA

```
ข้อมูลการเก็กู้ UXO ของ NRA:
- ไฟล์ clearance.csv   → ~87,000 แถว  (~43 MB)
- ไฟล์ grandtotal.csv  → ~127,000 แถว (~62 MB)
- ไฟล์ roving.csv      → ~90,000+ แถว (~37 MB)
- รวมทั้งหมด           → 300,000+ แถว (~240 MB)

ปัญหา: เจ้าหน้าที่ต้องการถามคำถามเช่น
→ "แขวงไหนมีการเก็บกู้ระเบิดมากที่สุดในปี 2023?"
→ "องค์กรใดทำการเก็บกู้ในพื้นที่ Xiengkhuang บ้าง?"
→ "มีพื้นที่กี่ตร.ม.ที่ได้รับการเคลียร์ในแขวง Savannakhet?"
แต่ต้องเปิด Excel ขนาดใหญ่ค้นหาเองทุกครั้ง
```

---

### 1.2 ทำความรู้จักโครงสร้างข้อมูล UXO ของ NRA

#### ไฟล์ข้อมูลที่เราจะใช้

| ไฟล์ | ขนาด | จำนวนแถวโดยประมาณ | คำอธิบาย |
|------|------|----------|----------|
| `_tbl_dashboard_summary_clearance.csv` | ~43 MB | ~87,000 แถว | ข้อมูลการเก็บกู้ระเบิด (Clearance) |
| `_tbl_dashboard_summary_grandtotal.csv` | ~62 MB | ~127,000 แถว | ข้อมูลรวมทุกกิจกรรม |
| `_tbl_dashboard_summary_roving.csv` | ~37 MB | ~90,000 แถว | การสำรวจเบื้องต้น (Roving) |

#### โครงสร้าง Columns ที่สำคัญ

```
📋 ฟิลด์ข้อมูลหลัก (คัดเลือกจาก 40+ คอลัมน์):
┌─────────────────────┬─────────────────────────────────────────┐
│ ฟิลด์               │ ความหมาย                                │
├─────────────────────┼─────────────────────────────────────────┤
│ hazreduc_localid    │ รหัสท้องถิ่น เช่น MAG-AC-2007-0906-018 │
│ year_act            │ ปีที่ดำเนินการ (2007-2025)              │
│ pename              │ ชื่อแขวง (Province) ภาษาอังกฤษ         │
│ dename              │ ชื่อเมือง (District) ภาษาอังกฤษ        │
│ vengname            │ ชื่อหมู่บ้าน (Village) ภาษาอังกฤษ      │
│ organization        │ องค์กรที่ดำเนินการ เช่น MAG, UXO Lao  │
│ activity_type       │ ประเภทกิจกรรม เช่น Non-CHA Clearance   │
│ total_area          │ พื้นที่ที่เก็บกู้ (ตารางเมตร)            │
│ total_uxo           │ จำนวน UXO ทั้งหมดที่พบ                  │
│ qty_bomb            │ จำนวนลูกระเบิด (Bomb)                   │
│ qty_bomblet         │ จำนวน Bomblet (ลูกระเบิดย่อย)           │
│ qty_mine            │ จำนวนทุ่นระเบิด (Mine)                  │
│ totalbenefit        │ จำนวนผู้ได้รับประโยชน์ (ชาย+หญิง)       │
│ nracheck            │ ว่าผ่านการตรวจสอบจาก NRA แล้วหรือไม่   │
└─────────────────────┴─────────────────────────────────────────┘
```

#### สำรวจข้อมูลเบื้องต้นด้วย Python

```python
# explore_data.py
import pandas as pd

df = pd.read_csv('_tbl_dashboard_summary_clearance.csv')

print(f"จำนวนแถวทั้งหมด   : {len(df):,}")
print(f"จำนวน Columns     : {len(df.columns)}")
print(f"ขนาดไฟล์ในหน่วย MB: {df.memory_usage(deep=True).sum() / 1024**2:.1f} MB")
print(f"\nชื่อ Columns ทั้งหมด:")
print(list(df.columns))
print(f"\nค่าว่าง (NULL) ต่อ Column:")
print(df.isnull().sum())
print(f"\nตัวอย่างข้อมูล 3 แถวแรก:")
print(df.head(3))
```

---

## 📚 Section 1B: Data Preprocessing สำหรับ RAG *(หัวข้อใหม่ที่สำคัญมาก)*

### เวลา 10:30–12:00 น.

---

### 1.3 ทำไม Tabular Data จึงเข้า RAG โดยตรงไม่ได้?

#### RAG ถูกออกแบบมาสำหรับอะไร?

```
RAG ออกแบบมาสำหรับ:          ข้อมูลของ NRA เป็น:
┌──────────────────────┐      ┌──────────────────────────────┐
│ Unstructured Text    │      │ Structured Tabular Data      │
│ - เอกสาร PDF        │  VS  │ - CSV 300,000+ แถว           │
│ - บทความ            │      │ - ตัวเลข + โค้ดรหัส          │
│ - รายงาน            │      │ - 40+ คอลัมน์               │
│ - Email             │      │ - ข้อมูลซ้ำซ้อนสูง           │
└──────────────────────┘      └──────────────────────────────┘
```

#### ปัญหา 4 ข้อ ถ้านำ CSV เข้า RAG โดยตรง

```
ปัญหาที่ 1: Embedding ไม่สื่อความหมาย
- "0901050,Pek,0901050,Khanggnao,OUTSIDE F,UXO Lao,..."
- AI ไม่รู้ว่าตัวเลขเหล่านี้หมายถึงอะไร
- Similarity Search จะให้ผลที่ไม่แม่นยำ

ปัญหาที่ 2: ค่าใช้จ่ายสูงมาก
- 300,000 แถว × ~50 tokens/แถว = 15,000,000 tokens
- $0.02 / 1M tokens × 15M = ~$15 USD เพียงค่า Embedding
- เวลา: 300,000 API calls ≈ 8-10 ชั่วโมง

ปัญหาที่ 3: Storage ใน pgvector ขนาดใหญ่
- 300,000 vectors × 1,536 dims × 4 bytes = ~1.8 GB
- Index สำหรับ Search จะช้าลง

ปัญหาที่ 4: Context Window ล้น
- ดึงผล 5 แถวมาใส่ใน Prompt = ข้อมูลซ้ำซ้อนมาก
- AI ได้ Context ที่ไม่มีประโยชน์
```

---

### 1.4 Data Aggregation Strategy — เลือกกลยุทธ์ที่เหมาะสม

#### เปรียบเทียบ 3 กลยุทธ์หลัก

| กลยุทธ์ | จำนวน Records | ค่าใช้จ่าย | ความละเอียด | แนะนำสำหรับ |
|---------|-------------|-----------|------------|------------|
| Raw Import (ทุกแถว) | ~300,000 | ~$15 | สูงสุด | ❌ ไม่แนะนำ |
| Aggregate ระดับหมู่บ้าน | ~5,000–8,000 | ~$0.25 | สูง | ✅ **แนะนำ** |
| Aggregate ระดับอำเภอ | ~1,000–2,000 | ~$0.05 | ปานกลาง | ✅ ทดสอบเร็ว |
| Aggregate ระดับแขวง | ~20–25 | ~$0.001 | ต่ำ | Demo เท่านั้น |

#### แนวคิด Aggregation ระดับหมู่บ้าน

```
ก่อน Aggregate (300,000 แถว):
┌────────────────────────────────────────────────────────┐
│ แถวที่ 1: Xiengkhuang | Phoukout | Naxaythong | MAG |  │
│           841 ตร.ม. | 0 UXO | ปี 2007                 │
│ แถวที่ 2: Xiengkhuang | Phoukout | Naxaythong | MAG |  │
│           1,200 ตร.ม. | 3 UXO | ปี 2008               │
│ แถวที่ 3: Xiengkhuang | Phoukout | Naxaythong | MAG |  │
│           950 ตร.ม. | 1 UXO | ปี 2009                 │
└────────────────────────────────────────────────────────┘

หลัง Aggregate (1 แถวต่อ 1 หมู่บ้าน):
┌────────────────────────────────────────────────────────┐
│ Xiengkhuang | Phoukout | Naxaythong                   │
│ จำนวนกิจกรรม: 3 ครั้ง                                   │
│ พื้นที่รวม: 2,991 ตร.ม.                                 │
│ UXO รวม: 4 ชิ้น                                        │
│ องค์กร: MAG (หลัก)                                     │
│ ช่วงปี: 2007–2009                                      │
└────────────────────────────────────────────────────────┘
```

---

### 1.5 การเขียน Preprocessing Pipeline

#### ขั้นตอนที่ 1: โหลดและตรวจสอบ Encoding

```python
# preprocess_uxo.py
import pandas as pd
import numpy as np
import os

def load_and_check_encoding(filepath):
    """โหลดข้อมูล CSV พร้อมจัดการ Encoding"""
    
    # ลอง Encoding ต่างๆ ตามลำดับ
    encodings = ['utf-8', 'utf-8-sig', 'latin-1', 'cp1252']
    
    for enc in encodings:
        try:
            df = pd.read_csv(filepath, encoding=enc, low_memory=False)
            print(f"✅ โหลดสำเร็จด้วย encoding: {enc}")
            print(f"   จำนวนแถว: {len(df):,}")
            print(f"   จำนวน Columns: {len(df.columns)}")
            return df
        except UnicodeDecodeError:
            print(f"❌ ไม่สามารถใช้ encoding: {enc}")
            continue
    
    raise ValueError("ไม่สามารถโหลดไฟล์ได้ด้วย Encoding ใดๆ")

# ทดสอบ
df_raw = load_and_check_encoding('_tbl_dashboard_summary_clearance.csv')
```

#### ขั้นตอนที่ 2: เลือก Columns และทำ Data Cleaning

```python
def select_and_clean_columns(df):
    """เลือกเฉพาะ Columns ที่มีความหมายสำหรับ RAG"""
    
    # Columns ที่ต้องการ (จาก 40+ เหลือ 13 คอลัมน์)
    columns_map = {
        'hazreduc_localid': 'local_id',
        'pename':           'province',
        'dename':           'district',
        'vengname':         'village',
        'organization':     'organization',
        'activity_type':    'activity_type',
        'year_act':         'year_act',
        'total_area':       'total_area',
        'total_uxo':        'total_uxo',
        'qty_bomb':         'qty_bomb',
        'qty_bomblet':      'qty_bomblet',
        'qty_mine':         'qty_mine',
        'totalbenefit':     'totalbenefit'
    }
    
    # เลือกเฉพาะ columns ที่มีอยู่จริง
    existing_cols = {k: v for k, v in columns_map.items() if k in df.columns}
    df = df[list(existing_cols.keys())].rename(columns=existing_cols)
    
    # ทำความสะอาด: String columns
    str_cols = ['province', 'district', 'village', 'organization', 'activity_type']
    for col in str_cols:
        if col in df.columns:
            df[col] = df[col].fillna('Unknown').str.strip()
    
    # ทำความสะอาด: Numeric columns
    num_cols = ['total_area', 'total_uxo', 'qty_bomb', 'qty_bomblet',
                'qty_mine', 'totalbenefit']
    for col in num_cols:
        if col in df.columns:
            df[col] = pd.to_numeric(df[col], errors='coerce').fillna(0).astype(int)
    
    # ทำความสะอาด: Year
    if 'year_act' in df.columns:
        df['year_act'] = pd.to_numeric(df['year_act'], errors='coerce').fillna(0).astype(int)
        # กรองเฉพาะปีที่สมเหตุสมผล
        df = df[df['year_act'].between(2000, 2030)]
    
    print(f"✅ หลัง Column Selection: {len(df):,} แถว, {len(df.columns)} คอลัมน์")
    return df

df_clean = select_and_clean_columns(df_raw)
```

#### ขั้นตอนที่ 3: Aggregate ระดับหมู่บ้าน *(หัวใจสำคัญ)*

```python
def aggregate_by_village(df):
    """
    รวมข้อมูลระดับหมู่บ้าน
    จาก: หลายแถวต่อ 1 หมู่บ้าน
    เป็น: 1 แถวต่อ 1 หมู่บ้าน (รวมตัวเลขทั้งหมด)
    """
    
    # Group key: แขวง + เมือง + หมู่บ้าน
    group_key = ['province', 'district', 'village']
    
    agg_rules = {
        'total_area':    'sum',       # รวมพื้นที่ทั้งหมด
        'total_uxo':     'sum',       # รวม UXO ทั้งหมด
        'qty_bomb':      'sum',       # รวมระเบิด
        'qty_bomblet':   'sum',       # รวม Bomblet
        'qty_mine':      'sum',       # รวม Mine
        'totalbenefit':  'sum',       # รวมผู้รับประโยชน์
        'year_act':      ['min', 'max'],    # ช่วงปีที่ดำเนินการ
        'local_id':      'count',           # จำนวนกิจกรรมทั้งหมด
        'organization':  lambda x: ', '.join(x.dropna().unique()[:3]),  # องค์กรที่เข้ามา
        'activity_type': lambda x: ', '.join(x.dropna().unique()[:3])   # ประเภทกิจกรรม
    }
    
    df_agg = df.groupby(group_key).agg(agg_rules).reset_index()
    
    # แก้ชื่อ multi-level columns
    df_agg.columns = [
        '_'.join(col).strip('_') if isinstance(col, tuple) else col
        for col in df_agg.columns
    ]
    
    # Rename ให้ชัดเจน
    df_agg = df_agg.rename(columns={
        'local_id_count':    'activity_count',
        'year_act_min':      'year_start',
        'year_act_max':      'year_end',
        'organization_<lambda_0>': 'organizations',
        'activity_type_<lambda_0>': 'activity_types'
    })
    
    print(f"✅ หลัง Aggregation ระดับหมู่บ้าน:")
    print(f"   จาก {len(df):,} แถว → เหลือ {len(df_agg):,} แถว")
    print(f"   ลดลง {(1 - len(df_agg)/len(df))*100:.1f}%")
    
    return df_agg

df_village = aggregate_by_village(df_clean)
```

#### ขั้นตอนที่ 4: แปลง Row → Text Template *(สำหรับทำ Embedding)*

```python
def row_to_text(row):
    """
    แปลง 1 แถวของข้อมูล Aggregated เป็นข้อความที่ AI เข้าใจ
    
    หลักการ: ข้อความต้องสื่อ "ความหมาย" ไม่ใช่แค่ตัวเลข
    """
    
    # ส่วนที่ 1: ระบุสถานที่
    location = f"Village: {row.get('village', 'Unknown')}, "\
               f"District: {row.get('district', 'Unknown')}, "\
               f"Province: {row.get('province', 'Unknown')}"
    
    # ส่วนที่ 2: สรุปกิจกรรม
    activity_count = int(row.get('activity_count', 0))
    year_start = int(row.get('year_start', 0))
    year_end   = int(row.get('year_end', 0))
    
    if year_start == year_end:
        period = f"in {year_start}"
    else:
        period = f"from {year_start} to {year_end}"
    
    activity = f"This location had {activity_count} UXO clearance activities {period}."
    
    # ส่วนที่ 3: ตัวเลขสำคัญ (เขียนเป็นประโยค ไม่ใช่ตัวเลขเปล่า)
    total_area = int(row.get('total_area', 0))
    total_uxo  = int(row.get('total_uxo', 0))
    qty_bomb   = int(row.get('qty_bomb', 0))
    qty_bomblet = int(row.get('qty_bomblet', 0))
    qty_mine   = int(row.get('qty_mine', 0))
    benefit    = int(row.get('totalbenefit', 0))
    
    stats_parts = [f"Total cleared area: {total_area:,} square meters"]
    
    if total_uxo > 0:
        stats_parts.append(f"Total UXO found and destroyed: {total_uxo} items")
    if qty_bomb > 0:
        stats_parts.append(f"Bombs: {qty_bomb}")
    if qty_bomblet > 0:
        stats_parts.append(f"Bomblets (cluster munitions): {qty_bomblet}")
    if qty_mine > 0:
        stats_parts.append(f"Landmines: {qty_mine}")
    if benefit > 0:
        stats_parts.append(f"Beneficiaries from clearance: {benefit:,} people")
    
    stats = ". ".join(stats_parts) + "."
    
    # ส่วนที่ 4: หน่วยงาน
    organizations = row.get('organizations', 'Unknown')
    org_text = f"Organizations involved: {organizations}."
    
    # รวมทั้งหมด
    full_text = f"{location}. {activity} {stats} {org_text}"
    
    return full_text

# ทดสอบ
df_village['content_text'] = df_village.apply(row_to_text, axis=1)

# ดูตัวอย่างผลลัพธ์
sample = df_village['content_text'].iloc[0]
print("ตัวอย่าง content_text:")
print(sample)
print(f"\nจำนวนตัวอักษร: {len(sample)}")
```

**ตัวอย่างผลลัพธ์ที่ดี:**
```
Village: Naxaythong, District: Phoukout, Province: Xiengkhuang.
This location had 3 UXO clearance activities from 2007 to 2009.
Total cleared area: 2,991 square meters. Total UXO found and destroyed: 4 items.
Bomblets (cluster munitions): 3. Beneficiaries from clearance: 250 people.
Organizations involved: MAG.
```

#### ขั้นตอนที่ 5: บันทึกผลลัพธ์ก่อนนำเข้า DB

```python
def save_preprocessed_data(df_agg, output_file='uxo_aggregated.csv'):
    """บันทึกข้อมูล Preprocessed เป็นไฟล์ CSV"""
    df_agg.to_csv(output_file, index=False, encoding='utf-8-sig')
    print(f"✅ บันทึกข้อมูล Preprocessed แล้ว: {output_file}")
    print(f"   จำนวน records: {len(df_agg):,}")
    print(f"   พร้อมสำหรับการสร้าง Embeddings!")
    
    # แสดงสถิติสรุป
    print(f"\n📊 สถิติข้อมูล Aggregated:")
    print(f"   แขวง (Province): {df_agg['province'].nunique()} แห่ง")
    print(f"   เมือง (District): {df_agg['district'].nunique()} แห่ง")
    print(f"   หมู่บ้าน (Village): {len(df_agg):,} แห่ง")
    print(f"   พื้นที่รวมทั้งหมด: {df_agg['total_area'].sum():,.0f} ตร.ม.")
    print(f"   UXO รวมทั้งหมด: {df_agg['total_uxo'].sum():,} ชิ้น")

# รันทั้ง Pipeline
if __name__ == "__main__":
    print("🚀 เริ่มต้น Data Preprocessing Pipeline...")
    print("=" * 60)
    
    # Step 1: โหลดข้อมูล
    df_raw = load_and_check_encoding('_tbl_dashboard_summary_clearance.csv')
    
    # Step 2: ทำความสะอาด
    df_clean = select_and_clean_columns(df_raw)
    
    # Step 3: Aggregate
    df_village = aggregate_by_village(df_clean)
    
    # Step 4: สร้าง content_text
    df_village['content_text'] = df_village.apply(row_to_text, axis=1)
    
    # Step 5: บันทึก
    save_preprocessed_data(df_village)
    
    print("\n✅ เสร็จสิ้น! พร้อมนำเข้าฐานข้อมูลแล้ว")
```

---

## 📚 Section 1C: ออกแบบ Schema และติดตั้งฐานข้อมูล

### เวลา 13:00–14:00 น.

---

### 1.6 ออกแบบ Schema สำหรับ RAG บน Aggregated Data

#### ทำไม Schema ต้องรองรับ Aggregated Data?

```
เปรียบเทียบ Schema:

Schema แบบเดิม (Raw Data):          Schema แบบใหม่ (Aggregated):
- local_id (รหัสกิจกรรมเดี่ยว)      - province, district, village (key)
- startdate, enddate                - year_start, year_end
- organization (1 องค์กร)          - organizations (ทุกองค์กร)
- total_area (ของแต่ละครั้ง)        - total_area (รวมทั้งหมด)
                                    - activity_count (จำนวนกิจกรรม)
                                    → เหมาะกับ Hybrid Search มากกว่า
```

#### SQL: สร้างตารางสำหรับ Aggregated RAG

```sql
-- create_tables.sql

-- ติดตั้ง pgvector Extension
CREATE EXTENSION IF NOT EXISTS vector;

-- ตาราง 1: เก็บข้อมูล Aggregated ระดับหมู่บ้าน
CREATE TABLE IF NOT EXISTS uxo_documents (
    id              SERIAL PRIMARY KEY,

    -- Key สำหรับ Aggregation
    province        VARCHAR(100)    NOT NULL,
    district        VARCHAR(100)    NOT NULL,
    village         VARCHAR(200)    NOT NULL,

    -- สถิติรวม
    activity_count  INTEGER         DEFAULT 0,  -- จำนวนกิจกรรมทั้งหมด
    year_start      INTEGER,                    -- ปีที่เริ่มดำเนินการ
    year_end        INTEGER,                    -- ปีล่าสุดที่ดำเนินการ
    total_area      BIGINT          DEFAULT 0,  -- พื้นที่รวม (ตร.ม.)
    total_uxo       INTEGER         DEFAULT 0,  -- UXO รวม
    qty_bomb        INTEGER         DEFAULT 0,
    qty_bomblet     INTEGER         DEFAULT 0,
    qty_mine        INTEGER         DEFAULT 0,
    totalbenefit    INTEGER         DEFAULT 0,

    -- ข้อมูล Multi-value
    organizations   TEXT,           -- รายชื่อองค์กรทั้งหมด
    activity_types  TEXT,           -- ประเภทกิจกรรมทั้งหมด

    -- สำหรับ Embedding
    content_text    TEXT            NOT NULL,   -- ข้อความสำหรับทำ Embedding

    created_at      TIMESTAMP       DEFAULT NOW(),

    -- Unique constraint เพื่อป้องกันข้อมูลซ้ำ
    UNIQUE (province, district, village)
);

-- ตาราง 2: เก็บ Vector Embeddings
CREATE TABLE IF NOT EXISTS uxo_embeddings (
    id              SERIAL PRIMARY KEY,
    document_id     INTEGER         REFERENCES uxo_documents(id) ON DELETE CASCADE,
    embedding       VECTOR(1536),   -- OpenAI text-embedding-3-small
    created_at      TIMESTAMP       DEFAULT NOW()
);

-- Index สำหรับ Vector Search (IVFFlat เหมาะกับ < 1 ล้าน vectors)
CREATE INDEX IF NOT EXISTS idx_uxo_emb_cosine
    ON uxo_embeddings
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 50);

-- Index สำหรับ Metadata Filter (Hybrid Search)
CREATE INDEX IF NOT EXISTS idx_uxo_province ON uxo_documents (province);
CREATE INDEX IF NOT EXISTS idx_uxo_district ON uxo_documents (district);
CREATE INDEX IF NOT EXISTS idx_uxo_year ON uxo_documents (year_start, year_end);
CREATE INDEX IF NOT EXISTS idx_uxo_uxo_count ON uxo_documents (total_uxo DESC);
```

#### Python: สร้างตาราง

```python
# create_tables.py
import psycopg2
from dotenv import load_dotenv
import os

load_dotenv()

def get_connection():
    return psycopg2.connect(
        host=os.getenv('DB_HOST', 'localhost'),
        port=os.getenv('DB_PORT', '5432'),
        dbname=os.getenv('DB_NAME', 'uxo_chatbot'),
        user=os.getenv('DB_USER', 'postgres'),
        password=os.getenv('DB_PASSWORD')
    )

def create_all_tables():
    conn = get_connection()
    cur = conn.cursor()

    cur.execute("CREATE EXTENSION IF NOT EXISTS vector;")

    cur.execute("""
        CREATE TABLE IF NOT EXISTS uxo_documents (
            id              SERIAL PRIMARY KEY,
            province        VARCHAR(100)  NOT NULL,
            district        VARCHAR(100)  NOT NULL,
            village         VARCHAR(200)  NOT NULL,
            activity_count  INTEGER       DEFAULT 0,
            year_start      INTEGER,
            year_end        INTEGER,
            total_area      BIGINT        DEFAULT 0,
            total_uxo       INTEGER       DEFAULT 0,
            qty_bomb        INTEGER       DEFAULT 0,
            qty_bomblet     INTEGER       DEFAULT 0,
            qty_mine        INTEGER       DEFAULT 0,
            totalbenefit    INTEGER       DEFAULT 0,
            organizations   TEXT,
            activity_types  TEXT,
            content_text    TEXT          NOT NULL,
            created_at      TIMESTAMP     DEFAULT NOW(),
            UNIQUE (province, district, village)
        );
    """)

    cur.execute("""
        CREATE TABLE IF NOT EXISTS uxo_embeddings (
            id              SERIAL PRIMARY KEY,
            document_id     INTEGER REFERENCES uxo_documents(id) ON DELETE CASCADE,
            embedding       VECTOR(1536),
            created_at      TIMESTAMP DEFAULT NOW()
        );
    """)

    cur.execute("""
        CREATE INDEX IF NOT EXISTS idx_uxo_emb_cosine
            ON uxo_embeddings
            USING ivfflat (embedding vector_cosine_ops)
            WITH (lists = 50);
    """)

    cur.execute("CREATE INDEX IF NOT EXISTS idx_uxo_province ON uxo_documents (province);")
    cur.execute("CREATE INDEX IF NOT EXISTS idx_uxo_district ON uxo_documents (district);")
    cur.execute("CREATE INDEX IF NOT EXISTS idx_uxo_year ON uxo_documents (year_start, year_end);")

    conn.commit()
    cur.close()
    conn.close()
    print("✅ สร้างตารางและ Index ทั้งหมดสำเร็จ!")

if __name__ == "__main__":
    create_all_tables()
```

### 1.7 การติดตั้ง PostgreSQL และ pgvector

#### ขั้นตอนการติดตั้ง PostgreSQL 18

**สำหรับ Windows:**
```bash
# ดาวน์โหลดจาก https://www.postgresql.org/download/windows/
# Port: 5432 | Password: ตั้งให้จำได้ | Locale: C

# ตรวจสอบหลังติดตั้ง:
psql -U postgres -c "SELECT version();"
```

**สำหรับ macOS:**
```bash
brew install postgresql@18
brew services start postgresql@18
```

**สำหรับ Linux/Ubuntu:**
```bash
sudo apt update && sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

#### การสร้างฐานข้อมูล

```sql
CREATE DATABASE uxo_chatbot;
\c uxo_chatbot
CREATE EXTENSION IF NOT EXISTS vector;

-- ตรวจสอบ pgvector
SELECT * FROM pg_extension WHERE extname = 'vector';
```

**ถ้า pgvector ยังไม่ได้ติดตั้ง:**
```bash
# Ubuntu/Debian
sudo apt install postgresql-16-pgvector

# macOS
brew install pgvector
```

---

## 📚 Section 1D: นำเข้าข้อมูล Preprocessed เข้า PostgreSQL

### เวลา 14:00–15:00 น.

---

### 1.8 Workshop 1 — นำเข้าข้อมูล Aggregated เข้า PostgreSQL

#### ขั้นตอนที่ 1: เตรียม Environment

```bash
mkdir uxo-chatbot && cd uxo-chatbot
python -m venv venv

# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install psycopg2-binary pandas python-dotenv openai
```

#### ขั้นตอนที่ 2: ไฟล์ .env

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=uxo_chatbot
DB_USER=postgres
DB_PASSWORD=your_password_here
OPENAI_API_KEY=your_openai_api_key_here
```

#### ขั้นตอนที่ 3: import_data.py

```python
# import_data.py
import pandas as pd
import psycopg2
from psycopg2.extras import execute_batch
from dotenv import load_dotenv
import os

load_dotenv()

def get_connection():
    return psycopg2.connect(
        host=os.getenv('DB_HOST', 'localhost'),
        port=os.getenv('DB_PORT', '5432'),
        dbname=os.getenv('DB_NAME', 'uxo_chatbot'),
        user=os.getenv('DB_USER', 'postgres'),
        password=os.getenv('DB_PASSWORD')
    )

def import_aggregated_data(csv_file='uxo_aggregated.csv'):
    """นำเข้าข้อมูล Aggregated (ระดับหมู่บ้าน) เข้า PostgreSQL"""

    print(f"📂 โหลดไฟล์ {csv_file}...")
    df = pd.read_csv(csv_file, encoding='utf-8-sig')
    print(f"   พบข้อมูล {len(df):,} records (หมู่บ้าน)")

    conn = get_connection()
    cur = conn.cursor()

    insert_query = """
        INSERT INTO uxo_documents (
            province, district, village,
            activity_count, year_start, year_end,
            total_area, total_uxo, qty_bomb, qty_bomblet, qty_mine,
            totalbenefit, organizations, activity_types, content_text
        )
        VALUES (%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s)
        ON CONFLICT (province, district, village) DO UPDATE SET
            activity_count  = EXCLUDED.activity_count,
            total_area      = EXCLUDED.total_area,
            total_uxo       = EXCLUDED.total_uxo,
            content_text    = EXCLUDED.content_text
    """

    data = []
    for _, row in df.iterrows():
        data.append((
            str(row.get('province', '')),
            str(row.get('district', '')),
            str(row.get('village', '')),
            int(row.get('activity_count', 0)),
            int(row.get('year_start', 0)) if row.get('year_start') else None,
            int(row.get('year_end', 0)) if row.get('year_end') else None,
            int(row.get('total_area', 0)),
            int(row.get('total_uxo', 0)),
            int(row.get('qty_bomb', 0)),
            int(row.get('qty_bomblet', 0)),
            int(row.get('qty_mine', 0)),
            int(row.get('totalbenefit', 0)),
            str(row.get('organizations', '')),
            str(row.get('activity_types', '')),
            str(row.get('content_text', ''))
        ))

    execute_batch(cur, insert_query, data, page_size=500)
    conn.commit()

    cur.execute("SELECT COUNT(*) FROM uxo_documents")
    count = cur.fetchone()[0]
    print(f"✅ นำเข้าข้อมูลสำเร็จ! มีข้อมูลทั้งหมด {count:,} records ใน DB")

    cur.close()
    conn.close()

if __name__ == "__main__":
    import_aggregated_data('uxo_aggregated.csv')
```

#### ขั้นตอนที่ 4: รันและตรวจสอบ

```bash
python create_tables.py
python preprocess_uxo.py
python import_data.py
```

```sql
-- ตรวจสอบข้อมูลใน PostgreSQL
SELECT COUNT(*) FROM uxo_documents;

SELECT province, COUNT(*) as village_count,
       SUM(total_uxo) as total_uxo,
       SUM(total_area) as total_area_sqm
FROM uxo_documents
GROUP BY province
ORDER BY total_uxo DESC
LIMIT 10;
```

---

## 📚 Section 2: แปลงข้อความเป็นตัวเลขที่ AI เข้าใจ (Embeddings)

### เวลา 15:00–16:00 น.

---

### 2.1 แนวคิด Embedding คืออะไร?

```
ตัวอย่าง:
"ระเบิดในลาว"  → [0.23, -0.45, 0.78, 0.12, ...]  (1536 ตัวเลข)
"bomb in Laos" → [0.22, -0.44, 0.77, 0.11, ...]  (1536 ตัวเลข)
"UXO Lao PDR"  → [0.21, -0.43, 0.76, 0.13, ...]  (1536 ตัวเลข)

สังเกต: คำที่มีความหมายคล้ายกัน → ตัวเลขใกล้เคียงกัน!
```

#### ราคา API OpenAI

| Model | ราคา | ความแม่นยำ | แนะนำ |
|-------|------|----------|-------|
| text-embedding-3-small | $0.02 / 1M tokens | ดี | ✅ Workshop นี้ |
| text-embedding-3-large | $0.13 / 1M tokens | ดีมาก | Production |

#### ประมาณการค่าใช้จ่าย Workshop นี้

```
Aggregated data: ~5,000 records
content_text เฉลี่ย: ~80 tokens/record
รวม: 5,000 × 80 = 400,000 tokens
ค่าใช้จ่าย: $0.02/1M × 400K = $0.008 USD (~0.30 บาท)
```

---

### 2.2 เขียน Embedding Pipeline

#### embedding_utils.py

```python
# embedding_utils.py
from openai import OpenAI
from dotenv import load_dotenv
import os
import time

load_dotenv()
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))

def get_embedding(text: str, model: str = "text-embedding-3-small") -> list[float]:
    """แปลงข้อความเป็น Embedding Vector"""
    text = text.replace("\n", " ").strip()
    if not text:
        raise ValueError("ข้อความต้องไม่ว่างเปล่า")

    response = client.embeddings.create(input=text, model=model)
    return response.data[0].embedding

# ทดสอบ
if __name__ == "__main__":
    text = "UXO clearance in Xiengkhuang province, many bomblets found"
    emb = get_embedding(text)
    print(f"✅ Vector size: {len(emb)} dimensions")
    print(f"Sample values: {emb[:5]}")
```

#### store_embeddings.py

```python
# store_embeddings.py
import psycopg2
from embedding_utils import get_embedding
from dotenv import load_dotenv
import os
import time

load_dotenv()

def get_connection():
    return psycopg2.connect(
        host=os.getenv('DB_HOST', 'localhost'),
        port=os.getenv('DB_PORT', '5432'),
        dbname=os.getenv('DB_NAME', 'uxo_chatbot'),
        user=os.getenv('DB_USER', 'postgres'),
        password=os.getenv('DB_PASSWORD')
    )

def store_all_embeddings(limit: int = None):
    """สร้าง Embedding สำหรับทุก Document ที่ยังไม่มี"""
    conn = get_connection()
    cur = conn.cursor()

    query = """
        SELECT d.id, d.content_text
        FROM uxo_documents d
        LEFT JOIN uxo_embeddings e ON d.id = e.document_id
        WHERE e.id IS NULL
    """
    if limit:
        query += f" LIMIT {limit}"

    cur.execute(query)
    docs = cur.fetchall()
    total = len(docs)
    print(f"📊 พบ {total:,} documents ที่ต้องสร้าง Embedding")

    success = errors = 0

    for i, (doc_id, content_text) in enumerate(docs):
        try:
            embedding = get_embedding(content_text)

            cur.execute(
                "INSERT INTO uxo_embeddings (document_id, embedding) VALUES (%s, %s)",
                (doc_id, embedding)
            )
            success += 1

            if (i + 1) % 50 == 0:
                conn.commit()
                pct = (i + 1) / total * 100
                print(f"  ✅ {i+1}/{total} ({pct:.1f}%)")

            time.sleep(0.05)  # หน่วงเล็กน้อยเพื่อไม่เกิน Rate Limit

        except Exception as e:
            errors += 1
            print(f"  ❌ Error doc_id={doc_id}: {e}")

    conn.commit()
    cur.close()
    conn.close()

    print(f"\n🎉 เสร็จสิ้น! สำเร็จ {success:,} | ผิดพลาด {errors}")

if __name__ == "__main__":
    store_all_embeddings()
```

---

### 2.3 Workshop 2: Similarity Search ด้วย pgvector

#### similarity_search.py

```python
# similarity_search.py
import psycopg2
from embedding_utils import get_embedding
from dotenv import load_dotenv
import os

load_dotenv()

def get_connection():
    return psycopg2.connect(
        host=os.getenv('DB_HOST', 'localhost'),
        port=os.getenv('DB_PORT', '5432'),
        dbname=os.getenv('DB_NAME', 'uxo_chatbot'),
        user=os.getenv('DB_USER', 'postgres'),
        password=os.getenv('DB_PASSWORD')
    )

def search_similar(
    query: str,
    top_k: int = 5,
    province_filter: str = None   # Hybrid Search: กรองตามแขวง
) -> list[dict]:
    """
    ค้นหาข้อมูลที่คล้ายกันด้วย Vector Similarity + Metadata Filter

    Args:
        query:           คำถามหรือข้อความที่ต้องการค้นหา
        top_k:           จำนวนผลลัพธ์
        province_filter: กรองเฉพาะแขวงที่ระบุ (Hybrid Search)
    """
    query_embedding = get_embedding(query)

    conn = get_connection()
    cur = conn.cursor()

    # สร้าง WHERE clause สำหรับ Hybrid Search
    where_clause = ""
    params = [query_embedding]

    if province_filter:
        where_clause = "WHERE LOWER(d.province) = LOWER(%s)"
        params.append(province_filter)

    sql = f"""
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
            d.qty_bomblet,
            d.organizations,
            d.content_text,
            e.embedding <=> %s::vector AS distance
        FROM uxo_documents d
        JOIN uxo_embeddings e ON d.id = e.document_id
        {where_clause}
        ORDER BY distance ASC
        LIMIT %s
    """
    params_final = [query_embedding] + (
        [province_filter] if province_filter else []
    ) + [top_k]

    cur.execute(sql, params_final)

    columns = [desc[0] for desc in cur.description]
    results = [dict(zip(columns, row)) for row in cur.fetchall()]

    cur.close()
    conn.close()
    return results

# ทดสอบ
if __name__ == "__main__":
    print("🔍 Test 1: ค้นหาทั่วไป")
    results = search_similar("area with many bomblets clearance", top_k=3)
    for i, r in enumerate(results, 1):
        print(f"{i}. {r['province']} | {r['district']} | {r['village']}")
        print(f"   UXO: {r['total_uxo']} | พื้นที่: {r['total_area']:,} ตร.ม. | distance: {r['distance']:.4f}")

    print("\n🔍 Test 2: Hybrid Search (เฉพาะแขวง Xiengkhuang)")
    results = search_similar(
        "large clearance area with many bombs",
        top_k=3,
        province_filter="Xiengkhuang"
    )
    for i, r in enumerate(results, 1):
        print(f"{i}. {r['district']} / {r['village']}")
        print(f"   ปี: {r['year_start']}–{r['year_end']} | distance: {r['distance']:.4f}")
```

---

## 📁 โครงสร้างไฟล์สรุปวันที่ 1

```
uxo-chatbot/
├── .env                        ← API Keys และ DB Config
├── preprocess_uxo.py           ← ★ใหม่: Data Preprocessing Pipeline
│   ├── load_and_check_encoding()
│   ├── select_and_clean_columns()
│   ├── aggregate_by_village()
│   ├── row_to_text()
│   └── save_preprocessed_data()
├── uxo_aggregated.csv          ← ★ใหม่: ผลลัพธ์จาก Preprocess
├── create_tables.py            ← สร้างตาราง PostgreSQL
├── import_data.py              ← นำเข้า Aggregated CSV
├── embedding_utils.py          ← get_embedding()
├── store_embeddings.py         ← บันทึก Embeddings ลง DB
└── similarity_search.py        ← ค้นหาด้วย Vector + Hybrid Filter
```

---

## 📝 สรุปประจำวันที่ 1

### สิ่งที่ได้เรียนรู้วันนี้

| หัวข้อ | สิ่งที่ทำได้แล้ว |
|--------|----------------|
| ★ Tabular Data Challenge | เข้าใจว่าทำไม CSV ขนาดใหญ่ไม่สามารถใส่ RAG โดยตรงได้ |
| ★ Data Aggregation | รวมข้อมูล 300K แถว → ~5K records ระดับหมู่บ้าน |
| ★ Row-to-Text Template | แปลงข้อมูลตารางเป็นประโยคที่ AI เข้าใจ |
| Data Cleaning | ทำความสะอาดและ Normalize ข้อมูลด้วย Pandas |
| PostgreSQL + pgvector | ติดตั้งและสร้าง Schema ที่รองรับ Hybrid Search |
| Import CSV | นำเข้าข้อมูล Aggregated เข้า PostgreSQL |
| Embedding | สร้าง Embedding ด้วย OpenAI API |
| Similarity Search | ค้นหาด้วย Cosine Distance + Metadata Filter |

### ตรวจสอบความพร้อมก่อนวันพรุ่งนี้

> ✅ ให้แน่ใจว่า:
> - ไฟล์ `uxo_aggregated.csv` มีข้อมูลระดับหมู่บ้าน (ประมาณ 3,000–8,000 rows)
> - ตาราง `uxo_documents` มีข้อมูลครบ (ตรวจด้วย `SELECT COUNT(*) FROM uxo_documents;`)
> - ตาราง `uxo_embeddings` มี Embedding อย่างน้อย 200 records สำหรับทดสอบ
> - ทดสอบ `search_similar("UXO clearance Xiengkhuang")` ได้ผลลัพธ์ที่สมเหตุสมผล

---

**💡 คำคมประจำวัน:**

> "ข้อมูลที่ดีไม่ใช่ข้อมูลที่มีมาก แต่คือข้อมูลที่ถูกเตรียมมาอย่างดี เหมือนกับการทำอาหาร วัตถุดิบที่ดีและผ่านการเตรียมอย่างถูกต้อง จะทำให้อาหารอร่อยกว่าวัตถุดิบดิบๆ ที่โยนลงกระทะไปเลย"

---

*เอกสารจัดทำโดย: อาจารย์สามิตร โกยม | IT Genius Engineering Co., Ltd.*
*สำหรับการอบรมที่: NRA — The National Regulatory Authority for the UXO/Mine Action Sector in the Lao PDR*
*ปรับปรุงล่าสุด: พฤษภาคม 2569 (v2 — เพิ่ม Tabular Data Preprocessing)*
