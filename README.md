# 文献检索与文献综述方法论 skill —— 交付说明

> 本仓库包含 `SKILL.md`（skill 本体）、`README.md`（安装说明）和 `LICENSE.md`（授权说明）。下载后将整个 `literature-review-methodology` 文件夹放到自己的 `~/.claude/skills/` 下即可。

---

## 一、下载与安装

1. 在本仓库页面点击 `Code` → `Download ZIP`，解压后将文件夹重命名为 `literature-review-methodology`。
2. 将整个文件夹放入 Claude Code 的个人 skills 目录。安装后应能找到 `~/.claude/skills/literature-review-methodology/SKILL.md`；Windows 对应路径为 `%USERPROFILE%\.claude\skills\literature-review-methodology\SKILL.md`。
3. 按下文配置软件环境和知网访问权限。在 Claude Code 中输入 `/literature-review-methodology`，或直接提出文献检索、文献综述任务。

---

## 二、这个 skill 的内容

`SKILL.md` 共七块：

| 块                               | 内容                                                                                                                                                                                                     |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **frontmatter**            | name、description（含触发关键词）                                                                                                                                                                        |
| **触发口令**               | 说「做文献综述」「文献综述」「文献检索」「检索文献」「滚雪球检索」「梳理文献」「这个题目的文献」任一句即调用；或 `/literature-review-methodology`                                                      |
| **阶段一：文献检索**       | 第 1 步直接检索→按结果分**路径 A（成熟问题：直接+滚雪球）** / **路径 B（稀缺场景：拆解 A=B+C+泛化+滚雪球）**→ 第 2 步滚雪球（后向+前向、最多 3 轮、种子标准四条并集）→ 贯穿技巧"被引排序" |
| **阶段二：文献综述骨架**   | 三段式（梳理→空白→切入）、三心圆地图、普遍 vs 特殊问题分开的证据来源、空白的两种写法                                                                                                                   |
| **筛选标准**               | 顶级刊＞C刊＞C扩＞普通刊（优先级非硬门槛）；排除报纸/公报/辑刊/学位论文/工作报道                                                                                                                         |
| **安装与首次配置**         | 前置软件、装 agent-browser、首次登录知网生成会话                                                                                                                                                         |
| **技术操作 + 限制 + 教训** | agent-browser 命令、getrefdata 接口、被引排序点击技巧、真人参与点、6 条实战教训                                                                                                                          |

---

## 三、使用这个 skill 需要配置什么

| 类别                                     | 项            | 内容                                                                         | 能否打包        |
| ---------------------------------------- | ------------- | ---------------------------------------------------------------------------- | --------------- |
| **A 随包交付**                     | skill 文件    | `SKILL.md` + `README.md` + `LICENSE.md`                                    | ✅ 可打包       |
| **B 对方先装（软件环境）**         | Claude Code   | CLI 或 VSCode 扩展（skill 宿主）                                             | ❌ 对方自装     |
|                                          | Node.js + npm | 较新版本                                                                     | ❌ 对方自装     |
|                                          | Chrome        | 较新版本（agent-browser 驱动用）                                             | ❌ 对方自装     |
|                                          | agent-browser | `npm i -g agent-browser && agent-browser install`                          | ❌ 对方自装     |
| **C 对方自配（个性化，打不了包）** | 知网访问权限  | 学校/单位订阅，或知网个人账号                                                | ❌ 用自己的账号 |
|                                          | 首次登录知网  | 生成会话 state（浏览器登录态，不能跨机器复制）                               | ❌ 本机登录生成 |
|                                          | 关闭系统代理  | 若有代理会触发知网滑块                                                       | ❌ 按本机情况   |
|                                          | 真人过滑块    | blockPuzzle 拼图，自动过不了                                                 | ❌ 手动拖       |
| **D 跨平台路径**                   | 会话路径      | Windows `C:/tmp/cnki_session.json`；macOS/Linux `/tmp/` 或 `~/.cache/` | 已写进 SKILL.md |

---

## 四、授权与分享

本仓库中由 zcj0971-beep 享有著作权的文本内容采用 [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) 授权。您可以下载、安装、复制和原样分享，并在分享时注明作者及许可信息。未经另行许可，不得公开分享改编后的版本。详细说明见 [LICENSE.md](LICENSE.md)。
