# APP/SRV Architecture for Automatic ECG Recording

本文档定义 `ecg_ble_pro` 项目后续 APP 层和 SRV 层的目标架构。当前 DRV/HAL 层主要承担硬件验证和平台适配，后续应尽量保持接口稳定；APP/SRV 层可以围绕真实产品逻辑重新整理。

## 1. 产品事实

本设备不是“手机通过 BLE 手动控制采样”的演示设备，而是一个可自主工作的心电记录设备。

真实主流程应是：

```text
开机初始化
  -> 进入 ECG 自动监测
  -> 无有效 ECG 且无 BLE 连接时进入低功耗监测
  -> 心电检测链路发现有效心电信号
  -> 从低功耗唤醒
  -> 自动开始记录并写入外部 Flash
  -> 信号结束、超时、异常或策略要求停止
  -> 停止记录并生成可查询文件
  -> BLE 提供状态查询、时间同步、文件管理、配置和导出能力
```

关键原则：

```text
BLE 是外部交互通道，不是设备主控制器。
设备应能在无手机连接时自主检测、自主记录、自主保护数据。
```

## 1.1 当前板级事实

当前产品板不是 demo 阶段的 `nrf52840wtkj/nrf52840`。产品板定义放在项目内：

```text
BOARD_ROOT = E:/project1/ECG_BLE_PRO/ecg_ble_pro
BOARD      = ecg_ble_pro/nrf52840
BOARD_DIR  = boards/wtkj/ecg_ble_pro
```

产品板设备树来源是：

```text
E:/project1/ECG_BLE_PRO/原理图/Netlist_蓝牙心电仪_1_2026-04-22.tel
```

当前关键硬件连接：

```text
ECG AFE LH001-91:
  schematic SPI1_* -> Zephyr spi3
  SCK  P0.05
  MOSI P0.06
  MISO P0.04
  CS   P0.07
  DRDY P0.27

MKDV1GCL-ABA SD NAND (SPI mode, sdmmc-disk):
  schematic SPI0_* -> Zephyr spi0
  SCK  P0.16
  MOSI P0.17
  MISO P0.15
  CS   P0.14

Motion sensor SPI bus:
  schematic SPI2_* -> Zephyr spi2
  SCK  P0.20
  MOSI P0.21
  MISO P0.19
  CS   P0.22
  INT1 P0.23

I2C sensor bus:
  schematic I2C0_* -> Zephyr i2c1
  SDA P0.28
  SCL P0.29

Other:
  LED0 P0.31 PWM3 channel 0
  LED1 P0.30 PWM3 channel 1
  BUTTON0 P1.00
  VIB0 P1.15
  UART0 TX/RX P1.03/P1.04
```

注意：原理图网络名里的 `SPI0`、`SPI1`、`I2C0` 不等于 Zephyr 设备实例名。nRF52840 的 `SPIM0/TWIM0`、`SPIM1/TWIM1` 存在实例冲突；因此产品板使用 `spi0 + i2c1 + spi2 + spi3` 的组合。APP/SRV/DRV 层不应依赖原理图网络名判断 Zephyr instance。

LH001-91 的 RESET、START、LO+、LO- 暂未在当前 netlist 中找到 MCU 连接，应在 HAL 中保持未连接状态，直到原理图确认有对应 MCU GPIO。

## 2. 分层职责

### ENT 层

职责：

- 系统入口。
- 调用 `app_init()`。
- 调用 `app_start()`。
- 主线程进入低功耗等待。

不负责业务判断、硬件细节或 BLE 协议。

### APP 层

APP 层是产品策略层，负责“设备应该做什么”。

适合放在 APP：

- 产品状态机。
- 自动记录策略。
- 低功耗策略。
- 是否允许进入记录。
- BLE 断开后是否继续记录。
- 无 ECG 信号、无 BLE 连接、无 USB 活动时是否进入低功耗。
- 存储满、低电量、文件错误等异常策略。
- SRV 事件到产品状态的转换。
- 外部命令到业务请求的转换。

