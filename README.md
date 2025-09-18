# Visual Aid Module – ESP32-CAM Project 👁️‍🗨️

A **Visual Aid module** using the **ESP32-CAM** designed to assist visually impaired users. The system streams video to a **YOLO-based object detection framework** for real-time hazard alerts and audio guidance. Firmware can be updated **over-the-air (OTA)**, making it easy to deploy improvements without physically accessing the device. Full project details available [here](https://sites.google.com/ucsd.edu/ece196-spring-2025/home).

## Features ✨
- Real-time object detection via YOLO framework
- Audio feedback for hazards and navigation
- ESP32-CAM video streaming
- OTA firmware updates for seamless improvements
- Compact and portable hardware design
- Integrates with team software and mechanical assembly components

## Basic Functionality ⚙️
1. ESP32-CAM captures live video of the environment.
2. Video is streamed to a YOLO object detection server.
3. Detected objects are translated into audio alerts for the user.
4. Firmware updates can be applied OTA for rapid iteration.
5. Team software handles processing and mechanical integration for complete system deployment.

## Firmware Snippets 💻

### Capture and Stream Video
```c
#include "esp_camera.h"
#include "WiFi.h"

void startCameraServer() {
    camera_config_t config;
    // ... camera pin configs here
    esp_camera_init(&config);
    startCameraServer();
}

void loop() {
    ArduinoOTA.handle(); // OTA updates
}
```

## Credits 🙌
- **Hardware & Firmware**: Genaro Salazar Ruiz  
- **YOLO AI Framework Code**: Purab Balani  
- **Assembly & Documentation**: Jasmine Le  

## Reference 🌐
- Full project details: [SafeStep Project](https://sites.google.com/ucsd.edu/ece196-spring-2025/home)

---

## License 📜
This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
