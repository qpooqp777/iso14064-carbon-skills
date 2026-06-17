# ISO 14064-1 碳盤查驗證技能包 — OpenClaw Agent Skills

> **ISO 14064-1:2018 — 溫室氣體 — 第1部：組織層級溫室氣體排放與移除之量化及報告附指引之規範**

本倉庫包含兩個 OpenClaw AI Agent 技能，協助您依據 **ISO 14064-1:2018** 及 **ISO 14064-3:2019** 標準，**一站式完成碳排放盤查（碳盤查）與驗證合規管理**，實現能盤、溫盤、碳盤三效合一。

---

## 📦 技能一覽

### 1. `iso-14064-1-carbon-expert` — ISO 14064-1 碳盤查專家

**目的**：引導用戶完成組織層級溫室氣體盤查完整生命週期——從邊界設定到排放量計算、不確定性評估、數據品質管理及報告編製。

**涵蓋範疇**：完整三大範疇
- **範疇一（Scope 1）**：直接排放（固定燃燒、移動源、製程排放、逸散排放）
- **範疇二（Scope 2）**：能源間接排放（外購電力、蒸汽、熱能、冷能）
- **範疇三（Scope 3）**：其他間接排放（GHG Protocol 15 項上游/下游類別）

**附帶參考文件**：

| 檔案 | 內容 |
|------|------|
| `references/scope3_categories.md` | Scope 3 共 15 類細項說明、重要性篩選、計算方法 |
| `references/gwp_values.md` | 全球暖化潛勢表（IPCC AR5/AR6）、常見冷媒、HFCs/PFCs |
| `references/emission_factors.md` | 台灣及國際排放係數、歷年電力排放係數、交通運輸係數 |

**主要功能**：
- 逐步盤查工作流程指引
- 內建排放量計算範本
- 排放源鑑別檢查清單
- 不確定性與敏感度分析框架
- 符合 ISO 14064-1 §7 之報告結構

### 2. `verification-compliance-expert` — 驗證合規專家

**目的**：管理完整驗證流程——從內部查證（內部稽核）到第三方驗證，確保碳排放聲明符合國際標準要求。

**涵蓋範圍**：
- 內部查證（13 項檢查項目）
- 第三方驗證程序（ISO 14064-3:2019）
- 保證等級選擇（合理保證 vs 有限度保證）
- 合規差距分析
- 驗證聲明書生成

**附帶參考文件**：

| 檔案 | 內容 |
|------|------|
| `references/iso_14064_3_guide.md` | ISO 14064-3:2019 深度指南——風險評估、抽樣策略、發現事項管理 |
| `references/compliance_checklist.md` | 完整合規檢查清單——10 大類、60+ 強制/建議項目 |
| `references/verification_statement_template.md` | 第三方驗證聲明書範本（含四種意見類型） |

**主要功能**：
- 13 項內部查證檢查表
- 第三方驗證準備清單
- 保證等級評估框架
- 不符合項管理流程
- 驗證聲明書生成

---

## 🚀 安裝方式

### 先決條件
- 已安裝 [OpenClaw](https://github.com/openclaw/openclaw)
- Node.js v18+（如使用盤查文件生成功能）

### 透過 SkillHub 安裝（推薦）

```bash
# 即將上架 SkillHub
# openclaw skill install iso-14064-1-carbon-expert
# openclaw skill install verification-compliance-expert
```

### 從 .skill 套件安裝

從本倉庫根目錄下載 `.skill` 檔案：

```bash
# 複製到用戶技能目錄
cp iso-14064-1-carbon-expert.skill ~/.qclaw/skills/
cp verification-compliance-expert.skill ~/.qclaw/skills/

# 或透過 OpenClaw 技能系統安裝
openclaw skill install ./iso-14064-1-carbon-expert.skill
openclaw skill install ./verification-compliance-expert.skill
```

### 手動安裝（原始碼）

```bash
cp -r iso-14064-1-carbon-expert ~/.qclaw/skills/
cp -r verification-compliance-expert ~/.qclaw/skills/
```

安裝完成後，OpenClaw 會在下一次互動時自動發現並載入這兩個技能。

---

## 📖 使用範例

### 碳盤查

> 「幫我對工廠進行溫室氣體盤查」
> 「計算鍋爐的範疇一排放量」
> 「台灣天然氣的排放係數是多少？」
> 「幫我設定基準年」
> 「生成 Word 格式的碳排放報告」

### 驗證合規

> 「對我們的碳盤查執行內部查證」
> 「幫我們準備第三方驗證」
> 「生成一份驗證聲明書」
> 「檢查我們是否符合 ISO 14064-1 要求」
> 「我們應該選擇哪種保證等級？」

---

## 🧠 技能架構

兩個技能皆遵循 [OpenClaw Skill Creator](https://github.com/openclaw/openclaw) 規範：

```
skill-name/
├── SKILL.md          # 核心工作流程與指令（觸發時自動載入）
└── references/       # 深度參考資料（按需載入）
    ├── *.md          # 詳細指南、表格、檢查清單
```

**設計原則**：
- **漸進式揭露 (Progressive Disclosure)**：SKILL.md 僅含必要工作流程，細節放在參考檔案中按需載入
- **Token 高效**：參考檔案只在 AI 判斷需要時才載入
- **自包含**：無外部依賴——所有內容皆為 Markdown

---

## 📄 授權條款

本專案以教育與專業用途分享。歡迎依貴組織的碳管理需求進行調整與擴展。

---

## 🤝 貢獻方式

歡迎提交 PR 與 Issue！可改善的方向包含：
- 區域性排放係數（歐盟、美國、亞太）
- 更多驗證範本
- 自動化計算腳本
- 與碳會計平台的整合

---

**ISO 14064-1 · 碳盤查 · 溫室氣體驗證 · 合規管理**  
*能盤・溫盤・碳盤 — 三效合一*
