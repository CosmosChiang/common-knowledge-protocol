# 共同知識協定

正體中文 · [English](README.en.md)

`common-knowledge` 是一個 Codex skill，協助使用者與代理確認下一步依賴哪些共同前提、決定或版次。

## 何時使用

- **釐清意圖與範圍。** 確認使用者實際授權的工作。查過現有資料後，若仍有會影響行動的歧義，提出一個能區分選項的問題，同時繼續可獨立處理的工作。
- **協調有相依性的工作。** 若某位代理的下一步取決於另一位代理是否採用特定介面或版次，先查核採用證據，再開始相依工作。
- **移交共用檔案。** 確認前任負責人已停止寫入，再交接目前的變更與驗證結果。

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

當下一步取決於某項決定、版次或交接時，可在對話中指定 `$common-knowledge`。例如：

> 用 $common-knowledge 確認審查是否可以開始。審查需要先確認執行者已採用 API v2，請指出現有證據和還缺哪些確認。

skill 本文與參考文件均使用正體中文。可直接閱讀 [skill 入口](.agents/skills/common-knowledge/SKILL.md)、[人機對齊指引](.agents/skills/common-knowledge/references/human-alignment.md) 與 [多代理協調指引](.agents/skills/common-knowledge/references/multi-agent.md)。

## 授權

本專案採用 [MIT 授權](LICENSE)。
