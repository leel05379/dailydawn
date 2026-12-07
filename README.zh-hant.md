<p align="center">
  <img src="./logo.svg" width="96" alt="DailyDawn logo" />
</p>

<h1 align="center">DailyDawn · 獨立開發者的 AI 趨勢日報</h1>

<p align="center"><b>🌐 <a href="./README.zh-hant.md">繁體中文</a> · <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a></b></p>

> **每天清晨 30 分鐘，看清今天值得做什麼、要避開什麼、誰在顛覆誰。**

[![Daily Report](https://github.com/leel05379/dailydawn/actions/workflows/daily-report.yml/badge.svg)](https://github.com/leel05379/dailydawn/actions/workflows/daily-report.yml)
[![Latest zh-hant](https://img.shields.io/badge/今日繁中-zh--hant%2F今日.md-orange)](./zh-hant/)
[![Latest zh](https://img.shields.io/badge/今日简中-zh%2F今日.md-orange)](./zh/)
[![Latest en](https://img.shields.io/badge/Today%20EN-en%2Ftoday.md-orange)](./en/)

<!-- LATEST_ISSUES_START -->

## 最近 3 期日報

- [2026-12-06 · 注意力变现价值量化 / Qwen4生态版本爆发 / 边缘隐私工具落地](https://dailydawn.dev/zh/2026-12-06)
  > Qwen4量化衍生版本集中上线 边缘端部署门槛大幅降低
- [2026-12-05 · 银行表单隐私泄露 / 用户隐私数据外溢 / 开发者权益维权](https://dailydawn.dev/zh/2026-12-05)
  > 美银行表单明文哈希SSNs数据外溢至X与Reddit
- [2026-12-04 · 轻量安全技能包 / 后量子密码搜索 / 双源安全数据集](https://dailydawn.dev/zh/2026-12-04)
  > Claude-BugHunter今日登榜 轻量安全变现路径清晰落地

[全部封存 →](./zh-hant/)

<!-- LATEST_ISSUES_END -->

---

## 為什麼值得每天看

你可能每天早上都要在 HN、Product Hunt、Reddit、HuggingFace、GitHub Trending 之間來回翻，手工拼出「今天到底發生了什麼」。這種事，LLM 比人做得又快又全。

DailyDawn 替你把這件事做完：每天 UTC 00:00 自動從 7 個訊號源抓取 150+ 條原始訊號，跨源去重後分進 5 個維度（**發現機會 / 技術選型 / 競爭情報 / 需求雷達 / 趨勢判斷**），每個維度派一個 agent 深挖，再由主筆合成結構化三語日報（繁中 / 簡中 / 英文）。

每篇約 5000 中文字 / 5500 英文詞，包含：

- **20 個今日專屬深度小節**——問題基於當日實際訊號動態生成，每天都不一樣
- **三級建置建議**——今日 2 小時 MVP / 週末延伸 / 本週更長線的賭注 / 本週風險
- **跨源關鍵詞漲幅**——Google Trends 7 日上升搜尋詞，捕捉買家意圖
- 整體圍繞「**獨立開發者本週該做什麼**」組織，不是新聞搬運

---

## 立刻閱讀

- 📖 今日日報：[繁體中文](./zh-hant/) · [简体中文](./zh/) · [English](./en/)
- 📦 全部封存：[繁體中文](./zh-hant/) · [简体中文](./zh/2026/) · [English](./en/2026/)
- 🌐 網站：<https://dailydawn.dev>
- 📬 電子報訂閱：<https://dailydawn.dev>
- 📡 RSS / JSON Feed：<https://dailydawn.dev/zh.json> · <https://dailydawn.dev/en.json>

---

## 一篇日報長這樣

```
# DailyDawn · 2026-04-18

> 📍 今日 Top 3 訊號
> 1. 高可信度：…1937 票 / 1425 評論…
> 2. 外部發現：…"agent memory" 7 日搜尋 +120%…
> 3. 雙重驗證：…HN + PH + HuggingFace 三源同步…

## 🧠 認知校準（600+ 字 POV 開篇）
## 🛠 手搓 MVP（一個具體可執行的 2 小時點子）

## 💰 變現縫隙   （4 個今日專屬子問題）
## ⚙️ 底層基建   （4 個）
## 🔬 逆向拆解   （4 個）
## 🎯 痛點狙擊   （4 個）
## 🔍 過濾噪音   （4 個，含關鍵詞漲幅）

## ✅ 執行清單
### 週末延伸建置
### 這一週更長線的賭注
### 本週最大的風險 / 陷阱
```

5 大章節 × 4 個今日專屬子小節 = **20 個深度切面**，每天的問題都不一樣（基於當日訊號動態生成）。每節都附帶「關鍵判斷」與「反向視角」。

---

## 資料來源

| 來源 | 接入方式 | 說明 |
|---|---|---|
| Hacker News | Algolia API | 24 小時內 points > 20 的貼文 |
| GitHub Trending | HTML 爬取 | 當日 trending Top 25 |
| Product Hunt | GraphQL API | 當日 votes Top 20 |
| Reddit | 公開 JSON | 12 個 subreddit，含 r/indiehackers、r/SideProject |
| HuggingFace | 公開 API | 7 日 likes 排序的模型與資料集 |
| V2EX | 公開 API | 中文技術社群熱議 |
| Google Trends | pytrends | 20 個獨立開發者關鍵詞的 7 日漲幅 |

任一來源失敗會自動跳過，不阻塞管線執行。

---

## 幕後流程

```
GitHub Actions cron · 每天 UTC 00:00
    │
    ├─ fetchers/*       非同步抓取 150+ 條原始訊號（約 30 秒）
    ├─ aggregator       跨源去重 · 保留 Top 60 + 全部 Trends
    │
    ├─ classifier               把訊號分進 5 個 bucket
    ├─ question_generator       為今天生成 20 個專屬問題（zh / zh-hant / en）
    ├─ source_digest            各來源聚類摘要
    │
    ├─ experts × 5 × 3 lang     5 位專家 × 4 子小節深度分析
    └─ editor × 3 lang          POV 開篇 + Top 3 + 三級建置合成
        │
        ├─ renderer  → zh/YYYY/YYYY-MM-DD.md + zh-hant/... + en/...
        ├─ generate_og + update_readme
        ├─ git push
        └─ webhook   → Web 層批次寄送電子報
```

可搭配任意 OpenAI 相容閘道（DeepSeek / OpenAI / 豆包等）。

---

## 技術堆疊

- **Python 3.12** · `httpx` · `asyncio` 全非同步
- **OpenAI SDK** 相容任意 LLM 閘道
- **GitHub Actions** 排程 + commit + webhook
- **pytrends** 抓取 Google Trends 關鍵詞漲幅
- **tenacity** 指數退避重試 + 優雅降級
- 零資料庫，純檔案管線

Web 層（訂閱 / 電子報分發）位於獨立私有儲存庫：Cloudflare Workers + D1 + Queues + Resend。

---

## 本地執行

```bash
git clone https://github.com/leel05379/dailydawn
cd dailydawn
pip install -r requirements.txt
cp .env.example .env    # 填入 LLM_API_KEY / LLM_BASE_URL / LLM_MODEL
python scripts/main.py  # 執行一次，產出 zh / zh-hant / en 今日日報
```

---

## License

MIT

---

## 友情連結

- [LINUX DO](https://linux.do/)
