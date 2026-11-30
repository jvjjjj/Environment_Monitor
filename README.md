# 基于 STM32F103 的嵌入式多任务智能环境监测系统 (v4.0 软硬协同全栈版)

[![Release](https://img.shields.io/badge/Version-v4.0-blue.svg)](https://github.com/jvjjjj/Environment_Monitor/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-green.svg)](https://www.st.com)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS%20v10.3.1-orange.svg)](https://www.freertos.org)
[![Hardware](https://img.shields.io/badge/PCB-2--Layer%20DRC%200%20Error-007ec6.svg)](./hardware/README.md)
[![IoT](https://img.shields.io/badge/IoT-ESP8266%20%2B%20MQTT-brightgreen.svg)]()
[![Compiler](https://img.shields.io/badge/Compiler-ARMCLANG%20(AC6)%200%20Warn-purple.svg)](https://developer.arm.com)

<p align="center">
  <img src="./hardware/pcb/pcb_3d_iso.jpg" alt="STM32 智能环境监测终端 v4.0 3D PCB 渲染图" width="820" />
</p>

> **项目定位**：一套从面包板裸机一路演进至 **FreeRTOS 多任务固件 + 物联网端云双向控制 + 自主双层 PCB 硬件设计** 的完整嵌入式工程项目。完整保留 `v1.0` → `v4.0` 四个演进分支，方便直观追踪每一阶段的架构取舍与排障实录：
> - **[`v1.0`](https://github.com/jvjjjj/Environment_Monitor/tree/v1.0)**（裸机驱动与总线复用）：软件模拟 I2C、开漏上拉阻抗匹配、OLED 1KB 显存双缓冲与 AHT20 温湿度采集。
> - **[`v2.0`](https://github.com/jvjjjj/Environment_Monitor/tree/v2.0)**（通信协议与上位机交互）：自主设计 9 字节定长二进制协议帧、定点化大端序传输与 Python 滑窗波形上位机。
> - **[`v3.0`](https://github.com/jvjjjj/Environment_Monitor/tree/v3.0)**（实时操作系统与双传感融合）：移植 FreeRTOS 抢占式内核、TIM4/SysTick 时基解耦、BMP280 双地址自适应探测与 64 位气压补偿。
> - **[`v4.0`](https://github.com/jvjjjj/Environment_Monitor/tree/v4.0) / [`master`](https://github.com/jvjjjj/Environment_Monitor)**（当前版本）：**物联网全栈、无锁高并发缓冲与立创 EDA 全板硬件设计**——集成 **512B SPSC 免锁环形队列**、**USART2 ORE 硬件防死锁**、**非阻塞 AT+MQTT 指数退避状态机**、**I2C 9 脉冲总线自愈**、**单串口 HIL 硬件在环网关 + Web 监控大屏**，以及通过 **DRC 0 错误 & SMT DFM 7/7 通过** 的自主双层 PCB 与完整原理图设计。

---

## 目录 (Table of Contents)

1. [硬件成果展示：双层 PCB 与全板原理图](#1-硬件成果展示双层-pcb-与全板原理图)
2. [演进全景与版本能力对比 (v1.0 ~ v4.0)](#2-演进全景与版本能力对比-v10--v40)
3. [FreeRTOS 四任务并发架构与无损共享机制](#3-freertos-四任务并发架构与无损共享机制)
4. [核心源码与工程亮点深度剖析](#4-核心源码与工程亮点深度剖析)
5. [快速上手：编译烧录与 HIL 端云联调](#5-快速上手编译烧录与-hil-端云联调)
6. [现场软硬件排障实录 (Troubleshooting)](#6-现场软硬件排障实录-troubleshooting)
7. [仓库目录结构与技术文档导航](#7-仓库目录结构与技术文档导航)

---

## 1. 硬件成果展示：双层 PCB 与全板原理图

硬件设计基于 **嘉立创 EDA 专业版** 完成，包含 7 大功能分区、66 颗器件（双路独立 `AMS1117-3.3`、Type-C 正反插、`CH340N`、`STM32F103C8T6`、`ESP-12F`、`AHT20`、`BMP280`、`OLED` 及声光报警回路），已通过 **原生 DRC `0 Fatal / 0 Warning`**、**PCB DFM 几何项 `0` 违规** 与 **SMT DFM `7/7` 全项通过**。

| 3D 正面俯视图（布局与分区） | 3D 背面视图（地平面与双层净空） | 2D 布线与覆铜全景（DRC 0 Error） |
| :---: | :---: | :---: |
| ![PCB 3D Top](./hardware/pcb/pcb_3d_top.jpg) | ![PCB 3D Bottom](./hardware/pcb/pcb_3d_bottom.jpg) | ![PCB 2D Overview](./hardware/pcb/pcb_2d_overview.png) |

### v4.0 全板原理图（7 大功能分区）

![STM32 智能环境监测终端 v4.0 原理图](./hardware/schematic/schematic_v4_0.png)

- **双轨独立供电抗欠压复位（BOR）**：Type-C `VBUS` 经 `1.1A PTC (F1)` + `SS34F (D1)` 防反接后分出两路独立 `AMS1117-3.3`——`U2` 专供主控与传感器（`+3V3`），`U4` 专供 `ESP-12F`（`+3V3_WIFI`）。Wi-Fi 端就近并联 `220μF` 低 ESR（`35mΩ`）钽电容 `C20` + `100nF` 瓷片电容 `C21`，吸收 PA 突发 `~300mA` 脉冲（瞬态跌落 `<80mV`）。
- **射频与时钟隔离**：`U5 (ESP-12F)` 天线贴向右板边且顶/底双层严格禁铺铜；`Y1 (8MHz)` 晶振做独立净空与包地孔环；`VDDA` 经 `600Ω@100MHz` 磁珠与数字轨隔离；双面大面积 GND 覆铜并辅以 100+ 颗 GND 缝合过孔。
- **高清图纸与 BOM**：矢量原理图 [SCH_Schematic3_v4_0.pdf](./hardware/schematic/SCH_Schematic3_v4_0.pdf) · 完整 BOM [BOM_STM32_Env_Monitor_v4_0.xlsx](./hardware/BOM_STM32_Env_Monitor_v4_0.xlsx) · 详见 [硬件设计说明](./hardware/README.md)。

### 引脚与外设资源映射

- **主控芯片**：`STM32F103C8T6`（ARM Cortex-M3 / 72MHz / 64KB Flash / 20KB SRAM）
- **I2C1 总线 (`PB6` SCL / `PB7` SDA)**：外挂 `4.7kΩ ±1%` 上拉，并联 `AHT20 (0x38)`、`BMP280 (0x76/0x77)` 与 `0.96 寸 OLED (0x3C)`。
- **USART1 (`PA9` TX / `PA10` RX, 115200 8-N-1)**：经 `CH340N`（串接 `1kΩ` 保护电阻）连接 PC，承载 9 字节二进制协议帧与 CLI 调试指令。
- **USART2 (`PA2` TX / `PA3` RX, 115200 8-N-1)**：连接 `ESP-12F (ESP8266)`，并同步引出 `1×4P` HIL 单串口仿真排针。
- **人机交互与调试**：`PA13/PA14`（SWD）、`PC13`（低有效心跳灯）、`PA0`（RC 硬件消抖按键）、`PB5`（`S8050 + 1N4148W` 有源蜂鸣器驱动）。

---

## 2. 演进全景与版本能力对比 (v1.0 ~ v4.0)

| 演进维度 | [v1.0 裸机基础版](https://github.com/jvjjjj/Environment_Monitor/tree/v1.0) | [v2.0 协议交互版](https://github.com/jvjjjj/Environment_Monitor/tree/v2.0) | [v3.0 RTOS 融合版](https://github.com/jvjjjj/Environment_Monitor/tree/v3.0) | **v4.0 软硬协同全栈版 (当前)** |
| :--- | :--- | :--- | :--- | :--- |
| **调度架构** | `while(1)` 单循环阻塞轮询 | 顺序采样 + 串口封包 | FreeRTOS 3 任务 (`xQueueReceive`) | **FreeRTOS 4 任务 + `xQueueOverwrite` / `xQueuePeek` 无损共享** |
| **传感器** | AHT20 温湿度 | AHT20 温湿度 | AHT20 + BMP280 (气压/海拔) | **AHT20 + BMP280 + 虚拟传感器桩（硬件缺失自动降级）** |
| **时基配置** | SysTick 供 `HAL_Delay` | SysTick 供 `HAL_Delay` | SysTick 供 RTOS + TIM4 供 HAL | **SysTick 供 RTOS + TIM4 供 HAL + `vTaskDelayUntil` 精确周期** |
| **本地交互** | OLED 1KB 双缓冲显存 | OLED + 上位机波形 | OLED 四行自诊断显示 | **OLED 双模监视器 + USART1 CLI 故障注入 + 滑动窗口统计** |
| **通信链路** | 内部 I2C 点阵数据 | 9 字节二进制帧 (USART1) | 9 字节二进制帧 (USART1) | **USART1 9 字节二进制帧 + USART2 ESP8266 AT+MQTT 双向遥测** |
| **缓冲与容错** | 软件 I2C 超时退出 | 帧头 + 累加和校验 | BMP280 双地址探测 + 掉线自愈 | **512B SPSC 无锁队列 + ORE 清除 + 9 脉冲 I2C 复位 + 指数退避** |
| **硬件设计** | 面包板杜邦线搭接 | 面包板 + CH340 模块 | 面包板多从机上拉优化 | **立创 EDA 7 分区原理图 + 66 器件 BOM + 双层 PCB (`DRC 0 Error`)** |

---

## 3. FreeRTOS 四任务并发架构与无损共享机制

系统在 [firmware/Core/Src/freertos.c](./firmware/Core/Src/freertos.c) 中创建 4 个协同任务，通过深度为 1 的队列 `q_env_data` 实现单生产者-多消费者无损数据广播，杜绝裸全局变量竞态：

```mermaid
flowchart LR
    subgraph Producers ["生产者 (AboveNormal / 1000ms)"]
        T1["Task_Sensor<br/>vTaskDelayUntil(1000ms)<br/>AHT20 + BMP280 / 虚拟桩"]
    end

    T1 -->|"xQueueOverwrite(&env)"| Q["q_env_data (深度=1)"]
    T1 -->|"EnvAnalyzer_Push()"| AN["滑动窗口统计分析器"]

    Q -->|"xQueuePeek (200ms)"| T2["Task_OLED (BelowNormal)<br/>双模屏幕刷新 + 网络状态"]
    Q -->|"xQueuePeek (1000ms)"| T3["Task_Comm (High)<br/>9字节二进制帧 + 50ms CLI轮询"]
    Q -->|"xQueuePeek (3000ms)"| T4["Task_IoT (Normal)<br/>非阻塞AT状态机 + MQTT推流"]

    ISR["USART2_IRQHandler<br/>RXNE入队 + ORE清除"] -->|"SPSC无锁环形缓冲(512B)"| T4
```

| 任务句柄 | 优先级 | 栈大小 (Words) | 执行周期 | 核心职责 |
| :--- | :---: | :---: | :---: | :--- |
| `Task_Comm` | `osPriorityHigh` | `256` (1KB) | `50ms` 步进 / `1000ms` 上传 | 处理 USART1 CLI 调试命令、翻转 `PC13` 心跳灯、发送 9 字节二进制协议帧 |
| `Task_Sensor` | `osPriorityAboveNormal` | `256` (1KB) | `1000ms` (`vTaskDelayUntil`) | 采集 AHT20 + BMP280（故障自动降级虚拟桩 + 9 脉冲自愈），更新滑窗统计 |
| `Task_IoT` | `osPriorityNormal` | `320` (1.25KB) | `3000ms` 遥测 / 退避重连 | 驱动 ESP8266 四阶段非阻塞状态机、JSON 转义发布 MQTT、断网指数退避 |
| `Task_OLED` | `osPriorityBelowNormal` | `256` (1KB) | `200ms` | 非破坏性读取最新环境帧与 `g_net_state`，刷新 128×64 SSD1306 双缓冲显存 |

---

## 4. 核心源码与工程亮点深度剖析

### 4.1 SPSC 免锁环形缓冲区与 USART2 ORE 防死锁 (`esp8266.c` / `stm32f1xx_it.c`)
- **Fast-In Slow-Out 分离**：`USART2_IRQHandler` 仅调用 `ESP8266_RxCallback()` 读取 `DR` 并写入 512 字节 `s_rx_buf`，单次中断执行 `<1μs`；`Task_IoT` 在任务上下文异步解析响应。
- **SPSC 免锁安全**：中断（生产者）仅写 `s_rx_head`，任务（消费者）仅写 `s_rx_tail`。Cortex-M3 下 16 位对齐读写具备指令级原子性，配合 `volatile` 实现无锁线程安全，无需关中断或 Mutex。
- **ORE 溢出防死锁**：115200bps 突发下行易触发硬件 Overrun (`ORE`)，若不清除将导致硬件永久关闭 `RXNE` 中断。[stm32f1xx_it.c](./firmware/Core/Src/stm32f1xx_it.c) 中显式执行 `__HAL_UART_CLEAR_OREFLAG(&huart2)` 实现自动自愈。

### 4.2 非阻塞 AT+MQTT 状态机、JSON 转义与指数退避重连 (`esp8266.c` / `freertos.c`)
- **20ms 步进让渡**：`ESP8266_SendCmd()` 每次等待循环调用 `vTaskDelay(pdMS_TO_TICKS(20))` 主动交出 CPU，不阻塞采样与刷新。
- **四阶段状态机与回显抑制**：握手成功即发 `ATE0` 关闭回显，依次推进 `WAIT AT` → `WIFI CON` → `MQTT CON` → `MQTT ONLINE`；自动对 `AT+MQTTPUB` 内的 JSON 双引号做转义（`"` → `\"`）。
- **指数退避容灾**：建连失败或连续 3 次发布失败进入 `NET_STATE_FAIL`，退避周期按 `1s → 2s → 4s → 8s → 16s → 30s` 翻倍，避免弱网雪崩重连。

### 4.3 双传感器融合、3 阶泰勒海拔换算与 9 脉冲总线自愈 (`bmp280.c` / `i2c.c`)
- **BMP280 双地址探测与 64-bit 补偿**：开机自动探测 `0x76` / `0x77` 并校验 Chip ID，按 Bosch 官方 64 位定点补偿算法消除温漂。
- **无 FPU 体积优化**：Cortex-M3 无硬件 FPU，调用 `powf()` 会引入约 `4.5KB` 软浮点库。[bmp280.c](./firmware/Core/Src/bmp280.c) 采用 3 阶泰勒多项式近似国际标准气压-海拔公式（0~3000m 误差 `<0.3m`），显著压缩 Flash 占用。
- **I2C1 9 脉冲自愈**：连续 3 次读取失败时，`I2C1_BusRecovery_9Pulse()` 临时将 `PB6/PB7` 切回开漏 GPIO，输出最多 9 个 SCL 脉冲释放被从机拉死的 SDA 并补发 `STOP`，随后重建硬件 I2C。

### 4.4 9 字节定长二进制协议帧、CLI 调试台与虚拟传感器桩 (`protocol.c` / `debug_console.c` / `virtual_sensor.c`)
- **二进制帧格式 (`115200 8-N-1`)**：`[0xAA][0x55][0x01][Temp_H][Temp_L][Humi_H][Humi_L][Checksum][0x0D]`，定点 ×10 大端序封装，相比纯文本节省近 50% 带宽。
- **CLI 实时故障注入**：通过 `USART1` 发送 `temp <val>`、`hum <val>`、`auto`、`read`、`stat`、`hist`、`proto on/off`、`help` 即可在线注入边界值与查询滑动窗口趋势（`Rising` / `Falling` / `Stable`）。
- **无硬件台架仿真**：在 [firmware/Core/Inc/main.h](./firmware/Core/Inc/main.h) 配置 `ENV_FORCE_VIRTUAL_SENSOR` 即可在缺少物理传感器时自动降级为虚拟传感桩，完整跑通端云链路。

---

## 5. 快速上手：编译烧录与 HIL 端云联调

### 5.1 固件编译与烧录（Keil MDK 5 / ARMCLANG AC6）
1. 打开工程 [firmware/MDK-ARM/new_Env_Monitor.uvprojx](./firmware/MDK-ARM/new_Env_Monitor.uvprojx)（编译器 **ARMCLANG V6.24**，`-Oz` 优化 + MicroLIB）。
2. 全量编译结果：**`0 Error(s), 0 Warning(s)`**（Code `26288 B` + RO-data `3168 B` + RW/ZI `13008 B`，稳控在 64KB Flash / 20KB SRAM 内）。
3. 通过 ST-Link V2（SWD）烧录生成的 `.hex` / `.axf` 固件至 `STM32F103C8T6`。

### 5.2 单串口 HIL 硬件在环与 Web 大屏联调
1. 安装 Python 依赖：
   ```bash
   pip install pyserial paho-mqtt
   ```
2. 修改 [host/virtual_esp8266_gateway.py](./host/virtual_esp8266_gateway.py) 中的 `SERIAL_PORT` 为本机串口号并启动虚拟网关：
   ```bash
   python host/virtual_esp8266_gateway.py
   ```
3. 浏览器直接打开 [host/dashboard.html](./host/dashboard.html)（基于 `MQTT.js` + `Chart.js` 直连 `broker.emqx.io`），即可实时查看温湿度曲线与告警状态，并反向向单片机下发控制指令。
4. 如需查看本地串口 9 字节二进制波形，可运行 [host/monitor_host.py](./host/monitor_host.py)（需额外安装 `matplotlib`）。

---

## 6. 现场软硬件排障实录 (Troubleshooting)

1. **ESP8266 联网瞬间触发主控欠压复位 (Brown-out Reset)**
   - **根因**：ESP8266 在 `AT+CWJAP` 阶段 PA 突发电流达 `~300mA`，单路 LDO 电压跌落近 `1V` 触发 STM32 BOR。
   - **解决**：硬件改用双路独立 `AMS1117-3.3` 分轨供电 + `220μF` 低 ESR 钽电容就近退耦，压降收敛至 `<80mV`。
2. **Keil 链接报 `L6047U` / Flash 体积超限**
   - **根因**：`bmp280.c` 调用 `<math.h>` 的 `powf()` 导致无 FPU 的 Cortex-M3 链接庞大软浮点数学库。
   - **解决**：改用 3 阶泰勒多项式替代 `powf()` 并启用 `-Oz` + MicroLIB，固件稳定在 `29.5 KB` Flash 内。
3. **FreeRTOS 新增第 4 个任务后静默无法启动**
   - **根因**：CubeMX 默认 `configTOTAL_HEAP_SIZE` 仅为 `4KB`，多任务与队列耗尽堆空间导致 `xTaskCreate` 失败。
   - **解决**：在 [firmware/Core/Inc/FreeRTOSConfig.h](./firmware/Core/Inc/FreeRTOSConfig.h) 中将堆扩大至 `8192` 字节。
4. **双层 PCB 缝合过孔失效与 Type-C 单面识别**
   - **根因**：批量放置缝合过孔后未赋予 `GND` 网络导致在双面地铜皮上反向“挖洞”；Type-C 16P 母座只连了单侧 `B6/B7` 导致反插不识别。
   - **解决**：112 颗缝合过孔全部绑定 `GND` 并重建覆铜，零过孔短接 `A6↔B6`、`A7↔B7`，最终实现原生 DRC `0` 错误。

---

## 7. 仓库目录结构与技术文档导航

```text
Environment_Monitor/
├── README.md                                  # 项目总览（当前文档）
├── LICENSE                                    # MIT 开源协议
├── firmware/                                  # STM32CubeMX + Keil MDK 5 (AC6) 完整固件工程
│   ├── Core/                                  # 应用源码与外设驱动 (freertos/esp8266/bmp280/aht20/i2c/protocol...)
│   ├── Drivers/                               # STM32F1xx HAL 库与 CMSIS 驱动
│   ├── Middlewares/Third_Party/FreeRTOS/      # FreeRTOS V10.3.1 内核源码
│   ├── MDK-ARM/                               # Keil MDK 5 工程文件 (new_Env_Monitor.uvprojx)
│   └── new_Env_Monitor.ioc                    # STM32CubeMX 配置文件
├── hardware/                                  # v4.0 硬件设计展示（不含 Gerber/.epro）
│   ├── README.md                              # 硬件架构与 DRC/DFM 验收说明
│   ├── BOM_STM32_Env_Monitor_v4_0.xlsx        # 66 颗器件完整物料清单
│   ├── schematic/                             # 高清矢量原理图 PDF 与全景 PNG
│   └── pcb/                                   # 2D 布局布线全景 + 3D 蓝板正/背/斜视图
├── host/                                      # 上位机与 HIL 硬件在环工具
│   ├── dashboard.html                         # Web MQTT 实时监控与远程控制大屏
│   ├── virtual_esp8266_gateway.py             # 单串口 HIL 虚拟 ESP8266 <-> MQTT 双向网关
│   └── monitor_host.py                        # PySerial + Matplotlib 本地二进制协议波形上位机
└── docs/                                      # 技术演进专栏与硬件从零设计教程
    ├── evolution/                             # v1.0 ~ v4.0 全栈演进实录与 v5.0 架构规划
    └── hardware-guide/                        # 嘉立创 EDA 原理图与 PCB 从零实战教程（含配图）
```

### 延伸技术专栏
- **系统演进实录**：[00 架构总览](./docs/evolution/00_系统演进全景路线与架构总览.md) · [01 v1.0 裸机总线](./docs/evolution/01_v1.0_裸机驱动与总线复用实录.md) · [02 v2.0 协议与上位机](./docs/evolution/02_v2.0_通信协议与上位机交互实录.md) · [03 v3.0 RTOS 融合](./docs/evolution/03_v3.0_实时操作系统与多传感器融合实录.md) · [04 v4.0 物联网全栈](./docs/evolution/04_v4.0_物联网全栈与高并发缓冲实录.md)
- **硬件实战教程**：[v4.0 原理图从零绘制教程](./docs/hardware-guide/v4.0立创EDA原理图从零绘制保姆级教程.md) · [v4.0 PCB 从零布局布线教程](./docs/hardware-guide/v4.0立创EDA_PCB从零布局布线保姆级教程.md)
