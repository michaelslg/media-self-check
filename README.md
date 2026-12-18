# Media Self-Check（媒體自檢）

[繁體中文](README.md) | [简体中文](README.zh-CN.md) | [English summary](#english-summary)

AI 生成短片最常見嘅問題唔係生成唔到，而係生成完冇人逐格驗收就交付：跨段變臉、道具數量變咗、招牌亂碼、動作漏拍、對白講錯、首幀滲入上一場景。呢個 skill 係一套交付前驗收流程，俾 AI agent（或者真人劇組）跟住做，用抽格證據逐項查，缺陷行先，剪接修到先唔重生，慳生成額度。

## 核心做法

- **缺陷行先**：報告先列未通過同未核實，最後先講通過；未核實唔可以當通過。
- **量度自檢**：先量硬數字（片長、解像度、音量、硬切點、凍結／黑段），再抽格人眼查，唔靠縮圖同印象。
- **八道閘門**：輸入、量度、邊界、數量鎖、文字、音軌、剪接、案例卡，任何一道唔過就停低唔交付。
- **虛擬劇組六角色**：監制、美術、場記、聲音、剪接、派工分工，制作同驗收分開，唔准自己查自己放水。
- **尾格接力檢查**：下一段首幀用上一段實際尾格，逐段查邊界有冇滲入同變樣。
- **案例卡**：每次自檢沉澱一張卡，教訓轉成有名字嘅固定檢查項；重犯要標明並升級檢查。
- **修正循環**：挑出缺陷先剪接修正再自檢，達成目標先停止，唔報告「部分合格」就交貨。

## 點用

將 `SKILL.md` 放入你嘅 agent skill 目錄（支援 SKILL.md 格式嘅工具），或者直接將內容貼入對話做驗收清單。

交付一段生成短片之前，俾齊輸入：成品檔案、鎖定規格表、錨定圖／角色參考表、上一段成品、對白原文。然後叫 agent「自檢呢段」，佢會先量度抽格，再逐項驗收出報告。

冇 agent 都用得：照八道閘門逐道人手過，報告格式照 SKILL.md 寫。

## 範例

輸入：一段 10 秒生成短片，規格寫明主角戴一隻戒指喺右手食指、枱面兩杯飲品、對白一句。

自檢報告（節錄）：

- **未通過**：第 6 秒戒指變咗去左手，數量啱但位置錯；修法係重生呢段，剪接救唔到。第 2 秒背景招牌有偽文字；修法係裁邊或者模糊。
- **未核實**：音軌未聽，對白同口型未核實，唔寫通過。
- **通過**：飲品 exactly 2 杯全程不變；首格同上一段尾格場景一致；片長 10.0 秒、1920×1080、無凍結黑段。
- **閘門**：數量鎖閘門唔過（戒指位置），其餘七道過。
- **結論**：停低重做呢段，唔批量。

## 授權

MIT，見 [LICENSE](LICENSE)。

---

## English summary

Media Self-Check is a pre-delivery inspection workflow for AI-generated images and short video segments. Instead of trusting thumbnails or impressions, it measures hard numbers first (duration, resolution, loudness, scene cuts, freeze/black frames), extracts frames, and checks face consistency, locked-object counts and positions, scene continuity, on-screen text, action order, dialogue, subtitles and anatomy against a locked specification.

Key ideas: defects first in every report; unverified never counts as passed; eight delivery gates (input, measurement, boundary, count-lock, text, audio, edit, case card); a six-role virtual crew (producer, art, continuity, sound, editor, dispatcher) so making and checking stay separate; last-frame relay checks between segments; a case card after every inspection so lessons become named, repeatable checks; and a fix-and-recheck loop that prefers editing over regeneration to save generation quota.

To use it, drop `SKILL.md` into an agent that supports the SKILL.md format, or paste it into a chat as an acceptance checklist. Provide the clip, the locked spec, anchor/reference images, the previous segment and the dialogue lines, then ask the agent to self-check the segment before delivery.
