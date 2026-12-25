# WorkBuddy_Obsidian_DeploymentSkill
把「Obsidian 本地仓库 + WorkBuddy AI 整理员」组合成一套自生长的个人知识库：链接随手存、AI 自动拆笔记并按大概念归类、每周定时收集与巡检、周报可视化呈现。本 Skill 同时封装了该流程的已验证规范、可复制指令、自动化脚本和整套线上教学材料。

- 公开在线教程：https://workbuddy.link/p/CsmBjUOdGtOe9NdTXXZo5n

- Skill 里有什么
路径.                        内容
SKILL.md ——>主入口：         模式 A（搭建/维护知识库）、模式 B（产出教学材料）、安全边界与资源索引
references/知识库规范.md.    权威规范：01–07 分工、frontmatter、标签、双标准大概念归类、备份清理、定时任务、是/否按钮、周报
references/笔记模板.md       统一笔记模板
references/可复制指令集.md    教程中 0–9 号全部可复制指令
references/定时任务配置.md    三个定时任务完整提示词与协同关系
references/教学材料制作流程.md  PPT / Word / 在线页 / 飞书导入的复现步骤与踩坑记录
scripts/init_kb.py          一键生成全中文目录、模板、规范、推荐学习与周报骨架（不覆盖已有文件）
scripts/verify_kb.py        校验目录、命名、frontmatter、四标题、大概念对齐与唯一入口、双链断链
assets/示意图/               6 张 SVG 示意图（界面图均标注「界面示意图 · 非真实截图」）
assets/教学材料/              完整教程成品与 PPT 源文件


教学材料成品
均在 obsidian-workbuddy-kb-tutorial/assets/教学材料/：
- Obsidian_WorkBuddy_个人知识库教程.md — 14 节正文 + 2 个附录，指令可直接复制
- Obsidian_WorkBuddy_个人知识库教程.pptx — 18 页线上教学课件
- Obsidian+WorkBuddy个人知识库教程台词稿.docx — 与 18 页逐页对应的口语化讲师台词
- 在线教程.html — 网页版，已发布为上方公开网址
- 飞书文档导入说明.md — 导入飞书的步骤与图片处理方案
- ppt源文件/ — DESIGN.md、18 个 .slide、generate.mjs、SVG 素材
  
怎么调用这个 Skill
直接说需求即可，例如：
- 「用 obsidian-workbuddy-kb-tutorial 帮我在 <新仓库路径> 搭一套个人知识库」
- 「按这个教程 Skill 处理我的收件箱，并按大概念归类」
- 「按教程 Skill 生成一套线上教学 PPT 和讲师台词」
也可以把 zip 发给别人，解压到 ~/.workbuddy/skills/ 后即可在其 WorkBuddy 中使用。
注意
- Skill 已通过结构校验；init_kb.py 与 verify_kb.py 均已在临时目录与真实知识库上测试。
- 用 verify_kb.py 检查真实知识库 KnowledgeBase_aiObsidian 时发现 1 篇收件箱旧笔记不符合规范：01 收件箱/DeepSeek+RAGFlow本地部署个人知识库-喂饭教程笔记.md（缺少日期前缀、type、status 和四个标准标题）。未擅自改动，可按需处理。
- 飞书文档未直接创建，请以 Markdown 导入说明为准；界面图为示意图，非真实软件截图。
