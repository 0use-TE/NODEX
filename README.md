# NODE X · V1.0

带百兆网口、调试排针和环境监测的桌面 USB 2.0 拓展坞。当前已确定功能范围和单主板结构目标，处于原理图设计前的器件选型阶段。

**[在线预览](https://0use.net/NODEX/)**　·　[S3 引脚图](https://0use.net/NODEX/#gpio)　·　[离线网页](model/NODE-X.html)　·　[硬件方案与 GPIO 初排](hardware/PCB.md)　·　[元件清单 CSV](hardware/BOM.csv) · [机械尺寸](hardware/Dimensions.md) · [接口线序](hardware/Pinout.md) · [资料索引](hardware/datasheets/README.md)

![NODE X 整机](preview/NODE-X.png)

[查看 S3 引脚图](preview/GPIO.png) · [乐鑫模组手册第 3 章](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf#page=10)

在资源管理器中双击 model/NODE-X.html 即可离线查看。网页内嵌 Three.js、造型代码和许可说明。拖动旋转、滚轮缩放，点模型下方的硬件模块定位器件。点击 TF 模块可在整机模式看左侧开口，在 PCB 模式看背面卡座。顶部「S3 引脚」可按用途筛选 41 个焊盘，查看候选 GPIO 与扩展 IO。点屏幕左右两侧或横滑切换六个示例页面，按压旋钮模拟静音。显示数据为演示值。

## 当前配置

| 区域 | V1.0 设计 |
|---|---|
| [前面板](preview/Front.png) | 两组双层 USB-A 和一个 USB-C，编号 A1–A4、C1 |
| [后面板](preview/Rear.png) | Host 连接电脑，LAN 为 HR915340A 百兆 RJ45，5V IN 为独立供电输入（5 V / 3 A） |
| [左侧](preview/SD.png) | 散热孔与自弹式 TF（microSD）卡槽。通过 ESP32-S3 分时提供电脑读卡和本地存储 |
| [右侧](preview/Debug.png) | 26 针分组排母，提供 UART、I²C、SPI、GPIO、PWM、四路 ADC 和调试电源 |
| 顶盖 | 上方居中 MSP2834 2.8 寸电容触摸屏，右下角按压式 EC11 旋钮 |
| [主板正面](preview/PCB.png) / [背面](preview/PCB-back.png) | 98 × 90 × 1.6 mm，单板双面装配。USB2517、[ESP32-S3-WROOM-1-N16R8](https://item.taobao.com/item.htm?id=1077493724379&skuId=6292131611153)、LAN9500A、INA226（整机输入功耗）、ADS1115、TCA9555 |
| 环境监测 | 已购 AHT20 + BMP280 组合模块，主板预留 J_ENV。板内 I²C，装配前确认工作电压与实际线序 |

## 如何使用硬件资料

- hardware/PCB.md 记录总线分配、27 个主控 GPIO 候选、IO 扩展、电源预算和投板前检查项。引脚分配仍可按布线调整。
- hardware/BOM.csv 共 56 行，分别列出单台及两台样板的设计用量，不含备损。预算项只用于备料估算，按组或按路统计的项目仍需拆分。已选表示确定选型，不代表已采购。位号、数量和封装最终以 EDA 导出结果为准。
- 3D 网页用于外观和器件占位评审。主板电源、保护、线束和阻容尚未全部建模。当前没有嘉立创 EDA 原理图、布线、生产文件、固件或可打印外壳文件。

## 下一步

先核实环境模块和机械封装，再确定 5 V 输入保护、3.3 V 降压和端口保护方案。验证 S3 的 USB 复合设备及 TF 卡访问切换后，进入原理图和 PCB 布局。


