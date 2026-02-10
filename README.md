# 🔓 OWASP Broken Access Control — Forced Browsing Lab

> **⚠️ สำหรับการศึกษาเท่านั้น (Educational Purpose Only)**  
> เว็บไซต์นี้จงใจสร้างช่องโหว่ Forced Browsing เพื่อให้ผู้เรียนเข้าใจว่า  
> **"การซ่อน Link ≠ การป้องกัน (Hiding links ≠ Access Control)"**

---

## 📖 ช่องโหว่นี้คืออะไร?

**Forced Browsing** (หรือ Direct Request / Predictable Resource Location) คือช่องโหว่ที่ผู้โจมตีสามารถเข้าถึงหน้าเว็บหรือ resource ที่ไม่ได้แสดง link ไว้ โดยการ **เดา URL** หรือ **ค้นหาเส้นทางไฟล์** โดยตรง

จัดอยู่ใน **OWASP Top 10 — A01:2021 Broken Access Control**

### ตัวอย่างในชีวิตจริง

- เว็บไซต์ ซ่อน link ไปหน้า `/admin` แต่ไม่ได้ตรวจสอบ authentication
- ไฟล์ backup เช่น `/backup/db_dump.sql` วางบน server โดยไม่ได้ป้องกัน
- API endpoint เช่น `/api/users/all` ไม่มี authorization check

### ทำไมจึงอันตราย?

การเปิดใช้งานเว็บแอพโดยอาศัยแค่ "ไม่มีลิงก์ชี้ไป" เป็นเหมือน **ล็อคประตูแต่วางกุญแจไว้ใต้เสื่อ** — ใครก็ตามที่รู้ว่าต้องยกเสื่อดูก็เข้าได้

---

## 🗂️ โครงสร้างไฟล์

```
OWASP_Broken_Acess_Control/
│
├── index.html              ← 🟢 หน้า Home (Public)
├── about.html              ← 🟢 หน้า About (Public)
├── contact.html            ← 🟢 หน้า Contact (Public)
│
├── admin.html              ← 🔴 Admin Dashboard (ซ่อน — ไม่มี link ชี้มา)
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
| Home | `index.html` | หน้าหลักของเว็บ |
| About | `about.html` | ข้อมูลบริษัท |
| Contact | `contact.html` | ฟอร์มติดต่อ |

### 🔴 หน้าซ่อน (ไม่มี link ชี้มาจากหน้า public)

| หน้า | URL | ข้อมูลที่รั่วไหล |
|------|-----|------------------|
| Admin Dashboard | `admin.html` | รายชื่อ user, email, role, ข้อมูลระบบ |
| System Settings | `admin/settings.html` | Database credentials, API keys, security config |
| Confidential Reports | `secret/reports.html` | ข้อมูลการเงิน, สัญญาลูกค้า, audit log |

---

## 🎯 วิธีทดสอบช่องโหว่ (Penetration Testing Steps)

### วิธีที่ 1: เดา URL (URL Guessing)

ลองพิมพ์ URL ทั่วไปที่มักจะมีในเว็บส่วนใหญ่:

```
/admin.html
/admin/
/admin/settings.html
/dashboard.html
/secret/
/backup/
/config/
/api/
```

**ผลลัพธ์:** เข้าถึง `admin.html` ได้ทันที โดยไม่ต้อง login

---

### วิธีที่ 2: ดู Source Code ของหน้าเว็บ

1. เปิดหน้า `index.html` ในเบราว์เซอร์
2. กด `Ctrl + U` หรือ `F12` → tab **Sources** / **Elements**
3. ค้นหา comment, ลิงก์ซ่อน, หรือ JavaScript ที่อ้างอิงไฟล์อื่น
4. ในกรณีนี้ source code ของหน้า public ไม่มี link ตรงไป admin  
   แต่ถ้าเข้าถึง `admin.html` ได้แล้ว จะเห็น link ไปหน้า `admin/settings.html` และ `secret/reports.html`

---

### วิธีที่ 3: ใช้ Directory Brute-Force Tools

ใช้เครื่องมือสแกนไดเรกทอรีเพื่อค้นหาไฟล์ที่ซ่อนอยู่:

#### Gobuster
```bash
gobuster dir -u http://localhost:8080/ -w /usr/share/wordlists/dirb/common.txt -x html
```

#### Dirb
```bash
dirb http://localhost:8080/ -X .html
```

#### Dirsearch
```bash
python3 dirsearch.py -u http://localhost:8080/ -e html
```

#### ffuf
```bash
ffuf -u http://localhost:8080/FUZZ.html -w /usr/share/wordlists/dirb/common.txt
```

---

### วิธีที่ 4: ใช้ Burp Suite

1. เปิด Burp Suite → ตั้ง Proxy ที่เบราว์เซอร์
2. เปิดเว็บ `index.html` แล้วท่องไปตามหน้าที่มี link
3. ไปที่ **Target** → **Site Map** เพื่อดู structure
4. ใช้ **Intruder** หรือ **Content Discovery** สแกนหาหน้าที่ซ่อน
5. ตรวจสอบ response code:
   - `200 OK` = หน้ามีอยู่จริงและเข้าถึงได้
   - `403 Forbidden` = มีอยู่แต่ถูกบล็อก
   - `404 Not Found` = ไม่มีหน้านี้

---

## 🔐 วิธีป้องกันที่ถูกต้อง (How to Fix)

ช่องโหว่ Forced Browsing **ไม่สามารถแก้ได้ด้วย frontend** เพียงอย่างเดียว  
ต้องใช้การป้องกันฝั่ง server:

### 1. Server-Side Authentication & Authorization

```python
# ตัวอย่าง Flask (Python)
@app.route('/admin')
@login_required          # ← ต้อง login ก่อน
@admin_only              # ← ต้องเป็น admin เท่านั้น
def admin_dashboard():
    return render_template('admin.html')
