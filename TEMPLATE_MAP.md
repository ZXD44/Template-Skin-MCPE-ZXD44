# ตารางสรุปจุดแก้ไขสำหรับ Template (Template Map)

หากคุณต้องการเปลี่ยนชื่อ Addon หรือสร้างหัวใหม่ ให้แก้ตามจุดต่างๆ ดังนี้:

| จุดประสงค์ | ไฟล์ที่ต้องแก้ | ข้อความเดิม (Placeholder) | ข้อความใหม่ของคุณ |
| :--- | :--- | :--- | :--- |
| **ชื่อ Addon** | `BP/manifest.json`, `RP/manifest.json` | "Nia Head Pack BP", "Nia Head Pack RP" | ใส่ชื่อเท่ๆ ของคุณ |
| **รหัสประจำตัว (Namespace)** | `BP/items/xxx.json`, `RP/attachables/xxx.json` | `nia` (ใน `nia:head_1`) | ชื่อแบรนด์ของคุณ (เช่น `myname`) |
| **ชื่อไอเทม** | `BP/items/xxx.json`, `RP/texts/en_US.lang` | `head_1`, `head_2` | ชื่อไอเทมในเกม |
| **รูปไอคอนในช่องเก็บของ** | `RP/textures/item_texture.json` | `nia_head_1`, `nia_head_2` | แก้ให้ตรงกับชื่อไฟล์ภาพใน `textures/items/` |
| **โมเดล 3D** | `RP/attachables/xxx.json` | `geometry.nia_head_1` | แก้ให้ตรงกับชื่อ `identifier` ในไฟล์โมเดล `.json` |

---

## 🛠️ รายละเอียดไฟล์สำคัญ (Special Files)

### 1. `BP/items/nia_head_1.json` (Behavior Pack)
- บรรทัดที่ 5: `identifier` - ชื่อทางการในเกม (ต้องไม่ซ้ำกับไอเทมอื่น)
- บรรทัดที่ 12: `minecraft:icon` - ชื่อที่อ้างอิงจาก `item_texture.json`

### 2. `RP/attachables/nia_head_1.json` (Resource Pack)
- บรรทัดที่ 12: `materials` - เลือกวัสดุ (ปกติไม่ต้องแก้)
- บรรทัดที่ 16: `textures` - ทางไปหาไฟล์ลาย (Texture) พาดบนโมเดล
- บรรทัดที่ 20: `geometry` - ทางไปหาโมเดล 3D (ต้องตรงกับชื่อในไฟล์ models)

### 3. `RP/texts/en_US.lang`
- จัดการเรื่องภาษาและการแสดงผล หากต้องการให้รองรับภาษาไทย ให้สร้างไฟล์ `th_TH.lang` แล้วคัดลอกข้อความไปใส่ (แก้เฉพาะหลังเครื่องหมาย `=`)

---

## ⚠️ ข้อควรระวัง
- **UUID:** ห้ามใช้ UUID ซ้ำของเดิม (ต้องสร้างใหม่ทุกครั้งที่สร้าง Addon ใหม่)
- **JSON Syntax:** ระวังอย่าลบเครื่องหมายปีกกา `{ }` หรือจุลภาค `,` เพราะจะทำให้ Addon เสียหายและเกมเปิดไม่ติด
- **Folder Names:** ห้ามเปลี่ยนชื่อโฟลเดอร์ `items`, `models`, `textures`, และอื่นๆ เพราะระบบของ Minecraft กำหนดไว้แล้ว