不适合放在 APP：

- SPI/GPIO/PWM/Flash/BLE GATT 细节。
- ECG 数据包生产。
- FIFO 管理。
- 文件系统读写细节。
- BLE 响应帧字节拼装。

推荐 APP 状态：

```text
APP_STATE_BOOTING
APP_STATE_MONITORING
APP_STATE_LOW_POWER
APP_STATE_RECORDING
APP_STATE_FILE_READY
APP_STATE_CONNECTED
APP_STATE_ERROR
```

`CONNECTED` 不应是产品主状态的唯一轴。BLE 连接更适合作为一个并行标志：

```text
product_state = MONITORING / RECORDING / ERROR
ble_state     = DISCONNECTED / CONNECTED
power_state   = ACTIVE / IDLE / LOW_POWER
```

### SRV 层

SRV 层是设备能力层，负责“如何提供稳定能力”。

建议拆分为：

```text
svc_ecg_monitor
  持续监测心电链路
  判断有效心电信号出现/消失
  上报 SIGNAL_DETECTED / SIGNAL_LOST

svc_ecg_acq
  启动/停止采集
  响应 DRDY
  读取样本
  打包 ECG packet

svc_ecg_record
  管理记录会话
  创建文件
  写入 ECG packet
  停止并补写文件头
  上报 RECORD_STARTED / RECORD_STOPPED / RECORD_ERROR

svc_ecg_stream
  可选实时预览通道
  从 ECG packet 输出队列发送 BLE notify
  不参与自动记录决策

svc_ecg_protocol
  解析 BLE 命令
  打包 BLE 响应
  定义命令和响应格式

svc_ble
  广播、连接状态、收发通道
  不决定产品业务状态

svc_power
  汇总各服务的 busy/idle 状态
  执行低功耗进入/退出动作
  管理外设 suspend/resume 请求
  向 APP 上报 POWER_IDLE_READY / WAKEUP

svc_storage
  通用文件能力
  open/write/read/list/delete/status
```

当前代码里 `svc_ecg_acq` 同时负责采集、FIFO 输出、记录模式判断和写存储。后续应逐步拆开，避免一个服务知道太多业务方向。

### DRV 层

DRV 层是设备驱动层，负责“这个外部设备怎么用”。

适合放在 DRV：

- `drv_lh00191`: AFE 初始化、复位、配置采样率、读样本、读 lead-off 状态。
- `drv_led`: LED 设备模式控制。
- `drv_storage`: 存储设备能力封装。
- `drv_ble`: BLE 设备能力封装。
- `drv_board`: 板级设备初始化顺序。

DRV 不应决定“检测到心电后是否开始记录”。这是 APP/SRV 的产品逻辑。

### HAL 层

HAL 层是平台适配层，负责“Zephyr/NCS API 怎么调用”。

适合放在 HAL：

- GPIO。
- SPI。
- I2C。
- PWM。
- 文件系统/Flash/USB MSC 的平台适配。
- BLE 基础平台适配。

HAL 不应包含产品状态机。ECG GATT 服务目前在 `hal_ble_zephyr.c` 内，短期可接受；长期建议上移到 `svc_ecg_gatt` 或 `svc_ecg_protocol`。

## 3. 推荐事件模型

建议让 SRV 通过事件通知 APP，APP 做最终策略判断。

```c
typedef enum {
    APP_EVT_BLE_CONNECTED,
    APP_EVT_BLE_DISCONNECTED,
    APP_EVT_ECG_SIGNAL_DETECTED,
    APP_EVT_ECG_SIGNAL_LOST,
    APP_EVT_POWER_IDLE_READY,
    APP_EVT_WAKEUP,
    APP_EVT_RECORD_STARTED,
    APP_EVT_RECORD_STOPPED,
    APP_EVT_RECORD_ERROR,
    APP_EVT_STORAGE_LOW,
    APP_EVT_STORAGE_FULL,
    APP_EVT_CMD_RECEIVED,
} app_event_type_t;

typedef struct {
    app_event_type_t type;
    int err;
    uint32_t value;
    const void *payload;
    uint16_t payload_len;
} app_event_t;
```

