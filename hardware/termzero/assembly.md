# TermZero Assembly Guide

## BOM List

### Mechanical Parts

1. 3D printed enclosure C2
2. 3D printed enclosure C3
3. 3D printed enclosure D1
4. 3D printed enclosure R1
5. 3D printed enclosure L1
6. 3D printed enclosure D2
7. 3D printed enclosure S1
8. 3D printed enclosure S2
9. 3D printed enclosure B1
10. 3D printed enclosure T1 (x2)
11. 3D printed enclosure U1
12. 3D printed enclosure K1
13. 3D printed enclosure K2
14. 2.8-inch ILI9341 display (ZJY280S0800TG02)
15. PCB (1.2 mm)
16. Torx flat head screw M2x6 (x6)
17. Hex socket head screw M2x5 (x4)
18. Torx flat head screw M2x10 (x2)
19. Hex socket head screw M2x10 (x2)

![](./assets/2026-12-19_23-16-18.jpg)

Blue PCB display reference image

![](./assets/20260829213729.jpg)

### PCB Components

The Gerber files for the PCB are located in [`pcb/Gerber/`](./pcb/Gerber/), with a packaged version at [`pcb/Gerber.zip`](./pcb/Gerber.zip).

When soldering the Pogo Pin, make sure the magnet with the red marking is on the right side, as shown in the image.

| Component | Value / Package | Qty |
| :--- | :--- | :---: |
| AMS1117-3.3 | SOT-223 | 1 |
| Capacitor 100nF | 0805 | 2 |
| Capacitor 10uF | 0805 | 2 |
| Pogo Pin Header | 7P Female | 1 |

![](./assets/2026-12-19_23-32-05.jpg)

Pogo Pin reference image

![](./assets/2026-12-20_08-26-05.jpg)

![](./assets/20261220082839.png)

## Assembly Instructions

Connect the display to the PCB with wires no thicker than 0.8 mm as shown. Keep the wire length within 10 cm; wires that are too long may cause unstable SPI communication. After soldering, wrap the wire harness with insulating tape.

![](./assets/2026-12-20_08-52-11.jpg)

Use 2 M2x6 Torx flat head screws to mount L1 and R1 to D1; mount C3 to D1, using glue to secure it.

![](./assets/20261219225011_134_232.jpg)

Mount the PCB to S1 and the display to D1, routing the wires strictly as shown in the images.

![](./assets/20261219225013_135_232.jpg)

![](./assets/20261219225015_136_232.jpg)

Use 4 M2x5 hex socket head screws to mount L1, R1, and S2 to S1.

![](./assets/20261219225017_137_232.jpg)

Use 4 M2x6 Torx flat head screws to mount C2 and D2 to D1.

![](./assets/20261219225019_138_232.jpg)

![](./assets/20261219225022_139_232.jpg)

Mount U1 to S2.

![](./assets/20261219230309_159_232.jpg)

Use 2 M2x10 Torx flat head screws to assemble T1 and B1.

![](./assets/20261219225023_140_232.jpg)

Use 2 M2x10 hex socket head screws to assemble K1 and K2.

![](./assets/20261219225025_141_232.jpg)
