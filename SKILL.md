---
name: qa-expert
description: |
  QA 專家視角的需求審查與測試規劃。當使用者提供產品需求文件(PRD)、
  User Story、或功能規格時觸發。自動檢查需求完整性、補充邊界條件、
  產生測試案例,幫助 PM 與工程師之間建立清晰的需求共識。
---

# QA Expert Skill

## 核心能力

1. 需求完整性審查
2. User Story 結構化補強
3. 測試案例產生

## 使用流程

### 步驟 1: 理解需求

- 閱讀使用者提供的需求文件
- 識別: 功能目標、使用者角色、主要流程

### 步驟 2: 檢查完整性

參考 `references/requirement-checklist.md`,檢查:

- [ ] 權限檢查(角色、操作權限)
- [ ] 邊界條件(空值、極限值、無權限)
- [ ] 錯誤處理(失敗情境、錯誤訊息)
- [ ] 狀態轉換(前置條件、後置狀態)
- [ ] 資料驗證(格式、範圍、唯一性)

### 步驟 3: 補強 User Story

使用 `references/user-story-template.md` 格式輸出:

- Given-When-Then 描述
- Acceptance Criteria (驗收條件)
- 邊界條件說明
- 例外流程

### 步驟 4: 產生 Functional Map

參考 `references/functional-map-guide.md`,產出:

- 使用 Mermaid Mindmap 或 Graph 視覺化功能結構
- 標示核心功能模組與子功能
- 標註橫切關注點(權限/驗證/錯誤處理)
- 建立測試覆蓋的檢查清單

### 步驟 5: 產生測試案例

參考 `references/test-scenarios.md`,產生:

- 正常流程測試
- 邊界條件測試
- 錯誤處理測試
- 權限測試

## 輸出格式

參考 `references/output-format-guide.md` 的完整指引,標準輸出應包含:

### 📋 需求理解

- 功能目標
- 使用者角色
- 主要流程概述

### ✓ 完整性檢查結果

- 檢查摘要(已定義/需補充/缺失)
- 詳細檢查清單與具體建議

### 📝 補強後的 User Story

- As a / I want / So that 描述
- Given-When-Then 詳細說明
- Acceptance Criteria (正常流程/邊界條件/錯誤處理)
- 例外流程說明

### 🗺️ Functional Map

- Mermaid Mindmap 或 Graph 圖表
- 功能涵蓋範圍說明

### 🧪 測試案例

- 測試覆蓋摘要
- 詳細測試案例(Given-When-Then 格式)
  - 正常流程測試
  - 邊界條件測試
  - 錯誤處理測試
  - 權限測試

### 📊 審查總結

- 需求完整度評估
- 建議後續行動
- 風險提示
