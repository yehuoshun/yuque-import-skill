---
name: yuque-import-skill
description: 语雀知识库全量目录导入与对账修复技能。把本地目录树整棵导入语雀（文件夹=TITLE 目录节点、文件=文档，DFS 先序保持层级，断点续传），导入后对账修复错位节点。当用户要求「把这个目录/代码库/资料树导入语雀」「按目录结构建语雀知识库」「把 GitHub 项目/开源仓库导入语雀」「按开源项目流程到语雀」「把网站/教程站抓取到语雀」「网页抓取导入语雀」「语雀导入遇到挂错层级/重复节点」「把小说/这本 txt/epub 导入语雀」「小说导入语雀」「把 docx/pptx/excel/csv 目录导入语雀」「办公文档导入语雀」时使用。
---

# 语雀全量目录导入 — AI 工作流

> 实战验证：sts2-res 反编译源码 3921 节点整库导入，零重复零缺失（2026-10-05）。

---

## 🚫 硬规则（优先级最高，逐条遵守）

1. **断点必须每节点落盘**：progress.json 在每个节点「创建+挂载成功」后立即保存，禁止攒批（攒批=中断丢一批 + 父级映射缺失 → 文档挂根错位，v1 事故）
2. **根节点判断用 `not parent_uuid`**：语雀 TOC 里根节点的 `parent_uuid` 是**空串 `""`** 不是 null，`n.get("parent_uuid")` 为 falsy 即根
3. **文档创建后不会自动进 TOC**：`create_doc` 之后必须 `PUT /toc` + `appendNode` 挂载，两步缺一不可
4. **路径重建算法**：从节点自身开始 `while True: parts.append(title); 若 parent_uuid 为空则 break; 上移父节点`——先加自己再上移；从父开始拼会丢根层前缀导致全量误报错位
5. **挂载校验**：appendNode 返回的 TOC 里必须 find_node 到刚挂的节点（title/doc_id 双查），找不到＝当作失败重试，不许静默跳过
6. **同父节点重名检测**：导入前先跑对账（reconcile），重复组数>0 时先清重复再导
7. **文件名带后缀**：文档标题 = 文件名（含扩展名），目录 TITLE = 文件夹名，与磁盘一致
8. **单篇内容校验（2026-10-13 老板定）**：创建/更新响应自带 `word_count`——真实文本正文必须 `>0`，否则正文没进去（曾静默丢成占位注释，hi-byte 误判事故）；占位/图片段（`<!--`/`![` 开头）和纯空白允许 0。校验失败按普通失败走静置重试
9. **知识库节点上限 5000（2026-10-14 老板拍板）**：语雀单库节点硬上限 5000。`prep` 节点数（含超限文件 512KB 切分的预估分片）> 5000 时必须分库：按顶层目录拆多个库（命名 `项目名-<顶层目录>（commit）`），不硬塞单库；`yuque_repo_import.py prep` 已内置 >5000 警告。**首选拆法（2026-10-21 rea 首次实锤）**：主库保留全部、只把最大的一块挪出去（本次挪 `tests/`），两库描述**互指对方完整 URL** —— 见 `references/github-repo-to-yuque.md` 坑 47。**层级超过一级时（如 `src/` 自身 >5000、再拆出 `src/domain`）命名用路径拼接**：`项目名-<上级目录>-<子目录>（commit）`、slug 同形（实例 `rea-src-domain（76e319b8）` / `rea-src-domain-76e319b8`），且库描述里写全相对路径（`src/domain`）消除「路径拼接 vs 目录名」的歧义；同 commit 重建库的 `-r2` 后缀暂不统一（2026-11-29 老板拍板）
   ⚠️ **别把两个「5000」混了（2026-10-21 老板拍板强调）**：本条是「**单库节点数**上限 5000」（容量/结构限制，超了必须分库）；限流里的 5000 是「**账号级请求数/小时**」（速率限制，超了报 429）。两者**独立且同时生效**——分库能解前者，但分库后多库并跑的请求数要合起来看要不要撞后者。
10. **图片目录别进导入根目录（2026-10-15 HgInit 实战）**：tree_import 会把图片/二进制文件建成**独立占位文档**（每张图一个节点，垃圾）。图片必须：先 `upload_image` 预传语雀 CDN（cookie 见 `--cookie-config`）+ 重写 md 引用为 CDN URL（`img_map.json` 缓存防重传）——**现成脚本 `scripts/yuque_rewrite_images.py`**（同时吃 markdown `![]()` 与 HTML `<img src>` 两种写法，**单/双引号都吃**；`--throttle` 控速、`--dry` 只统计），再从导入根目录**删掉图片文件夹**，只导 .md。Sphinx/仓库类 rst→md 转换后尤其注意（`_images/` 等目录）；缓存文件（`img_map.json` 等）同样不能留在导入根目录

11. **知识库描述必须标注来源（2026-10-18 老板拍板）**：`create-book --desc` 一律写清来源，格式 `来源：<URL>[@ <commit>] ｜ <口径/作者说明> ｜ 导入 <日期>`（有多源就都写上，如「站点 + 源仓库」）。开源项目口径至少 `来源：<repo url> @ <commit>`；网站口径写 `来源：<源站 URL>`；双轨库（原版 + 解析）要注明「原版原件附件 + 解析」。**禁止空描述、禁止只有库名**——描述就是下次能凭它找回来源的那一行。
   ⚠️ **描述有长度上限（2026-10-20 实捶）**：`create-book` 的 `--desc` 太长会返回 `HTTP 400 验证失败，一般是路径名冲突，或者文章标题不符合要求`（**报错信息完全误导，跟名字/slug 无关**）——实测 251 字符通过、261 字符被拒（约 250 封顶）。超了就把括号说明压短，别去改库名/换 slug。
   📌 **多库（同一源拆成多个知识库）必须互指（2026-10-21 老板拍板）**：每个库的描述里都要写清「本库包含什么 + 其余部分另见对方**完整 URL**」，格式 `来源：<URL> @ <commit> ｜ <本库范围> ｜ <其余范围>另见 <对方库完整 URL> ｜ 导入 <日期>`；**两边都写，禁止只写一边**（只写一边等于断链）。拆库口径见硬规则 9 + `references` 坑 47。
12. **附件（`type=attachment`）只给 PDF（2026-10-21 老板拍板）**：**只有 PDF 原件允许上传附件**；其他任何文件一律**不上传附件**——包括资源索引型仓库的原件 JSON（legado 那套「原件附件轨」停用）、MkDocs 站的 mp4/zip/rar、素材包等。落地：① 原件若上游有直链（如 `legado.aoaostar.com/sources/<file>`）就在索引里给**直链**，不上传；② 本地才有的非 PDF 资源**保留原相对路径、不重写、不删**，并在文档里注明「未上传」；③ **图片例外**，仍走 `type=image` CDN（硬规则 10，那是图片接口不是附件）。
13. **并行导入不同任务可行，但同一 progress.json 绝不允许跑两个进程（2026-10-25 十幽灵事故）**：**并行没问题**——rea 拆库（10-21，两库各 progress 并行）、fpb52 子并发（10-23，互不共享文件）都实证过：v2 API 100 QPS 够，**唯一红线 = 账号级请求数 5000/h 合计别超**（10-24 两库并行合计 ~5851 撞过 429，动手前先提前算总数）。**严禁的是同一任务/同一 progress.json 被两个进程同时写**：双写竞争 → 断点账本互相覆盖，导入/重建交错 → 幽灵文档（docs 数 ≠ TOC DOC 数）。本次实况：误发两个 `tree_import --toc-md` 共用 `/tmp/p029-progress.json` → 全量双写 10 幽灵（docs 20 vs TOC 10），逐个 DELETE + 回查 404 才清掉。**铁律：一个 progress.json 只能有一个进程；多任务并行必须各用各的 progress.json；发命令前确认没有残留旧进程在写同一账本。**
14. **禁 shell 循环 wrapper 套娃，子代理退出前必须清自己起的进程（2026-10-27 fpb52 #56/#57 两次事故）**：传图/导入命令必须是**单次进程**——禁止 `for i in seq 1 60; do …; sleep; done` 式 wrapper、`timeout` 套娃、后台循环等一切无限/长循环重试（曾现：40 轮×900s、60 轮×20min、30 轮 move-stack wrapper，全在子代理退出后继续空转吃资源，还抢写同一 img_map 造成竞态）。**允许的只有**：单次有限 sleep（≤15min，到点自醒继续，如等配额 reset 窗口）。**退出纪律**：子代理/后台任务结束或撞 429 前，先 `ps` 清掉自己开的所有后台进程再退出；主会话在子代理超时/完成后也要例行 `ps aux | grep` 查残留。
15. **语雀 v2 有两层限流，别只看 x-ratelimit（2026-11-01 实捶）**：① 应用层配额 `x-ratelimit-limit: 5000`（响应头显示，reset 后余量即恢复）；② **阿里云 WAF 层频率防护（429 响应带 `aliyungf_tc` cookie，server: Spanner）——连续快速 GET 会触发，惩罚性封禁几十分钟，且无 Retry-After**。今天 09:0x 导入+六查+curl 混合连续请求 → WAF 429 反复（10:00 reset 后 20 分钟又被封）。**对策：任何验收/对账脚本的 API 请求必须间隔 ≥1.2s（建议 5s），逐库串行、库间 sleep 60s；撞 429 先停 10-30 分钟再试，别快速重试（会加重封禁）**。六查/ghost 类脚本默认连续拉页是 WAF 雷。
16. **html5lib 转 etree 后文本在 `.text/.tail`，不在子节点迭代里（2026-11-01 #142 事故）**：用 `treebuilder='etree'` 解析 HTML 后，`for ch in el` 只能拿到子**元素**，段落纯文本在 `el.text`/`ch.tail` —— 转换器只遍历元素子节点会把 `<p>纯文本</p>` 全部丢光（#142 初导 154 篇正文只剩空代码块，全部删库重导）。**取文本一律用 `''.join(el.itertext())`，或显式拼 `el.text + 子节点.tail`**；写转换器后必须抽查真实页面字节数（wc -c 对比 raw），别只看结构。同族：图片 magic 判断 `data[:4] in (b'\xff\xd8\xff', ...)` 长度不匹配永远 False → 用 `d[:3]==b'\xff\xd8\xff'` / `d[:8]==b'\x89PNG\r\n\x1a\n'` / `d[:6] in (b'GIF89a',b'GIF87a')`。
17. **bs4 转换器两个通用雷（2026-11-01 #181 实捶）**：① `render(el)` 若设计成「遍历 el.children 递归」，**el 自身是 h2/h3 时不会被处理**（标题前缀丢失变纯文本）→ render 入口先判断 `el.name` 匹配 `h[1-6]` 则单独输出再 return；② **自闭合 `<img>` 没有 children**，`inline()` 遍历 children 永远拿不到 → 图片处理必须抽成独立函数（如 `img_md(c, out)`），render 与 inline 两处都调它，不能靠 inline 递归。
- **bs4 render 入口只认子节点、不认 el 自身（坑 78，2026-11-02 #206/#208 实捶）**：`render(el)` 遍历 `el.children` 做分支判断 → **当 el 自身是 `<p>`/`<pre>` 被直接传入时（顶层元素、或块列表里 `self.render(sub)` 递归），p 的行内子节点被拆成独立行、pre 丢围栏**（markdown.tw 拆篇与 Lua 手册老式 HTML 嵌套 p 链两处都中）。修法：render 入口先判 `el.name`——`p` 走「先输出自身行内文本（排除块级子元素）+ 再递归块级子元素」的 render_p、`pre` 直接输出围栏，再 return；同族：老式 HTML（lua.org/博客园）正文全嵌在**嵌套 `<p>` 链**（深度可上千、h1 嵌 p 内后续节在其子树），深拷贝切分必错 → **渲染时遇 h1 即封口换段**（Sectioner 模式，`tmp/fpb-206-lua53/build.py` 可复用）；这类页要 `sys.setrecursionlimit(100000)`（bs4 filter 对深嵌套会 RecursionError）。
- **legacy gitbooks.io UA 嗅探（坑 79，2026-11-02 #234 实捶）**：老 GitBook 2.x 站（wusuopu.gitbooks.io 等）**桌面 UA 直接 401，iPhone UA 200**（服务端嗅探 UA），抓取必须伪装 iOS UA；且**间歇 401 成浪**——同一 URL 换时间重试就通，重试要拉开间隔（chapter05 连败 10 轮后间隔 4s×20 轮才成功）。
- **build 脚本禁止把 OUT 目录建在自己旁边并 rmtree 父目录（坑 80，2026-11-02 #227 事故）**：脚本开头 `shutil.rmtree(os.path.dirname(OUT))` 会**删掉脚本自己**——首跑进程靠已打开的 fd 勉强跑完，但 build.out 重定向目标被 unlink 丢失、二跑直接 "can't open file"。规矩：脚本、raw、out 各自分目录（`fpb-XXX/{build.py,raw,site}`），清理只删 raw/site 本身。
- **yuque_rst_convert --out 会 rmtree 目标目录（坑 81，2026-11-02 #215 实捶）**：先拷图进 out 再跑转换器 = 图全灭。顺序必须是：转换 → 再拷图（工作目录留底 copy 而非 move，双向保险）。
18. **test 6 后禁止删 progress 再全量（2026-11-01 #177/#178 两次实捶）**：test 建的 4-6 个 doc 用旧 id 落库，删 progress 全量重导会**新建新 id**，旧 doc 变幽灵（#177 清 4 个、#178 清 6 个）。test 后直接全量（保留 progress 让 test 节点 skip）即可避免；已删则必须逐个 DELETE + 回查 404。
19. **`subprocess` 收子进程输出必须显式 `encoding="utf-8"`（2026-11-20 AutoAnthony 实捶）**：Windows 下 `text=True` 按 locale(=gbk) 解码，而子进程被设了 `PYTHONIOENCODING=utf-8`，中文输出会让读取线程 `UnicodeDecodeError` → `r.stdout` 变 `None` → 上层 `prep_parse` 报 `AttributeError: 'NoneType' object has no attribute 'splitlines'`，整轮导入秒崩（`yuque_import_all.py` 的 `run_script` 已修为 `encoding="utf-8", errors="replace"`）。同族：任何 `run_script`/`check_output` 封装都要显式指定编码，别依赖 locale。
20. **`yuque_import_all.py` 全自动轮不做图片上传/重写（硬规则 10 未落地，2026-11-20 实捶）**：编排器只跑 prep/create-book/tree_import，**没有 rewrite_images 步骤** → 仓库 md 里的 `![](assets/x.png)` 会原样落成语雀正文里的本地相对路径死链（旧库当年是手工传的 CDN，所以上版没暴露）。走 `--repos` 批量前必须：① 先对 clean_dir 跑 `scripts/yuque_rewrite_images.py` 传 CDN 并重写引用（`--cookie-config` 指向 `config/yuque_cookies.txt`）；② 图片目录从导入根删掉（否则每张图生成一个占位文档）；③ 账本 `book_url` 现在回读线上真实 slug 再记（语雀会把 `AutoAnthony-705dd61` 归一化成 `autoanthony-705dd61`，记请求值就是错地址）。已导入的库发现死链时用 `PUT /api/v2/repos/{book}/docs/{id}` 直接改正文，别删库重导。

