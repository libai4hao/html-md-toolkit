# SOP：富文本 HTML 转干净 Markdown（微信公众号 / 另存网页）

> 适用范围：把"另存为网页"得到的富文本页面（典型是 `mp.weixin.qq.com` 文章页）整篇转成可读、可归档的 Markdown，要求**文字不丢、格式不脏、图片不失**。
> 四条分支：**A 图文页**（正文在 `#js_content` 里）走 `html_to_md.py`；**B 图片型图文消息**（正文是 N 张长图，靠 JS 注入）走 `wechat_picture_page.py`；**C 版式固定的重噪声单页**（白名单 class + 多形态兜底）走 `convert.py`；**D 整棵目录批量**走 `html2md_batch.ps1`（pandoc）。
> 已验证案例：一篇 400 KB 的静态技术长文（分支 A）；一篇「17 张图讲透 XX」的长图合集（分支 B）。
> 核心原则：先判断分支再动手；能机械化的交给脚本，结构性缺陷与图内文字人工复核。

---

## 0. 一页速查

**先判断分支**：下载/渲染后的 HTML 里 `body` 纯文本 < 200 字、没有 `#js_content`、但能搜到 `picture_page_info_list` → 分支 B；否则分支 A。

分支 A（图文页）：

```
① 定位正文容器 → ② 去页脚与噪声 → ③ 代码块换行还原 → ④ 图片取 data-src
→ ⑤ section 归一为段落 → ⑥ markdownify 转换 → ⑦ 后处理 → ⑧ 结构修补（§3 四类）
→ ⑨ 校验（行覆盖 / 图片可访问 / CommonMark 渲染）
```

```powershell
python 脚本/html_to_md.py "文章.html" --verify --check-images --localize-images
```

`--localize-images` 把正文远端图下载到 `assets/<md 名>/` 并改写为相对路径；归档必须开，否则 mmbiz 外链迟早失效。

分支 B（图片型图文消息）：

```
① 无头浏览器渲染出真实 DOM → ② 按顶层对象取 picture_page_info_list
→ ③ 下载图片（仅作转录素材）→ ④ 生成 YAML 头 + 导语 + 每卡占位小节的骨架
→ ⑤ 逐张读图转录 → ⑥ 占位标题换成卡片真实标题 → ⑦ md_verify.py 校验 → ⑧ 删除图片与图片行
```

```powershell
python 脚本/wechat_picture_page.py `
  "https://mp.weixin.qq.com/s/<id>" --out "标题.md" --drop "1,17" --overwrite
