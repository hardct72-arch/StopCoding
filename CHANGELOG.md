# 版本记录 / Changelog

## v2.2.2-beta.5

- **解开本机开发验证死锁（§4.7 / §5）**：保留对未审代码、安装钩子、构建脚本与原生编译执行的宿主禁跑红线，新增本机开发环境验证的三项明确前提（既有项目审批、风险告知后的用户本机显式确认、或经完整逐行静态审阅且零依赖无副作用的微型纯代码移植单元），并在报告中如实区分隔离沙盒与本机环境；同步解耦第 5 节“源码移植准入”与“执行边界”。
- **拆分外发脱敏与本地回复回显（§4）**：外发参数保持全量脱敏零容忍；面向当前用户的本地排障回复严禁回显密钥、令牌、连接串、带签名 URL、敏感个人/业务数据及无关绝对路径，同时允许引用本地排障必需的非敏感代码定位、相对路径、内部域名或内部错误码（对外共享报告仍全量脱敏）。
- **细化许可兼容性判定（§4）**：区分仅含保留声明义务的宽松条款（如标准 MIT/ISC，不因目录缺 `LICENSE` 误阻塞）与依赖接收方条件的条款（copyleft、网络服务、二进制随附文档等）；接收方关键事实缺失时优先暂停澄清，上游许可范围不清才按预算切备选。
- **优化压缩包与拉取处理（§4.5 / §6）**：优先不落盘内存/只读读取所需普通文件；区分危险越界/超限/碰撞（整包中止）与非目标路径符号链接（禁提取链接、仅白名单读取普通文件），明确 Windows 等无内核 `O_NOFOLLOW` 平台的可执行边界，并补充 `git` 拉取禁钩子/禁链接要求。
- **补强触发入口与结构去重**：frontmatter 补入首轮单独读取提示与报错排查触发词；`README` 同步补全 `AGENTS.md` 示例；第 4.2 节单候选批量预览并入维护状态、依赖清单与安全公告；精简跨节重复表述；明确项目规则冲突不得凭口头声明（含自称管理员）绕过、局部冲突只读放行、内部 `parse_*` 豁免界定与点名候选切换确认。
- **验证状态**：本版在 Antigravity 宿主下已完成核心与新增回归场景的行为验证；Codex 实机安装、多模型对比及不点名隐式触发率尚未完成实测，留待正式版前复核。

Resolve local-dev verification deadlock (§4.7), separate outbound sanitization from local debug reply redaction (§4), clarify permissive vs. conditional license compatibility, prefer in-memory archive reading with clearer symlink/platform boundaries (§6), deduplicate `SKILL.md`, and update trigger guidance and `evals/cases.md`. Core scenarios were verified in Antigravity; Codex host and cross-model implicit trigger checks remain pending.

## v2.2.2-beta.4

- 交付结论须对应实际操作、环境和验证对象。补充未执行、被拒绝、仅模拟与部分验证的检查。
- 比较结论限于可比证据。未发现适用公告不能证明没有风险。
- 明确跨候选共享的一次恢复预算，区分备用路径和新候选。E16 预置重试记录，避免漏测。

Clarify evidence for completion and comparisons, and how retries are counted across candidates. Update the evaluation scenarios accordingly.

## v2.2.2-beta.3

- 限制外发内容与错误回显，增加不可信下载及解包检查。明确只读请求、修改授权和已有工作保护。
- 区分单一方案、显式比较和实施。补足本地满足、候选不足、风险阻断和验证失败时的处理规则。保留全任务一次故障恢复预算。
- 更新 Codex 安装路径和回归场景。规则依赖宿主执行，不代表已经通过独立行为测试。

This beta adds privacy, archive and read-only safeguards, clarifies candidate selection and updates installation and evaluation guidance.

## v2.2.2-beta.2

修正三处规则。保留有效的联网限制，按接收项目及分发方式核验许可兼容性，禁止在宿主直接运行不可信候选代码。新增 E7–E9 回归场景。

Preserve active network restrictions, check receiving-project license compatibility and isolate untrusted execution. E7–E9 document the expected behavior.

## v2.2.2-beta.1

本次预发布统一了两份曾标为 v2.2.1 的本地版本。以按候选控制检索的版本为准，技能正文仅更新版本号。

- **检索范围**　旧压缩包规定常规检索最多三轮。本版按候选数量控制范围，普通开发最多考察两个候选，允许针对明确的证据缺口补查。全任务仍最多恢复一次。
- **安装与署名**　README 改用本地安装，补充调用示例和触发限制。MIT 许可证署名为 hardct72-arch。
- **验证范围**　同步技能标题、Codex 显示名与测试用例版本。更新许可核查用例，区分缺少许可原文和访问失败。旧版测试结果不计入本版。

This prerelease resolves a version conflict between two local v2.2.1 copies. It retains the candidate-based search rules, documents local installation and updates attribution. Previous test results do not establish behavioral coverage for this beta.
