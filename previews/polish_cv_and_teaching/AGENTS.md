# Agent Guidelines — lqmath1824.github.io（Qiao Li 的个人主页）

本仓库是 Qiao Li（李乔）的个人学术主页，基于 **al-folio v1.x** 架构（Jekyll + `al_folio_core` 主题插件 + Tailwind v4），由 GitHub Actions 在推送 `master` 时自动构建并部署到 GitHub Pages。

## 两条最高优先级决策（用户明示，务必遵守）

1. **已与上游 al-folio 脱钩，不再跟随上游更新。**
   - 不要运行 `bundle exec al-folio upgrade audit` / `overrides audit` / `report` 等升级审计命令。
   - 不需要维护 `.al-folio-overrides.yml` 覆盖清单，不需要关注 gem 上游版本漂移。
   - 不需要把改动"路由"回上游 gem 仓库；本仓库只做本地覆盖（`_includes/`、`_pages/`、`_data/` 等），这是最终形态，不是临时 fork。
   - Gemfile / Gemfile.lock / `_config.yml` 中的插件版本按现状冻结使用，除非用户明确要求升级。

2. **不需要本机验证，信任智能体的改动。**
   - 不要在本机运行 `bundle exec jekyll build/serve`、集成测试、Playwright、lint 等验证命令（本机 Ruby 2.6.10 也跑不动本项目）。
   - 不要做逐文件的详细本地复查；用户信任大部分操作是正确的。
   - 改完即提交推送，由 GitHub Actions CI 负责构建验证（可关注 Actions 结果，但不必在本地复现）。
   - 改动仍需认真、自洽、符合仓库现有约定——只是不需要花时间做本地验证。

## 项目结构与常见改动位置