python 脚本/md_verify.py "标题.md"
```

产出默认落在源文件同目录同名 `.md`；要覆盖已有文件必须加 `--overwrite`。归档位置就是你的笔记库目录，文件名用文章标题。

不是公众号页面时怎么选：**单页、版式固定、噪声极多、要可复现** → 分支 C（`convert.py`）；**整棵目录几十上百个 html、只要覆盖率** → 分支 D（`html2md_batch.ps1`）。

---

## 1. 前置条件

- Python 3 + 依赖：`python -m pip install beautifulsoup4 markdownify markdown-it-py`
- 分支 A：源文件是**静态 HTML**（浏览器"另存为：网页"即可）。
- 分支 B：需要本机有 Edge 或 Chrome（脚本自动找 `Program Files` 下两家的路径，也可 `--browser` 指定）。微信新版图文消息的正文用 JS 注入，`curl` 只能拿到空壳，必须渲染。
- 文本编码自动识别，顺序：`utf-8-sig` → `utf-8` → `gb18030`。

---

## 2. 脚本参数

### 2.1 分支 A：`html_to_md.py`

| 参数 | 作用 | 默认 |
|---|---|---|
| `input` | 源 HTML | 必填 |
| `-o/--output` | 输出路径 | 同名 `.md` |
| `--title/--author/--source/--url` | 覆盖 YAML 头字段 | 取 `og:title` / `meta author` / `og:site_name` / `og:url` |
| `--content-id` | 正文容器 id | `js_content`（找不到会按 class → tag → 最长 div 兜底） |
| `--footer-keywords` | 页脚特征词，逗号分隔 | `如有文章对你有帮助,关注公众号,长按识别,点击关注,点赞是最大的支持` |
| `--footer-ratio` | 只在文档尾部该比例之后找页脚 | `0.75` |
| `--images` | `content`=留内容图丢 gif/头图；`all`=全留；`none`=全丢 | `content` |
| `--alt` | `auto`=用图片前一段文字作 alt；`none`=留空 | `auto` |
| `--no-frontmatter` | 不生成 YAML 头与 H1 | 关 |
| `--verify` / `--check-images` | 行覆盖核对 / 图片 URL 状态码核对 | 关 |
| `--localize-images` | 正文远端图下载到 `assets/<md 名>/NN.ext`，改写为相对路径 | 关 |
| `--assets-dir` | 图片本地化目标目录 | `<md 同目录>/assets/<md 名>` |
| `--dry-run` | 只打印统计不写文件 | 关 |

脚本输出 JSON 报告：正文容器来源、移除的页脚、代码块数、图片保留/丢弃数、`section→p` 数量、结构统计、校验结果。

### 2.2 分支 B：`wechat_picture_page.py`

| 参数 | 作用 | 默认 |
|---|---|---|
| `input` | 文章 URL，或已渲染的 `.html` | 必填 |
| `-o/--out` | 输出 md 路径 | `<标题>.md`（当前目录） |
| `--browser` | 浏览器可执行文件 | 自动找 Edge/Chrome |
| `--budget` | 渲染等待预算（毫秒） | `12000` |
| `--drop` | 跳过卡片序号，逗号分隔（封面、关注引导、二维码卡） | 空 |
| `--tags` | YAML tags | 取原文话题标签（如 `#限流 #后端开发`） |
| `--author` | 覆盖公众号名 | 取 `js_wx_follow_nickname` |
| `--keep-html` | 存渲染后的 DOM 便于复查 | 关 |
| `--no-download` | 不下载图片，md 直接引用微信 CDN | 关 |
| `--overwrite` / `--dry-run` | 覆盖 / 只解析不写文件 | 关 |

产出三件：`标题.md` 骨架、`assets/标题/01..NN.jpg`、`标题.manifest.json`（每张卡的 url/尺寸/本地路径，供转录时核对）。

### 2.3 分支 C：`convert.py`（白名单优先 + 多形态兜底）

适用：单页、站点版式固定、噪声极多（SSR payload、导航、二维码、广告），且要求"同一源再跑一次产出等价"。零第三方依赖。

```powershell
python 脚本/convert.py 页面.html --check      # 只读预检：编码、一致性告警、形态、残留
python 脚本/convert.py 页面.html              # dry-run：md 打到 stdout，不写盘
python 脚本/convert.py 页面.html --apply      # 写盘；已存在先备份 .md.bak
python 脚本/convert.py 页面.html --apply --frontmatter   # 归档用：补 YAML 头，md_verify --strict 才过
```

形态判定顺序：白名单 class 命中 → 问答（`h1#questionTitle` / `best-answer`）→ 表单（`div.question` ≥ 2）→ 知乎搜索结果页 → 通用文章。`.mht` / `.mhtml` 先解包再解析。细节见 `docs/形态兜底转换器.md`。

### 2.4 分支 D：`html2md_batch.ps1`（pandoc 批量）

适用：整棵目录 / 通配符，一次几十上百个 html，优先覆盖率与速度，不追求版式完美。

```powershell
.\脚本\html2md_batch.ps1 -Source "docs" -OutDir md_output -Incremental -Log convert.log
```

输出树镜像源目录，默认跳过构建与缓存目录，有失败文件退出码 1。产物若要归档，仍建议过一遍 `md_verify.py`。细节见 `docs/批量转换-pandoc.md`。

---

## 3. 四个必查的结构缺陷（分支 A，脚本不做，人工复核）

> 下表前四行脚本不处理，必须逐段读过再改；后两行已脚本化（2026-11 起），人工只做复核。

