# NODE X · 接口线序与检查点

[硬件方案和完整 GPIO 表](PCB.md) · [机械尺寸](Dimensions.md) · [资料索引](datasheets/README.md)

以下为原理图初排。GPIO 号与模组焊盘号不同。数字信号采用 3.3 V 逻辑。未确定的连接器不得凭正面照片镜像焊盘。

## 顶盖 MSP2834

按模块 14P 接口定义记录。[厂家手册第 9–10 页](https://www.lcdwiki.com/res/MSP2833_MSP2834/MSP2833_MSP2834_Specification_EN_V1.0.pdf#page=9)。先用万用表核对两端 1 脚及 VCC、GND 的通断，再给主板下接座编号。配套线为反向线，主板焊盘序号待核。

| 模块脚 | 名称 | 目标网络 |
|---|---|---|
| 1 | VCC | 5V_MAIN |
| 2 | GND | GND |
| 3 | LCD_CS | GPIO10 |
| 4 | LCD_RST | TCA9555 P03 |
| 5 | LCD_RS / DC | GPIO13 |
| 6 | SDI / MOSI | GPIO11 |
| 7 | SCK | GPIO12 |
| 8 | LED | GPIO14 PWM，先核对驱动电平与电流 |
| 9 | SDO / MISO | 只写显示，预留 |
| 10 | CTP_SCL | GPIO2，独立软件 I²C |
| 11 | CTP_RST | P16 |
| 12 | CTP_SDA | GPIO1，独立软件 I²C |
| 13 | CTP_INT | P17 可选，或轮询 |
| 14 | SD_CS | 屏幕 TF 不用，确认片选保持无效 |

## 主板 TF、环境与旋钮

- microSD 卡触点 1–8 顺序为 DAT2、DAT3、CMD、VDD、CLK、VSS、DAT0、DAT1。CMD 接 GPIO5，CLK 接 GPIO4，DAT0 接 GPIO6，供电 3.3 V。按[乐鑫 SD 指南](https://docs.espressif.com/projects/esp-idf/en/v5.2/esp32s3/api-reference/peripherals/sd_pullup_requirements.html)核对 CMD 与 DAT0–3 上拉。触点编号不能代替卡座焊脚编号。检测开关候选 P15，实测常开或常闭。
- J_ENV 元件面焊盘在左，自上向下 VDD、SDA、GND、SCL，拟接 3.3 V、GPIO8、GND、GPIO9。PH 插头端逐线测通断。AHT20 与触摸芯片可能同为 0x38，分总线。
- EC11 的 A、B 分别接 GPIO7、21，公共端接地，按压两脚接 P02 与地。核实端子排列和旋转方向，检查上拉及消抖。

## 右侧排母

面对右侧，按从左到右的顺序，每组首针为地。RTS/DTR 由扩展 IO 控制，供电默认关闭。

| 组 | 线序 | 信号去向 |
|---|---|---|
| UART | G / TX / RX / RTS / DTR | 15 / 16 / P04 / P05 |
| I²C | G / SDA / SCL | 17 / 18 |
| SPI | G / SCK / MOSI / MISO / CS | 39 / 40 / 41 / 42 |
| GPIO | G / D1 / D2 / PWM | 47 / 48 / 38 |
| ADC | G / IN0 / IN1 / IN2 / IN3 | 外部保护与调理后至 ADS1115，量程未定 |
| PWR | G / 3V3 / G / 5V | P06、P07 请求使能，经独立保护供电 |

## USB 和百兆网口

| 接口 | 方向与连接 | 检查项 |
|---|---|---|
| Host | USB2517 上行，CC1、CC2 各自下拉 | VBUS 检测和防反灌，不从电脑取整机电源 |
| A1–A4 | HUB P1–4，每口 VBUS、D−、D+、GND | 两层分别测通断和极性，每路独立限流 |
| C1 | P5 下行，TUSB320LAI 识别连接 | 对应 D+ 合并、D− 合并，CC1/CC2 独立，确认后供电 |
| S3 | P6，D− GPIO19，D+ GPIO20 | 自供电 VBUS 检测引脚尚未分配 |
| 网卡 | P7 至 LAN9500A | USB 与以太网差分分开布线 |
| 5V IN | 6P 独立输入 | CC 通告与限流，不能默认所有充电器都允许 3 A |

HR915340A 的芯片侧 P1、P2、P3、P6 对应 TD+、TD−、RD+、RD−，分别接 LAN9500A 的 3、2、6、5 脚。P4、P5 为发送及接收中心抽头，按参考图连接模拟电源与 22 nF 旁路。P7 NC，P8 CHS GND，9/10 黄灯，11/12 绿灯。核对机壳地及 LED 极性。以[网口手册](datasheets/RJ45/)和[网卡检查单](datasheets/IC/)为准。