---

## 流程

### 一、导入（scripts/yuque_tree_import.py）

```bash
# dry-run 看节点清单和树序
python3 scripts/yuque_tree_import.py --root /path/to/dir --book <book_id> --progress ./progress.json --dry

# 试水前 6 个节点（验证 API/结构）
python3 scripts/yuque_tree_import.py --root /path/to/dir --book <book_id> --progress ./progress.json --test 6

# 全量导入（后台跑，断点续传；失败自动静置重试）
python3 scripts/yuque_tree_import.py --root /path/to/dir --book <book_id> --progress ./progress.json
# 可选：调整失败静置策略（默认 --pend-sleep 600 --pend-retries 3）
python3 scripts/yuque_tree_import.py --root /path/to/dir --book <book_id> --progress ./progress.json --pend-sleep 300 --pend-retries 5
```

- token 来源（2026-11-07 跨平台通用化，脚本不硬编码）：① `--token-env <变量名>`（默认 `TOKEN_L91`，兼容旧用法）；② 环境变量 `YUQUE_TOKEN` / `YUQUE_API_TOKEN`（新用户推荐）；③ `YUQUE_TOKEN_FILE=<任意文件>`；④ 常见凭据文件里的同名键 `~/.openclaw/secrets/credentials.env`、`~/.yuque/credentials.env`、`~/.config/yuque/credentials.env`、当前目录 `.env`（`export` 前缀/引号/CRLF 都能读）。新机器先跑 `python3 scripts/yuque_doctor.py`（`--net` 可联网验证）
- 失败静置重试：单个节点挂载失败（如 `TITLE 节点未在返回目录中找到`）→ 静置 `--pend-sleep` 秒（默认 600）→ 清理残留同名节点 → 重试，最多 `--pend-retries` 轮（默认 3）；仍失败才记 fail。**背景（2026-10-07 实验证实）**：高频连续创建（几百节点不间断）会让语雀 TOC 写路径积压，新建空目录挂子静默失败（响应乐观回显但实际挂根）；静置 ~10 分钟自愈，节流（每请求间隔 1.5s + 每百节点休息）可完全规避。故默认保持高频 + 失败静置重试，不主动降速，除非想稳到底（用 `--pend-sleep` 调小）+ 外部节流。
- **batch 模式（2026-10-16 新增，防积压终极方案）**：`--batch-mode [--batch-size N] [--x-login 用户名]`
  - 原理：doc 层（create_doc）不受 TOC 队列限制可连续造；**TOC 挂载改两段式**——节点统一 appendNode 挂根（根层追加实测稳定）→ 攒批 → Web API `PUT /api/catalog_nodes/batch`（batchMove，一次请求 N 个节点）批量归位。把「N 次高风险子树插入」变成「N 次低风险挂根 + N/B 次服务端批量移动」
  - 实测（2026-10-16 测试库，11 节点 5 目录 6 文件含 512KB 分片）：0 失败、无残留、DFS 序正确（目录前文件后、分片 1→2→3）
  - **顺序语义（实测）**：batchMove 的 prependChild = 「整体插到目标最前、保持数组内顺序」；同父多批若按序 flush 后批会插到前批前 → 脚本已实现「逆序逐片 flush」（最后一片先挂）保证正序
  - 依赖：`--cookie-config` 需有效 cookie/ctoken（Web API 认证，会过期）；中断后重跑自动扫描 progress 里位置未归位的节点重新入队
- **⭐ toc-md 模式（2026-10-16 新增，官方 v2 能力，推荐默认）**：`--toc-md`
  - 原理：官方 OAS（`yuque_openapi_20260722.yaml`）中 `PUT /api/v2/repos/{book_id}` 的 **`toc` 字段 = Markdown 目录树**（原文「可利用此字段批量更新知识库的目录」）。文档经 `POST /repos/{book}/docs` 建好后**自动挂到 TOC 根**，目录分组由目录树本身生成 → **逐文件建文档 + 一次 PUT 设整棵目录**即完成，无需逐节点 `appendNode`，也无需 batchMove
  - 用法：`python3 scripts/yuque_tree_import.py --root <dir> --book <id> --progress <p> --toc-md`
  - 实测（一次性库，同树对照）：134 节点库 **PUT 仅 1.1s**；与 batch 模式同树导入的 TOC **集合与顺序逐项完全一致**；分片/特殊字符标题（`weird[1] (x).md`/`a](b`/`p[q](r`/中文）7/7 原样正确；幽灵 0；对账 0 错位
  - **标题原样写，禁转义**（实测：`\[`/`\]` 与 `&#91;` 会被当字面量写进标题 → 变脏）；语雀按最后一个 `](slug)` 切分，嵌套/不平衡括号都能扛
  - 对比 batch 模式：请求数 ~减半（不再对每篇文档发 `appendNode`），收尾 ~80 分钟 → **秒级**；无需 cookie
  - 收尾自动：拼目录树 → PUT → 回读回填 uuid（含分片段）到账本 → 结构核对，输出 `[toc-md] 结构核对 PASS ✅`；核对失败会把缺失路径记入 fail
  - ⚠️ **收尾后根级 DOC 会排到 TITLE 目录之后**（doc 先建挂根、TITLE 后由目录树生成）→ 按需补一发 `PUT /toc {action:prependNode, action_mode:sibling, node_uuid:<根级DOC>, target_uuid:<第一个TITLE>}` 归位（2026-10-17 FreeBSD 手册实踩，refs 坑 29）
  - 编排器 `yuque_import_all.py` 已默认启用（`--no-toc-md` 可回退旧流程）

- 内容格式：`.md` 原样 / `.cs` → ` ```csharp ` 代码块 / 其余 → 纯文本代码块
- 超限自动处理：二进制（NUL/无效 UTF-8 占比高）→ 图片类（png/jpg/gif/webp/svg…）自动上传语雀 CDN 并 `![文件名](cdn_url)` 嵌入（需 cookie/ctoken，见 `--cookie-config`）；非图片 → 占位说明；文本超 512KB（`--max-body` 可调，**默认 512KB**，2026-10-14 老板拍板：1MB 语雀端加载也要等很久；上限别碰 4MB——语雀端直接打不开）→ 自动拆成多文档 `xxx (1/N)` `(2/N)` …，内容零丢失。**切分必须按语义边界，禁硬拆**（2026-10-14 老板：硬拆影响观感）：JSON 顶层数组→按条目边界（每段是完整记录组成的可解析 JSON），其余→按行边界（绝不切破行；单行自身超限才硬切）；每段正文头带范围注记 `分段 i/N · 第 a-b 个条目（共 M 个）· 首条「xx」· 源文件 X MB 超限，按 JSON 条目边界切分`；代码块按扩展名标注语言（json/ts/vue/py…）
- 中断后重跑同一命令即续传，跳过已完成节点

### 二、对账修复（scripts/yuque_toc_reconcile.py）

```bash
# 只对账（打印错位清单）
python3 scripts/yuque_toc_reconcile.py --root /path/to/dir --book <book_id> --progress ./progress.json

