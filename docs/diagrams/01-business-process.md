# 01 — Business process (As-Is / To-Be)

content-quote-generator-web (Quote Desk, quote-generator.bookchaowalit.com) คือเดโมสำรับคำคม 5 ใบที่ฝังในโค้ด ทำงานในเบราว์เซอร์: ผู้เยี่ยมชมเลือก สุ่มใบใหม่ เก็บไว้ (ใน `localStorage`) และคัดลอกไปคลิปบอร์ด; มี MCP endpoint อ่านอย่างเดียวบนสำรับเดียวกัน ไม่มี backend ที่เก็บข้อมูล

Last reviewed: 2026-11-28 · commit `febe3c9`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  AUTHOR["owner/AI แก้ QUOTES ใน lib/quotes.ts"] --> PR["push / PR"]
  PR --> CI["CI: lint, typecheck, tests, build, security scan (ไม่ deploy)"]
  PUSHMAIN["push main"] -.->|"แยกจาก CI (Vercel Git ไม่ผ่าน ci.yml)"| DEPLOY["Vercel Git link deploy push ไป main (ตรวจ 2026-11-28)"]
  VISITOR["ผู้เยี่ยมชม"] --> PAGE["หน้า / (App shell, client component)"]
  DEPLOY --> PAGE
  PAGE --> LOAD["อ่าน localStorage quote-desk-saved-v1 ผ่าน parseSaved"]
  LOAD -->|"ไม่มี/เสีย/storage ถูกบล็อก"| EMPTY["ไม่มีใบที่เก็บไว้ (อยู่ในหน่วยความจำของหน้า)"]
  PAGE --> PICK["เลือกจากรายการ หรือ Deal another (สุ่ม ไม่ซ้ำใบเดิม)"]
  PICK --> KEEP["Keep card: toggle ใบที่เก็บ + นับที่หัวหน้า"]
  KEEP --> SAVE["writeStored (อ่านล่าสุดแล้วเขียน)"]
  SAVE -->|"เต็ม/บล็อก"| NOTE["หน้าแจ้งว่าเก็บไว้เฉพาะการเข้าชมนี้"]
  PICK --> COPY["Copy quote: navigator.clipboard.writeText"]
  COPY -->|สำเร็จ| OK["Copied to the clipboard"]
  COPY -->|"ล้ม"| FAILMSG["แสดงข้อความว่าคัดลอกไม่ได้"]
  PAGE -->|error| SENTRY["Sentry (ถ้ามี DSN; beforeSend ลบ request/user/breadcrumbs/extra, เก็บเฉพาะ contexts ของแพลตฟอร์ม, ตัด ?query/#hash ในข้อความ/ชื่อไฟล์/transaction)"]
  CLIENT["MCP client"] --> MCP["POST /api/mcp: tools/list, tools/call (params.name = get_all, get_by_id, search)"]
  MCP -->|"quote ID/tool/method ไม่รู้จัก"| ERR["JSON-RPC error, 400"]
```

Sources: `lib/quotes.ts`, `lib/use-stored-state.ts`, `app/page.tsx`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

หมายเหตุ: `README.md` ยังเขียนว่าใบที่เก็บไว้ไม่ถูกบันทึกและ reload จะล้าง แต่โค้ดและ `PRODUCT.md` ระบุว่าเก็บใน `localStorage` (`quote-desk-saved-v1`). Vercel Git link ของโปรเจกต์ `bookchaowalit-quote-generator-frontend` deploy push ไป `main` (ตรวจผ่าน Vercel API 2026-11-28; production รันตรงกับ `main` HEAD d83a35a (deploy ผ่าน Vercel Git, ตรวจ 2026-11-28)). คำที่มาของคำคมไม่มีการอ้างอิงแหล่ง

## To-Be

ยังไม่มี To-Be ของตัวผลิตภัณฑ์ ส่วนงาน deploy D9 (ผูก Vercel Git กับรีโปนี้) เสร็จแล้ว ตรวจ 2026-11-28 (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำและข้อจำกัดที่รู้)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของกระบวนการ → owner กำหนดว่าจะเพิ่มความสามารถ (แหล่งคำคม, export ภาพ) หรือคงเป็นเดโม | decide | owner | ไม่มีใน `PRODUCT.md` / `specs/` |
| G2 | README ว่า reload ล้างใบที่เก็บไว้ แต่โค้ดเก็บใน localStorage → เอกสารตรงกับโค้ด | todo | claude | `lib/use-stored-state.ts`, `lib/quotes.ts` (`SAVED_KEY`) เทียบ `README.md` §What it does not do |
| G3 | push main ไม่ deploy ตามสถานะที่บันทึกใน PRODUCT.md (Vercel Git link ชี้รีโปเก่า) → ตรวจ Git link และเวอร์ชันที่ production รัน แล้วผูก Vercel Git | done | owner | `PRODUCT.md` §Live URL and deploy state (D9); Vercel API 2026-11-28: project `bookchaowalit-quote-generator-frontend` Git link → `bookchaowalit-website/content-quote-generator-web`, production branch `main` |

## Open questions

- ข้อจำกัดที่ทราบ (สองแท็บบันทึกพร้อมกัน, ไม่มี Undo เมื่อเอาออกจาก Saved) อยู่ใน `PRODUCT.md` ยังไม่มีแผนแก้ที่เขียนไว้
