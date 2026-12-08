> ⚠️ **仅供研究 / 教学用途的固件**
>
> 本项目会与特斯拉车辆 CAN 总线交互，仅适用于受控台架测试、代码审阅与研究环境。
>
> 它会直接向车辆控制器发送信号，**不是**实体方向盘指令。**请勿在公共道路或任何可能导致人员、财产风险的场景使用。**
>
> 测试、接线、配置以及是否符合当地法规，均由你自行负责。

---

# T2CAN Universal Unlock v3.30.3

**面向 LilyGO T-2CAN 的通用版固件**  
**发布日期：** 2026-11-20  

**[仪表板预览（英文）](https://rapRabbit.github.io/t2can-universal-unlock/)**  

**[仪表板模拟（中文）](https://rapRabbit.github.io/t2can-universal-unlock/index-zh-cn.html)**

### Discord
更多信息可加入 Discord：  
https://discord.gg/euPbYG8Npc

---

**v3.30.3**
- Model YL 恢复 TLSSC
- 增加中文语言变体
- 实验性 **SmartShift**（老款 Model 3/Y · BODY + CHASSIS）
- 实验性 **灯光功能**：AP 强制远光、远光频闪、后雾灯频闪、动态刹车灯；远光 / 后雾灯频闪时长 2–15 秒，默认 5 秒，到时自动停
- **TLSSC 防重启**回放（服务模式危险区）
- **召唤距离实验**（仅 Model Y Legacy，本次上电有效）

**v3.30.2**
- 增加 Model S/X MCU2 HW3 配置（兼容 HW2.5）
- 修复 AP 退出后的 R79 注入
- 增加实验性 FSD 可视化面板（会阻止 AP 启用，并可能触发自动泊车错误）
- 增加进入服务模式
- 重新整理设置项，便于总览
- 标准 AP 支持启用自动变道

**v3.28+**
- 连续 AP（实验性）
- 独立的 ISA 提示音抑制
- OTA 接收空闲超时由 5 秒提高到 30 秒
- 更详细的上传错误与重试处理
- 避免重复上传与误报成功
- 上述超时在安装并启动本版本后生效
- 功能命名与说明更清晰

**v3.26**
- 修复首次设置恢复，增加明确保存错误提示，并防止重复保存
- 增加 USB CAN 日志与持久 Listen-only 模式（并非所有人需要）
- ISA 抑制与 NAG Killer 解耦
- 改善手机上长诊断文本排版

**v3.23**
- 提升 CAN 可靠性，含更安全的 BUS-OFF 恢复与更完整的错误诊断
- 简化 CAN A 接收为即时单帧处理
- 移除已完成或过时的 LAB 工具（Lane Graph、驻车 0x3FD 注入、盲区注入监视等）
- 修复仪表板 API 恢复与手机下拉触摸问题
- 「关闭驾驶员监控」成为独立量产功能，不再依赖 NAG Killer
- 「视觉限速控制」从 LAB 提升到设置，并去掉名称中的 0x3FD
- 保留既有 AP、CAN 健康、信号新鲜度、路由与传输安全检查
- 更多细节见 [Changelog](https://github.com/rapRabbit/t2can-universal-unlock/blob/main/CHANGELOG.md)

---

## 📋 3.0 版本亮点

- **一份通用固件**，覆盖多套 Model 3/Y/YL 车型配置。
- **多种运行模式：**
  - Nag-killer + Eu-Unlock
  - Advanced EAP + Eu-Unlock
  - Nag-killer + Advanced EAP + Eu-Unlock（仅 Model YL）
- **按配置决定 CAN 拓扑与转向灯路由**，不再依赖多套分支或手动选择传输层。
- **直接支持 S3XY 按键蓝牙**，最多 **3** 个已登记按键。
- **运行时开关蓝牙总开关，无需重启 MCU**，并保留已保存设备、绑定、映射与自动连接设置。
- **重做自动转向灯**：按配置感知路由，并按方向检查 ALC 可用性。
- **独立 R79 引擎**：可立即重申，并带独立周期刷新。
- **召唤监视**与 R79 所有权分离。
- **非高速 ALC BETA** 作为常规车辆功能提供。
- **TLSSC 高速公路阻断**：可选在高速公路 / 封闭道路上关闭 TLSSC。
- **CAN 研究记录**：快照、原始跳变、自动 ALC 跳变等模式。
- **独立 LAB 研究区**：R79、ULC 盲区、ACC 跟车距离、CAN 抓包等。
- **新移动端仪表板结构**：首页、设备、设置、LAB。
- **可配置 Wi-Fi AP**、分级重置，以及更完整的 CAN/BLE 诊断。
- **更强的 CAN 恢复安全**：TX 恢复屏障 / epoch 模型。
- **可选「0 km/h 暂停 NAG」** — 默认关闭
- **按拓扑门控功能**：Advanced EAP、车身控制、NAG、EU Unlock 等

**Advanced EAP**
- 车辆请求变道时自动打转向灯
- 延迟可在仪表板配置
- 保留既有变道安全逻辑
- 仅在车辆请求变道时启动转向灯
- 可通过车机、开门按钮或 S3XY 按键取消变道

**EU Unlock**
- AP 期间绕过 R79 欧盟限制
- 召唤距离扩展到 ±85 m
- 扩展横向加速度限制
- 岔路附近变道不被禁用（EAP）
- 打转向灯后即时变道（EAP）
- 变道启动后无超时限制（EAP）
- 自动走岔路与出口（EAP）
- 可开关 TLSSC（EAP）

**NAG-Killer**
- 减少 Autopilot/FSD 使用期间的「请握住方向盘」提醒*

---

## 🎛 更新后的仪表板长什么样

中文仪表板仍是手机优先的四栏结构：**首页 / 设备 / 设置 / LAB**。  
连上板子的 Wi-Fi 后打开 [http://192.168.4.1](http://192.168.4.1)，或先看在线模拟：

- [中文模拟](https://rapRabbit.github.io/t2can-universal-unlock/index-zh-cn.html)
- [英文预览](https://rapRabbit.github.io/t2can-universal-unlock/)

### 底部四个主入口

| 分区 | 作用 |
|---|---|
| **首页** | 状态总览与快捷开关（如 TLSSC、召唤相关等） |
| **设备** | S3XY / 蓝牙设备登记与映射 |
| **设置** | 量产功能与系统配置（本版新增项主要在这里） |
| **LAB** | 实验工具与 CAN 研究记录 |

### 设置页主要选项（本版重点）

**驾驶 / AP 相关**
- NAG 提醒抑制、ISA 提醒抑制、关闭驾驶员监控
- 视觉限速控制、自动转向灯、TLSSC
- 启用自动变道（标准 AP，实验性）
- 加速响应、AP 加速 / 能量回收、电池预热
- 连续 AP（实验性）
- **SmartShift（实验性）** — 老款 Model 3/Y · BODY + CHASSIS
- **灯光功能（实验性）** — AP 远光、频闪、动态刹车灯；频闪时长 2–15 秒
- R79 模式、R79 AP 控制、国家 / 地图、变道

**系统**
- 无线连接、诊断 / 恢复、固件更新、关于
- **服务模式** — 进入服务模式，并包含危险区开关

**首页 / 召唤相关**
- **召唤距离实验** — 仅 Model Y Legacy，本次上电有效；用 RX 触发改写扩展召唤坐标范围

### SmartShift 面板里有什么

入口：**设置 → SmartShift（实验性）**

| 选项 | 说明 |
|---|---|
| 自动换挡 | 总开关；默认关闭，需确认配置与信号可用 |
| 要求系安全带 | 未系安全带时阻止请求 |
| D/R 挡转向选择 | 用方向盘角度辅助 D/R 判定 |
| P 挡转向选择 | 用方向盘角度辅助 P 判定（仅老款 Model Y 标定） |
| D/R 障碍物转向确认 | 有障碍物时需要额外转向确认 |
| 车速与方向盘信号来源 | `CHASSIS` / `BODY` |
| 最高车速 / 硬门限 / 冷却时间 | 限速与冷却参数 |
| 障碍物阈值与各挡转向角度 | 阈值与角度门限 |
| 状态区 | 状态、候选挡位 / 来源、阻止原因、请求计数、V12 模板是否就绪 |

> 每次踩刹车最多发一次请求；启用拨杆式连续 AP 时 SmartShift 会暂停发送。车辆实车行为尚未充分验证。

### 灯光功能（实验性）

入口：**设置 → 灯光功能（实验性）**

移植自作者 v3.35.6 的灯光页。没有实车验收结论，不代表车辆一定会接受这些帧。

- AP 中前推拨杆切换远光；远光频闪是三次快拉，70 ms 方波；后雾灯是按住右滚轮再下滚左滚轮
- 远光频闪和后雾灯频闪各自保存 2–15 秒，默认 5 秒，超时自动停。没有不限时档。拉杆仍可提前停止远光频闪
- 需要拨杆的两项在无杆 Highland 上不能打开
- 标准 BODY+CHASSIS：灯在 CAN A，刹车踏板在 CAN B。YL / Model S 的车身帧在 CAN B；Party+VH 不把 VH 当成底盘，因此动态刹车灯读不到 `0x145` / `0x39D`
- 自动转向灯正在发 `0x249` 时，灯光侧让开

### 服务模式危险区新增项

入口：**设置 → 服务模式**

| 选项 | 说明 |
|---|---|
| 恢复 TLSSC | 覆盖恢复 TLSSC，可能导致封禁 |
| 封禁车辆 | 标准 Model 3/Y 上启用 TLSSC 防重启的前置条件 |
| TLSSC 防重启 | 缓存首帧 `0x331` 并回放，状态会显示缓存 / 发送 / 失败计数 |

---

## 🚙 支持的配置

| 配置 | NAG Killer | Advanced EAP | 加速响应 | EU Unlock |
|---|:---:|:---:|:---:|:---:|
| **Model YL · Party + Body** | ✅ | ✅ | ✅ | ✅ |
| **标准 Model 3/Y · Body + Chassis** | ❌✅ | ✅ | ✅ | ✅ |
| **标准 Model 3/Y · Party + Chassis** | ✅ | ❌ | ❌ | ✅ |

> Model 3 Highland 在配置向导中需要选择实际安装的转向控制类型；其他支持配置会自动使用拨杆方案。

## 🔧 硬件目标

本代码适配 **LilyGO / T-2CAN**。

| 设备 | CAN 接口 | CAN 总线 |
|---|---|---|
| LilyGO / T-2CAN | CAN A — MCP2515 | Body CAN |
| LilyGO / T-2CAN | CAN B — TWAI | Chassis CAN |

## 🧩 主要功能

### 🛡️ 车型配置安全

已保存的车辆配置决定 CAN 拓扑、转向灯路由、可用功能以及配置专属限制。

首次启动或重大迁移后，固件会停留在失败关闭的设置态，直到保存有效配置：

- 禁用 CAN 发送与注入
- 禁用 CAN 恢复监督
- 不启动蓝牙
- Wi-Fi 与配置向导页面仍可用

> 从 Universal 之前的 v2.x 迁移时，会有意清除 NVS，再创建 Universal 引导配置。

### 🚦 Advanced EAP 与自动转向灯

Advanced EAP 可在车辆请求变道时自动请求转向灯；延迟可配，并保留车机、开门动作或 S3XY 取消方式。

自动转向灯会按配置校验方向后再发送：

- `DAS_autoLaneChangeState` 必须允许请求的左 / 右变道
- 武装时与真正发送前都会再检查一次
- 延迟期间车道变为不可用会取消挂起动作
- NOA 必须在配置的稳定时间内保持可用
- 开门或 S3XY 取消可施加可配置的共享暂停；再次触发取消可提前解除

> S3XY 直接左 / 右转向灯动作，不受自动转向灯启用、稳定与暂停状态约束。

### 🔁 R79 与召唤

量产 R79 路径对接受的原厂帧应用固定策略：

- `UI_applyEceR79` bit 19：强制为 `0`
- `UI_hardCoreSummon` bit 47：强制为 `1`
- SmartSummonOnly bit 18：在 **设置 → 召唤** 中可选 `FORCE 0` 或 `STOCK`

每个接受的原厂 mux1 帧会在最多 2 ms 队列等待后回显；每个接受的 mux2 帧会安排一次 +150 ms 刷新。LAB 现提供只读 R79 状态卡，而不再做传输 / 时序实验。

独立常驻的召唤监视提供状态观察、门控遥测、ACA/SPR 监视、驻车状态监视，以及队列 / 传输遥测。

### 💪 NAG Killer 与 AP 右滚轮

NAG Killer 仍按配置门控。模式 H Rev.4 作为量产配置出现在 **设置 → NAG 提醒抑制**，默认大致为：

- 主峰值：1.80–2.60 Nm
- 等待：0.90–3.00 s
- 抑制期：0.50–1.50 s
- 反向载体：0.10–0.60 Nm
- 分级 Hands-On 阈值：0.40 / 2.00 Nm
- 视觉警告救援：0.5 s 后开启
- 停车时硬暂停

AP 右滚轮适用于 Model YL 与标准 Model 3/Y。新检测到视觉警告时立即发一对 UP/DOWN；若警告持续，则每 1–5 秒重复（默认 2 秒）。实体右滚轮输入始终优先。

### 🔘 S3XY 按键支持

- 最多登记 **三个** S3XY 按键
- 运行时可开关蓝牙总开关，无需重启
- 保留已保存设备、绑定、按键映射与自动连接设置
- 可控制直接转向灯、取消变道、CAN 研究记录等动作

## 🧪 仪表板与 LAB

### 🔬 LAB 工具

> ⚠️ LAB 仅用于受控研究。

- 只读 R79 状态与位遥测
- 实验性「关闭驾驶员监控（NAG）」控制（在支持处使用 `0x3FD` mux1 bit 43）
- ULC 盲区研究模式：Stock / Standard / Aggressive / Mad Max
- 自动变道实验
- CAN 抓包：快照、原始跳变、自动 ALC 跳变

> CAN 研究记录为只收不发：只观察与导出 CAN 流量，不回放抓到的帧。

## 📶 Wi-Fi 与重置

### 📡 Wi-Fi 接入点

默认接入点：

| 项 | 默认 |
|---|---|
| SSID | `T2CAN-****` |
| 密码 | `12345678` |
| 仪表板 | [http://192.168.4.1](http://192.168.4.1) |

可在仪表板修改 SSID / 密码。应用 Wi-Fi 变更只会重启接入点；CAN、BLE 与 MCU 继续运行。

### ♻️ 重置选项

| 操作 | 清除内容 | 保留内容 |
|---|---|---|
| 重置固件设置 | 普通固件设置 | 车辆配置、Wi-Fi、S3XY/蓝牙数据 |
| 重置蓝牙数据 | S3XY 登记、映射、绑定、发现/缓存 | 蓝牙总开关与全局自动连接设置 |
| 恢复出厂 | 全部 NVS | 无；回到车辆配置向导 |

## 🔧 硬件注意

> ⚠️ 若接线不需要，请拆掉两颗 **120 Ω 终端电阻**。留着可能导致 CAN 信号错误。

<img width="407" height="180" alt="LILYGO-T-2CAN_9" src="https://github.com/user-attachments/assets/0d272b7e-bd82-408f-9ca1-239e6dab44d5" />

## ☕ 支持项目

<p align="left">
  <a href="https://tesla-mods.fkey.id/">
    <img height="30" alt="Donate with Crypto" src="https://img.shields.io/badge/Crypto-Donate-F7931A?style=for-the-badge&amp;logo=bitcoin&amp;logoColor=white">
  </a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=Q2YMMMJYTAPJE">
    <img height="30" alt="Donate with PayPal" src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white">
  </a>
  <a href="https://www.buymeacoffee.com/xbmod">
    <img height="30" alt="Buy Me a Coffee" src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png">
  </a>
</p>

**各位，开发这个很不容易，费了好大劲，请大家适当赞赏，让我有持续更新的动力**

<p align="left">
<img width="250" alt="368" src="https://github.com/user-attachments/assets/003791f1-f670-44b9-8728-73e8b48a24a6" />
</p>