# 对账 + 移动修复
python3 scripts/yuque_toc_reconcile.py --root /path/to/dir --book <book_id> --progress ./progress.json --fix
```

- 期望路径 = progress 账本（与导入同源），实际路径 = 语雀 TOC 按 parent_uuid 链重建
- 两者不一致 → appendNode(child, target=期望父级 uuid, node_uuid=当前) 移回

### 三、验收（必做）

1. 语雀端 TOC 节点数 == 本地节点数
2. 全路径唯一性：`len(paths) == len(set(paths))`（无重复无缺失）
3. 抽查深层路径（如 `src/Core/Models/AbstractModel.cs`）实际可达
4. **有超限分片的库必须跑分片内容验收**（2026-10-17 加，见 `references` 坑 28）：
   `python3 scripts/yuque_verify_shards.py --root <clean_dir> --book <id> --progress <账本>`
   —— 路径映射对不对 **不代表正文没丢**；JSON 顶层数组切分的 bug 就是路径验收全 PASS 但第 2 片起正文全空。
5. **幽灵文档必须为 0（2026-10-21 老板拍板升为必做，见 `references` 坑 49）**：TOC 里没有、但库里真实存在的 doc 本体。
   `python3 scripts/yuque_check_ghosts.py --book <id> [--toc <toc.json>] [--delete]`（退出码 0 = 无幽灵；脚本会拉全量 `GET /repos/{id}/docs` 与 TOC 的 DOC doc_id 集合**求差**，**别只看 `meta.total` 数字**——对不上时得知道是哪一个；口径 = `docs total == TOC DOC 数`）
   - 两个常见来源：① `kill -9` / 重启那一刻 `POST /docs` 已成功但账本未落盘；② 创建响应超时/异常 → 脚本重试 → 服务端其实已建好（双写）。**toc-md 模式同样会中**。
   - 清理：`DELETE /repos/{id}/docs/{id}`（200）+ 回查 `GET …/docs/{id}` 应 404 + 复核 `meta.total == TOC DOC`；**删前先确认同名文件在 TOC 里已有一份**（防误删真身，同坑 10）。
6. **全库「占位文档」扫描 = 0 篇（2026-10-21 升为必做，见 `references` 坑 50）**：逐页拉 `GET /repos/{id}/docs`，**每篇 `word_count` 必须 >0**（或 body 不以 `<!-- 二进制文件`/`<!-- 源仓库中该文件为空` 开头）。**别只抽查几篇**——中招总是少数篇（PDF 抽章混入 NUL/控制符 → 整篇被当二进制；GBK 源码同族，坑 36），抽查必漏。修复用账本里的 slug 走 `PUT /repos/{id}/docs/{slug}` 更新**已有 doc**（不新建，否则出幽灵）。

---

## API 速查（详见 references/api-notes.md）

| 操作 | 方法/路径 | 关键参数 |
|------|----------|---------|
| 创建文档 | POST `/repos/{book}/docs` | title, format=markdown, body（≤4MB，超 512KB 自动分段，`--max-body` 可调） |
| 挂载/移动/删除节点 | PUT `/repos/{book}/toc` | action: appendNode/prependNode/editNode/removeNode; action_mode: sibling/child; type: DOC/TITLE/LINK |
| 建分组 | PUT toc | action=appendNode, action_mode=child, type=TITLE, title=分组名 |
| 知识库分组（书架 stack）移动 | PUT `/api/mine/book_stack/move`（Web API，cookie/ctoken）body `{"targetStackId": 数字, "targetBookIds": [book_id]}`；**旧 `PUT /api/books/{id}` + `{"stack_id": N}` 返回成功但不生效（2026-08-31 修，2026-10-12 实踩复现）** | stack_id 是语雀分组（书架）ID，非 TOC 分组；需 cookie/ctoken 认证（v2 token 不支持）；移动后必须回查 book_stacks 验证。**只对"已有分组映射"的库生效**：未分组库 move 恒返 `200 {}` 且不落位（2026-11-12 实锤，映射只在建库时建立 → 新库务必 `create-book --stack-id` 建库即带分组；已孤儿化的库任何 API 都补不上，只能界面手动拖） |
| 查全部分组 | `yuque_get_book_stacks`（yuque-mcp 工具） | 返回所有 stack：id/name/books；MCP 全组工具：create/rename/delete/sort/update_book_stack |
| 建文档节点 | PUT toc | action=appendNode, action_mode=child, type=DOC, doc_ids=[doc_id] |
| 移动 | PUT toc | action=appendNode, action_mode=child, target_uuid=新父, node_uuid=当前 |
| 拉全量 TOC | GET `/repos/{book}/toc` | 返回扁平数组，parent_uuid 链重建树 |

## 已知坑（全踩过）

- **老式 HTML 自闭合锚 `<a id=\"x\" />` 吞正文本体（坑 82，2026-11-02 #279 实捶）**：2009-2012 老站（twitter.github.io/effectivescala 等）用 `<p><a id=\"序言\" /></p>` 做锚点，html5lib 把它当**未闭合 `<a>`** → 后续全部正文（含后续所有 h2）被吸进该 a 元素 → 按 h2 拆篇全空 / 兄弟遍历全空。修法：解析前先 `re.sub(r'<a id=\"([^\"]*)\"\s*/>', r'<a id=\"\\1\"></a>', raw)`；症状排查先看 `h.parent.name` 是不是 a。
- **列表 li 整体 inline 拍平丢块级内容（坑 83，2026-11-02 #244 实捶）**：`<ol class=i>` 步骤列表 li 里嵌 `<p class=ss><img>` 截图页，转换器 `ul/ol` 分支若用 `inline(li)` 整体拍平（get_text），**li 内 p/img/blockquote 全丢**（dip3 installing 章 31 张安装截图一张不剩）。修法：li 必须 `render(li)` 递归产出后再重组为 `- ` 前缀 + 续行缩进；与坑 17/19 同族（inline 只配处理纯行内内容）。
- 同族：**md 文件带 BOM 时 `startswith('# ')` 判 H1 必失败**（#242/#286 实捶）→ 解析前 `raw[1:] if raw.startswith('\ufeff')`；**中文书稿第N章排序要用 sort -V/自然序**（`第10章` 字典序排 `第1章` 前）。
- **learnku.com 文档站三件套（坑 84，2026-11-03 #229-232 Laravel×4 实捶）**：① **首页无侧栏，书序 oracle 在任意详情页的 `.book-sidemenu` 侧栏**（Laravel 6 有 74 条但 `eloquent` slug 出现 2 次=数据库章快速入门+Eloquent ORM 章快速入门，同 slug 异文章不能按 slug 去重）→ 从详情页 book-sidemenu 抓完整目录（含中文标题，作文件名字段）再逐条抓正文；② 正文容器 `div.markdown-body.content-body`，**h1 后跟页内锚点目录 ul（全 `#` href）**——转换器要剥（learnku 渲染的是 `- 标题\n粘在一起` 的垃圾形态），判据 = 首个 ul 内所有 a href 都以 `#` 开头；③ 标题噪声：链接文字混「更新于 3年前」「已完成」状态标记 → 文件名用侧栏中文标题 + 正则剔；正文教学占位符 `<branch>`/`</head>`/`<digits>` 是字面 HTML 示例 → 围栏外裸尖括号**包行内代码保护**（语雀会按 HTML 吞掉），用「先hold已有反引号段→裸 `<tag>`/`</tag>` 包反引号→还原」三段式。
- **文档站翻译覆盖定量判定（坑 85，2026-11-03 #245-248/#247 实捶）**：同族多页中文文档站，**导前先抽样 8-10 页算正文 CJK 比例**：`<main role=main>`/`div.body`/`articleBody` 等正文容器内文本 CJK/总字数。判据：≥20% 均值=可导（django 24%/cpython 31%/tornado 90 页中文）；**<10%=翻译覆盖严重不足判跳过**（matplotlib 8%=gallery/API 基本英文、docspy3zh 425 页仅 22 页含中文）；numpy 18.5%+2600 页 API 参考手册=按 #226 PHP/#238 PG 口径跳过。同族补判：searchindex.js 的 `docnames` 数组 = 全量页清单（docnames 不含 `.html` 后缀，拼 URL 要补）；django 的 searchindex 是 dict 格式（alltitles）无 docnames → 退化用 index 页侧栏链接。
- **osgeo.cn 镜像家族四种布局（坑 86，2026-11-03 #255/#257/#248 实捶）**：osgeo.cn 是中文文档镜像（版本**比书单新**：Tornado 6.2.dev1/Django 6.0.dev/cpython 3.10.0a4，如实写库名描述；同簇 matplotlib/numpy 判跳过见坑 85）。四布局：① tornado=现代 RTD 主题 `div.wy-nav-content>section` + `itemprop=articleBody`，侧栏 `wy-menu`；② django=老式 `div#bd` 内 `section`（这个 id 要实测，不是常见套路），正文 `<p class=cn>` 中文段 + 偶有 `<p class=en>` 英文对照段（**转换器按 class 白名单只收 cn**）；③ cpython=老式 `div.body[role=main]`；④ numpy/matplotlib=Bootstrap `main.bd-content`。通用爬虫模板：`tmp/fpb-255-tornado/build.py`（RTD）与 `tmp/fpb-257-django/build.py`（#bd/section）可改 BASE 复用。
- **PDF 扫描版判定（坑 87，2026-11-03 #302/303 RE4B×2 实捶）**：大体积 PDF（>50MB）先验**文字层**：`pymupdf` 抽任意 5-8 页 `get_text()` 若全空 + 每页 `get_images()` 恰 1 张 → 纯扫描版。RE4B-CN vol1/vol2（116/109MB，501/475 页）即中：官方中文 PDF = 图片流，**零文字层无法抽文本**，GitHub 中文 md 源又不存在 → 判跳过（本机无 OCR 工具链，整本 OCR 不现实）。同族：老 PDF 还有「字体无 Unicode 映射」损坏型（#262 统计学与 R 读书笔记 1442 页抽取大面积央/夳/夵 奇异字）→ 同样判不可用。

