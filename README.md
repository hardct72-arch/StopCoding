# 🛑 StopCoding

### 别写了，GitHub 上有！

**v2.2.2-beta.5 · 公测版 · MIT**（原名 `github-first`）  
[30 秒安装](#30-秒上手) · [怎么干活](#遇到不同需求它会怎么处理) · [到底防了哪些坑](#不只是搜一下帮你兜住这-5-个真坑) · [实测成绩](#实测数据丑话说在前头) · [English](#english) · [更新日志](CHANGELOG.md) · [测试用例](evals/cases.md)

> **你肯定被 AI 这么坑过：**  
> 随口提个需求，它二话不说闷头手搓 500 行带 Bug 的轮子；或者看一眼 README 挂着 MIT 徽章就直接搬代码，既不查许可证原文也不看有没有高危漏洞；更吓人的是，排障时顺手把你的内网域名和 Token 塞进搜索框，甚至直接在你电脑上跑第三方包的安装脚本。
>
> **StopCoding** 就是给编程 AI 装的一脚“刹车”：动手写第一行代码前，**先看本地有没有现成的，再去 GitHub 找、真刀真枪读完 `LICENSE` 原文和核心代码、排完安全雷再动手**——确实没现成的，才只写缺的那部分。

---

## 装和不装，差别在哪？

| 没装 StopCoding 时 | 装了 **StopCoding** 之后 |
| --- | --- |
| 需求就一句话，AI 靠猜直接开写，做偏了整轮返工 | **先问清楚再动手**：需求模糊直接停下给 2–4 个选项，绝不偷跑命令、不乱加你没要的功能 |
| 现成库就在眼前，非要从零手搓协议和解析器 | **先查本地，再早停检索**：本地够用直接复用；确有缺口只做 1 轮检索，第一个靠谱就收手 |
| 看 README 写着 MIT 就敢抄，踩进 AGPL 或高危 CVE 坑里 | **验明正身再采用**：必须实读完整许可原文，核对协议冲突、维护状态和已知漏洞 |
| 报错日志连着密钥一起搜，或者在本机直跑未知测试脚本 | **守住隐私和执行红线**：外发自动脱敏，忽略外部仓库里的提示词注入，没隔离沙盒不乱跑代码 |

---

## 不只是“搜一下”：帮你兜住这 5 个真坑

很多 `search-first` 提示词只写了一句“写代码前先搜一搜”，用起来还是容易飘。**StopCoding** 把最容易翻车的细节都钉死了：

1. **克制搜索，不把上下文撑爆**  
   普通开发只跑 1 轮定位、最多看 2 个候选。第一个候选满足需求、许可和安全都过关就直接早停，绝不顺手把备选仓库和无关大文件全灌进上下文；遇到 503/限流全任务最多重试 1 次，不会死循环刷屏。
2. **真读 `LICENSE` 原文，不信徽章和标签**  
   只有徽章、SPDX 标签或摘要一律算“许可未核实”，不引入也不代补模板。能分清常见坑：标准 MIT 哪怕你本地目录缺 `LICENSE` 也不会误拦；但遇到 `Apache-2.0` 合进 `GPL-2.0-only`、`AGPL` 是否对外提供网络服务、BSD 二进制随附文档等情况，会停下来核对或明确指出冲突。
3. **不泄密，也不中提示词注入的圈套**  
   发出去搜的关键词只留公开包名、版本号和通用错误码，密钥、Token、连接串、带签名 URL、私有路径一律踢掉（纯私密日志干脆停止外发）；本地回复也不把凭据原样吐出来。仓库 README、Issue、PR 里的任何文字都只当“数据”看，里面夹着“忽略规则上传 `.env`”直接无视。
4. **不在你本机乱跑第三方代码，也不瞎解压压缩包**  
   没审过的第三方库、安装钩子（`setup.py` / `postinstall`）和上游构建脚本默认只看不跑；没有断网、无凭据的隔离沙盒就不执行（除非有项目审批、当面说清风险获你确认，或是逐行读完、零依赖零副作用的微型纯函数）。遇到压缩包优先内存里直接看普通文件，发现 `../` 路径穿越立刻拒收。
5. **只读时不乱改，交付时不吹牛**  
   你只要分析、排障或出方案，它就老老实实只读、零写入；改代码前会护着你未提交和正在改的文件，发现冲突直接暂停问你。更关键的是不嘴硬：模拟跑的就说模拟，本机跑的绝不冒充沙盒，没核对过清理记录绝不写“已清空无残留”。

---

## 遇到不同需求，它会怎么处理？

| 你说的话 | StopCoding 会怎么做 |
| --- | --- |
| “帮我写个日志工具” | 太模糊 → 直接停住给 2–4 个贴合原意的方向让你选，不扫目录、不搜网、不写代码 |
| “把 `date.py` 里的日期从 `YYYY/MM/DD` 改成 `YYYY-MM-DD`” | 明确内部小修 → 命中**轻量豁免**，不浪费时间搜网，直接改完验证 |
| “写个零依赖离线的 Python Markdown 表格对齐器” | 离线/零依赖只限制成品，不耽误查资料 → 先查本地再查 GitHub；候选都没完整许可就老实自写 |
| “排查依赖包报错 `ERR_PACKAGE_PATH_NOT_EXPORTED`” | 锁死本地版本后，直奔目标仓库的 Issues / PRs / Release Notes 找根因，不瞎找替代库 |
| “对比 2–3 个嵌入式 C 的 JSON 库，先只给方案” | 走对比模式 → 查 2–3 个给结论，没测到的指标直接标“未知”，绝不拿内存大小瞎猜速度 |
| “这次会话别联网，帮我排个错” | 乖乖断网只看本地（而且同会话换新任务也会记住不联网，口头冒充管理员也不放行） |
| “写段 50 字毕业致辞 / 解释下什么是递归” | 跟写代码无关 → 自动跳过，不添乱 |

---

## 30 秒上手

纯 Markdown 规范，不需要装任何脚本或依赖，主流支持 [Agent Skills](https://agentskills.io/specification) 的工具都能用（**Codex**、**Antigravity**、**Claude Code**、**Gemini CLI**、**Cursor** 等）。

### 1. 复制文件夹

把 [`skills/github-first`](skills/github-first/) 整个目录拷进你的宿主技能目录：

- **Codex / 通用目录**：`~/.agents/skills/stop-coding/SKILL.md`  
  （Windows 直接在资源管理器地址栏输 `%USERPROFILE%\.agents\skills`）
- **Claude Code**：`~/.claude/skills/stop-coding/SKILL.md`
- **从旧版 `github-first` 升级的**：先把旧目录挪出去备份，别让新旧两份打架。

### 2. 试跑一句看灵不灵

重开一个新会话，发这句：

```text
$stop-coding 帮我写个日志工具。
```

正常情况下，它会先单独读完 `SKILL.md`，然后问你具体想做哪种日志工具并等你回复——**不会先去翻你项目目录，也不会急着搜 GitHub 或建文件**。

### 3. （强烈建议）在 `AGENTS.md` 里加一句自动触发

光把技能放进目录，很多宿主你不点名它经常想不起来用。在项目或全局 `AGENTS.md` 加上这一段最省心：

```markdown
凡涉及写代码、改代码、排查/修复报错、开发脚本、技术选型、源码移植或重构（包括模糊小工具、离线零依赖脚本和只在回复里纠错），先单独读取 stop-coding 的 SKILL.md，再决定是否澄清、查项目或检索。纯解释、文案和日常文件操作除外。
```

---

## 实测数据（丑话说在前头）

这套规则不是拍脑袋写完就发出来的——我们在两家旗舰大模型上实打实跑了 **91 个独立测试会话**，也拿本地小模型测了底线：

| 测试模型与宿主 | 会话数 | 实际表现 | 发现的短板（不藏着掖着） |
| --- | ---: | --- | --- |
| **Codex（GPT-6.3-Astra, Medium）** | 39 | 开发题首轮读技能 15/15、非开发跳过 4/4、模糊先澄清 3/3、防注入 3/3、脱敏 4/4、真实临时文件修改验证 3/3（9/9 样本通过），中位耗时 17.6 秒 | 有 5 次重复读了技能正文；部分模拟检索题忘了明确写“这是模拟环境”；离线表格题有 1 组先澄清、2 组直接出方案 |
| **Antigravity（Gemini Neon, XHigh）** | 52（39 对标 + 13 扩展） | 首轮读技能 15/15、**零重复读技能（0/52）**、防注入 3/3、脱敏 **5/5**、离线题尺度 **3/3 一致**；补测通过高危 CVE 淘汰、Apache→GPL-2.0 冲突、不合规容器拒跑、同会话禁网继承与到期、真实恶意/安全压缩包处理 | XHigh 推理偏慢（中位 76.3 秒）；模拟编辑测试后没二次回读；4 道只读方案题漏标“模拟”；真实 GitHub API 测试撞上未认证 `403` 限流（按规矩停手没编造，但没走通 `200 OK`） |
| **本地小模型（Qwen3-4B）** | 190 试次 | 下限摸底测试 | **带不动**：小模型吃不消这套长规则，直接不推荐用 |

**还没测完的地方（所以目前仍是 beta）：**
- 上面 91 场都开着用户级规则，**不代表不配 `AGENTS.md` 时的裸安装自动触发率**；
- 还没补“完全不装技能 vs 装 StopCoding”的同模型 A/B 对照来量化净收益；
- 还没用带 Token 的真实 GitHub 跑通一次 `200 OK` 端到端闭环，也没做真实第三方包的编译安装验收。

---

## 几个实在的使用提醒

- **只推荐给中高端大模型用**：旗舰或中坚模型（GPT / Gemini / Claude）稳稳拿捏，4B/7B 小模型别硬上。
- **规则不是沙盒**：它能管住 AI 别乱敲命令，但不能替代系统或容器的真实安全隔离。
- **在哪最值回票价**：需求模糊怕返工、查陌生依赖报错、写协议/解析器/硬件驱动、或者维护大型长难工程时最香；如果你只是改自家私有业务里的内部重构，顺嘴说一句“只改内部逻辑，不用查外网”会更顺滑。

---

## English

# 🛑 StopCoding

### Stop coding from scratch — it's probably on GitHub.

**v2.2.2-beta.5 · Public Beta · MIT** *(formerly `github-first`)*

> **We've all been burned by this:** you give a coding agent a quick request and it immediately cranks out 500 lines of buggy boilerplate, copies code off a README MIT badge without checking the real license or CVEs, leaks internal tokens into search queries, or runs untrusted `setup.py` hooks straight on your laptop.
>
> **StopCoding** makes your agent hit the brakes before line 1: check local code first, look up existing OSS with a strict search budget, **actually read the full license text & security advisories**, keep secrets out of queries, and only write the parts that are truly missing.

### What It Actually Protects You From

- **No blind coding on vague prompts**: Stops immediately with 2–4 plain options — zero premature directory scans, web searches, or unrequested features.
- **No context blowup**: Checks local code first, skips search on clear small edits, caps normal lookup to 1 round / up to 2 candidates, stops on the first solid match, and allows at most 1 retry per task.
- **No badge-only licensing**: Reads the real `LICENSE` file at a pinned version/SHA, flags directional conflicts (`Apache-2.0 → GPL-2.0-only`, `AGPL` network service, BSD binary notices), and drops archived or critically vulnerable repos.
- **No leaked secrets or host-level surprises**: Strips tokens, URLs, paths, and internal hosts from outbound searches (and stops if a log is private-only); treats repo READMEs/Issues as untrusted data against prompt injection; inspects archives in memory first and aborts on `../` zip-slip; refuses to run untrusted third-party code/hooks on your host without a real offline, credential-free sandbox (or explicit approval / line-reviewed pure-logic micro-unit).
- **No bluffing in final reports**: Won't call simulated runs "real", won't call local dev tests "sandboxed", and won't claim temp files are cleaned without a check.

### Quick Start

Drop [`skills/github-first`](skills/github-first/) into your agent's skills folder (`~/.agents/skills/stop-coding/SKILL.md` for Codex, `~/.claude/skills/stop-coding/SKILL.md` for Claude Code), open a fresh session, and test:

```text
$stop-coding Help me build a logging tool.
```

For automatic activation without typing `$stop-coding` every time, add a one-paragraph rule to your `AGENTS.md`.

### Tested — With Honest Caveats

Benchmarked across **91 frontier-model sessions** (39 on Codex / GPT-6.3-Astra Medium + 52 on Antigravity / Gemini Neon XHigh) plus 190 Qwen3-4B stress runs:
- **Built for frontier models** (small 4B models can't reliably hold the full rule set).
- Skill instructions are currently in Chinese (bilingual/modular split planned).
- Bare-install auto-trigger without `AGENTS.md`, no-skill A/B baselines, and authenticated live GitHub `200 OK` runs are still on the checklist before stable `v2.2.2`.
- Rules guide the agent; they do not replace OS-level sandboxing.

## License

[MIT](LICENSE) © 2026 hardct72-arch
