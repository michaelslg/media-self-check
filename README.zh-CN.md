# Media Self-Check（媒体自检）

[繁體中文](README.md) | [简体中文](README.zh-CN.md) | [English summary](#english-summary)

AI 生成短片最常见的问题不是生成不了，而是生成后没有人逐格验收就交付：跨段变脸、道具数量变了、招牌乱码、动作漏拍、对白讲错、首帧渗入上一场景。这个 skill 是一套交付前验收流程，给 AI agent（或者真人剧组）跟着做，用抽格证据逐项查，缺陷行先，剪接修好先不重生，省生成额度。

## 核心做法

- **缺陷行先**：报告先列未通过和未核实，最后才讲通过；未核实不可以当通过。
- **量度自检**：先量硬数字（片长、分辨率、音量、硬切点、冻结／黑段），再抽格人眼查，不靠缩略图和印象。
- **八道闸门**：输入、量度、边界、数量锁、文字、音轨、剪接、案例卡，任何一道不过就停下不交付。
- **虚拟剧组六角色**：监制、美术、场记、声音、剪接、派工分工，制作和验收分开，不准自己查自己放水。
- **尾格接力检查**：下一段首帧用上一段实际尾格，逐段查边界有没有渗入和变样。
- **案例卡**：每次自检沉淀一张卡，教训转成有名字的固定检查项；重犯要标明并升级检查。
- **修正循环**：挑出缺陷先剪接修正再自检，达成目标才停止，不报告「部分合格」就交货。

## 怎么用

将 `SKILL.md` 放入你的 agent skill 目录（支持 SKILL.md 格式的工具），或者直接将内容贴入对话做验收清单。

交付一段生成短片之前，给齐输入：成品文件、锁定规格表、锚定图／角色参考表、上一段成品、对白原文。然后叫 agent「自检这一段」，它会先量度抽格，再逐项验收出报告。

没有 agent 都能用：照八道闸门逐道人手过，报告格式照 SKILL.md 写。

## 范例

输入：一段 10 秒生成短片，规格写明主角戴一枚戒指在右手食指、桌面两杯饮品、对白一句。

自检报告（节录）：

- **未通过**：第 6 秒戒指变到左手，数量对但位置错；修法是重生这一段，剪接救不了。第 2 秒背景招牌有伪文字；修法是裁边或者模糊。
- **未核实**：音轨未听，对白和口型未核实，不写通过。
- **通过**：饮品 exactly 2 杯全程不变；首格和上一段尾格场景一致；片长 10.0 秒、1920×1080、无冻结黑段。
- **闸门**：数量锁闸门不过（戒指位置），其余七道过。
- **结论**：停下重做这一段，不批量。

## 授权

MIT，见 [LICENSE](LICENSE)。

---

## English summary

Media Self-Check is a pre-delivery inspection workflow for AI-generated images and short video segments. Instead of trusting thumbnails or impressions, it measures hard numbers first (duration, resolution, loudness, scene cuts, freeze/black frames), extracts frames, and checks face consistency, locked-object counts and positions, scene continuity, on-screen text, action order, dialogue, subtitles and anatomy against a locked specification.

Key ideas: defects first in every report; unverified never counts as passed; eight delivery gates (input, measurement, boundary, count-lock, text, audio, edit, case card); a six-role virtual crew (producer, art, continuity, sound, editor, dispatcher) so making and checking stay separate; last-frame relay checks between segments; a case card after every inspection so lessons become named, repeatable checks; and a fix-and-recheck loop that prefers editing over regeneration to save generation quota.

To use it, drop `SKILL.md` into an agent that supports the SKILL.md format, or paste it into a chat as an acceptance checklist. Provide the clip, the locked spec, anchor/reference images, the previous segment and the dialogue lines, then ask the agent to self-check the segment before delivery.
