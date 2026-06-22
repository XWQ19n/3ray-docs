# 3RAY 医疗设备 BLE 通讯协议 (v1.0)

## 目录

- [协议定位](#协议定位)
- [系统架构](#系统架构)
- [Part I — ECG 已实现协议](#part-i--ecg-已实现协议)
  - [设备信息](#设备信息)
  - [设备行为模型](#设备行为模型)
  - [UUID 方案](#uuid-方案)
  - [BLE 连接参数](#ble-连接参数)
  - [广播数据](#广播数据)
  - [GATT 服务总览](#gatt-服务总览)
  - [Service 1: Battery (0x180F)](#service-1-battery-0x180f)
  - [Service 2: Device Information (0x180A)](#service-2-device-information-0x180a)
  - [ECG 自定义服务](#ecg-自定义服务-dd0x00)
  - [控制命令](#控制命令-统一命名空间)
  - [Response 协议](#response-协议)
  - [时间同步](#时间同步)
  - [MTU 策略](#mtu-策略)
  - [SMP / FOTA](#smp--fota)
  - [代码架构](#代码架构)
- [Part II — 扩展设计 (SpO2 / 网关 / 云端)](#part-ii--扩展设计-spo2--网关--云端)
  - [SpO2 服务设计](#spo2-服务设计-dd0x02)
  - [智能床垫网关规范](#智能床垫网关规范)
  - [网关→云端协议](#网关云端协议)
  - [安全](#安全)
  - [带宽估算](#带宽估算)
  - [字节流封包格式](#字节流封包格式非-ble-场景)
  - [实施路线](#实施路线)


## 协议定位

本文档描述 **3RAY 系列医疗监测设备** 的 BLE 通讯协议，覆盖:

- **ECG 心电记录仪 (ER-001)** — ✅ 当前已实现
- **SpO2 血氧仪 (SR-001)** — 📋 设计规划
- **智能床垫网关 (MG-001)** — 📋 设计规划

**文档约定:**
- **Part I** 章节: 描述 ER-001 固件代码中实际存在的功能，与源码一一对应
- **Part II** 章节: 描述协议扩展设计，当前固件未实现
- 修改协议时，以固件代码为准；文档与代码不一致时，以代码为事实


## 系统架构

### 场景 A: 手机直连

```
[ECG 设备]  ←BLE Peripheral→ [手机 APP (Central)] → 云端
[SpO2 设备] ←BLE Peripheral→ [手机 APP (Central)] → 云端
```

### 场景 B: 网关模式 (与场景 A 互斥)

```
[ECG 设备 (Peripheral)]  ←BLE→ ┐
[SpO2 设备 (Peripheral)] ←BLE→ [床垫网关 (Central)] →WiFi/MQTT→ [云端] → [显示/告警]
[气压传感器 (内部)]       ←───→ ┘
```

> **关键约束:**
> - BLE 单连接: APP 直连和网关连接互斥，同一时刻只有一个 Central 连接设备
> - 每床配置: 1 个网关连接 1 个 ECG + 1 个 SpO2
> - 设备行为不变: 设备不区分连接的是 APP 还是网关，协议行为完全一致

### 当前 ECG 实现范围

| 项目 | 当前状态 |
|------|----------|
| 设备类型 | ECG 心电记录仪 (ER-001) |
| 数据流 | ECG 实时波形 BLE Notify |
| 控制 | APP → 设备 Write 命令 |
| 状态 | 导联脱落 bitmap Read/Notify |
| 响应 | 命令响应、文件列表、文件分片 Notify |
| 存储 | SD NAND 本地录制，BLE 文件下载 |
| FOTA | MCUmgr SMP over BLE，独立于业务协议 |


# Part I — ECG 已实现协议


## 设备信息

### ECG 设备 (ER-001)

| 项目 | 值 | 来源 |
|------|-----|------|
| BLE 广播名 | `3RAY-ER01-A001` | prj.conf `CONFIG_BT_DEVICE_NAME` |
| SN 序列号 | `3RAY-ER01-260509-A001` | app_config.h `APP_SERIAL_NUMBER` |
| 厂商 | `3RAY` | app_config.h `APP_MANUFACTURER` |
| 型号 | `ER-001` | app_config.h `APP_MODEL_NUMBER` |
| 固件版本 | `1.0.0` | app_config.h `APP_FW_VERSION` |
| 硬件版本 | `1.0` | app_config.h `APP_HW_VERSION` |

### 设备命名规则

```
格式: {公司}-{型号代码}-{批次+流水}
ECG:  3RAY-ER01-A001    (ER = ECG Recorder)
SpO2: 3RAY-SR01-A001    (SR = SpO2 Recorder)
网关: 3RAY-MG01-A001    (MG = Mattress Gateway)

SN 完整格式: {公司}-{型号}-{日期}-{批次+流水}
例: 3RAY-ER01-260509-A001
```


## 设备行为模型

**核心理念: 自主监测 + BLE 辅助**

**AFE 当前配置:** PGA=1 (干电极手持场景) | VREF=2.5V | RLD 使能 (CHOP=Fmodclk/32, REF=AVDD/2) | 默认采样率 250Hz

```
开机
  → 初始化 AFE / SD NAND / BLE
  → 自动进入信号监测 (AFE 持续采样)
  → QRS R 波自适应阈值检测 (替代旧峰峰值判定)
  → 检测到有效信号 (连续确认)
    → 在 SD NAND 创建记录文件
    → 持续写入数据 (经 DC Blocker 处理, 保留诊断级原始数据)
    → 同时: 若 Central 已开启实时同步 → BLE 推送
    → 信号丢失宽限期 5 秒 → 超时结束本次记录, 关闭文件
    → 下次检测到有效信号 → 重新创建新文件
  → 导联状态变化 → INST 封闭 400ms (输出零 + DC Blocker 重置)
  → BLE 连接
    → 连接后 500ms: MTU 协商 + 连接参数更新
    → 连接后 600ms: 2M PHY 更新
    → 自动同步时间 (无需用户操作)
    → 提供实时同步 / 文件管理
```

> **关键规则:**
> - 录制完全自主，不依赖 BLE 连接
> - BLE 连接断开不影响正在进行的录制
> - 同一检测事件 = 一个文件 (5 秒无信号自动分段)
> - 存储管理: 单次 ≤ 24h, 总量 ≤ 30h, ≤ 10 文件, FIFO 自动覆盖最早文件
> - 设备端滤波: 仅 DC Blocker (τ=3.2s), Notch/LP 留给上位机显示侧


## UUID 方案

### UUID 结构

128-bit UUID 模板 (LE byte order):

```
0xEE, 0xEE, CC, 0x00, DD, 0x00, 0x10, 0x00, 0x80, 0x00, 0x00, 0x80, 0x5F, 0x9B, 0x34, 0xFB
                   ^^          ^^
                   CC=特征类型   DD=设备类型
```

UUID 字符串形式: `FB349B5F-8000-0010-DD00-00CCEEEE`

### 设备类型 (DD 字节)

| 设备类型 | DD | Model Number | 说明 |
|---------|-----|-------------|------|
| ECG | `0x00` | `ER-001` | ✅ 现有固件，UUID 不变 |
| SpO2 | `0x02` | `SR-001` | 📋 新设备 |
| 体温 | `0x03` | `TR-001` | 📋 预留 |
| 网关 | — | `MG-001` | 网关是 Central，不暴露自定义服务 |

### 特征类型 (CC 字节)

| CC | 功能 | 属性 |
|----|------|------|
| `0x01` | 服务声明 | Primary Service |
| `0x02` | 数据流 | Notify |
| `0x03` | 控制命令 | Write (No Response) |
| `0x04` | 状态 | Read + Notify |
| `0x05` | 响应 | Notify |

### UUID 示例

**ECG (现有, DD=0x00):**
```c
// Service
0xEE, 0xEE, 0x01, 0x00, 0x00, 0x00, 0x10, 0x00, 0x80, 0x00, 0x00, 0x80, 0x5F, 0x9B, 0x34, 0xFB
// Data (CC=0x02)
0xEE, 0xEE, 0x02, 0x00, 0x00, 0x00, 0x10, 0x00, 0x80, 0x00, 0x00, 0x80, 0x5F, 0x9B, 0x34, 0xFB
```

**SpO2 (📋 DD=0x02):**
```c
// Service
0xEE, 0xEE, 0x01, 0x00, 0x02, 0x00, 0x10, 0x00, 0x80, 0x00, 0x00, 0x80, 0x5F, 0x9B, 0x34, 0xFB
// Data (CC=0x02)
0xEE, 0xEE, 0x02, 0x00, 0x02, 0x00, 0x10, 0x00, 0x80, 0x00, 0x00, 0x80, 0x5F, 0x9B, 0x34, 0xFB
```

> **向后兼容:** ECG 设备 UUID 字节 4 为 `0x00` (DD=0x00)，现有固件无需任何改动。


## BLE 连接参数

> **核心参数速查:** MTU **247** | 连接间隔 **15-125ms** (手机协商) | PHY **2M** | 广播间隔 **100-200ms**

| 参数 | 值 | 说明 |
|------|-----|------|
| 广播间隔 | 100-200ms | 固定，不切换 |
| 初始连接间隔 | 20-125ms | prj.conf `PERIPHERAL_PREF_MIN/MAX_INT` |
| 协商后连接间隔 | 15-125ms | 连接后 500ms 主动协商, 最终由手机决定 |
| Slave Latency | 0 | 不跳过 |
| Supervision Timeout | 4s | |
| MTU | 247 (协商后) | 数据流 + 文件下载 |
| PHY | 2M (协商后) | 连接后 600ms 主动请求, 提升吞吐 |
| 连接后时序 | +500ms MTU + 参数更新, +600ms 2M PHY | 顺序发起避免冲突 |


## 广播数据

**Advertising Data (ad[]):**

| 字段 | 大小 | 内容 |
|------|------|------|
| Flags | 3B | General Discoverable + BLE Only |
| 设备服务 UUID128 | 18B | ECG 服务 UUID |
| BAS UUID16 | 4B | 0x180F (Battery Service) |
| **合计** | **25B** | ≤ 31B 限制 ✅ |

**Scan Response Data (sd[]):**

| 字段 | 大小 | 内容 |
|------|------|------|
| Complete Name | 15B | `3RAY-ER01-A001` |
| **合计** | **15B** | ≤ 31B 限制 ✅ |

> SMP UUID 不放广播数据，连接后通过 GATT discovery 发现。


## GATT 服务总览

每个医疗设备 (Peripheral) 暴露 4 个 GATT 服务:

| # | 服务 | UUID | 类型 | 说明 |
|---|------|------|------|------|
| 1 | Battery Service | 0x180F | SIG 标准 | 电量查询/通知 |
| 2 | Device Information | 0x180A | SIG 标准 | 设备信息只读，Model Number 区分设备类型 |
| 3 | 设备医疗服务 | 自定义 128-bit (DD 不同) | 自定义 | Data / Control / Status / Response |
| 4 | SMP Service | MCUmgr 自动注册 | MCUmgr | FOTA 固件升级 |

**设计原则:**
- 标准服务 (BAS/DIS) 使用 SIG UUID
- 每个设备类型 1 个自定义医疗服务，4 个特征值 (Data/Control/Status/Response)
- SMP Service 独立于业务协议
- APP/网关通过 DIS Model Number 识别设备类型，统一 discovery 流程

### Central 发现流程 (APP 或网关通用)

```
1. 扫描广播 → 匹配设备名 "3RAY-*"
2. 连接 → GATT discovery
3. 读 DIS Model Number → 确定设备类型 (ER-001 / SR-001)
4. 按设备类型订阅 Data / Status / Response 的 CCC
5. 发送 0x13 (时间同步)
6. 可选: 发送 0x14 (查询设备能力, 预留)
7. 可选: 发送 0x15 (标识 Central 类型, 预留)
8. 发送 0x01 (开始实时同步)
```


## Service 1: Battery (0x180F)

| Characteristic | UUID | 属性 | 数据格式 | 说明 |
|---|---|---|---|---|
| Battery Level | 0x2A19 | Read + Notify | uint8 (0-100%) | 每 10s 自动更新 |


## Service 2: Device Information (0x180A)

| Characteristic | UUID | 属性 | 内容 |
|---|---|---|---|
| Manufacturer Name | 0x2A29 | Read | "3RAY" |
| Model Number | 0x2A24 | Read | "ER-001" |
| Serial Number | 0x2A25 | Read | "3RAY-ER01-..." |
| Hardware Revision | 0x2A27 | Read | "1.0" |
| Firmware Revision | 0x2A26 | Read | "1.0.0" |


## ECG 自定义服务 (DD=0x00)

4 个特征值:

| Char | CC | 属性 | 数据方向 | 说明 |
|---|---|---|---|---|
| ECG Data | 0x02 | Notify | Device → Central | 实时 ECG 波形 |
| ECG Control | 0x03 | Write (No Resp) | Central → Device | 控制命令 |
| Lead Status | 0x04 | Read + Notify | Device → Central | 导联脱落 bitmap |
| ECG Response | 0x05 | Notify | Device → Central | 命令响应 |

### GATT Attribute 索引

```
[0]  PRIMARY_SERVICE
[1]  ECG Data     - Characteristic Declaration
[2]  ECG Data     - Characteristic Value   ← notify 目标
[3]  ECG Data     - CCC Descriptor
[4]  ECG Control  - Characteristic Declaration
[5]  ECG Control  - Characteristic Value
[6]  Lead Status  - Characteristic Declaration
[7]  Lead Status  - Characteristic Value   ← notify 目标
[8]  Lead Status  - CCC Descriptor
[9]  ECG Response - Characteristic Declaration
[10] ECG Response - Characteristic Value   ← notify 目标
[11] ECG Response - CCC Descriptor
```

### ECG Data 包格式

> **包大小: 62 字节** = 2B 序号 + 60B 样点 (20 × 3B int24 LE)

| Offset | Size | Field | 编码 |
|--------|------|-------|------|
| 0 | 2B | 包序号 | uint16 LE，自动回绕 |
| 2 | 60B | ECG 样点 | 20 × 3B，int24 LE (二进制补码) |

**数据包时序 (默认 250Hz):**
- 250 Hz (默认): 80ms/包 = 12.5 包/秒，~775 B/s
- 500 Hz: 40ms/包 = 25 包/秒，~1550 B/s

**ADC → mV 换算 (PGA=1):**
- `mV = raw_counts × 2500.0 / (1 × 2^23)` ≈ 0.000298 mV/LSB

**设备端数字滤波:**
- 仅 DC Blocker (τ=3.2s, fc≈0.05Hz): 去除 DC 偏移, 保留诊断级波形
- 50Hz 陷波和 40Hz 低通已禁用, 留给上位机显示侧处理
- QRS R 波自适应阈值检测 (信号质量判定, 不影响数据内容)

### Lead Status

uint8 bitmap: `bit[0]=AIN0 脱落`, `bit[1]=AIN1 脱落`。状态变化时自动 Notify。


## 控制命令 (统一命名空间)

APP/网关通过 Control 特征值写入命令。格式: `[cmd: uint8][param...]`

### 命令码分配

```
范围         归属         说明
0x00        共享         取消操作
0x01-0x02   共享         实时同步 开/关
0x10        共享         设置采样率
0x11        共享         复位传感器
0x12        共享         模拟模式 (已弃用)
0x13        共享         时间同步
0x14        共享         查询设备能力
0x15        共享         标识 Central 类型
0x20-0x21   共享         文件管理 (列表/下载)
0x22        共享         删除文件
0x23        共享         断点续传下载
0x30-0x3F   ECG 专属    导联配置等
0x40-0x4F   SpO2 专属   测量模式、PPG 波形等
0x50-0x5F   体温 专属   预留
```

### 共享命令详表

| Code | 命令 | 参数 | 实现状态 |
|------|------|------|----------|
| 0x00 | 取消操作 | 无 | ✅ 中断当前文件下载 |
| 0x01 | 开始同步 | 无 | ✅ 开始实时数据推送 |
| 0x02 | 停止同步 | 无 | ✅ 停止推送，不影响录制 |
| 0x10 | 设置采样率 | `[rate]` | ✅ ECG: 0x00=250Hz, 0x01=500Hz |
| 0x11 | 复位传感器 | 无 | ✅ 复位 AFE |
| 0x12 | 模拟模式 | 无 | ❌ 已弃用 (仅打日志) |
| 0x13 | 时间同步 | `[YY][MM][DD][HH][MM][SS]` BCD | ✅ 连接后自动发送 |
| 0x14 | 查询能力 | 无 | 📋 预留 |
| 0x15 | 标识 Central | `[type]` | 📋 预留 |
| 0x20 | 文件列表 | 无 | ✅ 返回录制文件列表 |
| 0x21 | 下载文件 | `[name_len][name]` | ✅ 返回文件分片 |
| 0x22 | 删除文件 | `[name_len][name]` | 📋 预留 — 设备自动 FIFO 覆盖 |
| 0x23 | 断点续传 | `[offset:u32LE][name_len][name]` | ✅ 从指定偏移续传 |
| 0x24 | 存储状态 | 无 | 📋 预留 |

### ECG 专属命令 (0x30-0x3F)

| Code | 命令 | 参数 | 说明 |
|------|------|------|------|
| 0x30 | 设置导联配置 | `[config_bitmap]` | 配置活跃导联 |
| 0x31 | 查询电极阻抗 | 无 | 测量电极阻抗 |

### SpO2 专属命令 (0x40-0x4F)

> 📋 **规划中** — 当前固件未实现

| Code | 命令 | 参数 | 说明 |
|------|------|------|------|
| 0x40 | 设置测量模式 | `[mode]` | 0x00=单次, 0x01=连续 |
| 0x41 | PPG 波形开关 | `[enable]` | 0x01=启用波形流 |
| 0x42 | 设置平均时间 | `[seconds]` | SpO2 平均窗口 2-16s |
| 0x43 | 设置 LED 电流 | `[red_mA][ir_mA]` | 校准 LED 强度 |


## Response 协议

通过 Response 特征值 (CC=0x05) 以 BLE Notify 发送。

**格式:** `[cmd: uint8][status: uint8][payload...]`

### 状态码

| Code | 含义 | 实现状态 |
|------|------|----------|
| 0x00 | 成功 | ✅ `ECG_RESP_OK` |
| 0x01 | 失败 (通用) | ✅ `ECG_RESP_FAIL` |
| 0x02 | 进行中 | ✅ `ECG_RESP_IN_PROGRESS` |
| 0x03 | 命令不支持 | 📋 预留 |
| 0x04 | 参数无效 | 📋 预留 |
| 0x05 | 忙 | 📋 预留 |
| 0x06 | 存储满 | 📋 预留 |
| 0xFF | 错误 (文件下载) | ✅ 下载失败时使用 |

### 文件列表响应 (cmd=0x20)

> **单包容量:** MTU=247, 有效载荷 244B, 每个文件条目 23B, 单包最多 **10 个文件**

```
[0x20][status][total:u16LE][chunk_seq:u16LE][chunk_total:u16LE]
  [entry1: name_len(u8) + name(string) + size(u32LE)]
  ...

头部: 8 字节
文件名格式: ECG_YYYYMMDD_HHMMSS (固定 18 字节)
每个 entry: 1 + 18 + 4 = 23 字节
```

### 文件下载响应 (cmd=0x21)

> **每包有效数据: 230 字节** (MTU 247 - 3 ATT - 12 header - 2 CRC)

```
[0x21][status][file_seq:u16LE][offset:u32LE][total_size:u32LE][chunk_data...][CRC16:u16LE]
头部: 12 字节, chunk_data: ≤230 字节, CRC16: 2 字节
status: 0x00=数据分片, 0x01=最后一包, 0xFF=错误
```

**CRC-16 校验:**
- 算法: CRC-16/CCITT (多项式 0x1021, 初值 0xFFFF)
- 覆盖范围: `[cmd][status][seq:2][offset:4][total:4][data...]`，不含 CRC 自身
- APP 通过 CRC-16 校验每包完整性，丢包可通过 0x23 断点续传恢复

**传输可靠性:**
- 使用 `bt_gatt_notify()` 单向发送，不注册完成回调
- 传输速率: 25~58 KB/s (取决于连接间隔 15-100ms)

### 断点续传 (cmd=0x23)

**请求:**
```
[0x23][offset:u32LE][name_len:u8][name:string]
  offset: 已接收的字节偏移 (跳过文件头 16 字节后的数据偏移)
```

**响应:** 与 0x21 下载响应格式相同，offset 字段从请求值开始

**流程:**
1. APP 发送 0x21 下载文件
2. 传输中断 (BLE 断连 / 设备重启等)
3. APP 记录最后成功接收的 offset
4. 重新连接后发送 0x23，携带 offset 和文件名
5. 设备打开文件 → seek 到 offset → 从断点继续发送
6. APP 通过 CRC-16 校验每包完整性

### 设备能力响应 (cmd=0x14)

> 📋 **预留** — 当前未实现

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1B | 设备类型 (0x01=ECG, 0x02=SpO2, 0x03=体温) |
| 1 | 1B | 协议版本 major |
| 2 | 1B | 协议版本 minor |
| 3 | 1B | 能力标志: bit[0]=流式传输, bit[1]=文件存储, bit[2]=文件下载, bit[3]=模拟模式, bit[4]=波形模式, bit[5]=本地录制 |
| 4 | 2B | 最大采样率 (uint16 LE, Hz) |
| 6 | 1B | 数据通道数 |
| 7 | 1B | 采样精度 (bits) |
| 8 | 2B | 数据包大小 (uint16 LE) |
| 10 | 2B | 最大录制时长 (uint16 LE, 小时) |
| 12 | 1B | 最大文件数 |
| 13+ | var | 设备专属能力字节 |

### 存储状态响应 (cmd=0x24)

> 📋 **预留** — 当前未实现

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4B | 总容量 (uint32 LE, bytes) |
| 4 | 4B | 可用空间 (uint32 LE, bytes) |
| 8 | 2B | 文件数量 (uint16 LE) |
| 10 | 1B | 存储状态 (0x00=正常, 0x01=降级, 0x02=满, 0x03=错误) |


## 时间同步

- BLE 连接建立后，Central 自动发送 **0x13** 命令
- 格式: BCD `[YY][MM][DD][HH][MM][SS]`（年=2000+YY 两位；每字节是 BCD 不是二进制，如 26→0x26）
- 设备更新**内部时间**（基于内核 uptime 走时，CPU 休眠也推进，无 RTC、零额外功耗；掉电不保持，每次连接重发即可），用于文件命名和时间戳
- 网关模式: 网关通过 NTP 维护时间，同步给所有连接的设备（格式不变，0x13 + 6 BCD）


## MTU 策略

| 配置 | 值 | 说明 |
|------|-----|------|
| BT_L2CAP_TX_MTU | 247 | BLE 4.2 最大值 |
| BT_BUF_ACL_TX_SIZE | 251 | TX 缓冲区 |
| BT_BUF_ACL_RX_SIZE | 251 | RX 缓冲区 |
| BT_CTLR_DATA_LENGTH_MAX | 251 | Controller 数据长度 |

连接后 500ms 自动发起 MTU 交换。


## SMP / FOTA

| 项目 | 说明 |
|------|------|
| UUID | `da2e7828-fbce-4e01-ae9e-261174997c48` |
| 注册方式 | MCUmgr 自动注册 |
| 传输协议 | MCUmgr SMP over BLE |

> SMP Service **独立于业务协议**。网关可中继副设备 SMP Service，透传 MCUmgr DFU 数据。


## 代码架构

```
app_config.h          — 常量、UUID、命令码、包格式
  ↓
hal_ble.h / .c        — HAL BLE 抽象 + GATT 服务定义 + 广播
  ↓
drv_ble.h / .c        — DRV 透传
  ↓
svc_ecg_ble.c         — BLE TX 线程 (FIFO → notify)
svc_ecg_acq.c         — 采集线程 + 导联脱落 + 有效信号检测
svc_storage.c         — 文件管理
  ↓
app_ecg_monitor.c     — APP 状态机
```


# Part II — 扩展设计 (SpO2 / 网关 / 云端)

> 📋 以下内容为协议扩展设计，当前固件均未实现。仅作设计参考。


## SpO2 服务设计 (DD=0x02)

4 个特征值 (与 ECG 相同结构):

| Char | CC | 属性 | 数据方向 | 说明 |
|---|---|---|---|---|
| SpO2 Data | 0x02 | Notify | Device → Central | 血氧测量 / PPG 波形 |
| SpO2 Control | 0x03 | Write (No Resp) | Central → Device | 控制命令 |
| SpO2 Status | 0x04 | Read + Notify | Device → Central | 探头/信号状态 |
| SpO2 Response | 0x05 | Notify | Device → Central | 命令响应 |

### SpO2 Data 包格式

**模式 1: 测量模式 (默认, 14 字节)**

| Offset | Size | Field | 说明 |
|--------|------|-------|------|
| 0 | 2B | 包序号 | uint16 LE |
| 2 | 1B | 测量标志 | bit[0]=SpO2有效, bit[1]=脉率有效, bit[2]=信号质量有效, bit[3]=灌注指数有效 |
| 3 | 2B | SpO2 值 | uint16 LE, 百分比×100 (如 9850 = 98.50%) |
| 5 | 2B | 脉率 | uint16 LE, BPM×10 (如 720 = 72.0 BPM) |
| 7 | 1B | 信号质量 | uint8, 0-100% |
| 8 | 2B | 灌注指数 | uint16 LE, 0-20.00×100 |
| 10 | 4B | 最新 PPG 采样 | int32 LE |

发送频率: 1-2 Hz。

**模式 2: PPG 波形模式 (62 字节)**

| Offset | Size | Field | 说明 |
|--------|------|-------|------|
| 0 | 2B | 包序号 | uint16 LE |
| 2 | 60B | PPG 样点 | 20 × 3B，int24 LE |

通过命令 0x41 启用。发送频率: 50-100 SPS。
APP/网关通过包大小区分: 14B = 测量, 62B = 波形。

### SpO2 Status

uint8 bitmap: `bit[0]=探头脱落`, `bit[1]=手指离开`, `bit[2]=信号弱`, `bit[3]=环境光干扰`, `bit[4]=录制中`

### SpO2 设备信息 (SR-001)

| 项目 | 值 |
|------|-----|
| BLE 广播名 | `3RAY-SR01-A001` |
| 型号 | `SR-001` |
| 厂商 | `3RAY` |


## 智能床垫网关规范

### 网关角色

- BLE Central: 连接 ECG + SpO2 两个 Peripheral
- WiFi Client: 通过 MQTT 上报数据到云端
- 气压传感器: 检测人在床上/离床/体动

### 硬件建议

| 方案 | BLE Central | WiFi | 说明 |
|------|------------|------|------|
| ESP32 单芯片 | 内置 | 内置 | 最简方案，开发快 |
| nRF52840 + ESP32-C3 | 内置 | UART 外挂 | Nordic BLE 栈更成熟 |
| nRF5340 + WiFi 模块 | 双核 | 外挂 | 高性能方案 |

### 网关连接流程

```
1. 开机 → WiFi 连接 AP → NTP 校时
2. BLE 扫描 → 匹配已配对设备 (设备名 "3RAY-*")
3. 连接设备 1 (ECG):
   - GATT discovery → 读 DIS Model Number
   - 订阅 Data / Status / Response CCC
   - 发送 0x15(0x02) + 0x13(时间) + 0x01(开始同步)
4. 连接设备 2 (SpO2): 同上
5. 启动气压传感器采样
6. 开始数据转发
```

断连重试: 5s → 30s → 60s 递增。

### 网关转发帧 (仅 WiFi→云链路)

网关不解析医疗数据，只加转发头:

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1B | 帧版本 (0x01) |
| 1 | 1B | 帧类型: 0x01=数据, 0x02=状态, 0x03=响应, 0x04=网关事件 |
| 2 | 1B | 设备槽位: 0x01=槽1, 0x02=槽2, 0xFF=网关内部 |
| 3 | 4B | 网关时间戳 (uint32 LE, 秒, 基于 2000-01-01) |
| 7 | 2B | 原始 BLE payload 长度 (uint16 LE) |
| 9 | var | 原始 BLE payload (设备通知的完整数据) |

### 气压/在床事件 (帧类型 0x04)

| Offset | Size | Field |
|--------|------|-------|
| 0-7 | — | 转发头, slot=0xFF |
| 8 | 1B | 事件类型: 0x01=人在床上, 0x02=离床, 0x03=体动 |
| 9+ | var | 事件数据 (体重估算、区域位图、持续时间等) |

### Session 管理

```
Session 生命周期:
1. 开始: 网关检测到人在床上 → 生成 UUID v4 作为 session_id
2. 记录: 所有转发帧携带 session_id
3. 结束: 离床 > 5 分钟 或 两个设备断连 > 10 分钟
4. 上报: session 开始/结束事件发送到云端
```

Session 元数据: session_id, 床位编号, 开始/结束时间, 连接设备列表。


## 网关→云端协议

### 传输: MQTT over TLS

| 参数 | 值 |
|------|-----|
| 端口 | 8883 (TLS) |
| Client ID | 网关序列号 |
| QoS | 1 (至少一次) |
| Keep Alive | 60s |

### Topic 结构

```
3ray/medical/{gateway_sn}/session/{session_id}/event       — Session 事件
3ray/medical/{gateway_sn}/device/{device_sn}/data          — 设备数据
3ray/medical/{gateway_sn}/device/{device_sn}/status        — 设备状态
3ray/medical/{gateway_sn}/gateway/event                    — 网关事件 (在床/离床)
3ray/medical/{gateway_sn}/telemetry                        — 网关健康 (每 60s)
```

### 消息格式: CBOR

```json
{
  "ver": 1,
  "ts": 1715548800,
  "sid": "session-uuid",
  "gwid": "3RAY-MG01-A001",
  "devsn": "3RAY-ER01-...",
  "type": 2,
  "seq": 12345,
  "payload": {
    "ble_seq": 42,
    "data": "<原始BLE数据>",
    "data_len": 62
  }
}
```

type 值: 1=session事件, 2=设备数据, 3=设备状态, 4=网关事件, 5=遥测

### 离线缓冲

WiFi 断开时数据写入本地存储 (建议 64MB)，恢复后按序上传。
每条记录含 CRC-32 校验，断电恢复时跳过损坏记录。


## 安全

**BLE 层:**
- BLE Secure Connections (LESC) 配对
- AES-CCM 加密
- 随机可解析私有地址 (RPA)

**云端:**
- TLS 1.2+ MQTT 连接
- X.509 客户端证书认证
- 网关只能发布到自己的 topic 层级


## 带宽估算

| 数据源 | 包大小 | 包/秒 | 带宽 |
|-------|--------|-------|------|
| ECG 250Hz | 62B | 12.5 | 775 B/s |
| SpO2 测量 | 14B | 1 | 14 B/s |
| 网关转发开销 | ~9B | — | ~120 B/s |
| **每床总计** | | | **~1 KB/s** |

24 小时 session ≈ 100 MB 数据。


## 字节流封包格式 (非 BLE 场景)

> BLE ATT Notification 是完整帧，不需要应用层同步头。以下格式仅在网关将数据合并到 TCP/UDP 字节流时使用。

| Offset | Size | Field |
|--------|------|-------|
| 0 | 2B | 帧头 (0xFF 0xFF) |
| 2 | 1B | 数据长度 (uint8) |
| 3 | var | 数据区 (与 BLE payload 内容一致) |

0xFF 转义: 数据区内 `0xFF 0xFF` → 第二个替换为 `0xFE`，接收端逆替换。


## 实施路线

| Phase | 内容 | 状态 |
|-------|------|------|
| 1 | 协议文档 (当前) | ✅ 完成 |
| 2 | ECG 可选增强 (0x14/0x15/0x22/0x24) | 📋 规划 |
| 3 | MTU 调整 (prj.conf 65→247) | 📋 规划 |
| 4 | SpO2 固件 (新代码库，相同架构) | 📋 规划 |
| 5 | 网关固件 (BLE Central + MQTT + 气压) | 📋 规划 |
| 6 | 云端 (MQTT broker + 时序数据库 + REST API) | 📋 规划 |