| 现象 | 判据 | 修法 |
|---|---|---|
| **引言被吞成列表项** | 列表第一项以「：」结尾且后面还有 ≥2 项 | 该项提为独立段落，与列表之间空一行 |
| **结论段被塞进列表** | 列表项之后出现缩进 2 空格的独立句子 | 提出列表，独立成段 |
| **代码块打断列表** | 列表项以「：」结尾 → 紧跟顶格 ``` 围栏 → 围栏后还有正文或后续条目 | 改为有序列表（`1.` `2.`），围栏与后续段落整体缩进 3 空格；CommonMark 合法，Obsidian / VS Code 可正常渲染 |
| **软换行粘连** | 上一句已用句号/问号收尾，下一句却同一段 | 中间补空行，拆成两段 |
| **代码卡片被拍成一行**（已脚本化） | `<pre>` 下每行一个 `<code>` 兄弟节点，`get_text()` 只剩一行 | 脚本按 `<code>` 逐行还原、语言取 `data-lang`；人工复核围栏语言与缩进 |
| **块级 span 列表被吞成一段**（已脚本化） | 一个 `<p>` 里 N 个 `display:block` 的 span，每项以列表前缀开头（`•` / `①②③` / `1.`） | 脚本改写成 `ul`/`ol`；`•` 与序号混排的保持原样交人工 |

### 3.1 分支 B 的人工步骤（脚本到骨架为止）

脚本已机械完成：渲染、取卡、下载、YAML 头、导语、每卡占位小节、manifest。剩下三件事只能人做：

1. **逐张读图转录**：`## 卡片 NN` 下面按图内结构写——卡片标题→小节标题，要点→`-` 列表，底部高亮句→`>` 引用，图内代码→围栏（Lua 标 `lua`，Nginx 标 `nginx`）。删掉占位注释。
2. **补 alt（仅在保留图片时）**：每张图写成 `![中文描述](assets/.../NN.jpg)`，不能留空；按默认口径（转录后不留图）则直接删掉图片行，不需要 alt。
3. **卡片顺序 vs 作者目录**：卡片排版顺序常与作者自己给的目录不一致（本例 6 条铁律卡排在 06 集群限流之前）。按作者目录归位，并在交付说明里写清"归位了哪几节"。

> 判定围栏缩进是否合法，**不要用 python-markdown**（它不支持列表内缩进围栏，会把代码渲染成行内文本）；用 `markdown-it-py`（CommonMark）验证：`MarkdownIt("commonmark").render(md)`。`md_verify.py` 已内置。

---

## 4. 踩过的坑与对策

| 坑 | 表现 | 对策 |
|---|---|---|
| 脚本名撞标准库 | 命名为 `inspect.py` 时 `from bs4 import` 报 partially initialized module | 换文件名 |
| 删页脚删掉整篇 | 取"第一个"命中关键词的 `<section>`，它包裹全文，decompose 后正文全没 | 收集全部命中块，**只删最后一个（最内层）**；脚本用"尾部 75% 之后 + 循环删最内层" |
| 代码块压成一行 | `<pre><code>` 的换行是 `<br/>`，`get_text()` 不产生换行 | 先把 `<br>` 全部 `replace_with("\n")` 再取文本 |
| 图片空链接 | 微信图片真实地址在 `data-src`，`src` 为空 | 写回 `src` 再转换，否则输出 `![]()` |
| 段落粘成一块 | 微信用 `<section>` 当 `<p>` 用，markdownify 不认 | 只含行内内容的 `section` 改名 `p`（判据：子元素中没有 p/ul/li/pre/h 等块级标签） |
| **代码卡片的代码只剩一行** | `<pre>` 里每行一个 `<code>`，`<br>` 替换管不到 | 逐 `<code>` 取行重写成纯文本，再进 `convert_pre` |
| **列表被吞成一整段** | 作者用 `display:block` 的 span 当 `<li>` | 判据（全为 span + display:block + 每项都以 `•`/`①②③`/`1.` 开头且写法一致）成立才改写成 `ul`/`ol` |
| **归档 md 里还挂着微信 CDN 图** | mmbiz 图要 Referer、会过期 | `--localize-images` 落盘 `assets/<md 名>/` 并改相对路径 |
| **source 一栏全是「微信公众平台」** | `og:site_name` 给的是站点名，不是号名 | 先取 `js_wx_follow_nickname`，再退回 `js_name`，最后才用 `og:site_name` |
| 后处理误伤围栏 | 清理"残留双反引号"的正则 ` ``→` ` 会把 ``` 降级成 `` | 逐行处理，`lstrip().startswith("```")` 的行跳过 |
| 头图判定抓错上下文 | 取 alt 时向上找到正文容器之外，抓到页面标题 | `prev_text_alt` 上溯必须止于正文容器 |
| **HTML 里根本没有正文** | body 纯文本只有几十字，`#js_content` 空，`html_to_md.py` 报"最长文本 div（18 字）" | 判断为图片型图文消息，改走分支 B；`curl` 无效，渲染后用无头浏览器 `--dump-dom` |
| **17 张图抓成 35 张** | `picture_page_info_list` 每张卡里还有 `live_photo` / `format_info` 嵌套对象，也带 `cdn_url` | 先按 `{}` 配平切成**顶层对象**，每个对象只取首个 `cdn_url`；再按 md5 去重兜底 |
| **`#js_content` 有字但不是正文** | 只有标题、摘要、话题、地区时间 | 导语取 `og:description`（原文用字面量 `\x0a` 分行，按它 split） |
| **作者抓成一段 JS** | 正则匹配 `js_wx_follow_nickname` 会命中脚本里的同名变量 | 用 bs4 取 `id=js_wx_follow_nickname` 节点的文本 |
| **发布时间取不到** | `create_time` 在 `cgiDataNew` 根对象上，不在每张卡里 | 全局正则 `create_time:\s*'(\d{4}-\d{2}-\d{2})` |
| **对比卡表格渲染成纯文本** | CommonMark 不含表格语法，`| a | b |` 原样输出 | 改成成对的分组列表（`**日志版（精确）**` + 列表） |
| **图片外链以后打不开** | mmbiz 图需 Referer，长期归档不可靠 | 默认**转录后删图**，正文只留一句来源说明；确需保留插图才下载到 `assets/<md 名>/` 并用相对路径，任何情况都不写远端图 |
| **骨架里列表被空行拆散** | 逐行 append 再补空行，`- a` 与 `- b` 之间会插空行，渲染成两个列表 | 连续同类行先分组，整组写完再补一个空行 |

