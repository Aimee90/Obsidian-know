# 大疆（DJI）官方 API 主要功能点与接口全景研究

> 研究日期：2026-12-02
> 研究口径：以 DJI 开发者平台**官方文档**为唯一事实来源，逐页核对接口名称、Topic、Method 与 HTTP 路径
> 说明：原标题「大奖」按「大疆」理解。本次为**文档调研**，未持有 App ID / App Secret / License，因此未发起真实设备调用；文中所有接口均可在给出的官方链接中复核。

---

## 0. 摘要与关键结论

| 项目       | 结论                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------- |
| 开放体系     | 不是单一 API，而是「**云侧协议（上云 API）+ 端侧 SDK（MSDK/PSDK/OSDK/Edge SDK）+ 平台侧 OpenAPI（司空 2）**」三层体系                         |
| 核心产品     | 上云 API（Cloud API，当前文档站版本 **v1.22 / 2026-12-01**）、上云 API 2（新一代 PaaS）、司空 2 公有云 OpenAPI V2.0                     |
| 协议形态     | MQTT 5.0 物模型（双向）+ HTTPS（设备回调三方云）+ WebSocket（服务端广播）+ JSBridge（Pilot 内嵌页）                                       |
| 本次统计     | **10 大能力域 / 20+ 官方功能模块 / 14 个 MQTT Topic / 17 条 HTTPS 接口 / 8 个 WebSocket 消息 / 70+ 个已核实 Method**               |
| 最重要的产品洞察 | 上云 API 定义的是**双向契约**：云→设备走 MQTT，设备→云走 MQTT + 三方云自己实现的 REST 接口。它不是「调大疆的云」，而是「大疆规定你家的云要长什么样」                     |
| 版本风险     | 官方已公告 **DJI Cloud API Demo 终止维护**，且明确提示 Demo 存在数据泄露/未授权访问隐患，**不得直接用于生产**                                      |
| 文档源风险    | 开源仓库 `dji-sdk/Cloud-API-Doc` 的 master 分支仅覆盖到 **DJI Dock 2**，官网文档站已到 **Dock 4 / 机场 4 / Matrice 5TD**。**以官网为准** |

---

## 1. 大疆开放能力全景（产品矩阵）

