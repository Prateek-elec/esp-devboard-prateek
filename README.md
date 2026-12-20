<div align="center">

<img src="docs/banner.png" alt="ESP32-C3 Battery Dev Board" width="100%"/>

**A compact ESP32-C3 development board with USB-C, single-cell LiPo charging, 3.3 V regulation and onboard sensor footprints. KiCad source and ready-to-order Gerbers included.**

![KiCad](https://img.shields.io/badge/KiCad-PCB-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![ESP32-C3](https://img.shields.io/badge/ESP32--C3-RISC--V-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Gerbers](https://img.shields.io/badge/Gerbers-included-22c55e?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<p align="center">
[![View PCB in browser](https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/esp-devboard-prateek/blob/main/hardware/kicad/esp32prj.kicad_pcb)
[![View schematic](https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/esp-devboard-prateek/blob/main/hardware/kicad/esp32prj.kicad_sch)
</p>

## Highlights

- 🔋 **Battery-ready:** single-cell LiPo charging built in, so your IoT node runs untethered.
- 🔌 **USB-C:** power and programming over one modern port.
- 📦 **Gerbers ready to order:** upload the zip to any fab and you're done.
- 🧪 **Sensor footprints on board:** prototype without a breadboard.

## The problem it solves

Off-the-shelf ESP32 boards usually skip the battery. This one is built for portable IoT prototypes: plug in a LiPo, charge over USB-C, and you have a Wi-Fi + BLE node that runs untethered.

## Features

- **ESP32-C3-WROOM** module (RISC-V, Wi-Fi + Bluetooth LE)
- **USB-C** power input
- **Single-cell LiPo charger** on board
- **3.3 V regulation** for the MCU and peripherals
- **BOOT / RESET** buttons for easy flashing
- **GPIO breakout headers** for expansion
- Footprints for onboard sensors (environment sensor, microphone amplifier, light sensor)
- 2.5 mm mounting holes and test points

## Files

| What | Where |
|---|---|
| Schematic (PDF) | [`docs/schematic.pdf`](docs/schematic.pdf) |
| KiCad schematic | `hardware/kicad/esp32prj.kicad_sch` |
| KiCad PCB | `hardware/kicad/esp32prj.kicad_pcb` |
| **Gerbers (ready to order)** | [`fabrication/esp32-c3-devboard-gerbers.zip`](fabrication/esp32-c3-devboard-gerbers.zip) |

## Order your own

1. Download [`fabrication/esp32-c3-devboard-gerbers.zip`](fabrication/esp32-c3-devboard-gerbers.zip).
2. Upload it as-is to any PCB fab (JLCPCB, PCBWay, etc.).
3. Use the [schematic](docs/schematic.pdf) as your parts list for assembly.

## Edit it

1. Install [KiCad](https://www.kicad.org/download/).
2. Clone the repo:
   ```bash
   git clone https://github.com/Prateek-elec/esp-devboard-prateek.git
   ```
3. Open `hardware/kicad/esp32prj.kicad_sch` and `esp32prj.kicad_pcb`.

## Roadmap

- [x] Schematic + PCB
- [x] Gerbers
- [ ] BOM / pick-and-place for assembly
- [ ] 3D renders and photos of the assembled board
- [ ] Example Arduino / ESP-IDF sketches for the onboard sensors

## Applications

- Battery-powered IoT sensors and wearables
- Learning ESP32-C3 with Arduino or ESP-IDF
- Base for your own ESP32-C3 product board

## FAQ

<details><summary><b>Does it need a USB-UART chip?</b></summary>

No. The ESP32-C3 has native USB, so USB-C goes straight to the chip for flashing and serial.

</details>

<details><summary><b>Can it run on a battery?</b></summary>

Yes, it charges a single-cell LiPo and regulates 3.3 V.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **ESP32-C3 dev board KiCad** · **ESP32-C3 LiPo board** · **USB-C ESP32 board** · **RISC-V IoT board** · **open source ESP32 board**.


## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/PIXBIT"><img src="https://raw.githubusercontent.com/Prateek-elec/PIXBIT/main/docs/banner.png" alt="PIXBIT handheld console"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/PIXBIT">PIXBIT handheld console</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/ip5310-power-bank-module"><img src="https://raw.githubusercontent.com/Prateek-elec/ip5310-power-bank-module/main/docs/banner.png" alt="IP5310 power bank"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/ip5310-power-bank-module">IP5310 power bank</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/usb-c-lipo-charger-pcb/main/docs/banner.png" alt="USB-C LiPo charger"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb">USB-C LiPo charger</a></b></sub></td>
</tr>
</table>

## License

[MIT](LICENSE) © Prateek Sarkar

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=An%20ESP32-C3%20dev%20board%20that%20runs%20on%20a%20LiPo%2C%20Gerbers%20included%20%E2%9A%A1&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fesp-devboard-prateek)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fesp-devboard-prateek)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

Designed by Prateek Sarkar, freelance PCB designer · [Need a board like this? Get in touch](mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry) · [More projects](https://github.com/Prateek-elec)

</div>
