# Install ROS 2 Foxy (Ubuntu 20.04)

เอกสารนี้สรุปวิธีการติดตั้ง **ROS 2 Foxy Fitzroy** บน Ubuntu 20.04 LTS

---

## 1) เตรียมระบบ
อัปเดตแพ็กเกจ:
```bash
sudo apt update && sudo apt -y upgrade
```

ติดตั้งเครื่องมือพื้นฐาน:
```bash
sudo apt -y install curl gnupg2 lsb-release software-properties-common build-essential
```

---

## 2) ตั้งค่า Locale
```bash
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

---

## 3) เพิ่ม ROS 2 apt repository
```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros2/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros2-latest.list'
```

---

## 4) ติดตั้ง ROS 2 Foxy
```bash
sudo apt update
sudo apt -y install ros-foxy-desktop
```

> ถ้าต้องการติดตั้งแบบเบาที่สุด:  
> `sudo apt -y install ros-foxy-ros-base`

---

## 5) ตั้งค่า Environment
เพิ่มใน `~/.bashrc`:
```bash
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 6) ทดสอบการติดตั้ง
รันตัวอย่าง turtlesim:
```bash
ros2 run turtlesim turtlesim_node
```

เปิดอีกเทอร์มินัล:
```bash
ros2 run turtlesim turtle_teleop_key
```

ใช้ปุ่มลูกศรควบคุมเต่าได้ → แสดงว่า ROS 2 Foxy ใช้งานได้แล้ว ✅

---

## 7) ติดตั้งเครื่องมือ build workspace
```bash
sudo apt -y install python3-colcon-common-extensions
```

สร้าง workspace ทดสอบ:
```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
```

---

## แหล่งอ้างอิง
- [ROS 2 Documentation: Foxy](https://docs.ros.org/en/foxy/Installation.html)
