<h1 align="center">Hi, I'm Muhammad Hassan 👋</h1>

<h3 align="center">
  Embedded Systems & AIoT Firmware Engineer
</h3>

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/binary-rain-header.svg" width="100%" height="150" alt="Binary Rain Header"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=2800&pause=1000&color=0EA5A5&center=true&vCenter=true&width=760&lines=Embedded+Systems+%26+AIoT+Firmware+Engineer;Board+bring-up+%C2%B7+Driver+development+%C2%B7+RTOS+%C2%B7+Secure+OTA;HAL%2FLL+drivers+%C2%B7+DMA+%C2%B7+ISR+design+%C2%B7+Power+optimization;BLE+%C2%B7+Wi-Fi+%C2%B7+MQTT+%C2%B7+Modbus+%C2%B7+CAN+%C2%B7+RS-485;TensorFlow+%C2%B7+PyTorch+%C2%B7+Edge+AI+%C2%B7+Model+Deployment;Siemens+%26+Mitsubishi+PLCs+%C2%B7+SCADA+Integration;Azure+DevOps+%C2%B7+CI%2FCD+%C2%B7+Azure+IoT+%C2%B7+AWS+IoT;Open+Source+Contributor+%C2%B7+Zephyr+RTOS" alt="Engineering Expertise"/>
</p>

<p align="center">
  <a href="https://github.com/zephyrproject-rtos/zephyr/pull/130029">
    <img src="https://img.shields.io/badge/Zephyr_RTOS-Contributor-8957E5?style=for-the-badge&logo=github&logoColor=white" alt="Zephyr RTOS Contributor"/>
  </a>
  <a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3Adecodethehassan&type=pullrequests">
    <img src="https://img.shields.io/badge/Open_Source-Merged_PRs-0EA5A5?style=for-the-badge&logo=github&logoColor=white" alt="Merged Contributions"/>
  </a>
  <a href="https://github.com/decodethehassan?tab=followers">
    <img src="https://img.shields.io/github/followers/decodethehassan?style=for-the-badge&logo=github&label=Followers&color=0EA5A5" alt="GitHub Followers"/>
  </a>
</p>

<p align="center">
  <a href="#about-me">About Me</a> •
  <a href="#open-source-contributions">Open Source</a> •
  <a href="#engineering-expertise">Expertise</a> •
  <a href="#technology-stack">Technology Stack</a> •
  <a href="#connect">Connect</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<a id="about-me"></a>

## 👨‍💻 About Me

I'm an **Embedded Systems & AIoT Firmware Engineer** specializing in
microcontroller-based systems, real-time operating systems, industrial
communication and intelligent connected devices.

I develop firmware from initial board bring-up and low-level driver
development through application architecture, connectivity, secure OTA
updates and production optimization.

My work covers **STM32, ESP32, Nordic nRF, Raspberry Pi and Arduino**
platforms, alongside industrial automation, edge analytics, machine
learning and cloud-connected IoT systems.

I'm particularly interested in real-time systems, hardware-software
integration, reliable industrial communication and open-source
embedded software development.

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<a id="open-source-contributions"></a>

## 🌍 Open Source Contributions

I contribute to open-source embedded software projects, focusing on
RTOS device drivers, firmware reliability, build systems and
industrial communication protocols.

### Zephyr RTOS

