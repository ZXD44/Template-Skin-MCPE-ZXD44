# Minecraft Addon Template (Head Pack)

ยินดีต้อนรับสู่เทมเพลตสำหรับสร้าง Minecraft Addon ประเภท "Head Pack" (หัวสวมใส่)! เทมเพลตนี้ช่วยให้คุณสามารถสร้างหัวใหม่ๆ หรือแก้ไขของที่มีอยู่ได้ง่ายขึ้น โดยมีโครงสร้างที่จัดเตรียมไว้ให้แล้ว

---

## 🛠️ จุดที่ต้องแก้ไข (Where to Edit)

เพื่อให้ Addon นี้กลายเป็นของคุณเอง คุณควรแก้ไขในจุดต่างๆ ดังนี้:

### 1. ข้อมูลพื้นฐาน (Manifests)
ต้องเปลี่ยนชื่อ, คำอธิบาย และ **UUID** (รหัสประจำตัว) เพื่อไม่ให้ซ้ำกับ Addon อื่นๆ
- `/Behavior_Pack/manifest.json`
- `/Resource_Pack/manifest.json`
  > **คำแนะนำ:** คุณสามารถสร้าง UUID ใหม่ได้ที่ [uuidgenerator.net](https://www.uuidgenerator.net/) โดยต้องเปลี่ยนทั้ง 3 ตัวใน BP และ 2 ตัวใน RP

### 2. ชื่อไอเทมในเกม (Language/Translation)
แก้ไขชื่อที่ผู้เล่นจะเห็นในเกม
- `/Resource_Pack/texts/en_US.lang`
  - แก้ไขข้อความหลังเครื่องหมาย `=` เช่น `item.nia:head_1.name=ชื่อใหม่ของคุณ`

### 3. รูปภาพไอคอน Pack (Pack Icon)
เปลี่ยนรูปภาพที่จะแสดงในหน้าเลือก Addon ของ Minecraft
- `/Behavior_Pack/pack_icon.png`
- `/Resource_Pack/pack_icon.png`
  - (ใช้ภาพขนาด 256x256 หรือ 512x512 พิกเซล)

### 4. โมเดลและพื้นผิว (Models & Textures)
หากต้องการเปลี่ยนหน้าตาของหัว:
- **โมเดล (3D):**
  - `/Resource_Pack/models/entity/nia_head_1.json`
  - `/Resource_Pack/models/entity/nia_head_2.json`
- **พื้นผิว (Textures):**
  - `/Resource_Pack/textures/items/pamobile/` (สำหรับรูปไอเทมในช่องเก็บของ)
  - `/Resource_Pack/textures/entity/nia/` (สำหรับลายพาดบนโมเดล 3D)

### 5. การตั้งค่าไอเทม (Item Definitions)
หากต้องการเปลี่ยนชื่อ Identifier (เช่น `nia:head_1` เป็นอย่างอื่น):
- `/Behavior_Pack/items/` (ไฟล์ .json ทั้งหมด)
- `/Resource_Pack/attachables/` (ไฟล์ .json ทั้งหมด)
- `/Resource_Pack/textures/item_texture.json` (ต้องแก้ให้ตรงกับทางที่เก็บไฟล์ภาพ)

---

## 🚀 วิธีการนำไปใช้ (How to Use)

1. **คัดลอกไฟล์:** ดาวน์โหลดโฟลเดอร์ `Behavior_Pack` และ `Resource_Pack`
2. **แก้ไข:** ตามรายการด้านบน
3. **Zip & Install:**
   - บีบอัดโฟลเดอร์ทั้งสอง (แยกกัน) เป็นไฟล์ `.zip`
   - เปลี่ยนนามสกุลจาก `.zip` เป็น `.mcpack`
   - ดับเบิลคลิกเพื่อติดตั้งใน Minecraft
   - หรือหากใช้คอมพิวเตอร์ ย้ายโฟลเดอร์ไปที่:
     `%localappdata%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\`

---

## ➕ การเพิ่มหัวใหม่ (How to add more heads)

หากคุณต้องการเพิ่มหัวที่ 3, 4 ... เข้าไปใน Template นี้:

1. **Behavior Pack (BP):**
   - คัดลอกไฟล์ `nia_head_1.json` เป็น `nia_head_3.json`
   - แก้ไข `identifier` ด้านในให้เป็น `nia:head_3`
2. **Resource Pack (RP):**
   - **Attachables:** คัดลอก `nia_head_1.json` และ `nia_head_1.player.json` แล้วแก้ชื่อไฟล์และ `identifier` ด้านในให้เป็น `nia:head_3`
   - **Models:** ใส่ไฟล์ `.json` ของโมเดล 3D ใหม่ใน `models/entity/`
   - **Textures:** ใส่ไฟล์ภาพพื้นผิวใหม่ใน `textures/entity/` และไอคอนใน `textures/items/`
   - **Item Texture:** เพิ่มทางไปหาภาพ (Path) ใน `textures/item_texture.json`
   - **Language:** เพิ่มบรรทัดชื่อไอเทมใน `texts/en_US.lang`

---

---

## 📝 รายละเอียดโครงสร้างโฟลเดอร์
- **Behavior_Pack**: เก็บข้อมูลเชิงตรรกะ เช่น ความสามารถของไอเทม
- **Resource_Pack**: เก็บข้อมูลพื้นผิว (Texture), โมเดล (Model) และชื่อที่แสดงผล (Language)

---

## 📜 ลิขสิทธิ์และการใช้งาน (Copyright & License)

- **ลิขสิทธิ์:** สงวนลิขสิทธิ์ © 2026 ZirconX
- **เงื่อนไข:** สามารถนำไปดัดแปลง แก้ไข และแจกจ่ายต่อได้ แต่ต้องระบุชื่อผู้สร้างเดิม (ZirconX) และห้ามนำไปใช้เพื่อการเชิงพาณิชย์โดยไม่ได้รับอนุญาต

---

*สร้างโดย (ZirconX Template)*
