# ESP32-S3 两路光耦继电器板

## 用途
12V 供电的继电器控制板，带 Type-C 数据/下载口和 BOOT/RESET 按键。

## 规格
- 110×75mm 两层板
- 主控：ESP32-S3-WROOM-1-N8R8（8MB Flash + 8MB PSRAM），Type-C 直连原生 USB（GPIO19/20），枚举为 USB 串口可直接下载
- 两路 SRD-12V 继电器，GPIO4/GPIO5 经 EL817S 光耦隔离触发，跳线切换高/低电平触发
- 扩展排针：GPIO6/7/15/16 + 3V3/5V/12V/GND，可扩展更多继电器
- 供电：接线端子 + DC5521 两种方式；MP1584EN 12V→5V，AMS1117-3.3 出 3.3V
- USB 单独供电可下载/调试，继电器吸合需 12V

## 文件
- `esp32s3-relay.kicad_pcb` / `esp32s3-relay.kicad_pro`：KiCad 工程（PCB）
- `esp32s3-relay-gerber-jlc-silk-v2.zip`：嘉立创 Gerber 下单包（丝印标注版，当前版）
- `BOM-jlc.csv`：BOM（一个位号一行）
- `centroid.csv`：贴片坐标
- `render.webp`：按真实布局生成的实物渲染图（AI 生成，细节以 Gerber 为准）
- `preview.png`：PCB 预览图

## 进展
KiCad 10 重做完成，DRC 0 错误 0 未连接，嘉立创下单包已备好，丝印标注齐全（COM/NC/NO、极性、H/L）。早期手写 Gerber 版本有封装错误和跳线压在模块下的问题，已叫停不用，本包为修正版。

## 待核实
- Type-C 外壳脚坐标（按 HRO TYPE-C-31-M 系列绘制，未独立核实 KH 图纸）
- 继电器 NC/NO 朝向，焊前用万用表确认 COM-NC 通断
- 个别料号（DC 座等）需在嘉立创匹配页手动匹配
- 直插件可能需要自焊
- 缺件说明：本项目没有独立的 KiCad 原理图文件（.kicad_sch），只有 PCB 工程文件

## 下一步
确认后在嘉立创下单打样，回来焊直插件、烧程序测试。
