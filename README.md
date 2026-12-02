# Business Logic Review

面向 Codex / Agent 的业务逻辑梳理技能。用页面观察、代码实现和已确认规则核对业务流程、跨端交接、权限边界、状态和统计口径。支持存量梳理、差异排查、流程串讲、规则评审和变更影响评估。

完整梳理默认生成中文业务文档、离线交互流程图与架构自适应测试矩阵（含正常主干与非标准边界/状态守卫/单测用例），写入目标项目的 `business-docs/业务梳理/`，并在同级 `business-docs/启动部署/` 生成各端及支撑服务的启动部署说明；下游可无缝衔接同系列 QA 与修复技能，统一归档到目标项目根目录 `business-docs/` 下：

```text
{project-root}/business-docs/
├── 业务梳理/   # business-logic-review：{topic}业务梳理.md、{topic}逻辑流程图.html、{topic}测试矩阵.md
├── 启动部署/   # business-logic-review：{topic}启动与部署.md
├── 测试底稿/   # business-logic-qa：{module}-测试底稿.md
└── 修复记录/   # business-logic-fix：{topic}-修复记录.md
```

- [`business-logic-review`](https://github.com/VipMason/business-logic-review)：业务梳理 + 离线流程图 + 启动部署说明 + `{topic}测试矩阵.md`
- [`business-logic-qa`](https://github.com/VipMason/business-logic-qa)：消费测试矩阵或独立扫描，按环境护栏执行 UI + Unit/API 双轨测试，输出 7 列测试底稿并精准回写梳理结果
- [`business-logic-fix`](https://github.com/VipMason/business-logic-fix)：独立或按测试底稿定位根因、同源横扫多端、规则歧义门禁、补回归测试与构建验证

## 安装与使用

需要支持本地技能的 Codex（或兼容 Agent 工具）、Git，以及 Python 3.10 或更新版本。构建脚本使用 Python 标准库，流程图使用原生 HTML、CSS 和 JavaScript。本技能自身没有数据库、环境变量、API 密钥或外部运行服务需要配置。

```powershell
# 方式 A：通过 skills CLI 安装
npx skills add VipMason/business-logic-review

# 方式 B：克隆到 Codex 本地技能目录
git clone https://github.com/VipMason/business-logic-review.git "$env:USERPROFILE/.codex/skills/business-logic-review"
Set-Location "$env:USERPROFILE/.codex/skills/business-logic-review"
python scripts/build_flowchart.py selftest
```

在目标项目的聊天里调用 `$business-logic-review`，并指定要梳理的业务。例如：

> 使用 $business-logic-review 梳理预约、支付和取消流程，标出前端、后端及支付系统之间的交接，并生成测试矩阵。

已有 Git 克隆可以用 `git pull --ff-only` 更新，再运行 `python scripts/build_flowchart.py selftest`。

## 构建与校验

通常由技能生成流程数据并执行这些命令。手动操作时，将示例文件名换成实际路径。JSON 输入遵循[流程图格式](references/html-flowchart.md)，可以放在临时目录。

```powershell
python scripts/build_flowchart.py build --input flow.json --output flow.html --markdown review.md --strict-warnings
python scripts/build_flowchart.py verify --html flow.html --markdown review.md --strict-warnings
```

构建后，在浏览器中打开 HTML 文件即可使用，无需启动服务。

## 证据与隐私

仓库内示例为通用示例。技能按任务在本地读取证据，构建脚本将输入的流程数据嵌入 HTML 并写到指定路径。分享 Markdown 或 HTML 前，请检查证据、截图和链接是否含有凭证、可识别记录或内部地址。自定义 HTML 模板包含可执行的浏览器代码，只使用受信任的模板。

从 [SKILL.md](SKILL.md) 查看工作流程，从[文档规范](references/doc-template.md)、[测试矩阵规范](references/test-matrix-template.md)、[流程图规范](references/html-flowchart.md)和[启动部署规范](references/startup-deployment.md)查看交付格式。

## 版本记录

- **v0.2.1** · 默认产物目录统一调整为 `{project-root}/business-docs/` 下按子文件夹分放：`业务梳理/`、`启动部署/`。
- **v0.2.0** · 新增架构自适应 `{topic}测试矩阵.md` 交付契约（8 大标准与非标准场景维度、`P0/P1/P2` 分级、`[UI]/[API]/[Unit]/[Job]` 分层）、`S/R/Q/T` 追踪编号，以及与 [`business-logic-qa`](https://github.com/VipMason/business-logic-qa) / [`business-logic-fix`](https://github.com/VipMason/business-logic-fix) 的精准回写与复测闭环。
- **v0.1.1** · 启动部署说明新增当前环境就绪判定、首个阻塞点和从基础服务到前端的联通验收。
- **v0.1.0** · 新增项目端构成核对及各端启动部署文档，同步完整业务串讲模板、离线流程图校验和示例。
