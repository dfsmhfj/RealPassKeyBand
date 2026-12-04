# RealPassKeyBand

基于 **嘉立创 EDA 专业版（EasyEDA Pro）** `.eprj3` 文件夹格式开发的开源硬件工程。

## 工程概览

- **工程格式**：EasyEDA Pro `.eprj3`（纯文本/JSON 文件夹化工程，便于 Git 版本管理与审查）
- **当前规模**：51 个元器件 / 43 个网络（含电源路径切换、USB 接口、FPC 显示屏接口、电容触摸/串口外设接口、双按键与电池供电）
- **主要功能网络**：`+5V`、`VCC`、`1V1`、`BAT+`、`GND`、`USBDP`/`USBDN`、`LCD_*`、`TOUCHOUT`、`T_EN`/`T_TX`/`T_RX`/`T_VCC`、`KEY_1`/`KEY_2`

## 目录结构

```text
RealPassKeyBand/
├── RealPassKeyBand.eprj3       # 工程索引与元数据
├── eprj3-intro.md              # 嘉立创 EDA .eprj3 格式说明
├── sch/
│   └── Schematic1/
│       ├── P1.esch2            # 原理图源码
│       └── Schematic1.ecfg     # 原理图规则与配置
└── pcb/
    └── PCB1.epcb2              # PCB 源码
```

## 打开方式

1. 克隆本仓库到本地：
   ```bash
   git clone https://github.com/dfsmhfj/RealPassKeyBand.git
   ```
2. 使用 **嘉立创 EDA 专业版（桌面客户端）** 打开根目录下的 `RealPassKeyBand.eprj3` 即可查看与编辑原理图和 PCB。
