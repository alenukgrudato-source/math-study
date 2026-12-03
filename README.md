# math-study
数学自习室 V0.2.0
面向浙江职教高考的本地优先学习 Web App。移动端优先，原生 HTML/CSS/JS，不需要 npm 安装依赖或构建。按用户提供的 13 个板块、72 条大纲条目录入，另有 7 条前置补习条目。考试范围未经官方核验。

已实现
首页、课程与练习、学习档案、个人空间及独立答题页。透明玻璃风格、3 种主题、自定义壁纸、玻璃透明度和每日目标。
IndexedDB：原件、手动题库、答题记录、设置、旧版记录。PDF/图片原件保存、查看/下载、分类和删除。非安全可预览格式仅下载。
15 道内置体验题，选择题自动判断、填空/解答题自评、错题复做。示例不计入真实统计。真实题库需要手动录入；非完整题库。
ZIP 全量备份：未压缩 ZIP（便于离线、无需依赖），原件 SHA-256 去重、CRC 校验；先验证全部文件再事务性恢复；恢复前发起安全备份下载，并请求确认。云会话和凭证排除。
Supabase 云快照：邮箱密码登录，私有 Storage，原件按 SHA-256 去重、版本清单，保留 2/3/5/10 份清单，应用打开时按设置检查自动备份。首次需手动备份。可跨设备按快照恢复，不是实时同步。
旧版 math-room-2 JSON 导入；同源旧版 localStorage 检测；附加旧原件迁移脚本。
PWA manifest + service worker，本地资源缓存，不依赖 CDN。
本地测试与部署
在项目目录运行 python -m http.server 8000，用浏览器打开 http://localhost:8000。不要直接双击 index.html，因为 ES modules、IndexedDB、PWA 在 file:// 上可能不能正常运行。npm test 可执行无需外部依赖的核心测试（Node 22）。

Cloudflare Pages：将解压后的项目文件上传到 GitHub 仓库根目录（保证 index.html 在根目录）。创建 Pages 项目，选择对应私有仓库和分支；框架预设 None，构建命令留空，输出目录为 .，不配置任何密钥。也可将该静态目录直接部署。部署后使用固定 HTTPS 地址；浏览器的站点数据按 origin 隔离，换域名需先备份再恢复。私有 GitHub 仓库不会自动保护部署网址，如需只供本人访问，另行配置 Cloudflare Access。发布不包含任何个人题库、原卷或凭证。

Supabase 设置（可选）
推荐创建独立 Supabase 项目，不改动你已有其他应用的云服务。无需管理 Access Token。

在新项目 SQL Editor 执行 supabase-setup.sql。它创建私有 bucket math-study-backups-v2，并为 authenticated 用户设置按用户 UUID 隔离的读取、上传、快照清理权限。若发现同名公开 bucket 会报错；先确认私有并检查其他策略，不要盲目运行。该脚本不删除其他 bucket 或表。
在 Authentication → Users 创建你自己的邮箱/密码用户，确认该用户可登录。个人使用可在 Auth 设置关闭公开注册。不要把密码或管理密钥交给 AI。
从项目设置获取 Project URL 和 Publishable Key（也支持旧版 anon key）。禁止 sbp_ 管理令牌、sb_secret_、service_role 写入网页、仓库或备份。
打开数学自习室 → 我的 → 数据管理 → 连接配置；填写上述公开连接参数与自己的邮箱登录信息。密码不保存，访问/刷新会话保存在本地 IndexedDB，不进入 ZIP/云快照。
先上传一个测试文件，执行立即备份，在 Supabase Storage 验证对应用户 UUID 文件夹中存在 blobs 和 snapshots。另一个浏览器使用同一用户连接后，先云端恢复测试，核对文件与记录。确认后才迁移真实试卷。
开启自动备份前先完成一次手动备份。每 1/6/12/24 小时检查，只在网页运行且联网时执行；关闭浏览器不保证执行。新设备首次连接不自动上传空数据。恢复后暂停自动备份，需重新启用。
云端数据使用 Storage 中的 JSON 清单+原件对象，不另建 PostgreSQL 业务数据表；这是快照备份而非同步数据库。原件不会每次重复上传。为了避免不同快照共享原件时误删，自动清理只删除旧清单，不清理孤立 blobs；长期使用请关注 Storage 容量。未实现断点续传，较大文件在移动网络上可能失败；单个文件限制 50 MB，Supabase 套餐及 bucket 可有更低限制。备份不是端到端加密；有项目管理权限的人可能访问数据。建议保留独立 ZIP。Supabase 真实服务尚未连接，SQL/RLS、登录和云恢复需部署后用测试用户验证。

旧版迁移（不要先删除旧网页）
旧版原有“导出完整备份”生成 math-room-2 JSON，只含题库和学习记录，不含原始试卷文件。新版数据管理 → 导入备份 / 旧版 JSON，合并导入。旧考试详情、未完成任务等作为历史原始记录保留，不会假装已经恢复为可继续的新版任务。
附件存于旧版 IndexedDB math-room-materials / drafts，题库存在 localStorage math-room-preview-2。手机 Agent 可把 tools/legacy-export.js 注入旧 HTML 的 </body> 前（放在 <script>…</script> 内），在原本可以访问旧数据的浏览器和原地址运行，使用新增按钮导出含附件的 JSON，再导入新版。旧版 file:// 若另存路径会丢失原存储访问权限，先保留原地址/原文件，必要时手动导出原件。脚本不上传任何东西，不复制 API Key。无法读取的附件不会凭空恢复。不同来源地址无法自动访问彼此的 IndexedDB。
迁移时旧版宽泛的知识分类只映射至对应章节，不臆测精确子知识点。概率与统计 旧分类保留待分类。旧考试原始详情可在数据管理导出。相同旧备份重复导入会覆盖同 ID 数据；不建议反复导入变化后的历史备份，以免累计重复旧作答记录。
当前局限 / 后续
V0.2 不含 AI 识题、AI 分步讲解、多模型 API、完整整卷考试/计时、正式知识讲解、自动学习计划调度；这些留给 V0.3/V0.4。没有假按钮冒充真实 AI 功能。原卷与结构化题库暂时分开管理。
CSS 玻璃是 Web 的近似效果，不是苹果原生材质。旧设备可能自动降级。PWA 首次在线访问后才有离线缓存；更新 service worker 等所有旧页面关闭后生效。升级时修改 sw.js CACHE 版本并保证文件清单完整。
浏览器本地数据可能因清理站点数据、空间不足、系统回收等丢失。ZIP/旧 JSON 导入上限 400 MB，移动浏览器还可能因内存不足失败。较大量试卷应先验证备份恢复，再继续扩容，不建议将此版本作为唯一数据副本。
题库题目用文本/Unicode 数学符号显示，尚未接入 LaTeX 数学排版引擎。
本项目未实际部署或提交到你的 GitHub。核心测试 npm test 通过情况见交付说明；真实手机 PWA、IndexedDB、跨设备 Supabase 端到端流程仍需验证。
主要文件
src/curriculum.js：原大纲及示例
src/database.js：本地事务及 Blob 保存
src/backup.js / src/zip.js：备份清单、校验及 ZIP
src/cloud.js / supabase-setup.sql：可选云备份与权限
src/migration.js / tools/legacy-export.js：旧数据迁移
src/app.js / styles/：页面与视觉系统
