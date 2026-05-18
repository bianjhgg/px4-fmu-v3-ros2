# PX4 FMUv3 固件 — ROS2 适配版

## 版本信息
- **固件版本**：v1.14.3
- **基于**：PX4-Autopilot v1.14.3 稳定版
- **编译目标**：`px4_fmu-v3_default`
- **ROS2 通信接口**：uXRCE-DDS（Micro-XRCE-DDS 客户端）

## 适用硬件
- Pixhawk 2 (CUAV v2 / v3)
- Pixfalcon
- mRo Pixracer（部分 FMUv3 兼容板）
- 任何标注为 **FMUv3** 的飞控

## 特性
- ✅ 启用 uXRCE-DDS，可直接与 ROS2 节点通信
- ✅ 标准 MAVLink 支持（兼容 QGroundControl）
- ✅ 适配多旋翼、固定翼、垂直起降等机型（使用默认机架配置）
- ✅ 适用于 ROS2 无人机应用开发与仿真同步测试

## 仓库文件说明

| 文件/目录 | 说明 |
|-----------|------|
| `firmware/px4_fmu-v3_default.px4` | 编译好的 FMUv3 固件二进制文件 |
| `docs/flashing-guide.md` | 固件烧录详细指南 |
| `docs/ros2-integration.md` | ROS2 集成与测试说明 |
| `configs/` | （预留）示例飞控配置文件 |
| `CHANGELOG.md` | 版本变更记录 |
| `LICENSE` | BSD-3-Clause 许可证 |

## 快速开始

### 1. 烧录固件
请参考 `docs/flashing-guide.md` 获取详细步骤。最简单的两种方法：

**方法 A：使用 QGroundControl**
1. 打开 QGroundControl → 点击左上角齿轮图标 → "固件"
2. 将飞控通过 USB 连接电脑
3. 点击 "高级设置" → "自定义固件文件"
4. 选择本仓库的 `firmware/px4_fmu-v3_default.px4`
5. 点击 "确定" 开始烧录

**方法 B：命令行烧录（需要 PX4 源码环境）**
```bash
python Tools/px_uploader.py --port /dev/ttyACM0 firmware/px4_fmu-v3_default.px4
```

### 2. 配置 uXRCE-DDS 通信
烧录固件后，需在飞控上启用 uXRCE-DDS 客户端：

1. 通过串口或 MAVLink Shell 连接飞控
2. 在 NuttShell 中启动 DDS 客户端：
   ```
   uxrce_dds_client start -t serial -d /dev/ttyS1 -b 921600
   ```
3. 在 ROS2 端启动 Micro-XRCE-DDS Agent：
   ```bash
   MicroXRCEAgent serial --dev /dev/ttyUSB0 -b 921600
   ```
4. 验证通信：
   ```bash
   ros2 topic list
   # 应能看到 /fmu/out/vehicle_attitude 等话题
   ```

详细步骤请参考 `docs/ros2-integration.md`。

## 许可证
本仓库中的固件文件遵循 [BSD-3-Clause](LICENSE) 许可证，来源于 [PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) 项目。
