# 滴答清单方法论 · Claude Code Skill

把《小强升职记》的 GTD 中国化方法论，塞给 AI 当私人助理守则。

用户一说"记一下"、"加到清单"、"早上好"、"下班了"、"周回顾"，AI 不再傻乎乎只做"记录员"——它按四秘诀改标题、按四象限定优先级、主动跑早晚节奏、识破拖延与模糊目标。

## 这是什么

一个**纯 markdown 的 Claude Code skill**，没有任何代码依赖，也不绑定特定工具链。

- 基于邹鑫《小强升职记（第三版）》的「衣柜整理法」（GTD 中国化版本）
- 融合四象限法则 / 猴子法则 / 番茄工作法 / SMART 法则
- 动作层对接 CLI（默认指向 [dida365-cli](https://github.com/qingshanliuci/dida365-cli)），也可改接你自己的 todo 工具

## 解决的问题

很多人用滴答清单只会"记"，不会"用"。常见病：
- **表述模糊**："开会"、"准备资料"——到时自己都不知该干啥
- **不分类**：工作、生活、将来某时全塞收件箱
- **不给优先级**：所有任务一视同仁，紧急的淹没重要的
- **没周回顾**：清单越积越长，变垃圾场

这个 skill 让 AI 在每次和你对话时，**自动按方法论介入**，不用你每次提醒。

## 安装

```bash
# Claude Code 用户
mkdir -p ~/.claude/skills/滴答清单方法论
curl -o ~/.claude/skills/滴答清单方法论/SKILL.md \
  https://raw.githubusercontent.com/qingshanliuci/dida365-skill/main/SKILL.md

# 开新会话验证
# 对 Claude 说"记一下，明天下午3点去体检"
# 应该看到 AI 按四秘诀改写标题 + 判断象限 + 推荐清单
```

不用 Claude Code 也能用——把 `SKILL.md` 作为 system prompt 塞给任何 LLM（ChatGPT / Gemini / 本地 Ollama），效果一样。

## 核心覆盖面

**四档触发（自动激活）**
- 写入规范：任何"记一下"触发，按四秘诀改写 + 四象限归位 + 聚焦标签
- 早晨大石头：识别今日 Q2，推荐番茄节奏
- 晚间 4 问：今天做了什么 / 满意不满意 / 推进了啥 / 明天第一石头
- 周回顾：清空收件篮 / 检视本周标签 / 三清单轮巡 / 协作清算 / 定下周 3 大石头

**三弹性触发（条件激活）**
- 拖延救援：不批判，诊断（任务太大 / 精力不够 / 事本无必要）
- SMART 模糊目标：五问拆成可执行
- 猴子与协作（双向）：甩猴子话术 + 拉协作三步法

**四扩展模块**
- 时间日志 · 时间黑洞
- 价值观校准 Top 3
- 微梦想清单 · 游戏化奖励
- 高效番茄会议

**一特殊模块**
- 周期待办（每天 / 每周 / 每月）：模板 + CLI 限制说明 + 坚持率检视

## 和 CLI 的关系

Skill 是**方法论层**，CLI 是**执行层**。

- 用 [dida365-cli](https://github.com/qingshanliuci/dida365-cli) → 动作直接落到你的滴答账号
- 用别的 todo 工具 → 把 skill 里的 `dida add ...` 换成对应 CLI 即可

## License

MIT —— 随便用、随便改、随便商用，保留原作者致敬即可。

## 致敬

- 邹鑫《小强升职记（第三版）》—— 方法论之源
- David Allen《Getting Things Done》—— GTD 元祖
- Stephen Covey《高效能人士的七个习惯》—— 四象限
- William Oncken《The Monkey Business》—— 猴子法则
- Francesco Cirillo《The Pomodoro Technique》—— 番茄工作法
