# LeaseSure — Enterprise Residential Lease & LegalTech Platform

แพลตฟอร์ม LegalTech สำหรับบริหารสัญญาเช่า **หอพัก / อพาร์ตเมนต์**, **คอนโดมิเนียม / อาคารชุด**, และ **บ้านเดี่ยว / ทาวน์โฮมในหมู่บ้านจัดสรร** พร้อมระบบบังคับเข้าสู่ระบบก่อนทำธุรกรรมทุกขั้นตอน (Strict Authentication Gate) ทั้งระดับ Edge Middleware และ API Route

## Core Features
- **Strict Login-Before-Transaction Gate:** ป้องกันทุกหน้าทำธุรกรรม (`/workspace`, `/auto-fill`, `/documents`, `/receipts`, `/status`, `/ai-legal`, `/law-checker`, `/rent-calculator`, `/profile`) ด้วย Edge Middleware (`src/middleware.js`) และตรวจซ้ำทุก Transaction API ด้วย `requireAuth()` (คืน `401 Unauthorized` ทันทีหากยังไม่ล็อกอิน)
- **Residential Lease Workspace:** บริหารสัญญาเช่า 5 ขั้นตอน (ตกลงเงื่อนไข -> เอกสาร PDPA & สัญญา -> ชำระมัดจำ/อากรแสตมป์ -> ตรวจรับห้อง & จดมิเตอร์ -> ส่งมอบกุญแจ Active Lease)
- **OCPB 2019 & Civil Code Compliance:** ตรวจสอบเกณฑ์ สคบ. พ.ศ. 2562 (เงินประกัน/ล่วงหน้า ค่าน้ำ-ไฟ ข้อสัญญาต้องห้าม) และคำนวณค่าอากรแสตมป์ 1 บาท ต่อค่าเช่า 1,000 บาท
- **Auto-Fill A4 Document Generator:** ออกสัญญาเช่า ใบตรวจรับห้องพร้อมมิเตอร์ และใบเสร็จรับเงินมาตรฐานพร้อมพิมพ์ PDF

## Quick Start
```bash
npm install
cp .env.example .env.local
rm -rf .next
npm run dev
```

### บัญชีทดสอบ (Demo Accounts)
- **ผู้ให้เช่า (Landlord):** `landlord@leasesure.co.th` / `LeaseSure2026!`
- **ผู้เช่า (Tenant):** `tenant@leasesure.co.th` / `LeaseSure2026!`

## Automated Testing
```bash
# Unit & Compliance Tests (Vitest)
npm test

# Full-System & Auth-Gate E2E Tests (Playwright)
npx playwright install chromium
npm run test:e2e
```
# unknown_project
# unknown_project