---

## 5. 验收标准

分支 A：

- [ ] **行覆盖**：原文每个非空行，去掉空白与标点后能在 md 中找到（`--verify` 输出"未匹配行: 0"）
- [ ] **代码块**：围栏成对，数量 = 原文 `<pre>` 数（页脚里的 pre 已随页脚移除）；SQL 语句块标 `sql`，客户端输出标 `text`
- [ ] **图片**：数量 = 内容图数量（不含头图/二维码/动图），`--check-images` 全部 200
- [ ] **标题**：H1 1 个，H2/H3 数量与原文一致（先在原文统计 `<h2>`/`<h3>`）
- [ ] **渲染**：markdown-it 渲染后，列表内代码块落在 `<pre>` 内
- [ ] **图片本地化**：开 `--localize-images` 后正文里没有远端图（`md_verify --strict` 的「远端图」为 0）

分支 B：

- [ ] **卡片数**：顶层对象数 = 页面指示器 `N / N` 的 N（本例 17）
- [ ] **保留数**：`--drop` 掉封面与关注引导卡后，正文卡数 = 图片文件数（本例 15）
- [ ] **无占位残留**：全文搜不到 `## 卡片 NN` 与 `<!-- 在这里转录` 字样
- [ ] **alt 齐全**：`md_verify.py` 的"空 alt"为空列表
- [ ] **图内代码**：围栏数 = 含代码的卡片数 ×2（本例 Lua + Nginx = 4）
- [ ] **顺序**：与作者目录一致，或交付说明里写明归位了哪几节

两分支共同：

- [ ] **干净度**：无 `\xa0`、无行尾空格、无三连空行、无正文残留的 ``` `` ```、无"在看/转发/关注公众号"页脚
- [ ] **元信息**：YAML 头 title/author/source/url 齐全，`source` 用「公众号名」，能取到就补 `published` 与 `tags`

### 5.1 自动化回归（2026-11-18 新增）

```powershell
cd <仓库根>
python -m unittest discover -s tests -v          # 19 项，约 1.5 秒
python 脚本/md_verify.py <成品.md> --strict        # exit 0 才算过
```

退出码约定（可挂巡检或提交前钩子）：

| 脚本 | exit 0 | exit 1 | exit 2 |
|---|---|---|---|
| `wechat_picture_page.py` | 全部图片落地 | — | 有图片下载失败 |
| `md_verify.py` | 无硬缺陷 | BOM / 缺 frontmatter / 图片缺失 / 围栏未闭合或未渲染 | 参数或文件错误 |

