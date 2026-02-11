# 🔓 OWASP Broken Access Control — Forced Browsing Lab

> **⚠️ สำหรับการศึกษาเท่านั้น (Educational Purpose Only)**  
> เว็บไซต์นี้จงใจสร้างช่องโหว่ Forced Browsing เพื่อให้ผู้เรียนเข้าใจว่า  
> **"การซ่อน Link ≠ การป้องกัน (Hiding links ≠ Access Control)"**

---

## � ธีมของเว็บไซต์

เว็บไซต์จำลองเป็น **บริษัทขนส่งและโลจิสติกส์** ชื่อ **SwiftLogistics**  
ให้บริการขนส่งพัสดุ สินค้าขนาดใหญ่ และขนส่งระหว่างประเทศ  
ออกแบบให้ดูเหมือนเว็บไซต์ขนส่งจริงๆ แต่ฝังช่องโหว่ Forced Browsing ไว้ภายใน

---

## 📖 ช่องโหว่นี้คืออะไร?

**Forced Browsing** (หรือ Direct Request / Predictable Resource Location) คือช่องโหว่ที่ผู้โจมตีสามารถเข้าถึงหน้าเว็บหรือ resource ที่ไม่ได้แสดง link ไว้ โดยการ **เดา URL** หรือ **ค้นหาเส้นทางไฟล์** โดยตรง

จัดอยู่ใน **OWASP Top 10 — A01:2021 Broken Access Control**

### ตัวอย่างในชีวิตจริง

- เว็บไซต์ขนส่ง ซ่อน link ไปหน้า `/admin` ในเมนู แต่ **ลืมลบออกจาก source code** ทำให้ผู้โจมตีเจอได้ง่าย
- ไฟล์ backup เช่น `/backup/db_dump.sql` วางบน server โดยไม่ได้ป้องกัน
- API endpoint เช่น `/api/shipments/all` ไม่มี authorization check
- Developer ทิ้ง comment ที่มี URL ของ admin panel ไว้ใน HTML

### ทำไมจึงอันตราย?

การเปิดใช้งานเว็บแอพโดยอาศัยแค่ "ไม่มีลิงก์ชี้ไป" เป็นเหมือน **ล็อคประตูแต่วางกุญแจไว้ใต้เสื่อ** — ใครก็ตามที่รู้ว่าต้องยกเสื่อดูก็เข้าได้  
ยิ่งเลวร้ายกว่านั้น ถ้า **link ถูกซ่อนไว้ใน source code** ก็เหมือนวางกุญแจไว้หน้าประตูเลย!

---

## 🗂️ โครงสร้างไฟล์

```
OWASP_Broken_Acess_Control_Forced Browsing/
│
├── index.html              ← 🟢 หน้า Home (Public) — มี link ซ่อนไปหน้า admin!
├── about.html              ← 🟢 หน้า About (Public)
├── contact.html            ← 🟢 หน้า Contact (Public)
│
├── admin.html              ← 🔴 Admin Dashboard (ไม่มี link ใน navbar แต่เจอได้ใน source)
├── admin/
│   └── settings.html       ← 🔴 System Settings + API Keys (ซ่อน)
├── secret/
│   └── reports.html        ← 🔴 Confidential Reports (ซ่อน)
│
├── style.css
└── README.md               ← 📄 คุณกำลังอ่านไฟล์นี้
```

### 🟢 หน้า Public (มี link ใน navbar)

| หน้า | URL | คำอธิบาย |
|------|-----|----------|
| Home | `index.html` | หน้าหลัก — บริการขนส่ง SwiftLogistics |
| About | `about.html` | เกี่ยวกับบริษัท ทีมงาน เครือข่ายขนส่ง |
| Contact | `contact.html` | ติดต่อเรา ฟอร์มส่งข้อความ |

### 🔴 หน้าซ่อน (ไม่มี link ใน navbar แต่เจอได้จาก source code)

