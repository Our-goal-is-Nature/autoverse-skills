# CLI Commands and Machine Contract

只在用户询问具体命令、参数、返回字段、点数或错误恢复时读取。

## 全局语法

```text
autoverse [--json] [--quiet] [--api-base URL] [--api-key KEY] [--profile NAME] <command> ...
```

全局旗标必须放在动词前。Agent 固定使用 `--json --quiet`。

## 账户族

| 命令 | 点数 | 机器 data |
|---|---:|---|
| `login` | 0 | `{status,email}` |
| `logout` | 0 | `{status}` |
| `whoami` | 0 | `{identity,email,balance}` |
| `usage` | 0 | `{balance,prices}` |
| `topup` | 0 | 默认引导返回 `{account_email,packs}`；指定 `--plan <plus|pro|ultra|test>` 时返回 `{order_id,out_trade_no,credits,cost_yuan,pay_url,qr_code}` |
| `update` | 0 | `{current,latest,update_available,command,url}` |

`login --no-browser` 会在等待回调时向终端展示授权 URL，只用于人读模式；不得与 `--json` 组合。

## 文献原子族

| 命令 | 点数 | 主要参数 | 机器 data |
|---|---:|---|---|
| `search` | 1；expanded 2；cursor 0 | query、domain、mode、year-from、year-to、type、exclude、oa、journal、conference、author、目录分级选项、title-only、detailed、fields、limit、cursor | PaperCard 列表、next_cursor |
| `resolve` | 1 | prefixed identifier（`doi:`、`pmid:`、`pmcid:`、`arxiv:`、`openalex:` 等） | PaperDetail |
| `batch` | 1/调用 | `-f/--file`，1–50 ID | identifier + PaperDetail/error |
| `authors` | 1 | name | 完整 AuthorCard 列表 |
| `related` | 1/via/page；`openalex:` 内嵌 resolve 另 1 | identifier、via、limit、offset | PaperCard 列表、via、seed、next_offset |
| `export` | 0 | `--format ris|bibtex|markdown`，`-f/--file`，`-o/--output` | `{format,text,count,skipped}`；指定 `-o` 时另有 `path` |

## Search

首屏标准调用：

```text
autoverse --json --quiet search "<query>" --limit 20
```

### 1. 服务端生效过滤选项

- `--domain`：`auto|medicine|computer_science`
- `--mode`：`auto|relevance|systematic|expanded`（`expanded` 耗 2 点数）
- `--year-from`、`--year-to`：包含起止年份的闭区间；可只提供一端。不要使用已移除的 `--year`。
- `--type`：`journal_article|review|meta_analysis|clinical_trial|case_report`，可重复。
- `--limit`：1–50，默认 20。

### 2. 客户端页内后过滤选项（CLI 0.3.10+ 本地兜底生效）

下列选项既透传给服务端，也在 CLI 本地对当前返回页生效（因此返回条数可能少于 `--limit`）：

- `--exclude`：排除标题或摘要中包含指定词汇的论文（不区分大小写），如 `--exclude survey`，可重复。
- `--oa`：仅保留 `is_oa == true` 的开放获取文献。
- `--conference` / `--conf`：仅保留会议论文集出版物（匹配 `venue_type` 或 `publication_types`）。
- `--journal`：仅保留学术期刊出版物。
- `--author`：作者姓名子串匹配，如 `--author "Albert Gu"`。

### 3. 目录分级过滤选项（依赖服务端 Catalog 开关）

当目标 relay 开启 Catalog 服务时生效；当服务端关闭 Catalog 时会被服务端忽略（不报错、不过滤），此时请在拿到 JSON 后自行按 `venue` 核对：

- `--ccf`：中国计算机学会刊会评级（`A`/`B`/`C`，可重复）。
- `--cast`：中国科协高质量科技期刊分级（`T1`/`T2`/`T3`，可重复）。
- `--pku`：北京大学《中文核心期刊要目总览》布尔开关。
- `--cscd`：中国科学引文数据库分级（`core`/`expanded`）。
- `--cssci`：中文社会科学引文索引分级（`core`/`expanded`）。
- `--abdc`：国际商学院学术期刊评级（`A*`/`A`/`B`/`C`，可重复）。
- `--cas`：中科院期刊分区（如 `1区`、`2区`，可重复）。
- `--jcr`：JCR 四分位数（如 `Q1`、`Q2`，可重复）。
- `--directory`：通用目录标签（如 `fms:T1`）。

