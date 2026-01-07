# IoT Attendance System using RFID

An automated attendance tracking system that uses RFID technology and NodeMCU (ESP8266) to record attendance data directly to Google Sheets. The system reads employee/student information from RFID cards and logs their attendance with timestamps in real-time.

![Hardware Setup](WhatsApp%20Image%202025-02-18%20at%2009.44.47_c3d02dd2.jpg)

## Features

- **RFID Card Reading**: Utilizes MFRC522 RFID reader module for contactless card detection
- **Data Writing**: Write employee/student names to RFID cards (MIFARE Classic)
- **Real-time Data Logging**: Automatic attendance logging to Google Sheets with date and time
- **WiFi Connectivity**: Uses ESP8266 (NodeMCU) for wireless internet connectivity
- **Audio Feedback**: Buzzer provides confirmation beeps when cards are scanned
- **Secure Communication**: HTTPS connection to Google Sheets API

## Hardware Requirements

### Components
- NodeMCU ESP8266 development board
- MFRC522 RFID Reader Module
- RFID Cards/Tags (MIFARE Classic)
- Buzzer (Active/Passive)
- Jumper Wires
- Power Supply (5V)

### Pin Configuration

![RFID-RC522 Pin Layout](libraries/MFRC522/doc/fritzing/RFID-RC522%20-%20Pin%20Layout.png)

| MFRC522 Pin | NodeMCU Pin |
|-------------|-------------|
| SDA (SS)    | D4 (GPIO2)  |
| SCK         | D5 (GPIO14) |
| MOSI        | D7 (GPIO13) |
| MISO        | D6 (GPIO12) |
| RST         | D3 (GPIO0)  |
| GND         | GND         |
| 3.3V        | 3.3V        |

| Component   | NodeMCU Pin |
|-------------|-------------|
| Buzzer      | D2 (GPIO4)  |

## Software Requirements

- Arduino IDE (version 1.6.10 or higher)
- ESP8266 Board Support Package
- MFRC522 Library (included in `libraries/` folder)

### Required Arduino Libraries
- SPI.h
- MFRC522.h
- ESP8266WiFi.h
- ESP8266WiFiMulti.h
- ESP8266HTTPClient.h
- WiFiClient.h
- WiFiClientSecureBearSSL.h

## Installation & Setup

### 1. Arduino IDE Setup