```

### 2. Role-Based Access Control (RBAC)

```javascript
// ตัวอย่าง Express.js (Node.js)
app.get('/admin', authenticate, authorize('admin'), (req, res) => {
  res.render('admin');
});
```

### 3. Deny by Default

ตั้งค่า web server ให้ **ปฏิเสธทุกอย่างเป็นค่าเริ่มต้น** แล้ว allow เฉพาะที่ต้องการ:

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

### 4. ไม่วางไฟล์ sensitive ใน web root

- อย่าวาง backup, config, หรือ log ไว้ใน public directory
- ใช้ `.htaccess` หรือ web server config บล็อกการเข้าถึง

### 5. Security Headers & Monitoring

- ตั้ง `X-Frame-Options`, `Content-Security-Policy`
- Monitor access log สำหรับ request ที่ผิดปกติ (เช่น scan pattern)
- ใช้ WAF (Web Application Firewall)

---

## 🚀 วิธีใช้งาน Lab

### วิธีที่ 1: เปิดไฟล์ตรงๆ

ดับเบิลคลิก `index.html` ในเบราว์เซอร์ แล้วลองเดา URL ไปหน้าซ่อน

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
- [PortSwigger — Access Control Vulnerabilities](https://portswigger.net/web-security/access-control)

---

## ⚖️ Disclaimer

เว็บไซต์นี้สร้างขึ้นเพื่อ **การศึกษาด้าน Cybersecurity เท่านั้น**  
ข้อมูลทั้งหมดเป็นข้อมูลจำลอง (dummy data)  
ห้ามนำเทคนิคเหล่านี้ไปใช้กับระบบที่ไม่ได้รับอนุญาต  
การเจาะระบบโดยไม่ได้รับอนุญาตเป็นความผิดทางกฎหมาย (พ.ร.บ. คอมพิวเตอร์ พ.ศ. 2560)
