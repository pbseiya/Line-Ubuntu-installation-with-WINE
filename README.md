# วิธีติดตั้ง LINE PC บน Ubuntu (ผ่าน Wine)

สรุปขั้นตอนการติดตั้ง LINE PC ให้ใช้งานได้สมบูรณ์ (แก้ปัญหาจอดำ, เด้งออก, Login ไม่ได้) โดยการใช้ Wine แบบ 32-bit

## 1. เตรียมระบบ (System Limits)
ติดตั้ง Wine และตรวจสอบว่าเป็นเวอร์ชันล่าสุด (แนะนำ WineHQ Stable 9.0+)

```bash
# เพิ่ม Architecture 32-bit (ถ้ายังไม่ได้ทำ)
sudo dpkg --add-architecture i386 

# เพิ่ม Repository และติดตั้ง Wine (ถ้ายังไม่ได้ทำ)
# (ข้ามขั้นตอนนี้ถ้ามี Wine อยู่แล้ว)
sudo apt install --install-recommends winehq-stable
```

## 2. ติดตั้งไดรเวอร์กราฟิก 32-bit
จำเป็นมากสำหรับแก้ปัญหาจอดำหรือเปิดไม่ติด

```bash
sudo apt install libgl1:i386 libgl1-mesa-dri:i386 libegl1:i386 libvulkan1:i386 mesa-vulkan-drivers:i386 libglx-mesa0:i386
```

## 3. สร้าง Environment ใหม่ (32-bit Prefix)
เราจะแยกการติดตั้ง LINE ไว้ในโฟลเดอร์เฉพาะ (`~/.wine32`) เพื่อความเสถียรและรองรับ Media Foundation ได้ดีที่สุด

```bash
# ติดตั้ง Winetricks (ตัวช่วยลงโปรแกรมเสริม)
sudo apt install winetricks

# สร้าง Prefix 32-bit และลงโปรแกรมเสริมที่จำเป็น
WINEPREFIX=~/.wine32 WINEARCH=win32 winetricks -q mf vcrun2008 vcrun2012 corefonts d3dx9 d3dx10 d3dx11
```
*หมายเหตุ: คำสั่งนี้อาจใช้เวลาดาวน์โหลดนาน (โดยเฉพาะ `mf` หรือ Media Foundation)*

## 4. ติดตั้ง LINE
ดาวน์โหลดไฟล์ติดตั้ง `LineInst.exe` จากเว็บไซต์: [https://line-pc.com/download-line-pc-for-windows](https://line-pc.com/download-line-pc-for-windows)

แล้วรันคำสั่ง:

```bash
WINEPREFIX=~/.wine32 WINEARCH=win32 wine ~/Downloads/LineInst.exe
```

## 5. การเปิดใช้งานครั้งต่อไป
สร้าง Shortcut หรือรันผ่าน Terminal ด้วยคำสั่ง:

```bash
WINEPREFIX=~/.wine32 WINEARCH=win32 wine "~/.wine32/drive_c/users/$USER/AppData/Local/LINE/bin/LineLauncher.exe"
```

## 6. การแก้ปัญหาเพิ่มเติม (Troubleshooting)

### กรณีรูป/วิดีโอไม่แสดง (Downloading viewer plug in ค้าง)
**คำเตือน:** ปัญหานี้เป็นข้อจำกัดของ Wine กับ LINE เวอร์ชันใหม่ วิธีด้านล่างนี้ **อาจจะช่วยได้ในบางเครื่องเท่านั้น** หากทำแล้วยังไม่ได้ผล ขอแนะนำให้กดคุยไลน์ผ่านมือถือ หรือกดปุ่ม **Save As** เพื่อเซฟไฟล์ลงเครื่องแล้วเปิดดูแทนครับ

หากต้องการลองแก้ปัญหา ให้ลองทำตามขั้นตอนต่อไปนี้ (ไม่รับรองผลลัพธ์):

1. **ติดตั้งตัวจัดการรูปภาพ (Windowscodecs & GDI+):**
```bash
# ติดตั้ง Windowscodecs และ GDI+ ผ่าน Winetricks
WINEPREFIX=~/.wine32 WINEARCH=win32 winetricks -q windowscodecs gdiplus

# ปรับปรุง DLL Override
WINEPREFIX=~/.wine32 WINEARCH=win32 wine reg add "HKCU\Software\Wine\DllOverrides" /v windowscodecs /t REG_SZ /d "native,builtin" /f
WINEPREFIX=~/.wine32 WINEARCH=win32 wine reg add "HKCU\Software\Wine\DllOverrides" /v windowscodecsext /t REG_SZ /d "native,builtin" /f
```
*คำเตือน: หากติดตั้งแล้วเจอแจ้งเตือน "Line no longer supports Windows 7/8" ให้รันคำสั่งนี้เพื่อปรับกลับเป็น Windows 10:* `WINEPREFIX=~/.wine32 WINEARCH=win32 winecfg /v win10`

2. **ติดตั้งตัวถอดรหัสวิดีโอ (GStreamer 32-bit):**
```bash
sudo apt install gstreamer1.0-plugins-good:i386 gstreamer1.0-plugins-bad:i386 gstreamer1.0-plugins-ugly:i386 gstreamer1.0-libav:i386
```

## 7. ปัญหาที่อาจพบ (Known Issues)
- **Video Call/Voice Call:** อาจยังใช้งานไม่ได้สมบูรณ์ในบางเครื่อง
- **Media Viewer:** ในบางกรณีอาจยังเปิดดูรูปไม่ได้ (แนะนำให้ใช้ปุ่ม Save As เพื่อบันทึกลงเครื่องแล้วเปิดดูแทน)
