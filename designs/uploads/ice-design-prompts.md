# Design Prompts — ระบบส่งน้ำแข็ง (Ice Delivery)

ชุด prompt สำหรับวางลง design tool (Claude Design / v0 / Figma Make / Lovable ฯลฯ) เพื่อออกแบบ UI ทั้งระบบ
แยกเป็น 3 ตัว ใช้ **ตามลำดับ**: ① Design System → ② Host UI → ③ Client UI

**กฎเหล็กที่อยู่ในทุก prompt:** ห้ามใช้ emoji เป็นไอคอนเด็ดขาด — ใช้ **Lucide icons** (line style, stroke 1.75) แทนทั้งหมด

> วิธีใช้: paste **Prompt ①** ก่อนให้ tool สร้าง design system / token / component base → แล้วค่อย paste ② และ ③ ในเธรดเดียวกัน (มันจะอ้าง token จาก ① ต่อได้) ถ้า tool แยกเธรด ให้ paste “Shared Tokens” ด้านล่างนำหน้า ② และ ③

---

## Shared Tokens (อ้างอิงร่วม — แปะนำหน้าได้ถ้าจำเป็น)

```
แบรนด์: ระบบจัดส่ง + บัญชี สำหรับร้านน้ำแข็ง · โทน "น้ำแข็ง/เย็น" + "ส่งของ/อบอุ่น"
อารมณ์: professional, สะอาด, คอนทราสต์สูง, อ่านง่ายกลางแดด, ไม่หวือหวา

COLOR TOKENS
  --primary        #0E4A5A   (teal เข้ม — แบรนด์หลัก/หัวข้อ/แถบนำทาง)
  --primary-2      #0A3744   (teal เข้มกว่า — hover/active)
  --primary-soft   #1C6E83   (teal อ่อน — avatar/accent บนพื้นเข้ม)
  --accent         #C2711B   (amber — ปุ่ม CTA หลัก, ลิงก์เน้น)
  --accent-2       #A85F12   (amber hover)
  --success/cash   #15803D   (เงินสด/สำเร็จ)  · soft #E2F3E9
  --warning/credit #B5660F   (เครดิต/รออนุมัติ) · soft #FBEEDB
  --info/pending   #1366A8   (สถานะรอ/ข้อมูล)  · soft #E1EEF8
  --danger         #B23A3A   (ลบ/เงินขาด/หนี้เกินกำหนด) · soft #F8E5E3
  --bg             #F4F8F9   --surface #FFFFFF   --surface-2 #F2F7F9
  --ink            #0A2129   --ink-2 #3D5862   --ink-3 #6B838C
  --line           #D7E3E7   --line-strong #C0D2D8

TYPOGRAPHY (ต้องรองรับ ไทย + Latin + เมียนมา)
  Display/หัวข้อ : "Bai Jamjuree" 600/700
  Body/UI       : "IBM Plex Sans Thai" 400/500/600
  ภาษาเมียนมา    : "Noto Sans Myanmar"
  ตัวเลข/เงิน     : "IBM Plex Mono" 500/600 (tabular figures)
  สเกล: 12 13 14 16 18 22 28 36 · line-height body 1.6

SPACING/SHAPE: ระบบ 4/8px · radius 10–16px (การ์ด 15) · เงา 2 ระดับ (sm/lg) นุ่ม โทนน้ำเงินอม

ICONS — ห้ามใช้ emoji ทุกกรณี
  ใช้ Lucide เท่านั้น · line style · stroke 1.75 · ขนาด 20 (inline) / 24 (nav)
  ไอคอนที่ต้องใช้ (ชื่อ Lucide):
    snowflake(โลโก้) · truck · map · map-pin · clipboard-list · camera ·
    banknote(เงินสด) · notebook-pen(เครดิต) · lock · circle-check · package ·
    calculator · users · bar-chart-3 · pie-chart · upload-cloud(sync) · refresh-cw ·
    wifi / wifi-off · server(host) · satellite(GPS) · languages(สลับภาษา) ·
    chevron-right · arrow-left · plus · x · alert-triangle · clock

ACCESSIBILITY: contrast ≥ 4.5:1, focus ring มองเห็นชัด, ไม่สื่อความหมายด้วยสีอย่างเดียว
(สถานะต้องมีไอคอน+ข้อความกำกับเสมอ), รองรับ prefers-reduced-motion
```

---

## ① PROMPT — Design System

