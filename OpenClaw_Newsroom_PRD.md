# OpenClaw 新闻抓取并推送 Telegram 群项目要求

## 1. 项目名称

**Newsroom Bot for OpenClaw + Telegram**

---

## 2. 项目目标

建设一个可生产运行的新闻抓取与推送系统，每天 **09:00** 和 **18:00** 按 **Asia/Kuala_Lumpur** 时区自动执行，抓取网页新闻，筛选 **财经、科技、AI** 三类内容，整理后推送到指定 Telegram 群。

推送内容固定为：

- 标题
- 简报
- 链接按钮

若标题或简报为英文，系统必须自动翻译为中文后再发送。

系统采用 **OpenClaw + ClawTeam + Python 发布器** 的组合方案：

- **OpenClaw** 负责定时调度与任务执行
- **ClawTeam** 负责“代码编写、测试、验收”的团队协作流程
- **Python 业务程序** 负责网页抓取、分类、去重、翻译、摘要与 Telegram 消息发送

本项目定位是**生产型自动新闻推送系统**，不是临时脚本或一次性 demo。

---

## 3. 项目定位

系统需要具备以下能力：

- 可以稳定定时运行
- 可以扩展新闻源
- 可以控制消息格式
- 可以自动处理英文转中文
- 可以保留运行日志与已发送记录
- 可以通过多代理团队持续维护与迭代

---

## 4. 业务范围

### 4.1 抓取范围

系统需从网页抓取新闻，优先覆盖以下方向：

- 财经
- 科技
- AI / 人工智能

### 4.2 推送范围

系统需将筛选后的新闻推送到 Telegram 群，消息展示包含：

- 中文标题
- 中文简报
- 来源
- 发布时间
- “阅读全文”按钮

### 4.3 调度范围

系统需每天固定执行两次：

- **09:00**
- **18:00**

时区固定为：

- **Asia/Kuala_Lumpur**

---

## 5. 推荐新闻源

第一期建议采用“主源 + 补充源”的结构。

### 5.1 主源

#### 财经主源

- Reuters Markets
- Reuters U.S. Markets
- Reuters Asia Markets
- Reuters Commodities / Currencies

#### 科技 / AI 主源

- Reuters Technology
- Reuters Artificial Intelligence
- TechCrunch AI
- The Verge AI
- VentureBeat AI

### 5.2 中文补充源

- 36 氪人工智能
- 财联社电报
- 华尔街见闻相关 AI / 科技栏目

### 5.3 新闻源使用原则

- 主源优先，补充源兜底
- 同一来源单次最多入选 2～3 条
- 主源抓取失败时，不得导致整批停发
- 所有新闻源必须可通过网页访问与解析，不依赖 RSS 作为唯一输入
- 第一阶段先做 6～8 个来源，不建议一开始接入过多站点

---

## 6. 核心功能要求

### 6.1 新闻抓取

系统需支持从网页列表页与详情页抓取以下字段：

- 标题
- 原文链接
- 发布时间
- 来源站点
- 正文或正文摘要
- 分类标签
- 抓取时间

### 6.2 新闻清洗

系统需对抓取结果执行：

- HTML 清洗
- 无效链接过滤
- 重复新闻合并
- 标题标准化
- 正文抽取
- 时间标准化

### 6.3 内容判定

系统需自动判定新闻是否属于以下任一类别：

- 财经
- 科技
- AI

若不属于以上类别，则不进入推送候选集。

### 6.4 去重与排序

系统必须具备以下能力：

- 按链接去重
- 按标题哈希去重
- 按相似摘要或相似正文去重
- 同主题新闻只保留得分最高的一条
- 按热度、时效、相关度综合排序

### 6.5 摘要生成

系统需为每条新闻生成简短中文简报，要求：

- 45～90 个中文字符为宜
- 语义清晰
- 避免网页原文截断感
- 避免纯复制原标题

### 6.6 英文转中文

若以下内容为英文，则必须自动翻译成中文：

- 标题
- 简报

