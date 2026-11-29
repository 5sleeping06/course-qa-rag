# 课程知识库问答系统（RAG）

仓库地址：<https://github.com/5sleeping06/course-qa-rag>

一个面向课程资料的知识库问答系统：把课件（PDF / DOCX / TXT / Markdown）入库，用中文 BM25 检索相关片段，
再交给大模型组织答案，**逐字流式输出**并给出**可回查的引用**；资料里没有的内容会明确拒答，而不是编造。

技术栈：Java 21（运行于 JDK 25）· Spring Boot 3.5 · 自研 BM25 检索 · DeepSeek（OpenAI 兼容）· SSE

> 开发过程采用规约驱动（SDD）的 AI 工程化路线：先写可验收的 skill 规约，再由 AI Agent 生成代码，
> 高风险动作保留人工审批，并以评测结果反向修订规约。规约见 [`spec/skill.course-qa.md`](spec/skill.course-qa.md)。

---

## 目录

- [1. 功能特性](#1-功能特性)
- [2. 环境要求](#2-环境要求)
- [3. 快速开始](#3-快速开始)
- [4. 使用说明](#4-使用说明)
- [5. 接口](#5-接口)
- [6. 配置项](#6-配置项)
- [7. 目录结构](#7-目录结构)
- [8. 评测与实验](#8-评测与实验)
- [9. 常见问题](#9-常见问题)
- [10. 已知限制](#10-已知限制)

---

## 1. 功能特性

| 能力 | 说明 |
| --- | --- |
| 文档接入 | `.txt` `.md` `.pdf` `.docx`；自动探测 UTF-8 / GB18030 编码；剔除 PPT 转文本时重复的页眉导航条 |
| 检索 | 中文二元组 BM25（k1=1.2, b=0.75）；文档标题加权；来源去重；列举类问题做邻块扩展 |
| 生成 | DeepSeek `deepseek-chat`，OpenAI 兼容协议，可换通义 / Kimi / 本地 Ollama |
| 流式输出 | SSE，事件顺序 `meta → delta* → citation* → done`，首字延迟约 0.2–0.7 s |
| 引用溯源 | 每条回答附文档名、块序号、原文片段、相关性分数，片段可回查 |
| 拒答 | 检索阈值为空 + 模型落地性判定；`status=refused` 时不返回引用 |
| 多轮对话 | 会话保留最近 3 轮；对「它 / 这些 / 其中」这类追问做查询改写，失败退化为拼接 |
| 限流 | 按 IP 令牌桶，默认 30 次/分钟，超限返回 429 + `Retry-After` |
| 离线兜底 | `mock` 模式不调用任何外部服务，断网也能演示（答案仅为原文摘录） |

## 2. 环境要求

| 项 | 要求 | 说明 |
| --- | --- | --- |
| JDK | 17 及以上 | 本机验证于 Temurin 25.0.4.1，编译目标 21 |
| Maven | 3.9 及以上 | 首次构建会下载依赖，建议配置国内镜像 |
| 浏览器 | 任意现代浏览器 | 前端是单页 HTML，无需 Node.js |
| DeepSeek API Key | 可选 | 只有 AI 模式需要；离线模式不需要 |
| Python | 3.10+（可选） | 仅用于跑评测、压测与批量入库脚本，零第三方依赖 |

## 3. 快速开始

### 3.1 构建

双击 `build.cmd`，或在项目根目录执行：

```bash
mvn clean package -DskipTests
```

产物：`target/course-qa-0.1.0.jar`（约 24 MB，含依赖）。

### 3.2 启动

**两种启动方式，区别只在是否加载大模型配置：**

| | `start-ai.cmd`（推荐） | `start.cmd` |
| --- | --- | --- |
| 运行模式 | `openai-compatible`（DeepSeek） | `mock`（离线） |
| 答案来源 | 模型基于检索结果归纳、比较 | 把检索到的原文片段抄一段 |
| 多轮指代改写 | 支持 | 退化为「上一问 + 当前问」拼接 |
| 费用 / 网络 | 按 token 计费，需联网 | 免费，完全离线 |
| 适用场景 | 正常使用、答辩演示 | 断网兜底、验证接口是否通 |

> ⚠️ **`start.cmd` 不能用来评价回答质量**——它不调用大模型，输出的只是原文摘录。

AI 模式需要项目根目录有 `.env`（已被 `.gitignore` 排除）：

```ini
QA_LLM_MODE=openai
LLM_BASE_URL=https://api.deepseek.com/v1
LLM_API_KEY=sk-你的密钥
LLM_MODEL=deepseek-chat
```

也可以直接用命令行启动（Linux / macOS / 任意终端）：

```bash
export QA_LLM_MODE=openai LLM_API_KEY=sk-xxx LLM_MODEL=deepseek-chat
java -jar target/course-qa-0.1.0.jar
```

### 3.3 打开页面

等控制台出现下面两行后再访问，通常需要 3–6 秒（要加载索引）：

```
Tomcat started on port 8080 (http) with context path '/'
Started QaApplication in 3.5 seconds
```

浏览器打开 **<http://127.0.0.1:8080>**，**保持启动窗口不要关闭**（关掉即停服）。

---

## 4. 使用说明

### 4.1 上传资料

页面顶部「1. 课程资料」区域选择文件 → 点「上传并索引」。

- 支持拖入多个文件，逐个上传即可；重复上传同一文件会产生重复块，建议先删旧文档
- 上传成功后显示「共 N 篇 / M 个文本块」，并列出每篇的块数
- 首次上传才会生成 `data/index.json`；之后重启服务会自动加载，**不需要重新上传**
- 扫描版 PDF 没有文本层，会被明确拒绝（需要先做 OCR）

也可以命令行批量入库（把文件放进 `materials/`）：

```bash
python ingest_materials.py          # 只入库
python ingest_materials.py --ask    # 入库后顺带跑 6 个示例问题
```

### 4.2 提问

「2. 提问」区域输入问题，回车或点「提问」。答案会逐字出现，右上角状态栏显示：

```
· openai-compatible，命中 11 块，上下文 3 轮
```

下面是引用列表：文档名、块序号、相似度分数、原文片段。

**建议的问法**：

| 想做什么 | 怎么问 |
| --- | --- |
| 问概念 | 「什么是资源禀赋？」 |
| 问列举 | 「能源大数据的关键技术包括哪些？」（会自动扩大召回并做邻块扩展） |
| 问细节 | 「PFC Energy 研究里，资源耗竭多少比例时产量开始下降？」 |
| 验证拒答 | 「Java 的 String 为什么不可变？」（资料里没有，应拒答） |

### 4.3 多轮追问

同一会话内连续提问即可，服务端保留最近 3 轮。追问里的指代会先被改写成独立问句再检索，例如：

```
你：在中国碳交易制度中，TPS 是什么？
你：它和 C&T 有什么区别？        ← 服务端把「它」改写为 TPS 后再检索
```

日志里能看到改写结果：

```
追问改写: 它和 C&T 有什么区别？ -> 中国碳交易制度中的可交易的绩效标准（TPS）和总量与交易（C&T）有什么区别？
```

点「新会话」按钮清空上下文，重新开始。

### 4.4 命令行验证

```bash
# 健康检查
curl http://127.0.0.1:8080/api/ping

# 同步问答（返回 JSON，适合脚本）
curl -X POST http://127.0.0.1:8080/api/chat \
     -H "Content-Type: application/json" \
     -d '{"question":"能源大数据的关键技术包括哪些？"}'

# 流式问答
curl -N -X POST http://127.0.0.1:8080/api/chat/stream \
     -H "Content-Type: application/json" \
     -d '{"question":"什么是资源禀赋？"}'
```

> PowerShell 里 `curl` 是 `Invoke-WebRequest` 的别名，参数不兼容，请改用 `curl.exe`。

## 5. 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/ping` | 健康检查 |
| POST | `/api/documents` | 上传并索引（multipart，字段名 `file`） |
| GET | `/api/documents` | 列出文档与块数 |
| DELETE | `/api/documents/{docId}` | 删除文档及其块 |
| POST | `/api/chat` | 同步问答，返回 `status / answer / citations / latencyMs` |
| POST | `/api/chat/stream` | 流式问答，`text/event-stream` |

请求体统一为：

```json
{ "question": "必填", "sessionId": "可选，缺省自动生成", "topK": 5 }
```

SSE 事件：

```
event: meta      data: {"sessionId":"s_xx","retrieved":11,"mode":"openai-compatible","retrieval":"bm25","historyTurns":0}
event: delta     data: {"text":"能源大数据"}
event: citation  data: {"docId":"d_xx","docName":"...","chunkIndex":11,"score":18.5,"snippet":"..."}
event: done      data: {"status":"answered","latencyMs":1850,"firstTokenMs":420}
event: error     data: {"code":"INTERNAL","message":"..."}
```

错误响应统一为 `{"code": "...", "message": "..."}`，错误码：
`INVALID_ARGUMENT` / `NOT_FOUND` / `RATE_LIMITED` / `UPSTREAM_ERROR` / `INTERNAL`。

## 6. 配置项

全部参数在 `src/main/resources/application.yml`，也可用命令行覆盖（如 `--qa.top-k=8`）。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `qa.chunk-size` / `chunk-overlap` | 400 / 50 | 分块长度与重叠。**改动后必须删掉 `data/` 重新入库** |
| `qa.retrieval-mode` | `bm25` | `bm25` 词法检索；`vector` 需接入 embedding 服务 |
| `qa.top-k` | 5 | 检索条数（列举类问题会自动扩大） |
| `qa.bm25-min-score` | 3.0 | BM25 原始分阈值，低于此值视为无相关内容 |
| `qa.llm-mode` | `mock` | `mock` 离线；`openai` 走兼容接口 |
| `qa.llm-base-url` / `llm-model` / `llm-api-key` | — | 由环境变量注入 |
| `qa.temperature` | 0.2 | 问答场景要低 |
| `qa.max-context-chars` | 3000 | 拼进提示词的资料上限（列举类问题自动翻倍） |
| `qa.history-turns` | 3 | 多轮保留轮数 |
| `qa.rate-limit-enabled` / `capacity` / `refill-per-second` | true / 30 / 0.5 | 令牌桶限流 |

## 7. 目录结构

```
pom.xml                     Maven 配置（Spring Boot 3.5，Java 21）
start.cmd / start-ai.cmd    两种启动方式
build.cmd                   编译
.env                        密钥与模型配置（已 gitignore）

src/main/java/course/qa/
├─ QaApplication.java
├─ config/    QaProperties            所有可调参数
├─ web/       ChatController          问答接口（含 SSE）
│             DocumentController      文档上传 / 列表 / 删除
│             ApiExceptionHandler     统一错误结构
├─ chat/      ChatService             检索 → 阈值 → 提示词 → 流式 → 引用
│             QueryRewriter           追问改写
│             SessionStore            会话存储（最近 3 轮，LRU）
│             PromptBuilder           提示词与上下文预算
│             LlmClient / MockLlmClient / OpenAiLlmClient
├─ ingest/    DocumentParser          编码探测 + PDF/DOCX 解析 + 去页眉
│             TextChunker             分块
│             Tokenizer               中文二元组切词
├─ store/     VectorStore             内存存储 + JSON 落盘
│             Bm25Index               BM25 索引（按版本懒重建）
└─ support/   RateLimitFilter         令牌桶限流

src/main/resources/static/index.html  单页前端（流式渲染 + 引用展示）
data/index.json             索引（自动生成，gitignore）
materials/                  课程资料原件（gitignore）
eval/                       评测集、执行器、实验报告与图表
tools/                      压测、多轮验证、诊断脚本
spec/skill.course-qa.md     SDD 规约
```

## 8. 评测与实验

```bash
# 1) 生成评测集（从课件原文块反向出题，需 API Key）
python eval/build_evalset.py            # 基线集：22 内容题 + 8 负样本
python eval/build_evalset_hard.py       # 加难集：10 同义改写 + 12 跨块多跳 + 8 负样本

# 2) 跑评测（服务需先启动；跑评测建议关闭限流）
java -jar target/course-qa-0.1.0.jar --qa.rate-limit-enabled=false
python eval/run_eval.py --evalset eval/evalset.jsonl --out eval/result.csv
python eval/run_eval.py --min-hit-ratio 0.6 --out eval/result-loose.csv   # 宽松口径

# 3) 参数扫描 + 出图（自动起停服务）
python eval/sweep.py
python eval/make_charts.py

# 4) 并发压测 / 多轮对照
python tools/run_load_suite.py
python tools/verify_multiturn.py
```

实验报告（含方法与局限）：

| 文档 | 内容 |
| --- | --- |
| [`eval/BASELINE.md`](eval/BASELINE.md) | 基线评测：答对率、拒答率、延迟，以及评测暴露的 4 个缺陷 |
| [`eval/HARD.md`](eval/HARD.md) | 加难集对照：同义改写 vs 跨块多跳的两阶段瓶颈 |
| [`eval/SWEEP.md`](eval/SWEEP.md) | 参数扫描：分块大小、检索条数的取舍 |
| [`eval/PERFORMANCE.md`](eval/PERFORMANCE.md) | 压测与限流：服务端 1152 QPS vs 端到端 4.8 QPS |
| [`eval/BADCASE-2026-11-27.md`](eval/BADCASE-2026-11-27.md) | 一次相关性问题的完整排查与修复记录 |

> 评测数字与语料强相关：语料一变（新增课件），基线必须重跑，旧数字不可直接对比。

## 9. 常见问题

**Q1：网页打不开 / 连接被拒绝？**
服务没起来。看启动窗口是否出现 `Started QaApplication`；窗口被关掉就等于停服；
端口被占用时启动会报 `Port 8080 was already in use`，先关掉旧实例。

**Q2：回答像是原文抄了一段，还有「另见第 2 条引用」？**
用的是 `start.cmd`（mock 模式）。改用 `start-ai.cmd`。

**Q3：改了 `chunk-size` 但检索结果没变？**
分块参数在入库时生效。改完要删掉 `data/` 目录重新上传，或重启后重新执行 `python ingest_materials.py`。

**Q4：提问返回 429？**
触发了限流（默认 30 次/分钟）。等一会儿或重启服务时加 `--qa.rate-limit-enabled=false`。
注意限流按 IP 计数，同一 NAT 下的多台设备会共享额度。

**Q5：评测跑出 429、分数不可信？**
同上，跑评测必须用 `--qa.rate-limit-enabled=false` 启动。评测脚本检测到 429 会打印提示。

**Q6：上传 PDF 报「没有可提取的文本层」？**
扫描版 PDF 需要先 OCR。本项目只提取文本层，不做 OCR。

**Q7：换一家大模型厂商？**
改 `.env` 里的 `LLM_BASE_URL` 与 `LLM_MODEL` 即可，代码不需要动（OpenAI 兼容协议）。

## 10. 已知限制

1. **评测集是同源提问**：题目由检索源块生成，检索几乎不费力，分数偏乐观；加难集结果更能反映真实水位。
2. **词法检索没有语义**：同义词、跨段推理弱。语料里两份课件都讲「关键技术」，只能靠标题加权与邻块扩展缓解。
3. **多跳问题弱**：答案需要跨两段相隔很远的资料时，靠后的那段常排不进 Top-K，实测双跳同时命中率约 8/12。
4. **单机内存索引**：不支持多实例共享；重启加载约 0.5 秒（605 块）。
5. **限流按 IP**：教室或宿舍同一出口 IP 会互相影响，生产环境应改为按用户 ID。
6. **未做 OCR、多模态**：图片、表格结构、公式不在处理范围内。
