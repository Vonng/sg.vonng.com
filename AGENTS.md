# 《新加坡生活指南》执行约定

完整阅读 PROMPT.md；恢复依次读 ops/BOOKMAP.md、ops/TASKS.md、ops/CHECKPOINT.md，然后核实 Git、实际文件与构建。上级 AGENTS.md 在首次启动时不存在。加拿大项目只读参考，不复制内容、日期、授权和历史队列。

- 主控拥有配置、模板、导读、导航与共享总账；执行者只写分派的正文及其证据、地图、审稿记录。同一文件同时只有一个所有者。共享构建只由主控运行。
- 全书五部分二十八领域持续推进；正文单源 content/book，docs 只选路。计划页只在地图登记，不建公开空页。无省份层级，身份/资格按具体制度判断。
- 公民、PR、工作准证、学生、家属、访客均须纳入研究；MOM/ICA、国籍/税务居民/就业/家庭等条件明确区分。高影响分支不能由相邻制度推定。
- 完整元数据：title、description、page_id、content_kind、scope、status、draft、verified、reviewed_by。主题初稿 written / draft:true / 核验字段空。正文不重复H1，首段直接回答。中文加粗外侧留普通空格。
- 事实查阅主管详细原文，近邻引用；证据记真实URL、查阅日期、支持事实、适用条件、有效时期、未知与冲突。每次恢复核实 Asia/Singapore 当前日期，编辑日期不替代核验日期。
- 作者→异人回源事实审→第三人编辑静态审→主控接收与构建/实际渲染→integrated/draft:false。稿件版本以正文SHA绑定；审核、机器检查、目视范围分别说明。
- 用自然中文直陈规则和行动，删空泛免责声明、跨题旁白、无用对比和重复总结。教学虚构明确标注。历史文化要覆盖多群体与适当来源。
- 来源失败检查当前官方入口，必要时仅一次正常8888代理尝试；无新URL/版本/外部变化不重复探测，不关闭TLS、不绕挑战、不探测Claude。缺口不拖住其他领域。
- Hugo 0.168.0 Extended + OINK 1.5.1（ef3f1192250684b2d92a22a877e220e1ff6789f2）。sidebar_menu_compact:false，保留折叠并实测。不得继承加拿大分析ID和部署配置。
- 生产门禁：make check DESTINATION=.cache/production-review。警告需处理；通过后同步 public 并核对路径、大小和SHA。桌面/手机、菜单/搜索/明暗、中文/表格/长词/打印需实际检查。
- 先设忽略再生成/下载：public、cache、资源、锁、依赖、网页原件、截图、打印稿不入Git；轻量原创SVG和源码可入库。提交前检查大小类型及staged清单。
- 普通研究、编辑、工程、本地构建和本地提交已授权。外部推送、部署、DNS、购买、联络与真实代办须另行授权。
- 每批更新 BOOKMAP/TASKS/CHECKPOINT；中断保存真实未完成事项与下一命令。句柄与后台进程以当前工具实查为准。
## OINK build baseline

As of 2026-11-07, this site uses OINK v1.5.1 and Hugo Extended 0.168.0.
Keep CI and local builds on this baseline. Do not enable `--panicOnWarning`
or `HUGO_PANICONWARNING`; keep warnings visible and review them. The upstream
LibSass deprecation warning is accepted. No external Sass compiler is required.

## 首页与英文入口（站点扩展）

- 首页是 `content/_index.md`（中文）与 `content/_index.en.md`（英文）上的 `layout: landing` + `landing: home`，数据在 `data/landing/home/zh.yaml`、`en.yaml`；页脚在 `data/footer/zh.yaml`、`en.yaml`。
- 分区模板是站点扩展，不是 OINK 内置分区：`layouts/_partials/sg/home/`（目录、事项/处境卡片、关于本书；`page.html` 始终在中文站解析页面）。样式限定在 `body_class: guide-home` 作用域，见 `assets/scss/_styles_project.scss` 的首页段。
- 英文只有首页：它是中文全书的英文地图，所有入口指向中文正文（`hreflang="zh-CN"`），不机翻正文。英文站关闭搜索，导航锚定英文首页分区；经 relLangURL 的 hero/页脚链接用 `../book/` 指向中文路径。`layouts/landing.md` 为英文首页输出英文目录。
- 首页文案不截断、不省略：桌面一行、窄屏均衡两行；改动后在 1440 与 390 宽、亮暗两色检查孤字与卡片行数。