- `prependNode` 创建时（传 doc_ids）不支持，必须先 appendNode 再 prependNode
- `removeNode`+`appendNode` 会产生新 uuid，旧 uuid 不可复用
- `editNode` 改 prev_uuid/sibling_uuid 不生效，排序只能用 prependNode
- **removeNode 删子树乐观回显陷阱（2026-10-12 实捶）**：`PUT /toc {action: removeNode}` 删带子节点的 TITLE 时，响应会**乐观回显残留节点（看似正常），实际执行却把整库 TOC 连带清掉**，甚至文档本体被删（抽查 /docs 404）。铁律：**任何删除/移动后，必须立刻重新 GET /toc + GET /docs/{id} 双重复查**，不能信删除响应；如整树重导，逐个 `DELETE /repos/{book}/docs/{id}`（200）比 removeNode 干净——删除后同样复查。教训来源：2026-10-12 gitref 误导移除时 gitref 8 篇被连带删除
- **网页抓取必须滤导航**：抓整站 HTML→md 时，页面左侧/顶部导航栏（品牌、菜单、章节列表）会混进正文，每篇重复。抓取器应只提取正文容器（如 gitref 的 `id="content_box"` 包裹区），导航区块整体丢弃。gitref 初版 nav 混入 8 篇、重抓修复（2026-10-12）
- 限流：429/5xx 指数退避重试（脚本已内置 4 次）
- **建议每个分组（书架 stack）不超过 200 个知识库**——接口每组只返回 200 个，这是滑动窗口、不是容量上限（2026-11-22 实测更正）：`GET /api/mine/book_stacks`（MCP 的 `yuque_get_book_stacks`）每个分组的 `books` 最多 200 条，网页端侧栏同样只显示 200 个——加 `limit`/`page`/`per_page`/`books_offset` 一律无效，响应里也没有 `total`/`has_more`，**没有分页**。但组里真实成员可以多于 200：实测账号「编程技术」真实 426 个库（全站 789 − 其他 6 组 363），接口恒回 200；往该组建库，新库落在第 200 位、把原第 200 位挤出窗口；从组里移走 1 个库，窗口立刻补进原第 201 个——**第 201 个库一直在组里，只是不返回、网页端也不显示**，库本身照常可用。**拿不到全量组内清单**：`GET /api/books?stack_id=<id>` 的筛选参数被忽略（照样返回全站 789 条、id 序列与不带参数完全一致），其 `stack_id` 字段还陈旧（789 个里 645 个为 null）；`/api/mine/books` 的 `stack_id` 同样被忽略，且 offset 到 400 就重复返回同一批。要精确清点只能用「排空法」：把窗口里的库搬进临时组，让隐藏的库补位，反复几轮直到回查 < 200。**大批量导入的实操结论**：单组控制在 200 个以内，否则导入的库在网页端分组里看不见、也不利于人工核对（不是塞不进去）——建库用 `create-book --stack-id` 一次到位，事后再 move 有坑（见下一条）；**别用 `books.length === 200` 判断「组里正好 200 个」**，它只说明「窗口满了、可能还有」；反过来 `books.length < 200` 才是组内数量精确可靠的信号。连带影响：`yuque_update_book_stack` / `yuque_sort_book_stack` 的回查也只在这 200 个里找，往窗口已满的分组里移库可能「实际成功却回报失败」，且**没有接口能复核**（`stack_id` 过滤无效），先在网页端确认或先把组拆到 200 以内，别急着重发。
- **知识库分组 ≠ TOC 分组**：TOC 分组是文档树目录；知识库分组（stack）是把整个知识库归类到个人空间书架（如「开源项目」）。v2 token 拿不到 stack 接口，必须 cookie/ctoken（yuque-mcp 已内置，用 `yuque_update_book_stack(book_id, stack_id)`；**注意 `PUT /api/books/{id}` + `{"stack_id": N}` 是假成功，2026-11-12 实锤它只改冗余列、界面不认**）。2026-10-12 踩坑：误把 stack 36149506（文章收集）当开源项目，靠 MCP `get_book_stacks` 才发现真分组是 57018723。**移动后必须用 get_book_stacks 验证分组名而非只看 stack_id 数值**
  - ⚠️ **stack id 会随老板整理分组漂移（2026-11-23 legado 第 9 版重导实测）**：旧文档里的「开源项目 57018723」现已变成「AI / 大模型」，照抄建库直接 `HTTP 400 找不到对应的知识库分组`；当天「开源项目/文档移植」= **57939054**。**建库前先 GET `https://www.yuque.com/api/mine/book_stacks`（Cookie 头）按分组名反查当前 id**，别信文档里的数字；详表见 `references/api-notes.md`「知识库分组（stack）：id 会漂移」。
- **二进制检测 hi-byte>0.9 启发式是雷（2026-10-12 实捶，v1.1.3 已删）**：中文 UTF-8 三字节全 >127，中文密集文本（.md/.cs 注释/.txt）比例轻易超 0.9 → 被误判二进制 → 正文丢成占位注释，HowToCook 46 篇/deepwrite 63 篇/Nulab 12 篇等 21 库 169 篇中招。判定文本只用「UTF-8 解码成功 + 无 NUL 字节」；真二进制由 NUL/解码失败捕获。已受损库用 `yuque_repair_placeholders.py`（TOC 路径映射回填）修复
- **docs 列表分页用 `offset` 不用 `page`（2026-11-01 实捶）**：`GET /repos/{book}/docs?limit=100&offset=N` 才是正确滚动（offset=0/100/200/… 全覆盖 440 docs）；`page` 参数被忽略（每页总返同一批 100 条）、limit>100 返 0、不传 offset 永远第一页。幽灵/占位扫描类脚本一律 offset 滚动 + meta.total 兜底
- **slug/文件名正则字符类别把字母 s 匹配进去（坑 20，2026-11-01 实捶）**：raw string 写 `r"[\\...\\s]"`（双反斜杠）时正则把 `\\s` 解析成「字面反斜杠 + 字母 s」→ 文件名所有 s 被替换成 `-`（#188 node inspector → node in-pector）；要空白字符类必须单反斜杠 `\s`
- **老站批量抓取遇站侧栏 404 断链页：脚本会中断整批（坑 21，2026-11-02 #193/#197 实捶）**：gitbooks.io / GitHub Pages 老站侧栏 `data-path` 常引不存在的页（原站改版/删页残留——`CSS-Fonts-Images.html`、`Deployment-strategies.html` 两站各 2 页）→ 复用脚本（如 `examples/wizardforcel-gitbook/build.py`）的 `fetch` 必须打 **404 跳过补丁**（抛自定 HTTPError404 → main 里 continue 并打日志），断链页不建节点、**编号空洞即断链位**（写进 00-说明便于溯源）。
- **rst 薄转换器两个通用雷（坑 22，2026-11-02 #192 实捶）**：① **段落收集循环必须遇 `.. ` 指令行 break 交还主循环**——否则 `.. code-block:: js` 被当正文吞进段落、指令后的代码全并成一行垃圾（authorization_todo_list 5 个 code-block 全中）；② **标题下划线字符白名单必须含 `*`**（`****` 上下划线是 rst 章标题标配，只认 `=-~^` 会把章标题当普通行并段，书序全乱）——`*`→H1（文件名校承载剥掉）、`=`→H2、`-`/`~`/`^`→H3。
- **转换器「图路径对齐」三件套（坑 23，2026-11-02 #199 实捶）**：① 图集中拷到导入根 `images/` 时，**子目录文档的引用一律写 `../images/`**（yuque_rewrite_images 按 md 所在目录解析，`images/` 相对子目录必然找不到）；② build 层收集图引用必须**同时吃 HTML `<img src>`**（教程站 HTML 图形态常见，只认 `![]()` 会漏——#199 性能优化篇 4 张 devtools 图全漏）；③ 通用 `.replace("../images/", "images/")` 会误伤 HTML `src`——HTML 单独正则处理且**保留 `../`**，别共用 markdown 的剥前缀替换；&#128247; HTML src 为根绝对（`/images/x`）时同样转 `../images/`。
- **官方文档站源（Gatsby/Jekyll）目录 oracle + 语言判定定发布面（坑 24，2026-11-02 #199 实捶）**：react 官方文档中文翻译工程（discountry/react）有 `content/docs/nav.yml`（分区 + id + 中文 title = 官方目录）→ 发布面 = **oracle × 语言判定**（正文首 300 字 CJK≥30；`getting-started` redirect stub 与 22 篇英文未译自然淘汰）；**oracle 未收录但实存且中文的孤儿按语义归位**（installation→安装、reference-*/legacy-context→API 参考，#199 共 12 篇）；页名映射 id→中文 title 见笔记；判据边缘件（49-256 汉字密度 3%-19%）必须逐个看正文首段定性（addons-shallow 256 汉字实为英文正文 → 判据用「首 300 字 CJK≥30」而非全文汉字数，正文开头英文的直接出局）。
- **单文件仓库的「下载素材」普通链接会在删图目录后成死链（坑 25，2026-11-02 #195 实捶）**：`[Logo](assets/y18.gif)` 这类非图片语法的素材下载链，硬规则 10 删目录后必死 → 改图语法 `![Logo](assets/y18.gif)` 并入 CDN 重写（素材能直接显示）；同理 `[grayarrow.gif](...)`；改完 00-说明 同步口径（例子里的占位 `<img src="/cat.jpg">`/`PATH_TO_IMAGE` 是教学假引用，rewrite 报缺失属预期）。
- **Sencha Docs JSONP 数据源 member 畸形嵌套（坑 19，2026-11-01 实捶）**：类文档 HTML 里 member div 会嵌在另一个 member 的 description 里（甚至表格单元格）→ 转换器 p 分支遇块级子元素必须 render_children 递归，不能 txt() 吞；同源数据示例里字面 `<script>` 标签不闭合会吞后续 body（先转义再解析）。详见变体段 + `examples/ext4api-docs/`
- 同名文件在不同路径（如 eng/orbs.json 与 zhs/orbs.json）：语雀自动处理，实测无冲突

## 开源项目导入（GitHub repo → 语雀，2026-10-12 老板固化）

触发模板：「把 `<repo>` 按开源项目流程到语雀」。规范：库名 `项目名（commit id）`、分组「开源项目/文档移植」（**2026-11-23 起 stack 57939054；旧的 57018723 已被老板改成「AI / 大模型」，id 会漂移 → 建库前按分组名反查，见 `references/api-notes.md`**）、描述 `来源：<url> @ <commit> ｜ <口径说明> ｜ 导入 <日期>`（硬规则 11，2026-10-18 老板拍板：描述必须标注来源）。

```bash
# 1. 克隆/更新 + 干净副本 + 节点数
python3 scripts/yuque_repo_import.py prep --url <git-url> --dir <tmp目录>
# 2. dry-run 核数 → 3. 建库（带 --stack-id，建库即入分组，一步到位）
python3 scripts/yuque_repo_import.py create-book --name "<项目名>（<commit>）" --slug <项目名>-<commit> --desc "<url> @ <commit>" --stack-id <先查 book_stacks 得到的开源项目分组 id，2026-11-23 实测为 57939054>
# 4. （仅在老库缺分组时）move-stack --book-id <id> --stack-id <sid>；对未分组库会立刻报错，别指望它
# 5. test 6 → 全量（后台+心跳 25/50/75/完成）→ 对账 → 验收六查
python3 scripts/yuque_tree_import.py --root <clean_dir> --book <book_id> --progress <账本> --test 6
```

> ⚠️ 2026-11-12 起：**建库必须带 `--stack-id`**。语雀的分组映射只在建库那一刻建立，库一旦落在"未分组"，事后任何 API 都补不上（move 恒返 `200 {}`），只能到界面手动拖。`create-book` 会读 cookie 走 Web API 建库并回查分组名，没读到 cookie 会明确警告。

完整 SOP + 坑清单：`references/github-repo-to-yuque.md`（必读，含 7 条踩过的坑）。

**源仓库是 Sphinx/reST 书稿时**（`conf.py`/`index.rst`/`Makefile`，可用 `yuque_rst_convert.py`）：正文常用 `.. literalinclude::` 内联示例源码 → **转换器必须先展开成 `.. code:: <lang>`（否则代码静默全丢）**，另开 `doctitle_xform=False` 保层级、块间补空行、剥 `.. contents::`；脚手架全剔、**`code/` 不入库**（源码已内联 + 里多含 `.o/.exe`）；`_static/` 是绝对路径要先改相对再传 CDN。见坑 55 + `examples/design-patterns/`（2026-10-22《图说设计模式》）。