推荐方向：

```text
SRV 检测事件
  -> APP 判断策略
  -> APP 调用 SRV 执行动作
  -> SRV 上报执行结果
```

例如自动记录：

```text
svc_ecg_monitor 检测到有效心电
  -> APP_EVT_ECG_SIGNAL_DETECTED
  -> APP 判断 storage/电量/当前状态
  -> svc_ecg_record_start()
  -> APP_EVT_RECORD_STARTED
```

这个模式比“SRV 直接开始记录”稍微多一步，但更适合产品扩展。以后加入低电量、存储保护、用户配置、导出占用等策略时，不需要改采集服务。

## 4. 低功耗设计

低功耗不是单个 `k_sleep()`，而是一套产品策略。APP 决定是否可以低功耗，SRV 负责让各能力进入 idle，DRV/HAL 执行具体外设动作。

### 4.1 当前工程现状

当前生成配置中已经有：

```text
CONFIG_TICKLESS_KERNEL=y
```

这说明内核可以在空闲时减少周期 tick，是低功耗的基础。

当前还没有启用：

```text
CONFIG_PM_DEVICE
```

因此外设级 suspend/resume 还没有系统化。后续如果要真正降低电流，应补齐设备电源管理能力，而不是只让线程阻塞等待。

### 4.2 推荐电源状态

```text
POWER_ACTIVE
  正在记录、正在实时预览、BLE 正在传输、USB MSC 活动、Flash 正在写入

POWER_IDLE
  无记录、无实时预览，但 BLE 可能连接或处于可发现状态

POWER_LOW_MONITOR
  无 BLE 连接、无 USB 活动、无正在记录文件
  ECG 前端只保留必要检测/中断能力
  MCU 主要等待 GPIO/RTC/BLE/USB 唤醒

POWER_SHIPPING 或 POWER_OFF_READY
  长期存放/运输状态，可关闭 BLE 广播和大多数外设
  需要按键、充电、USB 或专用唤醒源恢复
```

对当前需求，“没有检测到外部 ECG 信号且没有 BLE 设备连接”应进入 `POWER_LOW_MONITOR`，而不是停留在普通 monitoring active。

### 4.3 唤醒源

需要保留的唤醒源应由产品定义：

```text
ECG signal detect / DRDY GPIO
  检测到心电信号后唤醒并开始记录

BLE activity
  如果保持慢速 advertising，手机连接会唤醒
  如果完全停止 advertising，手机不能主动发现设备

USB attach
  插入 USB 后唤醒并允许 MSC 文件访问

RTC / periodic timer
  周期性短暂唤醒，做健康检查、慢速广播窗口或状态维护

Button / charger interrupt
  如果硬件后续支持，可作为人工唤醒或运输模式退出
```

### 4.4 BLE 低功耗取舍

无 BLE 连接时有两种策略：

```text
可连接低功耗：
  保持慢速 advertising
  手机随时可发现设备
  电流高于完全停止广播

深低功耗：
  停止 advertising
  只靠 ECG/按键/USB/RTC 唤醒
  手机不能随时发现设备
```

建议默认使用“慢速 advertising + ECG 低功耗监测”。只有在电池极低、长期无操作或进入运输模式时，才停止 advertising。

### 4.5 APP/SRV 分工

APP 层负责策略：

```text
当前是否正在记录？
是否有 BLE 连接？
是否允许手机继续发现设备？
是否有 USB MSC 活动？
存储是否正在写入？
电池电量是否允许保持 BLE 广播？
```

SRV 层负责执行准备：

