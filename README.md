# 💰 บันทึกรายรับรายจ่าย

แอปบันทึกรายรับรายจ่ายส่วนตัว ใช้งานได้บนเว็บบราวเซอร์ทุกอุปกรณ์

**🔗 Demo:** `https://<your-username>.github.io/<repo-name>/`

## ฟีเจอร์

- บันทึกรายรับและรายจ่ายพร้อมหมวดหมู่
- สรุปยอดรายรับ รายจ่าย และยอดคงเหลือแบบ real-time
- กราฟเปรียบเทียบรายรับ-รายจ่ายแยกตามหมวดหมู่
- รองรับ Dark mode อัตโนมัติ
- บันทึกข้อมูลใน localStorage (ข้อมูลอยู่ที่เครื่องของคุณ)
- ใช้งานได้บนมือถือและเดสก์ท็อป

## วิธี Deploy บน GitHub Pages

1. **สร้าง Repository** บน GitHub (ตั้งชื่อได้ตามต้องการ)

2. **Push โค้ด** ขึ้น GitHub:
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```

3. **เปิดใช้งาน GitHub Pages:**
   - ไปที่ **Settings** → **Pages**
   - Source: เลือก **GitHub Actions**
   - บันทึก

4. **รอสักครู่** แล้วเข้าใช้งานที่:
   ```
   https://<username>.github.io/<repo>/
   ```

## โครงสร้างไฟล์

```
budget-tracker/
├── index.html              # แอปหลัก (ไฟล์เดียว)
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions สำหรับ deploy อัตโนมัติ
```
