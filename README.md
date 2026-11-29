# ARC-BRES SNS — 11.29blank

## 中文：本版改动

本版基于 11.26，开发日期 2026-11-29。仅调整成员名单的初始化和读取：`test` 使用提供的七列表头，按字段名称读取“氏名、rm_id、rm_link”。researchmap 分类更新、首次历史基线、News/Publication、Gemini 提示词、Drive 图片转 JPEG、GitHub 图片 URL、Facebook/Instagram 发布、X 辅助发布和审核规则保持原有框架。

本仓库提供本版完整代码，支持空白表格安装及兼容的旧项目升级。不包含个人账号凭证、默认成员或私人资源 ID。源码中的 1116 表结构、1126 内部函数和按工作簿保存的状态标记继续保留，以兼容既有历史，当前版本号为 **11.29blank**。

## 从空白 Google 表格开始

1. 新建 Google Sheets 表格，打开“扩展程序 → Apps Script”。
2. 仅安装完整 **Code.gs** 和 **appsscript.json**。Code.gs 已包含完整功能，不需要另行导入开发模块或旧版辅助文件。
3. 运行 **setupSns1129Blank**，根据 Google 页面完成首次授权。初始化不需要 Meta、GitHub 或 Gemini 凭证，不会发帖、上传图片或安装定时任务。
4. 返回并刷新表格，使用 **Social media** 菜单。脚本创建成员表、11 个 researchmap 分类、News、Publication、图片清单、发送记录、预览、X 队列以及 `_SNS_Setup_1129blank`。
5. 独立 GAS 项目需先配置自己的 SNS_SPREADSHEET_ID；绑定脚本自动识别当前表格。若继承的属性指向另一张表，先检查并清除错误目标再初始化，不会静默写入别人的表格。

`appsscript.json` 沿用原有权限：Google 表格管理、Drive 只读、外部请求及任务管理。初始化默认 DRY_RUN；重复初始化保留历史和凭证，并返回预览模式。升级时可能保留旧 `_SNS_Setup_1126`，当前设置报告以 `_SNS_Setup_1129blank` 为准。

## 成员表格式

`test` 第一行严格采用：

| 研究部門 | 研究室 | 職名 | 氏名 | ふりがな | rm_id | rm_link |
| --- | --- | --- | --- | --- | --- | --- |

从第二行开始填写。运行初始化函数会自动创建上述表头，无需另外导入模板文件。

- **氏名**：研究人员姓名，允许日文或英文；它用于数据归属，不代替论文作者列表。
- **rm_id**：researchmap 个人标识，保留原有大小写。不要在此列填写完整 URL。
- **rm_link**：完整的 researchmap 个人主页 URL，例如 `https://researchmap.jp/profile_id`。允许末尾斜线、查询参数和锚点；单个整格超链接也可读取。最稳妥的方式是直接粘贴完整地址。
- ID 和链接可只填一项；两者同时填写时必须指向同一个人。有 ID/链接却没有姓名会提示具体行号。
- 部门、研究室、职名、ふりがな及额外的状态/备注列保留，不参与抓取。没有 ID 和链接的名单行暂时跳过。
- 同一个 ID 重复出现、ID 与链接冲突、非 researchmap 网站或非个人主页链接，会在发送首个抓取请求之前报错。URL 中的主页标识不会被强制转换成小写。
- 脚本按表头名称识别字段；已有正确成员表不会被初始化改写。无需增加英文姓名列。

旧版空白的两列表头会更新为七列。对于仅包含 researcher_name/researcher_id 的已填写旧表，程序先校验，再在左侧增加七列：新数据位于 A:G，原两列完整保留在 H:I。若旧表还有其他已填写字段，则停止并要求人工整理，避免错位覆盖。原有格式表中的额外列不会被这样迁移。

## researchmap 更新与预览