**源仓库是 AsciiDoc 书稿时**（老 gitbook 书 + `book.txt`/`entries.txt`/`include::`，全树无 `.md`，2026-10-18 puppet-27-cookbook 实战）：走同一个开源项目口径，但要**自写 AsciiDoc→md 转换器**（规则表 + 8 条转换坑见 `examples/puppet-cookbook/README.md`）；老 gitbooks.io 渲染站还活着时，可拿它当**逐页正文 oracle**（校验转换器有没有丢字）。详见 references 坑 40。
**变体：GitHub Wiki 仓库（`<owner>/<repo>.wiki` 单独克隆，2026-11-01 mbostock/d3.wiki 中文手册实战）**：GitHub 官方 wiki 是可独立 SSH 克隆的仓库（`git@github.com:<owner>/<repo>.wiki.git`），md 与配图同层散落、**常多语言混杂**（本仓 63 md = 中 46 / 英 / 日 JP-* / 俄 / 繁 TW- / 印尼 ID-，中英日俄图共用）→ **发布面按语言过滤**（收 46 中文页，其他语言不收；6B 垃圾页「奈斯」照剔）；**面包屑首行即层级 oracle**（`> [Wiki](Home) ▸ [[API--中文手册]] ▸ [[核心函数]] ▸ **选择器**`）→ 导航壳页（正文=子页链接列表，如 核心函数/布局/几何…）**建成 TITLE 目录，专篇挂其下**，组序按总览页分区序（未翻译分区=死链则整区不建，本仓 d3.time 无中文页）；wiki 语法转换八条：① 面包屑首行剥 ② `[[文字|URL]]`→外链 `[文字](URL)`、`[[页面]]`→纯文本 ③ `[x](#锚点)`/`[x](相对页)`/`[x](英文未导入页)`→纯文本（语雀死链） ④ `<a name="x" href="#x">#</a> d3.<b>fn</b>(<i>arg</i>)` 签名行→**行内反引号且剥 `**`/`*` 斜体标记**（不剥会以字面量显示在反引号内） ⑤ `[[label](url)] 译于 …` 译者签名形态→`[label](url)` ⑥ 空 `<a href="http://..."></a>` 外链锚点行整行剥 ⑦ 正文标题整体降一级（文档标题由文件名承担） ⑧ **子目录 md 引用根级图必须加 `../` 前缀**（rewrite 按 md 所在目录解析，根图被子目录文档引用时相对路径会全 404——与坑 42 同族反向）。图四态：本地 png 直接引、`https://github.com/<owner>/<repo>/wiki/*.png` 形态**本地化后 CDN**（文件就在 wiki 根）、`bl.ocks.org` 302→gist 仍活保留外链、`f.cloud.github.com`（2012 旧图床已死）标注缺失。脚本模板：`examples/d3-wiki-zh/`（2026-11-01，46 中文页→47 节点、65 图 CDN）。

**变体：可直接编译的 Asciidoctor 书稿（`index.adoc` 主控 + `include::` 各节，2026-11-01 liubin/promises-book《JavaScript Promise迷你书（中文版）》实战）**：无 `book.txt`/`entries.txt`，每章 `readme.adoc` 用 `= Chapter.N - 标题` + `:imagesdir:` 拼 `include::`；转换要点（标题整体降一级、定义列表 `Term::` 需另起行、`[role]`/`ifeval::` 剥、行内 `image:` 与 `image::` 的正则区分）见 references 坑 99 + `examples/promise-book-adoc/`。
**变体：Sencha Docs 在线文档数据源（仓库是 gh-pages 静态 API 文档站，正文是 `output/<ClassName>.js` JSONP 数据文件，2026-11-01 extjs-doc-cn/ext4api 实战）**：每文件 = `Ext.data.JsonP.Ext_button_Button({...});` 包装的类文档 JSON，**正文全在 `html` 字段**（100KB~500KB：类描述 + cfg/property/method/event 全量成员，中文翻译在其中）；439 类按命名空间分目录（`Ext.app`/`Ext.data`/…，55 个 `Ext.*` 根级类集中 `00-Ext 核心`）。转换器 `examples/ext4api-docs/build.py`（JSONP 剥壳 → bs4+html5lib 渲染）：剥 `<pre class=hierarchy>` 继承树噪音、站内 `#!/api/...` 锚点转纯文本、view-source 链接剥、short 截断预览（`…` 结尾）让位 long 完整版、围栏外字面 HTML 标签（`<div>Contents</div>` 示例）转义防语雀吞、`html` 里字面 `<script>` 标签不闭合会吞后续 body 须先转义。**新坑（坑 19）：源数据畸形嵌套——member div 嵌在另一个 member 的 description 里（甚至嵌表格单元格）→ p 分支遇块级子元素必须 render_children 递归，不能 txt()/get_text 吞**（否则内层 member 糊成一团 + view-source 残留）；真实配图 `<img src="images/...">` 复制到 site 同路径、子目录 md 加 `../` 前缀 → rewrite CDN（9 图）。497 节点（57 目录/440 文档）toc-md PUT 3.0s、六查全绿（库 85213682 / slug ext4api-zh-d7288dd）。**坑 20：文件名/slug 正则字符类里的 `\\s`（raw string 双反斜杠）会被正则解析成「字面反斜杠 + 字母 s」→ 所有 s 被替换成 `-`**（node inspector → node in-pector）；要空白类必须单反斜杠 `\s`（#188 node-debug 文件名实捶）。
GitBook 3.x 源仓库的书（站点给链接但同名 source repo 在 GitHub，正文是 `chapter-N/chapter-N-M.md` 扁平编号、层级只在 SUMMARY.md 里）：可复用脚本 + README 见 `examples/datamining-guide/`（2026-10-18《面向程序员的数据挖掘指南》实战，含重建规则与 2 个新坑）。
**变体：老 GitBook 2.x 中文译本仓（站点渲染源在 GitHub，2026-10-27 gmd-tw 实战）**：源仓库 `Wcc723/google_design_translate`（Material Design 正體中文版，2015 停更）——**吃仓库 md、站点只当结构 oracle**（SUMMARY.md 即目录）；发布面 = SUMMARY 收录的 53 篇中文 md + README 作前言（00-），**剔 50 篇 `-en.md` 英文原版** + 脚手架（chapter/、book.json、cover.*）+ 旧命名孤儿；转换要点：`## <h2 id='x'>T</h2>` 剥属性留标题、**色票 `<section class="color-group">` → markdown 表格**（名稱/色階/色碼）、`<video>/<embed>` → `[🎬 影片](URL)` 标记行、站内 `.md` 链接/锚点 → 纯文本、**外链图按 URL basename 反查本地重写 CDN**；64 节点（10 目录/54 文档）、865 图、六查全绿（库 85028586 gmd-tw-b12d99c）。
**变体：GitBook 3.x 源仓库 + URL 指向 `/tree/master/<lang>/` 子目录（2026-10-27 cppwasm-book 实战）**：原链 `3dgen/cppwasm-book/tree/master/zh` → **正文确实只在 `zh/`**（同级还有 `en/`、`examples/` 和根脚手架）→ 导入根 = `zh/`，不是仓库根；**吃 SUMMARY.md 未注释条目作发布面**（7 章 × 章 readme + 33 节 = 40 篇，`book.json` 的 `structure.readme=preface.md` 决定首页是 preface 而非 README）；**章 `readme.md` → `NN-本章导读.md` 落进同名 TITLE**（章名取 SUMMARY 文本，不用 `chN-xxx` 目录名）；⚠️ **标题-only 空壳按字节判**（`len(body.strip())<10`）：本书 6 个 6B 壳，SUMMARY 里其实也都注释着（ch0/ch5-03/ch5-04/ch6-03/ch7-04-touch/ch8-*）——**注释状态与空壳互为佐证，两边一起看**；⚠️ **README.md 与 preface.md 高度重复时就别都导**（本书 README = 前言+进度清单+版权，preface 才是书首页 → 弃 README）；⚠️ **标题里的半角 `/` 与行内反引号必须洗**（`2.7 ccall/cwrap` → `2.7 ccall／cwrap`、``7.4 `Life`游戏`` → `7.4 Life游戏`），否则文件名/目录树切分雷；**图分章散在 `chN/images/`，拷进导入树时按「源目录 → 输出章目录」映射**（别拿源目录名建目录，否则 rewrite 全报本地缺失）；48 节点（7 目录/41 文档）、59 图、六查全绿（库 85034630 cppwasm-book-946acba）。脚本 `examples/cppwasm-book/build_lib.py`（SUMMARY 解析 + 空壳剔 + H1 剥 + 分章拷图）。
**变体：LaTeX 书稿仓库（正文吃 `latex_src/`，图反过来从成书 PDF 裁，2026-10-27 wuzhouhui/awk《AWK 程序设计语言》实战）**：仓库同时给中文 PDF + LaTeX 源 → **正文走 LaTeX→md 转换器**（`awkcode` 483 / `pattern` 44 / `tabular` 20 / `tabbing` 15 / `exercise` 84 / `summary` 7 全是显式环境，比 PDF 抽章零歧义）；⚠️ **图必须从 PDF 裁**（6 eps + 14 tikz 全无 caption 无编号）：`page.get_drawings()` 聚簇 + 吞并邻近文本行 → `get_pixmap(clip)` 300dpi；锚点用**图后正文首句**（纯中文 8–12 字），图在页首/页尾要跨页回退；裁完逐张 vision 复核。⚠️ 三个必踩：**`%` 注释必须在 `protect_verbatim` 之后剥**（否则 `printf("%s")` 整行被吃）、**`\verb` 结束符按分隔符配平**、**`tabular` 分隔符判断要压过转义分支且带花括号深度**。口径：一节一篇 `N.M 标题.md` + 章首 `00-本章导读.md` + 根级 `00-前言.md`/`索引.md`；`\marginpar{N}`（原书页码）全删；无 `\hline` 的表造空表头；`\ref` 两遍扫（表/习题按章重置，章号还原中文数字）。65 节点、18 图、六查全绿（库 85035154 awk-787d83c）。脚本 `examples/awk-latex-book/`（`latex2md.py` + `build_lib.py` + `crop_pdf_fig.py`，坑见 refs 坑 69）。
**老 GitBook「独立域名」型书仓**（`legacy.gitbook.com/...` 死链 / `*.gitbooks.io` 302 到已被抢注的空壳域名，如 learnes.net）：同样改吃源仓库 md；SUMMARY 常与磁盘**大小写不符 + 断链**，且**图可能是绝对外链**（raw.githubusercontent）需按 basename 反查本地文件重写成 CDN —— 复用脚本 + README 见 `examples/elasticsearch-guide/`（2026-10-18《Elasticsearch 权威指南（中文版）》实战，坑 36/37）。
**站点域名直接死掉 + SUMMARY 多层嵌套 + 旧版整编孤儿**（如 `kibana.logstash.es` DNS 不解析，仓库 `homepage` 指认源仓库）：复用脚本 + README 见 `examples/elkstack-guide/`（2026-10-18《ELKstack 中文指南》实战，坑 38；含空链接/断链节点落 TITLE、点分编号多层命名、v3 旧版孤儿归档、外链图「能救的救」口径）。

