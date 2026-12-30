# NODE X · V1.0 单主板设计基线

用途为嘉立创 EDA 原理图输入和器件选型。板框、功能与接口分配为当前设计目标。封装、走线、散热、保护及 GPIO 尚未通过实板验证，不能直接投板。

[返回项目说明](../README.md) · [元件清单](BOM.csv)

## 结构与接口

- 98 × 90 × 1.6 mm 单主板，拟用四层，双面装配。外壳 106 × 96 × 32 mm，旋钮与脚垫另计。顶盖放 2.8 寸 320 × 240 SPI 屏、按压旋钮、BACK、PAGE。显示模组和按键可用线束接回主板。
- 前方两组双层 A 座及一个 USB-C 数据口，均为 USB 2.0。后方 Host、百兆 RJ45、5V IN。USB2517 的 P1–P5 分给 A1/A2/A3/A4/C1，P6 接 S3，P7 接 LAN9500A。七路已满。RJ45 初选 J0011D21BNL。
- 左侧全尺寸 SD 卡座置于背面，核对卡托、插卡退出距离、底盖、固定柱及附近通孔焊脚。SDMMC 1-bit，电脑 USB MSC 与本地文件系统互斥，切换前卸载。首版 USB 目标为 HID + CDC + MSC，先在开发板验证，虚拟网卡不作为首版验收条件。
- 右侧 26 针分组，按面对右侧面板从左到右排列。UART 为 G/TX/RX/RTS/DTR，I²C 为 G/SDA/SCL，SPI 为 G/SCK/MOSI/MISO/CS，通用为 G/D1/D2/PWM，ADC 为 G/IN0/IN1/IN2/IN3，供电为 G/3V3/G/5V。数字信号 3.3 V。ADC 量程和保护待定，5 V 电源脚不表示输入耐受 5 V。
- 网口保留集成状态灯。结构件的最终尺寸以实物封装图和试装为准。

## 环境模块与主板 I²C

J_ENV 拟用 PH 2.0 四针座。线序未锁定，按实物连接器对接面记录 1 脚、防呆方向、供电及信号，勿按线色推断。订单图无法确认模块带不带串口转换器。模块用短线靠近外壳进气处固定，避开 S3 天线、网卡和电感。比较冷机和持续带载后的温湿度偏差。

| 设备 | 拟用 7 位地址 | 接线说明 |
|---|---|---|
| AHT20 | 0x38 | 温湿度，直连版 |
| BMP280 | 0x76 或 0x77 | 气压，取决于 SDO，I²C 模式 |
| INA226 | 0x40 | A0、A1 接地，整机输入监测 |
| ADS1115 | 0x48 | 单端四路轮询，配套输入保护 |
| TCA9555 | 0x20 | 候选低速 IO 扩展 |

优先用 3.3 V 逻辑。J_ENV 两个信号各留一对互斥 0 Ω 选焊位，选择内部 SDA/SCL 或专用 UART TX/RX。若为 UART 转换版，TX 接 RX，确认电平、波特率和协议。核查板载上拉和外接模块的并联阻值，防止数据线被上拉至 5 V。外部调试 I²C 用独立控制器。

## ESP32-S3-WROOM-1-N8R8 引脚初排

下列是 GPIO 号，不是模组焊盘号。以可编程 USB OTG 为主，避开启动配置脚、八线 PSRAM 占用脚与 UART0 日志脚。GPIO39–42 分配给 SPI 后不再用于外接四线 JTAG。

| 信号顺序 | 候选 GPIO，顺序一一对应 |
|---|---|
| USB D−、D+ | 19、20 |
| 内部 SDA、SCL | 8、9 |
| J_ENV 备选 UART TX、RX | 1、2 |
| SDMMC CLK、CMD、D0 | 4、5、6 |
| LCD CS、MOSI、SCK、DC、背光 PWM | 10、11、12、13、14 |
| 旋钮 A、B | 7、21 |
| 外部 UART TX、RX | 15、16 |
| 外部 I²C SDA、SCL | 17、18 |
| 外部 SPI SCK、MOSI、MISO、CS | 39、40、41、42 |
| 外部 D1、D2、PWM | 47、48、38 |

TCA9555 候选分配：P00–02 接 BACK、PAGE、旋钮按压，P03 屏复位，P04–05 为软件控制 RTS/DTR，P06–07 为调试电源使能请求，P10–14 为五路 USB 供电许可，P15 可接卡检测。RTS/DTR 只作低速控制，非硬件高速流控。按键轮询。复位阶段用外部电阻保证默认安全状态，端口使能需与 HUB 授权和 C 口连接状态协调，硬件限流和过流反馈独立于固件。正常输出时核对逻辑极性。

## 整机功耗监测

5V IN → 输入保护 → R1 → 5V_MAIN → USB 端口、主板与调试电源。所有负载均从 R1 下游取电。U4 采用 [INA226](https://www.ti.com/lit/ds/symlink/ina226.pdf)，3.3 V 供电，内部 I²C 轮询，无需新增 GPIO。IN+、IN− 分别从 R1 的电源侧和负载侧独立引线，VBUS 接负载侧。屏幕显示分流电阻后的母线电压、总电流、功率及相对 15 W 的比例，无法区分单口电流。监测不参与硬件限流。

R1 初选 10 mΩ、1%、≥0.5 W，3 A 时压降 30 mV、耗散 90 mW。投板前核对温漂、降额及整条供电路径压降。固件按实际阻值配置校准寄存器。

## 原理图与投板前检查

1. 完成 J_ENV 实物核线。选定屏幕连接器、按键线束、SD、双层 A 座、RJ45、电源口和 26 针排母的具体封装，按机械图重新检查开口。确认天线净空与上盖屏蔽件距离。
2. 使用独立 USB-C 5 V / 3 A 适配器，Host 仅检测 VBUS 并防反灌。确认 CC 通告后按可用电流限制负载。验证 S3 自供电 USB 接入检测、调试接口防回灌及掉电顺序。
3. 额定输入 15 W。USB 与调试供电暂按合计 1.5 A 预算，需扣除主板峰值和转换损耗后实测调整。五口同时各输出 500 mA 将占用 12.5 W，不能保证同时满载。保留五路 TPS2553、端口控制和独立硬件保护。
4. 验证 HUB 的端口供电/过流模式，S3 的 USB 复合描述符、供电检测、串口下载与复位。明确网卡 MAC 地址来源。按实际叠层做 USB 90 Ω 和以太网 100 Ω 差分，检查隔离、地回流和 ESD。完成 ERC、DRC 和机械干涉检查后再出生产文件。

## 参考

- [AHT20 规格书](https://www.aosong.com/userfiles/files/media/Data%20Sheet%20AHT20.pdf)
- [BMP280 数据手册](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp280-ds001.pdf)
- [S3 模组规格书](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
- [TCA9555](https://www.ti.com/product/TCA9555)
- [SD 与 USB MSC 互斥示例](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/usb/device/tusb_msc)
