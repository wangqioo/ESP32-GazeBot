# ESP32 GazeBot

ESP32 GazeBot 是一个面向桌面机器人的聚合开发仓库。它把机器人硬件/固件和后端智能服务放在同一个主仓库下，方便整体拉取、统一查看和协同开发，同时保留两个子仓库各自独立的 Git 历史。

这个项目的目标是构建一个带“注视感知”的 ESP32 桌面语音助手：摄像头负责观察人脸朝向，主控负责表情、语音输入输出和头部舵机动作，后端负责 ASR、LLM、TTS、视觉分析和调试页面。

## 仓库结构

| 路径 | 子仓库 | 作用 |
| --- | --- | --- |
| `hardware/` | `wangqioo/open-deskbot-hardware` | ESP32-S3 主控固件、XIAO ESP32S3 Sense 摄像头固件、机械结构文件 |
| `service/` | `wangqioo/open-deskbot-service` | 语音后端、视觉后端、MediaPipe 人脸检测、调试 Web UI、ASR/LLM/TTS 流程 |

## 系统组成

- 主控固件：运行在 ESP32-S3 上，负责 OLED 表情、麦克风采集、扬声器播放、双轴头部舵机和 WebSocket 通信。
- 摄像头固件：运行在 Seeed XIAO ESP32S3 Sense 上，负责 JPEG 上传、本地 HTTP 预览和可选本地人脸关键点检测。
- 后端服务：接收音频和图像流，执行 VAD、ASR、LLM、TTS、MediaPipe 人脸检测，并通过 pb 协议下发音频、表情和舵机指令。
- 调试页面：提供设备列表、摄像头预览、人脸关键点显示、手动舵机控制、跟随人脸和注视感知实验入口。

## 克隆

推荐使用 `--recurse-submodules`，这样会同时拉取两个子仓库：

```bash
git clone --recurse-submodules https://github.com/wangqioo/ESP32-GazeBot.git
cd ESP32-GazeBot
```

如果已经普通 clone 了主仓库，再执行：

```bash
git submodule update --init --recursive
```

## 更新

更新主仓库：

```bash
git pull
```

更新两个子仓库到各自远端分支的最新提交：

```bash
git submodule update --remote --merge
```

也可以使用仓库里的脚本：

```bash
./update-submodules.sh
```

## 硬件开发

主控固件：

```bash
cd hardware
cp deskbot.local.env.example deskbot.local.env
cd deskbot-rom
./flash_rom.sh all
```

摄像头固件：

```bash
cd hardware/deskbot-camera
./flash_camera.sh all
```

`deskbot.local.env` 位于 `hardware/` 根目录，主控和摄像头共用其中的 WiFi、服务端地址和视觉上传参数。

## 后端开发

启动后端服务：

```bash
cd service
./start.sh
```

后端主要提供：

- `/asr_chat`：设备语音 WebSocket，上传音频并接收 pb 下行。
- `/camera`：摄像头 JPEG WebSocket，服务端做人脸检测。
- `/camera_view`：调试页面订阅摄像头画面和检测元数据。
- `/device_pipeline`：流水线事件和调试信息订阅。
- `/api/device_servo`：向设备下发舵机指令。

## 注视感知思路

当前服务端可以通过摄像头画面判断是否检测到人脸、是否为正脸，并计算鼻尖相对画面中心的位置。调试页面里的“跟随人脸”和“注视感知”会根据这些数据下发舵机指令。

如果要实现“看着机器人时才听，不看时不应答”，推荐在后端增加一个按 `device_id` 维护的注视状态：

- `/camera` 每帧更新 `is_frontal` 和时间戳。
- `/asr_chat` 在执行 ASR 或 LLM/TTS 前检查最近一帧是否仍为正脸。
- 若最近没有正脸，则丢弃本轮音频或跳过回复。

## Submodule 开发注意事项

这个主仓库使用 Git submodule 管理两个子仓库：

- 修改固件代码时，先进入 `hardware/` 提交并推送。
- 修改后端代码时，先进入 `service/` 提交并推送。
- 子仓更新后，回到主仓库提交新的 submodule 指针。

常见流程：

```bash
cd hardware
git status
git add .
git commit -m "Update firmware"
git push

cd ..
git status
git add hardware
git commit -m "Update hardware submodule"
git push
```

## 许可证

各子项目许可证以对应子仓库为准。