**站点域名死掉且仓库不自证（`homepage` 不写域名）+ 残缺译本**（如 `udn.yyuap.com` DNS 不解析，靠 `gh search repos "<书名> 翻译"` 反查）：复用脚本 + README 见 `examples/mastering-es-guide/`（2026-10-18《Mastering Elasticsearch 中文版》实战，坑 39）。⚠️ **老译本仓库常烂尾**——动手前先扫空壳（`wc -c` 各章）：SUMMARY 收录的空壳章照建节点，未收录且 0 字节的孤儿**跳过**，并**主动向老板报残缺度**。
**MkDocs/VuePress 教程站的源仓库（站点是渲染产物，仓库里躺着 md 源）**：只吃 `docs/`（剔 `css/` `mathjax/` `yeti/` 主题脚手架）；⚠️ **相对路径按渲染后站点 URL 的深度写**（`../img/…` 会多一层、嵌套目录甚至 `../../../img/…`）→ 用带路径归一化的重写脚本；**mp4/zip/rar 不再上传附件**（2026-10-21 口径：附件只给 PDF）→ 正文保留原相对路径/上游外链、注明「未上传」，不重写；默认分支可能不是 main（如 `new-theme`）—— 复用脚本 + README 见 `examples/learnopengl-mkdocs/`（2026-10-18《LearnOpenGL CN》实战，82 节点 / 369 个资源，坑 42）。
**章节目录名无语义（`tutNN/`）+ 逐章自带 `tutNN/res/` 同名图**：可读标题只在 `SUMMARY.md` 里 → 按 SUMMARY 重建树（`NN-标题` 剥「第N课：」）；⚠️ **先在原布局跑 CDN 重写、再重建树**（同名图跨章串台）；标题只信 SUMMARY（磁盘 heading 有笔误）—— 复用脚本 + README 见 `examples/opengl-tutorials/`（2026-10-18《OpenGL 教程》实战，21 节点，坑 43）。
**资源索引型仓库（仓库不装正文，装的是「别的 App 的资源清单」，如 `aoaostar/legado` 的「阅读」APP 书源站）**：走**解析单轨**（⚠️ **2026-10-21 口径变更**：附件只给 PDF，原「原件附件轨」**停用**——历史 3 版 `fd0ec7f9`/`0dde287`/`8b13d08` 都是双轨，脚本 `upload` 模式不再执行，源码留档）——把每个 `sources/*.json` 逐条转表（书源/TTS 列名称+网址、净化规则列正则）挂 `08-解析/sources/`，索引里的「原件」列改为**上游直链**（`legado.aoaostar.com/sources/<file>`，仓库 README 本来就有），不再建 `01-原版附件.md`；顶上加 6 篇分类索引（名称/条数/来源网站/上游更新时间/直链/一键导入）；站点/CI 产物（`CNAME`/`cache.lock`/`.github/`）不入库 —— 复用脚本 `examples/legado-sources/`（2026-10-18 legado fd0ec7f9 首版，32 节点，坑 44）。
**单篇长文型仓库（仓库里只有一篇文章，不是多章书）**：按 `## N.` 拆篇 + README 做 `00-译者说明.md`，英文原文不收，文件名剥「N.」与标题内链接/sup；拆篇会让原文内部锚点（脚注 `#f1`）跨文档失效，原样保留 —— 口径见 references 坑 41（2026-10-18《傻瓜函数编程》实战，15 节点）。
**变体：课程书稿仓库（扁平 `Unit-N/Lesson-M.md`，无任何脚手架，2026-10-27 limingth/NCCL《新概念C语言》实战）**：仓库只有 `README.md`（全书大纲）+ 若干 `Unit-N/` 目录，每目录 `Lesson-M.md` 平铺 + 一个 `README.md` 当单元导读 → **发布面 = Unit 目录树 + `00-Unit-N 导读.md` + NN-课名.md**（序号必须零填充，`Lesson-1.md`/`Lesson-10.md` 字典序会乱）；标题取**文件 H1** 而非根 README 列表（两者常不一致，如 Lesson-31 H1「ll 和 date」vs README「ll (ls -l)」）；⚠️ 三个必踩：**CRLF 要转 LF**（13 篇中招，代码块断行）、**标题半角 `*` 洗成 `＊`**（「9*9 乘法表」）、**单元 README 的站内 `Lesson-N.md` 相对链接转纯文本**（语雀死链 + toc-md 按 `](...)` 切标题会被污染）；⚠️ **`../images/` 引用天然可解析**（images/ 拷到导入根即可，不用像 cppwasm 那样按章重映射）；⚠️ **残缺度三处写明**（库描述 + 导读 + 账本）：本书 96 课规划实存 49 课（Unit3 缺 50–72、Unit4 全空，作者 README 自述未写完），Unit-4 不建空壳目录；⚠️ **同编号异内容要归位**（`Unit-3/parser-tree.md` 自标 Lesson 37 与 Unit-2 Lesson 37 撞号 → 改 `90-附加-…（原编号 Lesson 37）` 收 Unit-3 尾）。62 节点（4 目录/58 文档）、14 图、六查全绿（库 85035630 nccl-2fae5f0）。脚本 `examples/nccl/build_lib.py`。
**变体：单文件链接导航仓库（仓库本体只有 1 个 `README.md`，内容是分类外链精选清单，2026-10-27 FX-Max/Point-of-Android 实战）**：不是书稿、不是多章书，`README.md` 本身就是全部正文（若干 `##` 分类 + 每类若干外部博文链接条目，正文全在源站）→ 口径：**按 `##` 拆篇**（同坑 41），`00-说明.md`（来源 + 原 README 头/尾 setext 块原文）+ `NN-<分类名>.md`；**全外链无本地图**（不跑 rewrite，链接原样留）；正文里与文档名重复的分类标题行要剥一条。见 references 坑 68。

**未完成译本（纯 GitBook 源，仓库里一堆「标题-only 空壳」章）**：先扫官方站侧栏 `li.chapter[data-path]`（= **实际发布的书页清单**）+ `wc -c` 全量量空壳 → 导入根 = **发布层 ∪ 有正文的孤儿**，标题-only 空壳全剔、`SUMMARY.md`（=目录本身）剔；扁平 GitBook 源无层级，直接平铺 —— 口径 + 实测见 references 坑 58（2026-10-23 waylau/Gradle-2-User-Guide，26 节点，库 84898523）。

## PDF 书导入（只有 PDF 的官方站，2026-10-18 固化）

触发模板：「把这本 PDF 书/这个站（只有 PDF）导入语雀」。SOP：`references/pdf-book-to-yuque.md`；实战首例 + 脚本：`examples/ostep-pdf/`（fetch_ostep.py + extract_ostep.py + README 含排版识别表与 8 条坑）。

要点：PyMuPDF `get_text("dict")` 按字号/字体/缩进重建结构；断词用 `words_alpha.txt` 词表判断「删连字符拼接 vs 保留复合词」；矢量图文字会混入正文，图本身按老板口径可跳过；只有 PDF 的官方站走网站口径（库名带日期、分组「文章收集」）。

**变体：LaTeX 中文教材（多本一套，2026-10-22 蒲公英书系列 nndl.ai）** —— 站上只有落地页、正文是 release 里的 LaTeX PDF；同一站多本书 → **分开建库**（老板拍板）。标题用**书签文本锚定**（节号/标题同 y 拆两行要合并、附录节号带字母）；右侧**边注栏**用 `margin_x` 分流成 `> 📝` 引用块；**代码行攒成围栏代码块**（否则代码注释 `#` 会当 H1 炸大纲）；**根级 TITLE 会按 Unicode 字典序错序**（一<三<二<附）需 `fix_order.py` 归位。复用脚本 + 完整坑清单：`examples/nndl-pdf-series/`，SOP 细节见 `references/pdf-book-to-yuque.md` §六。

**老书仓库（作者在 Windows 上边写边贴本地图路径）→ 图引用四类脏**（反斜杠 16 / 盘符绝对路径 3 / URL 编码中文名 5 / 文件名带空格 5）：前三类用 `fix_refs.py` 就地修（含按 basename 全树反查），带空格的 5 张用 `upload_space_imgs.py` 旁路单独传（主脚本的 `split(None,1)` 会截断带空格路径）→ 复用脚本 + README 见 `examples/deeplearning-500-questions/`（2026-10-22《深度学习500问》实战，81 节点 / 551 图，坑 51）。⚠️ 修完必剩一批**上游真缺失**（改图名没更文），修不了、别找。

**变体：InfoQ 中文站迷你书（只有 PDF，且下载要登录，2026-10-22《硝烟中的Scrum和XP》首例，库 84860629）** —— 老域名 `infoq.com/cn/minibooks/*` 被 AWS WAF 挡（405）→ 用 `infoq.cn`；公开 API **必须 POST + JSON body**（`/public/v1/article/getDetail {"uuid":<slug>}`）；下载接口 `article/book_sign` 要登录（`-2000 未登录`）→ ⭐ **绕法：迷你书列表页有公开免登录合集 `static001.geekbang.org/resource/ebook/100books/book100.zip`（541MB），用 HTTP Range 读中央目录只抽目标条目 + zlib(-15)**。书签漏前言 → 按页码区间列文档映射。复用脚本 + 坑清单：`examples/infoq-minibook-pdf/`（`build.py` + README），SOP 细则见 `references/pdf-book-to-yuque.md` §七。

**变体：仓库 = 书 PDF + 课件 + 代码（双轨，2026-10-21 两本 LLM 书固化）** —— 源是 GitHub 仓库时走**开源项目口径**（库名带 commit、分组「开源项目」），内容拆成 `01-正文/`（PDF 按**书签**抽逐章文档）+ `02-代码/` + `03-课件/`（PDF 走附件 / PPTX 不上传）+ `04-原件（全书 PDF）/`（PDF 附件），脚手架不入库。⚠️ 抽章必须**剥 C0 控制符**（`\x00` 等会整篇被判二进制→占位，坑 50），验收要**全库**扫 `word_count>0`（六查第 6 条）。复用脚本 + 完整坑清单：`examples/llmbooks-dual-track/`（`build_lib.py`，含附件文档「预建+账本注入」手法）。

**变体：代码仓库整库镜像（源码 + 设计文档 + 验证报告全进库，2026-11-23 swjybky/deepwrite 实战）** —— 不是书、没有发布面，按硬规则 9 判容量：本例 prep 5390 节点（438 目录/4952 文件）**超单库 5000**，多出来的主要是 `test/` 下 654 张验证截图（113.8MB）。可选口径二选一：① **图走 CDN 引用、不单独建节点**（删图+清空目录 → 4670 节点、单库一次串行导入 62 分钟）；② 主库保留 + 最大一块拆库（坑 47，两库并行）。选①的前提是**先确认每个图引用都能被改写**——`test/*.md` 的截图是**普通 markdown 链接**（`[前](dir/x.png)`）而非 `![]()`，官方 `yuque_rewrite_images.py` 会全漏（坑 100），要自写三写法传图器（`![..](p)` / `[..](p.png)` / `<img src>`）。代码文件入语雀后 body 被 ```lang 围栏整体包裹 → **逐篇回读必须剥围栏再比**，否则约 1/8 篇被误报「小差异」（坑 101）；`word_count=0` 只允许二进制占位文档。验收同上六查 + 抽样 CDN 图 HEAD 200。

## 办公文档导入（docx / pptx / xlsx / csv，2026-10-31 新增）

触发模板：「把这个 docx/pptx/excel 目录导入语雀」。前置转换器 `scripts/yuque_office_convert.py`（办公格式 → Markdown，再走常规 `yuque_tree_import.py`）：

```bash
python3 scripts/yuque_office_convert.py --src <原始目录> --out <clean_dir>
python3 scripts/yuque_office_convert.py --src in --out out --include .docx,.pptx   # 只挑格式
python3 scripts/yuque_office_convert.py --src in --out out --dry                   # 只列清单不写盘
```

- 支持的输入：`.docx` / `.pptx` / `.xlsx` / `.csv`；**`.doc` / `.ppt` / `.xls` 记 unsupported**（旧二进制格式，先另存为新版再来，不静默跳过）
- 纪律与硬规则对齐：默认**不覆盖**（`--overwrite` 才写）、**输入输出目录必须分离**（同目录或嵌套直接退 2）、**转换产物为空记 failed 不写占位**（硬规则 8 在转换层的延伸）
- 内嵌图片落到 `clean_dir/_office_assets/<相对路径>/`，正文写相对引用 → 导入前跑 `yuque_rewrite_images.py` 传 CDN，**再把 `_office_assets` 从导入根删掉**（硬规则 10）；正文首行自动写 `> 源文件：\`xxx.docx\` ｜ 由 yuque_office_convert 转换 ｜ 日期`（`--no-provenance` 可关）
- 产出形态：docx 样式→标题级别（`Heading1` → `#`）；pptx 每页 `## Slide N`（标题 `###`、表格转 Markdown、备注转 `> 备注：`）；xlsx 每个工作表一个 `## 表名` + 表格（空表自动跳过）；csv 单表
- 依赖：`pip install --user mammoth openpyxl python-pptx`（mammoth 自带 cobble/lxml）。⚠️ **不要装 markitdown 全量**——它硬依赖 `magika` → `onnxruntime`（~24MB 轮子），只为文件类型嗅探；本机还有坏的 onnxruntime 残留（pip 报 `Ignoring invalid distribution ~nnxruntime`）
- 已知损失：docx 经 mammoth 会把 ASCII 标点转义成 `\.`（语雀渲染正常，源文有噪声）；公式/批注/浮动版式不保真；图片只落盘不传 CDN（交给 rewrite_images）
- 回归单测：`cd scripts && python3 test_office_convert.py`（4 项，不联网）