```
คุณคือ senior product designer ออกแบบ "design system" สำหรับซอฟต์แวร์จัดส่งน้ำแข็ง
แบบ offline-first ที่ผู้ใช้เป็นพนักงานส่งของ low-tech และเจ้าของร้าน

บริบทสำคัญ:
- ใช้งานกลางแดด → ต้องคอนทราสต์สูง อ่านง่าย ปุ่มใหญ่
- รองรับ 2 ภาษา: ไทย + เมียนมา (ตัวอักษรพม่า) สลับได้
- โทนแบรนด์ "น้ำแข็ง/เย็น" (teal) + "ส่งของ" (amber)

สร้าง design system ให้ครบ:
1) Color tokens (semantic): primary, accent, success/cash, warning/credit,
   info/pending, danger, พร้อม soft variant และ surface/ink/line
   ใช้ค่าเหล่านี้:
     primary #0E4A5A / primary-2 #0A3744 / accent #C2711B
     cash #15803D / credit #B5660F / pending #1366A8 / danger #B23A3A
     bg #F4F8F9 / surface #FFFFFF / surface-2 #F2F7F9
     ink #0A2129 / ink-2 #3D5862 / ink-3 #6B838C / line #D7E3E7
2) Typography scale: Display="Bai Jamjuree", Body/UI="IBM Plex Sans Thai",
   Myanmar="Noto Sans Myanmar", Numbers="IBM Plex Mono" (tabular)
3) Spacing 4/8 · radius 10–16 · elevation 2 ระดับ (นุ่ม โทนน้ำเงินอม)
4) Iconography: ★ ห้ามใช้ emoji เด็ดขาด ★ ใช้ Lucide line icons stroke 1.75
   ขนาด 20/24 เป็นมาตรฐานเดียวทั้งระบบ
5) Core components + ทุก state (default/hover/active/focus/disabled):
   - Button (primary=accent, secondary=outline teal, ghost, danger)
   - Status chip (cash/credit/pending/done — มีไอคอน+ข้อความ ไม่ใช้สีอย่างเดียว)
   - Card, Input/Select, Toggle/Switch, Table, Toast, Modal/Sheet, Avatar, Tabs/Nav item
6) ส่งออกเป็น: ตาราง token + หน้าตัวอย่าง component (style guide) สีสว่าง (light)
   เผื่อ dark mode เป็น optional

ข้อห้าม: ไม่ใช้ gradient ม่วง/ชมพูแบบ AI, ไม่ใช้ emoji, ไม่ใช้ฟอนต์ที่ไม่รองรับไทย/พม่า
```

---

## ② PROMPT — Host UI (เจ้าของร้าน · เดสก์ท็อป)

```
ใช้ design system ก่อนหน้า (teal+amber, Bai Jamjuree/IBM Plex Sans Thai/IBM Plex Mono,
Lucide icons line stroke 1.75 — ★ ห้าม emoji ★) ออกแบบ "Host Dashboard" แบบ
เว็บเดสก์ท็อป รันบนคอมที่บ้านบน LAN สำหรับเจ้าของร้านน้ำแข็ง

โครงหลัก: Sidebar (teal เข้ม) ซ้าย + Top bar + Content ขวา
Sidebar nav (ไอคอน Lucide + label, ไฮไลต์หน้าที่เลือก):
  - ภาพรวมวันนี้ (icon: layout-dashboard)
  - จัดเส้นทาง (icon: map)
  - งานที่ส่งกลับ (icon: package)
  - อนุมัติเครดิต (icon: notebook-pen, มี badge ตัวเลขรออนุมัติ)
  - บัญชี (icon: calculator)
  - ลูกค้า (icon: users)
Top bar: ชื่อหน้า + วันที่ + สถานะ LAN/เครื่องพนักงานที่เชื่อมต่อ (icon: wifi)

ออกแบบทั้ง 6 หน้า:
1) ภาพรวมวันนี้ — KPI 4 ใบ (เงินสด/เครดิต/ส่งแล้ว/ลูกหนี้คงค้าง) +
   feed งานที่เพิ่ง sync กลับ (รูป thumbnail, ลูกค้า, ยอด, chip เงินสด/เครดิต) +
   สถานะพนักงานรายคน + alert คำขอเครดิตค้าง
2) จัดเส้นทาง — รายการจุดส่ง (เลขลำดับ, ลูกค้า, สินค้า, ยอด, toggle "เครดิตได้"
   ที่เปิดได้เฉพาะลูกค้าที่อนุมัติแล้ว) + ฟอร์มเพิ่มจุด + ปุ่ม "ส่งเส้นทางเข้าเครื่องพนักงาน"
3) งานที่ส่งกลับ — ตาราง: ลูกค้า / สินค้า / ยอด / การจ่าย (chip) / หลักฐาน(รูป+พิกัด) / เวลา
4) อนุมัติเครดิต — การ์ดคำขอจากหน้างาน (ชื่อ, ผู้ขอ, วงเงิน, เหตุผล) + ปุ่ม อนุมัติ/ปฏิเสธ
5) บัญชี — (ก) กระทบยอดเงินสดรายวันต่อพนักงาน มีสถานะ ตรง/ขาด (ใช้ icon ไม่ใช่อีโมจิ),
   (ข) ตาราง AR Aging แยก 1-30/31-60/60+ วัน (60+ เน้น danger),
   (ค) สรุป P&L รายเดือน (รายได้ − ต้นทุน − ค่าใช้จ่าย = กำไรสุทธิ)
6) ลูกค้า — ตาราง: ชื่อ / ประเภท / สถานะเครดิต (chip) / วงเงิน / ยอดค้าง / ปุ่มเปิด-ปิดเครดิต

ข้อกำหนด: ใช้ tabular numerals กับทุกตัวเลขเงิน, ตารางมี hover state,
chip สถานะมีไอคอน+ข้อความ, ทุกปุ่มมี state ครบ, responsive ลงมาที่ ~1024px ได้
★ ทุกไอคอนเป็น Lucide ห้าม emoji ★
```