来源：[DJI 开发者平台首页](https://developer.dji.com/cn/)、[上云 API 2](https://developer.dji.com/doc/cloud-api-2-tutorial/cn)、[司空 2 OpenAPI V2.0](https://fh.dji.com/user-manual/cn/custom-development/open-api/public-cloud-v2.html)

| 层次      | 产品                            | 定位                                                     | 接口形态                                | 最新版本 / 状态                    |
| ------- | ----------------------------- | ------------------------------------------------------ | ----------------------------------- | ---------------------------- |
| 云侧协议    | **上云 API（Cloud API）**         | 让 DJI Pilot 2 / 机场 / 地面站直连**三方自建云**，开放设备全量能力           | MQTT + HTTPS + WebSocket + JSBridge | 文档站 v1.22，2026-12-01         |
| 云侧 PaaS | **上云 API 2**                  | 面向 DJI 硬件生态的开放 PaaS，DaaS SDK + 前端组件 + AI Plugin，屏蔽底层协议 | 面向对象 SDK、链式调用、协议无感                  | 新发布，License 免费、不限设备台数        |
| 平台侧     | **司空 2 公有云 OpenAPI V2.0**     | 三方平台与 DJI 官方 SaaS 之间的数据打通                              | RESTful `/openapi/v2.0/*`           | 2026-11-09 文档更新              |
| 端侧 App  | **Mobile SDK V5（含 Pilot 插件）** | 遥控器本地 App / Pilot 插件，直接调用飞控、地图、AR、航线、图传                | Android / iOS SDK                   | Android 5.20.1（2026-11-05）   |
| 负载      | **Payload SDK（PSDK）**         | 开发可挂载负载（多光谱相机、喊话器、探照灯等）                                | C/C++ 嵌入式 API                       | 3.17.0（2026-10-14）           |
| 边缘      | **Edge SDK**                  | 机场边缘端数据枢纽，支持第三方机库接入                                    | 边缘侧协议                               | 2.1.0（2026-10-14）            |
| 机载      | **Onboard SDK（OSDK）**         | 机载计算机扩展飞控能力                                            | C++ / ROS                           | 4.1.0（2021-02-02，基本停更）       |
| UI      | **UX SDK**                    | 快速构建行业 App UI                                          | Android / iOS 组件                    | 4.16.2（2022-10-26，开源 Beta 化） |
| 桌面      | **Windows SDK**               | Windows 桌面应用                                           | .NET                                | Public Beta 0.3.2（2019，停更）   |

> **产品判断**：真正活跃、值得投入的是「上云 API / 上云 API 2 / MSDK V5 / PSDK / Edge SDK」五条线；OSDK、Windows SDK、UX SDK 已进入维护或停滞状态，新项目选型应回避。

---

## 2. 架构与协议分层

### 2.1 两条上云链路

官方文档把设备接入分成两条路径（[文档首页](https://developer.dji.com/doc/cloud-api-tutorial/cn/index.html)）：

| 链路             | 网关设备                                                              | 文档分组             |
| -------------- | ----------------------------------------------------------------- | ---------------- |
| **Pilot 上云**   | DJI RC Plus / RC Pro 行业版 / RC Plus 2 / RC Plus 3 上运行的 DJI Pilot 2 | `pilot-to-cloud` |
| **机场 / 地面站上云** | DJI Dock、Dock 2、Dock 3、Dock 4、O4 地面站                              | `dock-to-cloud`  |

> 特别注意：**大疆机场 4 自身不承担图传网关角色**，需由 O4 地面站作为网关接入云平台，机场 4、中继与飞行器都作为该网关下的**子设备**上云，云端与机场 4 的全部通信经由地面站链路转发。地面站工作子模式由设备属性 `basestation_work_mode` 上报，且**模式切换不支持云端下发**——这是典型的「设备侧主权」设计。

### 2.2 双向契约（最重要的一张表）

| 方向 | 通道 | 典型 Topic / 接口 | 谁实现 |
| --- | --- | --- | --- |
| 云 → 设备 | MQTT 服务调用 | `thing/product/{gateway_sn}/services` | 三方云发，DJI 设备响应 |
| 云 → 设备 | MQTT 属性设置 | `.../property/set` | 三方云发（仅 `accessMode = rw` 属性可写） |
| 云 → 设备 | MQTT 低延时控制 | `.../drc/down` | 三方云发（需先进入 DRC 模式） |
| 设备 → 云 | MQTT 遥测 / 状态 / 事件 | `.../osd`、`.../state`、`.../events` | DJI 设备发，三方云订阅 |
| 设备 → 云 | MQTT 请求 / 应答 | `.../requests`、`.../services_reply` | DJI 设备发，三方云应答 |
| 设备 → 云 | **HTTPS 回调** | `GET /wayline/api/v1/...`、`POST /media/api/v1/...` | **三方云必须实现这些 REST 接口**，Pilot/Dock 调用 |
| 云 → Pilot 前端 | WebSocket 广播 | `deviceOsd`、`mapElementCreate` 等 | 三方云实现，Pilot 订阅 |
| Pilot 内嵌页 | JSBridge | Pilot 2 WebView 与三方 H5 交互 | 三方 H5 实现 |

> 这意味着接入上云 API 的工作量，大部分不在「调接口」，而在**按大疆给定的 Schema 自建一套云服务**：MQTT Broker、物模型解析、对象存储 STS、航线文件服务、WebSocket 推送、权限体系。这也是上云 API 2 存在的根本原因。

### 2.3 三层标识 + 两个事务 ID

| 标识 | 含义 | 设计作用 |
| --- | --- | --- |
| `workspace_id` | 工作空间 / 组织 | HTTPS 接口的租户隔离边界（几乎所有路径都带它） |
| `gateway_sn` | 网关设备序列号 | MQTT Topic 的路由键；也是 `gateway` 字段值 |
| `device_sn` / `sn` | 具体设备（含子设备）SN | OSD/State 上报按 `device_sn` 分 Topic |
| `device_model_key` | 产品枚举 `{domain-type-subtype}`，如 `165-0-7`（机场相机）、`0-67-0`（Mavic 3T） | 屏蔽机型差异、驱动能力矩阵与权限判断 |
| `tid` | 事务 UUID | 一次原子通信（增删改查、云台控制）的请求-响应配对 |
| `bid` | 业务 UUID | 跨多次通信、持续较长时间的业务（直播点播、文件上传、航线任务），供状态机管理 |

> `tid` / `bid` 的分离是整个协议里最值得借鉴的设计：**事务 ID 解决并发消息匹配，业务 ID 解决长流程状态归属**。做告警推送、任务进度这类需求时，若只用一个 ID，很容易在重试、去重、状态回滚上失控。

---

## 3. 主要功能点统计（10 大能力域）

> 统计口径：以官方文档站 v1.22 的 `dock3` 模块目录（20 个一级模块）与 `pilot-to-cloud` 目录为准，按产品语义合并为 10 个能力域。

| # | 能力域 | 覆盖的官方模块 | 核心价值 |
| --- | --- | --- | --- |
| 1 | 设备接入与组织 | 设备管理、组织管理、设备属性 | 建立设备身份、拓扑与租户归属 |
| 2 | 状态遥测与属性 | 设备属性、态势感知 | 实时掌握设备在哪里、处于什么状态 |
| 3 | 告警与健康管理 | HMS 管理、AirSense、FTS | 异常发现、分级、推送与处置 |
| 4 | 航线与任务 | 航线管理、自定义飞行区、远程解禁 | 自动化作业的完整生命周期 |
| 5 | 媒体与文件 | 媒体管理、远程日志 | 作业成果回传、去重与归档 |
| 6 | 实时直播与图传 | 直播功能 | 低延时可视化与远程决策 |
| 7 | 指令飞行与远程控制 | 指令飞行、远程控制 | 人工接管、云控飞行、负载操作 |
| 8 | 地图元素与协同 | 地图元素、态势感知（WebSocket） | 多人/多端态势共享 |
| 9 | 运维与生命周期 | 固件升级、配置更新、远程调试、远程日志 | 无人值守设备的远程运维 |
| 10 | 生态扩展 | PSDK 功能、PSDK/ESDK 互联互通、JSBridge、第三方 App | 第三方负载与业务系统接入 |

以下逐域展开「功能点 + 实际接口 + 产品/设计解读」。

---

### 3.1 设备接入与组织

**功能点**：设备上电后向云上报自身及子设备的拓扑，声明密钥、物模型版本；设备通过绑定码加入指定组织，云侧可查询绑定状态与组织名称。

**实际接口**

| 方向 | 协议 | 接口 / Method | 说明 |
| --- | --- | --- | --- |
| 设备→云 | MQTT | `sys/product/{gateway_sn}/status`，Method `update_topo` | 上报 `domain` / `type` / `sub_type` / `device_secret` / `nonce` / `thing_version` / `sub_devices[]`；`sub_devices` 为空数组表示子设备下线 |
| 云→设备 | MQTT | `sys/product/{gateway_sn}/status_reply`，Method `update_topo` | 返回 `result`，非 0 为错误 |
| 设备→云 | MQTT | `thing/product/{gateway_sn}/requests`，Method `airport_organization_bind` | 批量绑定：`device_binding_code` / `organization_id` / `device_callsign` / `sn` / `device_model_key` |
| 设备→云 | MQTT | 同上，Method `airport_organization_get` | 用绑定码反查 `organization_name` |
| 设备→云 | MQTT | 同上，Method `airport_bind_status` | 批量查询 `bind_status[]` |
| 云→设备 | MQTT | `.../requests_reply` | `output` 中可返回 `err_infos[]`（逐设备 `sn` + `err_code`） |
| Pilot→云 | HTTPS | `GET /manage/api/v1/workspaces/{workspace_id}/devices/topologies` | 获取设备拓扑列表；WebSocket 推送上下线后由 Pilot 触发该查询 |

**产品与设计思维**
- **拓扑而非清单**：机场不是一台设备，而是「网关 + 飞行器 + 中继 + 负载」的树。`update_topo` 用一次消息重建整棵树，`sub_devices: []` 表达「全部子设备下线」，比逐条上下线事件更抗丢包——这是**以状态快照替代增量事件**的可靠性取舍。
- **绑定码作为信任握手**：设备不直接携带组织 ID 上云，而是由 `device_binding_code` 在云端完成归属确认，避免设备伪造租户身份。做多租户 SaaS 时这一层不能省。
- **批量 + 逐项错误码**：`airport_organization_bind` 一次可绑定机场与飞行器两台设备，响应里 `result: 0` 但 `err_infos` 仍可能带单项失败。**整体成功 ≠ 每项成功**，前端必须逐项渲染结果，否则会出现「提示绑定成功但设备实际没进来」的经典事故。
- `thing_version` 声明物模型版本，是后续做**协议向后兼容**的锚点，需求文档里应明确「按 thing_version 路由解析器」。

---

### 3.2 状态遥测与设备属性

**功能点**：设备定频上报高频遥测（位置、高度、速度、电量、链路、气象、舱盖/补光灯/充电状态等），按需上报事件性状态；云侧可下发修改可写属性。

**实际接口（[Topic 定义](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/topic-definition.html)）**

| 方向   | Topic                                           | 说明                                |
| ---- | ----------------------------------------------- | --------------------------------- |
| 设备→云 | `thing/product/{device_sn}/osd`                 | **定频**属性，`pushmode = 0`           |
| 设备→云 | `thing/product/{device_sn}/state`               | **事件性**属性，`pushmode = 1`          |
| 云→设备 | `thing/product/{gateway_sn}/property/set`       | 属性设置，仅 `accessMode = rw` 可写       |
| 设备→云 | `thing/product/{gateway_sn}/property/set_reply` | 逐属性返回 `result`：0 成功 / 1 失败 / 2 超时 |

OSD 报文字段示例（Dock 3，[设备属性](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/properties.html)）：`latitude` / `longitude` / `height`、`network_state{type,quality,rate}`、`wireless_link{4g_quality,sdr_quality,link_workmode}`、`drone_charge_state`、`drone_in_dock`、`cover_state`、`supplement_light_state`、`storage{total,used}`、`mode_code`、`flighttask_step_code`、`firmware_version`、`sub_device{device_sn,device_model_key,device_online_status,device_paired}`、`rainfall` / `wind_speed` / `temperature` / `humidity`。

典型可写属性举例：`remaining_power_for_return_home`（自定义返航预留电量，v1.16.1 新增）。

**产品与设计思维**
- **OSD / State 分频道是整个协议最聪明的取舍**：高频、可丢弃、允许覆盖的数据走 `osd`；低频、不可丢、要触发业务的状态变化走 `state`。若把两者混在一个 Topic，要么为遥测付出不必要的 QoS 成本，要么让关键状态被高频消息淹没。做「实时大屏 + 告警状态机」双消费端时，这个分离让两套消费逻辑天然解耦。
- **属性即产品能力清单**：`accessMode = rw` 才允许云端改写，意味着「哪些配置允许远程改」是设备固件决定的，不是平台想改就能改。需求文档里必须把「云端可配项」和「现场可配项」分开列，否则会出现大量「接口调通但设备不生效」的返工。
- **枚举值承载语义**：`flighttask_step_code`（0 作业准备中 / 1 飞行作业中 / 2 作业后恢复 / 5 空闲 / 255 飞行器异常）、`mode_code`（0 空闲 / 1 现场调试 / 2 远程调试 / 3 固件升级中 / 4 作业中 / 5 待标定）本质是一个**设备状态机**。UI 上的按钮禁用逻辑应直接由这些码驱动，而不是前端自己猜。

---

### 3.3 告警与健康管理（HMS）——重点

**功能点**：设备通过 HMS（Health Management System）上报健康告警，云侧按等级、模块、场景做分级推送；另有 AirSense 民航飞机预警、FTS 飞行终止系统等安全类事件。

**实际接口（[HMS 管理](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/hms.html)）**

`Topic: thing/product/{gateway_sn}/events`，`Direction: up`，`Method: hms`

```json
{
  "tid": "...", "bid": "...", "timestamp": 1654070968655,
  "method": "hms",
  "data": {
    "list": [{
      "code": "0x16100083",
      "level": 2,
      "module": 3,
      "in_the_sky": 0,
      "imminent": 1,
      "device_type": "0-67-0",
      "args": { "component_index": 0, "sensor_index": 0 }
    }]
  }
}
```

| 字段           | 取值                                 | 含义                                |
| ------------ | ---------------------------------- | --------------------------------- |
| `level`      | 0 通知 / 1 提醒 / 2 警告                 | 告警等级                              |
| `module`     | 0 飞行任务 / 1 设备管理 / 2 媒体 / 3 HMS     | 归属模块，可用于路由到不同处理人                  |
| `in_the_sky` | 0 在地上 / 1 在天上                      | 是否飞行中                             |
| `imminent`   | 0 否 / 1 是                          | **是否为瞬时性告警**（如风过大，风力减小会自动消失）      |
| `code`       | 如 `0x16100083`                     | 告警码；文案由官方 `hms.json` 字典查询，非接口直接返回 |
| `args`       | `component_index` / `sensor_index` | 填充告警文案模板的变量                       |

其他告警类接口：
- `thing/product/{gateway_sn}/events`，Method `airsense_warning`（AirSense 预警）
- `thing/product/{gateway_sn}/events`，Method `flighttask_progress` 的 `break_reason` 枚举（513~65535 共数十种中断原因，如 518 RTK 信号差、772 电量过低、784 大风返航）
- `thing/product/{gateway_sn}/events`，Method `device_exit_homing_notify`（返航异常退出通知，带 `need_reply: 1` 与 11 种 `reason`）
- `thing/product/{gateway_sn}/events`，Method `obstacle_avoidance_notify`（避障记录）
- `thing/product/{gateway_sn}/events`，Method `ota_progress`（固件升级进度）

事件通用字段 `need_reply`：`0` 不需要应答 / `1` 需要云侧通过 `events_reply` 应答。

**产品与设计思维（对「设备告警推送设置」类需求最直接的参考）**
1. **告警是多维向量，不是一个布尔值**。大疆用 `level × module × in_the_sky × imminent × code` 五个维度描述一条告警。若需求里只做「告警开关」，必然无法表达「飞行中的警告要电话通知，地面的通知只要站内信」这类真实诉求。建议直接借鉴这五个维度做**订阅规则矩阵**。
2. **`imminent`（瞬时性）是抑制告警风暴的关键**。风大、信号弱这类告警会自愈，如果每条都推送，用户会被淹没并在三天后关掉全部通知。产品设计上应配套：抖动抑制窗口、状态恢复事件、合并推送、去重键（建议 `sn + code + 时间窗`）。
3. **告警文案与告警码解耦**。接口只给 `code` + `args`，展示文案查 `hms.json`。好处是国际化、多端一致、固件不改也能修文案；代价是**云侧必须维护并版本化告警字典**，且新固件新增码值时要有「未知告警码」兜底展示。这一条最容易在需求评审里被漏掉。
4. **`need_reply` 把可靠性变成可配置**。普通通知 `need_reply: 0` 走尽力投递；关键事件 `need_reply: 1` 要求云侧 `events_reply` 确认，设备侧可据此重传。这比「所有告警都用 QoS1」更精细，也让「哪些告警必须送达」成为产品可配策略，而非纯技术决策。
5. **离线告警不能只靠事件流**。机场离线时设备无法上报，必须由云侧基于 `update_topo` 拓扑变化 + 心跳超时**自行合成**告警（设备离线、无人机超时未归巢等）。也就是说：告警来源要分「设备上报型」与「平台推导型」两类，二者的判定依据、去重逻辑、恢复条件完全不同，需求文档应分开定义。

---

### 3.4 航线与任务

**功能点**：航线文件按 WPML（Waypoint Markup Language）规范编写；云端管理航线文件、下发任务、执行/暂停/恢复/取消、一键返航，设备持续上报进度与断点信息，支持断点续飞、空中下发航线、蛙跳（多机场）任务。

**实际接口**

HTTPS（Pilot→三方云，[航线管理](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/waypoint-management/obtain-waypointfile-list.html)）：

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/wayline/api/v1/workspaces/{workspace_id}/waylines` | 获取航线列表（支持 `favorited` / `order_by` / `page` / `drone_model_keys` / `payload_model_key` / `action_type` 筛选） |
| POST | `/storage/api/v1/workspaces/{workspace_id}/sts` | 获取上传临时凭证 |
| GET | `/wayline/api/v1/workspaces/{workspace_id}/waylines/{id}/url` | 获取航线文件下载地址 |
| GET | `/wayline/api/v1/workspaces/:workspace_id/waylines/duplicate-names` | 获取重复航线文件名 |
| POST | `/wayline/api/v1/workspaces/{workspace_id}/upload-callback` | 航线文件上传结果上报 |
| POST | `/wayline/api/v1/workspaces/{workspace_id}/favorites` | 批量收藏 |
| DELETE | `/wayline/api/v1/workspaces/{workspace_id}/favorites` | 批量取消收藏 |

> 所有 HTTPS 接口统一使用 `x-auth-token` 请求头鉴权，路径前缀由业务域区分：`/wayline/`、`/media/`、`/map/`、`/manage/`、`/storage/`。

MQTT（[航线管理 Dock3](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/wayline.html)）：
- 下行 `.../services`：`flighttask_prepare`（下发任务）、`flighttask_execute`（执行）、`flighttask_pause`、`flighttask_recovery`、`flighttask_undo`（取消）、`flighttask_stop`（终止）、`return_home`（一键返航）、`return_specific_home`、`return_home_cancel`、`flighttask_create`（**已废弃**）、`flighttask_progress_get`、`flighttask_resource_get`
- 上行 `.../events`：`flighttask_progress`（含 `status` / `progress.percent` / `current_step` / `break_point`）、`flighttask_ready`、`return_home_info`、`device_exit_homing_notify`、`in_flight_wayline_progress`
- `flighttask_progress` 的 `current_step` 定义了 **0~49 + 65533~65535 共 50+ 个执行步骤**（下载 KMZ、RTK 源检查、控制权抢夺、开盖、起飞、返航、日志拉取、结果通知……），`status` 为 `sent / in_progress / paused / ok / failed / partially_done / canceled / rejected / timeout`

**产品与设计思维**
- **「准备 → 执行」两阶段提交**：`flighttask_prepare` 先让设备校验并下载航线文件，就绪后设备主动上报 `flighttask_ready`，云再发 `flighttask_execute`。这避免了「一键执行」在弱网下失败后状态不明，是典型的**分布式事务拆分**。需求文档里应明确「已下发 / 已就绪 / 执行中」是三个不同状态，不能合并成一个「进行中」。
- **进度是可解释的，不是百分比**：`current_step` 把 50 多个内部步骤暴露出来，让用户能看到「卡在下载 KMZ / 等待 RTK 收敛 / 抢夺控制权」。无人值守场景里，「卡了 10 分钟」比「进度 62%」有用得多。做任务大屏时建议把 `current_step` 映射为业务语义分组，而不是直接展示枚举。
- **`break_point` 支持断点续飞**：`index` / `state` / `progress` / `wayline_id` / `latitude` / `height` / `attitude_head` / `break_reason`。这意味着「任务中断」不是终态，而是可恢复态。产品上要设计「恢复 / 重新开始 / 放弃」三选一，而不是只有一个「重试」按钮。
- **能力按机型与固件版本分化**：空中下发航线、蛙跳任务、模拟器高度设置都是随版本陆续开放的（v1.14 起）。因此功能清单必须带**机型 × 最低固件版本矩阵**，否则前端会出现「按钮点了没反应」。官方发布记录里每个版本都附了固件版本表，这是需求文档最该照抄的一张表。

---

### 3.5 媒体与文件

**功能点**：作业产生的照片/视频/飞行记录上传至三方云对象存储；支持秒传、精简指纹去重、上传优先级调整、分组回调。

**实际接口**

HTTPS（[媒体管理](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/media-management/fast-upload.html)）：

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| POST | `/media/api/v1/workspaces/{workspace_id}/fast-upload` | 文件快传（秒传），请求体含 `fingerprint` / `name` / `path` / `ext{drone_model_key,payload_model_key,is_original,tinny_fingerprint,sn}` |
| POST | `/media/api/v1/workspaces/{workspace_id}/files/tiny-fingerprints` | 批量查询已存在的精简指纹，用于去重 |
| POST | `/storage/api/v1/workspaces/{workspace_id}/sts` | 获取对象存储临时凭证 |
| POST | `/media/api/v1/workspaces/{workspace_id}/upload-callback` | 媒体文件上传结果上报 |
| POST | `/media/api/v1/workspaces/{workspace_id}/group-upload-callback` | 分组上传回调 |

MQTT（[媒体管理 Dock3](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/media.html)）：
- `.../requests` + `.../requests_reply`，Method `storage_config_get`：设备向云索要 STS；云返回 `bucket` / `credentials{access_key_id,access_key_secret,expire,security_token}` / `endpoint` / `provider`（`ali` / `aws` / `minio`）/ `region` / `object_key_prefix`
- `.../events`，Method `file_upload_callback`：上报 `object_key` / `name` / `path` / `ext` / `metadata`（拍摄位置、绝对/相对高度、云台偏航角、拍摄时间）
- `.../events`，Method `highest_priority_upload_flighttask_media`（`need_reply: 1`）
- `.../services`，Method `upload_flighttask_media_prioritize`：把某个 `flight_id` 的媒体提为最高优先级
- 远程日志相关（官方仓库 `90.log.md`）：`fileupload_start` / `fileupload_list` / `fileupload_update` / `fileupload_progress`

> Dock 4 起，`storage_config_get` 的 `module` 字段由单一「媒体」扩展为**媒体、飞行记录、进离场航线**三类文件。

**产品与设计思维**
- **大文件绝不走 MQTT**：协议用 `storage_config_get` 换临时凭证，设备直传对象存储，MQTT 只传「我传完了」的回调。这是 IoT 平台的架构常识，但写进需求文档时要明确「消息链路不承载文件内容」，否则后端很容易被photos 拖垮 Broker。
- **秒传 / 精简指纹是成本设计**：`tinny_fingerprint` + `fast-upload` 让重复文件不重复上传。对巡检类客户（每天同一条航线、同一个机位）能省下大量带宽与存储，是一个可以直接写进商业价值的功能点。
- **上传优先级暴露给业务**：`upload_flighttask_media_prioritize` 允许云侧指定「哪个任务的媒体先传」。这承认了带宽是稀缺资源，把调度权交给业务方——比如「刚发现缺陷的那架次必须先回传」。设计上应配套队列可视化与插队确认，而不是默默改优先级。
- **凭证是短时、按模块隔离的**：`expire` + `security_token` + `object_key_prefix`，一个设备拿到凭证也只能在指定前缀下写。需求文档的安全章节必须写清楚凭证有效期、前缀隔离与刷新时机。

---

### 3.6 实时直播与图传

**功能点**：云端发起/停止直播，切换舱内舱外相机与镜头（广角/变焦/红外），动态调整清晰度；支持 Agora / RTMP / GB28181 / WebRTC(WHIP) 四种推流协议。

**实际接口（[直播功能 Dock3](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/live.html)）**

全部走 `thing/product/{gateway_sn}/services` 下行，应答在 `.../services_reply`：

| Method | 关键参数 | 说明 |
| --- | --- | --- |
| `live_start_push` | `url_type`、`url`、`video_id`、`video_quality` | `url_type`: 0 声网 Agora / 1 RTMP / 3 GB28181 / 4 WebRTC；`video_quality`: 0 自适应 / 1 流畅(960×540,512K) / 2 标清(720P,1M) / 3 高清(720P,1.5M) / 4 超清(1080P,3~8M) |
| `live_stop_push` | `video_id` | 停止推流 |
| `live_camera_change` | `video_id`、`camera_position` | 0 舱内 / 1 舱外 |
| `live_lens_change` | `video_type` | `ir` 红外 / `normal` / `wide` 广角 / `zoom` 变焦 |
| `live_set_quality` | `video_id`、`video_quality` | 运行中动态调清晰度 |

`video_id` 格式固定为 `{sn}/{camera_index}/{video_index}`，例如 `1ZNDH1D0010098/39-0-7/normal-0`；`camera_index` 采用 `{type-subtype-gimbalindex}`（机场内外相机为 `165-0-7`）。RC Plus 3 另支持 `drc_live_lens_change`（走 `drc/down` / `drc/up`）。

司空 2 公有云的对应 REST 接口：`POST /openapi/v2.0/live-stream/start`（请求 `sn` / `camera_index` / `video_expire` / `quality_type`，返回 `data.url` + `data.url_type`，用对应供应商 SDK 拉流）。

**产品与设计思维**
- **「开播」被拆成协议无关的意图 + 协议相关的参数**：云只说「我要用哪路视频、什么质量、推到哪」，不关心设备怎么编码。四种 `url_type` 覆盖公有云、私有化与国标安防（GB28181），说明大疆把「客户已有监控平台」当一等场景。做选型时要先确认客户侧流媒体栈，再定 `url_type`。
- **清晰度可调是弱网体验设计**，不是画质偏好。`live_set_quality` 允许运行中降级，产品上应做成「自动自适应 + 用户手动覆盖」两级，并在 4G 链路质量（`wireless_link.4g_quality`）下降时给出提示。
- 官方文档明确提示：**Agora Token 含 `+` 等特殊字符，需 URL encode，否则 Pilot 解析失败**。这类「参数编码」细节属于联调高发问题，需求/接口文档里应单列注意事项。
- `video_id` 作为流的唯一标识贯穿 start / stop / quality / camera_change，是典型的**资源句柄**设计——先确定「操作哪一路」，再谈「做什么操作」。多机多镜头并发时，这个 ID 是前端状态管理的天然主键。

---

### 3.7 指令飞行与远程控制

**功能点**：云端申请飞行控制权后进入 DRC（Direct Remote Control）模式，进行一键起飞、flyto 飞向目标点、杆量控制、急停、负载控制（拍照/录像/变焦/云台/红外测温）、AI 目标识别与跟随、喊话器/探照灯控制等。

**实际接口（[指令飞行 Dock3](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/drc.html)）**

- 进入/退出：`drc_mode_enter` / `drc_mode_exit`（`drc_mode_enter` 下发 `mqtt_broker{address,client_id,username,password,expire_time,enable_tls}` 与 `osd_frequency` / `hsi_frequency`）
- 控制权：`cloud_control_auth_request`（弹窗请求授权，参数 `user_id` / `user_callsign` / `control_keys`）、`cloud_control_release`、`cloud_control_takeover`（抢夺）
- 飞行：`takeoff_to_point`、`fly_to_point`、`fly_to_point_update`、`fly_to_point_stop`、`drone_control`（杆量 `x/y/h/w` + `seq`）、`drone_emergency_stop`、心跳、POI 环绕
- 上行事件：`fly_to_point_progress`、`takeoff_to_point_progress`、`obstacle_avoidance_notify`、`drc_state_info` 系列
- 高频通道：`thing/product/{gateway_sn}/drc/down` / `drc/up`，不走普通 `services`，独立 MQTT 连接、1~30Hz 可调

远程控制模块（[Dock3 远程控制](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/remote-control.html)）覆盖：强制降落 / 紧急降落 / 急停、探照灯、喊话器（TTS、音量、播放进度 `drc_speaker_play_progress`）、PSDK 浮窗（`drc_psdk_floating_window_text`）、相机参数、AI 识别与跟随、夜景/夜航灯、红外照片格式（含电力行业标准 DLT-664）等 50+ 功能项。

**产品与设计思维**
- **控制权是一等公民，不是权限位**：请求授权会在遥控器上**弹窗**，由现场人员确认；还有「抢夺」与「释放」。`control_keys: ["flight"]` 把控制权按能力域细分（飞行权 / 负载权）。这套设计承认「云端和人可能同时在场」，用显式交接替代隐式覆盖。任何涉及远程操控的产品，都该把「谁在控制」做成全局可见的常驻状态。
- **控制链路与业务链路物理隔离**：进入 DRC 时设备会被下发一个**独立的 MQTT Broker 地址与临时账号**，高频 OSD/HSI 走 `drc/up`、杆量走 `drc/down`，不占用物模型 Topic。这是低延时控制的正确做法，也意味着后端要支持动态连接第二个 Broker，架构评估时容易漏。
- **`seq` 保证指令顺序**：杆量控制带递增序号，配套心跳与超时急停。这是「网络不可靠时如何保证不失控」的完整答案：顺序 + 存活检测 + 失效自动安全化。
- **安全动作分级**：急停 / 强制降落 / 紧急降落 / FTS 飞行终止系统是不同烈度的兜底手段，且各自有适用条件。需求文档必须写清触发条件、二次确认与审计日志，不能笼统写「支持紧急降落」。

---

### 3.8 地图元素与态势感知

**功能点**：云端维护点/线/面地图元素（标注、作业区域、障碍区），Pilot 端通过 WebSocket 实时同步；设备 OSD 定频广播给同一工作空间下的所有 Pilot。

**实际接口**

HTTPS（[地图元素](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/map-elements/create.html)）：

| 方法 | 路径 |
| --- | --- |
| POST | `/map/api/v1/workspaces/{workspace_id}/element-groups/{group_id}/elements` |
| PUT | `/map/api/v1/workspaces/{workspace_id}/elements/{id}` |
| GET | `/map/api/v1/workspaces/{workspace_id}/element-groups` |
| DELETE | `/map/api/v1/workspaces/{workspace_id}/elements/{id}` |

WebSocket 消息（[地图元素消息发布](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/websocket/map-elements/message-push.html)）：`mapElementCreate` / `mapElementUpdate` / `mapElementDelete` / `mapGroupRefresh`，`biz_code` 分别为 `map_element_create` / `map_element_update` / `map_element_delete` / `map_group_refresh`；资源内容用 **GeoJSON Feature** 表达（含 `geometry.type: LineString`、`properties.color` 等）。

态势感知消息（[消息发布](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/websocket/situation-awareness/message-push.html)）：`deviceOsd`（`biz_code: device_osd`，含经纬度/高度/朝向/速度）、`deviceOnline`、`deviceOffline`、`deviceUpdateTopo`。后三者推送空 `data`，**Pilot 收到后主动触发「获取设备拓扑列表」**。

**产品与设计思维**
- **「通知 + 拉取」（Invalidation + Refetch）**：上下线/拓扑变更的 WebSocket 消息不带数据，只发一个信号，让客户端去拉全量拓扑。这避免了广播内容过大、也避免了增量同步的一致性问题。是分布式前端同步里非常干净的取舍，值得直接复用。
- **REST 写 + WebSocket 读**：写操作走 HTTPS（可鉴权、可幂等、可审计），读扩散走 WebSocket（低延时、一对多）。两条通道职责清晰，不要图省事全用 WS。
- **GeoJSON 作为边界格式**：地图元素直接用标准 GeoJSON，三方云不必自造几何模型，可对接既有 GIS 系统。选型时这是很实在的集成成本节约。

---

### 3.9 运维与设备生命周期

**功能点**：无人值守机场的远程固件升级、配置下发、远程调试、日志拉取、解禁与飞行区管理。

**实际接口**

| 功能 | Method（Topic 见第 4 节通用规则） | 来源 |
| --- | --- | --- |
| 固件升级 | `ota_create`（下发 `devices[]{sn,product_version,file_url,md5,file_size,file_name,firmware_upgrade_type}`）、`ota_progress`（`current_step`: `download_firmware` / `upgrade_firmware`） | [固件升级](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/firmware.html) |
| 配置更新 | `config` | 官方仓库 `100.config.md` |
| 远程调试 | `debug_mode_open` / `debug_mode_close` / `cover_open` / `cover_close` / `cover_force_close` / `drone_open` / `drone_close` / `device_reboot` / `charge_open` / `charge_close` / `device_format` / `drone_format` / `esim_activate` / `esim_operator_switch` / `sdr_workmode_switch` / `alarm_state_switch` / `battery_store_mode_switch` / `supplement_light_open` / `supplement_light_close` 等 | 官方仓库 `70.cmd.md` |
| 远程日志 | `fileupload_start` / `fileupload_list` / `fileupload_update` / `fileupload_progress` | 官方仓库 `90.log.md` |
| 远程解禁 | `unlock_license_switch` / `unlock_license_update` / `unlock_license_list` | 官方仓库 `170.flysafe.md` |
| 自定义飞行区 | `flight_areas_update` / `flight_areas_get` / `flight_areas_sync_progress` / `flight_areas_drone_location` | 官方仓库 `130.custom-flight-area.md` |
| AirSense | `airsense_warning` | 官方仓库 `120.airsense.md` |

> 上述 `Method` 均取自 DJI 官方开源文档仓库 `dji-sdk/Cloud-API-Doc` 的 Dock 2 模块文档；官网 Dock 3/4 页面已确认同名功能模块存在，但具体方法名以对应机型文档为准。

**产品与设计思维**
- **运维接口的存在感来自「无人值守」**：机场部署在野外，开盖、充电、重启、格式化、eSIM 切换、补光灯开关全部要能远程做。这批接口粗略看像「杂项」，实际是**决定方案能否不派人到现场**的关键。做竞品对比或需求优先级时，应把它们作为独立能力域，而非塞进「其他」。
- **升级是异步长任务**：`ota_create` 立刻返回 `status: in_progress`，真实进度由 `ota_progress` 事件持续推送。Dock 4 起单次升级请求可同时包含地面站、机场、中继与飞行器，并新增 `upgrade_stage`（2 仅下载 / 3 仅升级）——把「下载」和「刷写」拆开，是为了在弱网环境下先攒好固件再选窗口升级。这是很成熟的现场运维思维。
- **调试模式是显式状态，不是接口权限**：`debug_mode_open/close` 与 `mode_code`（现场调试/远程调试/作业中）互相印证。同一时刻设备只能处于一种模式，需求里应写明「进入远程调试会阻塞自动作业」，并给出互斥提示。

---

### 3.10 生态扩展

**功能点**：第三方负载（PSDK）、机场边缘设备（ESDK）与云之间的自定义数据透传；Pilot 2 内嵌 H5 通过 JSBridge 与设备交互；第三方 App 集成。

官方模块：`PSDK 功能`、`PSDK 互联互通`、`ESDK 互联互通`、`JSBridge`、`第三方 App`、`空域安全`（地面站外接 RID 上报空域与目标信息）。

**产品与设计思维**：这是整套体系的「留白」。大疆把飞控、图传、任务做成确定性能力，把行业差异（电力、消防、测绘的专用传感器与业务逻辑）交给 PSDK/ESDK 透传通道。对平台型产品而言，**透传通道的稳定性与可观测性，比多提供十个内置功能更重要**——因为它决定了方案能不能覆盖长尾客户。

---

## 4. 接口清单速查

### 4.1 MQTT Topic 全表（14 条，[官方定义](https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/topic-definition.html)）

| Topic | 方向 | 用途 |
| --- | --- | --- |
| `thing/product/{device_sn}/osd` | 设备→云 | 定频属性（pushmode=0） |
| `thing/product/{device_sn}/state` | 设备→云 | 事件性属性（pushmode=1） |
| `thing/product/{gateway_sn}/services` | 云→设备 | 服务调用 |
| `thing/product/{gateway_sn}/services_reply` | 设备→云 | 服务应答（`result` 非 0 为错误 + `output`） |
| `thing/product/{gateway_sn}/events` | 设备→云 | 事件上报（含 `need_reply`） |
| `thing/product/{gateway_sn}/events_reply` | 云→设备 | 事件应答（`result`） |
| `thing/product/{gateway_sn}/requests` | 设备→云 | 设备主动请求（如索取 STS 凭证） |
| `thing/product/{gateway_sn}/requests_reply` | 云→设备 | 请求应答（`result` + `output`） |
| `sys/product/{gateway_sn}/status` | 设备→云 | 上下线 / 拓扑更新（`update_topo`） |
| `sys/product/{gateway_sn}/status_reply` | 云→设备 | 平台响应 |
| `thing/product/{gateway_sn}/property/set` | 云→设备 | 属性设置（仅 `rw`） |
| `thing/product/{gateway_sn}/property/set_reply` | 设备→云 | 设置结果（0 成功 / 1 失败 / 2 超时） |
| `thing/product/{gateway_sn}/drc/up` | 设备→云 | DRC 上行（高频 OSD、负载状态） |
| `thing/product/{gateway_sn}/drc/down` | 云→设备 | DRC 下行（杆量、负载控制） |

**消息公共字段**：`tid`（事务 UUID）、`bid`（业务 UUID）、`timestamp`（毫秒）、`gateway`（网关 SN）、`method`、`data`；事件额外带 `need_reply`。协议基于 **MQTT 5.0**，支持 QoS 0/1/2 与遗嘱消息。

### 4.2 HTTPS 接口全表（17 条 / 16 个唯一路径）

> 方向：**DJI Pilot 2 / 设备 → 三方云**。这些是三方云平台需要按 Schema 实现的接口，不是大疆提供的服务端。统一鉴权头：`x-auth-token`。

| # | 分组 | 方法 | 路径 |
| --- | --- | --- | --- |
| 1 | 地图元素 | POST | `/map/api/v1/workspaces/{workspace_id}/element-groups/{group_id}/elements` |
| 2 | 地图元素 | PUT | `/map/api/v1/workspaces/{workspace_id}/elements/{id}` |
| 3 | 地图元素 | GET | `/map/api/v1/workspaces/{workspace_id}/element-groups` |
| 4 | 地图元素 | DELETE | `/map/api/v1/workspaces/{workspace_id}/elements/{id}` |
| 5 | 航线管理 | GET | `/wayline/api/v1/workspaces/{workspace_id}/waylines` |
| 6 | 航线管理 | POST | `/storage/api/v1/workspaces/{workspace_id}/sts` |
| 7 | 航线管理 | GET | `/wayline/api/v1/workspaces/{workspace_id}/waylines/{id}/url` |
| 8 | 航线管理 | GET | `/wayline/api/v1/workspaces/:workspace_id/waylines/duplicate-names` |
| 9 | 航线管理 | POST | `/wayline/api/v1/workspaces/{workspace_id}/upload-callback` |
| 10 | 航线管理 | POST | `/wayline/api/v1/workspaces/{workspace_id}/favorites` |
| 11 | 航线管理 | DELETE | `/wayline/api/v1/workspaces/{workspace_id}/favorites` |
| 12 | 媒体管理 | POST | `/media/api/v1/workspaces/{workspace_id}/fast-upload` |
| 13 | 媒体管理 | POST | `/media/api/v1/workspaces/{workspace_id}/files/tiny-fingerprints` |
| 14 | 媒体管理 | POST | `/storage/api/v1/workspaces/{workspace_id}/sts`（与 #6 同一路径，按模块复用） |
| 15 | 媒体管理 | POST | `/media/api/v1/workspaces/{workspace_id}/upload-callback` |
| 16 | 媒体管理 | POST | `/media/api/v1/workspaces/{workspace_id}/group-upload-callback` |
| 17 | 态势感知 | GET | `/manage/api/v1/workspaces/{workspace_id}/devices/topologies` |

响应统一包裹 `{ code, message, data }`，列表统一分页 `{ list, pagination{page,page_size,total} }`。

### 4.3 WebSocket 消息（8 条）

| 通道 | Message | biz_code |
| --- | --- | --- |
| 地图元素 | `mapElementCreate` / `mapElementUpdate` / `mapElementDelete` / `mapGroupRefresh` | `map_element_create` / `map_element_update` / `map_element_delete` / `map_group_refresh` |
| 态势感知 | `deviceOsd` / `deviceOnline` / `deviceOffline` / `deviceUpdateTopo` | `device_osd` / `device_online` / `device_offline` / `device_update_topo` |

消息体含 `biz_code` / `version` / `timestamp` / `data`。

### 4.4 关键 MQTT Method 速查（按能力域）

| 能力域 | Method |
| --- | --- |
| 设备/组织 | `update_topo`、`airport_organization_bind`、`airport_organization_get`、`airport_bind_status` |
| 告警 | `hms`、`airsense_warning`、`device_exit_homing_notify`、`obstacle_avoidance_notify`、`ota_progress` |
| 航线任务 | `flighttask_prepare`、`flighttask_execute`、`flighttask_pause`、`flighttask_recovery`、`flighttask_undo`、`flighttask_stop`、`flighttask_ready`、`flighttask_progress`、`flighttask_progress_get`、`flighttask_resource_get`、`flighttask_create`（废弃）、`return_home`、`return_home_cancel`、`return_specific_home`、`return_home_info`、`in_flight_wayline_progress` |
| 媒体 | `storage_config_get`、`file_upload_callback`、`upload_flighttask_media_prioritize`、`highest_priority_upload_flighttask_media`、`fileupload_start` / `fileupload_list` / `fileupload_update` / `fileupload_progress` |
| 直播 | `live_start_push`、`live_stop_push`、`live_camera_change`、`live_lens_change`、`live_set_quality`、`drc_live_lens_change` |
| 指令飞行 | `drc_mode_enter`、`drc_mode_exit`、`cloud_control_auth_request`、`cloud_control_release`、`drone_control`、`fly_to_point_progress`、`takeoff_to_point_progress`、`drc_psdk_floating_window_text`、`drc_speaker_play_progress` |
| 运维 | `ota_create`、`config`、`debug_mode_open` / `debug_mode_close`、`cover_open` / `cover_close`、`device_reboot`、`device_format`、`esim_activate`、`unlock_license_*`、`flight_areas_*` |

### 4.5 司空 2 OpenAPI V2.0（RESTful，方向相反）

鉴权：`X-User-Token` + `X-Project-Uuid`（多数接口 header 必带），另有 `X-Language`、`X-Request-Id`。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/openapi/v2.0/system_status` | 查询系统状态 |
| GET | `/openapi/v2.0/project?usage=complete&sort_column=create_time&sort_type=desc&page=1&page_size=20` | 获取组织下项目列表 |
| POST | `/openapi/v2.0/live-stream/start` | 开启直播（返回 `data.url` + `data.url_type`） |

V2.0 功能分组（[官方功能列表](https://fh.dji.com/user-manual/cn/custom-development/open-api/public-cloud-v2.html)）：组织/项目/成员查询、设备信息查询（含历史拓扑、HMS、物模型、图传清晰度）、飞行任务（创建/列表/详情/轨迹/媒体/飞行记录/操作日志/AI 飞行告警）、实时控制（控制权状态/获取/相机切换）、直播与转发（码流转发器 CRUD）、航线查询、模型重建、开放建模。完整接口列表在 [Apifox 接口文档](https://s.apifox.cn/4de4a239-c2cc-4572-9b65-90738289f37a)。

---

## 5. 产品与设计思维专题（10 条可迁移的结论）

1. **「协议」不是「服务」**。上云 API 交付的是一份契约文档，不是可调用的 SaaS。三方要自建 MQTT Broker、物模型解析器、REST 服务、对象存储与 WebSocket 网关。评估接入成本时，应按「建一套平台」而非「对接几个接口」来排期。
2. **双向通道各有职责，不要混用**。下行控制用 MQTT `services`，上行状态用 `events`/`osd`，大文件用对象存储直传，前端扩散用 WebSocket，设备主动索取凭证用 `requests`。每条通道都是为了解决特定的方向性、可靠性或带宽问题。
3. **状态快照优于增量事件（在高丢包场景）**。`update_topo` 一次重建整棵设备树，`deviceOnline` 只发空信号让客户端重新拉全量。两者结合，既省带宽又不会因丢包产生永久不一致。
4. **把 ID 分层**。`tid` 管单次通信配对，`bid` 管长流程状态机，`workspace_id` 管租户，`gateway_sn` / `device_sn` 管路由，`device_model_key` 管能力。缺任何一层，都会在重试、去重、多租户隔离上出问题。
5. **可靠性应可配置，而非一刀切**。`need_reply` 让「哪些事件必须确认」成为业务策略；`pushmode` 让「哪些数据可丢」成为设备侧声明。比全局 QoS1 更省资源，也更贴合业务语义。
6. **告警设计要处理「风暴」与「自愈」**。`imminent` 字段直接承认了瞬时告警的存在。产品需配套抑制窗口、恢复事件、合并策略与去重键；同时区分**设备上报型告警**与**平台推导型告警**（离线、超时未归巢），后者靠心跳与拓扑推导，不依赖设备上报。
7. **长任务必须是显式状态机**。`flighttask_prepare → flighttask_ready → flighttask_execute → flighttask_progress(50+ steps) → ok/failed/partially_done`，加上 `break_point` 断点续飞。UI 上应展示「当前步骤语义」而非裸百分比，并提供恢复/重来/放弃三种出口。
8. **控制权与安全动作要显式化**。授权弹窗、控制权抢夺/释放、独立 DRC Broker、`seq` 序号、心跳、分级急停——本质是「人机共存时的责任边界」。任何远程操控功能，都应有全局可见的「当前控制者」与完整审计。
9. **机型 × 固件版本矩阵是需求文档的一等公民**。空中下发航线、蛙跳任务、DLT-664 红外格式、Dock 4 的三类文件上传……都是随版本逐批开放的。功能清单不带版本矩阵，落地必然出现「有按钮没效果」。
10. **从协议到产品的抽象升级，是大疆自己给出的答案**。上云 API 2 用 DaaS SDK（面向对象、协议无感、链式调用）+ 开箱即用前端组件（驾驶舱、航线编辑器、飞行记录、设备管理维保）+ 设备模拟器 + AI Plugin，把「从零封装协议」变成「组装业务」。这说明 v1 的真实痛点是**抽象层级太低**：Topic/Method 是给通信工程师的，不是给业务开发者的。做平台产品时，判断该不该加一层，就看目标用户是在处理「消息」还是在处理「业务对象」。

### 5.1 给需求文档（SDD / PRD）的检查清单

- [ ] 明确本项目走哪条链路：Pilot 上云 / 机场上云 / 司空 2 OpenAPI，三者接口完全不同
- [ ] 列出需自建的 HTTPS 接口清单（第 4.2 节）与统一鉴权方案 `x-auth-token`
- [ ] 定义 `tid` / `bid` 的生成、透传、日志与排障查询能力
- [ ] 告警需求按 `level × module × in_the_sky × imminent × code` 建订阅规则矩阵
- [ ] 明确告警字典（hms.json）的维护方、版本管理与「未知码」兜底
- [ ] 区分设备上报型 / 平台推导型告警，分别定义判定、去重、恢复条件
- [ ] 定义 `need_reply = 1` 事件的应答超时与重传策略
- [ ] 任务状态机与 `current_step` 到业务语义的映射表
- [ ] 机型 × 最低固件版本支持矩阵（直接引用官方发布记录）
- [ ] 对象存储 STS 凭证有效期、前缀隔离、刷新与撤销
- [ ] 控制权归属的全局状态展示、交接确认与审计日志
- [ ] 急停 / 强制降落 / FTS 的触发条件、二次确认、权限与留痕
- [ ] 明确「Demo 代码不得用于生产」，并完成安全自查

---

## 6. 边界、风险与待核实项

| 项 | 说明 |
| --- | --- |
| 未做真实调用 | 无 App ID / App Secret / License，本研究的接口均来自官方文档，未做实机联调验证 |
| **Demo 停维** | 官方公告：[Cloud-API-Demo-Web](https://github.com/dji-sdk/Cloud-API-Demo-Web) 与 [DJI-Cloud-API-Demo](https://github.com/dji-sdk/DJI-Cloud-API-Demo) 已停止更新与技术支持；官方明确提示「非生产级解决方案，可能存在数据泄露、未授权访问等隐患」，禁止直接暴露于公网 |
| **文档源版本差** | 开源仓库 `dji-sdk/Cloud-API-Doc` master 仅含 Dock 1 / Dock 2 模块文档；官网文档站已含 Dock 3 / Dock 4 / O4 地面站 / Matrice 5TD。凡涉及 Dock 2 仓库提取的 Method，均已在正文标注，落地前须在对应机型官网页面复核 |
| 能力碎片化 | 同一功能模块在不同机型、不同固件下支持的 Method 不同；`device_model_key` 与 `thing_version` 需参与能力判定 |
| 上云 API 2 细节未展开 | 其 SDK 详细 API 位于[下载中心](https://developer.dji.com/doc/cloud-api-2-tutorial/cn/13.downloads.html)与 [Apifox 常见问题](https://s.apifox.cn/0b65cc12-6cf6-4493-90ff-b4b3636f800d)，本次仅核实产品定位与关键特性，未逐条枚举 SDK 方法 |
| 司空 2 OpenAPI | 完整接口列表托管在 Apifox，本文仅列出官方用户手册中出现的 3 个示例路径与 9 个功能分组 |
| 消费级机型 | 上云 API 面向行业级/专业级设备，消费级无人机不支持 |

---

## 附录 A：官方来源索引

| 内容 | 链接 |
| --- | --- |
| 开发者平台首页（SDK 全景与版本） | https://developer.dji.com/cn/ |
| 上云 API 文档首页（版本发布记录、完整目录） | https://developer.dji.com/doc/cloud-api-tutorial/cn/index.html |
| MQTT 基础概念 | https://developer.dji.com/doc/cloud-api-tutorial/en/overview/basic-concept/mqtt.html |
| Topic 定义 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/topic-definition.html |
| 产品支持 / device_model_key | https://developer.dji.com/doc/cloud-api-tutorial/cn/overview/product-support.html |
| Dock 3 设备属性 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/properties.html |
| Dock 3 设备管理 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/device.html |
| Dock 3 组织管理 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/organization.html |
| Dock 3 直播功能 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/live.html |
| Dock 3 媒体管理 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/media.html |
| Dock 3 航线管理 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/wayline.html |
| Dock 3 HMS 管理 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/hms.html |
| Dock 3 固件升级 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/firmware.html |
| Dock 3 指令飞行（DRC） | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/drc.html |
| Dock 3 远程控制 | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/dock-to-cloud/mqtt/dock/dock3/remote-control.html |
| 获取航线文件列表（HTTPS） | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/waypoint-management/obtain-waypointfile-list.html |
| 创建地图元素（HTTPS） | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/map-elements/create.html |
| 文件快传（HTTPS） | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/media-management/fast-upload.html |
| 精简指纹（HTTPS） | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/https/media-management/obtain-exited-tiny-fingerprint.html |
| 地图元素 WebSocket | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/websocket/map-elements/message-push.html |
| 态势感知 WebSocket | https://developer.dji.com/doc/cloud-api-tutorial/cn/api-reference/pilot-to-cloud/websocket/situation-awareness/message-push.html |
| 上云 API 2 | https://developer.dji.com/doc/cloud-api-2-tutorial/cn |
| 司空 2 公有云 OpenAPI V2.0 | https://fh.dji.com/user-manual/cn/custom-development/open-api/public-cloud-v2.html |
| Mobile SDK V5（Pilot 插件） | https://developer.dji.com/mobile-sdk-v5 |
| 官方开源文档仓库 | https://github.com/dji-sdk/Cloud-API-Doc |
| 官方开源文档仓库（上云 API 2） | https://github.com/dji-sdk/Cloud-API-2 |
| 机场 SDK 支持官方说明 | https://support.dji.com/help/content?customId=zh-cn03400006453&documentType=artical&lang=zh-CN |

## 附录 B：字段速查

| 场景 | 关键字段 |
| --- | --- |
| 直播协议 `url_type` | `0` Agora / `1` RTMP / `3` GB28181 / `4` WebRTC(WHIP) |
| 直播质量 `video_quality` | `0` 自适应 / `1` 流畅 960×540 512K / `2` 标清 720P 1M / `3` 高清 720P 1.5M / `4` 超清 1080P 3~8M |
| 视频流 ID | `{sn}/{camera_index}/{video_index}`，`camera_index` = `{type-subtype-gimbalindex}`；机场内外相机 `165-0-7` |
| 镜头 `video_type` | `ir` 红外 / `normal` 默认 / `wide` 广角 / `zoom` 变焦 |
| 相机位置 `camera_position` | `0` 舱内 / `1` 舱外 |
| HMS `level` | `0` 通知 / `1` 提醒 / `2` 警告 |
| HMS `module` | `0` 飞行任务 / `1` 设备管理 / `2` 媒体 / `3` HMS |
| 对象存储 `provider` | `ali` 阿里云 / `aws` 亚马逊云 / `minio` MinIO |
| 地图元素 `resource.type` | `0` pin 点 / `1` 线 / `2` 面；内容用 GeoJSON（`geometry` + `properties{clampToGround,is3d,color}`） |
| 固件升级类型 | `2` 一致性升级 / `3` 普通升级 / `4` PSDK 升级 |
| 升级阶段 `upgrade_stage`（Dock 4） | `2` 仅下载 / `3` 仅升级 |
| 设备 `mode_code` | `0` 空闲 / `1` 现场调试 / `2` 远程调试 / `3` 固件升级中 / `4` 作业中 / `5` 待标定 |
| 任务状态 `status` | `sent` / `in_progress` / `paused` / `ok` / `failed` / `partially_done` / `canceled` / `rejected` / `timeout` |
| 公共字段 | `tid` / `bid` / `timestamp` / `gateway` / `method` / `data`，事件另带 `need_reply` |

---

*本文档由 WorkBuddy 基于 DJI 官方文档整理，接口名称与路径均经官方文档逐项核对。落地开发前请以对应机型、对应固件版本的官方页面为最终依据。*