原文链接不变，来源名可保持原始名称。

### 6.7 Telegram 推送

系统需调用 Telegram Bot API 发送消息，并使用 inline button 方式展示链接按钮。

### 6.8 运行记录

系统必须记录：

- 每次任务开始时间
- 每次任务结束时间
- 抓取站点数
- 抓取文章数
- 入选文章数
- 实际发送数
- 错误信息
- 已发送文章记录

---

## 7. 业务规则

### 7.1 时间窗口

- 早报默认抓取最近 12 小时内容
- 晚报默认抓取最近 8～12 小时内容
- 可通过配置调整窗口范围

### 7.2 推送条数

默认每次推送 **8～12 条**，推荐默认值为 **10 条**。

### 7.3 分类配额

默认目标：

- 财经至少 3 条
- 科技至少 3 条
- AI 至少 3 条

若某类不足，则允许由其他两类补位。

### 7.4 去重策略

- 相同 URL 视为重复
- 相似标题视为候选重复
- 相似摘要 / 正文达到阈值时视为重复
- 48 小时内已发送内容默认不重复发送

### 7.5 来源限额

- 同一来源单次不超过 3 条
- 同主题单次不超过 1 条

---

## 8. Telegram 消息格式

### 8.1 单条消息规范

建议格式如下：

```text
【AI】OpenAI 发布企业级新能力
简报：新能力主要面向企业工作流、代码与检索场景，预计将进一步推动 AI agent 在生产环境中的落地。
来源：Reuters｜2026-04-03 17:20
```

按钮：

- `阅读全文`

### 8.2 发送要求

- 一条新闻对应一条消息
- 每条消息仅保留一个主按钮
- 按钮文案统一为 `阅读全文`
- 正文使用 HTML 格式
- 不在正文重复输出原始 URL

### 8.3 建议实现

Telegram 推送器建议统一封装为：

- `send_message(text, button_text, button_url)`
- `send_batch(items)`
- `dry_run(items)`

建议每次执行前先构造完整 payload，再串行发送，避免格式不一致。

---

## 9. 技术架构

### 9.1 总体架构

系统拆为四层：

#### A. 抓取层
负责网页抓取、内容提取、清洗和标准化。

#### B. 业务层
负责分类、翻译、摘要、排序、去重和候选新闻生成。

#### C. 发布层
负责 Telegram 消息组装与推送。

#### D. 调度层
负责准点执行、运行记录和手动触发。

### 9.2 OpenClaw 角色

OpenClaw 负责：

- cron 调度
- isolated 任务触发
- 执行记录
- 任务运行状态管理

### 9.3 ClawTeam 角色

ClawTeam 负责研发协作与验收，承担：

- leader agent 拆任务
- worker agent 并行执行
- 独立 git worktree 隔离
- inbox 协作消息
- TOML 团队模板
- 看板与 Web UI 观测
- merge / cleanup 生命周期管理

---

## 10. 团队组织要求（ClawTeam）

### 10.1 团队目标

创建一个专用于本项目的团队，职责覆盖：

- 代码编写
- 自动化测试
- 验收审核

### 10.2 建议角色

#### 1）lead
负责拆任务、分发任务、控制节奏、汇总结果、决定合并。

#### 2）crawler-engineer
负责新闻源接入、页面解析、抽取与清洗。

#### 3）ranking-translator
负责分类、去重、排序、摘要与英文转中文。

#### 4）qa-engineer
负责单元测试、集成测试、回归测试、fixture 管理。

#### 5）acceptance-reviewer
负责最终验收，不直接写主业务代码，只对照验收标准进行通过或驳回。

### 10.3 工作方式

- leader 创建团队计划
- crawler 先完成 source adapters
- ranking-translator 在 crawler 输出稳定后接入处理链路
- qa 对抓取与推送进行双层测试
- acceptance-reviewer 只依据验收标准判断是否可上线

---

## 11. 项目目录结构

建议目录如下：