[![Merged](https://img.shields.io/badge/PR_%23130029-Merged-8957E5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zephyrproject-rtos/zephyr/pull/130029)
![Embedded C](https://img.shields.io/badge/Embedded_C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Renesas RA](https://img.shields.io/badge/Renesas_RA-0033A0?style=for-the-badge)
![RTOS](https://img.shields.io/badge/RTOS-Device_Drivers-0EA5A5?style=for-the-badge)

#### Renesas RA Watchdog Driver — NMI Configuration Fix

Fixed a build failure in the Renesas RA watchdog driver when
Non-Maskable Interrupt (NMI) support is disabled.

The driver referenced a callback adapter unconditionally, although
its definition depended on the NMI configuration.

**Implementation**

- Implemented conditional callback initialization using `COND_CODE_1`.
- Initialized the callback to `NULL` when NMI support is disabled.
- Simplified watchdog configuration access.
- Eliminated an unused variable warning.
- Preserved existing NMI-enabled functionality.

**Build validation**

| Target | Configuration | Result |
|:-------|:--------------|:------:|
| Renesas EK-RA6M4 | NMI enabled | ✅ PASS |
| Renesas EK-RA6M4 | NMI disabled | ✅ PASS |

**Status — Successfully merged into the official Zephyr RTOS main branch.**

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/zephyrproject-rtos/zephyr)
[![Issue](https://img.shields.io/badge/Issue-%23130004-0969DA?style=flat-square)](https://github.com/zephyrproject-rtos/zephyr/issues/130004)
[![Pull Request](https://img.shields.io/badge/Pull_Request-%23130029-8957E5?style=flat-square)](https://github.com/zephyrproject-rtos/zephyr/pull/130029)
[![Code](https://img.shields.io/badge/View_Code_Changes-238636?style=flat-square)](https://github.com/zephyrproject-rtos/zephyr/pull/130029/files)

---

### Espressif ESP-Modbus

[![Submitted](https://img.shields.io/badge/PR_%23207-Submitted-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/espressif/esp-modbus/pull/207)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-ED1C24?style=for-the-badge&logo=espressif&logoColor=white)
![ESP32-C3](https://img.shields.io/badge/ESP32--C3-E7352C?style=for-the-badge)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)

#### Dynamic Linker Archive Mapping for ISR Placement in IRAM

Investigated an archive-name mismatch in ESP-Modbus that prevented
interrupt-related functions from being placed in instruction RAM
(IRAM) when installed through ESP-IDF Component Manager.

The existing linker fragment targeted a hardcoded archive name,
leaving the RTU timer callback and several helper functions in flash.

**Implementation**

- Converted the static linker fragment into a configurable template.
- Generated archive-specific mappings using CMake's `configure_file()`.
- Used the actual component name for linker archive selection.
- Preserved local and managed component compatibility.
- Updated build test rules for the linker template.
- Preserved existing symbol mappings and conditional configuration.

**Build validation**

| Installation | ISR Dispatch | Result |
|:-------------|:-------------|:------:|
| Local component | Enabled | ✅ PASS |
| Local component | Disabled | ✅ PASS |
| Managed component | Enabled | ✅ PASS |
| Managed component | Disabled | ✅ PASS |

Verified ELF symbol placement using `riscv32-esp-elf-objdump`
and linker map inspection on ESP32-C3 with ESP-IDF v6.1.

All five affected functions were verified in `.iram0.text`
with ISR dispatch enabled.

Validation covered compilation and ELF inspection.
Hardware runtime testing remains pending.

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/espressif/esp-modbus)
[![Issue](https://img.shields.io/badge/Issue-%23199-0969DA?style=flat-square)](https://github.com/espressif/esp-modbus/issues/199)
[![Pull Request](https://img.shields.io/badge/Pull_Request-%23207-2563EB?style=flat-square)](https://github.com/espressif/esp-modbus/pull/207)
[![Code](https://img.shields.io/badge/View_Code_Changes-238636?style=flat-square)](https://github.com/espressif/esp-modbus/pull/207/files)

<br/>

<p align="center">
  <a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3Adecodethehassan&type=pullrequests">
    <img src="https://img.shields.io/badge/View_All_Merged_Contributions-0EA5A5?style=for-the-badge&logo=github&logoColor=white" alt="All Merged Contributions"/>
  </a>
  <a href="https://github.com/search?q=is%3Apr+author%3Adecodethehassan&type=pullrequests">
    <img src="https://img.shields.io/badge/View_All_Pull_Requests-21262D?style=for-the-badge&logo=github&logoColor=white" alt="All Pull Requests"/>
  </a>
</p>

<!--
OFFICIAL BADGES AND RECOGNITION

Add the official Linux Foundation Zephyr Technical Contributor
Credly badge here after it has been issued.

Include the personal credential verification URL.
-->

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<a id="engineering-expertise"></a>

## ⚙️ Engineering Expertise

| Domain | Technical Expertise |
|:-------|:--------------------|
| 🔧 Firmware Development | Board bring-up, BSPs, HAL/LL drivers, peripherals, DMA and interrupt handling |
| ⏱️ Real-Time Systems | Task architecture, queues, timers, synchronization, zero-copy buffers and profiling |
| 📡 Connectivity | BLE, Wi-Fi, MQTT, Modbus, CAN, RS-485, I²C, SPI and TCP/IP |
| 🔋 System Optimization | Low-power firmware, memory management, execution profiling and resource optimization |
| 🔍 Debugging | JTAG, SWD, GDB, memory inspection, linker analysis and communication debugging |
| 🧠 Machine Learning | Data preprocessing, classification, regression, computer vision and model training |
| 🤖 Edge AI | Embedded intelligence, edge analytics and model deployment |
| 🏭 Industrial Automation | Siemens and Mitsubishi PLCs, SCADA connectivity and industrial communication |
| ☁️ Cloud IoT | Azure IoT Hub, Azure IoT Edge, AWS IoT Core and Greengrass |
| 🚀 DevOps | CI/CD pipelines, self-hosted build agents, automated builds and firmware deployment |

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<a id="technology-stack"></a>

## 🛠️ Technology Stack

### 🔌 Microcontrollers & Boards

![STM32](https://img.shields.io/badge/STM32_Blue%2FBlack_Pill_%26_Nucleo-03234B?logo=stmicroelectronics&logoColor=white&style=for-the-badge)
![ESP32/8266](https://img.shields.io/badge/ESP32%2F8266-ED1C24?logo=espressif&logoColor=white&style=for-the-badge)
![RP2040](https://img.shields.io/badge/RP2040_%2F_Pico_W-2B2D42?style=for-the-badge)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?logo=raspberrypi&logoColor=white&style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino_UNO%2FMEGA%2FMini-00979D?logo=arduino&logoColor=white&style=for-the-badge)
![Nordic](https://img.shields.io/badge/nRF24%2FnRF52-00A9E0?logo=nordicsemiconductor&logoColor=white&style=for-the-badge)
![Teensy](https://img.shields.io/badge/Teensy_4.0-00695C?style=for-the-badge)
![ATmega16](https://img.shields.io/badge/ATmega16-A81C07?logo=microchip&logoColor=white&style=for-the-badge)
![PIC18F452](https://img.shields.io/badge/PIC18F452-A81C07?logo=microchip&logoColor=white&style=for-the-badge)

### 🧠 RTOS & Embedded Frameworks

![FreeRTOS](https://img.shields.io/badge/FreeRTOS-3C6E71?logo=freertos&logoColor=white&style=for-the-badge)
![Zephyr RTOS](https://img.shields.io/badge/Zephyr_RTOS-2D4F8C?logo=zephyr&logoColor=white&style=for-the-badge)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-000000?logo=espressif&logoColor=white&style=for-the-badge)
![STM32 HAL/LL](https://img.shields.io/badge/STM32_HAL%2FLL-03234B?logo=stmicroelectronics&logoColor=white&style=for-the-badge)
![Arduino Core](https://img.shields.io/badge/Arduino_Core-00979D?logo=arduino&logoColor=white&style=for-the-badge)
![nRF Connect SDK](https://img.shields.io/badge/nRF_Connect_SDK-00A9E0?logo=nordicsemiconductor&logoColor=white&style=for-the-badge)

### 📡 Connectivity & Industrial Protocols

![Bluetooth LE](https://img.shields.io/badge/Bluetooth_LE-0082FC?logo=bluetooth&logoColor=white&style=for-the-badge)
![Wi-Fi](https://img.shields.io/badge/Wi--Fi-111111?logo=wi-fi&logoColor=white&style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge)
![Modbus](https://img.shields.io/badge/Modbus-2A9D8F?style=for-the-badge)
![CAN bus](https://img.shields.io/badge/CAN_Bus-1D3557?style=for-the-badge)
![RS-485](https://img.shields.io/badge/RS--485-495057?style=for-the-badge)
![I²C](https://img.shields.io/badge/I%C2%B2C-7209B7?style=for-the-badge)
![SPI](https://img.shields.io/badge/SPI-3A0CA3?style=for-the-badge)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-0B7285?style=for-the-badge)

### 💻 Programming Languages

![Embedded C](https://img.shields.io/badge/Embedded_C-00599C?logo=c&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=c%2B%2B&logoColor=white&style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=for-the-badge)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Ladder Logic](https://img.shields.io/badge/Ladder_Logic-0F766E?style=for-the-badge)

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<details>
<summary><strong>🧰 Toolchains, IDEs & Debugging</strong></summary>

<br/>

![STM32 CubeMX](https://img.shields.io/badge/STM32_CubeMX-03234B?logo=stmicroelectronics&logoColor=white&style=for-the-badge)
![STM32 IDE](https://img.shields.io/badge/STM32_IDE-03234B?logo=stmicroelectronics&logoColor=white&style=for-the-badge)
![STM32 Programmer](https://img.shields.io/badge/STM32_Programmer-03234B?logo=stmicroelectronics&logoColor=white&style=for-the-badge)
![PlatformIO](https://img.shields.io/badge/PlatformIO-FF7F00?logo=platformio&logoColor=white&style=for-the-badge)
![Arduino IDE](https://img.shields.io/badge/Arduino_IDE-00979D?logo=arduino&logoColor=white&style=for-the-badge)
![MPLAB X IDE](https://img.shields.io/badge/MPLAB_X_IDE-A81C07?logo=microchip&logoColor=white&style=for-the-badge)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?logo=visualstudiocode&logoColor=white&style=for-the-badge)
![GCC](https://img.shields.io/badge/GCC-333333?logo=gcc&logoColor=white&style=for-the-badge)
![Clang/LLVM](https://img.shields.io/badge/Clang%2FLLVM-262D3A?logo=llvm&logoColor=white&style=for-the-badge)
![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white&style=for-the-badge)
![Make](https://img.shields.io/badge/Make-7F5A83?logo=gnu&logoColor=white&style=for-the-badge)
![OpenOCD](https://img.shields.io/badge/OpenOCD-355C7D?style=for-the-badge)
![SEGGER J-Link](https://img.shields.io/badge/SEGGER_J--Link-1B5E20?style=for-the-badge)
![GDB](https://img.shields.io/badge/GDB-6D4C41?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white&style=for-the-badge)

</details>

<br/>

<details>
<summary><strong>🧠 Machine Learning, Data Science & AIoT</strong></summary>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white&style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white&style=for-the-badge)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white&style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white&style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white&style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white&style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white&style=for-the-badge)

</details>

<br/>

<details>
<summary><strong>🏭 Industrial Automation, PLCs & SCADA</strong></summary>

<br/>

![Siemens](https://img.shields.io/badge/Siemens_Simatic_Manager-009999?logo=siemens&logoColor=white&style=for-the-badge)
![Mitsubishi](https://img.shields.io/badge/Mitsubishi_PLC_Tools-B90000?style=for-the-badge)
![SCADA](https://img.shields.io/badge/SCADA-0B7285?style=for-the-badge)

- Siemens and Mitsubishi PLC programming
- Industrial communication and protocol integration
- HMI and SCADA connectivity
- Machine monitoring and data acquisition
- Embedded controller integration
- Industrial IoT and remote monitoring

</details>

<br/>

<details>
<summary><strong>☁️ DevOps, CI/CD & Cloud IoT</strong></summary>

<br/>

![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?logo=azuredevops&logoColor=white&style=for-the-badge)
![Azure Pipelines](https://img.shields.io/badge/Azure_Pipelines-2560E0?logo=azuredevops&logoColor=white&style=for-the-badge)
![Self-Hosted Agent](https://img.shields.io/badge/Self--Hosted_Agent_on_Raspberry_Pi-A22846?logo=raspberrypi&logoColor=white&style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![Azure IoT Hub](https://img.shields.io/badge/Azure_IoT_Hub-0089D6?logo=microsoftazure&logoColor=white&style=for-the-badge)
![Azure IoT Edge](https://img.shields.io/badge/Azure_IoT_Edge-0089D6?logo=microsoftazure&logoColor=white&style=for-the-badge)
![AWS IoT Core](https://img.shields.io/badge/AWS_IoT_Core-FF9900?logo=amazonaws&logoColor=white&style=for-the-badge)
![AWS IoT Greengrass](https://img.shields.io/badge/AWS_IoT_Greengrass-FF9900?logo=amazonaws&logoColor=white&style=for-the-badge)

</details>

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/gradient-divider.svg" width="100%" height="6" alt=""/>
</p>

<a id="connect"></a>

## 🤝 Connect & Collaborate

I'm interested in collaborating on open-source firmware,
real-time operating systems, embedded Linux, industrial automation,
IoT connectivity and edge AI applications.

<p align="center">
  <a href="https://github.com/decodethehassan">
    <img src="https://img.shields.io/badge/GitHub-decodethehassan-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile"/>
  </a>
  <a href="https://github.com/decodethehassan?tab=repositories">
    <img src="https://img.shields.io/badge/Explore_Repositories-0EA5A5?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"/>
  </a>
  <a href="https://github.com/search?q=author%3Adecodethehassan+is%3Apr+is%3Amerged&type=pullrequests">
    <img src="https://img.shields.io/badge/Open_Source_Contributions-8957E5?style=for-the-badge&logo=github&logoColor=white" alt="Open Source Contributions"/>
  </a>
</p>

<br/>

<p align="center">
  <strong>Embedded Firmware • Real-Time Systems • Edge AI • Industrial Automation</strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/decodethehassan/.github/main/profile/assets/binary-rain-footer.svg" width="100%" height="100" alt="Binary Rain Footer"/>
</p>