---

## ③ PROMPT — Client UI (พนักงานส่ง · มือถือ/แท็บเล็ต · PWA)

```
ใช้ design system เดียวกัน (teal+amber, ฟอนต์ชุดเดิม, Lucide icons stroke 1.75 —
★ ห้าม emoji ทุกที่ ★) ออกแบบแอปพนักงานส่งน้ำแข็ง เป็น PWA มือถือ (mobile-first)
ผู้ใช้ low-tech ใช้กลางแดด → ปุ่มใหญ่ ≥56px, พิมพ์น้อยสุด, คอนทราสต์สูง,
หนึ่งจอ = หนึ่ง action หลัก, ทำงาน offline

ต้องมีปุ่มสลับภาษา ไทย ⇄ မြန်မာ (icon: languages) ทุกหน้าหลัก

ออกแบบหน้าจอ:
1) เข้าระบบ — เลือกชื่อพนักงาน (การ์ดรูป/avatar) + คีย์ PIN 4 หลัก (numpad ปุ่มใหญ่)
   + ปุ่มสลับภาษามุมบน
2) เส้นทางวันนี้ — top bar (avatar, ชื่อ, สถานะ offline ด้วย icon wifi-off, สลับภาษา) +
   หัวข้อ + progress bar + รายการจุดส่งเป็น "เส้นไทม์ไลน์แนวตั้ง" (เลขลำดับเป็นจุดบนเส้น,
   จุดที่ส่งแล้วเป็น check สีเขียว) แต่ละการ์ด: ชื่อลูกค้า, โน้ตที่อยู่, จำนวน×ราคา, ยอดรวม,
   chip สถานะ (รอส่ง/เก็บเงินสด/ลงเครดิต) + tag "เครดิตได้" (เส้นประ) ถ้าอนุญาต
3) รายละเอียดจุดส่ง — สรุปออเดอร์ + บล็อกหลักฐาน 2 ช่อง: "ถ่ายรูป" (icon camera) และ
   "จับพิกัด GPS" (icon map-pin) ที่ติ๊กถูกเมื่อทำเสร็จ + ปุ่มจ่ายเงิน 2 ปุ่มใหญ่:
   "เก็บเงินสด" (cash, icon banknote) และ "ลงเครดิต" (credit, icon notebook-pen)
   โดยปุ่มเครดิต "ล็อก" (icon lock) ถ้าลูกค้าไม่อยู่ใน allowlist + ลิงก์ "ลูกค้าขอเปิดเครดิตใหม่"
   *ปุ่มจ่ายเงินจะ active ก็ต่อเมื่อมีรูป+พิกัดครบ*
4) บันทึกเงินสด (bottom sheet) — แสดงยอด, ช่องแก้จำนวน, ปุ่มลัดจำนวนเงิน, ยืนยันรับเงิน
5) ฟอร์มขอเปิดเครดิต — ชื่อลูกค้า, วงเงิน, เหตุผล + โน้ตว่า "รออนุมัติจากเจ้าของ"
6) สรุปงาน/sync — สถิติวันนี้ (เงินสด/เครดิต/ส่งสำเร็จ/คำขอใหม่) +
   แบนเนอร์ "ส่งข้อมูลเข้าเครื่องบ้าน" (icon upload-cloud) แสดงจำนวนรายการรอ sync

State สำคัญ: สถานะ offline ชัดเจน, ตัวนับ "รอ sync", feedback ทุกการกด,
chip สถานะมีไอคอน+ข้อความ (ไม่ใช้สีอย่างเดียว), touch target ≥44px, ระยะห่างปุ่ม ≥8px
★ ไอคอนทั้งหมดเป็น Lucide line ห้าม emoji แม้แต่ปุ่มเดียว ★
```

---

### หมายเหตุการแทน emoji → Lucide (เผื่อ tool ถาม)

| เดิม (emoji) | ใช้ Lucide |
|---|---|
| 🧊 โลโก้ | `snowflake` |
| 📷 ถ่ายรูป | `camera` |
| 📍 GPS | `map-pin` / `satellite` |
| 💵 เงินสด | `banknote` |
| 📒 เครดิต | `notebook-pen` |
| 🔒 ล็อก | `lock` |
| ✓ สำเร็จ | `circle-check` |
| 📋 เส้นทาง | `clipboard-list` |
| 🗺️ จัดเส้นทาง | `map` |
| 📦 งานที่ส่งกลับ | `package` |
| 🧮 บัญชี | `calculator` |
| 👥 ลูกค้า | `users` |
| 📊 รายงาน | `bar-chart-3` / `pie-chart` |
| ⤴️ sync | `upload-cloud` / `refresh-cw` |
| 🛜 / ออฟไลน์ | `wifi` / `wifi-off` |
| 🏠 host | `server` |

> ถ้าจะใช้กับ tool ที่ถนัดภาษาอังกฤษ (v0/Lovable) บอกได้ ผมแปลง prompt ทั้งสามเป็นภาษาอังกฤษให้