1. 填好成员表后，运行 **syncResearchmap1129Blank**，或菜单 **Update researchmap**。
2. 实际抓取和前置校验使用同一份已校验名单；运行过程中新增的成员留到下一次导入。
3. 数据更新到11个分类表；论文进一步更新 Publication 并刷新 SNS 状态。在 DRY_RUN 下不会调用 Meta 发帖。
4. 第一次完整成功的论文导入记录为历史基线，不批量发送旧论文。部分论文获取失败不会完成首次基线；首次成功但没有论文也会记录初始化完成。
5. 只需要刷新 SNS 草稿时，运行 **previewSns1129Blank**。这个入口不重新抓取 researchmap。

researchmap 更新不需要 Meta、GitHub 或 Gemini 凭证。真实获取仍取决于输入的主页是否存在、公开资料及服务响应；本版没有修改旧抓取器的分页、更新和异常保护逻辑。完整导入需要11个分类均正常时才能得到全部资料；论文导入不完整时会阻止首次基线完成。

## SNS 配置和使用

配置参考 config-properties.example.json。所有真实凭证只保存到使用者自己的 **Script Properties**；GAS 页面不允许空值时，不创建尚未使用的属性行。

- Meta：自己的应用、Facebook 主页、Instagram 专业账号、System User/Page 令牌和必要身份配置。没有预置令牌；本版不会替使用者办理平台授权，也不保证令牌永不失效。
- Gemini（可选）：META_GEMINI_API_KEY 和自己的可用 META_GEMINI_MODEL。保留原提示词，自动生成的 summary 仍为 DRAFT，需人工审核；也可以人工填写 summary。
- 图片：SNS1116_DRIVE_FOLDER_ID，以及自己的 SNS1116_GITHUB_OWNER、SNS1116_GITHUB_REPO、SNS1116_GITHUB_BRANCH、SNS1116_GITHUB_TOKEN。

News 手动维护新闻；Publication 接收 published_papers 的论文元数据。继续使用原有 news_pic、审核状态、approval_hash、发送记录和重复保护。

1. 在 news_pic 填写 Drive 文件名、文件 ID 或链接，多图使用逗号分隔。设置 SNS1116_SELECTED_KEY 选择具体内容（新闻 `news:<id>`，论文使用 paper_key）。
2. 确认图片适合公开后启用 SNS1116_ENABLE_IMAGE_UPLOAD=yes，运行 **prepareSelectedImages1129Blank**。GAS 读取原图、真实转换 JPEG、上传公开 GitHub 仓库并记录哈希命名的 URL。原图不被覆盖。
3. 查看转换图，将图片清单中对应 review_status 改为 APPROVED。检查文案后运行 **approveSelectedText1129Blank**，再运行预览。文本或图片引用改变后需要重新审核。
4. 负责人检查账号、预览和审核结果后，明确设置 SNS_MODE=LIVE 和 SNS1116_ENABLE_PUBLISH=yes，运行 **syncCombinedSns1116**。Facebook 与 Instagram 分别调用接口发布，Instagram 的处理可能需要后续运行继续完成。已有 SENT 或不确定请求不会被盲目重发。
5. X 仅生成官方编辑链接和图片地址；使用者自行打开、附图并点击 Post，随后记录发送状态。没有 Buffer 或收费 X 发布 API，也没有自动保存 X 草稿箱。

原有图片限制沿用：PNG/JPEG/BMP 输入，真实 JPEG 输出，不自动裁剪、加边或缩放；保守 JPEG 检查为最大4MB、宽320–1440、宽高比0.8–1.91。原有历史 BASELINE 不会仅因批准而重发；如确需发布旧记录，使用原有明确选中内容的排队功能，不能重置已尝试/SENT记录。

初始化和代码替换不会自动安装定时任务。installCombinedPreviewTrigger1116 可在预览模式下单独安装15分钟 SNS 扫描；该任务本身不更新 researchmap，也不准备新图片。启用任何发布任务前，应处理其他旧项目的任务，避免并行重复发送。

## 本仓库的五个文件

- **Code.gs**：完整程序。
- **appsscript.json**：GAS 运行配置和权限声明。
- **README.md**：中英双语安装、配置及使用说明。
- **config-properties.example.json**：空白配置参考；不作为实际凭证文件导入或提交。
- **.gitignore**：辅助排除本地凭证、私有数据和运行记录。公开上传前仍需检查实际文件内容。

## 版本与测试概要

