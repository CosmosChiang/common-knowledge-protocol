# 共同知識協定

正體中文 · [English](README.en.md)

`common-knowledge` 是一個 Codex skill，協助使用者與代理確認下一步依賴哪些共同前提、決定或版次。

## 何時使用

- **釐清意圖與範圍。** 確認使用者實際授權的工作。查過現有資料後，若仍有會影響行動的歧義，提出一個能區分選項的問題，同時繼續可獨立處理的工作。
- **跨對話續接。** 用可存取的任務紀錄和目前工作區核對進度，從原有授權範圍內的下一步繼續。
- **協調有相依性的工作。** 共用決定改版時，沿實際相依關係找出需要重驗的工作、測試和審查結論。採用證據不足時，向能提供證據的人提出具體請求，讓已授權的獨立工作繼續。
- **移交共用檔案。** 確認前任負責人已停止寫入，再交接目前的變更與驗證結果。
- **核對交付條件。** 逐項查驗目前版次與目標環境的證據。必要條件全部通過才判定可交付，單代理工作也適用。

單純翻譯或小幅改字等明確任務可以直接處理。

## 安裝

備妥 Node.js 與 npm 後，在要使用 skill 的專案目錄執行以下命令。

```sh
npx skills add CosmosChiang/common-knowledge-protocol --skill common-knowledge -a codex --copy
```

如果本機的 `common-knowledge-protocol` 資料夾和目標專案位於同一個上層目錄，請在目標專案內執行以下命令。目錄配置不同時，請調整相對路徑。

```powershell
npx.cmd skills add "../common-knowledge-protocol" --skill common-knowledge -a codex --copy
```

skill 會安裝到目標專案的 `.agents/skills/common-knowledge/`。若要讓同一使用者帳號下的各個專案都能使用，可加上 `-g`。專案層級安裝可用 `npx skills list -a codex` 確認。

## 在 Codex 中使用

需要續接任務、追查改版影響或核對證據時，可在對話中指定 `$common-knowledge`。

> 用 $common-knowledge 續接昨天的工作。API 已改為 v2，請用目前工作區確認哪些驗證仍適用、哪些需要重驗。若審查受阻，請擬一則給證據提供者的補證訊息。

skill 本文與參考文件均使用正體中文。可直接閱讀 [skill 入口](.agents/skills/common-knowledge/SKILL.md)、[人機對齊指引](.agents/skills/common-knowledge/references/human-alignment.md) 與 [多代理協調指引](.agents/skills/common-knowledge/references/multi-agent.md)。

## 授權

本專案採用 [MIT 授權](LICENSE)。