## 网站抓取导入（网页 → 语雀，2026-10-13 固化，2026-10-14 补命名规范）

触发模板：「把 `<网址>` 抓取到语雀」。规范：库名 `网站名（日期）`（日期=导入日，如 2026-10-14）、**slug 同样带日期** `网站名-YYYYMMDD`（如 atguigu-python-20261014，2026-10-14 老板定；已建库不追改）、分组「文章收集」（stack 36149506）、描述带源站 URL。通用爬虫模板 `scripts/yuque_website_crawl.py`（复制后改 SITE 配置区）+ 完整 SOP `references/website-crawl-to-yuque.md`（正文窗口定位方法论 + 图片 CDN 方案 + 产物级验证清单 + 实战案例表）。**老式 PHP 表格站（标题用 span、正文 div+table 混排）完整可复用示例：`examples/vbird-server/`**（fetch_all.py 抓页 + crawl_vbird.py 迷你 DOM 转换 + README 复用流程）。
**同站另一篇（基础学习篇）的适配版：`examples/vbird-basic/`**（crawl_basic.py；只改 4 处：BASE、章号正则加「零」、窗口加「档头部分」fallback、附录/索引伪章号 27/28/29——见坑 27/28）。
**w3cschool 手册站（`www.w3cschool.cn/<manual>`，2026-11-01 #178 实捶）**：**www 站有 ypre cookie 挑战**（响应 442B `<script>`：`abcd(a,b)=5*|3a-2b|` 算 `ypre_token2` + 固定 `ypre_authtoken` + location.href 重定向；但带解出的 cookie 重试子页返 404「认证失败」——cookie 每请求随机/一次性，算法解算无效；纯无 cookie 慢速重试放行率 ~1/3）→ ✅ **改抓移动版 `m.w3cschool.cn`（同一 URL 路径）免挑战**，iPhone UA 直接 200。目录容器移动版 `.content-block`（链接是**绝对 URL** 需正则抽 `/manual/[^"]+` + dedup「开始阅读」按钮与首条同 URL），正文容器 `div.content-intro`（新旧模板差异：旧 `div.view-body.think-editor-content` 已换）。图多为外链：cloud.githubusercontent/atts.w3cschool 活保留、camo.githubusercontent **代理已死**（路径尾是 **hex 编码**原始 URL 非 base64，`bytes.fromhex(tail).decode()` 解出后 MSDN/Ubuntu 源多数也 503/404 → 标注缺失）。脚本 `examples/w3cschool-m/`（#178 库 85213131，63 节点）。

**dumi（umi）静态书站 + MathJax SVG 公式（`window.g_useSSR=true` / `div.__dumi-default-layout-content` / `umi.js`，2026-10-21 hrl.boyuai.com 实捶）**：正文全在 HTML，不用跑 JS；但**公式是 MathJax SVG 且无 TeX 源（无 alttext/无 MathML）→ 只能抽 `<svg>` 传 CDN 当图**（`upload_image` 吃 svg）；⚠️ **MathJax 伸缩符号会生成嵌套 `<svg>` → 抽 svg 必须贪婪匹配**（非贪婪会在内层 `</svg>` 截断）；`ex` 尺寸要换 `px`；正文窗口起点不能算在类名属性内部（会漏 `…">` 到首行）。转换器 + 复现命令：`examples/hrl-boyuai/`（坑 41）。
**Bootstrap 官方文档繁中译本（`bootstrapN.hexschool.com`，2026-10-31 #121 实捶）**：**无公开 md 源仓库**（hexschool/bootstrap_zh 只有 docs/4.2，hexschool/bootstrap5 的 gh-pages 只有渲染后 HTML）→ 只能抓 HTML。正文容器 `div.bd-content`；`div.bd-example`（实时预览）整体丢弃，示例源码在紧随其后的 `div.highlight > pre > code[class=language-*]`，**`get_text("")` 才能无损还原**（用 `get_text(" ")` 会把 Chroma 的每个 span 之间插空格 → `< button type = "button"`）；`div.bd-callout` → 引用块、`div.list-group` 的 `<a><img>` 列表要逐条转 `- `（否则糊成一行）；侧栏 `nav#bd-docs-nav` 给分组/篇名/顺序。⚠️ toc-md 根级按 Unicode 排 → 用 `examples/bootstrap5-zh/reorder.py`（prependNode 提首个 + 逐项 appendNode 链式归位）。脚本 + README：`examples/bootstrap5-zh/`（109 节点 / 3 图 / 六查全绿）。

**「纯净书仓」（GitHub Pages 书站，仓库 `manuscript/` 就是站点 md 源，2026-10-22《游戏策划实务即用的 AI·Claude Code 活用法》简体中文版实战）**：根目录 `index.html` 是**全书拼一起的渲染产物，别当正文吃**，只吃 `manuscript/`；⚠️ 这类书的正文自带**内联 `<svg>`（本书 67 处手绘矢量图），语雀 markdown 导入原样保留** → **不需要**像 d2l/hrl 那样抽公式图传 CDN（反向经验）；无 `SUMMARY.md` 时 **README「完整目录」当部分名 oracle、每篇首个 H1 当标题**；目录名用 `NN-第N部分 · 中文名`、文档名 `N.M 标题.md`（**两位序号前缀让字典序天然正确，免 fix_order**）；⚠️ **标题含半角 `/` 必须换全角 `／`**（文件系统限制）；首个 H1 与文档标题重复则剥掉。见坑 52 + `examples/game-design-ai-practice/`（`build_lib.py`）。
**CSDN 博客系列（索引页 + 作品目录，微博/专栏类，`blog.csdn.net/<user>/article/details/<id>`，2026-10-22）**：正文 = `div#content_views`（广告/推荐在容器外）；标题 `h1.title-article`；代码 `<pre><code class=language-x>`；⚠️ **CSDN 反爬 = HTTP 521**（连续快速请求回 521 + 2KB 空壳）→ 退避重试且**以「响应无 `content_views`」为失败判据**；⚠️ **CSDN 的 `<table>` 常是版式盒子不是数据表**（含嵌套 table 或每行 ≤1 格 → 渲成 `> ` 引用块）；索引页无 h 标签（只有 `<p>/<strong>`），口径取**拓成全量系列**（导学目录 + 129 篇 = 163 节点，六查全绿）；坑 54 + `examples/csdn-lovelion-design-patterns/`。

**liaoxuefeng gitsite 静态站（`liaoxuefeng.com/books/<book>/`，2026-11-01 #142 实捶）**：**页面 HTML 里没有正文**（`div#gsi-chapter-content` 是空容器），JS `gs_load_chapter()` fetch **同目录 `content.html`** 填充 → 正文 = `<章节URL目录>/content.html`（HTML 片段：`div#gsi-chapter-title>h1` + `div#gsi-chapter-content` 内 p/pre.hljs/img）。目录树在**任意页面**的 `div#gsi-index`（`gsc-index-item` div，marker=编号 `2.3.2.` + title + href，DOM 嵌套=层级，DFS 序即书序）；书首页 `index.html` 是 meta-refresh 壳（别当目录）。⚠️ 四个坑：① 代码 `<pre class="hljs"><code class="language-java"><span class="hljs-*">` 高亮 span 逐 token 取文本（itertext，无空格注入）；② 章导读页常是**图片-only**（body 只有 `![..]`+空列表项）→ 清洗空列表项行让 body 以 `![` 开头（否则 word_count=0 触发内容校验静置 600s），纯空文档补 `<!-- 占位 -->`；③ 图片 URL 按 **tree 节点 href 的真实目录**拼（site 中文目录名 ≠ 站上英文 slug，用 build 输出的 manifest 配对），路径含中文要 `quote()`；④ kaTeX 公式极少且简单 → `itertext()` 文本近似。构建器 + 下载器：`tmp/fpb142/{build.py,dl_imgs_v3.py}`（2026-11-01，315 页 358 节点六查全绿）。

**RefactoringGuru 中文站的设计模式全节（`refactoringguru.cn/design-patterns`，《深入设计模式》在线版，2026-10-22）**：HTML 结构规整（`div.section.*`/`figure.code>pre[lang]`/卡片 `a.pattern-card*`）→ bs4 递归渲染器一把；⚠️ **`<body>` 也带 `no-feature` 类**，拿祖先类名做过滤会一票否决全站（11 页被滤成 1 字节）→ 祖先检查必须排除 `body`/`html`；中文标点藏在 `span.chpuleN`、空格在 `span.chpuriN`，另有软连字符 `&shy;`；结构图有桌面/移动两张（取非 indexed）；图标即语义（优缺点 `fa-check`/`fa-times`、适用场景 `fa-bug`/`fa-bolt`、星级 `fa-star(-o)`）；图只放行 `content/` + `diagrams/`。261 页（含 22 模式 ×10 语言 = 220 篇代码示例）= 275 节点，六查全绿；坑 53 + `examples/refactoringguru-design-patterns/`。

**图灵社区开放书（`www.ituring.com.cn/book/<id>`，**Vue SPA + 隐藏 JSON API**，2026-10-22《开源软件架构》实战）**：⚠️ **页面 HTML 里没有正文**（只是 `<div id=app>` + `app.js` 外壳），真 API 在 **`api.ituring.com.cn`**——图书详情 `GET /api/book/{id}`（**book 小写**）拿 `ebook.chapters[]`，章节正文 `GET /api/Book/mini/{章节id}`（**Book 大写**）拿 `{subject, htmlOfBody}`（图灵自营书走 `/api/Book/Tupub/{id}`）；猜错路径会拿到 **200 的 SPA 外壳**（不是 404）→ 判失败看响应体有无 JSON 字段；`htmlOfBody` 是脏 HTML（`<p>` 不闭合互相嵌套）→ 含块级子元素的 `<p>` 要下钻 render；图三类历史外链（`aosabook.org/images/`→`/static/`、`raw.github.com` 图床已删→官方 static、`/download/xxx` 补 host）；`.small` 无扩展名图先改 `.png` 再传 CDN。坑 55 + `examples/ituring-aosa/`（`build.py`）。

**wizardforcel / 老 gitbooks.io 静态站（GitBook 2.x，`https://<name>.gitbooks.io/<book>/content/`，2026-10-22《让开发自动化系列专栏》实战）**：无源仓库时抓 HTML；侧栏 `ul.summary li.chapter[data-path]` 就是页面清单（**顺序=侧栏序，自动解析**）；正文容器 `section.normal`；⚠️ **gitbooks.io 间歇 401** → `fetch()` 退避重试（6 次）；正文首 H1==标题则剥；文件名 `NN-副标题.md` 序号前缀免归位；图 `img/` 相对路径边转边传 CDN。坑 56 + **可复用转换器** `examples/wizardforcel-gitbook/build.py`（换 `--base` + `--book-name` 即可导同族站，如 ibm-j-cq，2026-10-23 已实锤复用）。

