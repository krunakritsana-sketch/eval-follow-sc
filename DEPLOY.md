# คู่มือนำ GAS Web App ขึ้น GitHub Pages / Netlify

## 1) ฝั่ง Google Apps Script (ทำก่อน)

1. ใช้ `Code.gs` ที่แนบมา — จุดสำคัญคือ `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)`
2. เมนู **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**
   (แก้ deployment เดิม URL `/exec` จะไม่เปลี่ยน)
3. ตั้งค่า
   - Execute as: **Me**
   - Who has access: **Anyone**
4. ทดสอบเปิด URL `/exec` ตรง ๆ ในหน้าต่าง Incognito ต้องเข้าได้โดยไม่ต้อง login

### เรื่องแถบเตือนด้านบนของ Google
แถบ "This application was created by a Google Apps Script user" **ไม่สามารถลบด้วยโค้ดได้** (อยู่ใน frame ของ Google คนละโดเมน แก้จากภายนอกไม่ได้) ทางเลือก:

| วิธี | ผลลัพธ์ |
|---|---|
| Deploy ด้วยบัญชี **Google Workspace** (โดเมนองค์กร/โรงเรียน) และผู้ใช้อยู่ในโดเมนเดียวกัน | ไม่แสดงแถบ (เสถียรที่สุด) |
| ตั้ง `--gas-banner-offset` ใน `index.html` เป็นความสูงแถบ เช่น `40px` | เลื่อน iframe ขึ้นบังแถบไว้ (ปรับค่าตามที่เห็นจริง; ต้องจัดเลย์เอาต์ GAS ให้มีช่องว่างด้านบนเท่ากัน) |

## 2) GitHub Pages

1. สร้าง repo ใหม่ (Public) เช่น `my-gas-app`
2. อัปโหลด `index.html` ไว้ที่ root (ไฟล์ `netlify.toml`, `_headers` ใส่ได้ ไม่เสียหาย GitHub Pages จะข้าม)
3. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**
4. รอ 1–2 นาที ได้ลิงก์ `https://<username>.github.io/my-gas-app/`
5. หมายเหตุ: GitHub Pages ตั้ง HTTP Headers เองไม่ได้ (ไฟล์ index.html ทำงานได้ปกติโดยไม่ต้องมี)

## 3) Netlify

**วิธี A — ลากวาง (เร็วสุด)**
1. เข้า app.netlify.com → **Add new site → Deploy manually**
2. ลากโฟลเดอร์ที่มี `index.html`, `netlify.toml`, `_headers` ไปวาง

**วิธี B — เชื่อมกับ GitHub (อัปเดตอัตโนมัติ)**
1. **Add new site → Import an existing project → GitHub** → เลือก repo
2. Build command: เว้นว่าง / Publish directory: `.`
3. Deploy — ทุกครั้งที่ push จะอัปเดตเอง

(ใช้ `netlify.toml` **หรือ** `_headers` อย่างใดอย่างหนึ่งก็พอ หากมีทั้งคู่ Netlify จะรวมกัน)

### โดเมนตัวเอง
Netlify: **Domain management → Add custom domain** แล้วตั้ง DNS ตามที่แจ้ง (HTTPS ออกให้อัตโนมัติ)

## 4) ตรวจสอบหลัง Deploy
- เปิดบนมือถือและคอม: ไม่มี scrollbar ซ้อน, Address Bar ยังเป็นโดเมนของ GitHub/Netlify
- ส่งลิงก์ในแชท LINE: ถ้าการ์ดพรีวิวไม่ขึ้น ให้ล้างแคชด้วย LINE URL Debugger / Facebook Sharing Debugger
- ตรวจ URL โลโก้ให้เปิดได้จริง (ลิงก์ที่ให้มามีจุดไข่ปลา `....` อยู่ในชื่อไฟล์ หากรูปไม่ขึ้นให้คัดลอกลิงก์เต็มจากเว็บ imgz ใหม่)

## 5) ข้อจำกัดที่ควรรู้
- กล้อง/ไมค์/GPS: iframe ของ GAS ซ้อนอยู่ใน sandbox อีกชั้นของ Google บางเบราว์เซอร์ (โดยเฉพาะ In-App Browser ของ LINE/Facebook) อาจยังบล็อกสิทธิ์เหล่านี้ แม้ใส่ `allow` ครบแล้ว
- ถ้าเว็บ GAS ต้องการ redirect ตัวเอง (`window.top.location`) จะเปลี่ยน URL ออกจากโดเมนของคุณ ให้เลี่ยงในโค้ดฝั่ง client