```text
svc_ecg_monitor_prepare_low_power()
svc_ecg_acq_stop_or_arm_detect()
svc_ecg_record_flush()
svc_ble_set_advertising_mode(FAST / SLOW / OFF)
svc_storage_sync_and_idle()
svc_power_enter_low_monitor()
```

DRV/HAL 层负责具体动作：

```text
AFE 进入低功耗检测模式
SPI/I2C/PWM/外部 Flash 进入 idle 或 suspend
LED 关闭
USB 在无连接时关闭或挂起
日志后端降级或关闭阻塞输出
```

### 4.6 低功耗状态机建议

```text
MONITORING_ACTIVE
  no ECG signal
  no BLE connection
  no USB activity
  no pending storage write
    -> LOW_POWER_MONITOR

LOW_POWER_MONITOR
  ECG signal detected
    -> MONITORING_ACTIVE
    -> RECORDING

LOW_POWER_MONITOR
  BLE connected / USB attached / RTC maintenance wake
    -> MONITORING_ACTIVE or CONNECTED_IDLE

RECORDING
  never enter low power until file write is finalized

CONNECTED_IDLE
  keep BLE connection parameters low duty if possible
  do not start high-rate ECG sampling unless requested or signal detected
```

### 4.7 实现注意事项

- 记录文件未 finalize 前不能进入深低功耗。
- 外部 Flash 写入后要考虑 flush/sync，再允许掉电或深睡。
- RTT/UART 日志会影响功耗，量产低功耗配置应降低日志等级或关闭阻塞日志后端。
- 调试阶段当前应用侧使用 RTT 日志；如果 RTT Viewer 没有输出，先确认应用镜像 `.config` 中 `CONFIG_USE_SEGGER_RTT=y`、`CONFIG_RTT_CONSOLE=y`、`CONFIG_LOG_BACKEND_RTT=y`。MCUboot 日志可按需单独开启，但不应为了看应用日志长期增大 bootloader 体积。
- USB MSC 与低功耗天然冲突，USB attach 时应保持 active，detach 后再回低功耗。
- 如果 ECG 检测依赖 LH001-91 的专用低功耗检测模式，应在 `drv_lh00191` 暴露 `drv_afe_enter_detect_mode()` / `drv_afe_exit_detect_mode()` 一类接口。
- 如果 ECG 检测只能依赖连续采样算法，则低功耗收益会受限，需要用低采样率/间歇采样策略折中。

## 5. 数据路径

### 自动记录路径

```text
DRDY / 芯片检测事件
  -> drv_lh00191
  -> svc_ecg_monitor / svc_ecg_acq
  -> APP_EVT_ECG_SIGNAL_DETECTED
  -> APP 决策允许记录
  -> svc_ecg_record_start
  -> svc_ecg_acq 输出 ECG packet
  -> svc_ecg_record 写入文件
```

### 实时预览路径

```text
BLE 命令开启实时预览
  -> APP 允许预览
  -> svc_ecg_stream_start
  -> svc_ecg_acq 输出 ECG packet
  -> svc_ecg_stream
  -> svc_ble notify
```

实时预览和自动记录应尽量解耦。手机断开不应导致正在进行的本地记录丢失。

### 文件管理路径

```text
BLE 命令
  -> svc_ecg_protocol decode
  -> APP 判断当前状态是否允许
  -> svc_storage list/delete/status
  -> svc_ecg_protocol encode response
  -> svc_ble send response
```

APP 不直接拼响应字节；协议层负责帧格式。

## 6. 状态机建议

推荐 APP 主状态：

```text
BOOTING
  -> MONITORING

MONITORING
  -> LOW_POWER            on no ECG, no BLE connection, no USB activity
  -> RECORDING            on ECG_SIGNAL_DETECTED and policy allows
  -> ERROR                on fatal storage/hardware error

LOW_POWER
  -> MONITORING           on ECG wake / BLE wake / USB wake / RTC wake
  -> RECORDING            on ECG_SIGNAL_DETECTED and policy allows

RECORDING
  -> FILE_READY           on ECG_SIGNAL_LOST / timeout / manual stop
  -> ERROR                on record error

FILE_READY
  -> MONITORING           after file finalized

ERROR
  -> MONITORING           after recoverable error cleared
```

