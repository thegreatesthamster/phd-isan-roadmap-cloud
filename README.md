# แผนเตรียมตัวพิชิตทุน ป.เอก ต่างประเทศ & เส้นทางอาจารย์ ม.ภาคอีสาน (Cloud Sync)

ระบบติดตามการเตรียมตัวเรียนต่อปริญญาเอกต่างประเทศ (AI / Smart Logistics / IE) พร้อมระบบซิงก์และสำรองข้อมูล 3 รูปแบบ:

1. **GitHub API (`data.json`)**: กรอก GitHub Username, ชื่อ Repo, และ Personal Access Token (Fine-grained PAT ที่มีสิทธิ์ Contents: Read & Write) ในแท็บ **5. ซิงก์ Cloud & สำรองข้อมูล** (Token จะถูกเก็บเฉพาะใน LocalStorage ของเบราว์เซอร์ ไม่ฝังในโค้ดสาธารณะ)
2. **Cloud Database (Supabase / Firebase Firestore)**: เชื่อมต่อฐานข้อมูล Cloud ฟรีผ่าน REST API เพื่อซิงก์ข้อมูลระหว่างคอมพิวเตอร์และมือถือ
3. **Export / Import `.json`**: ดาวน์โหลดไฟล์สำรองข้อมูลเก็บไว้ใน Google Drive, iCloud หรืออัปโหลดเข้า GitHub ด้วยตนเอง

## การเปิดใช้งานผ่าน GitHub Pages
1. ไปที่ **Settings > Pages** ของ Repository นี้
2. เลือก Source เป็น **Deploy from a branch** และเลือก Branch `main` / โฟลเดอร์ `/ (root)`
3. เปิดลิงก์ GitHub Pages ที่ระบบสร้างให้เพื่อใช้งานและซิงก์ข้อมูลได้จากทุกอุปกรณ์
