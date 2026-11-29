# GitHub 开源项目 → 语雀导入 SOP（2026-10-12 老板固化）

> 触发模板：「把 `<repo>` 按开源项目流程到语雀」——repo 可给 https 或 `git@` SSH 链接。
> 实战记录：HowToCook / kairisei-ma-ch / STS2 全家桶 / legado / deepwrite×3 / owllook / Git-Cheat-Sheet 等 20+ 项目。
> ⚠️ 2026-10-14 老板拍板：**GitHub Actions 版批量导入已砍掉**（CI 易失败 + 难排错：360min job 上限硬掉、进程被杀后零中间日志、慢链路无法干预）。批量导入一律按本 SOP 在本地跑，账本跑完手动 commit。

## 一、规范（老板定，不要改）

| 项 | 值 |
|---|---|
| 知识库名 | `项目名（commit id）`，commit 取 8 位短哈希，如 `deepwrite（85577e7）` |
| slug | **老板 2026-10-13 定策略**：开源项目 = `项目名-commit`（天然防撞，同 repo 不同 commit 不同 slug）；网站/自定义 = `网站名-YYYYMMDD`（同日同站会撞 → create-book 已内置撞名兜底：422 时自动追加 `-2/-3` 序号重试）；slug 为 v2 API 必填字段（不传 422 missing_field，官方不会自动生成） |
| 描述 | **必须标注来源（2026-10-18 老板拍板，硬规则 11）**：`来源：<repo url> @ <commit> ｜ <口径说明> ｜ 导入 <日期>`。单源也要带「来源：」前缀；站点+仓库双源（如资源索引站）两个都写；双轨库注明。禁止空描述/只有库名 |
| 知识库分组 | **开源项目**（stack id `57018723`） |
| 归属 | 私人空间下（`/users/<用户名>/repos`） |
| 可见性 | private（public=0） |
| 节点上限 | **5000（语雀硬上限，2026-10-14 老板拍板）**：`prep` 节点数 >5000 必须分库——按顶层目录拆成多个库（命名 `项目名-<顶层目录>（commit）`，slug `项目名-<目录>-commit`），不硬塞单库；**层级 >1 时按路径拼接命名**（`项目名-<上级>-<子目录>（commit）`，slug 同形，如 `rea-src-domain-76e319b8`），描述写全相对路径；`-r2` 重建后缀暂不统一（2026-11-29 老板拍板）；导入脚本 `prep` 已内置 >5000 警告 |
| 中间产物 | 镜像 / 干净副本 / 账本 / 日志一律放 `workspace/tmp/`（沙箱重启会清 `/tmp`） |

## 二、流程（七步）

前置：`source ~/.openclaw/secrets/credentials.env`（`TOKEN_L91`）；也可用 `YUQUE_TOKEN`（推荐）/ `--token-env`；新机器先跑 `python3 scripts/yuque_doctor.py`；`cd code/yuque-import-skill`。

1. **prep（克隆/更新 + 干净副本 + 节点数）**
   ```bash
   python3 scripts/yuque_repo_import.py prep --url <git-url> --dir /home/admin/.openclaw/workspace/tmp
   # 输出: repo / branch / commit(8位) / nodes(dir+file) / clean_dir
   ```
   - 已有镜像会自动 fetch 增量更新；HEAD 没变且该 commit 已导过 → 直接复用旧库，不用重导
2. **dry-run 核数**（用上一步的 clean_dir 和 commit 起名账本）
   ```bash
   python3 scripts/yuque_tree_import.py --root <clean_dir> --book <book_id> \
     --progress /home/admin/.openclaw/workspace/tmp/<repo>-<commit>-progress.json --dry
   ```
3. **建库 + 移分组**
   ```bash
   python3 scripts/yuque_repo_import.py create-book --name "<项目名>（<commit>）" \
     --slug <项目名>-<commit> --desc "<repo url> @ <commit>"
   # 拿到 book_id 后：
   python3 scripts/yuque_repo_import.py move-stack --book-id <book_id> --stack-id 57018723
   ```
   - move-stack 内置 30s 等待 + 每轮重发移动(幂等) + 验证, 总窗口 ~4.3min（新建库立刻移动会失败，2026-10-12 实踩；10-13 三例复现：传播 30s~4min 不定，仅重试验证不够 → v1.2.2 改为重发+验证循环）+ 移动后自动验证分组
4. **test 6 试水** → 全量导入（**后台跑**，禁 nohup——exec-guard 会拦；用 exec `background=true`）
   ```bash
   # ✅ 推荐：toc-md 模式（官方 v2 一次性目录，2026-10-16 起默认）
   python3 scripts/yuque_tree_import.py --root <clean_dir> --book <book_id> \
     --progress /home/admin/.openclaw/workspace/tmp/<repo>-<commit>-progress.json --toc-md
   # 回退（旧流程，逐节点挂载 / batchMove）：去掉 --toc-md；batch 模式加 --batch-mode
   ```
   - toc-md 原理：`POST /repos/{book}/docs` 建文档后**自动挂 TOC 根**，收尾拼一棵 Markdown 目录树 → 一次 `PUT /api/v2/repos/{book_id} {toc: "..."}`（官方 OAS 20260722）。同树实测：与 batch 模式 TOC **集合+顺序完全一致**，134 节点 PUT 仅 1.1s，收尾从 ~80 分钟降到秒级，且**不需要 cookie**
   - 旧全量命令（无 `--toc-md`，逐节点挂真实父）：测试时高频创建会触发 TOC 写路径积压（坑 67），现已不推荐
   - **并行导入（2026-10-21 老板拍板可行，见坑 48）**：一次拆成多个库（硬规则 9）或同一批导多个仓库时，**可以并行跑**——toc-md 全程只走 v2（100 QPS），低 QPS 的 Web API 只用在上传附件（且已提前做完）。实测两库并行合速 **~2.4 节点/秒**（单库 ~1.2），比串行省 ~25 分钟。
     - ⚠️ **前置条件：请求数 ≤ 5000/小时**（账号级，同账号所有 Token 共享）。估算：**一次导入的请求数 ≈ 文件数**（目录不耗请求、分片各算 1），多库/多仓同时跑要把总数加起来看（本次 A 3345 + B 1537 ≈ 4900，已卡边）；超了就串行或跨小时错峰。
     - 中止串行链改并行时：**先把链里「第二个库」的命令掐掉**（`kill -9` 包装 shell + python），否则前库跑完会再起一遍后库、两个进程写同一账本。前库靠账本断点续传，重启后自动 skip 已记账节点。
5. **心跳汇报**：25% / 50% / 75% / 完成，各报一次（读 progress 账本算百分比）
6. **对账**：`python3 scripts/yuque_toc_reconcile.py --root <clean_dir> --book <book_id> --progress <账本> [--fix]`
7. **验收六查**（缺一不可）：
   - TOC 节点数 == 本地节点数 —— **⚠️ 只对无分片库成立**；超限分片后节点数必然 > 本地文件数（标题 `x.json (1/14)`），改用 `scripts/yuque_import_verify.py` 做「本地文件树 ↔ TOC 全映射 + 分片号连续 + 全路径唯一」验收（2026-10-15 legado 固化）
   - 有分片时跑 `scripts/yuque_verify_shards.py`（分片**内容**逐字符比对，路径 PASS 不代表正文没丢）
   - 对账「错位 DOC: 0」
   - **幽灵文档 = 0**：`python3 scripts/yuque_check_ghosts.py --book <id>`（2026-10-21 升为必做，见坑 49）——不能只看 `meta.total` 数字，要对 doc_id 集合求差；toc-md 模式也会中（断点残留 / 重试双写）
   - 深层路径抽查（如 `apps/.../components/xxx.vue`、`package.json`）实际可达
   - **全库「占位文档」扫描 = 0 篇**（2026-10-21 升为必做，见坑 50）：逐页拉 `GET /repos/{id}/docs`，**每篇 `word_count` 必须 >0**（或 body 不以 `<!-- 二进制文件`/`<!-- 源仓库中该文件为空` 开头）；**别只抽查 3 篇**——同一次导入往往是少数几篇中招（本次 RUC 3/15 篇、fudan 2/12 篇），抽查必漏。
   - **逐篇回读比对：映射必须走 progress 账本的 rel 路径 → doc_id，禁止按 basename 取文档（2026-10-24 实捶）**：跨语言/多目录仓库大量同名文件（`root/haml.md` vs `de/haml.md`、`nl/typescript.md` vs `es/typescript.md`），按 basename 映射会取到**别语言版本** → 一堆假 DIFF / 假缺失。正解：`progress.json` 里 `rel_path → doc_id` 是唯一可靠映射，逐条拉取比对。

收尾：汇报库链接 + 节点数 + 对账结果；更新 `memory/YYYY-MM-DD.md`。

## 三、坑清单（全踩过，逐条防）

1. **新建库立刻 move-stack 会失败**（重试 3 次仍失败）→ 等 ~10s 或带 `--wait` 重调
2. **appendNode 不带 target_uuid 建根级 TITLE → 坏节点**：往它下面挂子节点静默落根（HTTP 200 无报错）。
   修复：删坏节点 → `appendNode action_mode=sibling + target_uuid=<前一个根节点>` 重建
3. **沙箱重启**：进程死、`/tmp` 清空 → 账本/日志必须 `workspace/tmp/`；重启后重跑同命令即断点续传
4. **nohup 后台被 exec-guard 禁** → 用 exec `background=true`；杀进程用 `pkill -9 -f yuque_tree_import`（kill 不杀 python 孤儿）
5. **removeNode 删子树乐观回显陷阱**：响应看着正常实则整库 TOC 连带被清 → 删除/移动后必须 `GET /toc` + `GET /docs/{id}` 双重复查
6. **对账脚本别用 `.lstrip('./')` 判断路径**（会把 `.agents` 的点剥掉虚报 41 个）→ 用 `startswith('./')`（脚本已修，若再遇先查这）
7. **移动后验证分组**：`get_book_stacks` 看分组名，别只看 stack_id 数值（曾误移「文章收集」36149506）
8. **移动端点是 `PUT /api/mine/book_stack/move`**（body `{targetStackId, targetBookIds}`）——旧 `PUT /api/books/{id}` + `{stack_id}` 返回成功但不生效，2026-10-12 实踩（库落进「其他」分组）；wrapper 已内置回查验证兜底

## 四、reST/Sphinx 工程特殊处理（2026-10-13 固化，Got GitHub 实战）

触发：源仓库是 Sphinx/DocBook 类（`.rst` 文件 + `conf.py/Makefile/_build` 构建垃圾）。

1. **探结构**：`find . -maxdepth 2 -type d`——正文在章节目录（如 `01-explore-github/`），`_build/_static/_templates/_theme/contrib/graphics` 全是构建产物
2. **剔垃圾**：`yuque_rst_convert.py --src <clean_dir> --out <book_dir>`（默认跳过 `_build,_static,_templates,_theme,contrib,graphics,images`）
   - rst→md 用 docutils 0.23 中间层（pandoc 沙箱装不上：tuna 403 / PyPI 超时）
   - `.md`（如 README.md）原样复制；root 级 `index.rst`（书总目录）/`preface.inc` 转出后按需改名（如 `00-目录.md`/`00-前言.md`）
3. **导入**：章节目录天然成 TITLE 组（树导入自带层级），一般无需再整理目录；根文档留根
4. 转换器已踩坑（脚本 docstring 内）：docutils html5 脚注引用是 `role=doc-noteref` 且必须先于链接正则剥离；`</\1>` 不能配非捕获组

## 五、坑清单补充

9. **中断克隆的 NFS 卡死句柄（2026-10-13 实捶）**：SIGTERM 半截克隆会在 tmp 留 `.nfsXXXXXX` 锁文件，`rm -rf` 报 Device or resource busy、git fetch 也失败——把整个目录 `mv` 走（锁文件跟着走），再重新克隆到干净路径。避免半截克隆残留的方法：克隆前先 `pkill -9 -f <repo名>` 确认无残留进程
10. **同名文件按标题操作是雷（2026-10-13 实捶）**：多目录同名（如各章节都有 `index.md`）时，任何按【标题】匹配的更新/对账都会互相覆盖（GotGitHub 5 个章节 index 被覆盖事故）。铁律：**定位一律用「父目录+标题」**（TOC 节点 parent_uuid → 父 TITLE 标题 + 自身标题）；更新后必须 GET 回读逐字节比对。**2026-10-15 rea 复踩**：库里同时有根级 `package.json`（真实文件）和 `website/.../notes-electron/package.json`（错位节点），只看标题把根级那个当重复删了 → 丢一篇正文（后靠账本回滚重建）。删任何节点前先拿账本 uuid 对上，**标题相同 ≠ 同一条目**
11. **prep 只 fetch 不快进 → 导旧内容（2026-10-15 owllook 事故，已修）**：老版 `prep` 更新已有镜像时只跑 `git fetch origin`，工作树仍停在旧 commit，随后 tar 出来的是**旧工作树**——但打印的 commit 是新短哈希，于是「库名/描述写新 commit、内容全是旧的」，静默错版。当场表现：新 commit 只动 3 个文件，节点数却和旧 commit 一样（224→224），新文件 `build-check.yml`/`.vscode/tasks.json`/`public/fonts/fa-solid-400.woff2` 在干净副本里查不到。修法：fetch 后比对 `HEAD` vs `origin/<branch>`（脏工作树也算），不一致就 `checkout -f <branch>` + `reset --hard origin/<branch>` + `clean -fdx`，打印「工作树已硬同步 → <commit>」。**防呆**：prep 报的节点数没变 = 第一嫌疑，先核 `git log -1` 和 `git status -sb`（`behind N` 就是没同步）。
12. **产物验证必须跑 tail 抽查（2026-10-13 老板抓包）**：网站抓取后 grep 导航特征词只防「出现在正文任意处」，底部面包屑导航（上一页/下一页/»）在尾部照样漏——验证清单加：`for f in site/*.md; do tail -2 $f; done` 全量扫尾，或 grep 特征词覆盖 `上一页|下一页|»|导航目录词`。GotGitHub 40 篇尾部导航全中，就是没跑 tail 漏的
13. **分片标题含 `/`，验收别拼字符串（2026-10-15 legado 实战）**：超 512KB 分片后标题是 `2a1f129b.json (1/14)`——**这个 `/` 是真雷**：`os.path.dirname("sources/2a1f129b.json (1/14)")` 得到 `sources/2a1f129b.json (1`，一键把 6 个分片文件全判成「缺失」（实际 95 个分片节点都在）。验收一律按 TITLE 列表（uuid 父链）比，别拼字符串；节点数口径换成分片感知版 → `scripts/yuque_import_verify.py`。
14. **杀掉/重启导入后必跑 reconcile --fix（2026-10-15 rea 实战）**：TOC 写路径积压期，节点会「HTTP 200 但落在根级」（本次 9 个：`licenses/Apache-2.0.txt`、`third_party/binwalk`、`src/ida/IdaWorkspace.ts` 等）。① 高频失败时先静置 ~10 分钟排空语雀写队列，再用 `--pend-sleep 300 --pend-retries 5` 重启（断点续传不丢已导节点）；② **重启后无条件跑一次 `yuque_toc_reconcile.py --fix`**——脚本自己不会发现「已记账但挂错层级」；③ 个别 TITLE 修不动时手搓 `PUT /toc {action:appendNode, action_mode:child, target_uuid=<父>, node_uuid=<它>}` 再复查；④ 误删了节点不要慌：备份账本 → 删掉该路径的 key → 重跑同一条导入命令，按原路径重建（本次根级 package.json 就是这么补回来的）。

15. **目录标题一律原样写，禁转义（2026-10-16 实测）**：`PUT /repos/{id}` 的 markdown `toc` 里，`[weird[1] (x).md](slug)` 原样写是对的；加反斜杠 `\[` 或 HTML 实体 `&#91;` 会被**当字面量写进标题**（标题变脏）。语雀按**最后一个 `](slug)`** 切分——实测 7/7 恶心标题全对：`x]` / `a]b` / `a](b` / `p[q](r` / `尾]` / `(paren]` / `】中文】` / `a\b`
16. **官方 v2 的 removeNode 语义（2026-10-16 核 OAS 20260722）**：`action_mode=sibling` 删当前节点，`action_mode=child` **删当前节点及子节点**；官方明写「删除节点不会删除关联文档」（→ 幽灵 doc 必须另走 `DELETE /repos/{id}/docs/{id}`）。旧「removeNode 乐观回显清库」事故更像 **action_mode 用错/缺省**（挂在根上就得清库），不再是单纯的响应假成功问题
17. **限流（官方文档）**：每小时最多 5000 次、每秒最多 100 次，**同账号所有 Token 共享**；响应头带 `X-RateLimit-Limit/Remaining`。**batchMove 单次节点数服务端硬上限 = 500**（超过报 HTTP 400 `limit_exceeded: 单次最多只允许操作 500 个节点`，2026-10-16 rea 实战实测）；200 节点以内验证正常（无 100 上限）。逐节点干活很吃配额——toc-md 模式每文件只需 1 次请求，天然省配额。
    - ⚠️ **两个「5000」别混（2026-10-21 老板拍板）**：这里的 5000/小时是**账号级请求数（速率）**；硬规则 9 的 5000 是**单库节点数（容量）**。独立、同时生效。toc-md 下**估算请求数 ≈ 文件数**（目录不耗、分片各 1）——多库/多仓并行前先把总请求数加起来看会不会破 5000/小时（rea d0067ba 两库 3345+1537≈4900，已卡边，见坑 48）
18. **batch 模式遇「同名目录」会串 uuid → 整树错位（2026-10-16 rea 重导版实战）**：仓库里有多处同名目录（如 `bridge/cutter` 与 `src/cutter`；`scripts/fixtures/firmware`、`scripts/verify/firmware`、`tests/fixtures/firmware`）时，batch 模式（节点统一挂根 + batchMove 归位）记录目录 uuid 会按标题匹配到「另一个同名的根级节点」，导致 progress 里**两条 rel 指向同一个 uuid**；随后 batchMove 按这些 uuid 归位 → 大批节点父链错乱（本次实测 2938 条错位、2179 文件路径对不上、TOC 全路径唯一 = False；用 verify 脚本一跑即现）。**对策：含同名目录/文件的仓库不要用 batch 模式，直接上 `--toc-md`（按本地树 DFS 拼 markdown 一次 PUT 设整棵目录，天然按层级区分同名，无 uuid 归属歧义）**
19. **救援：batch 留下的错位树，用 toc-md 原地重建（免重导正文，2026-10-16 rea 实战）**：文档本体（doc_id/正文）是好的，只是父链乱。做法：① 拉全量 docs（`GET /repos/{id}/docs` 分页）建 `doc_id → slug` 映射；② 回填进 progress 各 segment 的 `slug`（batch 模式的 progress 不存 slug，否则 `build_toc_md` 直接 KeyError 'slug'）；③ 原样跑 `yuque_tree_import.py --toc-md`（全 skip → 只拼树 + 一次 PUT + 回读回填 uuid + 结构核对）。本次 4425 节点 PUT 22s，结构核对 PASS、对账 0 错位、verify PASS、幽灵 0，TOC 4446 节点（DOC 4080 + TITLE 366）全路径唯一 True。**toc-md 的 PUT 以本地树为准重排整棵目录，同名 TITLE/旧节点被复用重挂，无需手工清理**
20. **batch 归位失败不会真正降级（2026-10-16 核实）**：`flush_group` 在 batchMove 异常分支只记 fail 并打「→ 降级单节点」，**实际并未逐节点降级**；失败节点不会自动兜底，重跑也不自愈。所以 batch 模式一旦批量失败就是硬伤 → 改用 toc-md 或手搓重建
21. **`--test N` + `--toc-md` 混合流程的 slug 坑（2026-10-16 elinux 实战，脚本已修）**：先用 `--test N`（非 toc-md，appendNode 路径记账只有 uuid/doc_id、**无 slug**）探路，再全量 `--toc-md`，收尾 `build_toc_md` 会 `KeyError: 'slug'`（挂在测试阶段那几篇上）。修法：`build_toc_md` 缺 slug 时按 `doc_id` 回查 `GET /repos/{book}/docs/{doc_id}` 补上（已内置自动生效）。
    **顺带纠一个认知**：脚本 docstring 写「POST /docs 后自动挂 TOC 根」，但 **1949 次连续建文档后 TOC 里只有最初 6 个节点**（自动挂根在高频下没生效/积压）——**不影响结果**：toc-md 的整树 PUT 以本地树为准重排，最终 TOC 2936 节点全对（DOC 1950 + TITLE 986）。所以 toc-md 模式下不必纠结「文档是否已进 TOC」。
22. **老 gitbooks.io 链接已死（2026-10-16 elinux 实战）**：`<name>.gitbooks.io/<book>/content/<lang>/` 这类旧版 URL 集体 404（旧版托管下线）；现站（`<name>-1.gitbook.io/<book>/`）可能只剩 1 页（`curl /~gitbook/site-index` 一看便知：`pages` 就 1 条）。→ **别硬爬，改从源仓库导**（GitHub 搜书名/站名找 repo）。另：`git clone` HTTPS 走代理也 502 → 用 SSH（`git@github.com:...`）秒下。
23. **书型仓库：只导内容树，工程脚手架不进库（2026-10-17 yeasy/docker_practice 实战）**：书仓库常在根目录混着 `scripts/ tools/ tests/ .github/ .docker/ .devcontainer/ examples/ package(-lock).json check_*.py docker-compose.yml _config.yml Makefile` 等脚手架 —— 全导会把 `package-lock.json`（94KB）、CI 工作流、单元测试全塞进知识库。口径：**导入根 = 章节目录（如 `01_..21_`、`appendix`）+ `README.md`/`SUMMARY.md`/`CHANGELOG.md`/`CONTRIBUTING.md`**，脚手架全剔（在报告里列清楚，老板要再补）。图片：先 `scripts/yuque_rewrite_images.py`（扫 md **与 HTML `<img src>`** 的相对引用→传 CDN→重写；**未被引用的图不传**），随后把 `_images/` 目录 + `.graffle` 源块 + 所有图片文件从导入根**删干净**（否则每张图变成占位文档）。本次 279 节点（42 目录 / 237 文件）→ toc-md 目录树 279 行 / 10KB、PUT **1.6s**、四查全绿。
    **反向情形**：若仓库就是**纯 GitBook 源**（只有章节目录 + `README/SUMMARY/book.json` + `images/`，无脚手架，如 `widuu/chinese_docker`）→ **直接全导**（除 `.git/.gitignore`），`book.json` 保留（书元数据）；图片仍走 rewrite_md_images + 删 `images/` 目录（2026-10-17，66 节点，PUT 0.8s）。