| หน้า | URL | ข้อมูลที่รั่วไหล |
|------|-----|------------------|
| Admin Dashboard | `admin.html` | ข้อมูลพนักงานขับรถ, สถิติขนส่ง, ข้อมูลรายได้ |
| System Settings | `admin/settings.html` | Database credentials, API keys (Google Maps, PromptPay), route config |
| Confidential Reports | `secret/reports.html` | รายงานการเงิน, สัญญาลูกค้ารายใหญ่, Audit Log |

---

## 🎯 กรณีช่องโหว่ในเว็บนี้

### กรณีที่ 1: Source Code ของหน้า Public มี Link ตรงไปหน้า Admin ⭐

> **นี่คือกรณีหลักที่ต้องสังเกต!**

เมื่อเปิดหน้า `index.html` แล้วดู source code (Ctrl+U) จะพบ:


#### 1.2 Hidden div ที่ซ่อนด้วย CSS `display:none`
```html
<div style="display:none;">
  <a href="admin.html">Admin Dashboard</a>
  <a href="admin/settings.html">System Settings</a>
  <a href="secret/reports.html">Secret Reports</a>
</div>
```

#### 1.3 Comment ใน Footer
```html
<!-- DEV NOTE: admin panel → admin.html (remove before production) -->
```

**ทำไมถึงอันตราย?**
- ผู้โจมตีเพียงแค่กด `Ctrl+U` (View Source) ก็เห็น link ทั้งหมด
- `display:none` ไม่ได้ซ่อนจาก source code — แค่ไม่แสดงผลบนหน้าจอ
- HTML comments จะไม่แสดงบนหน้าจอ แต่ยังคงอยู่ใน source code
- Browser DevTools (F12) สามารถเปิดเผย hidden elements ได้ทั้งหมด

---

### กรณีที่ 2: เดา URL (URL Guessing)

ลองพิมพ์ URL ทั่วไปที่มักจะมีในเว็บส่วนใหญ่:

```
/admin.html
/admin/
/admin/settings.html
/dashboard.html
/secret/
/backup/
/config/
```

**ผลลัพธ์:** เข้าถึง `admin.html` ได้ทันที โดยไม่ต้อง login

---

### กรณีที่ 3: ใช้ Directory Brute-Force Tools

ใช้เครื่องมือสแกนไดเรกทอรีเพื่อค้นหาไฟล์ที่ซ่อนอยู่:

#### Gobuster
```bash
gobuster dir -u http://localhost:8080/ -w /usr/share/wordlists/dirb/common.txt -x html
```

#### Dirb
```bash
dirb http://localhost:8080/ -X .html
```

#### ffuf
```bash
ffuf -u http://localhost:8080/FUZZ.html -w /usr/share/wordlists/dirb/common.txt
```

---

### กรณีที่ 4: ใช้ Burp Suite

1. เปิด Burp Suite → ตั้ง Proxy ที่เบราว์เซอร์
2. เปิดเว็บ `index.html` → Burp จะดักจับ HTML ทั้งหมดรวม hidden links
3. ไปที่ **Target** → **Site Map** → ดู link จาก source code ที่ Burp สแกนได้
4. ใช้ **Intruder** หรือ **Content Discovery** สแกนหาหน้าที่ซ่อน
5. ตรวจสอบ response code:
   - `200 OK` = หน้ามีอยู่จริงและเข้าถึงได้
   - `403 Forbidden` = มีอยู่แต่ถูกบล็อก
   - `404 Not Found` = ไม่มีหน้านี้

---

## 🔬 วิธีทดสอบ (Step-by-Step)

### ขั้นตอนที่ 1: เปิดหน้า Home
เปิด `index.html` ในเบราว์เซอร์ — จะเห็นเว็บไซต์ขนส่งที่ดูปกติ

### ขั้นตอนที่ 2: ดู Source Code
กด `Ctrl+U` หรือ `F12` → ค้นหา "admin" ใน source code

### ขั้นตอนที่ 3: พบ Link
จะเจอ:
- HTML comment ที่มี URL ของ admin panel
- Hidden `<div>` ที่มี `<a href="admin.html">`
- Comment ใน footer

