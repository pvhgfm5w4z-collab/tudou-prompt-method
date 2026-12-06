# 土豆姐提示词心法 · Codex 版

一个可复用的 Codex 技能。先让 AI 复述任务、确认成功条件，再执行并用可复核的证据交付。

## 来源

灵感来自「土豆姐」Lauren Tan（帐号 @poteto）的公开分享。我最初是从[敏霸1024 的小红书分享](https://www.xiaohongshu.com/discovery/item/6b11196f0000000004026285)接触到这套方法的。

Lauren Tan 参与 Grok Bot 的工程工作，也是 React Compiler 核心团队成员。AI Engineer CODE 将她列为 SpaceXSI 的 Principal Engineer。她在演讲中讲了怎样把反复出现的评审意见变成代码约束和可执行检查，以及怎样通过运行应用验证实际行为。[讲者介绍](https://ai.engineer/speakers/lauren-tan) · [演讲](https://ai.engineer/code/2026/talks/lauren-tan)

这是面向 Codex 的个人整理。新任务确认、同一任务直接续做、模糊需求的 8–12 个术语，以及证据交付格式，都是这个版本的工作约定。

## 安装

将本仓库的 `SKILL.md` 放进个人 Codex 技能目录 `~/.codex/skills/tudou-prompt-method/`。如果你设置了 `CODEX_HOME`，使用该目录下的 `skills/tudou-prompt-method/`。然后在 Codex 中调用 `$tudou-prompt-method`。
或者跟你的ai说：帮我下载https://github.com/pvhgfm5w4z-collab/tudou-prompt-method。

## 示例

> 用 $tudou-prompt-method 帮我重写合同查证需求。先复述任务，问清楚两条清单都命中时谁来选、依据从哪里来、我怎样验收。等我确认后再写。

预期先看到目标和验收条件。确认后，成稿应交代用户如何回读合同版本和原文、谁能确认计价，以及缺证据时如何保留待核记录。