24. **语雀附件上传接口有账号级限流：突发批量传图 ~500 张即 429（2026-10-17 freebsd-ask 实战）**：845 张图连传（~2 张/秒）到第 500 张后，`POST /api/upload/attach` 恒返 `429 {"status":429,"message":"操作过于频繁，请稍后再试"}`，**无 Retry-After 头**；同时段 v2 API（`GET /repos/{id}`）完全正常 → 是附件上传端单独的账号级风控（User/Book 两种 attachable 都限）。窗口 **~40 分钟后自愈**（07:12 封 → 08:10 恢复）。做法：① `upload_image` 内置 **429/5xx 退避重试**（5/10/20/40/60s，最多 6 次），并透出失败码+响应头（err_sink）；② 批量传图脚本加 **节流 5s/张**（~12 张/分钟）；③ 断点续传靠 `img_map.json` 缓存，重跑只补未传的；④ **429 三分法**（2026-10-27 fpb52 #56/#57 并行限流事故定型，`classify_429`）：`Retry-After<=30s`=高频秒级→等 ra+1s 重试；`X-RateLimit-Remaining=0`/`Retry-After>30s`=v2 小时配额（rolling 1h，reset 可读）→保存断点退出（退出码 3），窗口开重跑续传；**无头 429**=附件端风控→短退避 3 次仍失败则保存断点退出（码 3），~40min 自愈后再跑。🈲 禁止无限重试死循环（拖死会话、占资源、抢写 img_map 竞态）。本次 845 张：500 张 → 等 40 分钟 → 345 张（5s 节流）≈ 1 小时。
25. **VuePress 类文档站的图是 HTML `<img src>`，只认 markdown 的图片重写脚本会整站漏图（2026-10-17 bilibili-API-collect 实战）**：`assets/img/*.svg` 这类 UI 示意图在这类仓库里几乎全写成 `<img src="../../assets/img/like.svg" ...>`（也有 `width/height` 等属性），旧 `rewrite_md_images.py` 的 `!\[[^\]]*\]\(([^)]+)\)` 一条都匹配不上 → 图全裂。**已固化 `scripts/yuque_rewrite_images.py`**：同时吃 markdown `![]()` 与 HTML `<img src>`（先跑 HTML_RE 再跑 MD_RE），外链原样跳过，`img_map.json` 断点续传，`--throttle` 控速防 429，`--dry` 只统计。本次 77 张本地图（89 处引用）→ 全传 CDN，0 失败（远低于 500 阈值）。**验收补一条**：`md 里 CDN 引用处数 == img_map 的 URL 在 md 中出现次数`（本次 89 处 / 77 唯一 URL），再抽 5 张实拉 200 看 content-type。
26. **`--toc-md` 模式不能配 `--test N`（2026-10-17 实测）**：`--test 6 --toc-md` 跑完会记 1 条 fail ——「(toc-md) 生成目录树失败: 缺少文档记录, 无法生成目录: docs/activity/list.md」。原因：收尾的目录树按**本地全量树**拼，而测试阶段 progress 只记了 6 个节点 → 树里其余节点找不到 doc 记录。toc-md 模式**直接全量跑**（前几篇若已导会走 skip，幂等）；真要试水就单跑不带 `--toc-md` 的 `--test N`（只验 API/权限/正文），再全量 `--toc-md`（此时靠坑 21 的 slug 兜底）。
27. **已 archived / 被下架的仓库：prep 拿到的是空壳，内容只能从 fork 取（2026-10-17 bilibili-API-collect 实战）**：`SocialSisterYi/bilibili-API-collect` 2026-01-28 收到 B 站委托律所律师函，默认分支改名 `deprecated`、**历史被 force-push 抹成 3 个 commit**（只剩 `README.md` + `reason.jpg`，prep 报 `nodes=2`）→ 本仓库历史里已无正文，`git log`/`HEAD~1` 都翻不出来。做法：① `git ls-remote --heads origin` 看还剩哪些分支；② GitHub API `GET /repos/{owner}/{repo}` 看 `archived`，`GET /repos/{owner}/{repo}/forks?sort=stargazers` 挑活跃 fork（本次 `Goooler/bilibili-API-collect`（trunk）2026-09 仍在更，`BACNext/bilibili-API-collect-backup` 是下架当天备份）；③ **prep 的镜像目录名 = repo 名**，已有旧镜像会被复用并 `git fetch origin`（认的还是旧 origin）→ 先把旧目录 `mv` 走再 prep 新 URL；④ 库描述/命名照 fork URL + commit 写。⚠️ 若原仓库是因**法律/版权**下架，重新发布前先跟老板确认（本次老板拍板走 fork）。
28. **JSON 超限分片曾整段丢内容（2026-10-17 实捶，v1.3.50 已修 + 补验收）**：`_split_json_list` 里写的是 `_json_text(cur, start, idx)`——`start/idx` 是**文件级绝对下标**，而 `cur` 是**每次 flush 后重置的段内列表** → `cur[145:207]` 恒为 `[]`，于是：第 1 片对（start=0）、第 2 片丢尾巴、**第 3 片起全是 `[\n\n]` 空壳**。legado `sources/b778fe6b.json`（20.9MB / 3907 条）实测只进去 0.79MB（其余 3~40 片全是空壳）。正确写法：取整段 `cur[0:len(cur)]`。影响面：**只命中顶层是 JSON 数组的文件**（顶层对象/非 JSON 走行边界切分，那套用 `"".join(cur)` 是对的）——全量排查账本后只有 **legado 库**中招（rea 的 `6.5.0.contributions.json`、kairisei 的 `cn602-save-template.json` 都是顶层对象 → 不受影响）。
    **两个教训**：① `yuque_import_verify.py` 只验**路径映射**（节点在不在 / 分片号连不连续），**不看正文** → 几个库全 PASS 没拦住；新增 `scripts/yuque_verify_shards.py`（逐片回拉正文、拼回与本地逐条/逐字符比对）+ SKILL 验收第 4 条强制跑。② 改切分类逻辑必须配「**拼回去 == 原文件**」的回拼单测（`scripts/test_split_json_shards.py`，6 项，不联网），单看片数/片长看不出来。
    **验收脚本自己也会错（2026-10-17 rea 实战，同日已修）**：`yuque_verify_shards.py` 首版有两个 bug → 把 rea 的 **20/20 个分片文件全报假失败**（看着像内容丢了，其实完好）：① 剥壳时**先剥围栏再切尾注**，尾注的前导 `\n\n` 没人吃 → 每片多 6 字符；② `except Exception as e` 的 `e` 出了作用域就被 Python 删了 → `UnboundLocalError`。修法：**先 `rfind("<!-- 分段")` 切尾注并吃掉前导 `\n\n`，再去围栏**；错误信息存单独变量。judging 方法改双路：先「拼回文本逐字符相等」（覆盖行边界切分），不行再「数组回拼逐条相等」（覆盖 JSON 条目边界，段内是重排版 JSON，本来就不可能文本相等）——两条都写了单测。**教训：验收器本身也要先证能变红/能变绿**，否则假失败会把好结果报成事故。
29. **删「图片目录」前要扫两类漏网引用 + 目录里夹杂的非图片文件（2026-10-17 rea 实战，上版遗留问题）**：`yuque_rewrite_images.py` 只吃 `![]()` 与 `<img src>`，实战里出现两种漏网：① **「查看大图」的普通链接** `[文字](../../website/public/assets/figures/x.svg)`（不是图片语法）→ 图片文件被删后成了死链（rea 20 处）——用一条 `re.sub` 把它们改到**同一张图的 CDN URL**（图已传过就复用，不必重传）；② **图片目录里夹杂被引用的非图片文件**，如 `website/public/assets/licenses/dinosaur.txt`（Chromium/BSD 许可文本，被 3 篇 md 引用）——**整目录 `rm -rf` 会连带删掉它**（rea 上版就这么丢了内容）。做法：删目录前先 `grep -rnoE '\]\([^)]+\)' --include='*.md'`（不限定 `!`）列出所有指向该目录的引用，逐个判断是「图片（改 CDN）」还是「文本（保留）」；删完再扫一遍残留本地引用必须为 0。
    **顺带**：存量 `img_map.json` 可跨版本复用（key = 相对导入根的路径）——同仓库重导时先 `cp` 旧 map 做缓存，零上传直接用上版 CDN URL。
30. **HTML `<img>` 的 src 可能是单引号、也可能伸到导入根之外（2026-10-17 tinyclub/linux-doc 实战，v1.3.55 已修）**：`yuque_rewrite_images.py` 的 `HTML_RE` 原写死 `src="` → `<img src='../pic/x.jpg' width='110px'/>`（GitBook 老书的公众号二维码就这么写）**整条漏传**，正文里留着相对路径 = 裂图。修法：正则改 4 组 `(<img\b[^>]*?\bsrc=)(["\'])([^"\']+)(["\'])`（引号原样保留），sub 拆成 `sub_html`/`sub_md` 两个（组数不同，共用会错位）；补不联网单测 `scripts/test_rewrite_images_re.py`（9 项，单双引号 + 多行属性 + 反例）。
    **另一坑：`../` 伸到导入根外的引用**。`resolve()` 走 `os.path.normpath(os.path.join(base, src))`，只要磁盘上存在就能传 + 重写，但**图片目录的「删干净」只覆盖导入根以内的**——所以要把导入根外的图先 `cp` 到根外的镜像位置（本次做法：clean 结构做成 `<clean>/zh-cn/…` + `<clean>/pic/…`，导入根取 `<clean>/zh-cn`，收尾只删根内的 `zh-cn/pic`，根外 `pic/` 天然不进库）。
    **案例**：tinyclub/linux-doc（《Linux Documentation 中文版》GPL v2 翻译计划，最后一次 push 2021-01）——老板给的是 gitbooks 旧站 `tinylab.gitbooks.io/linux-doc/content/zh-cn/`（301 → `tinylab-1.gitbook.io`），站点内容 = 仓库 `zh-cn/` 子树 → 走**纯 GitBook 源全导口径**（保留 `book.json`/`SUMMARY.md`），5 目录 / 17 文件 = 22 节点；3 张图（2 张在 `zh-cn/pic/`、1 张在根 `pic/`）全传 CDN；`--toc-md` PUT 0.4s；四查 + 17 篇正文逐字符比对全绿（`book.json` +12 = 代码围栏）；库 id 84683048。⚠️ `SUMMARY.md` 里有断链（`timer/` 应为 `timers/`、`resource-contorl.md` 拼错），**按文件系统树导**不受影响，但正文链接保留原样。
31. **GitHub Pages（gh-pages 分支）书站：源就是 md，别爬 HTML；front matter 必剥（2026-10-17 happypeter/LGCB《Linux Guide for Complete Beginners》实战）**：站点 `happypeter.github.io/LGCB/book/` 是 **Jekyll 渲染产物**，但 `gh-pages` 分支里躺着 md 源（`book/*.md` + `book/images/` + `_layouts/` + `_config.yml`）——**直接 clone gh-pages 导 md**，比爬生成的 HTML 干净得多（HTML 里还夹着站点模板的 header/menu/footer）。三个要点：
   ① **Jekyll front matter 必须剥**：每篇 md 开头是 `---\nlayout: book\ntitle: 你好，命令行\n---`——不剥就变成正文头部的 YAML 垃圾。剥法：`re.match(r'^---\s*\n(.*?)\n---\s*\n', t, re.S)`；**剥出来的 `title` 别丢**（中文标题！文件名是 `02_hello_cli.md` 这种英文 slug）——用来生成「目录」文档。
   ② **`book/index.html` 是站点的目录页**（同样是 Jekyll 页）——不要原样当 HTML 文档导（站内 `.html` 链接到语雀会成死链），而是解析它的 `<tr class="episode-wrap">` 表（序号/标题/时长）**重新生成一篇 `目录.md`**（markdown 表格：序号 | 章节 | 时长 | 文件名），顺带写上站点与源仓库地址。
   ③ 文档标题仍按硬规则 7 用**文件名**（`02_hello_cli.md`），中文标题靠目录页对照。本次：13 章 + 目录.md = **14 节点**（0 目录，平铺）；33 张被引用的图全传 CDN（未引用的 5 张不传）、删 `book/images/`；`--toc-md` PUT 0.4s；四查 + 14 篇逐字符比对全绿；库 id 84683210。
    **续例（2026-10-18 billie66/TLCL《快乐的 Linux 命令行》）**：同构站（gh-pages + Jekyll + `book/chapNN.md` 37 章），但**章多时按站点目录页的分部建目录**（`book/index.html` 的 `<h2>` 分组 = 5 部：引言/学习 shell/配置文件和 shell 环境/常见任务和基本工具/编写 Shell 脚本）→ `00-引言/01-引言.md` … 5 目录 + 37 章 + 根级 `目录.md` = 43 节点。三个补充：
   ① **文件名要洗 `/`**（“流程控制：while/until 循环”直接当文件名会 ENOENT）
   ② **图片引用按 md 所在目录解析**——章节进了子目录后，原 `images/x.png` 要改成 `../images/x.png` 才能被 rewrite 脚本找到
   ③ **中英对照书保留原文**（TLCL 每段英文 + 中文），不删英文；站点首页（`index.html`，比 md 源里的 HTML 混排规范）用 bs4 转 md 当根级「目录.md」（含分部目录表）
34. **GitBook 源仓库的「章节首页 + 章节目录」双结构 + md 图片 title 语法**（2026-10-18 chyyuu/ucore_os_docs 实踩）：
    - 这类仓库常是 `labN.md`（章节首页，位于**根**）+ `labN/`（该章各节）/ `labN_figs/`（图）三件套。直接全导的话，语雀 TOC 会把 `labN/` 目录排在前、`labN.md` 落到根级文件区（全部排到 9 个目录**之后**），与书的内容顺序相反。做法：**把 `labN.md` 拷进 `labN/` 同名保留**（`lab0/lab0.md`）—— `.` 的字符序小于 `_`，目录内自然排第一 ✅（本次 9 个 lab、202 节点）
    - **md 图片可带 title**：`![alt](../lab0_figs/image001.png "ucore系统结构图")` —— 旧版 `yuque_rewrite_images.py` 会把 `path "title"` 整体当 src → 报本地缺失、图全不传。已修：`sub_md` 先 `split(None, 1)` 拆 path/title，只重写 path（v1.3.62）
    - 老板给的 gitbook.com 旧链可能已死（302 → legacy → gitbook 首页）→ 去 GitHub 搜书名/仓库名找官方源（本次 `objectkuan/ucore-docs` 404 / `objectkuan/ucore_docs` 已重定向 → 官方是 `chyyuu/ucore_os_docs`）
    - 单行 md（如只一行标题的 `lab0.md`）入语雀后行尾 `\n` 会变 `\r`，逐字符比对会报差异（实际无影响，别当事故）

**坑 36（GBK/非 UTF-8 源码误判二进制 → 整篇正文变占位，2026-10-18 linyiqun/DataMiningAlgorithm 实战）**：老的 Java 教程仓库（201X 年）源码常是 **GBK 编码**（中文注释），脚本二进制检测「UTF-8 解码失败 → binary」会把它们全判成二进制 → 110 篇正文写成 `<!-- 二进制文件 0 MB, 跳过内容导入 -->` 占位，**结构验收四查全绿也拦不住**（路径映射只看节点在不在，不看正文）。当场表现：`AprioriTool.java` body 是占位、word_count=0、git 里文件却是正常文本；`iconv -f GBK` 在部分沙箱直接报 `conversion from GBK is not supported`（iconv 缺 GBK 表），别用 iconv 验证，用 Python `raw.decode('gbk')`。修法：① 写回填脚本，`raw.decode('gbk')` 后按 `fmt_content` 同等格式（` ```java` 围栏）`PUT /repos/{book}/docs/{doc_id}` 更新正文 + word_count>0 校验 + 回读（复用 `yuque_repair_placeholders.py` 的 update_doc 模式，但它的 `errors="replace"` 会把 GBK 变乱码，得自己 decode('gbk')）；② 回填后全量扫一遍 `二进制文件|跳过内容导入` 残留必须为 0；③ 教训：**碰到老仓库（Java/C#/中文注释）先全量测一遍编码**（`find . -type f` 逐个 try UTF-8 decode），中招的多是编码非 UTF-8 的源码文件而不是 md/txt。

## 七、官方 v2 一次性目录（toc-md，2026-10-16 老板拍板设为默认）

**来源**：官方 OAS `yuque_openapi_20260722.yaml`（v2.0.1，入口页 `yuque.com/yuque/developer/openapi`；页面 JS 渲染，需带 cookie 走 `GET /api/docs/openapi?book_id=75338` 挖正文 → 再拿附件）

**能力**：`PUT /api/v2/repos/{book_id}`（或 `/repos/{group_login}/{book_slug}`）body 的 **`toc` 字段 = Markdown 目录树**：
```markdown
- [目录名]()
  - [文档名](doc_slug)
