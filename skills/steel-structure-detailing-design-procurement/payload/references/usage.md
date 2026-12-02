# 调用组件使用说明

## 当前验收状态

本目录查询脚本以项目既有世舶 Agent 查询组件为基础，仅调整了帮助文字与钢结构深化设计默认关键词。本次制作未运行查询脚本、未读取密钥、未发送业务 API 请求。脚本执行、钢结构关键词召回效果、账户授权、接口实际响应及目标平台运行均未验证。

## 前提与凭据

- Python 3；脚本仅使用标准库，不自动安装依赖。
- 从运行平台安全凭据库或受限环境变量读取 `BBIAO_API_KEY`。不得将密钥放入命令行参数、脚本、聊天或普通日志。
- `BBIAO_SERVER_URL` 可选，默认 `https://gate.gov-bid.com`。自定义 HTTPS 域名须经用户确认并使用 `--allow-server-host <已确认主机名>` 显式允许；脚本阻止重定向以防凭据转发。
- 缺少密钥时停止，不发业务请求。`--dry-run` 仅预览查询计划、不联网；本次未运行任何模式。

## 查询入口和默认范围

以下为使用示例，不代表本次已经执行：

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area 江苏 --page-size 10
python scripts/query_bid.py query --keyword "钢结构施工图深化|钢结构加工详图设计" --classes "采购意向,招标信息"
python scripts/query_bid.py query --start-date 2026-09-01 --end-date 2026-10-01 --page 2
python scripts/query_bid.py analysis --area 江苏
python scripts/query_bid.py detail --id <实际记录ID> --publish-time "<实际发布时间>" --include-content
```

默认关键词：`钢结构深化设计|钢结构施工图深化|钢结构加工详图设计|钢结构制作详图|钢构件深化设计服务|钢结构节点深化设计`。可用 `--keyword` 覆盖；Agent 接口关键词中空格表示 AND、竖线表示 OR。记录 ID 和发布时间必须来自真实响应或用户文件，不得照抄占位文本。

- `query` 默认全国近30个自然日（含执行日、Asia/Shanghai）、第1页、每页10条，类别 `采购意向,招标信息`。
- `analysis` 默认近6个月、最多5页作为样本；不将有限样本称为市场总体。
- 接口无已核实的钢结构深化设计专属分类字段；关键词命中需依据返回标题/正文筛选。钢材采购、加工制造、构件供货或安装包内履约深化不自动归为独立设计服务采购。
- 返回 JSON 含条件、记录、分页状态、调用次数及错误类别。优先复用列表已有字段；未核实正文标“待核验”，不自动下载全部附件。
- 字段、响应及分页契约见同目录 `bbiao-api-contract-v1.112.md`。其依据为用户提供的 v1.112 文档，不证明当前服务可用或账户授权有效。

## 失败处理

缺密钥、鉴权/权限/额度错误、业务失败或响应结构异常均不得当作无结果。不得反复调用绕过权限或额度限制。向普通使用者简短说明是否发出请求、失败原因及下一步；接口维护问题由维护方处理。