```text
newsroom-bot/
├─ apps/
│  └─ newsroom/
│     ├─ main.py
│     ├─ config.py
│     ├─ models.py
│     ├─ pipeline.py
│     ├─ ranking.py
│     ├─ translate.py
│     ├─ summarizer.py
│     ├─ dedup.py
│     ├─ storage.py
│     ├─ telegram_bot.py
│     ├─ publisher.py
│     └─ sources/
│        ├─ base.py
│        ├─ reuters_markets.py
│        ├─ reuters_tech.py
│        ├─ reuters_ai.py
│        ├─ techcrunch_ai.py
│        ├─ verge_ai.py
│        ├─ kr36_ai.py
│        └─ cls_telegraph.py
├─ config/
│  ├─ sources.yaml
│  ├─ newsroom.toml
│  └─ env.example
├─ scripts/
│  ├─ run_morning.sh
│  ├─ run_evening.sh
│  └─ dry_run.sh
├─ tests/
│  ├─ test_sources.py
│  ├─ test_ranking.py
│  ├─ test_translate.py
│  ├─ test_publisher.py
│  └─ fixtures/
├─ state/
│  └─ newsroom.sqlite
├─ logs/
├─ docs/
│  ├─ PRD.md
│  ├─ DEPLOY.md
│  ├─ RUNBOOK.md
│  └─ ACCEPTANCE.md
└─ templates/
   └─ newsroom-dev.toml
```

---

## 12. 配置要求

### 12.1 环境变量

至少包含：

- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`
- `NEWSROOM_TIMEZONE=Asia/Kuala_Lumpur`
- `DATABASE_URL`
- `OPENCLAW_WORKSPACE`
- `TRANSLATION_PROVIDER`
- `SUMMARY_PROVIDER`

### 12.2 新闻源配置

`sources.yaml` 应支持：

- 站点名称
- 栏目页 URL
- 抓取频率
- 分类
- 优先级
- 启用 / 禁用状态
- 解析器名称

### 12.3 运行模式

系统应支持三种模式：

- `dry-run`
- `send`
- `replay`

---

## 13. 数据流与运行流程

### 13.1 单次运行流程

1. OpenClaw cron 在指定时间触发任务
2. 进入 newsroom 工作区
3. 启动发布脚本
4. 脚本读取 sources 配置
5. 逐个抓取新闻源
6. 清洗并标准化文章数据
7. 分类为财经 / 科技 / AI
8. 去重、打分、排序
9. 生成中文摘要
10. 检测英文并翻译为中文
11. 组装 Telegram 消息
12. 推送到指定群
13. 写入日志和已发送记录
14. 输出执行摘要

### 13.2 失败回路

- 单源抓取失败：记录后继续抓下一个源
- 单篇解析失败：跳过并计入失败列表
- 单条消息发送失败：重试后继续发下一条
- 本轮结果不足：降低配额约束，仍尽量发出可用内容

---

## 14. OpenClaw 调度要求

### 14.1 调度原则

必须使用 OpenClaw cron 进行调度，不以系统 crontab 作为第一方案。

### 14.2 建议任务定义

应建立两个 cron 任务：

- `news-push-am`
- `news-push-pm`

### 14.3 建议命令

```bash
openclaw cron add \
  --name "news-push-am" \
  --cron "0 9 * * *" \
  --tz "Asia/Kuala_Lumpur" \
  --session isolated \
  --message "进入 newsroom 工作区，执行 morning 发布脚本，并输出执行摘要。" \
  --tools exec,read \
  --delivery none

openclaw cron add \
  --name "news-push-pm" \
  --cron "0 18 * * *" \
  --tz "Asia/Kuala_Lumpur" \
  --session isolated \
  --message "进入 newsroom 工作区，执行 evening 发布脚本，并输出执行摘要。" \
  --tools exec,read \
  --delivery none