BLE 连接状态作为并行状态：

```text
DISCONNECTED
CONNECTED
```

这样可以避免“BLE 断开就把产品状态改成 IDLE”的问题。对自动记录设备来说，BLE 断开通常不应该停止本地记录。

## 7. 当前代码迁移建议

### 第一步：不动 DRV/HAL，建立事件接口

新增：

```text
src/00_common/app_event.h
src/02_app/app_event.c 或集成到 app_ecg_monitor.c
```

目标：

- APP 通过统一事件处理状态变化。
- BLE callback、ECG monitor callback、record callback 都转成 APP event。
- power idle/wakeup 也转成 APP event。

### 第二步：拆协议

新增：

```text
src/03_srv/svc_ecg_protocol.h
src/03_srv/svc_ecg_protocol.c
```

迁移内容：

- BLE 命令解析。
- `LIST_FILES` 响应包。
- `STORAGE_STATUS` 响应包。
- `DELETE_FILE` 响应包。

APP 只接收“命令含义”，不拼字节。

### 第三步：拆记录服务

新增：

```text
src/03_srv/svc_ecg_record.h
src/03_srv/svc_ecg_record.c
```

迁移内容：

- `svc_storage_start_recording()` 的 ECG 记录语义。
- ECG 文件头管理。
- ECG packet 写入。
- 停止记录和文件 finalize。

`svc_storage` 保持为通用存储能力，避免直接依赖 `ecg_pkt_t`。

### 第四步：拆监测和采集输出

目标：

- `svc_ecg_monitor` 负责“是否检测到有效 ECG”。
- `svc_ecg_acq` 负责“读样本和产包”。
- `svc_ecg_record`、`svc_ecg_stream` 负责消费 packet。

如果 LH001-91 后续提供专门的信号检测中断/寄存器，则该判断应从 `drv_lh00191` 暴露给 `svc_ecg_monitor`，而不是放进 APP。

### 第五步：增加低功耗服务

新增：

```text
src/03_srv/svc_power.h
src/03_srv/svc_power.c
```

迁移/新增内容：

- 判断各服务是否 idle。
- 切换 BLE advertising 快慢或关闭。
- 让 ECG 前端进入检测模式。
- 让存储、LED、USB 等外设进入 idle。
- 上报 `APP_EVT_POWER_IDLE_READY` 和 `APP_EVT_WAKEUP`。

## 8. 工程风险提醒

- 自动记录设备不能把“BLE 连接”作为是否工作的前提。
- 记录开始/停止要考虑掉电，文件头应能表示“未正常结束”的文件。
- 写 Flash 不应阻塞采样实时性太久，必要时记录线程和采集线程解耦。
- 存储满时应先保护已完成文件，再停止新记录。
- BLE 文件管理不能和正在写入的记录文件互相破坏。
- 后续如加入电池/电源管理，低电量策略应在 APP 层决策，执行由 SRV/DRV 完成。
- 低功耗策略不能破坏自动记录。ECG 唤醒必须比省电更优先。
- 如果要求手机随时可连接，就不能完全关闭 BLE advertising，只能切到慢速 advertising。

## 9. 近期推荐落点

当前最值得优先做：

```text
1. 建立 APP event 机制。
2. 把 BLE 命令解析/响应打包拆到 svc_ecg_protocol。
3. 把 ECG 记录语义从 svc_storage 拆到 svc_ecg_record。
4. 把 BLE 断开处理改成“不自动停止本地记录”。
5. 增加 svc_power 设计骨架，把 no ECG + no BLE connection 映射到 LOW_POWER。
```

这些步骤完成后，上层架构会从“BLE 手动测试壳”转向“自动记录产品架构”。