`--strict` 额外把"空 alt""占位残留""图片走远端外链"升为硬缺陷——归档进知识库时开这个。

---

## 6. 案例（脱敏摘要）

### 6.1 分支 A：一篇静态技术长文

| 项 | 值 |
|---|---|
| 输入 | 单页静态 HTML，400 KB / 3854 行，正文在 `#js_content` |
| 输出 | 308 行 md |
| 正文 | 8005 字 / 256 个非空行，**未匹配 0** |
| 结构 | H2 10、H3 9、列表 111 项、代码块 2、内容图 5 |
| 清理 | 页脚推广区块 1 个（含 4 张图，其中 2 gif）、头图 1 张 |
| 图片 | 5/5 返回 200 `image/png`，补中文 alt |
| 手工修补 | 3 处：引言提为段落、结论段提出列表、"分区适合的场景"改有序列表内嵌代码块 |

### 6.2 分支 B：一篇「N 张图讲透 XX」的长图合集

| 项 | 值 |
|---|---|
| 输入 | 公众号文章 URL（curl 得 588 KB 空壳，body 仅 93 字） |
| 渲染 | Edge `--headless=new --dump-dom --virtual-time-budget=12000`，3.7 MB DOM |
| 输出 | 248 行 md；按本仓库默认口径只留转录正文，不保留原图 |
| 卡片 | 顶层 17 张，`--drop 1,17` 去掉封面与关注引导卡，正文 15 张 |
| 转录 | 15 张逐张读图转文字：9 节正文 + 4 个对比/清单卡 + 1 张金句卡 |
| 排序 | 卡片排版顺序常与作者目录不一致，按目录归位并在交付说明里写清 |
| 改写 | 2 个对比表改成分组列表（CommonMark 不渲染表格）；图内代码按原样入围栏 |
| 校验 | 围栏成对、`<pre>` 2 个、无 nbsp / 行尾空格 / 三连空行 |

---

## 7. 已知局限

- 分支 A 只吃**单页静态 HTML**；多图集、分页文章需逐页保存后合并。
- 分支 B 只能处理"图片在 `picture_page_info_list`"这一类（微信图文消息）。若某个号的卡片图走别的字段，脚本会直接报"没有 picture_page_info_list"，需先 dump 一次 DOM 找字段。
- 分支 B 的**图内文字无法机械提取**，必须视觉模型逐张转录；张数越多耗时越长，17 张约十几分钟。
- 无头渲染依赖本机浏览器；`--budget` 太小会拿到未渲染完的 DOM（症状仍是 body 文字很少）。
- 表格不还原：微信表格多以图片形式存在；真 `<table>` 由 markdownify 转成 md 表格，但 CommonMark 渲染器不认，归档前改成列表或保留 HTML 表格。
- 自动 alt 是"前一段文字"，只解决"有无"，措辞仍需人工。
- 页脚识别靠关键词 + 尾部比例，站点风格差异大时要传 `--footer-keywords`；宁可漏删也不要多删。
- 不处理目录、脚注、公式（LaTeX 会退化成纯文本）。

---

## 8. 相关文件

| 文件 | 说明 |
|---|---|
| `脚本/html_to_md.py` | 分支 A 主脚本 |
| `脚本/wechat_picture_page.py` | 分支 B 主脚本（渲染 + 取卡 + 下载 + 骨架） |
| `脚本/convert.py` | 分支 C 主脚本（白名单 class + 多形态兜底） |
| `脚本/html2md_batch.ps1` | 分支 D 主脚本（pandoc 批量并行 + 增量 + 日志） |
| `脚本/md_verify.py` | 成品校验：图片可解析、空 alt、空白、围栏、CommonMark 渲染 |
| `tests/test_pipeline.py` | 回归测试；`WXPIC_FIXTURE` / `HTMLMD_FIXTURE` 指向自有样本时跑真实用例 |
| `tests/test_convert.py` | 分支 C 的 82 项回归（内联夹具，无需真实语料） |
| `docs/形态兜底转换器.md` | 分支 C 的设计取舍、形态判据与边界 |
| `docs/批量转换-pandoc.md` | 分支 D 的参数与镜像规则 |
| `docs/PITFALLS-形态兜底.md` | 30 条踩坑记录 |
