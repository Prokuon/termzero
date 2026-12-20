# TermZero: CardputerZero 模块化显示与外设扩展系统

[English](README.md)

TermZero 是面向 CardputerZero 的模块化显示与外设扩展系统. 其基础屏幕模块通过 2x7P 排针与 CardputerZero 连接, 并集成 Pogo Pin 接口, 用于磁吸连接各类扩展模块. 造型设计继承自 TERM512, 在延续原有视觉风格的同时, 为 CardputerZero 提供模块化的显示与扩展能力

![](assets/20261220140443_185_232.jpg)

## Modules

### TermZero

TermZero 是整个系统的基础屏幕模块. 它通过 2x7P 排针与 CardputerZero 连接, 提供 2.8 寸 ILI9341 显示, 并集成 Pogo Pin 接口, 用于磁吸连接各类扩展模块. 该模块由以下三部分组成:

- 屏幕扩展: 在设计上继承了 TERM512 的视觉元素, 最大开合角度 135°
- 保护底座: 利用 CardputerZero 底部的乐高兼容孔固定, 可兼容官方的 Cap LoRa 或 Cap CC1101
- 可调阻尼支架: 安装在底部的另外两个乐高兼容孔上, 可通过螺栓调节转动阻尼

![](assets/20261220140438_183_232.jpg)

![](assets/20261220141740_186_232.jpg)

![](assets/20261220140436_182_232.jpg)

![](assets/20261220140423_176_232.jpg)

![](assets/20261220150204_187_232.jpg)

可选 logo 样式:

![](assets/20261220140421_175_232.jpg)

引脚定义

![](assets/2026-12-20_14-28-26.jpg)

### Teensy Expansion

Teensy Expansion 是面向 Teensy 4.1 的计算扩展模块. 它通过 Pogo Pin 与 TermZero 连接: CardputerZero 运行 [M8CZ](https://github.com/Prokuon/m8c-cardputerzero), Teensy 4.1 运行 M8 Headless

![](assets/20261220140406_168_232.jpg)

![](assets/20261220140411_170_232.jpg)

![](assets/20261220140408_169_232.jpg)

### I2C Hub

I2C Hub 是 I2C 总线扩展模块. 它通过 Pogo Pin 与 TermZero 连接, 提供 4 个 Grove 4P 接口, 用于连接各类 I2C 外设

![](assets/20261220140430_179_232.jpg)

![](assets/20261220140434_181_232.jpg)

![](assets/20261220140432_180_232.jpg)

### Battery Pack

Battery Pack 是供电扩展模块. 它通过 Pogo Pin 与 TermZero 连接, 内置 14500 锂电池与 USB Type-C 充放电管理模块, 为系统提供独立供电, 单击打开, 双击关闭

![](assets/20261220140425_177_232.jpg)

![](assets/20261220140427_178_232.jpg)

## Software

- [M8CZ](https://github.com/Prokuon/m8c-cardputerzero) 是 CardputerZero 上配合 Teensy Expansion 运行 M8 Headless 的客户端
- [TermZero Display Mirror](https://github.com/Prokuon/termzero-display-mirror) 是常驻用户服务, 将 CardputerZero 画面镜像到 TermZero 屏幕. 启动 M8CZ 时自动暂停, 退出后恢复

## Assembly

- TermZero: [`hardware/termzero/assembly_zh.md`](hardware/termzero/assembly_zh.md)
- Teensy Expansion: [`hardware/teensy_expansion/assembly_zh.md`](hardware/teensy_expansion/assembly_zh.md)
- I2C Hub: [`hardware/i2c_hub/assembly_zh.md`](hardware/i2c_hub/assembly_zh.md)
- Battery Pack: [`hardware/battery_pack/assembly_zh.md`](hardware/battery_pack/assembly_zh.md)

## License

本项目采用 [CC BY-NC-SA 4.0](LICENSE) 许可协议