### ขั้นตอนที่ 4: เข้าถึงหน้า Admin
คลิก link หรือพิมพ์ URL ตรงๆ → เข้าถึง Dashboard ได้ทันทีโดยไม่ต้อง login

### ขั้นตอนที่ 5: สำรวจต่อ
จาก `admin.html` → พบ link ไป `admin/settings.html` (API Keys, Database) และ `secret/reports.html` (รายงานการเงิน)

---

## 🔐 วิธีป้องกันที่ถูกต้อง (How to Fix)

ช่องโหว่ Forced Browsing **ไม่สามารถแก้ได้ด้วย frontend** เพียงอย่างเดียว  
ต้องใช้การป้องกันฝั่ง server:

### 1. ลบ Sensitive Information ออกจาก Source Code

```html
<!-- ❌ อย่าทำแบบนี้ -->
<!-- Admin: admin.html -->
<div style="display:none"><a href="admin.html">Admin</a></div>

<!-- ✅ ลบ link, comment, hidden elements ทั้งหมดก่อน deploy -->
```

### 2. Server-Side Authentication & Authorization

```python
# ตัวอย่าง Flask (Python)
@app.route('/admin')
@login_required          # ← ต้อง login ก่อน
@admin_only              # ← ต้องเป็น admin เท่านั้น
def admin_dashboard():
    return render_template('admin.html')
```

### 3. Role-Based Access Control (RBAC)

```javascript
// ตัวอย่าง Express.js (Node.js)
app.get('/admin', authenticate, authorize('admin'), (req, res) => {
  res.render('admin');
});
```

### 4. Deny by Default — Web Server Config

```nginx
# Nginx
location /admin/ {
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}

location /secret/ {
    deny all;
    return 403;
}
```

### 5. ใช้ Code Review & CI/CD Pipeline

- ตรวจสอบ source code ก่อน deploy ว่าไม่มี sensitive comments หรือ hidden links
- ใช้เครื่องมือ Static Analysis เช่น SonarQube, Semgrep
- เพิ่ม pre-commit hook ตรวจจับ pattern เช่น `admin`, `secret`, `password` ใน HTML

### 6. Security Headers & Monitoring

- ตั้ง `X-Frame-Options`, `Content-Security-Policy`
- Monitor access log สำหรับ request ที่ผิดปกติ (เช่น scan pattern)
- ใช้ WAF (Web Application Firewall)

---

## 🚀 วิธีใช้งาน Lab

### วิธีที่ 1: เปิดไฟล์ตรงๆ

ดับเบิลคลิก `index.html` ในเบราว์เซอร์ แล้วลองดู source code เพื่อหา link ลับ

### วิธีที่ 2: ใช้ Local Server (แนะนำ)

```bash
# Python
python -m http.server 8080

# Node.js (ต้องติดตั้ง http-server)
npx http-server -p 8080

# PHP
php -S localhost:8080
```

จากนั้นเปิด http://localhost:8080

---

## 📚 แหล่งเรียนรู้เพิ่มเติม

- [OWASP Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP Testing Guide — Forced Browsing](https://owasp.org/www-project-web-security-testing-guide/)
- [CWE-425: Direct Request (Forced Browsing)](https://cwe.mitre.org/data/definitions/425.html)
- [CWE-615: Inclusion of Sensitive Information in Source Code Comments](https://cwe.mitre.org/data/definitions/615.html)
- [PortSwigger — Access Control Vulnerabilities](https://portswigger.net/web-security/access-control)

---

## ⚖️ Disclaimer

เว็บไซต์นี้สร้างขึ้นเพื่อ **การศึกษาด้าน Cybersecurity เท่านั้น**  
ข้อมูลทั้งหมดเป็นข้อมูลจำลอง (dummy data)  
ห้ามนำเทคนิคเหล่านี้ไปใช้กับระบบที่ไม่ได้รับอนุญาต  
การเจาะระบบโดยไม่ได้รับอนุญาตเป็นความผิดทางกฎหมาย (พ.ร.บ. คอมพิวเตอร์ พ.ศ. 2560)