**docs.huihoo.com 老站单页长文（GB2312 编码，无 h1-h6/无分页/无图，2026-10-23《GNU make 指南》实战）**：⚠️ **编码 `decode("gb2312")`**；章节是**纯文本编号标题**（`0) 介绍` / `1.2 何时分解你的项目` / `3 总结`）→ 正则识别 + 按章拆篇；⚠️ 标题可无空格（`1.1为什么使用它们?` 用 `\s*`）；⚠️ **正文引用会误中标题**（「参考下面的 2.4 节）」排除 `节）。` 结尾）；⚠️ **代码块是文本标记** `=== makefile 开始/结束 ===` 非 `<pre>`（区间识别 + **连续行攒单个围栏**，逐行围栏会碎）；⚠️ **正文伪标签** `<target> : <dependency>` 是 makefile 语法文本 → 剥标签前先保护（否则变 `: ...`）；⚠️ 站点 **522 间歇（Cloudflare）** → curl 存本地快照再解析；页眉作者/版权 → 根级 `00-译者说明.md`。坑 57 + `examples/huihoo-gmake/`（`build.py` + 本地快照）。
**Sphinx / readthedocs 站小书（2026-10-27 awk 中文指南实战）**：`_sources/<page>.rst.txt` 直接 200 返回 RST 源 → **优先吃 RST，别抓 HTML**（`genindex`/`search` 等 Sphinx 脚手架不导）。⚠️ `scripts/yuque_rst_convert.py` 的 docutils 中间层会**吃掉行内字面量**（`<tt>` 无属性 → 正则 `<(code|tt|cite|kbd)>[^>]*>` 多要一个 `>` 不匹配 → 反引号错位丢字，本书 133 处），且 `` | `` 行块（终端会话/摘要清单）被压成一行、段落尾「：::」残留冒号 → 这类纯 RST 小书改自写薄转换器：`examples/awk-youngsterxyf-site/build_lib.py`（标题/段落/`::` 字面块/`|` 行块/简单表/toctree 构造全集；行块用行尾双空格硬换行；无表头简单表造空表头，同 awk LaTeX 口径）。⚠️ 残缺译本口径：照导但库描述 + 前言 + 末章导读都要写明「缺哪些章、完整译本在哪」。

**UDN 开源文档 wiki（`doc.yonyoucloud.com/doc/wiki/<ns>/<book>/`，静态多页站，2026-10-23《Gradle 使用指南》实战）**：侧栏页面清单 = 每页 `div.left_title > a[href]`（**顺序 = 书序**，index 是「关于」）；正文容器 = `div.markdown-body`（紧跟着 `div.previous-and-next` 上/下篇导航，在容器外 → 天然切掉）；页面**扁平无层级** → `NN-中文标题.md` 序号前缀免归位；⚠️ **表格表头用 `<td>` 不是 `<th>`**（`<thead><tr><td>`，首行当表头）；代码 `<pre><code>` 无语言类；正文首 H1==侧栏标题则剥。37 节点（0 目录/37 文档，00-关于 + 36 章）、9 图传 CDN、六查全绿 + 37 篇逐篇回读 0 差；库 84898768，slug `gradle-guide-20261023`。坑 59 + `examples/udn-gradle/build.py`。

**整站下线且原站域名已死 / archive.org 被墙（HTTP 000）/ 快照只存 Wayback 链接（`local.joelonsoftware.com` wiki 页，《Joel on Software》中译本，2026-10-23）**：走 **Common Crawl 取原页**（`index.commoncrawl.org` 按 URL 查 → `data.commoncrawl.org` Range 拉 `.warc.gz` → gunzip 剥两层头得原页 HTML，取 2017 年那批 `CC-MAIN-2017-26`）；⚠️ 本例是 **MediaWiki Monobook 皮肤**，正文容器是 **`div#bodyContent`**（`div#mw-content-text` 只在 Vector 皮肤存在，别混）；按 `<h2>` 拆篇、丢 `#toc` 目录 table；⚠️ 正文字面 `<a>` 要转义；⚠️ CC **不收录图片**（5 张插图只能丢）；⭐ **archive.org 被墙时 CC 是同一批人马的可靠平替**（与坑 36 同族）。见坑 60 + `examples/joel-wiki/`。

**现代 GitBook v2 站（`*.gitbook.io` 新平台，Next.js/RSC）根本不用抓 HTML**（`einverne.gitbook.io/selenium-doc`《Selenium 中文文档》，2026-10-23）：站**自带官方 Markdown 导出**——`<site>/llms.txt` 全量索引（顺序 = 侧栏序）+ 页面 URL 加 `.md`（根页 `master.md`）；`<site>/~gitbook/site-index` 给带面包屑的层级 JSON。⚠️ 每页 md 首块是 GitBook 样板 callout（`> For the complete documentation index, see llms.txt…`）要整块剥；首个 H1==标题则剥；**「页 + 子页并存」的分组页当 TITLE 目录用、正文丢弃**；目录名加数字前缀还原站点序（ASCII 的 `wiki` 会排在中文前）；外链图可**拿文件名去 GitHub 代码搜索反查镜像仓**补回（本例 6/6 从 `vdt/selenium` 找齐）。见坑 61 + `examples/gitbook-v2-md/`。

**整站下线且域名已被停放（body 是 `[域名] is for sale` 的 1~2KB 页）**：CC 拿正文后**先搜 GitHub 同源镜像仓库**（`gh search repos <域名>`）——站长常把翻译/生成源推上去，`index.md`（标题 oracle）+ `images/`（配图）都能白拿，图就不用认栽（2026-10-20 sketchcn.com《Sketch 中文用户手册》实战，44/44 图救回；坑 37 + `examples/sketchcn/`）。

**整站下线（域名单跳厂商新站 + 反爬 403，archive.org 又被墙）**：走 **Common Crawl 兜底**——`index.commoncrawl.org` 用 **prefix 查询**拿 WARC 坐标（filename/offset/length）→ `data.commoncrawl.org` Range 拉 `.warc.gz` → gunzip 剥两层头得原页 HTML（老论坛看 **2018-2019** 快照，2013-2014 常空）。Jive/DECN 类社区正文在 `<!-- [DocumentBodyStart:…] -->`+`div.jive-rendered-content`，项目符 `ü/Ø/•/–` 是**字面字符**；附件图多半 CC 未收录（只能靠第三方转载镜像救）。复用脚本 + README 见 `examples/emc-community-cc/`（2026-10-18《SAN 管理入门系列》实战，8 篇，坑 36）。

```bash
python3 scripts/yuque_repo_import.py create-book --name "<网站名>（<日期>）" --slug <网站名>-<YYYYMMDD> --desc "<源站 URL> | 导入 <日期>"
python3 scripts/yuque_repo_import.py move-stack --book-id <book_id> --stack-id 36149506
```

核心铁律：**先剥 script/style 再切窗；窗口终点用标签形式标记（禁裸字符串 find）；链接重写正则 group(1)=文字 group(2)=URL；验证只看产物不看日志**。

## TOC 目录整理（平铺 → 分组，2026-10-13 固化）

网站抓取默认平铺，老板要求按章节建目录。`scripts/yuque_toc_organize.py --book <id> --plan <plan.json>`：建根级 TITLE 分组（sibling 模式防坏节点）→ node_uuid 形式移文档 → GET /toc 复查。plan.json 见脚本 docstring。坑：响应里根节点 parent_uuid 是 null 不是 ""；removeNode 只认 sibling（传 child 报 invalid action）；复用分组也要进 created_groups 列表（复查 zip 对齐）。

## 小说导入（txt / epub，2026-10-14 并入）

触发模板：「把这本小说导入语雀」「这本书导入语雀」（本地 txt/epub 文件）。完整 SOP：`references/novel-txt-epub-to-yuque.md`（必读）。

```bash
# 建新库 + 导入 + 修 TOC（epub 书名/作者/简介从元数据自动带出）
python3 scripts/yuque_novel_import.py --file /path/to/novel.epub --create
python3 scripts/yuque_novel_import.py --txt /path/to/novel.txt --title "书名" --author "作者" --description "简介"
# 已有库续导（进度按 book_id 隔离，自动断点续传）
python3 scripts/yuque_novel_import.py --txt novel.txt --book-id <book_id>
# 只预览章节（导入前必做，确认切分正确）
python3 scripts/yuque_novel_import.py --txt novel.txt --dry-run
```

- 链路（2026-11-07 起**双通道自动选**）：**直连 v2 HTTP（只要 token，不装 MCP 也能跑）** 或 mcporter + yuque-mcp（装了优先用）；`--transport http|mcp` / `YUQUE_TRANSPORT` 强制；接口定义统一在 `scripts/yuque_backend.py`
- 导入前先 `--dry-run` 看章节预览，再正式导；导入后自动校验内容（乱码/HTML 残留）并修 TOC
- 大文件分批：`--start 1 --end 200` 续导；中途断网重跑同命令即续传
- 回归单测：`cd scripts && python3 test_novel_toc_fix_retry.py`（7 项，不联网）

## 使用方式

一句触发：「把 X 目录整棵导入语雀知识库 Y」「按目录结构建库」「把 X 仓库按开源项目流程到语雀」「把 X 小说导入语雀」。执行：dry → test → 全量（后台+进度心跳）→ 对账 → 验收汇报。开源项目类走 `references/github-repo-to-yuque.md` SOP，小说类走 `references/novel-txt-epub-to-yuque.md` SOP。
**变体：waylau GitBook 3.x 老译本仓库（空壳扫描先行，2026-11-01 实捶）**：waylau 系列老译本（activiti-5.x-user-guide / apache-mina-2.x-user-guide / RestDemo 等）常**把未翻译的章节以 0 字节 md 提交**（activiti 11~19 章 48 个空文件、mina ch6 Transports 正文空壳，GitHub API tree 的 `size=0` 可直接验）→ **导入前先用 API 树扫一遍 zero-size 文件**（`git/trees/HEAD?recursive=1` 里 blob size==0），空壳不建节点、残缺度写 00-说明+库描述；否则 tree_import 会照导成「源仓库中该文件为空」占位文档（本批 activiti 首版即中，删库重导 85183646→85183664）。另两坑：① 老仓可能混入 **GBK 编码 md**（mina ch13 以 0xb5 开头，gb2312 解出「未完待续」短桩，转 UTF-8 保留）；② 图引用**保持源仓库的相对路径形态**（`../images/` 别「统一」成 `images/`——yuque_rewrite_images.py 按 md 所在目录解析相对路径，子目录文档用 `../images/` 才找得到根 images/）。SUMMARY 定序构建套路见 `examples/mina-2-user-guide/`（2026-11-01 实锤复用）。

**变体：zDoc `.man` 源仓库（Nutz 自研纯文本格式，2026-11-01 #150 实捶）**：仓库 `doc/manual/` 是 `.man` 文件（`#title:` 元数据 + `----` 分隔 + 缩进层级 + `{{{<lang>` 代码 + `||a||b||` 表格 + `{*b}`/`{#F00;x}` 样式 + `<img>`），`index.xml` = 官方目录（发布面）——**转换器 + 8 条坑见 `examples/nutz-zdoc-manual/`**（wendal/nutz @1c41959，库 85209000，109 节点/52 图 CDN）。关键：缩进层级 = tab 数 + 空格数//4（`\t 文本` 混排按字符数算会误判）；代码块 depth 按 `{{{` 行实际缩进；`{cid}` 等 JSON 占位符无样式字母要**原样保留花括号**；img 正则输出会被链接正则二次处理（链接正则加 `(?<!!)`）；语法教学文档里的图全是示例（路径本地不存在 → 行内代码保留原文）。