### 输出与投影模式

- `--title-only`：仅输出清洗后的纯文本标题（一行一篇，零表头零边框零游标），专用于管道。
- `--detailed`：展开富文本卡片模式（输出多源标识、期刊/年份/类型、作者、目录评级、学科主题、关键词、MeSH、OA 直链与完整摘要）。
- `--fields`：可选的源字段稀疏投影（仅在服务端支持时生效），如 `--fields id,title,venue.name`。

### 翻页

```text
autoverse --json --quiet search --cursor <token> --limit 20
```

cursor 模式禁止 query 及所有过滤条件（保持与首屏完全一致的分页序列）。token 不透明。

## Resolve and Batch

`resolve` 接受 `doi:`、`pmid:`、`pmcid:`、`arxiv:`、`openalex:` 等稳定前缀标识符。

`batch` 文件支持路径或 `--file -` 从 stdin 读取。文件必须 UTF-8、一行一个 ID、1–50 条。

## Export

把已保存的 `search` / `resolve` / `batch` JSON 在本地组装成 RIS、BibTeX 或编号题录 Markdown。不登录、不请求 `/v1`、不扣点。

```text
autoverse --json --quiet export --format ris|bibtex|markdown -f <json文件>
autoverse --json --quiet export --format ris --file -
```

- `--format` 只接受小写 `ris`、`bibtex`、`markdown`。
- `-f` 与 `batch` 相同：路径或 `-` 表示标准输入。文件必须是 UTF-8 JSON。
- `-o` / `--output` 可直接写入 UTF-8 文件（CLI 0.3.4+）；未传 `-o` 时从 `data.text` 取得组装文本。
- `request_id` 为 `null`。`count` 为写出条数，`skipped` 为无标题而跳过的条数。有 `-o` 时 `path` 为写入路径。

## Related

```text
autoverse --json --quiet related <prefixed-id> --via references|cited-by|similar --limit 20
```

- `references` / `cited-by` 支持 `--offset`；
- `similar` 固定 `source=recent`，禁止 `--offset`；
- **直连 ID（仅耗 1 点数，无需预 `resolve`，CLI 0.3.10+）**：
  - `doi:<value>` 或裸 `10.xxx/yyy` 直接映射为 `DOI:<value>`（自动剥离 `https://doi.org/` 前缀并对 `/` 做 URL 编码）；
  - `pmid:<digits>` → `PMID:<digits>`；
  - `semantic_scholar:<paperId>` → `<paperId>`；
  - `s2:<digits>` → `CorpusId:<digits>`；
  - `mag:<digits>` → `MAG:<digits>`；
  - `pmcid:PMC10328000` / `pmcid:10328000` → `PMCID:10328000`；
  - `arxiv:<id>` → `ARXIV:<id>`（支持含斜杠的早期编号如 `hep-th/9901001`）；
- **需预解析 ID**：`openalex:<id>` 先调 `resolve`（另耗 1 点数），按 `pmid` → `semantic_scholar` → `corpus_id` → `pmcid` → `arxiv` → `mag` → `doi` 依次选取可用 ID；
- 裸数字拒绝（`RELATED_ID_PREFIX_REQUIRED`）；
- `references` / `cited-by` 在上游提供引用边信息时保留 `relation.contexts/intents/is_influential`；没有边信息时省略 `relation`；`similar` 不产生 `relation`；
- 503 不降级 search。

## PaperCard / PaperDetail

