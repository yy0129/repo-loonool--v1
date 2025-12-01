LOONOOL · 商业图片审核系统 · V1 需求文档
0. 文档信息
	•	文档名称：《LOONOOL · 图片审核空间系统 · V1 需求文档》
	•	版本：V1.0 · Final
	•	作用：
	•	这是 LOONOOL V1 产品设计与开发的唯一根文档
	•	工程、设计、AI 操作工程师、后续手册都以此为基础，不另起炉灶。

1. 产品定位
LOONOOL = 图片审核空间（Image Review Space）
在 AI 时代，生成图片变得极其容易，但：
	•	哪张图能用？（风险、合规、品牌、场景）
	•	哪张图应该用？（团队判断与共识）
	•	谁来拍板，如何留下责任链与证据链？
LOONOOL 提供一个 “图片审核空间”，帮助团队在图片对外使用前：
	•	按任务管理图片（Task）
	•	多图对比（Image Review）
	•	团队讨论（Discussion）
	•	形成证据链（Evidence）
	•	借助 AI 工具分析（Analysis Tools）
	•	最终选出可用图片并导出（Export Results）
	•	通过证据裂变（Online Preview）带来新用户。

2. 核心对象与结构
2.1 空间 Space（审核空间 / Review Space）
	•	一个 Space = 一群人 + 一组任务 + 一段期间的视觉审核合作。
	•	Space 包含多个 Task，每个 Task 包含多张图片（最多6张）。
	•	当前 V1：  结构为 Space → Task → Image
	•	未来 Enterprise 版可扩展为：Space → Project → Task → Image。

2.2 任务 Task
	•	Task = 一次具体的视觉审核决策：
	•	“某次主图选图”
	•	“某次包装图审核”
	•	每个 Task 下：
	•	1–6 张图片
	•	一段团队讨论
	•	一组审核证据（Evidence）
	•	最终可能选出一张 Final 图片。

2.3 图片 Image
	•	Task 下的候选图片。
	•	每张图片代表一个“视觉方向”（风格方向），而不是纯版本号。
	•	Task 中最多 6 张图片。
	•	某一张可以被设为 Final，用于导出和实际使用。

2.4 证据 Evidence
	•	审核依据：
	•	AI 工具运行结果（风险/风格/市场分析）
	•	用户上传证据（PDF、截图、链接、文字分析）
	•	每条 Evidence 可以：
	•	在右侧 Evidence 区查看
	•	生成一个在线预览页面
	•	一键分享给外部（裂变入口）

2.5 分析工具 Analysis Tools
	•	一组 AI 工具，用于生成结构化 Evidence，辅助决策。
	•	三大类：
	•	Risk Tools（风险工具）
	•	Style Tools（风格工具）
	•	Market Tools（市场工具）
使用流程：
	•	用户点击工具 → 工具弹出动态结果 → 用户可点击“保存为证据” → Evidence 区出现一条证据条目。

2.6 讨论 Discussion
	•	Task 下的文字讨论流。
	•	支持：
	•	用户输入文字
	•	@成员
	•	系统消息（上传图片、生成证据、工具使用、任务变化）
	•	邀请成员（Invite Members）入口
V1 中讨论区不上传图片，只做记录与交流。
 所有正式文件都通过右侧「上传证据 Add Evidence」进入证据链。

3. 页面列表（Page Overview）
	•	首页 Home
	•	我的空间 My Spaces
	•	审核空间 Review Space
	•	证据在线预览 Evidence Preview
	•	帮助中心 Help Center
	•	登录 / 注册 Login / Sign Up
	•	404 / 错误页
下面按页面逐个定义。

4. 首页（Home）
4.1 目标
	•	说明 LOONOOL 是什么（图片审核空间）。
	•	引导用户：
	•	登录 / 注册
	•	创建新的审核空间。
4.2 结构
1) 顶部导航栏：
	•	左：Logo + 文案：LOONOOL · 图片审核空间
	•	右：
	•	登录（Login）
	•	注册（Sign Up）
	•	帮助中心（Help）
2) 主视觉区域：
	•	标题（示例）： 用 LOONOOL 审核你的图片，做出可放心使用的视觉决策。
	•	副标题： 上传图片 · 团队一起看 · AI 提供证据 · 一张图被确认可用。
	•	主按钮：
	•	「创建图片审核空间」（Create Review Space）
	•	未登录时跳至注册/登录
	•	登录后 → Create Space → 跳转到 Review Space 页面（空状态）
3) 功能简介区域（简要列出）：
	•	多图对比（图片审核区）
	•	团队讨论（讨论区）
	•	审核证据链（Evidence）
	•	AI 分析工具（Analysis Tools）
	•	导出结果（Export）
4) 底部页脚：
	•	链接：帮助中心、隐私、条款、联系我们。