11.29blank 增加七列成员表初始化、按表头读取、ID／链接一致性检查及旧两列名单迁移。保留既有 researchmap 和 SNS 处理框架。

本地模拟测试已覆盖空白及独立项目安装、ID／链接输入、重复或冲突检查、迁移保留、增量导入、历史基线和审核保护；图片、Meta 发布、Gemini 及 X 队列的核心逻辑通过回归检查。另已在 Google Apps Script 实测成员表迁移、公开 researchmap 读取、分类增量检查和预览，运行成功并保持 DRY_RUN。

本版没有重新执行真实 SNS 发帖、发布图片上传或 Gemini 生成测试。本地模拟结果不代表使用者账号已经获得发布权限。仓库不包含真实人员名单、资料数据、账号凭证、私人文档地址或实际运行日志。

## English: installation and member list

This release adds the seven-column member list to 11.26. Install only **Code.gs** and **appsscript.json** in Apps Script opened from a blank Google Sheets file. Run **setupSns1129Blank**, complete Google's permission steps, and reload the spreadsheet. Setup creates the required sheets in preview mode, with no account credentials, uploads, posts or scheduled jobs.

Keep these headers in **test**: 研究部門, 研究室, 職名, 氏名, ふりがな, rm_id, rm_link. Fill rows from row 2.

- **氏名** is the person's name. Japanese or English is fine; no separate English-name column is required.
- **rm_id** is the researchmap profile ID, with its original case. **rm_link** is the full profile URL.
- Supply either the ID or the URL, or both if they match. Rows without either are skipped. A linked entry needs a name.
- Department, lab, job title, kana and extra status/notes columns remain available for people to maintain. The importer does not use them.
- Fields are found by header name, not by a fixed column number. Duplicate IDs, conflicting values and invalid URLs stop the import before any request is sent. Use plain full URLs for the simplest input; whole-cell rich-text links are also supported.
- An empty old two-column template changes to the new layout. A populated simple old list is validated and moved into the new fields, while its original cells are kept in H:I. More complex old layouts are held for manual review.

Run **syncResearchmap1129Blank** to fetch and update researchmap data. This does not require social platform credentials. The first complete paper import becomes history; later papers enter review. A failed first paper import does not complete the baseline. Run **previewSns1129Blank** to refresh SNS drafts without fetching researchmap again.

## English: publishing

Each user must add their own Meta permissions/tokens, image folder and GitHub repository settings in Script Properties. Gemini is optional; generated summaries stay DRAFT until review. The original News/Publication, image conversion, publishing and safety checks are preserved. Versioned 1116 tables and 1126 internal helpers/state keys remain for compatibility; the release is **11.29blank**.

Select a story with SNS1116_SELECTED_KEY. Run **prepareSelectedImages1129Blank** only after enabling public image upload. Check the resulting JPEG and approve its image record. Review the text with **approveSelectedText1129Blank**, then refresh previews. Formal publishing needs the explicit LIVE and publish-enable settings. **syncCombinedSns1116** sends eligible Facebook and Instagram content through their separate APIs. Some Instagram steps continue on later runs. X still needs a person to attach images and click Post.

No timers are installed by setup. The optional 15-minute preview scanner does not refresh researchmap or upload new images. Keep production credentials out of shared code and worksheets.

## English: repository files and test scope

This repository contains only five files: Code.gs, appsscript.json, README.md, config-properties.example.json and .gitignore. Only the first two are installed in Apps Script. The JSON example lists configuration names with empty private values; each user saves real values in their own Script Properties. No teacher names, actual profile IDs, account credentials, private spreadsheet links or run records are included.

The local checks covered blank/standalone setup, member input and validation, legacy migration, incremental imports, historical baselines and review protections. The preserved image, Meta publishing, Gemini and X queue code passed fixture regressions. Installation, member migration, public researchmap retrieval, incremental checks and draft previews also passed in Google Apps Script with DRY_RUN enabled.

No live social posts, publishing-image uploads or Gemini generation were repeated for this release. Fixture tests do not prove that a new user's accounts are ready to publish. Each user must configure and verify their own permissions and credentials.