```

### 14.4 运维命令

```bash
openclaw cron list
openclaw cron runs --id <job-id> --limit 20
openclaw cron run <job-id>
openclaw cron run <job-id> --due
openclaw cron remove <job-id>
openclaw cron status
openclaw gateway status
openclaw logs --follow
openclaw doctor
```

### 14.5 为什么建议 `delivery none`

因为本项目最终消息由 Python 的 Telegram 发布器直接发送，OpenClaw cron 只负责“准时触发任务”。若同时启用 OpenClaw 自身的外部 delivery，容易导致重复通知或职责混乱。

---

## 15. ClawTeam 操作步骤

本节用于写进仓库，供团队成员或智能体直接照着执行。

### 15.1 适用方式

ClawTeam 支持两种常见用法：

- **方式一：让智能体自主驱动**
- **方式二：手动驱动团队**

对于本项目，建议优先使用：

- 开发阶段：**手动驱动 + 模板启动**
- 稳定后：**让 OpenClaw / leader 自动驱动**

### 15.2 手动创建团队

```bash
clawteam team spawn-team newsroom-dev -d "Build a production news crawler and Telegram publisher" -n lead
```

### 15.3 手动生成成员

```bash
clawteam spawn --team newsroom-dev --agent-name crawler-engineer --task "Implement source adapters for Reuters, TechCrunch, 36Kr, CLS"
clawteam spawn --team newsroom-dev --agent-name ranking-translator --task "Build ranking, dedup, translation, summarization pipeline"
clawteam spawn --team newsroom-dev --agent-name qa-engineer --task "Write unit and integration tests for crawler and publisher"
clawteam spawn --team newsroom-dev --agent-name acceptance-reviewer --task "Review against acceptance criteria and produce release checklist"
```

### 15.4 用模板启动团队

建议在 `templates/newsroom-dev.toml` 中写好团队模板，然后使用：

```bash
clawteam template list
clawteam launch newsroom-dev --team newsroom-dev --goal "Build and validate a production-grade AI/tech/finance news bot for Telegram"
```

### 15.5 观察团队运行

```bash
clawteam board attach newsroom-dev
clawteam board serve --port 8080
clawteam team status newsroom-dev
```

### 15.6 查看任务与收件箱

```bash
clawteam task list newsroom-dev --owner me
clawteam inbox send newsroom-dev lead "Crawler adapters are ready for QA."
```

### 15.7 计划审批

若你希望 leader 或 reviewer 对关键方案进行“提交-审核-通过/驳回”：

```bash
clawteam plan submit newsroom-dev crawler-engineer "Plan for Reuters + TechCrunch parser" --summary "DOM selectors, retries, fallback extraction"
clawteam plan approve newsroom-dev <plan-id> lead --feedback "LGTM"
clawteam plan reject newsroom-dev <plan-id> lead --feedback "Need better fallback and dedup strategy"
```

### 15.8 清理团队

```bash
clawteam team cleanup newsroom-dev --force
```

### 15.9 推荐的日常操作顺序

建议按照以下顺序操作：

1. 创建或选择 Git 仓库
2. 新建 `templates/newsroom-dev.toml`
3. `clawteam launch newsroom-dev --team newsroom-dev --goal "..."`
4. `clawteam board attach newsroom-dev`
5. 观察 lead 是否正确拆任务
6. 检查 crawler / ranking / qa 的收敛情况
7. 对关键方案使用 `plan submit / approve`
8. 通过 dry-run 验证消息格式
9. 验收通过后合并并接入 OpenClaw cron
10. 运行稳定后再做自动化迭代

---

## 16. ClawTeam 模板要求

项目需提供一个 `templates/newsroom-dev.toml`，用于启动团队式研发流程。

模板要求：

- 支持 `team_name`、`goal` 等变量
- 明确定义 5 个角色
- 明确定义任务职责
- leader 可按阶段分派任务
- qa 与 acceptance 独立于主编码角色

### 16.1 模板设计原则

- leader 负责规划和汇总，不负责大段主代码实现
- crawler-engineer 只做抓取与抽取
- ranking-translator 只做业务层逻辑
- qa-engineer 只做测试与验证
- acceptance-reviewer 只按验收标准判断可否上线

### 16.2 模板变量建议

- `{goal}`
- `{team_name}`
- `{agent_name}`

---

## 17. 开发与测试要求

### 17.1 单元测试

必须覆盖：

- source adapter 输出结构
- dedup 逻辑
- ranking 逻辑
- translation 逻辑
- telegram payload 构造

### 17.2 集成测试

必须覆盖：

- 从抓取到推送的完整链路
- dry-run 输出
- 失败重试
- 空结果处理

### 17.3 fixture 测试

需要保留网页样本，避免新闻站改版后无从定位问题。

### 17.4 回归测试

上线前至少验证：

- 正常新闻
- 英文新闻
- 发布时间缺失
- 正文抽取失败
- Telegram 按钮格式异常
- 重复新闻多源出现

---

## 18. 验收标准

### 18.1 功能验收

系统上线后，以下功能必须通过：

- 每天 09:00、18:00 准时运行
- Telegram 群能收到消息
- 消息包含标题、简报、来源、时间、按钮
- 英文标题或简报能自动翻译为中文
- 单次推送条数在设定范围内

### 18.2 内容验收

- 至少 80% 内容属于财经、科技、AI
- 同次推送重复率不超过 5%
- 摘要可读性明显高于网页原始截断文本
- 同一来源不过度刷屏

### 18.3 工程验收

- 所有核心模块具备单元测试
- 抓取模块具备 fixture 测试
- Telegram 推送具备 dry-run 模式
- 失败不会导致整批崩溃
- 已发送记录可查询

### 18.4 生产验收

- 连续运行 7 天无重大故障
- 单一新闻源故障不会影响整批发布
- 日志可追踪到每条新闻的处理结果
- 新增新闻源只需新增 adapter 与配置，不应大改主流程

---

## 19. 非功能要求

### 19.1 稳定性

- 单个新闻源抓取失败不得导致整批失败
- 单条消息发送失败不得阻断后续消息
- 失败必须记录且支持重试

### 19.2 性能

- 单次任务总耗时控制在 8 分钟以内
- 单次抓取和处理支持至少 100 条候选新闻

### 19.3 可维护性

- 所有新闻源解析器独立模块化
- 配置与代码分离
- 支持通过配置启停新闻源

### 19.4 可观测性

- 记录结构化日志
- 输出任务摘要
- 记录抓取数、入选数、发送数、失败数

---

## 20. 运行时注意事项

本节是项目上线前后最容易踩坑的地方，必须写给运行者和智能体看。

### 20.1 OpenClaw 侧注意事项

#### 1）Gateway 必须持续运行

OpenClaw cron 运行在 Gateway 进程里，不是系统级 cron。也就是说，只要 Gateway 没有持续运行，定时任务就不会正常触发。

#### 2）一定要显式写 `--tz`

不写 `--tz` 时，cron 默认使用 Gateway 所在主机时区。若服务器时区不是 Kuala Lumpur，就会导致发送时间偏移。

#### 3）检查 `OPENCLAW_SKIP_CRON`

若环境变量 `OPENCLAW_SKIP_CRON=1`，cron 会被跳过。排障时要优先检查这个值。

#### 4）确认 `cron.enabled=true`

若网关配置里关闭了 cron，任务不会执行。

#### 5）`reason: not-due` 不代表报错

手动执行 `openclaw cron run <job-id> --due` 时，如果当前并未到达计划时间，返回 `not-due` 是正常行为。

#### 6）推荐使用 `session isolated`

定时任务建议使用 isolated session，避免污染主会话上下文，也更利于任务追踪。

#### 7）`delivery none` 是推荐选择

本项目的 Telegram 消息由业务程序发送，OpenClaw 自身不需要额外向外部通道再做一次 delivery。

### 20.2 ClawTeam 侧注意事项

#### 1）tmux 是核心依赖

ClawTeam 的典型运行方式依赖 tmux。若 tmux 不可用或权限受限，worker 生成与观测体验会明显下降。

#### 2）每个 agent 都会拿到独立 worktree

这正是优点，也是注意点：

- 不要假设多个 agent 在同一个工作目录改同一批文件
- 合并前要明确谁拥有哪个模块
- 公共配置文件变更需要在 leader 侧协调

#### 3）不要过早让所有 agent 同时改核心配置

例如：

- `pyproject.toml`
- `requirements.txt`
- `config/newsroom.toml`
- `templates/newsroom-dev.toml`

这些文件容易造成并行冲突，建议由 leader 或单一 owner 控制。

#### 4）任务边界要清楚

ClawTeam 最怕的不是“不会做”，而是任务描述模糊。每个 worker 的任务都要写成可验证的产出，而不是泛泛写“把这个做好”。

#### 5）不要让 acceptance-reviewer 直接修主代码

验收角色要保持独立，否则验收就失去了意义。

#### 6）先 dry-run，再接正式 cron

不要在代码没做 dry-run 验证时直接挂到 09:00 / 18:00 的正式任务上。

### 20.3 新闻抓取侧注意事项

#### 1）网页结构会变

解析器必须模块化，每个 source adapter 独立维护。

#### 2）403 / 429 是常态，不是例外

必须具备：

- 请求头伪装
- 超时控制
- 重试策略
- 请求速率限制
- 多源兜底

#### 3）正文抽取要有后备策略

正文页提取失败时，不要整条丢弃。可以回退为：

- 列表页摘要
- meta description
- 站点摘要段

#### 4）不要过度依赖单一站点

财经、科技、AI 三类至少各有 2 个可替代来源。

### 20.4 Telegram 侧注意事项

#### 1）先验证 Bot 是否真的在群里

很多“发送失败”不是代码问题，而是：

- bot 没被拉进群
- bot 没有发言权限
- `chat_id` 用错

#### 2）按钮链接必须是合法 URL

如果 URL 不合法或为空，按钮消息会失败。

#### 3）HTML 文本要做转义

标题和摘要里若包含特殊字符，未转义时容易导致 Telegram 解析异常。

#### 4）建议串行发消息

批量并发发消息虽然快，但更容易遇到频率限制和定位困难。生产环境建议默认串行。

---

## 21. 常见排障清单

### 21.1 定时任务没触发

依次检查：

```bash
openclaw status
openclaw gateway status
openclaw cron status
openclaw cron list
openclaw cron runs --id <job-id> --limit 20
openclaw logs --follow
openclaw doctor
```

重点看：

- Gateway 是否持续运行
- `cron.enabled` 是否为 true
- `OPENCLAW_SKIP_CRON` 是否设置
- `--tz` 是否正确

### 21.2 ClawTeam 没有正常起团队

依次检查：

- tmux 是否可用
- 当前目录是否为 Git 仓库
- `clawteam team status <team>` 是否能看到 leader
- `clawteam board attach <team>` 是否能看到成员
- worker 的任务描述是否为空或过于模糊

### 21.3 TG 群没有收到消息

依次检查：

- Bot token 是否有效
- bot 是否在群里
- bot 是否有发消息权限
- `chat_id` 是否正确
- 业务程序是否真的执行到发送步骤
- 消息正文是否包含未转义 HTML
- 按钮 URL 是否为空或非法

### 21.4 新闻内容质量差

依次检查：

- 摘要是否直接截网页文案
- 是否抓到了列表页垃圾文本
- 是否去重过弱
- 是否单一来源占比过高
- 翻译是否直接逐词硬翻

---

## 22. 建议实现顺序

### 第一阶段：最小可用版本

- 接入 4～6 个新闻源
- 实现抓取、去重、翻译、推送
- 接入 Telegram Bot API
- 接入 OpenClaw cron

### 第二阶段：稳定化

- 增加日志与状态库
- 增加 dry-run、replay
- 增加测试 fixture
- 增加异常站点兜底

### 第三阶段：多代理协作

- 引入 ClawTeam 团队模板
- 固化 lead / crawler / qa / acceptance 角色
- 接入自动验收流程

---

## 23. 最终交付物

本项目最终应交付以下内容：

- 可运行的 Python 新闻抓取与推送程序
- OpenClaw cron 调度配置
- ClawTeam 团队模板
- 新闻源配置文件
- 单元测试与集成测试
- 部署文档
- 运行手册
- 验收文档

---

## 24. 最终目标描述

最终上线后，系统应达到以下状态：

- 每天早晚自动推送新闻到 Telegram 群
- 推送内容聚焦财经、科技、AI
- 英文标题和英文简报自动翻译为中文
- 链接通过按钮展示
- 运行稳定可追踪
- 研发流程由 OpenClaw + ClawTeam 自动协作推进
- 项目具备持续维护与扩展能力

---

## 25. 生产态展示示例

### 早报示例

```text
【财经】日本央行维持加息路径，亚洲市场关注能源扰动
简报：日本央行官员重申若经济预测成立将继续推进加息，但能源价格波动正在压缩企业利润并加剧市场不确定性。
来源：Reuters｜09:00
```

按钮：`阅读全文`

### 晚报示例

```text
【AI】头部 AI 公司加速争夺开发者生态
简报：行业竞争正在从模型性能延伸到开发者工具、内容分发与企业生态布局，AI 商业化路径进一步收敛。
来源：Reuters / The Verge｜18:00
```

按钮：`阅读全文`

---

## 26. 附录：与当前实现相关的官方信息摘要

以下内容是为避免你后续踩坑，特意写进文档的实现备注：

1. OpenClaw 的 cron 是 Gateway 内建调度器，任务会持久化，支持 `add/list/runs/run/edit/remove` 等管理命令。
2. Cron 执行会生成 task 记录；isolated session 更适合定时任务。
3. 不显式设置 `--tz` 时，cron 默认使用 Gateway 主机时区。
4. 可通过 `OPENCLAW_SKIP_CRON=1` 或 `cron.enabled=false` 导致 cron 不触发。
5. ClawTeam 当前支持 leader → worker 的工作模式，worker 拥有独立 git worktree 与 tmux 窗口。
6. ClawTeam 支持 `clawteam launch <template>` 的 TOML 模板方式。
7. ClawTeam 支持 `clawteam board attach` 与 `clawteam board serve` 观察团队状态。
8. Telegram Bot API 支持通过 `sendMessage` 发送文本消息，并通过 inline keyboard 挂按钮。
9. OpenClaw 当前的 Qwen 接入说明里明确写到旧的 `qwen-portal` OAuth 已移除，生产环境应优先考虑当前官方支持的接入方式。

---

## 27. 参考资料

### OpenClaw 官方文档

- Scheduled Tasks: https://docs.openclaw.ai/automation/cron-jobs
- Automation & Tasks: https://docs.openclaw.ai/automation
- Qwen Provider: https://docs.openclaw.ai/providers/qwen
- Model Providers: https://docs.openclaw.ai/concepts/model-providers

### ClawTeam 相关资料

- ClawTeam-OpenClaw README: https://github.com/win4r/ClawTeam-OpenClaw
- ClawTeam 中文 README: https://github.com/win4r/ClawTeam-OpenClaw/blob/main/README_CN.md

### Telegram 官方文档

- Telegram Bot API: https://core.telegram.org/bots/api
- Bot Tutorial: https://core.telegram.org/bots/tutorial

---

## 28. 仓库建议

建议你将本文件保存为：

- `README.md`：适合直接作为仓库首页说明

或：

- `docs/PRD.md`：适合作为项目需求文档

如果你希望仓库更规范，建议同时拆分成：

- `README.md`：项目简介 + 快速开始
- `docs/PRD.md`：需求与范围
- `docs/RUNBOOK.md`：运行与排障
- `docs/DEPLOY.md`：部署步骤
- `docs/ACCEPTANCE.md`：验收标准

