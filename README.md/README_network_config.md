# การตั้งค่า Network สำหรับ ROS2 (WSL2 และ Jetson Nano/Ubuntu 20.04)

## 1) Config network ใน WSL2 บน Windows

### สร้างไฟล์ `.wslconfig`
1. เปิด Notepad (Win + R → พิมพ์ `notepad` → Enter)
2. ก๊อบโค้ดนี้ไปวาง:
   ```ini
   [wsl2]
   networkingMode=mirrored
   ipv6=true
   dnsTunneling=true
   autoProxy=true
   firewall=true
   ```
3. กด File → Save As…
   - เลือกโฟลเดอร์: `C:\Users\<USERNAME>\`
   - File name: `.wslconfig`
   - Save as type: `All Files (*.*)`
   - Encoding: `UTF-8`
   - กด Save ✅

### รีสตาร์ท WSL2
- เปิด PowerShell หรือ CMD (Run as Admin)
- รันคำสั่ง:
  ```powershell
  wsl --shutdown
  ```
- เปิด WSL2 ใหม่ (เช่นเปิด Ubuntu จาก Start Menu)

### ตรวจสอบว่า WSL2 ใช้ Mirrored Networking
```bash
ip -br addr
```
ถ้า mirrored ทำงาน → จะเห็น IP 192.168.0.xxx หรือ IP ในวงเดียวกับหุ่นยนต์

ตัวอย่าง:
```
nestle@Nestle:~$ ip -br addr 
lo     UNKNOWN  127.0.0.1/8 10.255.255.254/32 ::1/128 
eth0   DOWN     172.18.24.242/20 fe80::215:5dff:febf:d8d1/64
wlan0  UP       192.168.0.110
```

---

## 2) Config network ใน Jetson Nano / Ubuntu 20.04

ใช้ Cyclone DDS เพื่อสร้างไฟล์ config network

### สร้างไฟล์ config
```bash
mkdir -p ~/.ros

cat > ~/.ros/cyclonedds.xml <<'XML'
<CycloneDDS>
  <Domain id="any">
    <General>
      <!-- ใช้เฉพาะการ์ดเน็ต/ที่อยู่ IP นี้ -->
      <NetworkInterfaceAddress>192.168.0.xxx</NetworkInterfaceAddress>
    </General>
  </Domain>
</CycloneDDS>
XML
```
กด `Ctrl+X` → พิมพ์ `y` → Enter

### ตั้งค่า environment บน `~/.bashrc`
```bash
nano ~/.bashrc
```
เลื่อนลงมาบรรทัดล่างสุด ใส่:
```bash
source /opt/ros/foxy/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file://$HOME/.ros/cyclonedds.xml
export ROS_DOMAIN_ID=25
```
กด `Ctrl+X` → พิมพ์ `y` → Enter

### ตรวจสอบ IP
```bash
ip -br addr
```
ตัวอย่าง:
```
lo     UNKNOWN  127.0.0.1/8 10.255.255.254/32 ::1/128 
eth0   DOWN     172.18.24.242/20 fe80::215:5dff:febf:d8d1/64
wlan0  UP       192.168.0.xxx
```