```json
{
  "id": "doi:10.x/y",
  "title": "Paper title",
  "year": 2025,
  "publication_date": "2025-06-30",
  "venue": "Journal",
  "venue_type": "journal",
  "venue_issn": "1234-5678",
  "first_author": "A. Smith",
  "author_count": 4,
  "authors": ["A. Smith", "B. Jones"],
  "author_details": [{"name":"A. Smith","sequence":1,"author_id":"a1","orcid":null,"affiliations":[]}],
  "publication_types": ["review"],
  "identifiers": {"doi": "10.x/y", "pmid": "123", "semantic_scholar": "abc123", "corpus_id": "284789554"},
  "abstract": "Full abstract text...",
  "citation_counts": [{"provider":"openalex","value":42}],
  "open_access": {"is_oa":true,"status":"gold","url":"https://...","license":"cc-by","provider":"openalex"},
  "is_oa": true,
  "oa_url": "https://...",
  "directory_facts": [{"scheme":"ccf","tier":"A","category":"AI","release":"2022"}],
  "directory_tag_keys": ["ccf:A", "cas:1区", "jcr:Q1"],
  "topics": [{"label":"Artificial Intelligence","score":0.95}],
  "keywords": ["Machine Learning", "Neural Networks"],
  "mesh_terms": ["Algorithms"],
  "is_retracted": false,
  "metrics": {"fwci": 2.15},
  "subjects": ["Computer Science"]
}
```

`search`、`resolve`、`batch` 和 `related` 使用同一公开科研字段集合（上表全部字段）。`batch.items[].paper` 与 `resolve.data` 保持一致；`search.data.items[]` 与 `related.data.items[]` 也使用同一形状。被引按来源分别返回（读取 `citation_counts[0].value`），不合成单一数字。

`authors` 额外返回 `aliases`、`paper_count`、`citation_counts`、`h_index` 与 `external_ids`。`related` 的 `references` / `cited-by` 条目在上游提供引用边字段时附加 `relation`（包含 `contexts`、`intents`、`is_influential`）；`similar` 不附加 `relation`。没有引用边信息时省略该键，不返回空的伪关系。

默认不返回 route、source_status、usage、sources、provenance、conflicts 或 Provider 原始对象。高级原始调试才使用 `api`。

## Error Codes

| code | Agent 行为 |
|---|---|
| `INVALID_SESSION` / `INVALID_API_KEY` | 登录或检查明确提供的 CI Key |
| `INSUFFICIENT_CREDITS` | usage/topup，停止 |
| `QUERY_REQUIRED` | 首屏补 query |
| `CURSOR_OPTION_CONFLICT` | cursor 页移除 query/filter |
| `LIMIT_OUT_OF_RANGE` | 改为 1–50 |
| `INVALID_DOMAIN/MODE/PUBLICATION_TYPE` | 使用 help 枚举 |
| `INPUT_FILE_NOT_FOUND/NOT_READABLE/NOT_UTF8/EMPTY` | 修正输入 |
| `OUTPUT_FILE_INVALID` | `-o` 须是文件路径，不能是 `-` |
| `OUTPUT_FILE_NOT_WRITABLE` | 换可写的 `-o` 路径 |
| `INVALID_EXPORT_FORMAT` | 改为小写 `ris` / `bibtex` / `markdown` |
| `EXPORT_INPUT_INVALID` | 换成 `search` / `resolve` / `batch` 成功包或题录数组 |
| `EXPORT_NO_RECORDS` | 输入须至少一篇带非空标题的题录 |
| `BATCH_LIMIT_EXCEEDED` | 拆成最多 50 条 |
| `RELATED_ID_PREFIX_REQUIRED/INVALID/UNUSABLE` | 改用带前缀的 `doi:`、`pmid:`、`semantic_scholar:`、`pmcid:`、`arxiv:`、`s2:` 或 `mag:` |
| `RELATED_OFFSET_NOT_SUPPORTED` | similar 移除 offset |
| `CONNECT_TIMEOUT` / `POOL_TIMEOUT` / `NETWORK_ERROR` | 未发出计费请求；排查代理/网络后按 `retryable` 最多再试 1 次 |
| `REQUEST_OUTCOME_UNKNOWN` | 请求已发出但未收到响应；查 usage，不重发 |
| `ALL_SOURCES_UNAVAILABLE` | 按 retryable 最多一次，然后停口 |

## Escape Hatch

```text
autoverse --json --quiet api -X GET /v1/...
```

只在用户明确要求高级原始 API 调试时使用；普通调用优先精选动词。
原始成功响应可以是 JSON 对象或数组；CLI 会保持对象，并把顶层数组放入 `data`。
