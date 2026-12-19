# <img src="custom_components/modbus_meter/brand/icon.png" width="64"> Modbus 电表 (Modbus Meter)

[![Release](https://img.shields.io/github/v/release/PraxiGEN/ha_modbus_meter)](https://github.com/PraxiGEN/ha_modbus_meter/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/PraxiGEN/ha_modbus_meter/blob/main/LICENSE)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://www.hacs.xyz/docs/use/repository/)
[![Home Assistant 2026.8.0 or newer](https://img.shields.io/badge/Home%20Assistant-2026.8.0%2B-41bdf5.svg)](https://www.home-assistant.io/)

**Modbus 电表（Modbus Meter）** 将 Modbus TCP 电表接入 Home Assistant，支持电表网口直连与经串口服务器（485 转 WiFi / 以太网，Modbus RTU 转 TCP）的混合接入场景。字典驱动的架构让新型号接入只需一份寄存器档案。

## ✨ 核心特性

- 🏭 **字典驱动多型号架构**：每款电表型号对应一份 `MeterProfile` 寄存器档案（块地址、数据点偏移、缩放与精度），协调器与传感器平台均由字典驱动，新增型号零侵入。

| 型号 | 制造商 | 通讯方式 | 数据点 |
| :--- | :--- | :--- | :--- |
| **DDSU666** | 正泰（Chint） | Modbus TCP 直连 / 485 串口服务器中转（RTU 转 TCP） | 8 |

- 📊 **全量数据点**：电压、电流、有功功率、无功功率、视在功率、功率因数、频率、总有功电能 8 个实时传感器；全部挂载 HA 原生 `device_class` 与单位（V / A / W / var / VA / kWh / Hz），能量实体为 `total_increasing`，可直接接入能源面板。
- 🔌 **两种接入拓扑**：电表带网口时填电表 IP 与端口直连；RS-485 电表经串口服务器中转时填串口服务器 IP 与从机地址。单台串口服务器可挂多块表，各表设置不同从机地址即可。
- 🛡️ **块级容错**：按寄存器块读取，单块失败自动跳过（不拖垮整表），全部块失败才判定条目不可用；首刷失败自动重试，恢复后下个周期继续。
- ⏱️ **可调轮询**：数据轮询间隔 5–3600 秒（默认 5 秒），在选项流中修改后保存即自动重载生效。

## 📦 安装

需要 **Home Assistant 2026.8.0** 或更高版本。

### 通过 HACS / 市场安装（推荐）

> 自 Home Assistant **2026.11** 起，HACS 已内置为系统自带的 **市场（Marketplace）**，位于 **设置 > 市场**；更早版本请先独立安装 [HACS](https://www.hacs.xyz/)。

本集成尚未进入市场默认列表，需先添加自定义存储库。

1. 打开 Home Assistant，进入 **设置 > 市场**。
2. 点击右上角 **⋮ 菜单 > 自定义存储库**。
3. 仓库地址填入 `https://github.com/PraxiGEN/ha_modbus_meter`，类别选择 **集成（Integration）**。
4. 搜索 **“Modbus 电表”** 或 `Modbus Meter`，进入详情页点击 **安装**。

> 安装或更新后仅在 Home Assistant 提示时重启。

### 手动安装（离线 / 无市场环境）

1. 从 [Releases](https://github.com/PraxiGEN/ha_modbus_meter/releases) 下载最新的 `modbus_meter.zip`。
2. 解压并将 `custom_components/modbus_meter` 文件夹放入 Home Assistant 的 `custom_components` 目录。
3. 重启 Home Assistant。
4. 前往 **设置 > 设备与服务 > 添加集成**，搜索 **Modbus 电表** 完成配置。

## 🔗 更多

- **文档：** [配置与使用指南](md/DOCS.md) | [更新历史](md/CHANGELOG.md)
- **贡献：** 欢迎提交 Issues 或 Pull Requests（欢迎提交新电表型号的寄存器档案），参与前请阅读 [CONTRIBUTING.md](https://github.com/PraxiGEN/.github/blob/main/CONTRIBUTING.md)。
- **AI 协作：** 在 AI 编码助手协助下完成开发。
- **免责声明：** 本集成提供的电表数据仅供能耗监测与参考使用，不可作为计费结算或电气安全防护依据；涉及用电安全时，请以专业电气设备与人员为准。
- **许可：** [MIT](LICENSE)。

## ⭐ 支持

如果它帮到了您，欢迎点个 Star，也欢迎分享给需要的朋友。
