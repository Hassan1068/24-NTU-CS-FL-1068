# ESP32 Wi-Fi Connection Using Static IP Address

**Course:** Embedded IoT Systems
**Assignment:** Homework No. 03
**Student:** M. Hassan Gulzar
**Registration No.:** 24-NTU-CS-FL-1068
**Section:** CS (B) - 5th
**Instructor:** Dr. Nasir Mahmood

---

## 1. Objective

This project modifies the ESP32 Wi-Fi connection program so that the board uses a manually configured Static IP address instead of obtaining one automatically through DHCP.

The learning objectives are to:

- Differentiate between DHCP and Static IP addressing.
- Configure an ESP32 with a manually assigned IP address.
- Use `WiFi.config()` and understand its network parameters.
- Connect the ESP32 to Wi-Fi and verify the configuration through the Serial Monitor.

## 2. Project Structure

```
24-NTU-CS-FL-1068/
├── src/
│   └── main.cpp        # ESP32 Static IP program
├── platformio.ini      # PlatformIO project configuration
├── diagram.json        # Wokwi circuit diagram (ESP32 board)
├── wokwi.toml          # Wokwi simulator configuration
└── README.md           # Project documentation
```

## 3. Hardware and Simulation Setup

- **Board:** ESP32 DevKit (simulated)
- **Framework:** Arduino
- **Development tools:** VS Code with the PlatformIO extension
- **Simulator:** Wokwi (VS Code extension or wokwi.com)
- **Peripherals:** None. The program only uses the ESP32 Wi-Fi module.

## 4. Wi-Fi Configuration

| Setting | Value |
|---|---|
| Wi-Fi SSID | `Wokwi-GUEST` |
| Password | None (open network) |
| Wi-Fi mode | Station (`WIFI_STA`) |

Wokwi provides the `Wokwi-GUEST` network automatically in the simulator, so no real router is needed.

## 5. Static IP Parameters

| Parameter | Value |
|---|---|
| Static IP address | `10.10.0.3` |
| Gateway | `10.10.0.1` |
| Subnet mask | `255.255.255.0` |
| Primary DNS | `8.8.8.8` |
| Secondary DNS | `8.8.4.4` (optional) |

These values use the subnet supported by the Wokwi simulated network. Home router settings such as `192.168.x.x` are not used because they may not work inside Wokwi.

## 6. How the Program Works

1. Include the Wi-Fi library (`#include <WiFi.h>`).
2. Define the SSID, password, static IP, gateway, subnet mask and DNS addresses.
3. Set the ESP32 to Station mode with `WiFi.mode(WIFI_STA)`.
4. Apply the static network settings with `WiFi.config()`. This is called before `WiFi.begin()`.
5. Start the connection with `WiFi.begin(ssid, password)`.
6. Check the connection with `WiFi.status()` against `WL_CONNECTED`.
7. Print the connection status, IP address, gateway, subnet mask and DNS addresses to the Serial Monitor.

## 7. How to Run the Project

### Option A: VS Code with PlatformIO and Wokwi

1. Install **VS Code**, then install the **PlatformIO IDE** and **Wokwi for VS Code** extensions.
2. Clone this repository:
   ```bash
   git clone https://github.com/Hassan1068/24-NTU-CS-FL-1068.git
   ```
3. Open the project folder in VS Code.
4. Build the project: click the PlatformIO **Build** button (checkmark icon) or run:
   ```bash
   pio run
   ```
5. Start the simulation: open `diagram.json` or `wokwi.toml` and click **Start Simulation** in the Wokwi panel.
6. Open the Serial Monitor (Wokwi terminal) to view the output.

### Option B: Wokwi Online

1. Go to [wokwi.com](https://wokwi.com) and create a new ESP32 project.
2. Copy the contents of `src/main.cpp` into the code editor.
3. Set the diagram to match `diagram.json`.
4. Click **Start the simulation**.

## 8. Expected Output

When the program runs successfully, the Serial Monitor shows:

```
Static IP Configuration Successful!
Connecting to WiFi...
..
WiFi Connected Successfully!

Network Configuration:
IP Address: 10.10.0.3
Gateway: 10.10.0.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4
```

## 9. Notes and Limitations

- The static IP values are tested only in the Wokwi simulator. To run on a physical ESP32, change the IP, gateway and subnet to match your own router's network, and avoid addresses already used by other devices.
- The Wokwi simulator does not fully reproduce a real router, so the behaviour of static IP on real hardware should be tested separately.
- Wi-Fi is open in Wokwi. A real network will require the correct SSID and password.

## 10. Viva Topics Covered

- What DHCP is and how it differs from Static IP addressing.
- Purpose of IP address, gateway, subnet mask and DNS.
- Why `WiFi.config()` must be called before `WiFi.begin()`.
- Why a Static IP can be useful for an IoT web server.
- Effects of an IP address conflict.

---

**Author:** M. Hassan Gulzar (24-NTU-CS-FL-1068)
**Institution:** National Textile University, Faisalabad
