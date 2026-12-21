# TelemetryUpdates

TelemetrySystem 在线更新分发仓库，用于存放最新版本清单（`latest.json`）与补丁包（`TelemetrySystem_patch_v*.zip`）。

## 目录文件说明

- `latest.json`：最新版本清单（版本号、下载文件名、校验值与更新说明）
- `TelemetrySystem_patch_v*.zip`：对应版本的补丁包

## 客户端在线更新方法

1. 打开 TelemetrySystem 软件，点击右上角 **「软件更新」**。
2. 在 **「在线更新」** 输入框中填写以下地址：
     https://github.com/losing7/TelemetryUpdates/releases/latest/download
3. 点击 **「检查更新」**，检测到新版本后按提示下载并安装。
4. 点击 **「立即重启生效」** 完成升级。

离线更新说明

如电脑无法连接外网，可下载本仓库中的 TelemetrySystem_patch_v*.zip，在软件 「软件更新 → 离线更新」 中选择或拖入导入，重启后即可生效。

注意事项
在线更新仅升级软件功能模块，不会覆盖或清除本地工程配置与历史数据。
升级后如遇异常，可在 「软件更新」 中点击 「回滚上一版本」 或 「恢复内置基础版」。