- `_pages/` — 页面（about / publications / teaching / cv / blog / projects / news / interests/*）
- `_bibliography/papers.bib` — 论文库（新增论文写这里，由 jekyll-scholar 渲染）
- `_news/` — 新闻条目（每条一个 md）
- `_teachings/` — 课程页（front matter 含 schedule，可挂习题课讲义 PDF）
- `_data/` — 结构化数据：`cv.yml`（CV 内容）、`socials.yml`（社交账号）、`upcoming_events.yml`（首页近期活动）、`coauthors.yml` 等
- `_includes/` — 本地覆盖/自建模板（`head.liquid`、`upcoming_events.liquid`、`courses.liquid`、`cv/*.liquid` 都是自建或覆盖的）
- `_layouts/` — 本地覆盖布局（如 `course.liquid`）
- `assets/pdf/` — PDF 资源（CV、习题课讲义等；其中 `userCV.pdf` 由私有仓 `userCV` 的 GitHub Actions 自动同步，勿直接手动覆盖）

## 与私有简历仓（userCV）的半自动联动规范

本仓库（`lqmath1824.github.io`）负责**全面展示与个人特色**，独立私有仓库 `/Users/qlgwwww/Desktop/Main-Mathematics/userCV`（主文件 `userCV.tex`）负责**简明扼要、面向投递的 PDF 简历**。

**每次在本仓库新增或修改履历/学术内容时，AI 必须顺手检查是否需要同步更新 `/Users/qlgwwww/Desktop/Main-Mathematics/userCV/userCV.tex`，并严格遵守以下红线（绝不许把 `userCV.tex` 改乱）：**

1. **严禁新增、删除或重命名 `userCV.tex` 现有的大类（`\section*{...}`）与子小节（`\subsection*{...}`）**，严禁改动导言区样式、宏定义、页边距与排版结构。
2. **必须严格沿用 `userCV.tex` 现有的 LaTeX 格式、日期写法与信息颗粒度**；如某条内容是否该进简历、或某项事实（日期/状态/表述）存在不确定性，**先询问用户，不要擅自改动或编造**。
3. **不被 `userCV` 收录的内容类型，绝不往 `userCV.tex` 里写入**（如普通参会、普通听讲类讨论班、证书、近期预告、兴趣页面细节等）。
4. **不要把测试占位符、内部注释或网页专属字段带入 `userCV.tex`**。
5. **同步更新顶部时间戳**：若修改了 `userCV.tex` 实质内容，需同步更新 `\makecvtitle` 中的 `Updated <Month YYYY>`（如 `Updated December 2026`）。
6. **PDF 交付链路**：`userCV` 仓库配置了 GitHub Actions（`.github/workflows/sync-pdf.yml`），推送到 `userCV` 的 `main` 分支后会自动编译并推送 `assets/pdf/userCV.pdf` 到本仓库 `master`，触发站点重新部署；**不要手动跨仓拷贝二进制 PDF**（除非用户明确要求本地紧急同步）。

### 内容映射与颗粒度对照表

| 本仓库变动位置 | 是否同步 `userCV.tex` | `userCV.tex` 对应大类与严格格式 | 颗粒度与裁剪规则 |
| :--- | :--- | :--- | :--- |
| `_data/cv.yml` → `Education` | **同步** | `\section*{Education}`<br>`\cventry{YYYY -- YYYY}{Degree}{Peking University}{Beijing, China.}{}{}` | 只保留起止年份、学位、学校、城市；不写 `advisor`、`thesis` |
| `_data/cv.yml` → `Employment` | **按需询问/同步** | `\section*{Employment}`<br>`\cventry{YYYY.M -- YYYY.M}{\small <工作内容摘要>}{<公司/部门>}{<城市>}{}{}` | 用 `\small` 放精简摘要；不放泛称 `position`（如 `Short term intern project`）及内部项目代号（如 `highlights`），纯学术投递需确认是否保留 |
| `_bibliography/papers.bib` | **同步** | `\section*{Publications \& Preprints}`<br>`\cvlistitem{(with X.Last) Title, \emph{status.}}` | `userCV.tex` 可保留 `in preparation.` 手稿；主站只放已公开预印本/正式论文 |
| `_data/cv.yml` → `Talks` | **同步** | `\section*{Conference Presentations}`<br>`\cventry{Mon. YYYY}{Conference}{Institution}{City}{Role}{}` | 仅收录有报告/Poster 的会议；月份用英文缩写（如 `Aug. 2026`） |
| `_data/cv.yml` → `Grants` / `Awards` | **同步** | `\section*{Grants \& Awards}`：<br>`\subsection*{Awards}` 用 `\cvlistitem{Title \hfill Institution, YYYY -- YYYY}`<br>`\subsection*{Grants \& Fellowships}` 用 `\cventry{YYYY-YYYY}{Name}{Funder}{Location.}{}{}` | 与现有条目的机构/时间写法保持一致，不额外加金额 |
| `_teachings/*.md` | **同步** | `\section*{Teaching}`：<br>按 `role` 归入 `\subsection*{Teaching Assistant with Recitation Sessions}` 或 `\subsection*{Teaching Assistant}`<br>`\cvlistitem{\n  \textit{Course}, University\n  \hfill Mon. YYYY -- Mon. YYYY\n}` | 只写课程名、学校和起止年月；**不写授课教师、课程描述、每周安排或讲义链接** |
| `_data/cv.yml` → `Seminars & Activities` | **选择性同步** | `\section*{Activities}`<br>`\cvlistitem{\n  Role of \textit{Event}, Institution.\n  \hfill Mon. YYYY\n}` | **只收录 Organizer / President / Visitor 等重要角色**；`Participant` 级讨论班不收录 |
| `_data/cv.yml` → `Skills` | **同步** | `\section*{Skills}`：`Programming & Tools:` 每项用 `\skill{...}` 包裹；`Languages:` 与 `Interests:` 保持单行纯文本 | 不展开细节 |
| `Attended_Conferences`、`Certificates`、`Interests` 子页、`_data/upcoming_events.yml`、`_news/`、`_projects/` | **不收录** | — | **绝不写入 `userCV.tex`** |

## 分支预览与部署工作流

- **正式部署（`.github/workflows/deploy.yml`）**：push 到 `master` / `main` 时构建 `_site` 并发布到 `gh-pages` 根目录 `/`。已配置 `concurrency: gh-pages-deploy` 和 `clean-exclude: previews/`，避免与预览部署并发冲突或误删仍在预览的分支目录。
- **分支预览（`.github/workflows/preview.yml`）**：push 到除 `master` / `main` / `gh-pages` 外的任意分支（且命中站点文件路径）或手动 `workflow_dispatch` 时触发，使用 `--baseurl "/previews/<slug>"` 构建并发布到 `gh-pages/previews/<slug>/`（`clean: true` 仅清理该子目录），同时在 Actions 运行页的 **Summary** 中输出可点击的首页与 `/teaching/` 预览链接（`https://lqmath1824.github.io/previews/<slug>/`）。
- **预览清理（`.github/workflows/preview-cleanup.yml`）**：删除远端分支时自动移除 `gh-pages` 上对应的 `previews/<slug>/`（仅在该 workflow 已合入默认分支 `master` 后生效）。
- **标准流程**：
  1. 在工作分支/worktree 提交改动后执行 `git push -u origin <branch>`；
  2. 等待 `Deploy branch preview` 完成，打开 Actions Summary 里的预览链接确认效果；
  3. 确认可行后将分支合入 `master` 并推送（自动更新正式站 `/`）；
  4. 执行 `git push origin --delete <branch>` 删除远端预览分支（自动清理 `previews/<slug>/`）。
- **注意事项**：
  - GitHub Pages 站点发布大小硬上限 **1 GB**，预览会多占一份 `_site`（含 PDF），用完及时删分支即可；
  - 预览地址知道 URL 即可公开访问，`robots.txt` 中 `Disallow: /previews/` 仅阻止搜索引擎抓取，不是访问密码；
  - 在 `deploy.yml` 的 `clean-exclude: previews/` 首次合入 `master` 之前，若 `master` 触发部署（如 `userCV` 自动同步 PDF），会临时清掉 `gh-pages` 上的预览产物（不影响分支源码）；合入后不再发生。

## 架构要点（理解用，不影响上述决策）

- 运行时逻辑在 `al_folio_core` 等 gem 里；本仓库通过本地 `_includes/`、`_layouts/` shadow 覆盖来定制渲染，这是仓库已确立的做法。
- 功能开关在 `_config.yml`：`search_enabled`、`enable_math`、`enable_darkmode`、`enable_masonry` 等。
- 部署：详见上方「分支预览与部署工作流」。

### al-folio v1 渲染机制速查（原 CLAUDE.md 保留内容，做高级改动时有用）

- **功能是两层门控**：站点级 `_config.yml` 开关（`enable_math`、`search_enabled` 等）+ 页面级 front matter（`chart.*`、`mermaid.*`、`tikzjax`、`giscus_comments` 等）。开关/插件缺失时标签静默输出空串，不会报错。
- **`_includes/plugins/*.liquid` 是薄包装**：调用各插件 gem 的自定义 Liquid 标签，只有"插件在 plugins 列表 + 开关打开"两者都满足才渲染。常用映射：`al_search_assets`→al_search（Cmd-K 搜索）、`al_math_styles/scripts`→al_math（MathJax）、`al_icons_styles`→al_icons、`al_folio_cv_render`→al_folio_cv、`al_folio_distill_render`→al_folio_distill、`al_charts_scripts`→al_charts、`al_img_tools_styles/scripts`→al_img_tools。
- **两份清单需保持一致**：`Gemfile`（固定版本）与 `_config.yml` 的 `plugins:` 列表；增删插件要同时改两处。
- **v1 配置契约**（`al_folio.api_version: 1`、`style_engine: tailwind`、`tailwind.{version,css_entry,preflight}`、`distill.{engine,source}`）由 `al_folio_core` 构建时校验，不要删除这些键。
- **第三方库 CDN + SRI**：`_config.yml` 的 `third_party_libraries:` 块按需注入 JS/CSS（MathJax、tocbot、mermaid、highlight.js 等），有版本和完整性哈希。
- **搜索索引**：`al_search` 在构建时从内容生成索引，`search_enabled: true` 时 Cmd-K 可用。
