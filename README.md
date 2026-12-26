# RFID-Based-Attendance-Access-Control-System
# 🚀 RFID-Based Attendance & Access Control System

---

## 📌 About the Project

The **RFID-Based Attendance & Access Control System** is an embedded systems project developed to automate employee identification and attendance recording using RFID technology.

The system uses an **EM18 RFID reader** to read unique employee card IDs. The LPC2129 ARM7 microcontroller receives the RFID data and retrieves the current date and time from an RTC module through I2C communication.

The collected information is transmitted to a Linux PC using UART communication. A Linux-based C application verifies the RFID ID against an employee database and automatically records employee **IN TIME and OUT TIME** in an attendance log file.

This project demonstrates the integration of embedded hardware, microcontroller programming, serial communication, Linux system programming, and file handling.

## 🎯 Project Objectives

- Automate employee attendance using RFID technology.
- Interface the EM18 RFID reader with the LPC2129 microcontroller.
- Retrieve real-time date and time using an RTC module.
- Establish UART communication between the microcontroller and Linux PC.
- Develop a Linux-based C application for employee verification.
- Maintain employee details and attendance records using file handling.
- Provide LED and buzzer indications for unrecognized RFID cards.

## 🛠️ Technologies Used

| Category                | Technology                                        |
| ----------------------- | ------------------------------------------------- |
| Microcontroller         | LPC2129 – ARM7                                    |
| RFID Reader             | EM18                                              |
| Programming Languages   | Embedded C, C                                     |
| Communication Protocols | UART, I2C                                         |
| Real-Time Clock         | RTC Module                                        |
| Operating System        | Linux (Ubuntu)                                    |
| IDE                     | Keil µVision 5                                    |
| Linux Concepts          | Serial Communication, File Handling, System Calls |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["RFID Card"] --> B["EM18 RFID Reader"]
    B --> C["LPC2129 ARM7"]
    D["RTC Module"] <-->|I2C| C
    C --> E["UART Communication"]
    E --> F["Linux PC"]
    F --> G["Linux C Application"]
    G --> H["Employee Database - data.txt"]
    H --> I["RFID Verification"]
    I --> J["Attendance Decision"]
    J --> K["Attendance Log - employ"]
    C --> L["LED & Buzzer Alert"]
```

## ⚙️ Hardware Components

| Component                  | Purpose                                              |
| -------------------------- | ---------------------------------------------------- |
| 🧠 LPC2129 ARM7            | Main microcontroller for processing RFID information |
| 📡 EM18 RFID Reader        | Reads unique RFID card IDs                           |
| 💳 RFID Cards              | Used for employee identification                     |
| ⏰ RTC Module               | Provides current date and time                       |
| 💡 LED                     | Visual indication for an unrecognized card           |
| 🔔 Buzzer                  | Audio indication for an unrecognized card            |
| 🔌 USB-to-Serial Interface | Connects the microcontroller to the Linux PC         |

## 🔄 Working Principle

### 1. RFID Card Identification

- Employee scans an RFID card.
- EM18 reads the unique RFID card ID.
- LPC2129 receives the RFID information through serial communication.

### 2. RTC Date and Time Retrieval

- LPC2129 communicates with the RTC module using I2C.
- Current date and time are retrieved.
- RFID ID and timestamp information are prepared for transmission.

### 3. UART Communication

- LPC2129 transmits the RFID information and date/time to the Linux PC.
- UART is configured at **9600 baud rate**.
- Linux receives the transmitted data through the serial interface.

### 4. Linux-Based RFID Verification

The Linux C application (`linux_main.c`) performs the following operations:

- Opens the serial device `/dev/ttyUSB0`.
- Configures serial communication using `termios`.
- Receives incoming data using the `read()` system call.
- Collects characters into a buffer.
- Identifies the complete message using the `#END` marker.
- Extracts RFID ID, date, and time using `sscanf()`.
- Performs basic format and range validation.

### 5. Automatic Attendance Recording

- Opens `data.txt` and searches for the received RFID ID.
- Retrieves the corresponding employee name.
- Checks previous attendance records in `employ`.
- Determines whether the new record should be IN TIME or OUT TIME.
- Appends the attendance information to the log file.