5. 我的空间（My Spaces）
5.1 目标
	•	列出用户参与的所有审核空间。
	•	作为进入 Review Space 的入口。
5.2 内容结构
	•	顶部标题：我的空间 My Spaces
	•	列表形式，每行一个 Space：
每个空间条目显示：
	•	空间名称（Space Name）
	•	创建者（Owner）
	•	任务数量（Task count）
	•	最近更新时间（Last Updated）
	•	状态（可选：活跃 / 已归档）
	•	「进入空间」按钮（进入 Review Space）
行为：
	•	点击空间名称或“进入空间” → 打开对应的 Review Space 页面。
	•	可以在这里增加未来功能（删除 / 归档等），V1 可简化为只读列表。

6. 审核空间（Review Space）
6.1 左侧 · 任务侧栏（Task Sidebar）
6.1.1 上传图片 Add Images
	•	点击按钮 → 系统打开文件选择窗口。
	•	支持选择多张图片。
	•	第一张图片触发空状态 → 审核空间激活（四区点亮）。
	•	上传行为逻辑参见 6.3。
6.1.2 任务列表 Task List
	•	每个 Task 一行：
	•	Task 名称（默认：任务1、任务2…）
	•	标记该 Task 是否已有 Final 图片（如✅）
	•	点击任务 → 切换当前 Task
	•	中间 Image Review 和 Discussion 都切换上下文
	•	右侧 Evidence 区也切换到对应 Task。
6.1.3 导出结果 Export Results
	•	点击 → 导出当前空间所有任务的 Final 图片。
	•	无 Final 图片的任务不导出。
	•	导出形式：
	•	zip 包
	•	每个 Task 一个文件夹，文件夹内放该 Task 的 Final 图片。

6.2 中间 · 审核主舞台（Review Stage）
6.2.1 图片审核区 Image Review
空状态：
	•	未有图片 → 中间偏上显示一个大区域：
	•	“将图片拖拽到这里开始审核”
	•	“或点击左侧上传图片 Add Images”
有图片后：
	•	在当前 Task 下展示所有图片（最多 6 张）
	•	图片以网格形式排列（2–6张自动布局）
	•	点击可放大预览（全屏或弹窗）
	•	支持拖拽图片进入该区域以增加候选图（直到 6 张）
设为 Final 行为：
	•	每张图片上方或右上角有「设为最终图片」（Set as Final）
	•	点击后：
	•	Final 标记显示在该图片上
	•	该 Task 的 final_image_id 记录此图 ID
	•	Discussion 中写系统消息
	•	右侧 Summary 更新为「已选定最终图片」
	•	导出时会包含此图

6.2.2 讨论区 Discussion
功能：
	•	用户可以输入文字消息，用于讨论当前 Task。
	•	不支持图片 / 文件上传（避免混淆证据链）。
	•	支持 @成员。
	•	顶部有「邀请成员 Invite Members」按钮：
	•	点击 → 生成邀请链接（指向当前 Space）
	•	未登录用户访问 → 登录/注册 → 加入 Space
	•	已登录用户访问 → 直接加入 Space
自动插入系统消息：
	•	上传图片：
	•	系统：{用户} 上传了图片《xxx.png》到任务1。
	•	使用工具：
	•	系统：{用户} 使用了分析工具【风格分析】。
	•	上传证据：
	•	系统：{用户} 上传了证据《亚马逊图片规则.pdf》。
	•	新任务自动创建：
	•	系统：任务1已满（6/6），已自动创建任务2。

6.3 上传 & 任务规则
规则 1：首图上传 → 创建任务1
	•	第一张图片上传成功后：
	•	创建 Task 1
	•	Left：Task List 出现“任务1”
	•	中间：Image Review 显示图片
	•	Discussion 显示系统消息
	•	右侧区域点亮（见 5.2）
规则 2：任务最多 6 张图片
	•	1–6 张图片都会加入当前 Task 的图片集合。
	•	每次增加图片，执行“从1变2变3”的轻量动画。
规则 3：第7张图 → 新建任务
	•	当当前 Task 已有 6 张图片，再上传一张或拖拽一张图片：
	•	自动创建 Task 2
	•	该图片放入 Task 2
	•	任务切换至 Task 2
	•	系统消息提示上述行为。

6.4 右侧 · 审核依据与工具（Evidence & Tools）
6.4.1 审核依据 Evidence
用于展示当前 Task 的证据链。
内容包含：
	•	Summary Card（总结卡片）
	•	任务名称
	•	当前 Task 图片数量（例：4/6）
	•	已生成证据数量（例：5 条）
	•	使用过的工具分类
	•	多少成员查看/使用过证据
	•	是否已经选出 Final 图
	•	AI 综合建议（如推荐某张图片方向）
	•	Evidence List（证据列表）
	•	每条 Evidence 显示：
	•	标题（工具名或上传名）
	•	类型（风险/风格/市场/外部证据）
	•	上传/生成者
	•	时间
	•	摘要
	•	「查看详情」按钮（展开）
	•	「复制预览链接」Share 按钮
