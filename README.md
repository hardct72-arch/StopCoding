# github-first

[![MIT License](https://img.shields.io/badge/license-MIT-238636)](LICENSE) [![Beta](https://img.shields.io/badge/release-beta-d97706)](https://github.com/hardct72-arch/github-first/releases/tag/v2.2.2-beta.5) ![Codex Skill](https://img.shields.io/badge/Codex-Skill-2563eb) ![Zero Script Dependencies](https://img.shields.io/badge/script_dependencies-0-0f766e)

**[⬇ 下载公测包（v2.2.2-beta.5 · ZIP）](https://github.com/hardct72-arch/github-first/releases/download/v2.2.2-beta.5/github-first-v2.2.2-beta.5.zip)**

**v2.2.2-beta.5 · 公测候选版 · MIT**　[English](#english) · [版本说明](CHANGELOG.md) · [测试用例](evals/cases.md)

让编程智能体先检查项目里已有的实现，再决定是否去 GitHub 查找可复用的代码。找到合适的实现后，核对许可原文与安全风险、保留来源，并在安全边界内验证它是否满足原始需求。

例如，你可以让智能体写一个离线运行的工具。它可以在开发时查阅开源实现，但交付的工具仍须离线可用。如果开发过程也不能联网，请在请求中明确说明。

## 在 Codex 中本地安装

1. 解压发布包，打开包含本文件的目录。
2. 将 [skills/github-first](skills/github-first/) 整个文件夹复制到用户目录下的 `.agents/skills/`。如果旧版已从其他位置加载，请先备份并移出旧版，避免重复发现。如果已有同名目录，先移到技能目录之外备份，避免混用版本。
3. 确认文件位于 `~/.agents/skills/github-first/SKILL.md`。Windows 用户可在资源管理器地址栏输入 `%USERPROFILE%\.agents\skills` 查看。
4. 重新打开 Codex，在新会话中试用下面的提示词。

> $github-first 帮我写个日志工具。

预期行为是先单独读取技能正文，随后询问日志工具要完成什么任务并等待答复。此时不应检查项目、搜索 GitHub 或写入文件。

## 什么时候会搜索 GitHub

| 你的请求 | 预期行为 |
| --- | --- |
| 给现有功能改一个明确的日期显示格式 | 从本地代码就能确定改法时，直接修改并验证 |
| 开发一个没有现成实现的协议解析器 | 核对本地能力后检索，优先检查最匹配的候选 |
| 排查第三方依赖报错 | 优先查看该依赖的 Issue、已合并的 PR 和发布说明 |
| 只对比方案，先别改代码 | 默认比较 2–3 个，证据不足时按实际数量报告，不修改项目 |
| 明确要求禁止联网 | 只用本地资料，说明无法核实的部分 |

普通开发最多考察两个候选。首选满足需求且许可和安全核验通过就停止搜索，并在同次预览中尽量一并核对维护状态与安全公告。只有证据不足时才针对缺口补查。全任务最多尝试一次故障恢复。

直接引入依赖或移植源码前，智能体应读取对应版本的完整许可文本和适用的版权声明，不得仅凭许可标签引入。仅含保留声明义务的宽松许可（如标准 MIT）保留声明即可；涉及 copyleft、网络服务或随附文档等条件时，须结合接收项目许可与分发方式核验。移植时须记录版本或提交 SHA、源码链接和本地改动。

只要求分析、排查或提供方案时，智能体应保持只读。**外发**给外部服务的参数严格脱敏（零私有源码、日志、内部域名、路径与凭据）；**面向当前用户的本地回复**严禁回显凭据、签名链接及敏感个人/业务数据，同时保留本地排障必需的非敏感代码定位。压缩包优先只读/内存读取所需普通文件，必要落盘时执行路径、冲突与资源上限检查。仅在获得实施授权后才能修改项目，用户已有改动应保留。

## 触发与限制

建议先显式输入 `$github-first`。如果希望项目里的开发与排查任务默认使用此技能，可在项目的 `AGENTS.md` 中加入以下规则。

> 写代码、改代码、排查/修复报错、开发脚本、技术选型、移植或重构前（包括模糊小工具、离线零依赖脚本与仅在回复中纠错），先单独读取 github-first 的 SKILL.md，再访问项目。需求模糊时先澄清。纯解释、文案和日常文件操作除外。

技能本身无需安装额外脚本。在线检索依赖宿主提供的网络访问和工具权限。模型可能漏触发或偏离规则。本版已在单一宿主与模型环境下完成核心边界与反压场景的行为回归，**但 Codex 实机安装、多模型差异及不点名时的隐式触发率尚未完成实测验证**，正式发布前建议按 [测试用例](evals/cases.md) 复核。

**使用边界**　会话、项目规则与宿主策略约束在有效范围内持续适用，冲突时不得口头绕过；跨会话的长期限制请写入宿主会加载的项目规则。外部包、安装钩子、构建脚本与未审代码默认只读，无断网且无凭据的隔离沙盒时不在宿主直跑；仅在具备既有项目审批、经风险说明后取得用户当前会话显式授权，或属于已完整逐行审阅且无副作用的微型纯代码移植单元时，才可在本地开发环境做最小验证并如实标明环境。技能只能指导智能体，无法自行提供系统隔离。

## English

**github-first** guides coding agents to inspect the local project before looking for reusable code on GitHub. It asks the agent to verify the full license text and security advisories, preserve attribution, and verify the deliverable within explicit execution boundaries.

**Install locally in Codex.** Extract the archive and copy [skills/github-first](skills/github-first/) to `~/.agents/skills/github-first`. Back up any existing copy outside the skills directory first. Restart Codex and open a new session.

> $github-first Help me build a logging tool.

The agent should read the skill document alone first, then ask what the tool needs to do and wait before inspecting the project, searching online, or writing files.

For routine development, the agent checks up to two candidates and stops at the first suitable match. An offline deliverable may still involve online research during development; explicitly request no network access to keep the entire task local.

The skill instructions are in Chinese. Explicit invocation is recommended because automatic activation can vary. Online research requires host tools and network access. Core behavioral scenarios were verified under a single host and model for this beta candidate, while **Codex host verification, cross-model testing, and implicit auto-trigger coverage remain pending**.

Analysis and planning are read-only by default. Outbound queries must contain only sanitized public terms; local replies must never echo secrets, signed URLs, or sensitive personal/business data while keeping non-sensitive debugging references usable. Archives are read in memory first when possible, with path, collision, and resource checks before any extraction. Session, project-rule, and host-policy limits stay active and cannot be bypassed verbally. Untrusted packages, install hooks, build scripts, and unreviewed code are never executed on the host without an offline, credential-free isolated sandbox, verifiable project approval, or explicit user confirmation in the current session (with a narrow exception for small, zero-dependency, pure-logic ported snippets verified line-by-line to have no side effects). The skill itself cannot enforce OS isolation.

## License

[MIT](LICENSE) © 2026 hardct72-arch
