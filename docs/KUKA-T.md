# Kuka-T 在反代中不可用的原因分析（2026-12-03）

## 背景
- 12/3 12:00–12/17 12:00，TRAE 中国版上线匿名活动模型 **Kuka-T**，任务 Token 全免（当日额度次日 0 点恢复）。
- 现象：APP 里能选 Kuka-T 并正常发消息；`/v1/models` 里没有它；强行用 `model=Kuka-T` 调反代返回
  `4001 / 4023`。

## 一、模型清单：同源，能拿到
- 反代 `GET /api/remote/v1/models?functions=solo_agent_remote,solo_work_remote,solo_design_remote`
  返回 43 个模型 / 3 组，Kuka-T 在 `solo_agent_remote` 组首位。
- APP 的 `model.listModels({functions:"solo_agent_remote,solo_work_remote,solo_design_remote", show_custom_model:true})`
  就是同一接口，本机缓存里的三个组名与之一一对应。
- 所以「APP 有、网关拿不到模型」不成立；`/v1/models` 里没有 Kuka-T，是因为 **本地快照 `trae_catalog_cn.json`
  停留在 2026-10（generated_at=1792345773）**，而快照只收录 chat 面模型，Kuka-T 只在 solo 面。

## 二、真正的差异：通道不同
用 CUA 在 APP 内实测（账号 …6291，模型 Kuka-T，2026-12-03 15:46）：

- APP 界面返回「排队提醒：当前模型请求量较高，你目前排在 2433 位」→ **服务端正常受理**。
- `renderer.log` 记录：`message_type="task"`、`chat_process_version="v4"`、
  `agent_process_support="v3"`、**`agent_task_service_strategy="cloud_agent"`**、
  `agent_runtime_implementation="harness"`；本地 RPC 只有 `service=lite, method=subscribe_events`。

结论：**Kuka-T 走的是 Agent 任务流（`/api/agent/v3/create_agent_task` + 订阅事件），
不是反代实现的 `POST /api/agent/v3/llm_utils_chat` 精简聊天通道。**

对照实验（同一 `llm_utils_chat` 通道、同一 body）：
| 模型 | function | 结果 |
|---|---|---|
| GLM-5.3 | solo_work_lite | 200，正常出字 |
| Seed-Code | solo_agent_remote | 200，正常出字 |
| Kuka-T | solo_agent_remote / solo_work_lite / solo_agent | 4001 param is invalid |

说明设备标识、鉴权、function 选择都正常，只有 Kuka-T 被拒 → 通道级不匹配，不是参数笔误。

补充：Kuka-T 是全量 125 条模型配置中**唯一** `features.activity_free.enable=true`
（`activity_id: Kuka-T_2026_12`）的模型，推测云端对其有活动额度校验；但这不是 4001 的根因，
根因是它压根不在 `llm_utils_chat` 这条通道上。

## 三、若以后要做（未实施）
1. 必须实现 Agent 任务通道：`create_agent_task`（携带 agent_type/model_info/tools/scene_params 等）
   + `subscribe_events` 消费任务事件流。
2. 字段不能靠猜：APP 的请求由本地 Rust harness（`Resources/app/modules/ai-agent/libharness.dylib`）发出，
   建议先抓一次真实请求（`HTTPS_PROXY` 探针 → mitm，或 attach 调试），对照复刻。
3. 注意 TTNet：扩展侧网络走 `libsscronet.dylib`，不一定尊重系统代理。

## 四、顺带修复（已提交 2acf45c）
- `_refresh_catalog.py`：支持 macOS 路径（`~/Library/Application Support`）；
  选缓存行时优先含 `chat_v3` 的行（新版客户端会出现 `:` 结尾的新 schema 行，误选会导致 chat 面丢失）。
- 未刷新 `trae_catalog_cn.json`（保持线上一致）；需要时执行
  `python3 _refresh_catalog.py --realm cn` 即可，会新增 GLM-5.4、Kimi-K3.1-Pro、Qwen4-Max 等，
  同时下线部分旧模型。