1. Install Arduino IDE from [arduino.cc](https://www.arduino.cc/en/software)
2. Add ESP8266 board support:
   - Go to **File > Preferences**
   - Add this URL to "Additional Board Manager URLs": 
     ```
     http://arduino.esp8266.com/stable/package_esp8266com_index.json
     ```
   - Go to **Tools > Board > Boards Manager**
   - Search for "ESP8266" and install the package

### 2. Library Installation

Copy the `MFRC522` library from the `libraries/` folder to your Arduino libraries directory:
- **Windows**: `Documents\Arduino\libraries\`
- **Mac**: `~/Documents/Arduino/libraries/`
- **Linux**: `~/Arduino/libraries/`

Or install via Arduino IDE:
- Go to **Sketch > Include Library > Add .ZIP Library**
- Select the MFRC522 library folder

### 3. Google Sheets Setup

1. Create a new Google Sheet with the following column headers:
   - Column A: Date
   - Column B: Time
   - Column C: Employee Name

2. Open Google Apps Script Editor:
   - Click **Extensions > Apps Script**
   - Delete any existing code
   - Copy and paste the code from `google_sheet_code.txt`
   - Update the `sheet_id` variable with your spreadsheet ID (found in the sheet URL)
   - Deploy as Web App:
     - Click **Deploy > New deployment**
     - Select type: **Web app**
     - Execute as: **Me**
     - Who has access: **Anyone**
     - Click **Deploy** and authorize the app
     - Copy the Web App URL

3. Update the Arduino code:
   - Open `send_data_to_google_sheet/send_data_to_google_sheet.ino`
   - Replace the URL in `data1` variable with your Web App URL
   - Update SSL fingerprint if needed (can be set to use `client->setInsecure()` for testing)

### 4. WiFi Configuration

In both Arduino sketches, update the WiFi credentials:
```cpp
WiFiMulti.addAP("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD");
```

## Usage

### Step 1: Writing Data to RFID Cards

1. Upload `write_rfid_nodemcu/write_rfid_nodemcu.ino` to NodeMCU
2. Open Serial Monitor (baud rate: 115200)
3. Modify the `blockData` array with the desired name:
   ```cpp
   byte blockData [16] = {"John_Doe"};
   ```
4. Place RFID card near the reader
5. The card UID will be displayed, and data will be written to the card
6. Verify the written data in Serial Monitor

### Step 2: Reading Cards and Logging Attendance

1. Upload `send_data_to_google_sheet/send_data_to_google_sheet.ino` to NodeMCU
2. Open Serial Monitor (baud rate: 9600)
3. Wait for WiFi connection to establish
4. Place an RFID card near the reader
5. The buzzer will beep twice confirming card detection
6. Data will be read from the card and sent to Google Sheets
7. Check your Google Sheet for the new attendance entry

## Project Structure

```
├── google_sheet_code.txt           # Google Apps Script code for Sheets integration
├── iot_attendance_connections.fzz  # Fritzing circuit diagram
├── libraries/
│   └── MFRC522/                    # RFID library with examples
│       ├── src/                    # Library source files
│       ├── examples/               # Example sketches
│       └── doc/                    # Documentation
├── send_data_to_google_sheet/      # Main attendance logging sketch
│   └── send_data_to_google_sheet.ino
└── write_rfid_nodemcu/             # RFID card writing sketch
    └── write_rfid_nodemcu.ino
```

## How It Works

### Architecture Overview

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐      ┌──────────────┐
│  RFID Card  │─────▶│ MFRC522      │─────▶│  NodeMCU    │─────▶│    Google    │
│             │      │ RFID Reader  │      │  ESP8266    │ WiFi │    Sheets    │
└─────────────┘      └──────────────┘      └─────────────┘      └──────────────┘
                            │                     │
                            │                     ▼
                            │              ┌─────────────┐
                            │              │   Buzzer    │
                            │              │  (Feedback) │
                            │              └─────────────┘
                            ▼
                     Data Block #2
                   (Employee Name)
```

### Writing Mode (`write_rfid_nodemcu.ino`)
1. Initializes MFRC522 RFID reader
2. Waits for card detection
3. Authenticates with default MIFARE key (0xFF × 6)
4. Writes employee/student name to block 2 of the card
5. Reads back and verifies the written data

### Reading Mode (`send_data_to_google_sheet.ino`)
1. Connects to WiFi network
2. Initializes MFRC522 RFID reader
3. Continuously scans for RFID cards
4. On card detection:
   - Reads data from block 2
   - Provides audio feedback via buzzer
   - Constructs HTTPS request with card data
   - Sends GET request to Google Apps Script
   - Logs timestamp and name to Google Sheets

## Security Notes

- The SSL fingerprint in the code needs to be updated periodically as certificates expire
- For production use, implement proper authentication mechanisms
- Consider using `setInsecure()` only for testing; use proper SSL validation in production
- Default MIFARE keys are used (0xFFFFFFFFFFFF); consider changing for enhanced security

## Troubleshooting

### Common Issues

**Card not detected:**
- Check wiring connections
- Verify power supply is stable (3.3V for MFRC522)
- Ensure card is compatible (MIFARE Classic 1K/4K)

**WiFi connection fails:**
- Verify SSID and password are correct
- Check WiFi signal strength
- Ensure ESP8266 is properly powered

**Google Sheets not updating:**
- Verify Web App URL is correct
- Check that Apps Script is deployed and authorized
- Update SSL fingerprint or use `setInsecure()` for testing
- Check Serial Monitor for error messages

**Authentication failures:**
- Cards may be using non-default keys
- Try different key values or sectors
- Some cards may be read-only in certain sectors

## Circuit Diagram

The complete circuit connection diagram is available in the Fritzing file: `iot_attendance_connections.fzz`

![Circuit Diagram](iot_attendance_connections.png)

*Complete wiring diagram showing connections between NodeMCU ESP8266, MFRC522 RFID Reader, and Buzzer*

Open the `.fzz` file using [Fritzing](https://fritzing.org/) software to view and edit the detailed hardware connections.

## Future Enhancements

- Add LCD display for real-time feedback
- Implement local data storage (SD card) for offline operation
- Add admin panel for managing users
- Support for multiple reader nodes
- Mobile app integration
- Biometric authentication as secondary verification

## Credits

- MFRC522 Library by [Miguel Balboa](https://github.com/miguelbalboa/rfid)
- ESP8266 Community
- Arduino Community

## License

This project uses the MFRC522 library which is released into the public domain (UNLICENSE).

## Support

For issues, questions, or contributions, please refer to the project repository.

---

**Note**: This is an educational/prototype project. For production deployment, implement proper security measures, error handling, and data validation.
