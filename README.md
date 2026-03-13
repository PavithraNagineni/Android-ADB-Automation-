# ⚡ ADB Android Automation Framework

A Python-based Android automation framework using ADB (Android Debug Bridge) that runs 18 automated test cases on a real Android device and generates a detailed HTML report.

---

## 📱 Tested On
- **Device:** Samsung Galaxy M34 5G (SM-M346B)
- **Android:** 16
- **ADB Version:** 1.0.41

---

## 📁 Project Structure
```
adb_automation/
│
├── adb_automation.py       # Main automation script
├── reports/
│   ├── adb_report.html     # Auto-generated HTML report
│   └── screenshot.png      # Screenshot captured from device
├── logs/
└── README.md
```

---

## 🚀 Setup & Run

### 1. Connect Android Device
- Enable USB Debugging on phone
- Connect via USB cable
- Run: `adb devices` → should show your device

### 2. Run Automation
```bash
python adb_automation.py
```

### 3. View HTML Report
Open `reports/adb_report.html` in your browser

---

## 🧪 Test Cases (18 Total)

| TC | Test | Description |
|----|------|-------------|
| TC01 | Device Connected | Verifies ADB device connection |
| TC02 | Android Version | Checks Android OS version |
| TC03 | Device Model | Retrieves device model info |
| TC04 | Battery Level | Reads current battery % |
| TC05 | Battery Status | Checks charging status |
| TC06 | Screen Resolution | Gets display resolution |
| TC07 | Screen Density | Gets display DPI density |
| TC08 | Available Memory | Reads available RAM |
| TC09 | Total Memory | Reads total RAM |
| TC10 | CPU Info | Retrieves CPU hardware info |
| TC11 | Storage Info | Checks internal storage |
| TC12 | WiFi Status | Checks WiFi connection state |
| TC13 | Installed Packages | Counts installed apps |
| TC14 | Screenshot Capture | Takes & saves a screenshot |
| TC15 | Airplane Mode | Checks airplane mode state |
| TC16 | Brightness Level | Reads screen brightness |
| TC17 | Timezone | Gets device timezone |
| TC18 | Device Uptime | Reads device uptime |

---

## 🛠 Tech Stack
- Python 3.x
- ADB (Android Debug Bridge)
- subprocess module
- HTML Report Generation

---

##Output
<img width="1877" height="885" alt="Output1" src="https://github.com/user-attachments/assets/d3d400bb-abf3-4bac-96b7-725e28775acd" />

<img width="1871" height="661" alt="Screenshot 2026-03-13 123938" src="https://github.com/user-attachments/assets/b761f7e0-2dae-48d6-be3e-7a7dcea40812" />

---

## 👤 Author
[Pavithra Nagineni] | [https://github.com/PavithraNagineni]
"# Android-ADB-Automation-" 
