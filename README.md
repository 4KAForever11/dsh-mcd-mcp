# dsh-mcd-mcp

**简体中文** · [English](README.en.md) · [繁體中文](README.zh-TW.md)

把**麦当劳中国 MCP**(`https://mcp.mcd.cn`)接进 DeepSeek Harness:
粘一次自己的 Token,远端**全部**工具自动变成 DSH 原生工具(`mcd_` 前缀),模型可以查券、点餐、核价和创建订单。

> Token 由你自己去 <https://open.mcd.cn/mcp> 生成,插件不内置任何凭证。

[![@4KAForever11/dsh-mcd-mcp 趋势：GitHub 星标与 npm 下载](https://www.dsh.so/zh/embed/trend/dsh-mcd-mcp.svg)](https://www.dsh.so/zh/artifact/dsh-mcd-mcp/)

## 装

从 npm 装(推荐):

```bash
npm install -g dsh-mcd-mcp
dsh plugin --profile <你的 profile> add dsh-mcd-mcp
```

或从本地目录装:

```bash
dsh plugin --profile <你的 profile> add ./dsh-mcd-mcp
```

或在 DSH 里用 `plugin_manager`(`action: install_bundle`)指向包名或本目录。

装完重启一次 `dsh web`,打开 **设置 → 麦当劳 MCP**,把 Token 粘进去点「保存并连接」。

## 它做了什么

| 层 | 内容 |
| --- | --- |
| 协议 | 自带最小 MCP 客户端:JSON-RPC 2.0 + Streamable HTTP,握手 → `tools/list` → `tools/call`,兼容 `application/json` 与 `text/event-stream` 两种响应 |
| 工具 | 远端工具**动态**注册成 `mcd_<原名>`(远端增删工具,重启即同步,不用改代码) |
| 兜底 | `mcd_call` 可直接按远端原名调用,`mcd_tools` 列清单 |
| 预算规划 | `mcd_plan_order` 对最多 5 个候选调用官方 `calculate-price`,按实时报价和预算比较 |
| 自检 | `mcd_status` / `mcd_test` 两个常驻工具 + 设置页「测试连接」按钮 |
| 存储 | Token 落在 `~/.dsh/dsh-mcd-mcp.json`(0600),不进对话上下文、不写进设置 patch |

常驻管理工具(没有 Token 也能用,会明确告诉你"还没配置"):

- `mcd_status` — 是否已配置、已注册多少工具、最近一次同步/错误
- `mcd_test` — 握手 + 拉清单,返回耗时、工具数量、失败原因
- `mcd_tools` — 远端全部工具的名称与说明
- `mcd_call` — 按远端原名直调,参数原样透传
- `mcd_plan_order` — 核价并比较候选餐单,不会创建订单

### 预算候选规划

先查询当前门店的菜单、套餐和可用优惠,再把 1 到 5 个候选方案及其 `calculate-price` 原始参数交给 `mcd_plan_order`。插件逐项向麦当劳 MCP 核价,按官方返回的分排序,并标出预算内最低报价。下面的编码仅为占位符,实际使用时要换成当前查询结果。

**示例 1:预算内比较两种组合**

用户想在 35 元内比较普通组合和套餐组合。所有候选使用同一门店;每个 `quoteArgs` 都按当前 `calculate-price` 工具的参数填写。

```json
{
  "budgetYuan": 35,
  "candidates": [
    {
      "label": "汉堡加小食",
      "quoteArgs": {
        "storeCode": "门店编码",
        "orderType": 1,
        "beType": 1,
        "items": [
          { "productCode": "汉堡编码", "quantity": 1 },
          { "productCode": "小食编码", "quantity": 1 }
        ]
      }
    },
    {
      "label": "套餐组合",
      "quoteArgs": {
        "storeCode": "门店编码",
        "orderType": 1,
        "beType": 1,
        "items": [{ "productCode": "套餐编码", "quantity": 1 }]
      }
    }
  ]
}
```

返回结果会列出每个有效候选的官方报价和是否在预算内,并给出预算内最低价。若两种方案都超过 35 元,会提示“没有候选方案符合预算”并显示其中最低报价。

**示例 2:不设预算,只按官方报价从低到高比较**

省略 `budgetYuan` 即可只比较价格。候选仍须来自同一家门店,且最多 5 个。

```json
{
  "candidates": [
    {
      "label": "选项 A",
      "quoteArgs": {
        "storeCode": "同一家门店编码",
        "orderType": 1,
        "beType": 1,
        "items": [{ "productCode": "餐品 A 编码", "quantity": 1 }]
      }
    },
    {
      "label": "选项 B 两份",
      "quoteArgs": {
        "storeCode": "同一家门店编码",
        "orderType": 1,
        "beType": 1,
        "items": [{ "productCode": "餐品 B 编码", "quantity": 2 }]
      }
    }
  ]
}
```

**示例 3:优惠券参与核价**

先用当前门店和订单场景查询可用优惠,再根据远端 `calculate-price` 工具当前公开的参数构造候选。把该工具所需的完整原始参数放进对应候选的 `quoteArgs`,插件会按官方返回金额比较;不要自行猜测券字段或根据券面金额估价。若券相关参数格式不确定,先调用 `mcd_tools` 查看当前工具说明。

仅支持同一家门店的到店自取。结果只比较传入的候选,不保证穷举全菜单或找到全局最低价;缺少有效官方报价的候选会单独列出,不会按 0 元参与排序。此工具只核价,不创建订单。

## 工具注解(读写提示)

**每一个**工具——5 个内置工具加全部动态远端工具——都带齐四项注解,值是明确的 `true` / `false`,不省略、不写 `undefined`:

| 注解 | 含义 |
| --- | --- |
| `readOnlyHint` | 只读,不产生副作用 |
| `destructiveHint` | 会造成破坏性、不可撤销的变更 |
| `idempotentHint` | 重复执行结果一致,可安全重试 |
| `openWorldHint` | 与外部世界交互(远端点餐服务,恒为 `true`) |

远端工具的两级来源:远端 `tools/list` 若自带 `annotations`,逐项取用;**缺项才按名字推断**——`query_` / `list_` / `get_` / `calculate_` 之类前缀,或 `_list` / `_detail` / `_coupons` / `_stores` 之类后缀判为只读;`create-order`、`party-order-create`、`delivery-create-address`、`mall-create-order` 等写操作判为可写;`cancel-order`、`draw-lottery` 额外标 `destructive`;未知工具一律保守处理为「可写、不幂等」,绝不冒充只读。

按官方 35 个工具实测:28 个只读、7 个可写,其中 `cancel_order` 与 `draw_lottery` 带破坏性标记。

注解落在两处,宿主投影后都不丢:工具定义上的 `annotations` 字段,以及描述末尾一行机器可读的 `hints: readOnly=… destructive=… idempotent=… openWorld=…`。每条工具还带 `presentCall`,返回 DSH 的调用类型(`read` / `edit` / `delete`),DSH 在执行前就能标出读写性质。

## 端点与限流

- 端点默认 `https://mcp.mcd.cn`,可在设置页改。
- 无 Token / Token 无效时远端返回 **401 或 403**,插件会把它们翻译成「Token 无效或已过期」而不是静默空清单。
- 429(限流,官方约 600 次/分钟)自动退避重试两次;其他错误不重试,避免重复下单之类的副作用。

## 凭证安全

**仓库里不含、也不会包含任何 Token。** 具体做法：

- Token 只存在你本机的 `~/.dsh/dsh-mcd-mcp.json`（权限 0600），该路径在 `.gitignore` 里被显式排除；
- 测试用的是本地 mock 服务器和假 Token，不读也不写你的真实配置；
- `npm test` 会先跑 `scripts/check-secrets.mjs`：扫描所有被 git 跟踪的文件，既查常见凭证形态（Bearer / `sk-` / `ghp_` / AWS key 等），也拿你本机真实 Token 原文逐行比对，命中就直接失败并退出；
- 想单独查一遍：`npm run check:secrets`。

## 开发

```bash
npm test          # 先做凭证扫描,再跑 node --test(自带 mock MCP 服务器,不联网)
```

测试用本地 mock 覆盖:参数 schema 转换、握手与会话头、动态注册、真实 `tools/call`、预算/候选边界与官方报价解析、无 Token 降级、401 归因、SSE 响应解析、设置页路由(含非回环拒绝)。

## 许可

MIT

[![M8ven Score](https://m8ven.ai/badge/mcp/4kaforever11-dsh-mcd-mcp-1f4487?v=7f892b4c39fb3b39504f03d1b0f0ae74)](https://m8ven.ai/mcp/4kaforever11-dsh-mcd-mcp-1f4487?s=readme)
[![dsh.so risk](https://cdn.dsh.so/badge/dsh-mcd-mcp.svg)](https://www.dsh.so/artifact/dsh-mcd-mcp/?ref=badge)

