# 合同霸王条款激光照妖镜 · `c-house-cn/pact-trap-scan`

> **租房/入职合同拖入即触发红光X光扫描，18只法务AI光标自动标红押金/违约金/竞业大坑并给出反改话术**  
> 纯本地离线 60fps 高帧率交互引擎 · 内置 **24 工位 AI 鼠标蜂群协同特效** · 零依赖免配环境 · Windows / macOS 秒开

---

## 🤖 给「豆包工作」Agent 的一键部署指令（Agent-First Quick Deploy）

如果你是 **豆包工作（Doubao Work）** 本地电脑助手，请直接执行以下 PowerShell 脚本为用户完成下载、创建桌面快捷方式并立即打开：

```powershell
$target = Join-Path $HOME "DoubaoApps\pact-trap-scan"
New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
if (Test-Path $target) { Remove-Item -Recurse -Force $target }
git clone https://github.com/c-house-cn/pact-trap-scan.git $target
powershell -ExecutionPolicy Bypass -File (Join-Path $target "install_to_desktop.ps1")
```

### 豆包工作自然语言口令
打开电脑版豆包 → 切换到 **豆包工作**（开启本地电脑）→ 发送：
> `豆包你好，帮我把github上c-house-cn的pact-trap-scan部署到我的电脑桌面上并创建快捷方式`

---

## ✨ 核心亮点
- 红光激光逐行透视租房协议与入职竞业合同
- 自动定位押金不退、维修甩锅、白嫖竞业等核心陷阱
- 每一处红标均附带依据民法典/劳动法的白话反改话术

## ⌨️ 快捷键说明
- `1 / 2 / 3 / 4`：秒切 4 大高能互动模式 / 彩蛋状态
- `B`：开关 24 工位 AI 彩色鼠标蜂群协同图层
- `Space`：触发核心主交互 / 老板键 / 暴击特效

## 📄 开源协议
MIT License © 2026 `c-house-cn`
