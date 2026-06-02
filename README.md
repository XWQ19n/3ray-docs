# 3RAY 医疗设备文档

## 项目简介

ECG 蓝牙心电设备固件项目，基于 Nordic nRF52840 + nRF Connect SDK v3.2.4。

## 文档导航

| 文档 | 说明 |
|------|------|
| [BLE 通讯协议 v1.0](/ble_protocol_v1.0.md) | BLE 协议规范：UUID、GATT 服务、命令码、数据包格式、文件下载 |
| [应用层与服务层架构](/app_srv_architecture.md) | APP/SRV 层架构设计 |
| [nRF52840 开发文档](/nRF52840%20蓝牙心电设备开发文档.md) | 设备开发指南 |

## 快速开始

- **芯片:** nRF52840 (1MB Flash / 256KB RAM)
- **SDK:** nRF Connect SDK v3.2.4
- **RTOS:** Zephyr
- **目标板:** `ecg_ble_pro/nrf52840`