- [根级文档](doc_slug)
```
`[名称]()` 空链接 = 分组（TITLE），`[名称](slug)` = 文档节点；顺序即目录顺序。

**两个关键事实（实测）**：
1. `POST /repos/{book}/docs` 建好文档后**会自动挂到 TOC 根** → 不用再逐篇 `appendNode`
2. 收尾**一次 PUT** 就把整棵树摆好（134 节点实测 **1.1s**；**2936 节点 / 139KB 目录树实测 15.1s**，一次成功，2026-10-16 elinux）

**toc-md 的两个反复踩点（2026-10-18 datamining-guide 复现）**：① 根级 DOC（如 `00-前言.md`）收尾后**排在所有 TITLE 目录之后** → 补一发 `prependNode/action_mode=sibling, node_uuid=<根级DOC>, target_uuid=<第一个TITLE>` 归位；② `yuque_rewrite_images.py --dry` 曾恒报 `重写 0 处 / 缺失 0`（dry 短路了 mp 填值）→ v1.3.65 已修，现在 dry 会如实报处数，**跑 433 张图前先用 dry 核数**。

**验证结论（一次性库对照，同源同树）**：toc-md 与 batch 模式导入的 TOC **集合完全一致 + 顺序完全一致**；分片（`big.json (1/2)`）、特殊字符/中文标题、根级文件与嵌套目录均正确；`yuque_import_verify.py` PASS；幽灵 0；对账错位 0。

**中断续传**：文档层可断点续传（progress 记 slug/doc_id）；收尾 PUT 幂等，重跑同一命令安全。

**回退**：`--no-toc-md`（编排器）/ 不加 `--toc-md`/`--batch-mode`（直接用 tree_import）→ 旧流程。

## 六、wrapper 子命令速查
```
yuque_repo_import.py prep         --url <git-url> --dir <工作目录>
yuque_repo_import.py create-book  --name <项目名（commit）> --slug <项目名-commit> --desc <url @ commit> [--login <用户名>] [--stack-id 57018723]
yuque_repo_import.py move-stack   --book-id <id> --stack-id 57018723 [--wait 30] [--no-wait]  # v1.2.2: 重发+验证循环
```

token 来源同主脚本：`--token-env`（默认 `TOKEN_L91`）/ 环境变量 `YUQUE_TOKEN`、`YUQUE_API_TOKEN` / `YUQUE_TOKEN_FILE` / 常见凭据文件（见 README「首次配置」）；cookie 默认读
`skills/yuque-ai-mcp/config/config.json`（可用 `--cookie-config` 覆盖）。

**rst 转换器已踩坑补充（2026-10-15 HgInit 实战，v1.3.12；2026-10-17 linuxtools_rst 补）**：
- BOM（`\ufeff`）卡首行指令/正则 → 转换前整体剥离（epigraph 原文泄漏真因）
- `.. image::` 全丢 → inline() 补 `<img>`→`![alt](src)`；图片文件夹（如 `_images/`）别进导入根目录，先 `upload_image` 传 CDN + 重写 md 引用，再只导 md（否则每张图变成独立占位文档）
- docutils html5 提示框是 `<aside class="admonition">` 不是 div；正则加捕获组后 `admon()` 的 group 号会移位
- blockquote 分支补 `> ` 前缀（epigraph 引语）
- 段落尾 `::` + 空行 + 列 0 指令 → 指令被吞进 literal 块，`::` 收成单冒号
- **Sphinx 交叉引用角色 → 剥成纯文本**（不只是 `:doc:`，`:ref:`/`:term:`/`:func:` 等同族）。2026-10-17 linuxtools_rst 实测：docutils 不认这些角色 → `参见 :ref:`ldd`` **原样留在正文**（12 处垃圾）。修法：转换前 `ROLE_RE.sub(_strip_role, src)`，`:ref:`显示文本 <目标>`` → `显示文本`、`:ref:`目标`` → `目标`
- **`.. image:: /_static/x.png` 是站点绝对路径**：转出来就是 `![]](/_static/x.png)`，`os.path.join` 遇绝对路径会**直接跳出导入根** → rewrite 报 missing。先在 md 里把 `(/` 前缀改成按层级算的相对路径（根下 `_static/`、子目录 `../_static/`），再跑 `yuque_rewrite_images.py`
- **`.. literalinclude::` 必须转换前展开成 `.. code:: <lang>`**（docutils 不认 Sphinx 扩展指令，会**静默丢掉整段代码**）；**`doctitle_xform=False`** 否则首节提升为标题、子节全压成 h1（大纲扁平）；**块间要空行**（同类 li/表格/引用用单 `\n`）；`.. contents::` 剥掉；`pre` 围栏带语言 —— 见坑 55（2026-10-22 design_patterns）

**坑 35（GitBook 3.x 源仓库的书，2026-10-18 yourtion/DataminingGuideBook 实战）**：老板给的是**站点**链接（`dataminingguide.books.yourtion.com`，页面 meta `generator=GitBook 3.2.2` + `author=Yourtion`），但**同名源仓库就是书稿源** → 先 `api.github.com/search/repositories?q=<书名>` 找到 `yourtion/DataminingGuideBook`，**吃 md 不抓 HTML**（口径随源走：库名带 commit、分组「开源项目」，同 TLCL/uCore）。两个特征要认清：
- 这类 GitBook 3.x 源**没有目录层级**——正文是 `chapter-N/chapter-N-M.md` 扁平编号，层级与标题**只存在 SUMMARY.md 的缩进里** → 必须解析 SUMMARY.md 重建树，靠文件名推不出来
- 重建时的排序技巧：章首页 `NN-章名.md` + 子节 `NN.M-标题.md`，**`-`(0x2D) < `.`(0x2E) 让章首页天然排第一**（toc-md 模式下顺序其实来自目录树，命名只为磁盘/人眼一致）
- 把章首页也塞进 `NN-章名/` 而不是平铺到根：**原仓库 depth=1、新树也 depth=1 → `../img/...` 引用天然仍有效，零路径改写**
- 图：441 处引用 / 433 张图（8 处重复引用同一张），`img_map.json` 以相对路径为 key → 同图只传一次
- 完整可复用脚本 + README：`examples/datamining-guide/`

**坑 36（老 GitBook「独立域名」型书仓，2026-10-18 looly/elasticsearch-definitive-guide-cn 实战）**：老板给的 `https://legacy.gitbook.com/book/fuxiaopang/learnelasticsearch/details` 已死——`legacy.gitbook.com` **301 → `www.gitbook.com/?utm_source=legacy`（首页）**，而老式 `fuxiaopang.gitbooks.io/learnelasticsearch` **302 → `https://www.learnes.net/`**（该域名已被某公司抢注成空壳页，gb2312 + 无正文）→ 站点内容不可恢复，只能找源仓库（本次 `looly/elasticsearch-definitive-guide-cn`，2045★，同书名）。**三条可复用手法**：
- **图是绝对外链时的 CDN 化**：本仓库图有两套写法——`https://raw.githubusercontent.com/<org>/<repo>/master/images/x.png`（沙箱/部分网络拉不动，**默认 rewrite 脚本只认相对路径，一条都不匹配**）+ `https://www.elastic.co/.../images/x.png`（实测 200 外链，保留）。做法：写个 20 行的旁路脚本，**按 URL basename 反查 `images/` 里的本地文件** → `upload_image` 传 CDN → 正则替换回 md；`img_map.json` 照旧做断点续传。16 张图（raw 13 + 相对 2 + 封面 1）→ 16 处引用全重写，CDN 抽 5/5 实拉 200；elastic.co 的 11 张外链零改动
- **SUMMARY 大小写与磁盘不符 + 断链**：`500_Cluster_Admin` 目录里全是小写（`10_intro.md`/`15_marvel.md`），SUMMARY 却写 `00_Intro.md`/`15_Marvel.md` → 直接按路径查全 404。**路径解析必须大小写不敏感**（先建「小写相对路径 → 真实路径」索引）。另有 10 处真断链（5 章首页 `00_Intro.md` 不存在 + 4 个文件不存在）→ 章首页缺失时按序兜底：① 该章 SUMMARY 子节里第一个 intro 类（intro/overview/readme）文件**提升为章首页**；② 章节目录里未被引用的 intro 类文件提升；③ 都没有就当纯 TITLE（本次 5 例全部兜底成功）
- **SUMMARY 顺序 ≠ 文件名编号顺序**：源文件编号非单调（`300_Aggregations` 是 05,100,105,10,110,… 乱序），SUMMARY 才是阅读序 → **编号一律按 SUMMARY 顺序重排**（章 `NN-`、子节 `NN.MM-`），别信文件名

**坑 37（验收脚本自己打爆 API 限额，2026-10-18 ESDG 实战）**：写验收脚本要把两个「看着对、其实错」的坑先钉死：
- `GET /repos/{book}/docs` 的 **`page` 参数无效**（恒返首页 100 条）→ 拿 page 循环「直到 len<100」**永远不退出**，900 秒把语雀**账号级 5000 次/小时**限额打爆（后续全是 `429 Too Many Requests`）。分页必须用 **`offset`**
- **TOC 节点里 `id` 和 `doc_id` 都是空串**（DOC/TITLE 都一样）→ 想按 TOC 回读正文拿不到 doc_id。正文回读一律**取导入账本 `progress.json` 的 `doc_id`**（账本才是权威）
- 教训：验收器上线前先拿 2 篇小样本跑一遍（能变红也能变绿）再全量跑；无限循环 + 无口径校验会同时烧掉时间和配额（本次 315 篇正文回读作废重跑）

**坑 38（站点域名直接死掉 + SUMMARY 四~五层嵌套 + 旧版整编孤儿，2026-10-18 chenryn/ELKstack-guide-cn 实战）**：老板给的列表链接 `http://kibana.logstash.es`（书《ELKstack 中文指南》）**域名已废，DNS 都不解析**；`archive.org` 快照沙箱超时（老毛病）→ 只能找源仓库。判据很干脆：**GitHub 仓库的 `homepage` 字段就写着这个死域名**（`chenryn/ELKstack-guide-cn` @ a30092e，764★）→ 确证「站点 = 本仓库」，吃 md 源、库名带 commit、分组「开源项目」。

这个仓库的形状比普通 GitBook 源复杂，四个特征都要认：
- **SUMMARY.md 四~五层嵌套**，中文标题 + 英文扁平磁盘路径（`logstash/plugins/filter/grok.md`）→ 通用递归建树，不要写死两层
- **空链接纯分组节点**：`* [插件配置]()` / `[接口使用示例]()` / `[性能优化]()` / `[output配置]()`（4 个）→ **落成 TITLE 目录、无文档**（别当断链丢掉）
- **目录首页断链**：SUMMARY 引用了 `elasticsearch/auth/README.md`、`elasticsearch/hadoop/README.md`、`elasticsearch/monitor/api/README.md`、`logstash/performance/monitor/README.md`，**文件根本不存在**（4 个）→ 同样落 TITLE 目录、无落地页
- **孤儿 35 篇**（未被 SUMMARY 引用）：`kibana/v3/**` 旧版 Kibana 3 整编 + `kibana/v5/README.md` + `kibana/difference.md` + `elasticsearch/auth/searchguard.md` + `elasticsearch/monitor/marvel.md`。本书前言明说「K3/K4 并存，本书分别讲解」，而 master 的 SUMMARY 已把 v3 摘掉（仓库自述「master 统一调整为 5.0 状态，老版本在 ELK release tag」）→ **按「内容不丢」口径全纳入**：v3 建顶级组「Kibana 3（旧版）」（镜像源目录、子目录名中文化、文档标题取首个 `# ` H1、无 H1 回退文件名），`kibana/v5/README.md` 塞进 Kibana 5 组内 `04.00-…`，`difference.md` 落根级，searchguard/marvel 追加进对应分组（编号 = 组内已有最大号 +1，**别用 `len(os.listdir)` 计数——落地页会把编号顶掉一位**）

**命名方案（多层通用，排序靠分隔符）**：节点号 = 点分路径 `01` / `01.01` / `01.01.01`；有子节点 → 目录 `NN-标题/` + 目录内落地页 `NN-标题.md`；叶子 → `NN-标题.md`。`'-'(0x2D) < '.'(0x2E) < '0'(0x30) < 字母 < CJK` → 落地页 `04-Kibana 5.md` 天然排在 `04.00-…`/`04.01-…` 前。**别用 `_`(0x5F) 或空格当分隔符**（会把落地页顶到字母标题之后）。

**外链图：能救的救，救不了的别耗**——105 处外链里约 45 处已死：`www.elasticsearch.org/*`（302 → elastic.co 首页，返回 HTML 不是图）、`www.elastic.co/guide/en/kibana/current/images/*`（Kibana 文档改版后 404）、`logstash.es`、`timroes.de`、`marvel` 等。口径：① **必救 = GitHub raw 族**（`raw.githubusercontent.com` / `github.com/*/raw/*`，CN 不可达必裂图）→ 在 build 脚本里**预下载**（走 `gh-proxy.com`）落进 `_imgs/`，交标准 rewrite 脚本一起传 CDN；② 死域名/改版 404 的**原样保留**（源仓库自己就烂，逐个查 Wayback 性价比极低）。本地图统一收进 `_imgs/<源相对路径洗 __>` 并把 md 引用改成到该处的相对路径 → 标准 `yuque_rewrite_images.py` 一把过（93 处重写 / 92 张图 / 0 缺失），传完删 `_imgs`。

实测：196 篇建文档 ~2.5 分钟 0 失败；toc-md 230 行目录树 **PUT 1.6s**、结构核对 PASS；四查全绿（全路径唯一、TOC==本地、幽灵 0、196 篇逐字符回读不等 0 空 0、reconcile 0）；根级 `00-前言.md` 被 toc-md 排到 5 个 TITLE 之后 → `prependNode + sibling` 一发归位。可复用脚本 + README：`examples/elkstack-guide/`。

**坑 39（站点域名死透但仓库不自证 + 反查源仓库 + 残缺译本甄别，2026-10-18 xtmhm2000/mastering-elasticsearch 实战）**：老板给的 `http://udn.yyuap.com/doc/mastering-elasticsearch/`（《Mastering Elasticsearch 中文版》）**DNS 不解析**（http/https 都瞬断 000），archive.org 快照沙箱超时 → 又是「找源仓库」场景。与坑 38 的差别：**仓库 `homepage` 字段没写这个死域名**（判据失效）→ 改走**关键词检索反查**：

- **检索手法**：`gh search repos "mastering elasticsearch"` / `"<书名> 翻译"` / `"<书名> 中文"`，配 `--json fullName,stargazersCount,description,updatedAt --jq` 精筛；仓库 description 写着「xx翻译」+ 树里有 `SUMMARY.md`/`chapter-*`/`imgs/` → 基本就是 GitBook 源。本次一条命中 `xtmhm2000/mastering-elasticsearch`（desc "mastering elasticsearch翻译"，2014-12，★0）
- ⚠️ **别用 `gh api search/repositories?q=<中文+空格>` 手拼 query**：中文/空格没编码时返回一堆无关仓库（本次第一次搜全是无关项目，白折腾一轮）→ 一律用 `gh search repos`（CLI 自己编码）
- **残缺译本甄别（动手前必做，别闷头导完）**：老译本仓库常烂尾 → 先 `wc -c chapter-*/README.md`（或全树 md 扫 0 字节）量一遍，识别「只有一行标题」的空壳章。本次 **第 3/6/7/8/9 章正文全空**（31~38 字节 = 就一行 `# 第N章 xxx`），另有 **16 个子节文件 0 字节**。处置口径：**SUMMARY 收录的空壳章照建节点**（保结构完整）；**未被 SUMMARY 收录且 0 字节的孤儿文件跳过**（不造垃圾节点）；导完**主动向老板报残缺度**（本次报「正文只有 1/2/4/5 章，其余只有标题」+ 问要不要找更全译本），不能只说四查全绿
- **章标题自带「第N章」→ 目录名剥前缀**：SUMMARY 标题常写成 `第1章 认识Elasticsearch`，而目录名已由 `NN-` 编码序号 → 不剥就落成 `01-第1章 xxx` 重复编号。做法：`re.match(r'^第(\d+)章\s*', title)` 命中就剥（本次 9 章全剥），得 `01-认识Elasticsearch`，落地页同号排子节点前
- **排版垫片图剥离**：源里 `<img src="../notes/pixel.gif" style="height:100%; width:1px;">` / `lm.png` / `rm.png`（1px/13px 尺寸 + 包在 `position:absolute` 布局 div 里）是排版脚手架，**不是内容** → build 时正则整体剥掉（本次 96 处 / 32 篇），不传 CDN（否则每篇挂 4 张 1px 图，白烧配额）；`note.png` 这类小图标保留。正则：`<img\s+src="(?:\.\./)?notes/(?:pixel\.gif|lm\.png|rm\.png)"[^>]*/>\s*`
- **相对图引用缺层 → 回退补层**：源仓库笔误 `../44_cluster.png`（实际在 `imgs/`）→ 收集图时**先试原路径，不存在再试「同名前插一层 `imgs/`」**（本次 1 处，不修就裂图）
- **源仓库自带原版 PDF/电子书 → 走双轨**：本次仓库根躺着 `Mastering ElasticSearch [eBook].pdf`（英文原版 3.4MB）→ 同 `type=attachment` 上传（端点见 `pdf-book-to-yuque.md`），链接写进 `00-前言.md` 正文末尾：「**原版英文 PDF 附件**：[点击下载](url)」

实测：47 节点（6 目录 / 41 文档）、18 图 CDN（49 处引用、0 缺失）、toc-md **PUT 0.6s**、四查全绿（41 篇逐字符回读 0 差 / 幽灵 0 / reconcile 0）；根级 TITLE/DOC 混排顺手二次归位（见 `api-notes.md` 根级排序条）。可复用脚本 + README：`examples/mastering-es-guide/`。

**案例（Sphinx/readthedocs 书仓，2026-10-17 me115/linuxtools_rst 实战）**：需 Sphinx 源仓库（`conf.py`/`index.rst`/`Makefile`）导站时，**只导 toctree 覆盖的页面 + 图片**；仓库根常同时躺着脚手架（`_build/`、`der/`、`sphinx_rtd_theme/`、`*.zip`、`*.epub`）和**早期版本的重复单文件**（本次 `top.rst`/`020-file-manage.rst`/`crontab.rst` 与 `tool/top.rst`/`base/02_file_manage.rst`/`tool/crontab.rst` 撞车，`base/ref.rst`/`base/README.rst`/`base/crond introduce.rst` 不在任何 toctree）——按 toctree 展开收集，别整树导。本次：`index.rst` + `base/`(index+9) + `advance/`(index+3) + `tool/`(index+19) = **35 篇 → 38 节点**（3 目录）；6 张图传 CDN（`_static/` 里其余 4 张封面/psd 未被引用不传）；无需爬 HTML（站点就是这些 rst 渲染的）。

**续例（同作者 me115/design_patterns《图说设计模式》，2026-10-22，坑 55）**：同族 Sphinx/reST 书稿，但正文靠 `.. literalinclude::` 内联各模式示例源码 → **转换器必须先展开 literalinclude**（否则「代码分析」节全空），另修 `doctitle_xform`（保层级）+ 块间空行 + `pre` 带语言围栏。脚手架全剔、**`code/` 不入库**（源码已内联 + 里含 `.o/.exe`）；上游 `_static` 图名大小写写错（`State1.png` vs 磁盘 `state1.png`，站点 404）→ 大小写不敏感解析。clean 25 节点（3 目录/22 文档）；脚本 `examples/design-patterns/`。

**坑 40（AsciiDoc 书稿源 + 老 gitbooks.io 站当逐页 oracle，2026-10-18 sinosmond/puppet-27-cookbook-CN 实战）**：老板给的还是 gitbook.com 旧链（302 → gitbook 首页，死），但**书内 Footer/正文自述「源码位于 <repo>」** → 判据升级：老 gitbooks.io 书页（`https://<user>.gitbooks.io/<slug>/content/`）**还活着**时，先看书里有没有自述源仓库；本次 `sinosmond/puppet-27-cookbook-CN`（AsciiDoc 书稿）比抓 HTML 强得多（`[source,puppet]` 语言标签 / 块标题 / 出处引用都在）。

- **AsciiDoc 源识别**：全树 `.txt` 无 `.md`，且有 `book.txt`（标题下划线 + `:Author:` 属性 + `include::` 清单）+ `entries.txt`（`:Recipe101: xxx` 属性字典）+ `asciidoc.conf`；层级只在 `include::` 里
- **必须自写转换器**（`examples/puppet-cookbook/adoc-build.py`，规则表见该目录 README）：节标题降级、`[source,x]+----`→围栏（带语言）、`....`/`..................` 字面块、`[NOTE]/[TIP]/[IMPORTANT]+====`→引用块、`[quote,说话人,出处]`→引文+出处、`****` 侧栏、`--` 开放块、`.块标题`、`[[锚点]]`/`<<锚点,文字>>`、`+x+`→行内码、列表续项 `+`
- **⭐ 关键口径：只替换 entries.txt 里定义过的属性**。Puppet 代码里满屏 `{name}`/`{md5}`/`{hostname}`（未定义属性），asciidoc 渲染也是原样输出 → 转换器若无脑替换会毁代码块
- **状态机必须认闭合类型**：`....` 块只能用 `^\.{4,}$` 收、`----` 块只能用 `^-{4,}$` 收（shell 输出里满是 `-----` 分隔线）；闭合行**要自己输出**围栏（漏了就整篇少一半围栏，收尾自查 `grep -c '^\s*```'` 为偶数）
- **`[master]`/`[myapp]`/`[mysqld]` 不是块属性**：只认白名单（`[source,x]`/admonition/`[quote,`），代码块状态内一律不解析
- **书稿 `.txt` 常带 UTF-8 BOM** → `\ufeff[[anchor]]` 破锚点正则；读源码用 `encoding="utf-8-sig"`（写 md 仍用 `utf-8`）
- **⭐ 老 gitbooks.io 站可以当逐页正文 oracle**：站点页（`index.html` + `1..N.html`）与本地书稿 1:1，按**标题**配对、归一化后算相似度 → 首次就抓出 2 个转换器 bug（围栏/续项缩进）与「站点是旧版书稿」的事实。**判据要分三档**：≥0.99 = 通过；低于阈值但**站点文本是本地子串**（只有 insert 无 delete/replace）= **站点滞后**（源仓库 HEAD 比渲染站新，可接受，本次 3 页）；有 delete/replace = 真差异 → FAIL。抓站点**必须限速**（并发 8 会有 ~13/122 页返回 GitBook「Page Not Found」假 404，串行重抓即正常；抓完 `grep -l "Page Not Found" *.html` 自查）
- **前置篇目的落地方式**：`book.txt` 里的封面（标题/作者/版本/`[IMPORTANT]` 版权声明）落 `00-书名页.md`；`00-translator_preamble/01-colophon/02-author/03-preface` 分别落 `02-译者序/`、`03-原书版权页.md`、`04-关于作者.md`、`05-前言/`，章首页 + 子节按 `NN` / `NN.MM` 编号 → 与站点序号天然对齐
- **toc-md 后根级 DOC 又落到 TITLE 之后**（老坑 29）：本次 4 个根级 DOC（00/01/03/04）分散在 TITLE 之后，**一次 prependNode 只挪一个节点** → 写循环（每轮回读 TOC、按期望序找「紧随其后且存在的目标」prepend），3 轮收敛（`examples/puppet-cookbook/fix_root_order.py`，可复用）
- 版权提醒：本书是 **Packt 封闭版权**译本（译者自述禁止公网发布 HTML/PDF）→ 只进私有库，`00-书名页.md` 保留版权声明原文，**不要**同步到任何公开渠道

实测：134 节点（11 目录 / 123 文档）、12 图 CDN（0 缺失）、toc-md **PUT 1.0s**、四查全绿 + 120 页 ≥0.99（3 页站点滞后）+ 123 篇逐篇回读 0 差。可复用脚本 + README：`examples/puppet-cookbook/`。

**坑 41（单篇长文型仓库：按 `## N.` 拆篇 + 跨文档锚点必失效，2026-10-18 justinyhuang/Functional-Programming-For-The-Rest-of-Us-Cn 实战）**：仓库可能**不是多章书，而是一篇文章**（博客文章/文章译本）——本例只有 `FunctionalProgrammingForTheRestOfUs.cn.md`（59.9KB，13 个 `## N.标题`）+ `.en.md` 英文原文 + `README.md`（译者说明）。口径（2026-10-18 老板拍板）：
1. **按 `## N.` 拆篇**（不整篇塞一篇文档）→ 目录 = 书名，内含 `00-译者说明.md`（README 去掉自带的 setext H1）+ `01-开篇.md` … `13-欢迎联系.md`（两位序号；**文件名要剥「N.」前缀，还要剥标题里的 `<sup>` 与 markdown 链接**——`## 8.[惰性求值](http://…)` 直接当文件名会 ENOENT）
2. **H1 丢弃**（= 库名/目录名）；H1 紧跟的**日期行别丢**，留在 `01-开篇.md` 首行
3. **英文原文不收**（列表条目是中文译本）；源仓库常无 LICENSE（原文是 defmacro.org 博客），库本来 private 无所谓
4. **拆篇的固有代价：原文跨文档的内部锚点必失效**——本例 `[1](#f1)` … `[8](#f8)` 的脚注定义全在第 13 章，拆开后点不动（语雀不跨文档同步锚点）。口径：**原样保留、不做手术**（拆篇换来的是可读性）

本例实测：15 节点（1 目录 / 14 文档），toc-md **PUT 0.6s**、四查全绿 + 14 篇逐篇回读 0 差；字节差 101B = 丢掉的 H1 行 + README 标题行（拆篇零丢失的快速判据）。⚠️ 提示：`--toc-md` **不要配 `--test N` 试水**（坑 26），直接全量跑。

**坑 42（MkDocs 教程站：相对路径按「站点 URL 深度」写 + 视频/数据包走附件，2026-10-18 LearnOpenGL CN 实战）**：站点 `learnopengl-cn.github.io` 是 MkDocs 渲染产物，源仓库 `LearnOpenGL-CN/LearnOpenGL-CN`（默认分支是 **`new-theme`** 不是 main！）`homepage` 自证 → 走源仓库口径。
    - **导入根 = `docs/`**，且要剔主题脚手架 `css/` `mathjax/`（只在 mkdocs.yml 里被引用，正文不引用）；`docs/img/README.md`（图片目录版权说明）随 img 目录一起剔。
    - **⭐ 相对路径不是按文件位置写的，是按渲染后站点 URL 深度写的**：`docs/01 Getting started/05 Shaders.md` 里写 `../img/01/05/x.png`（站点 URL `/01 Getting started/05 Shaders/` → 上一级才对），嵌套目录里更夸张写成 `../../../img/08/01/x.jpg` → **通用 `yuque_rewrite_images.py` 直接报 26 处「本地缺失」**（会把图全留成相对路径 = 裂图）。对策：自写带**路径归一化**的重写脚本——① 先按 md 所在目录解析；② 失败则**逐级剥 `../`** 再按导入根解析；③ 仍失败则**按后缀唯一匹配**（`img/08/01/x.jpg`）。实战脚本：`tmp/lo-rewrite.py`（本次实现，可复用）。
    - **非图片资源（mp4 / zip / rar）**：`<video src="...mp4" controls>` 这种 HTML 视频标签要单独一条正则（`(<video\b[^>]*?\bsrc=)(["'])([^"']+)(["'])`）；⚠️ **2026-10-21 起不再上传附件（硬规则 12：附件只给 PDF）**——旧做法是 `type=attachment`（`upload_attach()`）→ `https://www.yuque.com/attachments/...`；新做法：**保留原相对路径/上游外链、不重写、不删**，并在文档里注明「未上传」。zip/rar 这类正文里 `[这里](../data/x.zip)` 的下载链接同理。
    - **量级与限流**：本次 358 处图引用 + 20 处文件引用 = 369 个资源，`--throttle 5`（~12-15 个/分）全程 **0 失败**、约 27 分钟（贴着 ~500 张/窗口的 429 红线，别把 throttle 调更小）。
    - 收尾：82 节点（15 目录 / 67 文档）toc-md **PUT 1.1s**；**4 个根级 DOC（index/intro/legacy/code_repo）被排到 8 个 TITLE 目录之后** → 复用 `examples/puppet-cookbook/fix_root_order.py`（改写 EXPECT 为期望根级序）**4 轮收敛**；四查全绿 + 67 篇逐篇回读 0 差、word_count 无 0。
    - 版权：正文本站译文 CC BY-NC 4.0，**图片/素材 © Joey de Vries 保留所有权利** → 只进私有库、不同步公开渠道。

**坑 43（章节目录名无语义 + 逐章自带同名图：先 CDN 重写再重建树，标题只信 SUMMARY，2026-10-18 zilongshanren/opengl-tutorials 实战）**：源仓库是 GitBook 源（`README.md` + `SUMMARY.md` + 18 个 `tutNN/zh.md` + `tutNN/res/`）——**目录名 `tutNN` 无语义，可读标题只存在 `SUMMARY.md`**，镜像仓库树会得到 18 个叫 `tutNN` 的目录。
    - **方案 B（2026-10-18 老板拍板）**：`README.md` → `00-前言.md`；SUMMARY 第 i 分部 → `0i-<分部名>/`；文档名 `NN-<SUMMARY 标题剥「第N课[:：]」>.md`（NN = 课号，全局连续）；`SUMMARY.md` 不入库（就是目录本身）→ 21 节点（2 目录 / 19 文档）。
    - **⭐ 顺序铁律：先在原布局跑 `yuque_rewrite_images.py`，再重建树**（`./res/x.png` 在原始布局按 md 目录天然解析，重建后相对路径就没了锚点）。反序会踩**同名图串台**：本仓库 `icon_smile.gif` **同时存在于 `tut08/res/` 与 `tut13/res/`**（两张不同的图、同名），两章归到同一分部后共享 `res/` 会互相覆盖。`examples/opengl-tutorials/build_tree.py` 只 copy md、**不 copy 任何图片**，并内置两条断言（目标树无非 md 文件 / 无残留非 http 图片引用）。
    - **标题以 SUMMARY 为准，别信磁盘 heading**：本例 `tut08/zh.md` heading 写「基础光照模型」（SUMMARY：「基本着色」）、`tut18/zh.md` heading 错字「Billbard」（SUMMARY：「Billboard和粒子」）→ 按 heading 命名会把笔误写进库。
    - 全角「：」留在标题里不用洗；本章标题无 `/`；md 全 UTF-8、无分片。
    - **toc-md 后根级 DOC `00-前言.md` 又被排到 TITLE 之后**（老坑 29）→ 一发 `prependNode/action_mode=sibling`（node_uuid=前言, target_uuid=首个 TITLE）归位。
    - 实测：114 张图 1.5s 节流全传 CDN（~3 分钟、0 失败、114 引用 ↔ 114 图 1:1）；toc-md **PUT 0.5s**；四查全绿 + 19 篇逐篇回读 0 差 0 空。可复用脚本 + README：`examples/opengl-tutorials/`。

**坑 44（资源索引型仓库：仓库不装正文而装清单 → 解析单轨 + 分类索引，2026-10-18 aoaostar/legado @ fd0ec7f9 实战）**：`aoaostar/legado` 是「阅读」APP 的资源索引站（默认分支 **`release`** 不是 main；CI 每天重写 `README.md`/`index.html`），仓库里只有 README（分类目录）+ index.html + `sources/*.json`（21 条引用 / 20 个文件 / 48.8MB，最大 `b778fe6b.json` 20MB / 3907 条书源）。老板口径：B = 索引 + 附件**双轨**。
    ⚠️ **口径已变更（2026-10-21 老板拍板，硬规则 12）**：**附件只给 PDF**——原「原件附件轨」（`sources/*.json` 上传 `type=attachment` 建 `01-原版附件.md`）**停用**。新做法：只留解析轨 + 分类索引，索引里的「原件」列给**上游直链**（`legado.aoaostar.com/sources/<file>`，仓库 README 本来就有）；历史 3 版（`fd0ec7f9`/`0dde287`/`8b13d08`）已按旧双轨入库，**不动**。下文双轨描述保留作历史记录。
    - **别把 20MB JSON 原样当文档导**（会走 512KB 切分 → 几十个分片，既丑又把「原件」当正文）。
    - **解析轨**：每个 JSON 逐条转表 → `08-解析/sources/<名>.json.md`（书源/TTS 列 名称+网址+分组+启用；净化规则列正则；主题单对象列字段值；zip 解包内 `readConfig.json` 列字段）→ **体积暴降**（20MB 原件 → 303KB 文档），全部 <512KB **零分片**。
    - **原版轨**：`type=attachment` 上传全部原件（`upload_attach`，MIME 按扩展名，大文件 timeout 拉到 300s + 5s 节流）→ 根级 `01-原版附件.md` 表格列 分类/名称/条数/📎原件/直链/`legado://` 一键导入。实测 20 文件（含 10.8MB / 6.9MB×2 / 20MB）全传成功，带 cookie `curl -L` 复拉 **md5 全对**。
    - **分类索引**：README 的 `<h2 id="id_N">` → `02-书源.md` … `07-在线朗读引擎.md`（名称/条数/来源网站/上游更新时间/直链/一键导入/原件）；`00-前言.md` 写来源（站点+仓库+commit+上游同步时间）、库结构、怎么用。
    - **不入库**：`CNAME` / `sources/cache.lock` / `.github/workflows/`（站点与 CI 产物）。
    - **三个坑**：① 同一文件被两条引用（「月下自酌」「纵横不败」都指 `856adf0e.json`）→ 附件按文件名去重、索引按条目各列一行；② **根级 TITLE 会排到根级 DOC 之前**（与老坑 29 相反）→ 一发 `appendNode action_mode=sibling, node_uuid=<TITLE>, target_uuid=<最后一个根级DOC>` 归位；③ 非 md（index.html）入库会包 ` ```html ` 包围且**吃掉首部换行** → 回读比对按 `"```html\n\n" + src.lstrip("\n") + "\n```"` 算（差 1 字符不是丢内容）。
    - 实测：32 节点（2 目录 / 30 文档）、toc-md **PUT 0.5s**、四查全绿（全路径唯一 / 幽灵 0 / 根级序一致 / 30 篇逐篇回读 0 差 0 空、含 20 个附件 md5 抽验）；库 id 84711589。可复用脚本：`examples/legado-sources/`（build.py 四模式：prep/upload/all）。
    - **第 9 版重导（2026-11-23 @ 87483d9，库 85942195，31 节点）**：账本 commit 已漂（compare 对 ff5b1704 返回 `diverged`，ahead 1 / behind 1）→ 只能整库重导、旧库 85495180 保留对账。解析单轨 29 文件 805,614 字节（无分片，最大 `b778fe6b.json.md` 307KB；sources 21 文件 46.5MB）。toc-md 全量 **35s**（目录2/文档23/失败0）→ 目录树 31 行 1232B PUT 0.7s、结构缺失 0 PASS；**根级 TITLE `08-解析` 又排到根级 DOC 之前（本库第 5 次复现，属常态）** → 一发 `appendNode action_mode=sibling` 归位；六查全绿（TOC 31==本地 31 / 全路径唯一 / 对账 0 / 幽灵 0 docs29==TOC DOC29 / 回读 28 ✅ + index.html 1 处围栏已知差 / 异常 0），4 处图全是 shields.io 徽章外链、CDN 引用 0 无需上传。⚠️ **建库前踩到分组 id 漂移**：旧文档写的「开源项目 57018723」已被老板改成「AI / 大模型」，照抄报 `HTTP 400 找不到对应的知识库分组`；当天「开源项目/文档移植」= **57939054**（详见 `api-notes.md`「知识库分组（stack）：id 会漂移」）。
    - **第 11 版重导（2026-11-29 @ 71b1a2b3，库 86178639，31 节点）**：上游 release 分支当天 12:45 的 `Add sync changes`（github-actions 机器人），与账本 `5c3b240` 仍是 **diverged**（ahead 1 / behind 1）→ 整库重导，旧库 86176309 保留对账。口径默认档不变：`examples/legado-sources/build.py` 单模式直跑（`LEGADO_ROOT/LEGADO_SRC/LEGADO_OUT/LEGADO_COMMIT` 四个环境变量，`LEGADO_SRC` 必带 `legado-` 前缀）。源取 `https://codeload.github.com/aoaostar/legado/tar.gz/71b1a2b3`（7.1MB 包 / 47MB 解压；无需 `prep`，因为这是资源索引库不是代码库）。产出 29 文件零分片（最大 `b778fe6b.json.md` 307KB）。toc-md：31 节点 34s → 31 行/1232B 一次 PUT **0.8s** → 结构 PASS。**根级 TITLE `08-解析` 第 7 次排到根级 DOC 前** → `appendNode action_mode=sibling, node_uuid=TITLE, target_uuid=<07-在线朗读引擎.md>` 一发归位。六查全绿：本地 29==DOC 29 / 单文档映射 29 / 分片 0 / 全路径唯一 True / 对账错位 0 / 幽灵 0 / 回读 29/29 MATCH 异常 0 / CDN 图引用 0（4 处 shields.io 外链）。**新增两条可复用结论**：① 资源库不需要 `yuque_repo_import.py prep`（那是给代码库硬同步 git 镜像的），直接 `curl codeload/tar.gz/<sha>` + `tar -xzf` 更快更省；② 账本 `last-imported.json` 手改条目**不要按行号替换块**——该文件是 `indent=2` 的 JSON，块的结尾是 `  },` 而脚本若匹配到嵌套 `books` 对象的 `  }` 就会截断。正确做法：`git show HEAD:last-imported.json` → `json.loads` → 改单个键 → `json.dumps(indent=2, ensure_ascii=False)` → `open(..., newline='')` 写出，diff 稳定为 5 增 5 删。
    - **根级 TITLE / DOC 顺序（toc-md 常态）**：`PUT /repos/{id} {toc}` 把根级 **TITLE（目录）排在根级 DOC（松散文件）之前**。仓库根同时有目录与文件且**语义无要求**时（如 deepwrite：`.agents`/`apps`/`docs`/`packages`/`tools` + `package.json`/`LICENSE`…）这是**正常态、不必强行归位**（deepwrite 历史 ×4 库都是这个态）；只有「`00-前言.md` 必须排最前」这类**语义要求**才发 `prependNode/action_mode=sibling` 归位（且一次只能挪一个，多个要写循环）。
    - **桌面/打包类图标走占位，别指望 CDN**：`*.ico` 不在 `IMAGE_EXTS` → 落到二进制占位（`<!-- 二进制文件 … -->`）；`png/jpg` 类未引用资源会被 `upload_image` 传成 **CDN 占位文档**（`![名](cdn.nlark.com/…)`）。验收时这两者都不该算「异常」，按对应期望值比。

**坑 45（md 图片路径里的「成对括号」被截断 → 整条漏传，2026-10-20 Anduin2017/HowToCook @ f6da4528 实踩，v1.3.85 已修）**：`yuque_rewrite_images.py` 的 `MD_RE` 原写 `(!\[[^\]]*\]\()([^)]+)(\))`——**path 用 `[^)]+` 会在第一个 `)` 处停**，于是 `![石凉粉(冰粉)成品1](./石凉粉(冰粉)成品1.jpg)` 只截到 `./石凉粉(冰粉` → 判成「本地缺失」，图不传、正文留相对路径 = 裂图（本次 4 处：`石凉粉(冰粉)成品1/2.jpg`、`血浆鸭(特辣)/(微辣).jpg`；dry-run 会如实报「本地缺失 N」，别当噪音跳过）。
    - **修法**：path 改为允许**一层成对括号** `((?:[^()]|\([^()]*\))*)`；补单测 3 项（带括号路径 / 带括号+title / 带括号后缀说明）→ `scripts/test_rewrite_images_re.py` 现 12 项全绿。
    - **通用坑**：中文菜谱/图纸类仓库的文件名爱用括号（`石凉粉(冰粉)`、`血浆鸭(特辣)`），md 图片正则、链接提取一律要按「成对括号」写，别用 `[^)]+`。

**复用记录：Anduin2017/HowToCook（2026-10-20 @ f6da4528，库 84776562，622 节点）**
    - 默认分支 **master**（不是 main）；仓库形态：`dishes/<分类>/<菜名>/<菜名>.md` + **同目录配图**、`tips/`（技巧与 `learn/images/*.svg`）、根级 README/LICENSE/package.json/CI 配置。
    - **这是硬规则 10（图片目录别进导入根）在「配图与文档同目录」场景的落地样板**：358 张图（212 jpg / 96 jpeg / 42 png / 3 webp / 3 svg / 2 JPG）**全传 CDN + 重写 350 处引用 + 连图带目录删干净**（`find -iname '*.jpg' … -delete` + `find -type d -empty -delete`）→ 622 节点（216 目录 / 406 文档），文档数是「md + README/LICENSE/json/CI 文件」的真实数量。
    - **旧口径的代价（对照）**：上一版 743d7f46（库 84598602）把图片当文件导 → **760 篇里有 355 个 word_count=0 的空壳图片节点**，且正文 `![](./改刀.jpg)` 全是裂图。重导后 `word_count 0 篇 = 0`。
    - **8 张孤儿图**（`dishes/aquatic/葱油桂鱼/*.jpg`、`土豆炖排骨/*`、`青椒土豆炒肉/*`、`炒凉粉成品.jpg` 等，无任何 md 引用）直接随删除走，不建节点（上游自己漏引）。
    - 收尾：`--toc-md` PUT 4.5s 结构 PASS；**根级顺序天然正确**（TITLE 目录在前、DOC 文件在后，合老板 Windows 规则，无需归位——与 legado 那次「TITLE 反在 DOC 后」相反，取决于仓库根有没有目录）。

**复用记录：Anduin2017/HowToCook（2026-10-21 @ 0e106eea，库 84817850，622 节点；第 5 版）**
    - 复跑同 SOP 无新坑：master @ **0e106eea**（2026-10-20 18:07）距上版 f6da4528 仅 **2 commit / 只动 README.md**（+衍生作品、CI 自动修），节点数不变 622。
    - 配图重传：**350 唯一 URL / 353 处引用重写 / 12 外链跳过 / 0 缺失**（`--throttle 5`，约 30 分钟，0 失败 0 限流）；含带括号文件名（`石凉粉(冰粉)成品1.jpg`）与带全角冒号标题（`step①：准备米粉.jpg`）均正常（坑 45 已修）。上传后 `find -iname '*.jpg'…-delete` + 空目录删除 → 622 节点。
    - 收尾 `--toc-md` 目录树 622 行 / 23KB **PUT 3.4s**、结构核对 PASS；根级顺序天然正确（TITLE 3 在前 / DOC 8 在后）。五查全绿：TOC 622 == 本地 622、全路径唯一 True、缺失 0、对账错位 0、幽灵 0（docs 406 == TOC DOC 406）、**406 篇逐篇回读 word_count 全 >0 / 二进制占位 0**（唯一命中「本地图片引用」的是 `.github/manual_lint.js` 里的代码注释，非正文引用，属正常）。旧库 84776562 保留。

**坑 46（toc-md 整树 PUT 的 30s 读超时在接近 5000 节点的库上会挂，2026-10-20 morluto/rea @ 58d6043 实踩，v1.3.87 已修）**：`api()` 里所有请求写死 `timeout=30`，而 `PUT /repos/{id}` 设整树目录是**服务端重排操作**——耗时随节点数线性涨：4425 节点实测 22s、3917 行 21.6s（都卡在 30s 内，没暴露），本次 **4984 行 / 251KB 实测 35.4s** → 每次都 30s 超时，4 次重试全挂，`--toc-md` 收尾报 `fail: PUT toc 失败: TimeoutError: The read operation timed out`。
    - **有个坑中坑**：客户端超时**不代表服务端没执行**——实测超时后 GET `/toc` 一看，**整棵树其实已经写进去了**（4984 节点全对）。所以别急着重导正文：补跑一次 `--toc-md`（全 skip → 只拼树 + 再 PUT + 回读回填 uuid + 结构核对）即可，正文零损失。
    - **修法**：`api(...)` 加 `timeout=30` 形参（默认不变），**整树 PUT 那处单独传 `timeout=300`**；其余接口维持 30s。别全局调大——普通 CRUD 卡 5 分钟没意义。
    - **经验值**：节点数 → 整树 PUT 时长 ≈ 节点数/140 秒（4600 节点 ≈ 33s）。超 4000 节点就该预期 >30s。

**复用记录：morluto/rea（2026-10-20 @ 58d6043，库 84779255，4984 节点）**
    - 默认分支 main；**上游就是本机 REA 逆向环境（skill v41 + MCP + Ghidra 12.1.4）的源仓库**，俗称「用 agent 逆向一切」。
    - 距上版 9e259f87c（库 84713190）**83 commit / 300+ 文件变动**（src 168、docs 77、scripts 39）；本地节点从 4703 涨到 5026 → **首次触发「单库超 5000」**。
    - **口径决策（老板 10-20 拍板）**：不强拆库、不剔语言目录，**剔 `.github/`**（44 文件 / 8 目录 = CI workflow ×40 + issue 模板 + PR 模板 + action 定义，纯脚手架，正合硬规则 23）→ 4962 节点（380 目录 / 4582 文件）单库落地。**排 `.github` 前后实测 5031 → 4979（+分片）**。
    - 配图：仓库共 10 张图，**只有 4 张被 md 引用**（`docs/assets/{discord.svg,rea-hopper-analysis.png,rea-showcases.png}` + `website/public/assets/figures/rea-investigation-flow.svg`）→ 传 CDN；其余 6 张（favicon/social-card/4 张 figures svg）**无引用不传**，连图目录一起删。**两类引用都要改**：85 处 markdown 图片语法（脚本吃）+ **21 处「查看大图」普通链接**（脚本不吃，一条 `re.sub` 改到同一张图的 CDN URL，同坑 29）。
    - **`licenses/dinosaur.txt` 必须保留**（Chromium/BSD 许可文本，被 `licenses/README.md` / `THIRD_PARTY_NOTICES.md` 引用）——它在 `website/public/assets/licenses/` 里，**`rm -rf` 整个 assets 会误伤**（同坑 29 第②条）。做法：只删图片文件 + 空目录，非图片全留。
    - **submodule 空目录别删**：`third_party/{binwalk,jadx-headless-mcp,unblob,ghidra-nativeaot,wakaru}` 是 git submodule，fresh clone 里是空目录，`find -type d -empty -delete` 会顺手清掉 5 个节点（它们在上版库里是正常 TITLE 节点）→ 删空目录后要按 `.gitmodules` 补回来。
    - 四查：TOC 4984 == 本地 4962 + 22 分片；对账错位 0；幽灵 0（docs total 4604 == TOC DOC 4604）；深层 3 篇 word_count>0 + 4 张 CDN 图 200 + **分片内容 21/21 逐字符相等**（含 20 个 `website/locales/*/messages.po`，行边界切分）。
    - 计时：14:09 起建文档 → 15:14:42 建完（4582 篇 / 65 分钟，~70 篇/分）；收尾 PUT 35.4s（超时补跑）。旧库 84713190（9e259f87c）按旧库保留口径不动。

**坑 47（单库超 5000 的实拆法：按语义拆 2 库 + 描述互指，2026-10-21 morluto/rea d0067ba 首次实锤）**：上版 4979 刚好卡进单库，本版 +151 commit 后 **5270 节点，剔 .github 也塞不下** → 硬规则 9 真正落地。老板拍板的拆法（方案 A，最省心的拆法）：
    - **主库保留全部，只把最大的一块脚手架性质的目录挪出去**（本次挪 `tests/`）：`rea（d0067ba）`= 除 `tests/` 外全部 3621 节点；`rea-tests（d0067ba）`= `tests/` 1649 节点。**比「按代码/资料二分」更好**——主库仍是完整可读的项目本体，副库命名也天然合 `项目名-<顶层目录>（commit）`。
    - **描述必须互指对方库的完整 URL**（老板明确要求）：`… ｜ 测试套件另见 https://www.yuque.com/<login>/<slug> ｜ 导入 <日期>`——两库都写，别只写一边。注意算进 ~250 字上限（坑 39）。
    - 实施：`cp -al`（硬链接复制，不占空间）把 clean_dir 拆成两个导入根 → 各自 `--toc-md` 独立导入；`img_map` 里已是**绝对 CDN URL**，所以先重写图、后拆树，跨库引用不断。
    - 本次实测：A 3621 → TOC 3643（+22 分片）、B 1649 → TOC 1649；两库描述互指后 `create-book` 均一次成功。

**坑 48（并行导入是安全的，瓶颈不在 QPS 在「账号级 5000 请求/小时」，2026-10-21 实捶）**：老板提醒点破——**v2 API 限流是 100 QPS + 每小时 5000 次（同账号所有 Token 共享）**，低 QPS 的是 Web API（cookie），而 **toc-md 模式全程只走 v2**（附件上传才用 cookie，且已提前做完）。于是两库可以并行跑：实测并行合速 **~2.4 节点/秒**（单库约 1.2），A 3621 节点 09:42→10:27、B 1649 节点 09:42→10:03，比串行省 ~25 分钟，**0 失败、无 429**。
    - **红线算法**：一次导入的请求数 ≈ 文件数（目录不耗请求，分片各算 1）。本次 A 3345 文件 + B 1537 = **~4900 次，恰好卡在 5000/小时边缘** → 再大就得串行，或跨小时错峰起跑。
    - 并行前要**把原串行链的「第二个库」掐掉**（否则 A 跑完会再起一遍 B，两个进程写同一账本 → 账本打架）。做法：直接 `kill -9` 包装 shell + python，A 靠账本断点续传（本次已记账 268 节点，重启后自动 skip）。

**坑 49（toc-md 模式同样会留幽灵 doc，来源有两个，2026-10-21 实捶）**：验收「幽灵 0」不能只跑 reconcile——本次 A/B **各多出 1 个不在 TOC 里的 doc 本体**：
    - ① **杀进程残留**：断点那一刻 `POST /docs` 已成功、但 `progress.json` 还没落盘就 `kill -9`（A 的 `wasm-interface.txt`，created_at 正好是 kill 的那一秒）。
    - ② **重试双写**：创建响应超时/异常 → 脚本重试 → 服务端其实已建好（B 的 `jsonOutput.test.ts`，高负载下重试产生）。
    - **抓法**：逐页拉 `GET /repos/{id}/docs` 取全部 doc_id，与 TOC 的 DOC doc_id 集合求差；**别只看 `meta.total` 数字**——数字对不上时得知道是哪个。现成脚本：`scripts/yuque_check_ghosts.py --book <id>`（退出码 0/1，已成为验收第 5 查；`--delete` 自动删+回查 404）。
      ⚠️ `--toc` 参数吃**原始 API 响应**（`{"data":[…]}`）；自己 dump 出来的裸数组以前会 `TypeError: list indices must be integers`（2026-10-21 实踩）→ v1.3.92 起两种形状都兼容，不传 `--toc` 则由脚本现拉。
    - **收法**：`DELETE /repos/{id}/docs/{id}`（本次两个都 200），**回查 `GET …/docs/{id}` 应为 404**，再复核 `meta.total == TOC DOC`。删前先确认同名文件在 TOC 里**已有一份**（避免误删真身，同坑 10）——脚本会自动打印 TOC 同名 doc_id 供确认。

**坑 50（PDF 抽章混入 C0/NUL 控制符 → 整篇正文被判成二进制写成占位，2026-10-21 两本 LLM 书实捶）**：把「书 PDF + 课件 + 代码」型仓库做**双轨导入**（PDF 抽成逐章文档 + 原件挂附件）时，PyMuPDF 抽出的正文里会混进**公式/字体的渲染残渣**（`\x00` 开头、`\x00\x01` 等 C0 控制符）。这些控制符落进 md 后，导入器的二进制检测（`"\x00" in text` → binary）会把这**整篇**判成二进制 → 正文写成 `<!-- 二进制文件 0 MB, 跳过内容导入 -->` 占位、`word_count=0`，**结构类验收（节点数/全路径/对账/幽灵）全绿也拦不住**（同族事故见坑 36 GBK）。
   - **本次规模**：RUC《大语言模型》15 章中 **3 章中招**（第八/十/十二章，NUL 1~3 个）；fudan《大规模语言模型》12 章中 **2 章中招**（第五/六章）。
   - **根因修法（写在抽取器里，别事后补）**：抽出的文本先剥 C0 控制符再落盘 —— `re.sub(r"[\x00-\x08\x0b\x0c\x0e-\x1f]", "", s)`（**保留 `\t\n\r`**）；落盘后再扫一遍兜底。
   - **事后修法**（已入库的）：剥控制符重写本地 md → `PUT /repos/{book}/docs/{slug}` 更新**已存在的 doc**（用账本里的 slug，**不要新建**，否则出幽灵）→ 复核 `word_count>0` + body 与本地**逐字符相等**。
   - **验收口径变更**：验收从「深层抽查 3 篇 word_count>0」升级为「**全库**逐篇 `word_count>0`（或 body 非占位）」（见 §二·7 第 6 查）——抽查必漏（中招是少数篇）。
   - 可复用脚本：`examples/llmbooks-dual-track/`（`build_lib.py`：抽章 + 剥控制符 + 附件/PPTX 文档预建 + 账本注入，`README.md` 含完整流程与验收）。

**坑 51（源仓库是「Windows 手写 md」：图引用四类脏，2026-10-22 scutan90/DeepLearning-500-questions 实捶）**：老书仓库（作者在 Windows 上边写边贴本地路径）的图片引用会同时出现四类脏，**只跑 `yuque_rewrite_images.py` 会漏掉一大批图（显示裂图）**：
   - ① **反斜杠**：`img\ch14\思维导图.png`（本次 16 处）
   - ② **盘符绝对路径**：`H:/<repo>/ch18_.../img/x.png`、`C:\Users\<用户名>\Desktop\x.png`（3 处）——文件其实就在 `img/` 里
   - ③ **URL 编码的中文名**：`img/ch7/DCGAN%E7%BB%93%E6%9E%84%E5%9B%BE.png`（5 处，`urllib.parse.unquote` 后就是磁盘上的 `DCGAN结构图.png`）
   - ④ **文件名带空格**：`img/ch8/Mask R-CNN-01.png`、`img/ch7/lsgan loss compare.png`（5 处）——`yuque_rewrite_images.py` 为吃 `![alt](path "title")` 做了 `raw.split(None, 1)`，**会把带空格路径截断**（`img/ch8/Mask`）→ 判「本地缺失」整条漏传
   - **治前 3 类**：`fix_refs.py`（`examples/deeplearning-500-questions/`）就地修——候选顺序「原样 → `\`→`/` → `unquote` → 组合」都不中时，再按 **basename 在全树反查**（唯一命中才替换；多命中且恰有一个在本 md 子树内才用），本次修 21 处
   - **治第 4 类**：`upload_space_imgs.py` 单独扫「本地存在且路径含空格」的引用 → `upload_image` 传 CDN → 替换成 https（主脚本随后自动跳过），本次 5 张
   - **别急着改主脚本**：`split(None,1)` 是给 `"title"` 用的，改坏了会连累所有带 title 的引用；用外挂旁路最省事
   - **顺带**：修完后**必然还剩一批「真缺失」**（本次 14 处：ch08 `CBNet-1..8`/`mmdetection.png`、ch09 `9.10.5-1..5`）——上游改图名没更文，**修不了、别找**，原样留裂图并在报告里说明
   - 完整流程 + 三个可复用脚本（`fix_refs.py` / `upload_space_imgs.py` / `fix_root_order.py`）：`examples/deeplearning-500-questions/`

**坑 55（Sphinx/reST 书稿：`literalinclude` 静默丢代码 + 首节提升压平大纲 + 块间无空行，2026-10-22 me115/design_patterns《图说设计模式》实战，v1.3.108 已修）**：Sphinx 工程（`conf.py`/`index.rst`/`Makefile`）用 `yuque_rst_convert.py` 转换时，三处会静默失真：
   - ① **`.. literalinclude:: /code/X/main.cpp` 被 docutils 整条丢弃**（那是 Sphinx 扩展指令，docutils 不认 → report_level 压住系统消息，正文里「代码分析」节的代码**全没了**，四查全绿也拦不住）。修法：转换前展开成 `.. code:: <lang>`（**docutils 核心自带 code 指令**）——路径 `/` 开头 = Sphinx srcdir（`--srcdir`，默认同 `--src`）、否则相对当前 rst 目录；语言取 `:language:` 选项、否则按扩展名映射；**代码里含 `<`/`&` 由 docutils 转义、剥标签后 `h.unescape` 还原**，与源文件逐字符等（tab 会按 docutils 规则展开，站点同样）。
   - ② **`doctitle_xform` 默认把首节提升为文档标题** → 剩余节全被渲成 `h1`，语雀大纲**扁平**（13 个 h1 并列）。修法：`settings_overrides["doctitle_xform"]=False`，恢复自然层级（章 h1 / 节 h2 / 小节 h3）。
   - ③ **块级元素用单 `\n` 拼接** → 相邻两段 `<p>` 在 markdown 里**并成一段**。修法：块收成 `(kind, text)`，按类型 join（**同类 `li`/表格行/引用行/`dt`-`dd` 用 `\n`，其余 `\n\n`**）。顺带把 `.. contents:: 目录` 整条剥掉（本地大纲与语雀侧边大纲重复）。
   - 另有：**`pre` 围栏带语言**（从 `<pre class="code cpp literal-block">` 的 class 取）→ ` ```cpp `；`_static/` 图片是 Sphinx **绝对路径** `/_static/x.jpg` → 先按目标目录深度改相对（根 `_static/`、子目录 `../_static/`）再跑 rewrite + 删目录（同 linuxtools 的 `/_static/` 处理）。
   - **范围口径**：只导书稿正文（`index/read_uml/三个分类目录/readme`），脚手架（`conf.py`/`Makefile`/`make.bat`/`sphinx_rtd_theme/`/`.EAP`/`.vsd`）全剔；**`code/` 也不入库**——各章示例源码已由 literalinclude 内联进正文，且子目录是编译产物（84 个 `.o` + 16 个 `.exe`）。
   - ⚠️ 上游 rst 图名**大小写写错**（`State1.png`/`State2.png` vs 磁盘小写 `state1.png`/`state2.png`，站点同错 = 404）→ 拷图按**大小写不敏感**解析真身。
   - 可复用脚本：`examples/design-patterns/`（`build_lib.py` 建中文树 + `fix_root_order.py` 根级 DOC 归位）。实测 25 节点（3 目录/22 文档）、69 图传 CDN、toc-md PUT 0.9s、六查全绿 + 22 篇逐篇回读 0 差；库 84861785。

**复用记录：ecomfe/spec（2026-10-22 @ 18a2da2，库 84864088，12 节点）**
    - 百度 ecomfe 前端团队「编码规范」合集（4598★），仓库形态极简、无脚手架：根级 12 篇 md（README + chart/javascript/es-next/html/css/less/e-json/module/package/directory/react）+ `chart/` 目录**纯配图**（23 张，全部被 `chart.md` 引用）。
    - **`chart/` 是「配图目录」不是「子文档目录」**——硬规则 10 落地：23 张图先 `yuque_rewrite_images.py` 传 CDN（23 处引用重写 / 0 缺失）→ `rm -rf chart/`；`chart.md` 本就是根级文档，无需重建树。收尾 12 节点（0 目录 / 12 文档，扁平）。
    - `.gitattributes`（16B 仓库配置）**不入库**（仓库脚手架，同硬规则 23）。
    - ⚠️ **正文里的「示例代码」图片引用别当裂图**：`html-style-guide.md` 有 2 处 `<img src="image.png">`（演示 HTML 写法的代码片段，磁盘无实体）→ rewrite 脚本如实报「本地缺失 2」，**属预期、原样保留**（同坑 29 第②条思路：先判断是不是真配图再决定处理）。
    - 实测：toc-md 目录树 12 行 / 455B **PUT 0.4s**、结构核对 PASS、0 失败；六查全绿（TOC 12 == 本地 12、全路径唯一、对账 0、幽灵 0、12 篇逐篇回读逐字符相等、word_count 12/12 >0）；抽 3 张 CDN 图 200。库名按仓库名口径「spec（18a2da2）」。

**复用记录：lf201014/STS2_MarisaMod（2026-10-23 @ 186005c，库 84896891，964 节点；本仓第 4 版）**
    - 杀戮尖塔2「魔理沙」Mod（Godot 4 + C#）。历史三版：84301043（10-07 全仓库 958 节点，无描述+随机 slug）、84355418（10-09）、84555533（10-14 @ 2ced719，963 节点，slug `sts2_marisamod-2ced719`）。
    - **Godot 工程的「全仓库口径」= 连 `.import`（208）/`.uid`（184）/`windows/` 构建产物（DLL/lib/exp + 6 个 `~*.TMP` 链接器残渣）/`marisamod.pck`（21MB）一起导**——与本仓历史三版完全一致，别自作主张剔元数据。
    - **图不需要手工 rewrite**：仓库里只有 1 篇 md（README，无图引用），199 张图全靠 `.tscn`/`.tres` 的 res:// 路径引用 → 直接交给 tree_import 的二进制分支自动传 CDN（`![name](cdn)` 嵌文档），**别跑 `yuque_rewrite_images.py`（一条都匹配不上）**。`icon.svg` 是文本走代码围栏（svg 只在「被判二进制」时才走 CDN 分支）。
    - 验收：`word_count==0` 会有 220 篇（199 图 + 21 二进制占位），**这是预期不是事故**——别按「全库 word_count>0」硬卡；卡的是「文本篇 word_count>0」（本次 679/679）。
    - 增量重导很快：HEAD 距上版只 1 commit/11 文件时，prep+导 964 节点 ~11 分钟（图传 CDN 占一半时间），toc-md PUT 6.9s。
    - 顺带：`git clone --depth 1` 后想核「上版到本版改了啥」→ `curl api.github.com/repos/<o>/<r>/compare/<old>...<new>`（比翻本地强，沙箱无 GitHub 登录也能用）。
    - **第 5 版（2026-10-24 @ 000c33f，库 84926176，964 节点，slug `sts2-marisamod-000c33f`）**：HEAD 距 186005c 仅 1 commit / 3 文件（`Scripts/Cards/Colorless/TabooSpark.cs` 改 `ExtraHoverTips`→`HoverTipFactory.FromPower<HoukaiPower>()` + 加 `CardKeyword.Exhaust`；`marisamod/localization/{eng,zhs}/powers.json` 文案）→ **无文件增删 → 节点数 964 不变**（与上版同数，prep 后 clean 目录文件集 `set` 完全相同，可用 python 比对 file set 替代缺失的 `diff`）。全流程复用零改动：图 199/199 自动 CDN（cookie 就绪）、toc-md 目录树 964 行 47.6KB 一次 PUT **5.9s**、结构核对 PASS、对账 0 错位、幽灵 0（docs 899 == TOC DOC 899）、**679 篇文本逐篇回读 0 真实差异**（199 处 `placeholder body diff` = 199 张 CDN 图的占位↔CDN 差异，**预期、与上版一致**）、word_count 220 篇 0 同为预期。已验证 3 个改动文件的语雀正文含新 commit 的差异字符串（`FromPower<HoukaiPower>` / `禁忌火花` / `虹彩星云`）。
    - **第 6 版（2026-11-29 @ 7b3565ab，库 86176648，986 节点，slug `sts2_marisamod-7b3565ab`）**：上游 3 次合并（3980f943 / 7945a10a PR#22 / 7b3565ab PR#23），compare 59 文件 / +2-2（新增 `marisamod/localization/{eng,zhs}/ancients.json`、删 `Scripts/Nodes/MehCreatureVisual.cs` + 其 `.uid`）→ 文件集不变、节点数仍 986。**大小写冲突这次在导入期一步到位**：拷 `scripts/yuque_tree_import.py` 到 tmp 打两处补丁（`build_toc_md` 目录标题把 `__lower_scripts__` 显示为 `scripts`；`expected_paths(absdir, relprefix, disp_prefix)` 按展示名拼 want、按真实路径查 prog）→ 一次 toc-md PUT 出来的目录树就是 `scripts` 与 `Scripts` 并存，**省掉上版「先导入再 rename 7 个 TITLE + 重 PUT」那一轮**。实测：986 行 / 48898B、PUT 6.2s、结构核对 PASS、0 失败；六查全绿（TOC 986 = 921 DOC + 65 TITLE、映射 921/921、对账 0、幽灵 0、227 篇 word_count=0 全为图/二进制占位、694 篇文本回读逐字符相等）；图 206 张自动 CDN（上版 199，多的来自新 commit）。坑：`--toc-md` 建库时没带 `YUQUE_TOKEN_FILE` 会报「找不到语雀 token」（cookie 只管图片上传）。**回读别用官方 `yuque_verify_readback.py`**：它构造的期望正文不含代码围栏，二进制/代码文档会成片误报 `~ diff 行 2`、`❌ .uid diff 3`；要按 `fmt_content` 规则构造期望 + CRLF 归一，才得到 0 差异。

**复用记录：mewcodex/AutoAnthony（2026-11-29 @ bf5976f，库 86177299，325 节点）**
    - 杀戮尖塔2 卡牌生成/改造模组（C#）。历史库：84896736（78e6c9d，2026-10-23）、85882860（705dd61，2026-11-20）均保留；本版 bf5976f = Release 0.3.170（支持 STS2 v114 + 刷新原生卡牌目录），compare 43 文件 / +2999-1994（新增 6 文件 3 目录）。
    - **全仓库口径照旧**（.slnx/.csproj/audits/构建脚本一起导）：325 节点 = 41 目录 / 284 文件；4 个 >512KB JSON 自动分片 → 线上 291 DOC / 332 TOC。`catalog_recipes.json` 特别：`_split_json_list` 重排后 566 条目仅 491,894 字符 < 524,288 → **重排成单段**（本地 594,087 字节），别按字节比，`json.loads` 后逐条比即可。
    - 图片只有 `ChaosMode/assets/mod_image.png`（178.9KB），README.md:5 / README.zh-CN.md:5 两处引用 → `yuque_rewrite_images.py` 1 条 img_map 重写；该图文档 word_count=0 属二进制占位（预期）。`audits/.../0.3.5_pre_component_api.json.gz` 同样 0（预期）。
    - ⚠️ **建库前必查分组 id**：旧文档写的「开源项目 57018723」已失效，本次 `create-book --stack-id 57018723` 直接 `HTTP 400 找不到对应的知识库分组`；`GET https://www.yuque.com/api/mine/book_stacks` 实测「开源项目/文档移植」= **57939054**（10 组全表见 `references/api-notes.md`）。
    - ⚠️ **回读口径**（自建 `readback4.py`）：语雀 body 会裁掉文末换行（本地 `\n` 结尾 → got 少 1 字符）、.json 数组被重排缩进；官方 `yuque_verify_readback.py` 会把这两类当差异 → 期望按「单段文本比对 + 尾换行 rstrip 归一 + JSON 解析对比 + 多分片交 `yuque_verify_shards.py`」。本次 279/279 相等（json-equiv 1）、3 分片文件另验、2 二进制跳过、0 差异。
    - 网络：`git clone https://github.com/...` 报 `Failed to connect to github.com:443` → 用 codeload 直下 tar：`https://codeload.github.com/<o>/<r>/tar.gz/refs/heads/main`（本次 2,107,754B）。
    - 实测：tar 解包 → clean 拷树 → 建库 → toc-md 一次导入 13:41–13:48（325 节点，仅 1 图），PUT 2.3s、结构核对 PASS、0 失败。

**坑 58（未完成译本：官方站侧栏 = 发布层，仓库里的「标题-only 空壳」未发布 → 剔空壳，2026-10-23 waylau/Gradle-2-User-Guide 实战）**：纯 GitBook 源仓库（`README.md` + `SUMMARY.md` + 扁平 `Chapter NN. xxx.md`）可能是**烂尾译本**——本次磁盘 73 个 md，但 66 章里只有 `Chapter 01–23` 有正文，`Chapter 24–66`（43 个）+ `Appendix A/B/C`（3 个）全是**标题-only 空壳**（~70B = 一行标题 + `===` 下划线 + 一个空格）。
- **判据（两个一起用）**：① 官方站（`https://<user>.gitbooks.io/<book>/`）侧栏 `li.chapter[data-path]` = **实际发布的书页清单**（本次 24 页 = index + ch01-23 + 附录E）——**空壳文件站上根本不发布**（SUMMARY.md 也只列了这 24 条，二者一致）；② `wc -c` 全量扫各章，量出空壳（阈值 ~150B）。
- **口径**：导入根 = **官方站发布层 ∪「有正文的孤儿」**。本次 = `README.md` + `Chapter 01–23` + `Appendix E`（站上发布）+ `Appendix D`（5.1KB 有正文但站上未发布 → 按「内容不丢」纳入）= **26 篇**；**剔掉** 46 个标题-only 空壳 + `SUMMARY.md`（= 目录本身，非书页；站上 index 才是首页）+ `.gitignore`（脚手架，硬规则 23）。**收尾主动向老板报残缺度**（本次报「译本只到 23 章 + 附录 D/E」）。
- **其他**：扁平 GitBook 源**无层级**（SUMMARY 全是同级 `* [..]`）→ 直接平铺、0 目录节点；本次图 24 处**全是外链**（`99btgc01.info` 死域名 + gradle logo CDN）→ **0 本地图**，不传 CDN、原样保留（同坑 36 的「死外链原样留」）。
- **实测**：26 节点（0 目录 / 26 文档）；toc-md 目录树 26 行 / 1930B **PUT 0.9s**、结构核对 PASS、0 失败；六查全绿（TOC 26==本地 26、全路径唯一 True、对账 0、幽灵 0、**26 篇 word_count 全 >0**、逐篇回读 **26/26 逐字符相等**）；库 **84898523**（slug `gradle-2-user-guide-45947642`）。⚠️ 全程直接 `--toc-md` 全量跑，**别配 `--test 6`**（本文件坑 26）。

**复用记录：waylau/Gradle-2-User-Guide（2026-10-23 @ 45947642，库 84898523，26 节点）**
    - 纯 GitBook 源《Gradle 2 用户指南》中文译本（waylau，2017-01-26 `add v 3` 后停更）。扁平结构，无子目录、无本地图。
    - 口径见上文坑 58（发布层 24 页 + 孤儿 `Appendix D`；剔 46 个标题-only 空壳 + `SUMMARY.md` + `.gitignore`）。
    - 与 waylau 同族书对照：`waylau/gradle-3-user-guide`（README 里提及）如老板要可同法导。

**坑 68（单文件链接导航仓库：README 即全部正文，按 `##` 拆篇 + 头尾 setext 块并入说明，2026-10-27 FX-Max/Point-of-Android 实战）**：仓库可能**只有一个 `README.md`**（本例 33 个文件里 32 个在 `.git`、工作树只有 1 个 6.8KB/199 行的 README），内容是**分类外链精选清单**——`## 分类名` 下挂若干 `* [标题](外链)`，条目正文全在外部站点（CSDN/博客园等），仓库里**无书稿正文、无本地图片**。判据：`find . -path ./.git -prune -o -type f -print` 只出一个 `README.md`。
1. **口径 = 坑 41 姊妹（单篇长文型变体）**：**按 `##` 拆篇**（不整篇塞一篇）→ `00-说明.md`（来源 URL@commit + 原 README **头/尾 setext 块原文**）+ `NN-<分类名>.md`（两位序号）；全外链**不跑 rewrite**（无本地图），链接原样留（同坑 36「死外链原样留」）。
2. **头尾 setext 块处理**：README 常带 `Tips\n=` / `Main\n=` / `Epilogue\n=` / `Thanks\n=` 这类**无 `##` 的 setext 标题块**——它们不属于任何分类，**原文并入 `00-说明.md`**（别丢），正文分类段只留 `##` 之后的内容。
3. **⚠️ 实现坑 A：setext 标题的下划线可能只 1 个等号**（本例 `Epilogue\n=` / `Thanks\n=` 都是单 `=`）→ 正则切尾部必须写 `=+`，写 `===+` 会**匹配不到、尾部漏进最后一个分类段**。
4. **⚠️ 实现坑 B：拆出的文档里别留重复标题**——正文首行原是 `## <分类名>`，若文档名/内容里又加 `# <分类名>` 就重复（语雀端标题栏 + 正文 H1 双显）→ 剥掉正文里的 `## <分类名>` 行，只留内容。
5. **内容校验**：全外链仓库用**链接计数**做零丢失判据（本例源 52 条外链 ↔ 输出 52 条，说明文档里自带的来源 URL 会 +1，属预期）；无图 → 六查里「0 本地图」。
- **本例实测**：源仓库 `FX-Max/Point-of-Android` @ `34d325c`（2021-09-17 停更，单文件仓）；**15 节点**（0 目录 / 15 文档）；toc-md **PUT 0.4s**、结构核对 PASS、0 失败；六查全绿（TOC 15==本地 15、全路径唯一、对账 0、幽灵 0、word_count 15/15>0、逐篇回读 15/15 逐字符 0 差）；库 **85031439**（slug `point-of-android-34d325c`）。⚠️ move-stack 未过（cookie 写侧风控，见 api-notes）→ 先导内容后补分组。

**坑 69（LaTeX 书稿仓库：正文只吃 `latex_src/`，图反过来从成书 PDF 裁，2026-10-27 wuzhouhui/awk《AWK 程序设计语言》中文译本实战）**：仓库同时给了**中文成书 PDF + LaTeX 源**（`latex_src/` 里 `\chapter` 一文件一章 + `preamble.tex` 自定义宏）。
1. **口径选 LaTeX 不选 PDF 抽章**：代码块/表格靠 PDF 排版猜必丢缩进；本书 `awkcode` 483 个、`pattern` 语法框 44、`tabular` 20、`tabbing` 15、`exercise` 84、`summary` 框 7 —— 源里全是显式环境，转成 md 零歧义。PDF 只当**图的来源**。
2. **⭐ 图必须从 PDF 裁**：本书 6 个 `.eps` + 14 个 `tikzpicture`，**全部无 caption、无编号**（不在 `\caption` 里，也没有「图 N.M」可锚）。做法 `examples/awk-latex-book/crop_pdf_fig.py`：`page.get_drawings()` 取矢量路径 → 按 gap≈20pt 聚簇 → 以簇为骨架**吞并邻近文本行**（只吞 x 范围与簇重叠的，否则整页正文会被吞进来）→ `get_pixmap(clip=…)` 300dpi 出 PNG。锚点 = **图后面那段正文的首句**（纯中文 8–12 字），图在页首时 `mode=before` 自动回退上一页页尾；裁完必须逐张过一遍 vision 复核（本次 18 张，第 18 张底部多带了一行正文 → 用 `--clip` 手工收边）。
3. **`%` 注释必须晚于 verbatim 剥离**：awk 正文里满地 `printf("%s\n")` 与 `\verb'"%.6g"'`，先 `strip_comments` 会把 `"`/`%` 之后整行吃掉（首版代码块全废）。顺序 = `protect_verbatim()`（`awkcode/verbatim/lstlisting` + `\verb` → `\x02N\x02` 占位）→ 剥注释 → 还原。
4. **`\verb` 结束符要配平**：`\\verb\W[^\n]*?\W` 会在 `\verb'"%.6g"'` 的第二个 `"` 收尾，剩下 `%.6g` 触发注释截断 → 表格整行被吞（`OFMT` 一行的说明变成 `\texttt{OFS}...` 乱码）。正确：`\\verb\\*?(.)(?:(?!\1).)*?\1`。
5. **`figure` 环境在本书里 12 处全是「表」**（`\captionsetup{type=table}` + `\caption`）→ 渲染成 `**表 N.M 标题**` + 表体；`\begin{figure}[ht]` 的 `[ht]` 属 body 开头要剥，否则漏成正文一行。
6. **`tabular` 切分算式**：分隔符判断放在「反斜杠转义」分支**之前** + 花括号深度为 0；`\makecell{a \\ b}` 内的换行才不会被当成行分隔。**无 `\hline` 的表 = 无表头** → 造空表头 `| | |`，别拿首行数据当表头（`gsub/index/...` 那张表会变成首行加粗的假表头）。
7. **`tabbing` → 两列表**（`\>`/`\=` 切左右、`\hspace{*}` 清掉、单元格 2+ 空格收成一个）；`\marginpar{N}` 是**原书页码**（每页一个数字）→ 全删。
8. **`quote` 里含表格/代码块时别套 `> `**：围栏与表格会被 `>` 打散（本书附录 A 的「printf 格式转换」整块掉出引用）。检测到内含块级元素就直接透出。
9. **标题命令走「段落级标记」**：`\subsection{..}` → `@@H2@@…@@` 独立段落再交给行内渲染（直接 inline 输出 `## ` 会和整段正文黏成一行）。小节号按原书**不编号**（preamble `\CTEXsetup[number={}]{subsection}`）。
10. **编号两遍扫**：`\ref` 有前向引用（2.1 引用 2.4 的 `sec:output`）→ 第一遍按 `\section` / `figure+caption` / `begin{exercise}` 顺序扫出 `sec/tbl/exer` 映射（表与习题计数**按章重置**，转成 `表 N.M` / `习题 N.M`），第二遍渲染。章引用还原成中文数字「第一章～第八章」（PDF 实证 `\thechapter` 渲染为中文数字）。
11. **CJK 换行拼接**：源码硬换行按「两侧都 CJK 不补空格」接；`\patact` 这类宏自带首尾空格也靠这条压掉。代码块/表格单元格不动缩进。
12. **根级顺序**：toc-md 后根级 TITLE 会按 Unicode 字典序变成 `一 三 二 五 八 六 四`，根级 DOC 还会掉到 TITLE 后面 → 按目标顺序**逆序 prependNode 到首位**（本次 11 次 PUT）归位。
13. **附件（硬规则 12）**：本书中文 PDF 原件 1.3MB、体积可控 → 可作唯一附件（本次未建附件轨，正文已全量 Markdown）；`.djvu`（英文原版 3MB）与 `images/*.eps` 一律不上传。
- **本例实测**：源仓库 `wuzhouhui/awk` @ `787d83c`（2022-07-31 最后一更，8 章 + 前言 + 2 附录 + 索引全译）；**65 节点**（9 目录 / 56 文档）；toc-md 目录树 65 行 2744B **PUT 0.6s**、结构核对 PASS、0 失败；18 图全 CDN（0 缺失）；六查全绿（TOC 65==本地 65、56 条 DOC 路径唯一、对账 0 错位、幽灵 0、56 篇 word_count 全 >0 最小 111、逐篇回读 56/56 0 差）；库 **85035154**（slug `awk-787d83c`）。⚠️ move-stack 10 次重试恒 `200 {}`（cookie 写侧风控未恢复，连续 ≥1 天）→ 分组待补 stack 57018723。

**坑 70（Sphinx/readthedocs 站吃 `_sources/*.rst.txt`，2026-10-27 `awk.readthedocs.io` 实战）**：Sphinx 站正文最干净的源是 `_sources/<page>.rst.txt`（比抓 HTML 少 nav/sidebar），但 `yuque_rst_convert.py` 的 docutils 中间层会**吃掉行内字面量**——`<tt>` 无属性时正则 `<(code|tt)>[^>]*>` 多要一个 `>` 就不匹配，反引号错位导致丢字（awk 站 133 处）；另 `| ` 开头的**行块（line block）会被压成一行**（终端会话/模式摘要全糊）。纯 RST 小书直接自写薄转换器（章节/段落/字面块/行块/简单表/toctree 构造全集，行块用行尾双空格硬换行、无表头简单表造空表头）→ `examples/awk-youngsterxyf-site/build_lib.py`。

**坑 71（课程书稿仓库「Unit-N/Lesson-M.md」扁平结构，2026-10-27 `limingth/NCCL`《新概念C语言》实战）**：仓库无 SUMMARY/book.json/conf.py 任何脚手架，只有 `README.md`（全书大纲）+ `Unit-N/` 目录，每目录 `Lesson-M.md` 平铺 + `README.md` 当单元导读。转换要点：

1. **序号必须零填充**：原文件名 `Lesson-1.md`/`Lesson-10.md` 字典序 = 1,10,11,…,2 → 一律落成 `NN-<标题>.md`。
2. **标题取文件 H1，不取根 README 列表**：两者常不一致（`Unit-1/Lesson-31` H1 =「ll 和 date」、README 写「ll (ls -l)」；`Lesson-32` H1 =「Bash Clone」、README 写「MyBash 项目」；`Lesson-40` H1 =「MyDictionary项目」）→ 文件为真，README 只是大纲。
3. **CRLF 必须转 LF**：13 篇原文件是 CRLF（Unit-1 集中），不转则缩进代码块与表格断行。
4. **标题半角 `*` 洗成 `＊`**：`Lesson 6 Print 9*9 multiplication table` —— 标题里的 `*` 会被 markdown 当强调。
5. **单元 README 的站内 `Lesson-N.md` 相对链接转纯文本**：语雀里是死链；且 toc-md 目录树按最后一个 `](slug)` 切标题，留着会污染标题。
6. **`../images/` 天然可解析**：把 `images/` 原样拷到导入根，`Unit-N/x.md` 的 `../images/a.png` 正好指向根图片目录 → rewrite_images 直接上传，**不需要像 cppwasm-book 那样按章重映射**。
7. **同编号异内容要归位**：`Unit-3/parser-tree.md` 自标「Lesson 37 Parse Tree」，与 Unit-2 Lesson 37（词频统计器）撞号，且放错目录 → 改名 `90-附加-语法分析树（原编号 Lesson 37）` 收在 Unit-3 尾部，别硬塞回 Unit-2。
8. **极薄正文 + 同名代码目录**：Lesson 49 正文仅 243B、内容全在同名目录 → 建 TITLE `49-代码` 收 `readfile.c`/`state.c`/`test.c`/`Makefile`（`.c` 走纯文本代码块，**验收时回读会报「小差异」——语雀自动加 ``` 围栏，属正常，不算异常**）；`a.out`/`demo`/`*.o` 二进制不导。
9. **`slides/` 是派生品**：14 个 `Lesson-1~14.pdf` 由 Unit-1 同名 md 经 pandoc/beamer 生成（`md2pdf.sh`/`Makefile` 在仓库里）→ 不导、不上附件，笔记里说明一句即可。
10. **残缺度三处写明**：原书规划 96 课（4×24），仓库实存 49 课（Unit1 24 + Unit2 24 + Unit3 仅 Lesson 49，Unit4 只有空 README，作者自己写「Unit 3/4 仍在规划中」）→ 库描述 + `00-Unit-3 导读` 末尾 + 账本 note 都写清，**Unit-4 不建空壳目录**。
- **本例实测**：`limingth/NCCL` @ `2fae5f0`（2022-09-14 最后更，522★）；62 节点（4 目录 / 58 文档），14 图全 CDN（0 缺失）；六查全绿（TOC 62==本地 62、62 路径唯一、对账 0 错位、幽灵 0 docs58==TOC DOC58、word_count 58 篇全 >0 最小 17 总 28,648 词、逐篇回读 58/58 0 异常）；根级序补 1 次 prependNode（`00-前言 → Unit-1 → Unit-2 → Unit-3`）；库 **85035630**（slug `nccl-2fae5f0`）。脚本 `examples/nccl/build_lib.py`。

**坑 72（老 GitBook 2.x 源仓库：认 SUMMARY.md 而不是文件名，2026-10-28 `myliao2007/beej-zhcn`《Beej 网络编程指南 简体中文版》实战）**：仓库根 `SUMMARY.md` + 章节 md（无 book.json/conf.py/sidebars），是第三类 GitBook 形态（≠ gitbooks.io 渲染站，≠ gitbook.io 新平台 llms.txt）。要点：
1. **目录树以 SUMMARY.md 为唯一真相**：`* [标题](路径.md)`，缩进 2 空格 = 下一层，标题里的 `\_` 要还原；文件名字典序常与阅读序不符。
2. **「目录自身有正文」**（`1. 前言 → introduction/README.md`）→ 该目录下放 `00-<章名>.md` 存这份正文，子节 `01-…` 起。
3. **根级 DOC 一定落后**（坑 29 常态）：`01-簡介.md`/`02-…` 导完排到所有 TITLE 之后 → 按 SUMMARY 序补 `prependNode`（本次 5 发）。`NN-` 前缀只保 TITLE 内部序，救不了根级 DOC。
4. **图在 `.gitbook/assets/`**，md 写 `../.gitbook/assets/x.png` → 重写目标路径必须**按文档深度**算前缀（章目录里是 `../imgs/`，二级是 `../../imgs/`）；写死一个前缀 → `--dry` 报「本地缺失」。仓库里没被引用的图/PDF 是孤儿，不进库。
5. **源仓库 ≠ 书单链接**：书单给的是正體站（`beej-zhtw.netdpi.net`），站内「簡體中文版」页才指向 `beej-zhcn.netdpi.net` 与同名仓库 → 按**书单标题**选简体源仓，别照链接导成繁体。
- **本例实测**：@ `2843ddc`（2024-05-06，CC0，30★）；89 节点（10 目录 / 79 文档），1 图 CDN；六查全绿（TOC 89==本地 89、路径唯一、对账 0、幽灵 0 docs79==TOC DOC79、79 篇 word_count 全 >0 共 57,576 词、79 篇回读 0 差）；库 **85036349**（slug `beej-guide-zhcn-2843ddc`）。脚本 `examples/beej-zhcn/build.py`。

**坑 75（单 `ReadMe.md` 全书型仓库：按 H1 章 / H2 节拆篇，2026-10-30 `wuye9036/CppTemplateTutorial`《C++ Template 进阶指南》实战）**：仓库根就一个 119KB 的 `ReadMe.md`（全文 + 一堆 VS 工程文件 `*.sln/*.vcxproj/stdafx.*`），没有 SUMMARY/book.json/conf.py。要点：

1. **拆篇口径**：`#` = 章（建 TITLE `NN-章名`）、`##` = 文档（`N.M 标题.md`）、`###` 留在所属 `##` 文档内不再拆；顶部「标题行 + VSCode 插件生成的 TOC 块」整体丢弃（语雀 TOC 自带），正文信息另起 `00-说明.md`。
2. **解析必须先跟围栏**：文中 145 对代码围栏里大量 `#` 注释开头行（`#include`、`# 6. 元数学…`），不跟踪围栏就会把代码行当标题切碎。
3. **文末引用式脚注会断**：`[Working Draft…][1]` + 文末 `[1]: url` 定义，拆篇后定义落在别的文档里 → 构建时**内联成 `[text](url)`** 并丢掉定义行（否则每篇都挂死链）。
4. **围栏语言归一**：原文混用 ````C++```` / ````C```` / 空标签（127+4+13 处）→ 一律 `cpp`；**唯一一处 C# 示例**（`public class` + `where T :`）单独判成 `csharp`。
5. **标题-only 空壳要跳**（同坑 58）：本书 `2.1 什么是模板(Template)` 与 `4.3.2 "概念"入门` 只有标题零正文 → 不建空文档，残缺度写进 `00-说明.md`。
6. **「未完成章节」是围栏里的大纲**：第 5 章正文是一整段 ```` ``` ```` 包住的第 6~10 章提纲 → 解围栏后把 `#`/`##` 转成带缩进的列表项（原样保 `stl allocator?` 这类备忘行），别当真标题渲染。
7. ⚠️ **新坑：TOC 顺序审计别读扁平数组**。`GET /repos/{id}/toc` 的数组顺序**不代表树序**——本次 `00-说明` 归位其实一发 `prependNode` 就成功了，但按数组首元素判断误以为「还在末尾」，差点重复移动。**排序/归位一律按 `parent_uuid` + `prev_uuid` 链重建**（`prev_uuid` 空 = 首位）。
- **本例实测**：@ `f162c3a`（2026-05-19 最后更）；**24 节点**（5 TITLE / 19 DOC），零图零分片，toc-md 目录树 24 行 1325B PUT 0.6s、结构核对 PASS、0 失败；六查全绿（TOC 24==本地 24、对账 0 错位、幽灵 0 docs19==TOC DOC19、19 篇 word_count 全 >0 最小 74 最大 5804、19 篇回读 0 异常）；正文 CJK 22,083 == 输出 22,083 + 标题 163（拆篇只搬标题，零丢失）；库 **85115376**（slug `cpp-template-tutorial-f162c3a`）。⚠️ move-stack 开源项目 57018723 仍 `200 {}`（服务端回归，第 N 单）→ 挂账。脚本 `tmp/fpb079/build.py`。

**坑 76（老 GitBook 2.x「`SUMMARY.md` + 扁平 `N.M.md`」形态：行尾双空格硬换行必须保留，2026-10-30 `leeyiw/cgdb-manual-in-chinese`《CGDB 中文手册》实战）**：仓库只有 `SUMMARY.md` + 25 个 `1.0.md/2.1.md/…` + `README.md` + 原作者 `build.py`（生成 HTML 用），无 book.json/conf.py。要点：

1. **SUMMARY 行格式是这个变体独有的**：`* [标题](<文件.md>)`，**子项缩进只有 1 个空格**（` - [2.1 …](<2.1.md>)`）——正则别写死 2/4 空格，按「首个 `-`/`*` 缩进宽度」判层级。
2. **每页首行是导航**（`上一章：[…](<x.md>)，下一章：[…]…，目录：[目录](<SUMMARY.md>)`）+ 紧随一条 `----------` → 一起剥；再剥 setext 标题（`标题` + `====`/`----`），标题由目录/文件名承载。
3. ⚠️ **`----------` 既是导航分隔线又是 setext 下划线**：只能按「位置」剥（正文前 3 行内），**全文 `re.sub(r'-{3,}')` 会把正文里的 setext 二级标题和水平线一起干掉**。
4. ⚠️⚠️ **行尾双空格是这书的排版生命线**：第 3/4/5 章用「命令名 + 两个空格 + 说明」硬换行罗列几百条命令（`04.0.md` 一篇 61 行）→ 清洗函数**绝不能 `rstrip()` 全文**（我上一本书的通用 clean 就带 `re.sub(r'[ \t]+$','')`，直接套过来会把这些命令全糊成段落）。语雀存正文时**保留**行尾两空格，回读一致。
5. **`&lt;Esc&gt;` 实体要还原成行内代码**：原文为防 HTML 吞标签写成实体，裸还原 `<Esc>` 在语雀仍会被当标签 → 统一成 `` `<Esc>` ``；同时 `<http://…>` 自动链接改 `[url](url)`。
6. **章页（`N.0.md`）是真正文不是目录壳**：落成 `NN.00 <章名>.md` 放在同名 TITLE 里，别丢。
7. **`README.md`（关于本书/授权/CC BY-SA/译者）不单独建节点**，内容并进手写的 `00-说明.md`；`build.py` 是作者产物，不入库。
8. **根级 DOC 归位要一次捋两个**：本书根级有 `00-说明` + `00-CGDB简介` 两篇，toc-md 后都在 TITLE 之后 → 按目标序**逆序 prependNode 到「当前首位」前**（先 00-CGDB简介、再 00-说明），一发一验 `prev_uuid` 链，别信扁平数组序（坑 75）。
- **本例实测**：@ `114e1ea`（2015-07-03 最后更）；**32 节点**（7 TITLE / 25 DOC），零图零分片，toc-md 32 行 1519B PUT 0.6s、结构核对 PASS、0 失败；六查全绿（TOC 32==本地 32、对账 0 错位、幽灵 0 docs25==TOC DOC25、25 篇 word_count 全 >0 最小 51、25 篇回读 0 异常）；正文 CJK 7,569 == 输出 7,569（零丢失）；库 **85115568**（slug `cgdb-manual-zh-114e1ea`）。⚠️ move-stack 开源项目 57018723 仍 `200 {}`（服务端回归）→ 挂账。脚本 `tmp/fpb080/build.py`。

**坑 81（扁平多章仓 + 配图写「自己仓库的 GitHub raw 绝对外链」，2026-10-30 `anjuke/zguide-cn`《ZMQ 指南》实战）**：仓库只有 `README.md`（目录）+ `chapter1~5.md`（正文）+ `chapterN.txt`（gitdown 源）+ `images/`（69 张）+ `bin/`（gitdown 工具，脚手架）。要点：

1. **正文里每章文件都含「重复书首」**：`chapter1.md` 开头是整本书的 `# ZMQ 指南` + 作者 + 一大段致谢 + 授权声明（chapter2~5 没有）→ 剥离，改由手写 `00-说明.md` 承载书首，否则第一章会挂一整段致谢、其余章没有，别扭。判据：按「第一个 `## ` 行」切，前面的都是书首。
2. **⚠️ 配图写的是「本仓库自己的 raw 绝对外链」**：`![1](https://github.com/anjuke/zguide-cn/raw/master/images/chapter1_1.png)`——**`yuque_rewrite_images.py` 对外链（http/https）一律跳过**，不先改写回本地相对路径 `../images/…` 就会**静默留外链**（站点在时能显示、raw 链失效即裂图，还绕过 CDN）。做法：build 时按 raw 前缀 `f"https://github.com/<owner>/<repo>/raw/<branch>/"` 直接 `str.replace` 回导入根相对路径，再交标准 rewrite 脚本传 CDN。**「仓库里明明有图却一条都不传」先查这条**（同族于坑 30/36 的「外链图」）。
3. **拆节跟踪代码围栏**：章节正文里大量 `#` 注释行（`#   1 worker`），按 `^###\s` 切小节时必须先跟围栏，否则把代码行当标题切碎（同坑 75）。
4. **章标题取 README 目录**：源 `chapter4.md` 的 H2 漏了「第四章」前缀（只有「可靠的请求-应答模式」）→ 章目录名以 README 列表为准。
5. **半角 `/` 洗全角**：小节标题 `异步C/S结构` → `异步C／S结构`（文件名/目录树安全）。
6. **根级 `00-说明.md` 归位**：toc-md 后落 5 个 TITLE 之后 → 一发 `prependNode/action_mode=sibling`。
- **本例实测**：@ `91d94b7`（master）；**78 节点**（5 TITLE / 73 DOC），69 图全 CDN（0 缺失，抽 3 张 200）；toc-md 目录树 78 行 4311B **PUT 0.9s**、结构核对 PASS、0 失败；六查全绿（TOC 78==本地 78、全路径唯一 True、对账 0 错位、幽灵 0 docs73==TOC DOC73、73 篇 word_count 全 >0、73 篇回读 0 异常、无分片）；库 **85147220**（slug `zguide-cn-91d94b7`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`（服务端回归）→ 挂账。脚本 `examples/zguide-cn/build.py`。

**坑 82（「单文档风格指南」型仓库：`## 拆篇` + 剔 `## 目录` + 引用式链接内联 + 重名节，2026-10-30 `elrrrrrrr/coffeescript-style-guide`《CoffeeScript 风格指南》中文译本实战）**：仓库只有 `README.md`（英）+ `README-ZH.md`（中，12KB / 491 行）+ `coffeelint.json`。要点：

1. **按 `## ` 拆文档时先跟围栏**：正文里大量 `# 正确` / `# 错误` / `# No` / `# Yes` 是 **```coffeescript 围栏内的注释行**，`grep -n '^#{1,3} '` 会把它们当标题（我一开始就被骗了 2 处）。判定只认「围栏外 + 行首 `## `」。
2. **必剔 `## 目录`**：语雀自带侧边 TOC；原目录全是 `* [x](#anchor)` 站内锚点，导入后 100% 死链，且与语雀 TOC 重复。
3. **必剔 `<a name="code_layout"/>` 锚点行**：每个小节标题前一行都有，留着就是一行裸 HTML。
4. **引用式链接必须内联**：文末一整块 `[coffeescript]: http://…` 定义；拆成 15 篇后定义落在别的文档 → 正文 `[CoffeeScript][coffeescript]` 全是死链。做法：先全文收集 `^\[ref\]:\s*<url>` 建表 → `[\1][\2]` 替换成 `[\1](url)` → 最后删定义块（同坑 75 第 3 条，此处是「文末集中定义」变体）。
5. **重名节要改名**：`## 注释` 出现两次（comments 与 annotations，锚点分别是 `#comments` / `#annotations`）→ 同父同名会让语雀 TOC 两个「注释」不可区分，后者改「注解」。
6. **全根级 DOC 不需要归位**：`walk()` 同级按名称排序，`00-说明`…`14-其他` 零填充前缀 = 阅读序，toc-md 出来的 TOC 顺序天然正确（与坑 29 的「根级 DOC 落 TITLE 之后」只在有 TITLE 时才成立）。
7. **`00-说明.md` 里别重复 H1**：原文首行 `# CoffeeScript 风格指南` 已在说明里手写过一次，再拼 body 会双标题 → 拼 body 前过滤 `^# ` 行。
- **本例实测**：@ `7b7fd79`（master）；**15 节点**（0 目录 / 15 DOC），零图零分片；toc-md 15 行 567B PUT 0.6s、结构核对 PASS、0 失败；六查全绿（TOC 15==本地 15、全路径唯一 True、对账 0 错位、幽灵 0 docs15==TOC DOC15、15 篇 word_count 全 >0、15 篇回读 0 异常）；库 **85147316**（slug `coffeescript-style-guide-7b7fd79`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`（服务端回归）→ 挂账。脚本 `examples/coffeescript-style-guide/build.py`。
- **同书第二译本变体**（`geekplux/coffeescript-style-guide` @ `b87e527`，库 85147386，2026-10-30）：该仓把**中文放主 `README.md`**（另一仓 elrrrrrrr 放 `README-ZH.md`）。除译文用词不同，另两点差异：① 首屏多一条 **codesponsor.io 赞助横幅**（`<a target='_blank'>…<img/></a>` 单行）需剔；② **H2 全唯一**（只有一个 `## 注释（Comments）`，annotations 直接叫 `## 注解（Annotations）`）→ **免重名改名**。其余坑同。脚本 `examples/coffeescript-style-guide/build_geekplux.py`。

**坑 83（「站点由源仓库渲染」型课程仓：吃仓库 md、发布面按站点侧栏、frontmatter 取标题，2026-10-30 `elixirschool/elixirschool`《Elixir School 中文》实战）**：站点 https://elixirschool.com/zh-hans 是 Phoenix 应用，**内容全部来自仓库 `lessons/<lang>/<section>/<lesson>.md`** → 直接吃仓库 md，别爬站点 HTML。要点：

1. **发布面 = 站点侧栏，不是仓库全量**：仓库 `lessons/zh-hans/` 有 48 篇，但站点侧栏只列 **47 篇**（`misc/distillery.md` 未发布，且该页 https://elixirschool.com/zh-hans/lessons/misc/distillery 返 **500**）→ 以站点侧栏为准，多余的不收。**顺序也取站点侧栏**（`<a href="/zh-hans/lessons/...">` 的 DOM 序），不是仓库的字典序（仓库 basics 字母序 ≠ 侧栏阅读序）。
2. **frontmatter 是 Elixir map**：`%{ version, title, excerpt }` 后跟 `---`（**非** YAML）→ 正则抠 `title:` / `excerpt: """..."""`；title 是本地化中文标题（作文件名），excerpt 可作提示块。
3. **缩进代码块混用**：全书 1296 个围栏 + 少量 `    `（4 空格）缩进块。转围栏时**必须排除缩进列表项**（`^ {4}([-*+]|\d+\.)\s`）——本书 benchee/mnesia 各有一处 4 空格缩进的**嵌套列表**，误当代码会把列表糊进围栏（同坑 76）。
4. **图**：`![alt](/images/x.png)`（站点根绝对路径）→ 仓库根 `images/x.png` 有原件 → 重写为 `../images/x.png` 拷进导入根，交 rewrite 脚本传 CDN，之后**删图片目录**（硬规则 10）。本书 7 图。
5. **链接清理**：`/zh-hans/lessons/...`（站内，语雀死链）+ `#锚点` → 纯文字；`//github.com/...`（协议相对）→ 补 `https:`。
6. **残留 Liquid**：正文里 `{{ site.erlang.OTP }}` 之类是站点模板占位符，**站点自身也没渲染**（原样显示）→ 照抄保留，别自作主张替换。
- **本例实测**：8 TITLE + 48 DOC = **56 节点**；toc-md 56 行 2262B PUT 1.2s、结构核对 PASS、0 失败；根级 `00-说明` 落 TITLE 之后 → 一发 prependNode 归位；六查全绿（TOC 56==本地 56、全路径唯一、对账 0 错位、幽灵 0 docs48==TOC DOC48、word_count 48/48>0 最小 110、回读 48/48 零异常、7 图 CDN）。库 **85147606**（slug `elixir-school-zh-4e5bea2`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`（服务端回归）→ 挂账。脚本 `examples/elixir-school/build.py`。

**坑 84（老 GitBook 扁平编号章 + 全文 H1 标题 + 缩进 TOC 列表：标题取 H1、标题整体降级、列表块 dedent 保嵌套，2026-10-30 `Ljzn/ElixrGettingStartedChinese`《Elixir Getting Started 中文翻译》实战）**：仓库扁平 22 个 `N_xxx.markdown` + `SUMMARY.md`（英文标题）+ `book.json`/`cool.ex`/`HOW_TO_BUIlD.md`（脚手架）。要点：

1. **标题取各章首个 H1，不取 SUMMARY**：SUMMARY 是英文（`Introduction`/`Basic types`），正文首个 H1 是中文（`#介绍`/`#基本类型`）→ 以 H1 为准（同坑 62）。注意 H1 常写成 `#介绍`（**`#` 后无空格**）→ 正则 `^#\s*(\S.*)$`。
2. **全文用 H1 当所有标题**（每章 `#x` 多个，个别章还有 `##`）→ 首 H1 换成文档标题后，**其余标题整体降一级**（`#`→`##`、`##`→`###`），否则首 H1 与正文 H1 平级、层级乱。 ⚠️ **降级必须跟代码围栏**：本书围栏内有大量 `#PID<…>` / `# 注释` / `# => 1` 开头的行，纯正则 `^(#{1,6})\s*(\S.*)$` 会把它们当标题改成 `## …`（内容被污染，且回读/word_count 验收抓不到！）——首版就踩了，删库重导才修好。**改标题一律先跟围栏**。
3. **章首「本章内容」TOC 是缩进列表**（2 空格起，子项 4 空格）→ 4 空格缩进会被当代码块，且要保留真实嵌套 → **按每个连续列表块的最小缩进 dedent**（16/18/20 有真二层嵌套，`min` 归零后成 `0/2` 正确嵌套），别一刀切去全部缩进。判定「是不是代码块」时先跟围栏 + 排除列表项。
4. 链接全是外链 http(s)、无图 → 不用改写图/内链。
- **本例实测**：0 目录 + 23 DOC（22 章 + 00-说明）= **23 节点**；toc-md 23 行 975B PUT 0.7s、结构核对 PASS、0 失败；六查全绿（TOC 23==本地 23、全路径唯一、对账 0 错位、幽灵 0 docs23==TOC DOC23、word_count 23/23>0 最小 91、回读 23/23 零异常）。库 **85147655**（slug `elixir-getting-started-zh-1f517ec`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`（服务端回归）→ 挂账。脚本 `examples/elixir-getting-started-zh/build.py`。

**坑 87（老 gitbooks.io 站「中文页 404、只剩 ASCII 页」+ 源仓库 SUMMARY 笔误 + 标题层级五国混战：吃仓库 md、按相对层级归一、映射失败加 s 兜底，2026-10-30 `mydearxym/phoenix-doc-in-chinese`《Phoenix 框架中文文档》实战）**：书单给的是站点 `https://mydearxym.gitbooks.io/phoenix-doc-in-chinese/content/`。要点：

1. **站点能开、中文页全 404**：`index.html` 200，但 `概览.html` / `安装.html` / `测试/A_概述.html` 一律 **404**（`DD_Plug.html` 这类纯 ASCII 名 200）。→ **不要以为「站活着就能爬」**；先逐页探活。GitBook 自带的 `search_index.json`（本例 2.4MB，200）**只有纯文本 body**（代码围栏、表格、标题层级全丢）→ 不能当正文源。**兜底 = 反查源仓库**：站首页 body 里就写着 Github 地址，`api.github.com/repos/<owner>/<repo>` 一验即知（本轮 `mydearxym/phoenix-doc-in-chinese` @ `52f09cb`）→ 走开源项目口径吃 md。
2. **SUMMARY.md 指向的文件名会和磁盘差一个字母**：`* [I_exrm_release](部署/I_exrm_release.md)`，磁盘是 `部署/I_exrm_releases.md` → 直接 `os.path.exists` 判失败会把整章静默丢掉。**兜底：`re.sub(r"\.md$", "s.md", p)` 命中即用**（只对「单数/复数」这一族有效，不够就手工补映射表），并在日志里打出来。
3. **老译本标题层级是「五国混战」**：同一本书里 `###` 当章标题（概览/安装/控制器）、`##`/`#` 混用（视图/部署）、`#####` 当小节（概览的 Phonex/Plug/Ecto）、甚至整篇只用一种层级平铺（C_路由 全 `###`）。**别用固定「整体降一级」**，改成 **相对层级归一**：剥掉首个标题行后，取剩余标题的**去重层级集合** `sorted(set(levels))`，按序映射到 `H2,H3,H4…` —— 相对嵌套完整保留，任何起点都能收口。同样**必须跟代码围栏**（坑 84 的教训）。
4. **标题剥离要比对两种形态**：`norm(SUMMARY标题)` 与 `norm(去前缀版)`（去掉 `^[A-Za-z]+_`，如 `DD_Plug`→`Plug`、`H_ecto模型`→`ecto模型`），归一化时**去掉空格和 `_` 并小写**（`H_ecto模型` 正文写的是 `ecto 模型`，带空格）。只剥**首个**标题行，且**只在它等于标题时才剥**（`部署/E_heroku` 首个标题是 `What we'll need`，是真小节，不能剥）。
5. **链接三类分开处理**：① 站内自指 `https://<book>.gitbooks.io/...` 与相对 `.md/.html` → **纯文字**（语雀全是死链）；② `http(s)` 外链 → **原样保留**（⚠️ 别让「`.md` 结尾」的相对判据把 `https://github.com/.../H_views.md` 也吃掉，判相对前先 `startswith(('http://','https://'))` 放行）；③ `#锚点` → 纯文字。
6. **老译本的「未完成章节」照录**：本书 3 类占位（官方也没有的 views 章、国内不可达的 heroku、将被 distillery 取代的 exrm）——作者在章顶写了「等待官方文档」，这类 stub 正文极短（本例 103B / word_count 12），**六查里 word_count>0 即可**，别当异常删掉，残缺度写进 `00-说明.md` + 库描述。
- **本例实测**：`00-介绍` + 4 TITLE（01-基础部分 11 / 02-测试 5 / 03-部署 3 / 04-进阶内容 14）+ `00-说明` = **39 节点（4 目录 / 35 DOC）**；toc-md 39 行 1537B PUT 0.6s、结构缺失 0、结构核对 PASS、0 失败；word_count 35/35>0（最小 12）；回读 35/35 零异常；幽灵 0（docs 35==TOC DOC 35）、对账 0 错位。根级两个 DOC 落 TITLE 之后 → **逆序两发 prependNode**（先 `00-说明` 后 `00-介绍`），再按 `prev_uuid` 链验收（坑 75）。3 张图是 gyazo 外链（原样保留，未传 CDN）。库 **85147782**（slug `phoenix-doc-in-chinese-52f09cb`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`、`/api/mine/books` 实测 `stack_id=None`（服务端回归）→ 挂账。脚本 `examples/phoenix-doc-in-chinese/build.py`。

**坑 88（Sphinx/reST 书的两个新雷：缩进版 `literalinclude` 静默丢码 + `conf.py` 的 `rst_prolog` 替换不被 docutils 读；另附 prependNode 归位的稳妥姿势，2026-10-30 `liancheng/cpie-cn`《Erlang并发编程》实战）**：仓库是标准 Sphinx 工程（`conf.py`/`index.rst`/20 个 rst）。要点：

1. **缩进的 `.. literalinclude::` 会被静默丢掉**（坑 6 的变体，本次实捶）：第9章把程序清单写在 `.. topic:: 程序9.3` 指令里 → 指令**缩进 4 空格**；而 `expand_literalinclude` 的 `LI_RE` 是 `^\.\.\s+literalinclude::`（只认**列 0**）→ 没展开 → docutils 当未知指令丢弃 → 整段 C 源码**无声消失**（回读/word_count 都抓不到，因为「两边一致地都缺」）。**已把 `scripts/yuque_rst_convert.py` 的 `LI_RE/LI_OPT_RE` 改成带 `(\s*)` 捕获缩进，生成的 `.. code::` 与源码行按同缩进量输出** → 缩进指令内联也能落地。
2. **`conf.py` 的 `rst_prolog` 不被 docutils 读**：本书大量用 `|eps|`(ε) `|->|`(→) `|-->|` `|=>|`(⇒) `|>=|`(≥) `|double-accute-*|` `|latex|` `|date|` —— 这些替换定义在 `conf.py` 的 `rst_prolog`/`rst_epilog`（Sphinx 特性）。裸跑 docutils 时它们**未定义**（`report_level=5` 把告警吞了，正文里留字面量 `|eps|`）。**做法：整棵源树复制到 work/，把 prolog 片段（去掉 `.. |date| date::` 这类会随日期变的、或按需保留）逐文件前置注入**（复制整树是为了 literalinclude 的相对路径不失效）。注意注入时**先读后写**（`open(p,"w").write(PROLOG+open(p).read())` 会先截断 → 读成空，本人脚本首版踩了这个，全库输出变 1 字节）。
3. **`.. figure::` 的 alt 默认是路径**：docutils 输出 `![_static/images/1.1.png](_static/images/1.1.png)`（alt=路径，难看）→ 重写时把 alt 换成 basename。图引用写的是 `_static/...`（**无前导斜杠**），子目录文档要补 `../`（注意别写成 `../_static/_static/...`）。
4. **`prependNode` 归位别一次押一串**：同一批节点因为「锚点原本在谁前面」不同，结果会不一样（早前 #91 的「逆序 prepend」这单就翻车：先 04…后 00-前言，最后 `00-前言` 反而落到了 TITLE 之后）。**稳妥姿势 = 选一个「当前不在期望位置的锚点」，按期望顺序**依次 `prependNode(node, target=锚点)`，**每步/末步回读 `prev_uuid` 链验收**（坑 75：`GET /toc` 数组顺序 ≠ 树序，别按数组首元素判断）。当心 `prev_uuid == ROOT`（空串）才是链头。
- **本例实测**：`00-前言`+`00-说明`+`01-翻译计划`+`02-序言`+`03-致谢`+`04-简介`（根级 6 篇）+ 1 TITLE（`05-第I部分 编程`：第1~9章 + 附录A/C/D/E 共 13 篇）= **20 节点（1 目录 / 19 DOC）**；21 图（含许可图标 cc.png、8 张译者邮箱图）全传 CDN、0 失败；附录B 上游空壳（146B 只有标题）→ 不建节点。toc-md 20 行 925B PUT 22.8s、结构缺失 0、PASS、0 失败；六查全绿（TOC 20==本地 20、对账 0 错位、幽灵 0 docs19==TOC DOC19、word_count 19/19>0、回读 19/19 零异常、21 CDN 引用==21 重写）。修复第9章 `literalinclude` 后单篇 `PUT /docs/{id}` 更新（不新建）。库 **85147901**（slug `cpie-cn-0a550d4`）。⚠️ move-stack 开源项目 57018723 返 `200 {}`、`/api/mine/books` 实测 `stack_id=None`（10-27 起服务端回归）→ 挂账。脚本 `examples/cpie-cn/build.py`。

**坑 89：视频课「课堂笔记」型仓库（Setext 标题 + tab 缩进的时间轴 + 仓库内相对链）**（2026-10-30 Unknwon/go-fundamental-programming《Go 编程基础》实战）
极小的课程配套仓（README + `lectures/lectureN.md` + 几个 `.go` 示例），三个小坑：
1. **标题是 Setext 式**（`第 N 课：xxx` 紧跟一行 `====`）→ 取作文档名（`第NN课 标题.md`，零填充保序），正文里把标题块剥掉，别留重复 H1。
2. **`### 课程大纲` 是 tab 缩进的时间点清单**（`\t[00:00] 内容`）→ markdown 会当**代码块**渲染，转成 `- \`[mm:ss]\` 内容` 无序列表更好读。
3. **`### 课程链接` 是仓库内相对链**（`[第 2 课](lecture2.md)`）→ 语雀里是死链，**转纯文本**（保留标题词）；只留站外（B站/网易云/资料）链接。README 里指向 `lectures/lectureN.md` 的链接同理。
- `.go` 示例直接原样拷进 clean 树（`示例代码/`），导入器按扩展名 `FENCE_LANG[".go"]` 自动包 ```go 围栏，标题=文件名带扩展名。
- **本例实测**：23 节点（1 目录 + 22 文档）、无图；toc-md 23 行 PUT 1.6s 结构 PASS、0 失败；六查全绿（TOC 23==本地、对账 0、幽灵 0 docs22==TOC DOC22、word_count 22/22>0、回读 22/22 零异常）；根级 00-说明 prependNode 归位最前。库 **85149002**（slug `go-fundamental-programming-3336687`）。⚠️ move-stack 57018723 返 `200 {}` → 挂账。脚本 `examples/go-fundamental-programming/build.py`。

**坑 90：「半成品翻译工程」型仓库（双语标记 + 大量未译文件）——按「中文字符密度」筛篇，别按「文件含中文」**（2026-10-30 golang-china/golangdoc.translations《Go 官方文档翻译》实战）
这类仓库是「整站中文化」翻到一半的产物：文件都在 `*/zh_CN/` 下，但**多数篇目根本没翻**。三条铁律：
1. **判据只能是密度**：`len(CJK)/len(text) >= 0.05`。反例实锤：`tour/zh_CN/content/welcome.article` 里只有「Hello, 世界」→ 含中文但 0.3%（假阳性）；`doc/zh_CN/go_spec.html` 有 910 个汉字但正文 156KB → 0.6%（相当于没译）。按「文件里有没有中文」筛会把 92 篇英文博客、42 篇英文 slide 全塞进库。
2. **三种双语载体的剥法**：① HTML —— 英文块包在 `<div class="english">`，`decompose()` 掉即可；② `.article` —— `.html _tr/div_begin_zh_CN.html` 到 `.html _tr/div_end.html` 之间是中文，**文件头（标题/中文标题/日期/Tags/作者）在第一个 `_tr` 标记之前，必须单读**，否则标题和 `## Introduction` 会漏进正文；③ Go 文档注释 —— 每个 API「英文注释段 + 空行 + 中文注释段 + 声明」，按注释组找**第一处含中文的段落起点**保留到组尾，再把声明签名（`func Xxx(...)`）作为 ```go 块附上。
3. **空目录别建**：`tour/`、`talks/` 全站零翻译 → 不建空壳 TITLE，写进 00-说明的「未收录」里。
- 图片另有一坑：这类站点的图是**站点绝对路径**（`/doc/gopher/x.png`），仓库实际在 `doc/zh_CN/gopher/` → `resolve_img` 要按 base_dir → 仓库根 → 各 zh_CN 子目录 → **按文件名唯一命中**逐级回退。
- 已知假阳性：Go 代码样例里的 `<img src="{{.X}}">` 会被 `yuque_rewrite_images.py` 的 `HTML_RE` 当成待传图（`html/template` 包 2 处）→ `--dry` 报「本地缺失 2」，不影响导入，验收时解释掉即可。
- **本例实测**：157 节点 = 28 TITLE + 129 文档（官方文档 18 / 标准库包文档 102 / 博客 8）；4 图 CDN；toc-md 157 行 5005B PUT 1.3s PASS、0 失败；六查全绿（TOC 157==本地、对账 0、幽灵 0 docs129==TOC DOC129、word_count 129/129>0、回读 129/129 零异常）；根级 00-说明 + 三个分区 TITLE 用 prependNode 归位。库 **85149174**（slug `go-doc-translations-fe925a2`）。⚠️ move-stack 57018723 返 `200 {}` → 挂账。脚本 `examples/go-doc-translations/build.py`。

**坑 91：中文译本书仓（每章一文件 + 文末导航段 + CRLF）——三个「看起来都该对」的坑**（2026-10-30 songleo/the-little-go-book_ZH_CN《Go 简易教程》实战）
仓库 `eBook/` 下 48 个 md **已经是中文**（译本仓，不需要任何双语剥离），但仍有三个必踩：
1. **章标题两种写法**：第 1 章是「第1章 基础知识」，第 2~6 章是「2.0 结构体」→ 建目录时两种前缀都要剥（`^第\d+章\s*` 与 `^\d+\.0\s*`），否则目录名变成「第02章 2.0 结构体」。
2. **文末导航段有两种形态**：多数篇目是 `## 链接` 小节（目录/上一节/下一节），但 **`4.2 接口.md` 是裸列表、没有标题、还是 CRLF 换行** → 只按 `\n## 链接\n` 切会漏掉它，得再从**尾部逐行剥** `- [目录](directory.md)` / `- 上一节：` / `- 下一节：`，并统一 `\r\n → \n`（否则残留 `\r` 会在语雀里显示成怪字符）。判据：收尾 `grep -rn '](.*\.md)'` 必须为空。
3. **根级文档的图路径**：`../images/x.jpg` 只对「章目录/前言目录里的 md」成立；放在 clean **根**的 `00-说明.md` 必须写 `images/x.jpg`——写 `../` 会指到**树外**，`yuque_rewrite_images.py` 直接报「本地缺失」，且很容易被误判成图片没下载。
- 另一条口径约定：**空壳页与导航页不收**（`getting-started.md` 只有标题+导航链；`directory.md` 是与 TOC 重复的目录页），写进 00-说明的「未收录」。
- **本例实测**：54 节点 = 7 TITLE（前言 + 第01~06章）+ 47 文档；2 图 CDN；toc-md 54 行 2203B PUT 0.9s PASS、0 失败；六查全绿（TOC 54==本地、对账 0、幽灵 0 docs47==TOC DOC47、word_count 47/47>0、回读 47/47 零异常）；00-说明 prependNode 归位最前、结论自然落末。库 **85149264**（slug `little-go-book-zh-cn-4c124a9`）。⚠️ move-stack 57018723 返 `200 {}` → 挂账。脚本 `examples/little-go-book-zh-cn/build.py`。

**坑 92：docsify 单章教程仓（节号字典序 + 章导读/根级说明都被排到末尾）**（2026-10-30 hyper-carrot/go_command_tutorial《Go 命令教程》实战）
`0.0.md`（章导读）+ `0.1.md … 0.14.md`（节）+ 三种导航页（`catalog.md` / `_sidebar.md` / `SUMMARY.md`，与语雀 TOC 重复，**都不收**）。两个坑：
1. **节号必须零填充**：`0.10` 按字典序排在 `0.9` **前面**（1<9），toc-md 生成的目录会变成 0.1→0.10→…→0.14→0.2…。改文件名 `0.01 … 0.14` 即可（标题跟着文件名走，用两位数字读起来也自然）。
2. **章导读与根级说明都会被 toc-md 排到末尾**：`00-本章导读.md` 落在 `0.14` 之后（章内最后），`00-说明.md` 落在全库最后。收尾两发 `prependNode(action_mode=sibling)`：章导读挂到第一节前（`target_uuid=0.01`），根级说明挂到第一个 TITLE 前。
- 图路径同坑 91：章目录内的 md 写 `../images/`，根级 `00-说明.md` 写 `images/`。
- **本例实测**：17 节点 = 1 TITLE + 16 文档；4 图 CDN；toc-md 17 行 723B PUT 1.2s PASS、0 失败；六查全绿（TOC 17==本地、对账 0、幽灵 0 docs16==TOC DOC16、word_count 16/16>0、回读 16/16 零异常）。库 **85149418**（slug `go-command-tutorial-9a76c06`）。⚠️ move-stack 57018723 返 `200 {}` → 挂账。脚本 `examples/go-command-tutorial/build.py`。

**坑 93：多部分/多章大书（21 章 211 篇）——层级取自目录页、数字零填充、以及「images 目录必须在导入前删掉」的血案**（2026-10-30 Unknwon/the-way-to-go_ZH_CN《Go 入门指南》实战）
1. **层级别从文件名猜**：本书 `NN.0.md` 章导读只有 18 个（章 1/2/4 没有），章标题只在 `eBook/directory.md` 里；**以目录页为准**（4 部分 / 21 章 / 190 节），文件名只用来定位正文。
2. **两级编号都要零填充**：`04.05 标题.md`。章号/节号任意一级不补齐，`4.10` 就会排到 `4.2` 前（字典序）。补救办法只能是几百发 prependNode，不划算。
3. **部分名按 unicode 排序是陷阱**：`三(4E09) < 二(4E8C) < 四(56DB)` → toc-md 出来是「一、三、二、四」。要么目录名加 `第1部分/第2部分` 数字前缀，要么导入后 1 发 prependNode 把「第二部分」挪到「第三部分」前（**挪 TITLE 会带着整棵子树走**，所以只需 1 发）。
4. **图片有三种写法**：markdown `![]()`、HTML `<img src="images/x.jpg?raw=true" style="...">`（10.6 节）、以及**上游本身就缺文件**的引用（本书 2 处）→ 前者转 markdown 并剥 `?raw=true`，后者在正文原位标「原书插图缺失」，别留裂图。
5. **血案：`rm -rf <clean>/images` 没执行就去导入了**。本次 `rm && create-book` 那条命令在**工具层超时**（Upstream Service Timeout），rm 实际没跑；随后单独重跑 create-book + import → 35 张图被 tree_import 当成**占位文档**塞进库（TOC 多出一个 `images` TITLE，doc 数 246 vs 预期 211）。清理三步：① 逐篇 `DELETE /repos/{id}/docs/{doc_id}`（35 发）；② `PUT /toc {action:removeNode, node_uuid:<images TITLE>, action_mode:"sibling"}`（**removeNode 少了 `action_mode` 会 HTTP 400**）；③ 删掉 `progress.json` 里 `images/*` 与 `images` 条目，否则回读脚本对每个残留条目报「TOC 无此 uuid」。**教训：`rm -rf images` 要单独一条命令并确认 `ls` 为空，再开始导入。**
- **本例实测**：236 节点（4 部分 + 21 章 TITLE + 211 文档）、35 图 CDN；toc-md 272 行 PUT 2.2s；清理后六查全绿（TOC 236==本地、对账 0、幽灵 0 docs211==TOC DOC211、word_count 211/211>0、回读 211/211 零异常）。库 **85149501**（slug `the-way-to-go-zh-cn-7a54d34`）。⚠️ move-stack 57018723 返 `200 {}` → 挂账。脚本 `examples/the-way-to-go-zh-cn/build.py`。

**坑 94：GitBook 3.x 源仓「SUMMARY 只到章」→ 一章一篇；未开源章节按「简介文档」保留**（2026-10-30 chai2010/go-ast-book《Go 语法树入门》/《Go 语言定制指南》实战）
1. **粒度随 SUMMARY**：本书 `SUMMARY.md` 只列 16 章（每章一个 `chN/readme.md`），**没有子节条目** → 一章一篇共 20 文档（index/preface/16 章/2 附录）。**别按正文 `##` 硬拆**——GitBook 每个 md = 站点一页，章才是原书分页单位（对照：SUMMARY 列到节的库才拆到节，如 ZMQ/cppwasm）。
2. **未开源章节怎么处理**：ch12–ch16 因出版社版权只剩「本章简介 + 实体书链接」（400~700B）。**保留为简介文档**（保结构 + 让读者知道残缺在哪），剥掉每章重复的那张实体书封面图；残缺度写进 `create-book --desc` 与 00-说明。判据对照：**0 字节纯空壳才「不收」**（坑 58/76），有简介的保留。
3. **扁平零目录时序号前缀是唯一顺序保障**：`NN-` 两位零填充（00 index / 01 前言 / 02..17 章 / 18–19 附录），`sorted(listdir)` 即书序 → **免收尾 prependNode**。注意 `第10章` 不填充会排到 `第2章` 前。
4. **孤儿片段要认出来**：`ch7/x.md` 是内容重复的残片（起于 H2「1.2 复合面值」、无章 H1、正文与 ch8 重复）→ 不收。判据 = 起于 H2/H3 + 内容与他章重复。
5. **一篇 md 里塞多篇正文**（如 `preface.md` 三篇序言各带 H1）→ 内层 H1 全降 `##`，doc 标题给「前言」。
- **本例实测**：20 文档扁平、13 图 CDN、toc-md PUT 0.6s；六查全绿（TOC 20==本地、错位 0、幽灵 0 docs20==TOC DOC20、word_count 20/20>0、回读 20/20 零异常）。库 **85149817**（slug `go-ast-book-6bb3a6f`）。⚠️ move-stack 57018723 三轮返 `{}` → 挂账。脚本 `examples/go-ast-book/`。

**坑 95：未写完的 GitBook 源仓——「SUMMARY 无链接 = 未发布」别建空壳，但「有正文的孤儿」要捞回来**（2026-10-30 polaris1119/The-Golang-Standard-Library-by-Example《Go语言标准库》实战）
1. **判据只看文件是否存在**：SUMMARY 里 `- 8.2 compress/zlib — …`（纯文本、无链接）＝节没写完；`- 13.2 [log - 日志记录](chapter13/13.2.md)`（有链接）但**文件不存在**＝断链。两种情况都跳过、记 `missing`，**不建空壳 TITLE/DOC**；第 11/12/14/17 章连章名都只有一行 → 整章不建。残缺度写进 `create-book --desc`。
2. **反例要捞**：`7.5 encoding/csv`、`8.5 archive/tar` 两个文件躺在仓库里但 SUMMARY 里是无链接纯文本 → **有正文就补导**（按文件名编号落进本应所属的章目录），否则内容凭空消失。判据＝「文件存在 + 正文非空」。⚠️ 8.5 是两句话的残章、H1 还错标成「8.1 archive/tar」→ **编号以文件名为准、标题从 H1 里剥掉原编号再拼**。
3. **章标题行没有链接时，章目录照样要建**：本书 ch5/15/16 的章标题在 SUMMARY 里无链接（无 `NN.0.md` 章导读），但它下面的节有链接 → 章目录名要**从「上一个章标题文本 + 节路径里的 chapterNN」推**，不能靠在章标题行上取 path。（实现上：记住 pending 章标题，遇到第一个带链接的节且当前无章目录时补建。）
4. **节名优先取 SUMMARY 文本**：这类老书大量 H1 不带编号（`# testing - 单元测试`、`# sync - 处理同步需求`）、或编号写错（`10.4.md` 的 H1 写「10.3 进程间通信」）→ **SUMMARY 文本更权威**；标题/文件名里半角 `/` 洗成 `／`。
5. **每篇尾部的 `# 导航` 段要剥**（上一节/下一节相对链接＝语雀死链 + 与 TOC 重复），注意有两种形态：`# 导航 #` 与 `# 导航`（无尾 #）、列表符 `-` 或 `*`。
- **本例实测**：64 节点（13 章 TITLE + 51 文档）、1 图 CDN、toc-md PUT 0.9s；根级 00-简介.md 补 1 发 prependNode 归位；六查全绿（TOC 64==本地、错位 0、幽灵 0 docs51==TOC DOC51、word_count 51/51>0、回读 51/51 零异常）。库 **85149891**（slug `go-std-lib-by-example-c466fcc`）。⚠️ move-stack 57018723 三轮 `{}` → 挂账。脚本 `examples/go-std-lib-by-example/`。

**坑 96：分层 GitBook 源仓的「按章归集图片」与「章内序号重置」**（2026-10-30 chai2010/advanced-go-programming-book《Go语言高级编程》实战）
1. **图片按章归集，不要按图名前缀猜章**：正文写 `../images/x.png`（相对章目录一跳）。导入树分层后，**按「哪个章引用了它」把图拷进 `<章目录>/images/`**。⚠️ 本书 `ch5-web` 的正文引用了一大批 `ch6-*` 命名的图（ch5 22 张里多数是 ch6 前缀）——按引用关系归集才对。
2. **章内序号每章重置**：树序来自 `sorted(listdir)`，节名要两位前缀（`01-…`），且**进入新章必须把计数清零**，否则第二章接着第一章的号继续编、全章顺序错乱。
3. **根级多文档归位要「升序 prepend」**：根级 `00/01/02` 三篇在 toc-md 后会全部排到所有 TITLE 之后。`prependNode` 语义是「插到 target 之前」，**按目标顺序从前往后逐发**才对；倒序发出会把顺序写反（`[02,01,00,TITLE]`）。
4. **仓库首页/宣传物料不进库**：`README.md`（仓库首页，含公众号二维码 table）、`preface-pdf.md`（PDF 版前言副本）、`examples/` 源码树、`book.ini`/`Makefile`/`docs/` 一律不收；`errata/README.md`（勘误表）是正文，收（根级 `02-勘误…`）。
- **本例实测**：76 节点（7 TITLE + 69 文档）、74 图 CDN（含根级封面）、toc-md PUT 1.4s；六查全绿（TOC 76==本地、错位 0、幽灵 0 docs69==TOC DOC69、word_count 69/69>0、回读 69/69 零异常）。库 **85150011**（slug `advanced-go-programming-4447d09`）。⚠️ move-stack 57018723 三轮 `{}` → 挂账。脚本 `examples/advanced-go-programming/`。

**坑 97：源仓库里的「标题-only 空壳节」——补占位说明，别落空文档**（2026-10-31 astaxie/go-best-practice《Go实战开发》实战）
未写完的仓里，有些节文件只有 `# 标题` + 文末 `## links` 导航，**剥完导航正文只剩 1 字节**。
- **不能直接落库**：`word_count=0` 违反验收六查第 6 条（全库 word_count>0），扫库会当异常。
- **处置**：给占位正文 `（原书此节尚未撰写正文。）` + 一句出处注记，走 `PUT /repos/{id}/docs/{slug}` **更新已有 doc**（新建会出幽灵）。word_count 变成 >0，节位/编号都保住。判据：转换产物 `len(body.strip()) < 10` 即视为空壳（真·0 字节文件才是「不收」，同坑 94/95）。
- 同类：本书 `preface.md` 是旧版目录清单（与正文重复）→ 不收；章标题取 `preface.md`（目录 oracle）而不是源文件 H1（H1 常缺号/错号，如 `01.3.md` 的 H1 写「3 Vgrant使用入门」）。

**坑 98：根级文档要排到最后，用 `appendNode + action_mode=sibling + target_uuid=<末节点>`**（2026-10-31《Go Web 编程》实战）
toc-md 建库后根级 DOC（`00-说明.md`、`90-参考资料.md`）会全排到所有 TITLE 之后。
- 置**最前**：`prependNode + sibling + target_uuid=<第一个 TITLE>`（多篇按目标顺序**从后往前**逐发，坑 96 是升序语义，注意别搞反）。
- 置**最后**（如「参考资料」「附录」要落在末尾）：`appendNode + action_mode=sibling + target_uuid=<最后一个节点>` —— **appendNode 语义 = 插到 target 之后**，实测一次到位（同 target 用 prependNode 只会插到它前面）。
- 验收一律按 `parent_uuid` + `prev_uuid` 链重建根序（`GET /toc` 的数组顺序不代表树序，坑 75）。

**坑 99：AsciiDoc 书稿的第二形态——`index.adoc` 主控 + `include::`（无 book.txt/entries.txt）**（2026-11-01 liubin/promises-book《JavaScript Promise迷你书（中文版）》实战）
puppet-cookbook（坑 40）是「book.txt + entries.txt + include::」的老 gitbook 形态；本书是**直接可编译的 Asciidoctor 书稿**：`index.adoc` 顶层 `include::Ch0..Ch4 / Appendix-*`，每章 `readme.adoc` = `= Chapter.N - 标题` + `:imagesdir:` + `include::各节.adoc`，各节文件 = `== 节标题`。
1. **标题层级要整体降一级再交 Conv**：puppet 版 `Conv` 把 `=` 和 `==` 都映射成 `#`（靠显式 re.sub 改章标题）→ 本形态直接 `re.sub(r"^(=+)\s+(.*)$", 加一个 `=`)` 后再转，`=`→`#`、`==`→`##`，每篇再**剥首个 H1**（标题由文件名给）。
2. **定义列表 `Term::` + 缩进定义行**（术语集/参考网站通篇）：转 `- **Term**` + **定义另起一行**。⚠️ 定义并回同一行会让 Conv 的 `+x+` 行内规则**跨行配对**——`Promises/A+` 的 `+` 会和下句的 `+` 配对，把中间整段咬成反引号。
3. **非白名单块属性/条件编译**：`[role="executable"]`（49 处）与 `ifeval::["{backend}"=="html5"] … endif::[]` 整行剥（剥壳留内容）。
4. **行内 `image:`（单冒号）要与 `image::` 区分**：正则必须 `(?<!:)image:(?!:)`——少了 `(?!:)` 会把 `image::img/a.png` 捕成 `:img/a.png`，**图片复制静默失败**（md 里引用 `_imgs/` 但文件不在，CDN 重写全跳「本地缺失」）。外链形态 `image:https://…[alt, link=…]` → `[![alt](url)](link)`。
5. **发布面以 `index.adoc` 为准**：本书 `Appendix-Note/`（日语「おまけ」）不在 include 清单里 → 不收；渲染站 `liubin.org/promises-book/`（Asciidoctor 单页 363KB）的 h1~h4 层级 = 书序，可当结构 oracle（6 用語集 / 7 参考网站 / 8 关于作者 / 9 关于译者）。
6. **文件名洗全角用 `：`/`？`，别拿 `／` 顶替**：`专栏: xxx？` → `专栏：xxx？`（`?`→`／` 会得到 `then or catch／`）。
- **本例实测**：34 节点（4 章目录 + 30 文档）、14 图 CDN、toc-md PUT 0.5s；六查全绿（TOC 34==本地、错位 0、幽灵 0 docs30==TOC DOC30、word_count 30/30>0、回读 3 篇逐字符相等）。库 **85211548**（slug `promises-book-zh-930f798`）。⚠️ move-stack 57018723 返 `{}` → 挂账。脚本 + 说明：`examples/promise-book-adoc/`。

**坑 100：验证报告里的截图常写成「普通 markdown 链接」而不是图片语法——`yuque_rewrite_images.py` 会全漏，且路径可能是 macOS 绝对路径**（2026-11-23 swjybky/deepwrite 实战，4670 节点）
1. **`[前](2026-11-14-announcement-history/before-light-1200x900-14.png)` 这类是链接不是图**：脚本只吃 `![]()` 与 `<img src>`，一整棵 `test/` 报告树（56 md / 238 处 / 227 张图）会**一条都不改写**——图全留着相对路径，随后删图目录 → 满库死链；不删图则每张变占位文档。自写传图器同时吃三种写法：`MD_RE = (!?\[[^\]\n]*\]\()\s*([^()\s]+?\.(?:png|jpe?g|gif|webp|svg|bmp))`、`HTML_RE = (<img\b[^>]*?\bsrc=)(["'])([^"']+)`，`--area main|test` 分区跑 + `img_map` 断点续传。
2. **绝对路径变体不止 Windows**：报告里写 `/Users/wenjia/project/deepwrite/test/<dir>/<x>.png`（macOS 盘符前无盘符可剥，坑 51 的姊妹形态）——文件其实就在仓库内，用 `re.search(r"/deepwrite/(.+)$")` 剥前缀再按**仓库根**解析，30 处「本地缺失」当场归零。
3. **验收**：传图后全树扫「非 CDN 的图片行」必须逐条看过——本例 183 行图片相关里 121 行 CDN、62 行全是正文示例文本（`TEST.md` 的命名约定、skill 文档里的 `![description](images/filename.png)` 示例、设计文档目录树里的 `cover.png`/`<imageId>.png`），**这类不能改**，别为了「残留为 0」把示例文本改坏。

**坑 101：代码仓库的源文件入语雀后 body 被 ```lang 围栏整体包裹——逐篇回读比对必须先剥围栏**（同上，4269 篇）
1. 每个 `.ts/.vue/.json/.css` 文档的 body 都是 `` ```ts\n<原文>\n``` ``（`fmt_content` 按扩展名给围栏语言），**行尾还是 `\r\n`**。官方 `yuque_verify_readback.py` 不剥围栏 → 本例 4269 篇里约 **523 篇被标成「小差异」假失败**（看着像内容丢失）。自写比对：先剥首行 `` ```lang ``、末尾 `` ``` ``，再 `\r\n → \n`，然后才比字符串；**别用长度差判定**。
2. 全库 `word_count<=0` 允许的唯一例外是**二进制占位文档**（本例只有 `apps/desktop/build/icon.ico`：body = `<!-- 二进制文件 34.3 KB, 跳过内容导入(语雀 body 上限 4MB), 原文件见 GitHub -->`）。判据：body 只有 HTML 注释 → 属预期，记账本里写清楚；除此之外任何 0 篇都按事故查（同坑 36/坑 80 的 GBK 误判、坑 94/95 的空壳）。
3. **本例口径**：prep 5390 节点超单库 5000（`test/` 654 张验证截图 + 其余 29 张）→ 老板拍板「**图走 CDN 引用、不单独建节点**」→ 删 683 图 + 37 个空目录 = 4670 节点（401 目录/4269 文件）单库一次串行导入；34 个 md 改写 263 处引用 / 249 个唯一 URL；toc-md PUT 4670 行 21.4s；六查全绿（TOC 4670==DOC 4269+TITLE 401、全路径唯一 4269/4269、错位 0、幽灵 0、回读 0 异常）。用时 62 分钟、无 429。库 **85942268**（slug `deepwrite-5b77f277`，建库带 `--stack-id 57939054` 即入组）。
4. **第 2 版（2026-11-29 @ 4ff704c3，库 86177705，4530 节点，slug `deepwrite-4ff704c3`）**：上游 5 commit 全在测试与配置（control 工具 Windows 路径/管道归一、3 个测试 Windows 安全化、manifest 升 v1.9.2），代码零改动。图片口径沿用「CDN 引用、不建节点」：自写改写器吃掉三种图语法后 **45 篇 md / 38 处引用 / 34 张唯一图上传 0 失败**，删 34 文件 + 6 空目录 → 4530 节点（380 目录/4149 文件）。toc-md 一次 PUT 4529 行 243KB **27.7s**、失败 0、结构 PASS。**两处新教训**：① `check_ghosts` 查出 1 个幽灵（`293619784` 与 TOC 的 `293619810` 同名同正文，疑似 PUT 前重复写）——判据别只看数量，要确认幽灵 doc 在 TOC 里**零引用**再删（本例 progress 只登记了 293619810）；② 官方 `yuque_verify_readback.py` 仍不剥围栏，**343 条全是假差异**，自写归一化回读（剥 ```lang 围栏 + CRLF 归一）4149 篇：4145 逐字符相等 / 4 篇二进制跳过 / 0 差异。另：`--toc-md` 只认 `YUQUE_TOKEN_FILE`/`TOKEN_L91`，传了 `YUQUE_TOKEN_FILE` 也不要忘；`| tee` 会把脚本退出码吃成 0，判成功要看日志里的「=== 完成 ===」。
