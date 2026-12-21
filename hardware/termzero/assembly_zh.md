# TermZero Assembly Guide

## BOM List

### Mechanical Parts

1. 3D 打印外壳 C2
2. 3D 打印外壳 C3
3. 3D 打印外壳 D1
4. 3D 打印外壳 R1
5. 3D 打印外壳 L1
6. 3D 打印外壳 D2
7. 3D 打印外壳 S1
8. 3D 打印外壳 S2
9. 3D 打印外壳 B1
10. 3D 打印外壳 T1 2 个
11. 3D 打印外壳 U1
12. 3D 打印外壳 K1
13. 3D 打印外壳 K2
14. 2.8 寸 ILI9341 屏幕 (ZJY280S0800TG02)
15. PCB (1.2 mm)
16. Torx 扁平头螺栓 M2x6 6 个
17. 内六角圆柱头螺栓 M2x5 4 个
18. Torx 扁平头螺栓 M2x10 2 个
19. 内六角圆柱头螺栓 M2x10 2 个

![](./assets/2026-12-19_23-16-18.jpg)

蓝色 PCB 屏幕参考图

![](./assets/20260829213729.jpg)

### PCB Components

PCB 的 Gerber 文件位于 [`pcb/Gerber/`](./pcb/Gerber/)，打包版本为 [`pcb/Gerber.zip`](./pcb/Gerber.zip)

焊接 Pogo Pin 时请务必确保涂有红色的磁铁在右侧, 如图所示

| Component | Value / Package | Qty |
| :--- | :--- | :---: |
| AMS1117-3.3 | SOT-223 | 1 |
| Capacitor 100nF | 0805 | 2 |
| Capacitor 10uF | 0805 | 2 |
| Pogo Pin Header | 7P Female | 1 |

![](./assets/2026-12-19_23-32-05.jpg)

Pogo Pin 参考图

![](./assets/2026-12-20_08-26-05.jpg)

![](./assets/20261220082839.png)

## Assembly Instructions

按图示使用线径不超过 0.8mm 的导线连接屏幕与 PCB. 导线长度请控制在 10cm 以内, 过长可能导致 SPI 通信不稳定. 焊接完成后, 使用绝缘胶带将线束包裹

![](./assets/2026-12-20_08-52-11.jpg)

使用 2 个 M2x6 Torx 扁平头螺栓将 L1 R1 安装至 D1; 将 C3 安装至 D1, 需要使用胶水固定

![](./assets/20261219225011_134_232.jpg)

将 PCB 安装至 S1, 将屏幕安装至 D1, 严格按照图片所示布置导线

![](./assets/20261219225013_135_232.jpg)

![](./assets/20261219225015_136_232.jpg)

使用 4 个 M2x5 内六角圆柱头螺栓将 L1 R1 S2 安装至 S1

![](./assets/20261219225017_137_232.jpg)

使用 4 个 M2x6 Torx 扁平头螺栓将 C2 与 D2 安装至 D1

![](./assets/20261219225019_138_232.jpg)

![](./assets/20261219225022_139_232.jpg)

将 U1 安装至 S2

![](./assets/20261219230309_159_232.jpg)

使用 2 个 M2x10 Torx 扁平头螺栓组装 T1 与 B1

![](./assets/20261219225023_140_232.jpg)

使用 2 个 M2x10 内六角圆柱头螺栓组装 K1 与 K2

![](./assets/20261219225025_141_232.jpg)