每条 Evidence 都可以生成一个在线预览页（Evidence Preview）。

6.4.2 上传证据 Add Evidence
这是正式证据的上传入口（右侧中部）。
支持：
	•	上传图片（非任务候选图，而是证据图片）
	•	上传 PDF / 文档
	•	添加外部链接（自动抓取标题+摘要）
上传后：
	•	在 Evidence List 中新增一个 Evidence 卡片
	•	在 Discussion 中插入系统消息
	•	上传内容成为任务决策的一部分

6.4.3 分析工具 Analysis Tools
这是 AI 证据的生成入口（右侧底部）。
按类型展示：
	•	风险工具 Risk Tools
	•	风格工具 Style Tools
	•	市场工具 Market Tools
点击某工具：
	•	执行 AI 分析（针对当前 Task 中的图片）
	•	弹出动态结果视图（用户可浏览）
	•	Discussion 中写入系统消息
	•	用户可点击「保存为证据」，将结果固化进入 Evidence List

7. 在线预览（Evidence Preview）
7.1 功能
	•	每条 Evidence 可以生成一个在线预览页（URL），用于对外分享。
	•	预览页为只读，不可编辑。
7.2 内容结构
	•	标题：Evidence 名称
	•	所属 Space / Task 名称
	•	上传/生成者
	•	时间
	•	Evidence 具体内容展示（分析结果 / 文件 / 图片 / 链接抽取内容）
	•	页面底部展示 CTA：
	•	想看完整证据链？ → 访问任务 / 登录 LOONOOL
	•	也想审核你的图片？ → 创建你的图片审核空间
7.3 行为
	•	未登录用户打开链接：
	•	可以查看 Evidence 内容
	•	点击 CTA 需要登录/注册
	•	已登录用户打开链接：
	•	若有权限 → 可直接跳入对应 Space + Task
	•	若无权限 → 提示申请加入（未来可做）

8. 帮助中心（Help Center）
内容可简化为 FAQ 风格：
	•	什么是图片审核空间？
	•	什么是任务（Task）？
	•	为什么一个任务最多只能放 6 张图片？
	•	什么是审核依据（Evidence）？
	•	如何使用上传证据（Add Evidence）？
	•	分析工具有什么用（Analysis Tools）？
	•	如何导出结果？
	•	如何分享证据给外部？
帮助中心入口：
	•	首页顶部导航
	•	审核空间右上角（可选）
	•	My Spaces 页底部

9. 登录 / 注册（Login / Sign Up）
行为：
	•	未登录用户尝试：
	•	创建空间
	•	进入 My Spaces
	•	点击某些 CTA → 均跳转到登录/注册页。
字段（V1 最简版）：
	•	邮箱 Email
	•	密码 Password
注册完成后：
	•	自动创建一个默认空间（可选）
	•	或跳转回创建空间流程

10. 404 / 错误页
简单内容：
	•	文案：
	•	页面不存在或链接已失效
	•	按钮：
	•	返回首页（Back to Home）
	•	进入我的空间（My Spaces，如果已登录）

11. 权限与安全（简要）
V1 简化为：
	•	Space Owner（创建者）：
	•	管理任务
	•	删除证据
	•	导出结果
	•	邀请成员
	•	Member（成员）：
	•	上传图片
	•	使用工具
	•	上传证据
	•	讨论
	•	分享证据预览链接
后续 Enterprise 版本可扩展“Reviewer / Legal / Viewer”等角色。

12. 验收要求（End-to-End 验收）
V1 发布前必须确保：
	•	从首页 → 登录 → 创建空间 → 进入空状态 → 上传第一张图片 → 四区点亮成功。
	•	Task 自动创建，Image Review 显示图片，Discussion 出现系统消息。
	•	再拖拽图片 → 同一 Task 下按规则加入，最多 6 张。
	•	第 7 张图片上传 → 自动创建新 Task，图片进入新 Task。
	•	用户可在某 Task 中选择 Final 图。
	•	Evidence 区能正常保存 AI 证据与上传证据。
	•	每条 Evidence 可以生成在线预览链接，外部可访问。
	•	左侧 Export Results 能导出所有有 Final 图片的任务。
	•	My Spaces 能正确列出空间并跳回审核空间。
	•	帮助中心可访问，内容基础完整。
	•	登录/注册流无阻塞。
	•	所有板块命名与本文档一致（Add Images / Task List / Export Results / Image Review / Discussion / Evidence / Add Evidence / Analysis Tools）。