## 🐧 Linux Application – Implementation

The Linux-based C application is an important part of this project. It handles serial communication, received-data processing, employee verification, and attendance file management.

### Important Linux Functions Used

| Function      | Purpose                                  |
| ------------- | ---------------------------------------- |
| `open()`      | Opens `/dev/ttyUSB0`                     |
| `termios`     | Configures serial communication          |
| `tcgetattr()` | Reads serial port settings               |
| `tcsetattr()` | Applies serial port settings             |
| `read()`      | Receives UART data                       |
| `sscanf()`    | Extracts RFID ID, date, and time         |
| `fopen()`     | Opens employee and attendance files      |
| `fgets()`     | Reads file contents                      |
| `strcmp()`    | Compares RFID IDs                        |
| `strstr()`    | Searches attendance records              |
| `fprintf()`   | Writes attendance information            |
| `rewind()`    | Moves the file position to the beginning |

### 📁 Employee Database – `data.txt`

Stores registered RFID IDs and employee names.

**Illustrative format:**

```text
RFID_ID_001 Vector
RFID_ID_002 India
RFID_ID_003 Sai
```

The application reads the database and compares the received RFID ID with registered IDs.

### 📝 Attendance Log – `employ`

Stores employee name, attendance type, date, time, and RFID ID.

**Illustrative format:**

```text
name=Vector IN TIME 15/12/2026 09:30:00 ID RFID_ID_001
name=Vector OUT TIME 15/12/2026 17:30:00 ID RFID_ID_001
```

### 🔁 IN/OUT Attendance Logic

The application checks the number of previous attendance records for the scanned RFID ID.

| Previous Records | New Attendance |
| ---------------- | -------------- |
| 0                | 🟢 IN TIME     |
| 1                | 🔴 OUT TIME    |
| 2                | 🟢 IN TIME     |
| 3                | 🔴 OUT TIME    |

**Logic:**

- Even number of previous records → IN TIME
- Odd number of previous records → OUT TIME

## ✨ Key Features

- 📡 RFID-based employee identification.
- 🧠 LPC2129 ARM7 microcontroller interfacing.
- ⏰ RTC-based date and time retrieval.
- 🔄 UART serial communication.
- 🐧 Linux-based employee verification.
- 📂 File handling using C programming.
- 📝 Automatic attendance logging.
- 🔔 LED and buzzer indication for unrecognized cards.

## 🧪 Test Cases

| Test Scenario           | Expected Behaviour          |
| ----------------------- | --------------------------- |
| Registered RFID card    | Employee details identified |
| First scan              | IN TIME recorded            |
| Second scan             | OUT TIME recorded           |
| Unregistered RFID card  | RFID ID Not Found           |
| Invalid RFID data       | Data rejected               |
| Invalid date/time range | Data rejected               |

## 📂 Repository Structure

```text
RFID_Attendance_Access_Control/
│
├── Keil_Firmware/
│   ├── main.c
│   ├── uart.c
│   ├── i2c.c
│   └── rtc.c
│
├── Linux_Application/
│   └── linux_main.c
│
├── Documentation/
│   └── RFID_Project.pdf
│
├── README.md
└── .gitignore
```

*Update the folder and file names according to your actual repository.*

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- ARM7 LPC2129 microcontroller programming.
- Embedded C programming and UART interrupt handling.
- I2C communication with an RTC module.
- RFID reader interfacing.
- Linux serial communication using `termios`.
- Linux system calls and file handling in C.
- Data parsing and validation.
- Integration of embedded hardware with Linux applications.

## 🚀 Future Enhancements

- Calculate total employee working hours.
- Generate daily and monthly attendance reports.
- Add an LCD display for attendance status.
- Implement duplicate card scan handling.
- Develop a graphical user interface.
- Integrate a centralized attendance database.

---

## 👩‍💻 Developed By

**Ramya Natakarani**

Embedded Systems Trainee | ECE Graduate

**Project:** RFID-Based Attendance & Access Control System

**Controller:** LPC2129 ARM7

**Programming Languages:** Embedded C and C

**Tools:** Keil µVision 5, Linux Ubuntu

---

**⭐ Thank you for visiting my project!**

*Building practical solutions through Embedded Systems and C Programming.*

