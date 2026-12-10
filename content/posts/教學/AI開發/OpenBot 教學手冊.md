+++
date = '2026-12-10T19:05:04+08:00'
draft = false
title = 'OpenBot 教學手冊'
tags = ['教學', 'AI開發']
categories = ['教學']
+++

# OpenBot 教學手冊

> **OpenBot 企業級 AI Agent 開發工作平台：導入、建置、治理、開發與維運教學手冊**
> OpenBot Enterprise AI Agent Workspace - Adoption, Installation, Governance, Development and Operations Handbook
> 適用對象：資深工程師、Software Architect、SA／SD、DevOps／平台工程、QA、DBA、資安與維運人員
> 文件性質：企業內部開發規範與教育訓練教材（偏「實戰與維運」）
> 版本基準：OpenBot **v1.2.14**（GitHub Release 2026-12-09，tag commit `8063769d`）、Helm chart `openbot`／`openbot-bundle` **1.2.14**、bundle 內含 CopilotKit Intelligence chart **0.17.0-rc.4**
> 實測環境：Windows 11 Pro、Podman 5.8.3（WSL2 machine）、Node.js 24.16、Python 3.12、Git Bash、PowerShell 7
> 研究與查證日期：2026-12-10

---

## 重要聲明

1. **OpenBot 是「AI Agent 的工作與治理平台」，不是另一個 Agent Framework。** 它負責登入與權限、Bot 管理、工具授權（grants）、Agent Computer（瀏覽器、Shell、檔案）、MCP 連線、人工核准、Cedar 規則、稽核與排程。Agent 的「思考」可以交給 OpenBot 內建引擎，也可以交給你自己用 LangGraph、CrewAI、Google ADK 等框架寫的 Agent，透過 AG-UI 接進來。本手冊每一節都會標明某項能力屬於「OpenBot 原生」「CopilotKit Intelligence（另行授權）」「外部 Framework」「MCP」還是「企業自建」。
2. **OpenBot 的原始碼是 MIT，但它跑不起來不靠 Intelligence。** v1.2.14 啟動時**必須**設定 `INTELLIGENCE_API_URL`、`INTELLIGENCE_GATEWAY_WS_URL` 與 Intelligence runtime key（`CPK_INTELLIGENCE_API_KEY`，或舊名 `INTELLIGENCE_API_KEY`）。CopilotKit Intelligence 是**另行授權、原始碼未公開**的元件（`github.com/CopilotKit/Intelligence` 查詢回 404），負責持久化對話、Memory、Automatic Learning。筆電可用 30 天可續期的免費 local license；Kubernetes 評估要 trial license；正式環境要 production license（第 1、15 章）。
3. **後端伺服器不在公開 Repository 裡。** 自 1.1.0 起，server、agent-computer、supervisor 只以 `ghcr.io/copilotkit/openbot` 等映像發佈；Repository 內是前端 app、16 種 Agent 範例、API 規格（OpenAPI／AsyncAPI）、腳本與文件。因此本手冊對 server 內部行為的描述，只能以官方文件與 API 規格為依據，無法讀原始碼驗證（第 3 章）。
4. **出廠預設值不適合金融業直接上線。** 以下皆已在官方文件或 chart 原始碼核實（第 11 章逐項處理）：
   - 治理規則雖然 fail-closed，但出廠預設是 `deny: []`、`allow: ["true"]`，等於**全部允許**。
   - Kubernetes 兩個 chart 預設 `management.enabled: true`：每分鐘以 mTLS 回報 CopilotKit，並可接收簽章過的重啟／support bundle 指令；登記後預設每日送出產品統計（`config.productAnalytics: true`）。
   - 自 1.2.14 起，bug report 預設送往 CopilotKit（`OPENBOT_BUG_REPORTS=off` 關閉）。
   - Parallel、Exa、Firecrawl 三個網路研究服務首次啟動即開，查詢內容會送到第三方。
   - 組織的 Apps 預設「open」，任何成員都能替整個組織接上一個 App 或 MCP Server。
   - 範例 `.env.example` 內含公開的 `KEY_ENCRYPTION_KEY`（全 A）、`OPENBOT_SINGLE_USER=true` 與資料庫帳密 `openbot/openbot`。
5. **版本變動非常快。** 2026-12-01～12-09 九天內發了 10 個版本（v1.2.5～v1.2.14）。本手冊的指令、環境變數與 UI 名稱以 v1.2.14 為準；升級前一律重讀 Release Notes 與 `release-policy.json`（第 19 章）。

## 閱讀約定

### 驗證標記

| 標記 | 意義 |
|---|---|
| ✅ 已實測 | 本手冊作者在上述環境實際執行過，輸出節錄自實跑結果 |
| 📖 依官方文件 | 依 v1.2.14 官方文件、OpenAPI 規格或 chart 原始碼撰寫，未實際啟動 OpenBot 驗證 |
| 🧪 未實測 | 合理推論或需貴單位環境才能驗證（例如連上真實 LLM、K8s 叢集）；導入前必須自行 PoC |
| ⚠️ 待官方文件確認 | 官方資料沒有寫清楚或互相矛盾，本手冊明確標出 |

> 📌 **本版實測範圍**：依專案決策，本版**不啟動 OpenBot、不連接 LLM**。已實測的是手冊附帶的實作檔：Cedar 規則檢查器、tenant package 檢查器、LangGraph AG-UI Agent（以假模型跑完整 AG-UI run、Podman 建置映像並啟動）、MCP Server、逆向工程證據核對、升級快照比對、強化設定檢查、資料庫備份與還原演練。OpenBot 本身的安裝、UI 操作與 Agent 對話皆為 📖 或 🧪。

### 實作檔（📄）

手冊中以 `📄 路徑` 標示的程式碼區塊，是可以直接存檔使用的完整檔案，路徑一律相對於實作目錄 `openbot-lab/`：

```text
openbot-lab/
├── cedar/                Boundaries 規則、近似 schema、檢查器與測試案例（第 11 章）
├── tenant/               tenant package（10 個角色 Bot）與檢查器（第 6、12 章）
├── agent-legacy/         LangGraph＋AG-UI 的逆向分析 Agent（第 8、13 章）
├── mcp-legacy-repo/      企業內部唯讀原始碼 MCP Server（第 9 章）
├── legacy-sample/        虛構的 Java 舊系統（第 13、14 章）
├── reverse/              靜態清冊與證據核對工具（第 13 章）
├── upgrade/              升級前後快照比對（第 14 章）
├── deploy/               正式環境 .env／Helm values 範本與強化檢查（第 5、11、19 章）
└── ops/                  安裝前檢查、資料庫備份（第 4、18 章）
```

所有範例資料（客戶、訂單、網域 `corp.example.com`、帳號、金鑰）一律為虛構假資料；`REPLACE_ME` 代表要由密鑰管理服務注入的值。

### 用語對照

| 本手冊用語 | OpenBot 原文 | 說明 |
|---|---|---|
| Bot | Bot／coworker | 一個有名稱、角色、模型、工具授權的 AI 同事 |
| 執行引擎、Harness | harness | Bot 背後實際跑的 Agent Framework（LangGraph、CrewAI…） |
| 工具授權 | Bot grants | 這個 Bot 可以用哪些 App action、Skill、可以交辦哪些 Bot |
| 邊界規則 | Boundaries | 以 Cedar 撰寫、對 Bot 動作做 forbid／permit 的組織規則 |
| 人工核准 | Approvals | 刪除、寄送、分享、發佈、付款等動作先問人 |
| 稽核紀錄 | Activity／audit events | 每個動作的決策與結果 |
| 排程 | Routines | Bot 依 cron 定時執行的工作 |
| 電腦、Agent Computer | Computer | Bot 專屬的 Chromium、`/workspace`、Shell 執行環境 |

## 版本紀錄

| 版本 | 日期 | 說明 |
|---|---|---|
| 1.0 | 2026-12-10 | 初版：以 OpenBot v1.2.14 為基準；23 章；附 Cedar／tenant／AG-UI Agent／MCP／逆向／升級／維運實作檔與檢查工具；經獨立審查（4 BLOCKER、8 MAJOR、3 MINOR）修正，見附錄 H |

## 目錄

- [第 1 章 OpenBot 平台介紹](#第-1-章-openbot-平台介紹)
  - [1.1 OpenBot 是什麼](#11-openbot-是什麼)
  - [1.2 發展背景與設計目標](#12-發展背景與設計目標)
  - [1.3 OpenBot 解決什麼問題](#13-openbot-解決什麼問題)
  - [1.4 OpenBot 與一般 AI Chatbot 的差異](#14-openbot-與一般-ai-chatbot-的差異)
  - [1.5 OpenBot 與 ChatGPT、Claude、GitHub Copilot 的差異](#15-openbot-與-chatgptclaudegithub-copilot-的差異)
  - [1.6 OpenBot 與 Dify、n8n、LangGraph、CrewAI 的差異](#16-openbot-與-difyn8nlanggraphcrewai-的差異)
  - [1.7 優點、缺點與限制](#17-優點缺點與限制)
  - [1.8 適用與不適用的情境](#18-適用與不適用的情境)
  - [1.9 OpenBot 在企業 AI SDLC 的定位](#19-openbot-在企業-ai-sdlc-的定位)
  - [1.10 企業導入的效益與風險](#110-企業導入的效益與風險)
  - [1.11 授權分析：OpenBot 與 Intelligence 要分開看](#111-授權分析openbot-與-intelligence-要分開看)
- [第 2 章 OpenBot 系統架構](#第-2-章-openbot-系統架構)
  - [2.1 整體系統架構](#21-整體系統架構)
  - [2.2 元件逐一說明](#22-元件逐一說明)
  - [2.3 Agent 執行流程](#23-agent-執行流程)
  - [2.4 Agent Computer 執行架構](#24-agent-computer-執行架構)
  - [2.5 MCP 工具整合架構](#25-mcp-工具整合架構)
  - [2.6 AG-UI 通訊架構](#26-ag-ui-通訊架構)
  - [2.7 Human-in-the-loop 審核流程](#27-human-in-the-loop-審核流程)
  - [2.8 Agent Governance 權限控制流程](#28-agent-governance-權限控制流程)
  - [2.9 企業 AI Agent 多代理人協作架構](#29-企業-ai-agent-多代理人協作架構)
  - [2.10 常見架構問題](#210-常見架構問題)
- [第 3 章 技術堆疊與元件介紹](#第-3-章-技術堆疊與元件介紹)
  - [3.1 技術堆疊總覽](#31-技術堆疊總覽)
  - [3.2 主要元件說明](#32-主要元件說明)
  - [3.3 Agent Framework 與 harness 清單](#33-agent-framework-與-harness-清單)
  - [3.4 其他子專案](#34-其他子專案)
- [第 4 章 OpenBot 安裝前準備](#第-4-章-openbot-安裝前準備)
  - [4.1 個人開發環境](#41-個人開發環境)
  - [4.2 企業測試環境（單機 Linux＋Docker）](#42-企業測試環境單機-linuxdocker)
  - [4.3 Kubernetes 企業環境](#43-kubernetes-企業環境)
  - [4.4 硬體規格](#44-硬體規格)
  - [4.5 網路需求與 Port 清單](#45-網路需求與-port-清單)
  - [4.6 防火牆規則範例](#46-防火牆規則範例)
  - [4.7 環境檢查指令](#47-環境檢查指令)
  - [4.8 安裝前檢查 Checklist](#48-安裝前檢查-checklist)
- [第 5 章 OpenBot 安裝實作](#第-5-章-openbot-安裝實作)
  - [5.1 GitHub Source Code 安裝](#51-github-source-code-安裝)
  - [5.2 Windows＋WSL2 安裝](#52-windowswsl2-安裝)
  - [5.3 Docker 部署](#53-docker-部署)
  - [5.4 Kubernetes 部署](#54-kubernetes-部署)
- [第 6 章 OpenBot 設定與管理](#第-6-章-openbot-設定與管理)
  - [6.1 初始系統設定](#61-初始系統設定)
  - [6.2 使用者及帳號管理](#62-使用者及帳號管理)
  - [6.3 Organization 管理](#63-organization-管理)
  - [6.4 Bot 建立及管理](#64-bot-建立及管理)
  - [6.5 Bot Role 設定](#65-bot-role-設定)
  - [6.6 Bot System Instructions](#66-bot-system-instructions)
  - [6.7 Agent Framework 設定](#67-agent-framework-設定)
  - [6.8 Model Provider 設定](#68-model-provider-設定)
  - [6.9 MCP Server 設定](#69-mcp-server-設定)
  - [6.10 External Tool 設定（Composio、Arcade、網路研究）](#610-external-tool-設定composioarcade網路研究)
  - [6.11 Browser 設定](#611-browser-設定)
  - [6.12 Computer 設定](#612-computer-設定)
  - [6.13 File Access 設定](#613-file-access-設定)
  - [6.14 Credential 設定（Vault）](#614-credential-設定vault)
  - [6.15 Permission 設定](#615-permission-設定)
  - [6.16 Approval 設定](#616-approval-設定)
  - [6.17 Cedar Policy 設定（Boundaries）](#617-cedar-policy-設定boundaries)
  - [6.18 Audit Log 查詢（Activity）](#618-audit-log-查詢activity)
  - [6.19 Routine 排程設定](#619-routine-排程設定)
  - [6.20 Integration 設定](#620-integration-設定)
- [第 7 章 AI Model 整合](#第-7-章-ai-model-整合)
  - [7.1 支援方式總覽](#71-支援方式總覽)
  - [7.2 設定層級](#72-設定層級)
  - [7.3 OpenAI](#73-openai)
  - [7.4 Anthropic Claude](#74-anthropic-claude)
  - [7.5 Google Gemini](#75-google-gemini)
  - [7.6 OpenAI-compatible API、Ollama、vLLM 與企業私有模型](#76-openai-compatible-apiollamavllm-與企業私有模型)
  - [7.7 Agent 如何使用模型](#77-agent-如何使用模型)
  - [7.8 Context Window、Token Cost、Rate Limit](#78-context-windowtoken-costrate-limit)
  - [7.9 模型選擇建議](#79-模型選擇建議)
  - [7.10 資料安全及隱私](#710-資料安全及隱私)
- [第 8 章 AG-UI 與 Agent Framework 整合](#第-8-章-ag-ui-與-agent-framework-整合)
  - [8.1 AG-UI 是什麼](#81-ag-ui-是什麼)
  - [8.2 設計目的](#82-設計目的)
  - [8.3 AG-UI Event Protocol](#83-ag-ui-event-protocol)
  - [8.4 Agent 與 Frontend 的互動：OpenBot 送給 Agent 的內容](#84-agent-與-frontend-的互動openbot-送給-agent-的內容)
  - [8.5 AG-UI Endpoint 與 Agent Registration](#85-ag-ui-endpoint-與-agent-registration)
  - [8.6 Agent Execution、Event Streaming、Tool Call、State、Error Handling](#86-agent-executionevent-streamingtool-callstateerror-handling)
  - [8.7 框架整合一覽](#87-框架整合一覽)
  - [8.8 完整案例：LangGraph Legacy Analyzer 接入 OpenBot](#88-完整案例langgraph-legacy-analyzer-接入-openbot)
  - [8.9 怎麼驗證「角色真的送到模型」](#89-怎麼驗證角色真的送到模型)
- [第 9 章 MCP 工具整合](#第-9-章-mcp-工具整合)
  - [9.1 MCP 架構](#91-mcp-架構)
  - [9.2 Authentication 與 Authorization](#92-authentication-與-authorization)
  - [9.3 Tool Permission 與 MCP Security](#93-tool-permission-與-mcp-security)
  - [9.4 OpenBot 內建與第三方整合](#94-openbot-內建與第三方整合)
  - [9.5 實作案例一：自建「唯讀原始碼」MCP Server（✅ 已實測）](#95-實作案例一自建唯讀原始碼mcp-server-已實測)
  - [9.6 實作案例二：Notion（每人身分，讀＋寫）](#96-實作案例二notion每人身分讀寫)
  - [9.7 實作案例三：Composio 接 GitHub／Jira（Personal vs Shared）](#97-實作案例三composio-接-githubjirapersonal-vs-shared)
  - [9.8 如何限制 Agent 使用 MCP 工具、防止濫用](#98-如何限制-agent-使用-mcp-工具防止濫用)
- [第 10 章 Agent Computer 與 Browser Automation](#第-10-章-agent-computer-與-browser-automation)
  - [10.1 Agent Computer 架構](#101-agent-computer-架構)
  - [10.2 每個 Bot 的獨立執行環境](#102-每個-bot-的獨立執行環境)
  - [10.3 Chromium Browser 與 Browser Profile](#103-chromium-browser-與-browser-profile)
  - [10.4 Browser Automation、Shell Execution、File System、Screenshot](#104-browser-automationshell-executionfile-systemscreenshot)
  - [10.5 Browser Login 與網站操作](#105-browser-login-與網站操作)
  - [10.6 2FA／MFA 與真人接管](#106-2famfa-與真人接管)
  - [10.7 Computer Lifecycle](#107-computer-lifecycle)
  - [10.8 Container Isolation 與 Network Policy](#108-container-isolation-與-network-policy)
  - [10.9 Computer Resource Management](#109-computer-resource-management)
  - [10.10 實際案例：測試環境巡檢 Bot（🧪）](#1010-實際案例測試環境巡檢-bot)
  - [10.11 如何防止未授權網站、危險命令、不該讀的檔案](#1011-如何防止未授權網站危險命令不該讀的檔案)
- [第 11 章 Agent Governance 與企業資安](#第-11-章-agent-governance-與企業資安)
  - [11.1 Cedar Policy（Boundaries）](#111-cedar-policyboundaries)
  - [11.2 Human-in-the-loop](#112-human-in-the-loop)
  - [11.3 Enterprise Security](#113-enterprise-security)
  - [11.4 金融業應用安全規範：從標準到 OpenBot 管理措施](#114-金融業應用安全規範從標準到-openbot-管理措施)
- [第 12 章 OpenBot 輔助 AI 軟體開發實戰](#第-12-章-openbot-輔助-ai-軟體開發實戰)
  - [12.1 分工：誰負責什麼](#121-分工誰負責什麼)
  - [12.2 多 Agent 協作流程](#122-多-agent-協作流程)
  - [12.3 步驟 1～10：建立專案 Bot 與 10 個角色 Agent](#123-步驟-110建立專案-bot-與-10-個角色-agent)
  - [12.4 步驟 11：設定各 Agent 的權限](#124-步驟-11設定各-agent-的權限)
  - [12.5 步驟 12～13：設定 MCP Tools 與 Git Repository 存取](#125-步驟-1213設定-mcp-tools-與-git-repository-存取)
  - [12.6 步驟 14：需求分析](#126-步驟-14需求分析)
  - [12.7 步驟 15：產生系統設計文件](#127-步驟-15產生系統設計文件)
  - [12.8 步驟 16：產生程式碼](#128-步驟-16產生程式碼)
  - [12.9 步驟 17：執行測試](#129-步驟-17執行測試)
  - [12.10 步驟 18～19：Code Review 與 Security Review](#1210-步驟-1819code-review-與-security-review)
  - [12.11 步驟 20：建立部署文件](#1211-步驟-20建立部署文件)
- [第 13 章 OpenBot 輔助系統逆向工程實戰](#第-13-章-openbot-輔助系統逆向工程實戰)
  - [13.1 防止 AI 臆測的三個原則](#131-防止-ai-臆測的三個原則)
  - [13.2 步驟 1：建立 Legacy Analysis Bot](#132-步驟-1建立-legacy-analysis-bot)
  - [13.3 步驟 2：設定專屬 Computer](#133-步驟-2設定專屬-computer)
  - [13.4 步驟 3：授權唯讀存取 Git Repository](#134-步驟-3授權唯讀存取-git-repository)
  - [13.5 步驟 4：使用 Shell 執行程式碼分析](#135-步驟-4使用-shell-執行程式碼分析)
  - [13.6 步驟 5～6：使用 Agent 分析程式碼與模組依賴](#136-步驟-56使用-agent-分析程式碼與模組依賴)
  - [13.7 步驟 7～8：分析資料庫 Schema 與 Stored Procedure](#137-步驟-78分析資料庫-schema-與-stored-procedure)
  - [13.8 步驟 9：還原業務規則](#138-步驟-9還原業務規則)
  - [13.9 步驟 10～11：分析 Batch 流程與外部系統介接](#139-步驟-1011分析-batch-流程與外部系統介接)
  - [13.10 步驟 12～14：產生 UML、ERD 與系統規格](#1310-步驟-1214產生-umlerd-與系統規格)
  - [13.11 步驟 15：產生逆向工程報告並核對證據（✅ 已實測）](#1311-步驟-15產生逆向工程報告並核對證據-已實測)
  - [13.12 步驟 16：人工確認及修正](#1312-步驟-16人工確認及修正)
  - [13.13 確保程式碼、資料庫與客戶資料不外洩](#1313-確保程式碼資料庫與客戶資料不外洩)
- [第 14 章 OpenBot 輔助 Framework Upgrade 實戰](#第-14-章-openbot-輔助-framework-upgrade-實戰)
  - [14.1 升級流程總覽](#141-升級流程總覽)
  - [14.2 步驟 1～7：建立 Migration Bot 與各角色 Agent](#142-步驟-17建立-migration-bot-與各角色-agent)
  - [14.3 步驟 8～10：分析原始碼、Dependency 與 Breaking Changes](#143-步驟-810分析原始碼dependency-與-breaking-changes)
  - [14.4 步驟 11：建立升級計畫（需人工核准）](#144-步驟-11建立升級計畫需人工核准)
  - [14.5 步驟 12：執行程式碼修改（Git Branch、Commit、Tag、Backup）](#145-步驟-12執行程式碼修改git-branchcommittagbackup)
  - [14.6 步驟 13～14：自動化測試與升級前後比對（✅ 比對工具已實測）](#146-步驟-1314自動化測試與升級前後比對-比對工具已實測)
  - [14.7 步驟 15：產生 Migration Report](#147-步驟-15產生-migration-report)
  - [14.8 步驟 16～17：人工核准與部署計畫](#148-步驟-1617人工核准與部署計畫)
  - [14.9 升級檢查表](#149-升級檢查表)
- [第 15 章 Agent Skills、Memory、Knowledge 與 RAG](#第-15-章-agent-skillsmemoryknowledge-與-rag)
  - [15.1 名詞與歸屬](#151-名詞與歸屬)
  - [15.2 Agent Instructions 與 Skills](#152-agent-instructions-與-skills)
  - [15.3 Memory](#153-memory)
  - [15.4 Automatic Learning：預設開啟，要先決定](#154-automatic-learning預設開啟要先決定)
  - [15.5 OpenBot、Intelligence 與外部 RAG 平台的關係](#155-openbotintelligence-與外部-rag-平台的關係)
  - [15.6 公司內部技術知識庫案例](#156-公司內部技術知識庫案例)
  - [15.7 Knowledge Governance](#157-knowledge-governance)
- [第 16 章 Routines 與自動化工作流程](#第-16-章-routines-與自動化工作流程)
  - [16.1 Routines 是什麼](#161-routines-是什麼)
  - [16.2 API 與欄位](#162-api-與欄位)
  - [16.3 設計原則：無人值守時只讀、只報告](#163-設計原則無人值守時只讀只報告)
  - [16.4 八個案例](#164-八個案例)
  - [16.5 排程管理、失敗處理與稽核](#165-排程管理失敗處理與稽核)
- [第 17 章 企業系統整合](#第-17-章-企業系統整合)
  - [17.1 整合方式的分類](#171-整合方式的分類)
  - [17.2 各系統的建議整合方式](#172-各系統的建議整合方式)
  - [17.3 企業系統整合架構](#173-企業系統整合架構)
  - [17.4 自建 Adapter 的設計規範](#174-自建-adapter-的設計規範)
- [第 18 章 系統維護與監控](#第-18-章-系統維護與監控)
  - [18.1 Container、Backend、Frontend 狀態](#181-containerbackendfrontend-狀態)
  - [18.2 Database、Database Connection](#182-databasedatabase-connection)
  - [18.3 Agent、Computer 狀態](#183-agentcomputer-狀態)
  - [18.4 API Health Check 與設定檢查](#184-api-health-check-與設定檢查)
  - [18.5 Log 與 Audit Log 查詢](#185-log-與-audit-log-查詢)
  - [18.6 Disk Usage、CPU／Memory、Container Resource](#186-disk-usagecpumemorycontainer-resource)
  - [18.7 LLM API、MCP Server、Routine、License 狀態](#187-llm-apimcp-serverroutinelicense-狀態)
  - [18.8 備份與還原（✅ 已實測）](#188-備份與還原-已實測)
  - [18.9 每日、每週、每月維護 Checklist](#189-每日每週每月維護-checklist)
- [第 19 章 系統升級與版本管理](#第-19-章-系統升級與版本管理)
  - [19.1 GitHub Release、Version Tag 與 Release Notes](#191-github-releaseversion-tag-與-release-notes)
  - [19.2 Docker Image Upgrade（Compose）](#192-docker-image-upgradecompose)
  - [19.3 Helm Chart Upgrade（Kubernetes）](#193-helm-chart-upgradekubernetes)
  - [19.4 Database Migration](#194-database-migration)
  - [19.5 相容性：API、Frontend、Backend、Intelligence、Agent Framework](#195-相容性apifrontendbackendintelligenceagent-framework)
  - [19.6 Backup 與 Disaster Recovery](#196-backup-與-disaster-recovery)
  - [19.7 Rollback](#197-rollback)
  - [19.8 正式環境升級 SOP：開發 → SIT → UAT → Pre-Production → Production](#198-正式環境升級-sop開發--sit--uat--pre-production--production)
  - [19.9 CopilotKit 代管升級（Managed updates）](#199-copilotkit-代管升級managed-updates)
- [第 20 章 故障排除（Troubleshooting）](#第-20-章-故障排除troubleshooting)
  - [20.1 Docker 無法啟動](#201-docker-無法啟動)
  - [20.2 PostgreSQL 無法連線](#202-postgresql-無法連線)
  - [20.3 Bun 安裝問題](#203-bun-安裝問題)
  - [20.4 Windows WSL2 問題](#204-windows-wsl2-問題)
  - [20.5 Port 衝突](#205-port-衝突)
  - [20.6 Frontend 無法連線 Backend](#206-frontend-無法連線-backend)
  - [20.7 AG-UI Agent 無法連線](#207-ag-ui-agent-無法連線)
  - [20.8 MCP Server 無法加入或啟動](#208-mcp-server-無法加入或啟動)
  - [20.9 LLM API Authentication Error](#209-llm-api-authentication-error)
  - [20.10 Agent Computer 無法建立](#2010-agent-computer-無法建立)
  - [20.11 Browser 無法操作](#2011-browser-無法操作)
  - [20.12 Shell 權限不足](#2012-shell-權限不足)
  - [20.13 Cedar Policy 拒絕操作](#2013-cedar-policy-拒絕操作)
  - [20.14 Human Approval 異常](#2014-human-approval-異常)
  - [20.15 Intelligence 無法連線](#2015-intelligence-無法連線)
  - [20.16 License Error](#2016-license-error)
  - [20.17 Routine 沒有執行](#2017-routine-沒有執行)
  - [20.18 Kubernetes Pod 啟動失敗](#2018-kubernetes-pod-啟動失敗)
  - [20.19 Database Migration 失敗](#2019-database-migration-失敗)
  - [20.20 升級失敗](#2020-升級失敗)
- [第 21 章 企業導入策略與同仁使用指南](#第-21-章-企業導入策略與同仁使用指南)
  - [21.1 導入角色](#211-導入角色)
  - [21.2 同仁使用規範](#212-同仁使用規範)
  - [21.3 AI Agent 使用規範（公司基本原則）](#213-ai-agent-使用規範公司基本原則)
  - [21.4 導入分階段計畫](#214-導入分階段計畫)
- [第 22 章 最佳實務與未來發展](#第-22-章-最佳實務與未來發展)
  - [22.1 企業使用 OpenBot 的 15 項最佳實務](#221-企業使用-openbot-的-15-項最佳實務)
  - [22.2 Agent Evaluation 的最小做法](#222-agent-evaluation-的最小做法)
  - [22.3 未來發展方向（推測，非官方路線圖）](#223-未來發展方向推測非官方路線圖)
- [第 23 章 附錄](#第-23-章-附錄)
  - [附錄 A：OpenBot 常用指令大全](#附錄-aopenbot-常用指令大全)
  - [附錄 B：環境變數設定參考](#附錄-b環境變數設定參考)
  - [附錄 C：Port 對照表](#附錄-cport-對照表)
  - [附錄 D：OpenBot 常用 Prompt 範本](#附錄-dopenbot-常用-prompt-範本)
  - [附錄 E：企業導入檢查表](#附錄-e企業導入檢查表)
  - [附錄 F：官方文件與延伸學習資源](#附錄-f官方文件與延伸學習資源)
  - [附錄 G：實作檔清單與驗證紀錄](#附錄-g實作檔清單與驗證紀錄)
  - [附錄 H：獨立審查紀錄](#附錄-h獨立審查紀錄)

## 第 1 章 OpenBot 平台介紹

### 1.1 OpenBot 是什麼

OpenBot 是 CopilotKit 開源的**可自架 AI Agent 工作平台**。官方 Repository 的一句話介紹是：「The open, self-hostable alternative to closed AI bots… any agent, any model, any tool.」（📖 `github.com/CopilotKit/OpenBot`）

用一句企業內部聽得懂的話來說：

> OpenBot 是讓「每位同仁都有幾個 AI 同事」的平台：每個 AI 同事（Bot）有自己的角色、模型、工具權限與一台專屬電腦（瀏覽器＋Shell＋檔案），而公司可以集中管理誰能用、能做什麼、做了什麼。

它的組成（📖 README、`docs/architecture.md`）：

| 組成 | 授權 | 內容 |
|---|---|---|
| OpenBot application（本 Repository） | MIT | React 前端、16 種 Agent Framework 範例、OpenAPI／AsyncAPI 規格、部署腳本、文件 |
| OpenBot server／agent-computer／supervisor | 映像發佈（`ghcr.io/copilotkit/openbot`） | API、CopilotKit runtime、登入、權限、政策、稽核、憑證保管、排程；原始碼不在公開 Repository |
| CopilotKit Intelligence | 另行授權、原始碼未公開 | 持久化對話（threads）、Memory、Automatic Learning、即時 gateway |
| Helm charts `openbot`、`openbot-bundle` | 以 Release 附件與 OCI 發佈 | Kubernetes 部署；chart 原始碼不在公開 Repository |

### 1.2 發展背景與設計目標

OpenBot 的設計目標可以從它的文件歸納為四點（📖）：

1. **Bring Your Own Stack**：模型、Agent Framework、工具都可以換。Bot 的執行引擎可以是內建的 TypeScript LangGraph，也可以是任何說 AG-UI 協定的 Agent（官方附 16 種範例）。
2. **Agent 要有電腦**：真正的工作不只是聊天，而是開網頁、登入系統、跑指令、讀寫檔案，所以每個 Bot 可以有專屬的 Chromium 與 `/workspace`。
3. **治理在平台，不在 Agent**：權限、核准、規則、稽核由 OpenBot server 的 gateway 統一執行。官方原文：「The computer itself does not decide policy. The server gateway is the action boundary.」
4. **能自架**：筆電（Desktop／原始碼）、單一容器、Kubernetes 都可以，資料留在自己的基礎設施。

### 1.3 OpenBot 解決什麼問題

| 企業痛點 | 沒有平台時 | OpenBot 的做法 |
|---|---|---|
| 每個團隊各自串 LLM、各自寫 Agent | 權限、稽核、金鑰散落各處 | 統一登入（SSO／SCIM）、統一 Vault、統一稽核 |
| Agent 需要操作網頁與系統 | 自己架 Selenium／Playwright 環境，難以隔離 | 每個 Bot 一台 Agent Computer，可用 gVisor 或 K8s sandbox 隔離 |
| 高風險動作（寄信、刪除、付款）沒有人把關 | Agent 直接執行 | Approvals：依動作種類先問人；Boundaries：Cedar 規則直接禁止 |
| 不同框架寫的 Agent 無法共用介面 | 各自做前端 | AG-UI 協定：同一個工作平台接不同框架 |
| 無法說清楚「AI 做了什麼」 | 只有應用程式 log | gateway 在執行前先寫 audit row；可匯出 CSV、可送 SIEM（OTLP） |

### 1.4 OpenBot 與一般 AI Chatbot 的差異

| 面向 | 一般 AI Chatbot | OpenBot |
|---|---|---|
| 互動單位 | 一段對話 | 多個 Bot、頻道、排程、目標（goals） |
| 行動能力 | 回答文字 | 透過 Agent Computer 操作瀏覽器、Shell、檔案；透過 App／MCP 呼叫企業系統 |
| 權限 | 帳號層級 | 組織角色（owner／admin／member）＋Capabilities 開關＋Bot grants＋Boundaries＋Approvals |
| 稽核 | 對話紀錄 | 每個動作的決策（允許／拒絕／等待核准）、發起者（person／routine／handoff…） |
| 模型 | 廠商固定 | OpenAI、Anthropic、Google、OpenAI-compatible（含 Ollama、vLLM 等）可換 |

### 1.5 OpenBot 與 ChatGPT、Claude、GitHub Copilot 的差異

這三者是「產品」，OpenBot 是「平台」。它們不是互斥關係：OpenBot 的 Bot 可以用 Claude 或 GPT 模型，甚至可以用 ChatGPT／Claude 訂閱方案登入（📖 `CLAUDE_CODE_OAUTH_TOKEN`、`CHATGPT_AUTH_FILE`；是否符合各家條款由使用單位確認）。

| 面向 | ChatGPT／Claude（網頁或桌面） | GitHub Copilot | OpenBot |
|---|---|---|---|
| 主要場景 | 個人問答、文件、分析 | IDE 內寫程式、PR | 跨角色的 AI 同事與自動化 |
| 部署 | 廠商雲端 | 廠商雲端＋IDE | 自架（筆電、容器、K8s） |
| 模型選擇 | 該廠商 | 多家，由 GitHub 管理 | 自行設定，含私有模型 |
| 企業治理 | 依廠商企業方案 | 依 GitHub 企業方案 | 自己掌握：Boundaries、Approvals、Vault、稽核資料在自己的 PostgreSQL |
| 擴充 | 廠商提供的連接器 | Extensions、MCP | AG-UI 接任何框架、MCP、Composio、Arcade |

> ✅ **建議定位**：程式碼的「逐行撰寫」仍以 IDE 內的 Coding Agent（GitHub Copilot、Claude Code）為主；OpenBot 適合承接「跨系統、需要瀏覽器操作、需要排程、需要多角色協作與核准」的工作，例如需求整理、舊系統文件化、升級盤點、測試環境巡檢。

### 1.6 OpenBot 與 Dify、n8n、LangGraph、CrewAI 的差異

| 工具 | 本質 | 與 OpenBot 的關係 |
|---|---|---|
| Dify | LLM 應用與工作流程的開發平台（以視覺化流程為主） | 都是平台；OpenBot 的重心是「Bot 有電腦、會操作、受治理」，Dify 的重心是「做出一個 LLM 應用」 |
| n8n | 工作流程自動化（節點串接，含 AI 節點） | 可互補：n8n 處理確定性的系統串接，OpenBot 處理需要判斷與操作畫面的工作 |
| LangGraph | Agent Framework（以圖描述 Agent 流程） | **OpenBot 的執行引擎之一**；內建 Bot 預設就用 TypeScript LangGraph，也可接你自己的 LangGraph Agent |
| CrewAI | 多 Agent 協作 Framework | 同上，透過 `ag-ui-crewai` 接入 OpenBot |

> ⚠️ **常見誤解**：「導入 OpenBot 就不需要 LangGraph／CrewAI」。錯。OpenBot 不負責 Agent 內部的推理流程設計；複雜的領域 Agent（例如第 13 章的逆向分析）仍要用 Framework 寫，再接進 OpenBot 接受治理。

### 1.7 優點、缺點與限制

**優點**：

- 原始碼（app、Agent 範例、API 規格）為 MIT，可 Fork、可修改、可 White-label（需遵守 MIT 授權聲明）。
- 治理設計完整：Cedar Boundaries（fail-closed、dry-run）、Approvals、Capabilities、MCP allowlist、稽核匯出與 OTLP。
- 16 種 Agent Framework 有現成範例與映像。
- API 完整（OpenAPI 3.1，485 個 path），有明確的相容政策：`/api/v2` 只增不改，舊版 app 支援 12 個月。

**缺點與限制**（📖 皆有官方出處）：

| 限制 | 影響 | 對策 |
|---|---|---|
| 必須有 CopilotKit Intelligence | 正式環境需 production license；Intelligence 原始碼未公開 | 導入前完成授權與資料處理評估（第 1.10、15 章） |
| server 原始碼未公開 | 資安審查無法做原始碼層級檢視 | 以映像簽章驗證、網路隔離、稽核與滲透測試補強 |
| 版本更新極快 | 升級測試負擔高 | 固定版本＋SIT／UAT 流程（第 19 章） |
| 自訂 MCP 只接受遠端 HTTPS 位址（不接受 IP、localhost、`.internal` 等） | 企業內網 MCP 需有正式 DNS 名稱與憑證 | 第 9 章 |
| 本機 Intelligence 只是「macOS＋Docker Desktop 預覽」 | Windows／WSL2 開發者要用託管 Intelligence | 第 5.2 節 |
| `knowledge.yaml` 目前不會被讀取、`channels.allowed_groups` 不是存取控制 | 不能用這兩個設定做知識庫或權限 | 第 6、15 章 |
| Approvals 依「動作名稱與按鈕標籤」辨識 | 無標籤按鈕、快捷鍵可能辨識不到 | 以 Boundaries 補強（第 11 章） |

### 1.8 適用與不適用的情境

| 適用 | 不適用（或不建議） |
|---|---|
| 需要多個角色 Bot 分工、留下稽核的研發輔助 | 只需要 IDE 內補完程式碼 |
| 需要操作內部網頁系統（測試環境巡檢、資料蒐集） | 要求完全離線、且無法取得 Intelligence 離線授權 |
| 舊系統文件化、升級盤點這類「大量閱讀＋整理」工作 | 直接對正式環境做變更（任何 AI 平台都不應該） |
| 定期報表、Release 資訊整理等排程工作 | 需要毫秒級、確定性的批次處理（用傳統排程或 n8n） |

### 1.9 OpenBot 在企業 AI SDLC 的定位

```mermaid
flowchart LR
    subgraph REQ["需求與設計"]
        R1["PM／SA Bot<br/>需求整理、SRS"]
        R2["Architect Bot<br/>架構方案"]
    end
    subgraph DEV["開發"]
        D1["IDE Coding Agent<br/>Copilot、Claude Code"]
        D2["Backend／Frontend Bot<br/>草稿、文件"]
    end
    subgraph VER["驗證"]
        V1["Test Bot<br/>測試案例、E2E"]
        V2["Security Bot<br/>弱點檢查"]
        V3["CI Pipeline<br/>建置、掃描、測試"]
    end
    subgraph OPS["部署與維運"]
        O1["DevOps Bot<br/>部署文件"]
        O2["Routines<br/>每日巡檢"]
    end
    REQ --> DEV --> VER --> OPS
    GOV["OpenBot 治理層<br/>SSO、Grants、Boundaries、Approvals、稽核"]
    GOV -.-> REQ
    GOV -.-> DEV
    GOV -.-> VER
    GOV -.-> OPS
```

**說明**：OpenBot 橫跨 SDLC 各階段，但真正「改程式碼、跑建置、部署」的權責仍在 IDE、CI/CD 與人。OpenBot 的價值在於讓這些 AI 工作有統一入口與治理。

### 1.10 企業導入的效益與風險

| 效益 | 衡量方式 |
|---|---|
| 文件產出時間縮短（SRS、逆向文件、升級盤點） | 同類文件撰寫工時前後比較 |
| 例行巡檢自動化 | Routine 數量、人工巡檢工時 |
| AI 使用可稽核 | 稽核紀錄涵蓋率、異常操作發現數 |
| 模型可替換 | 模型切換所需工時 |

| 風險 | 說明 | 本手冊對應 |
|---|---|---|
| 授權與費用 | Intelligence production license；open.bot 定價頁（2026-12-10 查證）：Personal 免費後 $5/user/month、Business 最高 $29/user/month、每月模型花費超過 $5,000 的部分加收 5%；**以官網與合約為準** | 第 1.11 節 |
| 資料外流 | 對話存在 Intelligence；模型 API、網路研究服務、MCP 都可能把資料送出 | 第 11 章 |
| 過度授權（Excessive Agency） | 預設全部允許、Apps 預設開放 | 第 11 章 |
| AI 幻覺 | 逆向工程、升級建議可能臆測 | 第 13、14 章的證據核對 |
| 版本快速變動 | 升級可能有 migration 且不能回退 | 第 19 章 |

### 1.11 授權分析：OpenBot 與 Intelligence 要分開看

**A. OpenBot（MIT）**（📖 README 第 108、720 行）

| 問題 | 答案 |
|---|---|
| 可以修改原始碼嗎？ | 可以（MIT）。修改的是 app、Agent 範例、腳本；server 是映像，不在 Repository |
| 可以 Fork、White-label 嗎？ | MIT 允許，須保留著作權與授權聲明。tenant package 的 `brand.yaml` 可改產品名稱，主題 CSS 有限制（只允許 `:root`、`.dark` 與核准的變數） |
| 可以自行部署、商業使用嗎？ | 原始碼授權允許；但**完整運作需要 Intelligence**，其服務條款另計（open.bot/pricing：「The service terms for the complete offering are separate from that source license.」） |

**B. CopilotKit Intelligence（另行授權）**：

| 使用情境 | 官方說明（README 原文表格） |
|---|---|
| 筆電、個人實驗 | 免費 local license；30 天，可用 `npx copilotkit@latest local renew` 續期；本機版是「macOS＋Docker Desktop 的預覽，不是正式安裝」 |
| Kubernetes 評估 | 免費 trial license（向 CopilotKit 申請） |
| Kubernetes 正式環境 | production license；OpenBot for Business 方案已包含供 OpenBot 使用的 Intelligence |

> ⚠️ **待官方文件確認：Automatic Learning 是否在你的方案內。** CopilotKit 文件（`docs.copilotkit.ai/a2a/concepts/oss-vs-enterprise`）寫「not offered on current CopilotKit Intelligence plans」，但 `copilotkit.ai/pricing` 的 Free 方案卻列有 Automatic Learning；本機 Intelligence 文件又說本機版不含 User Memory 與 Automatic Learning。**以你取得的 license entitlement 為準**，簽約時要求書面列出。

> ⚠️ **不可把評估授權描述成正式環境永久免費。** local license 與 trial license 都只用於非正式用途；copilotkit.ai/pricing 寫明「Free for non-production use with a renewable 30-day license」。

### AI 產出審查：請 AI 介紹 OpenBot 時常見的錯誤

導入初期，同仁常請 ChatGPT／Claude「介紹 OpenBot」。以下是審查重點：

| AI 常見說法 | 正確事實 | 怎麼抓 |
|---|---|---|
| 「OpenBot 完全開源、免費自架」 | app 為 MIT，但必須搭配另行授權的 Intelligence | 搜尋 README 的「licensing」段落 |
| 「OpenBot 是 Agent Framework，可取代 LangGraph」 | 是工作與治理平台；LangGraph 是它的執行引擎之一 | 看 `shared/harnesses.json` 的 harness 清單 |
| 「OpenBot 是機器人（robotics）專案」 | 名稱相同的另一個專案；CopilotKit/OpenBot 與硬體無關 | 確認 Repository 是 `CopilotKit/OpenBot` |
| 「可以直接用 docker compose up 啟動」 | 官方啟動方式是 `bash scripts/start.sh`；compose 需帶 `--env-file backend-images.env --env-file .env` | 讀 README「Run from source」 |

```bash
# 自己查證：Repository 授權與最新版本（需安裝 GitHub CLI）
gh api repos/CopilotKit/OpenBot --jq '.license.spdx_id'
gh release list -R CopilotKit/OpenBot -L 3
# Intelligence 原始碼是否公開（回 404 代表沒有公開 Repository）
gh api repos/CopilotKit/Intelligence --jq '.full_name'
```

### 本章重點

- OpenBot＝AI Agent 的工作與治理平台；Agent Framework 是它的執行引擎，不是競爭者。
- 原始碼 MIT ≠ 整套免費：Intelligence 是必要且另行授權的元件。
- 預設值偏「方便試用」，上線前必須依第 11 章強化。

### 實務檢查清單

- [ ] 已向 CopilotKit 取得書面授權說明（含 Automatic Learning、Memory、離線授權）。
- [ ] 已確認導入情境屬於「適用」欄，並排除直接操作正式環境的用途。
- [ ] 已向法務、資安說明資料會流經 Intelligence、模型 API、網路研究服務。
- [ ] 已決定以哪個 OpenBot 版本為 PoC 基準並固定下來。

## 第 2 章 OpenBot 系統架構

本章依 v1.2.14 的 `docs/architecture.md`、`docker-compose.yml`、`api/openapi.yaml` 與 chart 原始碼整理（📖）。先看全貌，再逐一說明 20 個元件，最後回答六個最常被問的架構問題。

### 2.1 整體系統架構

```mermaid
flowchart TB
    U["使用者瀏覽器<br/>app :3010"] -->|HTTPS| S
    subgraph OB["OpenBot（自架）"]
        S["server :3001<br/>Hono API＋CopilotKit runtime<br/>登入、角色、政策、稽核、Vault、排程"]
        SUP["supervisor :4300<br/>建立／停止 computer"]
        C1["agent-computer :4100<br/>Chromium、/workspace、Shell"]
        E1["agent-langgraph-ts :4215<br/>新 Bot 預設引擎"]
        E2["agent-harness :4202～4217<br/>選定的 Framework"]
        DB[("PostgreSQL 17＋pgvector<br/>產品資料、稽核、憑證、政策")]
        OS[("object-storage<br/>Artifacts（版本化）")]
    end
    subgraph EXT["外部"]
        INT["CopilotKit Intelligence<br/>threads、Memory、Learning、gateway"]
        LLM["LLM Provider<br/>OpenAI、Anthropic、Google、相容端點"]
        MCP["MCP Servers、Composio、Arcade"]
        BYO["自建 AG-UI Agent<br/>LangGraph、CrewAI…"]
    end
    S -->|AG-UI| E1
    S -->|AG-UI| E2
    S -->|AG-UI| BYO
    S --> SUP
    SUP --> C1
    S -->|授權後才轉送| C1
    S --- DB
    S --- OS
    S <-->|API、WebSocket| INT
    U -.->|run 事件串流| INT
    E1 --> LLM
    E2 --> LLM
    S --> MCP
```

**說明**：

- **server 是唯一的交會點**：它同時連到 `data` 網路（PostgreSQL、object-storage）、`control` 網路（supervisor）與 `default` 網路（Bot、computer）。computer 碰不到資料庫，也碰不到持有 Docker socket 的 supervisor（📖 `docs/architecture.md`「Computers」）。
- **run 的事件寫進 Intelligence 的 thread**，app 透過 Intelligence 的 realtime gateway 即時接收；同機部署時 server 可在 `/api/intelligence/client` 代理這個 socket。
- **決策落在 PostgreSQL，對話落在 Intelligence**：稽核、政策、grants、憑證都在 OpenBot 自己的資料庫。

**實際應用情境**：資安審查時，用這張圖說明「哪些資料會離開公司」。Intelligence（若用託管版）、LLM Provider、MCP／網路研究服務是三個出口，第 11 章會逐一管控。

### 2.2 元件逐一說明

| # | 元件 | 在 OpenBot 中的角色 | 來源／版本（v1.2.14） |
|---|---|---|---|
| 1 | Frontend Application（`app/`） | React 19＋Vite 7＋TanStack Router／Query＋Tailwind 4；頻道、Bot 對話、即時畫面、Admin | Repository 原始碼 |
| 2 | Backend API Server（`server`） | Hono API；CopilotKit runtime；auth、roles、tenant package、coworkers、channels、policy、audit、credentials、plugins、connectors | 映像 `ghcr.io/copilotkit/openbot` |
| 3 | CopilotKit Runtime | 把每一輪（turn）送到 Bot 的 AG-UI endpoint，並在 server 端註冊 App／MCP 工具 | `@copilotkit/runtime` 1.88.0 |
| 4 | CopilotKit Intelligence | 持久化 threads、Memory、Automatic Learning、realtime gateway | 另行授權；bundle 內 chart 0.17.0-rc.4；server 拒絕舊於 0.16.0-rc.12 的 Intelligence |
| 5 | PostgreSQL | 產品資料、稽核、憑證、政策、grants、工作佇列；以 row-level security 隔離組織 | Compose：`pgvector/pgvector:pg17`；Helm：Bitnami postgresql 16.7.27（PG 17.6.0） |
| 6 | Agent Computer（`agent-computer`） | Playwright 的完整 Chromium＋Xvfb、`/workspace`、browser profile、截圖、檔案工具、Shell | 與 server 同一映像，以 `/app/bin/openbot-computer` 啟動 |
| 7 | Agent Supervisor（`supervisor`） | 依人或依 Bot 建立／停止／重設／列出 computer 容器；只開放 ensure、stop、reset、list | 映像 `ghcr.io/copilotkit/openbot-supervisor`；持有 Docker socket |
| 8 | Browser／Chromium | 預設 headed（有畫面）；`COMPUTER_BROWSER_BACKEND=managed` 或 `local-chrome` | computer 映像內 |
| 9 | Shell／File System | Bot 在自己的 computer 中有一個持續的 bash；`/workspace` 與 `/profiles` 為 volume | computer 映像內 |
| 10 | AG-UI Protocol | server 與 Bot 引擎之間的事件串流協定 | `@ag-ui/core` 1.0.2（app） |
| 11 | MCP Server | 以遠端 HTTPS 位址加入的工具伺服器；OAuth 或 key | server 端使用 `@modelcontextprotocol/client` v2 |
| 12 | Agent Framework | 16 種 harness：LangGraph（TS／Python）、CrewAI、ADK、Pydantic AI、Claude Agent SDK、Mastra、Agno、Strands… | 各 `agent-*` 目錄與映像 |
| 13 | LLM Provider | Bot 原生：openai、anthropic、google；組織連線另支援 xai、cloudflare、trustedrouter、privatemode、openai-compatible | `shared/model-providers.json` |
| 14 | Authentication | Better Auth 1.7.1；Google、Microsoft、Okta、Apple；執行期可註冊公司 SAML／OIDC；SCIM 2.0；API key（`obk_`）；OAuth 2.1＋PKCE | OpenAPI `securitySchemes` |
| 15 | Authorization | 組織角色 owner／admin／member；Team 角色 maintainer／member；Capabilities 開關；Bot grants | OpenAPI |
| 16 | Cedar Policy（Boundaries） | 組織層級的 forbid／permit 規則；server gateway 評估；fail-closed；可 dry-run | `docs/architecture.md`「Browser action governance」 |
| 17 | Audit Trail（Activity） | gateway 在呼叫 computer **之前**先寫一筆，失敗再寫第二筆；可匯出 CSV（上限 5,000 列）、送 OTLP | `/audit-events` API |
| 18 | Human Approval（Approvals） | 刪除、寄送、分享、發佈、付款、憑證、帳號安全設定先問人 | `docs/approvals.md` |
| 19 | Routines | cron 排程；server 內建 sweep，每 30 秒找到期項目；最快每 15 分鐘 | `docs/routines.md` |
| 20 | External Integrations | Google Drive、Notion、Composio、Arcade、Parallel／Exa／Firecrawl、OpenTag（Slack／Teams）、Twilio、SES | `docs/plugins/`、`.env.example` |
| — | Kubernetes Deployment | `openbot`、`openbot-bundle` chart；computer 模式 shared／external／sandbox | Release 附件與 `oci://ghcr.io/copilotkit/charts` |

### 2.3 Agent 執行流程

```mermaid
sequenceDiagram
    autonumber
    participant P as 使用者（app）
    participant S as OpenBot server
    participant A as Bot 引擎（AG-UI）
    participant L as LLM
    participant G as gateway（政策＋稽核）
    participant C as Agent Computer
    participant I as Intelligence
    P->>S: 在頻道或 Bot 對話中送出訊息
    S->>S: 確認登入者與選定的 Bot
    S->>A: CopilotKit runtime 以 AG-UI 送出 turn（角色、已授權工具）
    A->>L: 呼叫模型
    L-->>A: 回覆含工具呼叫
    A-->>S: TOOL_CALL 事件後結束這個 run
    S->>G: 解析目標、評估政策
    G->>G: 寫入稽核紀錄
    alt 允許
        G->>C: 轉送動作（點擊、輸入、執行指令）
        C-->>S: 結果
    else 拒絕或需核准
        G-->>P: 說明被哪條規則擋下，或出現核准卡片
    end
    S->>A: 下一個 run 帶回工具結果
    A-->>S: TEXT_MESSAGE 事件
    S->>I: run 事件寫入 thread
    I-->>P: 透過 realtime gateway 即時顯示
```

**說明**：OpenBot 文件（`docs/agent-frameworks.md`）明確寫出：工具定義放在 run 的 `tools`，**Agent 呼叫工具後就結束這個 run，由 OpenBot 執行，並在下一個 run 帶回結果**。因此 Agent 本身碰不到 computer，所有動作都必須經過 gateway。

**實際應用情境**：除錯「Bot 說它點了按鈕但畫面沒變」時，先到 Admin → Activity 找該動作的稽核紀錄：沒有紀錄代表模型根本沒呼叫工具；有紀錄而且是拒絕，代表被規則擋下。

### 2.4 Agent Computer 執行架構

```mermaid
flowchart LR
    S["server<br/>（gateway）"] -->|"每台 computer 專屬 token<br/>HMAC-SHA256(COMPUTER_TOKEN, kind:id)"| C
    S --> SUP["supervisor<br/>只在 control 網路"]
    SUP -->|"Docker socket：ensure、stop、reset、list"| C
    subgraph C["Agent Computer（每人或每個 Isolated Bot 一個容器）"]
        CH["Chromium（headed＋Xvfb）"]
        SH["bash（持續的 Shell）"]
        WS[("/workspace")]
        PR[("/profiles<br/>瀏覽器登入狀態")]
        PX["出站過濾 proxy<br/>allow_all／defaults_plus_allowlist／<br/>allowlist_only／deny_all"]
    end
    CH --> PX
    SH --> PX
    PX -->|"依 Bot 的網路政策"| NET["網際網路／內網"]
    HUM["真人"] -.->|"Take control：接手鍵盤"| CH
```

**說明**（📖 `docs/architecture.md`「Computers」）：

- 有 `COMPUTER_SUPERVISOR_URL` 時，**每個人一個 computer 容器**，他用的每個 Bot 在其中有獨立資料夾與 browser profile；標記為 **Isolated** 的 Bot 另外有自己的容器。沒有 supervisor 時，所有 Bot 共用一台（仍分 profile 與資料夾）。
- 每台 computer 自己過濾出站連線；**在收到政策之前什麼都不能出去**；雲端 metadata 位址一律拒絕。但官方也明說：繞過 proxy、直接開 raw socket 的程式不受此限，**那是 Kubernetes NetworkPolicy 的工作**。
- 官方原文：「A Bot can run anything on its own person's computer, root included」。隔離的單位是「容器」，不是容器內的使用者權限。

**實際應用情境**：金融業 PoC 要求「Bot 不能碰到資料庫」。答案是網路分段（computer 不在 `data` 網路）＋K8s NetworkPolicy，而不是在 Shell 裡限制指令。

### 2.5 MCP 工具整合架構

```mermaid
flowchart LR
    B["Bot 引擎"] -->|"TOOL_CALL：serverId/toolName"| S["server runtime"]
    S --> CHK{"企業控制<br/>MCP allowlist、Capabilities"}
    CHK -->|未核准| DENY["拒絕並記錄"]
    CHK --> GR{"Bot grants<br/>是否授權此 action"}
    GR -->|否| DENY
    GR --> BD{"Boundaries<br/>mcp.server、mcp.tool、mcp.effect"}
    BD -->|forbid| DENY
    BD --> AP{"Approvals<br/>動作種類需先問人？"}
    AP -->|等待| CARD["核准卡片"]
    AP -->|允許| V["Vault 取出 token<br/>（每人 OAuth 或管理員設定的 key）"]
    CARD -->|Allow| V
    V --> M["遠端 MCP Server（HTTPS）"]
    M --> AUD[("稽核紀錄")]
```

**說明**：一個 MCP 工具呼叫要依序通過企業控制、grants、Boundaries、Approvals，才會用 Vault 中的 token 呼叫遠端 MCP Server。**未知工具與自訂 server 的工具一律視為 write**（📖 `docs/architecture.md`）。

**實際應用情境**：第 9 章的 `legacy-repo` MCP Server 只提供唯讀工具，但 OpenBot 不會因為工具名稱叫 `read_file` 就當成唯讀；要靠第 11 章的 Cedar 規則（`context.mcp.effect`）與 grants 一起收斂。

### 2.6 AG-UI 通訊架構

```mermaid
sequenceDiagram
    participant R as CopilotKit runtime（server）
    participant A as Agent（AG-UI endpoint）
    R->>A: POST RunAgentInput（threadId、runId、messages、tools、context）
    Note over R,A: OpenBot 另送 system message standing-role 與 granted-tools
    A-->>R: RUN_STARTED
    A-->>R: STEP_STARTED、TEXT_MESSAGE_START
    A-->>R: TEXT_MESSAGE_CONTENT（逐段）
    A-->>R: TOOL_CALL_START、TOOL_CALL_ARGS、TOOL_CALL_END
    A-->>R: STATE_SNAPSHOT、MESSAGES_SNAPSHOT
    A-->>R: RUN_FINISHED 或 RUN_ERROR
```

**說明**：AG-UI 是「Agent ↔ 使用者介面」的事件協定（spec 1.0，31 種事件，詳見第 8 章）。OpenBot 以 SSE 收事件；Agent 可在 `GET <endpoint>/capabilities` 宣告 `openbot.runGuidance`，讓 OpenBot 把 Bot 的角色與工具說明以可信任的方式傳進去。

**實際應用情境**：第 8 章的 LangGraph Agent 以假模型實跑時，實際收到的事件序列為 `RUN_STARTED → STEP_STARTED → TOOL_CALL_START → TOOL_CALL_ARGS → TOOL_CALL_END → TOOL_CALL_RESULT → … → TEXT_MESSAGE_CONTENT → MESSAGES_SNAPSHOT → RUN_FINISHED`（✅）。

### 2.7 Human-in-the-loop 審核流程

```mermaid
flowchart TB
    A["Bot 要執行一個動作"] --> K{"1. 動作種類<br/>刪除、寄送、分享、發佈、<br/>付款、憑證、帳號安全設定？"}
    K -->|否| GO["執行（仍受 Boundaries）"]
    K -->|是| R{"2. 規則<br/>個人、管理員、本對話"}
    R -->|已有允許規則| GO
    R -->|無| AR{"3. Auto-review"}
    AR --> EV{"4. Extra vigilant<br/>（個人開關，預設關）"}
    EV --> CARD["核准卡片：<br/>Allow once／Allow for this conversation／<br/>Always allow here／Deny"]
    CARD -->|Allow| GO
    CARD -->|Deny| STOP["不執行，記錄"]
    PW["網站上的改密碼"] --> HAND["一律交給人<br/>I did it myself／Don't do it"]
    CAP["CAPTCHA、MFA、人機驗證"] --> TAKE["Bot 請求協助<br/>真人 Take control 後交還"]
```

**說明**（📖 `docs/approvals.md`）：決定順序是「動作種類 → 規則 → Auto-review → Extra vigilant」。管理員在 Admin → Approvals 的「Actions that ask first」可選 **Members choose**（預設）／**Ask every time**／**Members do it themselves**。OpenBot **不代解 CAPTCHA**，由 Bot 請求協助、真人在即時畫面完成後交還。

**實際應用情境**：測試環境登入遇到 MFA（第 10 章案例），Bot 發出 `computer.help_requested`，同仁在 Screen 分頁按 Take control 輸入 OTP，再 Release，整段都留下稽核。

### 2.8 Agent Governance 權限控制流程

```mermaid
flowchart TB
    REQ["Bot 的動作請求"] --> SNAP{"企業控制快照已載入？"}
    SNAP -->|否| DENY0["拒絕一切（fail-closed）"]
    SNAP --> CAPS{"Capabilities<br/>Use Bots、cloud browser、<br/>computer、network、MCP allowlist"}
    CAPS -->|關閉| DENY1["拒絕"]
    CAPS --> FB{"Cedar forbid 規則<br/>（先評估）"}
    FB -->|符合| DENY2["拒絕並說明規則"]
    FB -->|無法評估| DENY2
    FB --> PM{"Cedar permit 規則"}
    PM -->|無符合或無法評估| DENY3["不允許"]
    PM -->|符合| MODE{"mode"}
    MODE -->|dry-run| LOG["記錄決策但放行"]
    MODE -->|enforce| OK["放行"]
    LOG --> AUD[("稽核")]
    OK --> AUD
    DENY1 --> AUD
    DENY2 --> AUD
    DENY3 --> AUD
```

**說明**：

- 引擎是 fail-closed：缺少或空的政策什麼都不允許；forbid 無法評估＝拒絕；permit 無法評估＝不允許。
- **但出廠預設是 `deny: []`、`allow: ["true"]`**（全部允許），直到 `AGENT_COMPUTER_POLICY` 或管理員在 Admin → Boundaries 儲存的規則取代它。
- 多台 server 之間以 PostgreSQL `LISTEN/NOTIFY`（`action_policy_changed`）同步規則。

**實際應用情境**：新規則先用 dry-run（UI 的「Trial mode」）對真實流量跑一週，從稽核紀錄確認沒有誤擋，再改 enforce。

### 2.9 企業 AI Agent 多代理人協作架構

```mermaid
flowchart TB
    PM["PM Bot"] -->|message_bot 交辦| SA["SA Bot"]
    SA --> AR["Architect Bot"]
    AR --> DBA["Database Bot"]
    AR --> FE["Frontend Bot"]
    AR --> BE["Backend Bot"]
    FE --> TE["Test Bot"]
    BE --> TE
    TE --> SE["Security Bot"]
    SE --> RV["Reviewer Bot"]
    RV --> DO["DevOps Bot"]
    RV -.->|ask_person| HUMAN["開發人員核准"]
    LA["Legacy Analyzer<br/>（外部 LangGraph，AG-UI）"] --> SA
    MP["Migration Planner<br/>（外部 Agent，AG-UI）"] --> AR
    subgraph PLAT["OpenBot 平台（共用）"]
        CH["頻道 sdlc-web-app、legacy-modernization"]
        GRANTS["Bot grants、Skills"]
        GOV["Boundaries、Approvals、稽核"]
    end
```

**說明**：Bot 之間以 `message_bot` 交辦、以 `ask_person` 問人；交辦深度與次數受 `config.handoff.maxDepth`（預設 1）與 `config.handoff.maxPerRun`（預設 3）限制（📖 chart values）。每次交辦在稽核中記為 `initiator_kind = handoff`。

**實際應用情境**：第 12 章以 tenant package 一次宣告 10 個角色 Bot 與兩個頻道；第 13、14 章再接入兩個外部 AG-UI Agent。

### 2.10 常見架構問題

#### OpenBot Backend 與 Intelligence 的差異

| | OpenBot server | CopilotKit Intelligence |
|---|---|---|
| 擁有的資料 | 使用者、組織、Bot、grants、政策、稽核、憑證、routines | threads（對話）、Memory、Learning、analytics |
| 授權 | 映像免費使用（app MIT） | 另行授權 |
| 保留的 API 名稱 | `/api/v2/...` | `threads`、`memories`、`learning-containers`、`trajectories`、`trust-policies`、`usage`…（`api/intelligence-reserved.yaml`，OpenBot 不得使用） |

#### AG-UI 與 MCP 的差異

| | AG-UI | MCP |
|---|---|---|
| 連接的兩端 | Agent ↔ 使用者介面（OpenBot） | Agent／應用程式 ↔ 工具與資料 |
| 在 OpenBot 的用途 | 把 Bot 引擎接進平台 | 把企業系統、SaaS 工具接給 Bot |
| 方向 | OpenBot 呼叫 Agent | OpenBot（代 Bot）呼叫 MCP Server |

#### Agent Framework 與 OpenBot 的差異

Framework 決定「Agent 怎麼想、怎麼分步驟」；OpenBot 決定「誰能用這個 Agent、它能動哪些東西、做了什麼要記下來」。同一個 LangGraph Agent 可以獨立運作，也可以接進 OpenBot 接受治理。

#### Agent Computer 與一般 Docker Container 的差異

| | 一般容器 | Agent Computer |
|---|---|---|
| 誰下指令 | 你的程式 | Bot，經 gateway 授權與稽核後轉送 |
| 網路 | 容器網路設定 | 另有每個 Bot 的出站政策 proxy |
| 人能介入嗎 | 需要另外接 | 內建 Screen／Terminal 即時檢視與 Take control |
| 認證 | 無 | 每台 computer 有衍生 token，只能開自己那台 |

#### Agent 的工具呼叫如何經過授權及稽核

依 2.8 的順序：企業控制 → Capabilities → grants → Boundaries（forbid → permit）→ Approvals → 執行；gateway 在轉送前先寫稽核，轉送失敗再寫一筆。

#### 多個 Agent 如何共用 OpenBot 工作平台

共用的是：登入、組織、頻道、Vault、Apps、Skills、Boundaries、稽核。各自擁有的是：角色說明、模型、grants、computer 資料夾與 browser profile（Isolated Bot 則是獨立容器）。

### AI 產出審查：AI 畫的架構圖常見錯誤

| AI 常見畫法 | 問題 | 正確 |
|---|---|---|
| Bot 直接連 Chromium／Shell | 跳過 gateway，等於沒有治理 | Bot → server gateway → computer |
| computer 與 PostgreSQL 在同一網路 | Bot 的 Shell 可以連資料庫 | computer 在 `default` 網路，DB 在 `data` 網路 |
| 「對話存在 OpenBot 的 PostgreSQL」 | 對話在 Intelligence | 決策在 PostgreSQL，threads 在 Intelligence |
| Cedar 規則在瀏覽器端評估 | `policy-translate.ts` 只是把英文描述交給 server 轉成 Cedar | 由 server gateway 評估 |

```bash
# 查證：前端只呼叫 translate API，不評估政策（在 OpenBot clone 根目錄執行）
grep -n "translateBoundary" app/src/lib/computers/policy-translate.ts
# 查證：官方元件與埠清單
sed -n '/## Services and ports/,/## Runtime flow/p' docs/architecture.md
```

### 本章重點

- server 是唯一交會點：所有動作經 gateway 授權、稽核後才到 computer。
- 對話在 Intelligence、決策在 PostgreSQL；兩者的授權與保存要分開規劃。
- computer 的隔離單位是容器；raw socket 要靠 K8s NetworkPolicy。

### 實務檢查清單

- [ ] 能說出資料離開公司的三個出口（Intelligence、LLM、MCP／網路研究服務）。
- [ ] 部署設計中 computer 無法連到資料庫與 supervisor。
- [ ] 已規劃 Boundaries 由「全部允許」改為公司規則（第 11 章）。
- [ ] 已決定 computer 模式：每人一台（supervisor）或 K8s sandbox。

## 第 3 章 技術堆疊與元件介紹

> 📌 本章版本號全部取自 v1.2.14 tag 的 `package.json`、`bun.lock`、`requirements*.txt`、`docker-compose.yml`、chart `Chart.yaml`／`values.yaml` 與 Release 附件 `container-images.json`（📖）。server 映像內部套件（例如 Hono、drizzle-orm 的版本）**無法從公開 Repository 確認**，標為「未公開」。

### 3.1 技術堆疊總覽

| 類別 | 技術 | 版本（v1.2.14） | 出處 |
|---|---|---|---|
| 程式語言 | TypeScript（app、腳本）、Python 3.12（多數 Agent）、Rust（Desktop） | TypeScript 5.9.3；Python 映像 `python:3.12-slim` | `bun.lock`、各 `agent-*/Dockerfile` |
| 前端框架 | React＋Vite＋TanStack Router／Query | React 19.2.8、Vite 7.3.6、Router 1.170.32、Query 5.102.2 | `bun.lock` |
| UI | Tailwind CSS、shadcn、Base UI | Tailwind 4.3.3 | `app/package.json` |
| 後端框架 | Hono（API server） | 未公開（server 只以映像發佈） | `docs/architecture.md` |
| API Framework | REST（OpenAPI 3.1.1）＋WebSocket（AsyncAPI 3.1） | `/api/v2`；485 個 path | `api/openapi.yaml`、`api/asyncapi.yaml` |
| API client 產生 | orval | 8.45.0 | 根 `package.json` |
| API 規格檢查 | Redocly CLI | 2.72.1（`REDOCLY_TELEMETRY=off`） | 根 `package.json` |
| Database | PostgreSQL 17＋pgvector | Compose `pgvector/pgvector:pg17`；Helm Bitnami chart 16.7.27（PG 17.6.0） | `docker-compose.yml`、`Chart.yaml` |
| ORM／Migration | drizzle（遷移表 `drizzle.__drizzle_migrations`） | 未公開 | `docs/deployment.md` |
| 物件儲存 | S3 相容（Compose 內為 MinIO build） | 以 digest 釘選 | `docker-compose.yml` |
| Container | Docker（Compose v2.27.2+）、Podman（Desktop 用 6.1+） | — | `docs/desktop-install.md` |
| Browser Automation | Playwright 的完整 `chromium` channel＋Xvfb | computer 映像內含 Node 24.18.1 | `docs/configuration.md`、`docs/deployment.md` |
| Agent Framework | 16 種 harness＋「An agent you already run」 | 見 3.3 | `shared/harnesses.json` |
| LLM Integration | CopilotKit runtime（含 `@ai-sdk/openai`、`anthropic`、`google`） | `@copilotkit/runtime` 1.88.0、`@copilotkit/react-core` 1.88.0 | `bun.lock` |
| AG-UI | `@ag-ui/core` | app 1.0.2；agent-langgraph-ts 1.0.5 | `app/package.json` |
| MCP | server 端用 `@modelcontextprotocol/client` v2 | — | `docs/plugins/mcp-by-url.md` |
| Authentication | Better Auth（含 SSO plugin）、OAuth 2.1＋PKCE、API key、SCIM 2.0 | better-auth 1.7.1 | `bun.lock`、OpenAPI |
| Authorization | 組織角色、Team 角色、Capabilities、Bot grants、Cedar Boundaries | Cedar 評估函式庫未公開 | OpenAPI、`docs/architecture.md` |
| Logging／稽核輸出 | 稽核以 OTLP logs 送 SIEM（`OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`） | — | `docs/configuration.md` |
| Monitoring | `/health`；K8s server 內部狀態埠 9464（`server.internalStatus`，預設關） | — | chart `values.yaml` |
| Deployment | Compose（`scripts/start.sh`）、單一容器、Helm（`openbot`、`openbot-bundle`）、Desktop（Tauri 2） | chart 1.2.14 | Release 附件 |
| Build Tool | Vite（app）、Bun（腳本、測試）、esbuild | esbuild 0.28.2 | 根 `package.json` |
| Package Manager | Bun | `bun@1.4.3`（文件：1.4+，1.3 部分測試會失敗） | 根 `package.json` |
| Lint／Format | Biome | 2.5.10 | 根 `package.json` |
| Testing Framework | `bun test`（含 Testing Library、happy-dom、msw）；smoke test 需啟動中的服務 | — | `package.json` scripts |
| 映像簽章 | cosign（OpenBot 自有金鑰 `docs/cosign.pub`） | v1.0.2 以前的映像未簽章 | `docs/deployment.md` |

### 3.2 主要元件說明

以下每個元件依「用途 → 在 OpenBot 中的角色 → 與其他元件的關係 → 安裝設定 → 維護注意」說明。

#### 前端 app

1. **用途**：使用者與管理者的唯一操作介面。
2. **角色**：頻道、Bot 對話、Computer 面板（Screen／Terminal）、Admin（Routines、Skills、Apps、Computers、Approvals、Boundaries、What would happen、Activity、Vault、People、Teams、Permissions、Identity providers、AI providers、Managed updates、Usage）。
3. **關係**：只呼叫 OpenBot 的 `/api/v2` 與 `/api/copilotkit`；run 事件從 Intelligence gateway 接收。
4. **安裝設定**：原始碼模式由 `scripts/start.sh` 在主機上以 Vite 啟動（:3010）；容器與 K8s 模式由 server 映像直接提供（:3001 同埠）。
5. **維護**：嚴格 CSP 需要為內嵌的主題 script 加 sha256 hash（📖 `docs/deployment.md`）。

#### server

1. **用途**：所有商業邏輯與治理。
2. **角色**：API、CopilotKit runtime、登入、角色、tenant package、Bot、頻道、政策、稽核、憑證、plugins、connectors；**啟動時自行執行 migration**，並自行執行排程工作（routines、清理附件、暫停閒置 computer）。
3. **關係**：唯一同時連到資料、控制、Bot 三個網路的元件。
4. **安裝設定**：以 `backend-images.env` 的 `OPENBOT_BACKEND_TAG` 決定映像版本；設定錯誤時拒絕啟動，原因寫在 log 與 `.openbot/refusal`，exit code 78。
5. **維護**：每次啟動都會套用 migration，而且**只能往前**；升級前務必備份（第 18、19 章）。

#### Agent Computer 與 supervisor

1. **用途**：Bot 的電腦。
2. **角色**：Chromium、`/workspace`、Shell、截圖、檔案工具；supervisor 依需要建立容器。
3. **關係**：computer 只接受 server 轉送的動作（以 `COMPUTER_TOKEN` 或衍生 token 驗證，只有 `/health` 不需 token）；supervisor 只在 `control` 網路。
4. **安裝設定**：Compose 預設把 computer 綁在 `127.0.0.1:4100`、supervisor 綁在 `127.0.0.1:4500`；`COMPUTER_RUNTIME=runsc` 改用 gVisor；K8s 用 `computers.mode`。
5. **維護**：每個並行瀏覽器約需 1 GB；`COMPUTER_MEMORY_HIGH_PERCENT`（預設 85）、`COMPUTER_TAB_IDLE_MS`（預設 600000）控制回收。

#### CopilotKit Intelligence

1. **用途**：持久化對話、Memory、Learning、realtime gateway。
2. **角色**：OpenBot 啟動的必要依賴。
3. **關係**：server 以 `INTELLIGENCE_API_URL`、`CPK_INTELLIGENCE_API_KEY` 呼叫；app 以 gateway WebSocket 接收 run 事件。
4. **安裝設定**：託管（`https://api.intelligence.copilotkit.ai`、`wss://realtime.intelligence.copilotkit.ai`）、本機預覽（macOS＋Docker Desktop）、或以 chart 自架（官方需求：Kubernetes ≥ 1.28、Helm ≥ 3.12、PostgreSQL ≥ 14、Redis ≥ 7）。
5. **維護**：自架 Intelligence 沒有有效 license 時會拒絕 Memory，OpenBot 開機 log 出現 `intelligence-entitlement-not-ready`；license 確認過期且超過 7 天寬限期後，thread-culler 才會清理（出處：bundle 內 Intelligence chart `charts/intelligence/values.yaml:1523`）。

#### PostgreSQL 與 object-storage

1. **用途**：OpenBot 的主要資料庫與 artifact 儲存。
2. **角色**：產品資料、稽核、憑證（加密）、政策、grants、工作佇列（`work_items`，`for update skip locked`）。
3. **關係**：只有 server 可連。
4. **安裝設定**：遷移用的角色必須能建立 `vector` extension；外部資料庫連線字串建議加 `?sslmode=require`。
5. **維護**：稽核表會持續成長，用 `AUDIT_RETENTION_DAYS` 設保存天數（未設＝永久保存）。

### 3.3 Agent Framework 與 harness 清單

| 目錄 | harness id | 語言 | 框架版本（requirements／lock） | 埠 |
|---|---|---|---|---|
| `agent-langgraph-ts` | `langgraph-ts` | TypeScript | `@langchain/langgraph` 1.7.5 | 4215 |
| `agent-langgraph-agui` | `langgraph`（UI 顯示 LangChain） | Python | langgraph 1.2.22、ag-ui-langgraph 0.0.45 | 4206（主機 4201） |
| `agent-crewai` | `crewai` | Python | crewai 1.15.49、ag-ui-crewai 1.1.0 | 4202 |
| `agent-agno` | `agno` | Python | agno 3.3.0 | 4203 |
| `agent-llamaindex` | `llamaindex` | Python | llama-index-core 0.14.26 | 4204 |
| `agent-pydantic-ai` | `pydantic-ai` | Python | pydantic-ai-slim 2.78.0 | 4205 |
| `agent-strands` | `strands` | Python | strands-agents 1.69.0 | 4207 |
| `agent-adk` | `google-adk` | Python | google-adk 2.16.0、ag-ui-adk 0.15.1 | 4208 |
| `agent-langroid` | `langroid` | Python | langroid 0.70.7 | 4209 |
| `agent-ag2` | `ag2` | Python | ag2 1.4.0 | 4210 |
| `agent-microsoft` | `microsoft-agent-framework` | Python | agent-framework-core 1.26.0 | 4211 |
| `agent-claude-sdk` | `claude-agent-sdk` | Python | claude-agent-sdk 0.2.182、ag-ui-claude-sdk 0.1.5 | 4212 |
| `agent-mastra` | `mastra` | TypeScript（Bun） | @mastra/core 1.82.0 | 4213 |
| `agent-antigravity` | `antigravity` | Python | ag-ui-antigravity 0.2.1 | 4214 |
| `agent-openai-agents` | `openai-agents-sdk` | Python | openai-agents 0.26.0 | 4216 |
| `agent-strands-harness` | `strands-harness` | Python | strands-harness 0.7.0 | 4217 |
| （無目錄） | byo-url：「An agent you already run」 | 任意 | — | — |

> 📌 **版本落差要注意**：OpenBot 內建的 LangGraph 範例鎖在 `ag-ui-langgraph` 0.0.45，但 `docs/agent-frameworks.md` 說 run guidance 需要 0.1.0 以上。本手冊第 8 章的範例使用 0.1.0（✅ 已實測可宣告 `openbot.runGuidance`）。

### 3.4 其他子專案

| 目錄 | 是什麼 | 備註 |
|---|---|---|
| `desktop/` | Tauri 2 桌面版，安裝 personal edition，本機跑 OpenBot＋本地 Intelligence（k3d） | Windows 版用 Podman machine，約佔 40 GB |
| `mobile/` | Expo 58／React Native 0.88，連 OpenBot Cloud | early access |
| `extension/` | OpenBot Recorder 瀏覽器擴充 | **2026-12-08 起 Deprecated**，相關 API 2027-12-09 sunset |
| `management-agent/` | K8s 管理代理（heartbeat、Flux 升級） | 預設啟用，見第 11、19 章 |
| `examples/` | tenant package（`fintech`、`personal`）、LangGraph／Mastra Bot 範例、business-intelligence 評估範例 | 第 6、12 章 |

### AI 產出審查：讓 AI 寫技術堆疊表時

| 檢查項 | 壞例 | 怎麼抓 |
|---|---|---|
| 版本是否來自 lockfile | 「React 18、Node 18」 | `grep -n '"react@' bun.lock` |
| 是否把 server 內部當成已知 | 「後端用 Express＋Prisma」 | server 不在 Repository；官方只寫 Hono、drizzle |
| 套件管理器 | 「npm install」 | `package.json` 的 `packageManager` 是 `bun@1.4.3` |

```bash
# 在 OpenBot clone 根目錄查版本（只讀）
grep -n '"packageManager"' package.json
grep -oE '"(react|vite|@copilotkit/runtime|better-auth)@[0-9.]+"' bun.lock | sort -u
cat backend-images.env | grep OPENBOT_BACKEND_TAG
```

### 本章重點

- 前端與 Agent 範例看得到原始碼；server、computer、supervisor 只看得到映像與規格。
- 版本一律以 lockfile 與 Release 附件為準，不憑記憶或 AI 回答。
- 16 種 harness 都以 AG-UI 對接，換框架不需要換平台。

### 實務檢查清單

- [ ] 已把本章版本表存入專案的技術基準文件，並標註查證日期。
- [ ] 已確認公司核准的套件來源可取得 Bun 1.4.x、Python 3.12 映像與 ghcr.io 映像。
- [ ] 已記下 `ag-ui-langgraph` 0.0.45 vs 0.1.0 的落差。
- [ ] 已評估 Desktop／Recorder（Deprecated）是否納入導入範圍。

## 第 4 章 OpenBot 安裝前準備

### 4.1 個人開發環境

| 項目 | 官方要求（📖） | 本手冊建議（非官方） |
|---|---|---|
| 作業系統 | macOS、Linux；Windows 只能走 **WSL2＋Ubuntu**（官方驗證環境：Windows Server 2022＋Ubuntu 26.04） | Windows 11＋WSL2 Ubuntu 24.04 以上 |
| 容器 | Docker Engine＋Compose plugin（Desktop 下限：Engine 20.10、Compose 2.27.2；Podman 6.1） | WSL2 內安裝 Docker Engine，或 Docker Desktop 並開啟 WSL Integration |
| Bun | 1.4 以上（`packageManager: bun@1.4.3`；1.3 部分測試會失敗） | 1.4.3（與 Repository 一致） |
| Node.js／npx | 需要 `npx` 執行 `copilotkit` CLI（主機 Node 版本官方未寫） | Node.js 22 LTS 以上 |
| 其他工具 | `git`、`curl`、`openssl`、`lsof`；自架 Intelligence 時 `bun scripts/setup-learning.ts` 需要 Chrome 或 Edge | 另備 `jq` |
| PostgreSQL | 由 Compose 啟動（`pgvector/pgvector:pg17`），**不需另外安裝** | — |
| IDE | 官方未要求 | VS Code（Remote - WSL）、IntelliJ IDEA（開 WSL 專案） |

> ⚠️ **本機 Intelligence 只支援 macOS＋Docker Desktop（預覽）**，且官方文件寫明需至少 4 CPU／12 GiB RAM／40 GiB 磁碟；Windows／WSL2 的同仁請用**託管 Intelligence**（README：WSL 流程是「verified with a managed project」）。若公司政策不允許對話資料送往託管服務，Windows 同仁只能使用公司自架的 Intelligence。

### 4.2 企業測試環境（單機 Linux＋Docker）

| 項目 | 需求 |
|---|---|
| Linux Server | Ubuntu／RHEL 系列，可執行 Docker Engine 與 Compose plugin |
| Docker | 基本 Compose 檔可用 Engine 20.10+；`docker-compose.healthchecks.yml` 疊加檔需 Engine 25+（API 1.44） |
| PostgreSQL | Compose 內建，或外部 PostgreSQL 17（遷移角色要能建立 `vector` extension） |
| Persistent Volume | `postgres-data`、`artifacts-data`、`agent-workspace`、`agent-profiles` 四個 named volume；另有 `./.openbot` bind mount |
| LLM API Key | 至少一把模型金鑰（`OPENAI_API_KEY` 或 `ANTHROPIC_API_KEY`＋`BOT_PROVIDER=anthropic`），或公司 OpenAI-compatible 端點 |
| HTTPS／DNS | 對外服務一律 HTTPS；Apple 登入、Web Bot Auth 需真實網域 |
| Reverse Proxy | Compose 的所有埠只綁在 loopback（127.0.0.1／[::1]），對外由 Nginx／HAProxy 提供 TLS |
| Firewall | 只開放 443；其餘埠不對外 |
| Secrets Management | `.env` 不進 Git；正式環境由 Vault／雲端密鑰服務注入 |

### 4.3 Kubernetes 企業環境

| 項目 | 需求（📖 chart README／values） |
|---|---|
| Kubernetes | chart 未宣告 `kubeVersion`；`VolumeAttributesClass` 需 1.34+；自架 Intelligence 官方要求 ≥ 1.28 |
| Helm | Helm 3 與 Helm 4 都有提及（README 檢查過 Helm 4.2.0） |
| Ingress | `ingress.enabled`（預設 false）或 Gateway API `httpRoute.enabled` |
| PostgreSQL | 外部受管 PostgreSQL（建議）；URL 放 Secret，key 為 `database-url`，加 `?sslmode=require` |
| Persistent Storage | 需要 default StorageClass（官方說這是第一次安裝 Pod 卡 `Pending` 最常見的原因）；computer 預設 profiles／workspace 各 10Gi |
| Container Registry | 需能拉 `ghcr.io/copilotkit/*`；離線環境要鏡像到公司 Registry 並以 digest 釘選 |
| Secret Management | `secrets.existingSecret` 或 `externalSecrets`（External Secrets Operator） |
| Network Policy | `networkPolicy.enabled`（預設 false，正式環境必開）；sandbox 模式另有 `computers.sandbox.networkPolicy` |
| Sandbox computers | `computers.mode: sandbox` 需先安裝 `kubernetes-sigs/agent-sandbox` v0.5.6 的 controller |
| Monitoring | `server.internalStatus`（埠 9464，預設關）；OTLP 稽核輸出 |

### 4.4 硬體規格

**官方最低需求**（📖 `docs/deployment.md`、chart README）：

| 部署方式 | CPU | 記憶體 | 磁碟 | 備註 |
|---|---|---|---|---|
| 單一容器（含內建 PostgreSQL） | 最低 1 vCPU，建議 2 | 最低 2 GB，建議 4 GB | 最低 4 GB，建議 8 GB | 映像約 1.4 GB；每個並行瀏覽器約再加 1 GB |
| K8s `openbot-bundle` 評估 | requests 約 3.15 vCPU（安裝 Job 另約 0.4） | — | — | EKS 需三台 t3.large |
| K8s `openbot`（不含 Intelligence） | requests 約 1.1 vCPU | server 每 Pod 512Mi，上限 2Gi | — | 預設 2 副本 |
| 每台 computer（K8s） | requests 500m | requests 2Gi，上限 8Gi | profiles＋workspace 各 10Gi | |
| Intelligence embeddings（bundle） | 500m | requests 5Gi，上限 6Gi | — | **只有 amd64** |
| 從原始碼在筆電執行 | 官方未寫 | 官方未寫 | 官方未寫 | |

**本手冊建議值（非官方，依 PoC 經驗值估算，導入時以監控數據修正）**：

| 環境 | CPU | 記憶體 | 磁碟 | 說明 |
|---|---|---|---|---|
| 個人開發（WSL2） | 8 vCPU | 16 GB（WSL 分配 12 GB 以上） | 60 GB 可用 | Docker 映像、16 種 agent 映像可選擇性拉取 |
| 團隊 PoC（≤ 20 人，單機 Docker） | 8 vCPU | 32 GB | 200 GB SSD | 同時開 10 個瀏覽器約需 10 GB |
| K8s 正式（≤ 200 人） | 節點總計 24 vCPU 起 | 96 GB 起 | 依 computer 數量 × 20Gi | 以 `computers.limits.perPerson` 控制上限 |

### 4.5 網路需求與 Port 清單

**服務埠**（📖 `docs/configuration.md`、`docker-compose.yml`）：

| 服務 | 預設埠 | 設定變數 | 是否對外 |
|---|---|---|---|
| app（原始碼模式，Vite） | 3010 | `APP_PORT` | 經 Reverse Proxy |
| server（API＋runtime；容器模式也提供 app） | 3001 | `SERVER_PORT`／`PORT`（兩者要一致） | 經 Reverse Proxy |
| agent-computer | 4100 | `COMPUTER_PORT` | 否 |
| agent-langgraph-agui | 主機 4201／容器 4206 | `LANGGRAPH_PORT` | 否 |
| agent-langgraph-ts | 4215 | `LANGGRAPH_TS_PORT` | 否 |
| agent-harness | 4202（各框架 4202～4217） | `PICKED_HARNESS_PORT` | 否 |
| supervisor | 主機 4500／容器 4300 | `SUPERVISOR_PORT` | **絕對不可**（持有 Docker socket） |
| PostgreSQL | 5432 | `POSTGRES_PORT` | 否 |
| object-storage | 主機無（容器 9000） | — | 否 |
| K8s server 內部狀態 | 9464 | `server.internalStatus.port` | 只給監控系統 |

**出站連線**（防火牆白名單規劃）：

| 目的地 | 用途 | 必要性 |
|---|---|---|
| `ghcr.io` | 拉 OpenBot、supervisor、agent 映像 | 必要（或改用公司 Registry 鏡像） |
| `bun.sh`、npm registry | 安裝 Bun、`npx copilotkit` | 原始碼模式必要 |
| Intelligence 端點 | 託管：`api.intelligence.copilotkit.ai`、`realtime.intelligence.copilotkit.ai` | 使用託管 Intelligence 時必要 |
| LLM 端點 | 公司核准的模型服務 | 必要 |
| Composio | `start.sh` 首次啟動會自動建立 Composio 專案 | 不需要時應停用（第 9 章） |
| Parallel、Exa、Firecrawl | 網路研究工具，首次啟動即開 | 依政策決定，預設應關閉 |
| `fleet.bot.copilotkit.ai`、`enroll.bot.copilotkit.ai` | K8s 管理代理 | **應封鎖**，並設 `management.enabled: false` |

### 4.6 防火牆規則範例

```bash
# Ubuntu（ufw）範例：只開放 HTTPS 與內部 SSH，其餘一律拒絕
sudo ufw default deny incoming
sudo ufw default allow outgoing        # 出站白名單建議在企業防火牆或 egress proxy 控制
sudo ufw allow from 10.0.0.0/8 to any port 22 proto tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

> ⚠️ Docker 會自行寫 iptables 規則，**ufw 擋不住已發佈的容器埠**。OpenBot 的 Compose 檔已把所有埠綁在 loopback，不要為了方便改成 `0.0.0.0`。

### 4.7 環境檢查指令

以下腳本只讀取狀態，不安裝也不修改任何東西（✅ 已在 Git Bash 與 Fedora VM 試跑：缺工具時正確回報 FAIL；「埠已被占用」的偵測路徑因環境沒有 `lsof` 未能實測，🧪）。

📄 `ops/preflight.sh`

```bash
#!/usr/bin/env bash
# OpenBot 安裝前檢查（Ubuntu／WSL2）：只讀取狀態，不安裝、不修改任何東西
# 用法：bash preflight.sh
# 依據：OpenBot v1.2.14 README、docs/development.md（Bun 1.4+、Docker、lsof、openssl、curl）
set -u

pass=0; fail=0; warn=0
ok()   { printf 'OK    %s\n' "$1"; pass=$((pass + 1)); }
bad()  { printf 'FAIL  %s\n' "$1"; fail=$((fail + 1)); }
note() { printf 'WARN  %s\n' "$1"; warn=$((warn + 1)); }

# 版本比較：ver_ge 實際值 最低值
ver_ge() { [ "$(printf '%s\n%s\n' "$2" "$1" | sort -V | head -n1)" = "$2" ]; }

for cmd in git curl openssl lsof docker; do
  if command -v "$cmd" >/dev/null 2>&1; then ok "$cmd found"; else bad "$cmd not found"; fi
done

if command -v bun >/dev/null 2>&1; then
  v=$(bun --version)
  if ver_ge "$v" "1.4.0"; then ok "bun $v (>= 1.4)"; else bad "bun $v is older than 1.4 (tests fail on 1.3)"; fi
else
  bad "bun not found (curl -fsSL https://bun.sh/install | bash)"
fi

if command -v docker >/dev/null 2>&1; then
  if docker info >/dev/null 2>&1; then ok "docker daemon reachable"; else bad "docker daemon not reachable (is it running? is your user in the docker group?)"; fi
  cv=$(docker compose version --short 2>/dev/null | sed 's/^v//')
  if [ -n "$cv" ] && ver_ge "$cv" "2.27.2"; then ok "docker compose $cv"; else bad "docker compose plugin missing or older than 2.27.2"; fi
fi

# 預設埠：app 3010、server 3001、computer 4100、supervisor 4500、PostgreSQL 5432、agents 4201/4215
# 沒有 lsof 時不能判定「埠是空的」，必須回報無法檢查，不可默默當成通過
if command -v lsof >/dev/null 2>&1; then
  for port in 3001 3010 4100 4500 5432 4201 4215; do
    if lsof -iTCP:"$port" -sTCP:LISTEN >/dev/null 2>&1; then bad "port $port is already in use"; else ok "port $port free"; fi
  done
else
  bad "cannot check ports without lsof (sudo apt-get install -y lsof)"
fi

# 資源：官方單一容器最低 2 GB RAM／4 GB 磁碟；本機開發另加映像與 Bot computer，企業建議值如下
mem_kb=$(awk '/MemTotal/ {print $2}' /proc/meminfo 2>/dev/null || echo 0)
# MemTotal 會比標示容量少一些（16 GB 機器約 15.x GiB），門檻用 15 GiB
if [ "$mem_kb" -ge $((15 * 1024 * 1024)) ]; then ok "memory $((mem_kb / 1024 / 1024)) GB";
elif [ "$mem_kb" -ge $((8 * 1024 * 1024)) ]; then note "memory $((mem_kb / 1024 / 1024)) GB (16 GB recommended for a team PoC)";
else bad "memory below 8 GB"; fi
free_gb=$(df -Pk "$HOME" | awk 'NR==2 {print int($4 / 1024 / 1024)}')
if [ "${free_gb:-0}" -ge 40 ]; then ok "disk free ${free_gb} GB"; else note "disk free ${free_gb:-0} GB (40 GB recommended)"; fi

# WSL2：專案要放在 Linux 檔案系統（~/），不要放在 /mnt/c
if grep -qi microsoft /proc/version 2>/dev/null; then
  case "$PWD" in
    /mnt/*) bad "running under /mnt: clone OpenBot into your Ubuntu home (~/OpenBot) instead" ;;
    *) ok "WSL2 and working directory on the Linux file system" ;;
  esac
fi

printf '\n%d ok, %d warn, %d fail\n' "$pass" "$warn" "$fail"
[ "$fail" -eq 0 ]
```

```bash
bash ops/preflight.sh
# 範例輸出（節錄）：
# OK    bun 1.4.3 (>= 1.4)
# OK    docker compose 2.39.1
# FAIL  port 5432 is already in use
# 14 ok, 1 warn, 1 fail
```

> 🧪 上面的「範例輸出」是示意格式；實際內容依環境而定。

### 4.8 安裝前檢查 Checklist

| # | 項目 | 負責 | 完成 |
|---|---|---|---|
| 1 | Intelligence 授權方式已決定（託管／自架／本機預覽）並取得書面條款 | PM、法務 | [ ] |
| 2 | 模型服務已核准（供應商、資料保存條款、區域） | 資安 | [ ] |
| 3 | 對外連線白名單已申請（4.5 表） | 網管 | [ ] |
| 4 | DNS 名稱與 TLS 憑證已備妥 | 網管 | [ ] |
| 5 | 身分提供者（Entra ID／Okta）已建立 OAuth 應用程式，Redirect URI 為 `<BETTER_AUTH_URL>/api/auth/callback/<provider>` | IAM | [ ] |
| 6 | 密鑰管理方式已決定（`KEY_ENCRYPTION_KEY`、`BETTER_AUTH_SECRET`、模型金鑰） | 資安 | [ ] |
| 7 | 備份與還原方式已演練（第 18 章） | DBA | [ ] |
| 8 | `bash ops/preflight.sh` 無 FAIL | 安裝人員 | [ ] |

### AI 產出審查：AI 給的安裝需求

| AI 常見說法 | 問題 | 正確 |
|---|---|---|
| 「Windows 可以直接在 PowerShell 跑」 | 官方只支援 WSL2 | 第 5.2 節 |
| 「需要另外安裝 PostgreSQL」 | Compose 已內建 | 外部 DB 只在正式環境建議 |
| 「最低 8 GB RAM」 | 混淆了官方最低與經驗值 | 官方單一容器最低 2 GB；建議值要標非官方 |
| 「開放 3001、3010、4100 給同仁連」 | computer、supervisor 不能對外 | 只經 Reverse Proxy 開 443 |

### 本章重點

- Windows 只能走 WSL2，且要搭配託管或公司自架的 Intelligence。
- 官方最低需求與企業建議值分開寫、分開談。
- supervisor 持有 Docker socket，任何情況都不可對外。

### 實務檢查清單

- [ ] 4.8 的 8 個項目都已完成。
- [ ] 出站白名單中已排除不需要的服務（Composio、網路研究、管理代理）。
- [ ] 防火牆規則已確認不會被 Docker 的 iptables 規則繞過。

## 第 5 章 OpenBot 安裝實作

> 📌 本章指令全部取自 v1.2.14 的 README、`docs/development.md`、`docs/deployment.md` 與 chart README（📖）。依本版實測範圍，本章**未實際啟動 OpenBot**（🧪），「預期結果」依官方文件描述撰寫。

四種安裝方式的選擇：

| 方式 | 適用 | 說明 |
|---|---|---|
| 5.1 原始碼（Compose） | 開發者、PoC、客製化 tenant package | `bash scripts/start.sh`；app 從 checkout 執行 |
| 5.2 Windows＋WSL2 | Windows 同仁 | 5.1 的 WSL2 版本 |
| 5.3 Docker（單一容器或 Compose） | 測試環境、小型團隊 | 不需 clone，一個映像含 app＋API＋browser |
| 5.4 Kubernetes（Helm） | 企業 SIT／UAT／正式 | `openbot-bundle` 或 `openbot` chart |

### 5.1 GitHub Source Code 安裝

#### 步驟 1：Clone Repository（固定版本）

```bash
git clone https://github.com/CopilotKit/OpenBot.git
cd OpenBot
# 企業環境請固定在已驗證的 release tag，不要直接跑 main
git checkout v1.2.14
grep OPENBOT_BACKEND_TAG backend-images.env
```

預期結果：最後一行顯示 `OPENBOT_BACKEND_TAG=v1.2.14`。`start.sh` 會依這個 tag 拉 server、computer、supervisor 映像；在 `main` 分支上這個值是 `main`。

#### 步驟 2：檢查目錄結構

| 目錄／檔案 | 用途 |
|---|---|
| `app/` | 前端（React／Vite） |
| `agent-*/` | 16 種 Agent Framework 範例（各有 Dockerfile） |
| `api/` | OpenAPI、AsyncAPI 規格與相容性測試 |
| `examples/fintech/` | 預設 tenant package（`TENANT_PACKAGE_DIR` 的預設值） |
| `scripts/start.sh`、`scripts/stop.sh` | 啟動與停止整套服務 |
| `scripts/update.ts` | 本機與 K8s 升級工具（第 19 章） |
| `docker-compose.yml` | 服務定義（`x-openbot-scheduled-work: server`） |
| `backend-images.env` | server／computer／supervisor 映像版本 |
| `.env.example` | 環境變數範本（約 146 個設定行，含註解掉的範例與大量說明） |
| `prompt.txt` | 官方提供給「用 AI 助理協助安裝」時貼上的說明 |

#### 步驟 3：安裝必要套件與建立 `.env`

```bash
cp .env.example .env
bun install
```

#### 步驟 4：連接 CopilotKit Intelligence（二選一）

**A. 本機 Intelligence（僅 macOS＋Docker Desktop 預覽）**：

```bash
npx --yes copilotkit@latest login
npx --yes copilotkit@latest local setup
npx --yes copilotkit@latest local connect --approve-connection
```

`local connect` 會把 `INTELLIGENCE_API_URL`、`INTELLIGENCE_GATEWAY_WS_URL`、`CPK_INTELLIGENCE_API_KEY` 寫進 `.env`。

**B. 託管 Intelligence（Windows／WSL2、Linux 使用）**：先在 `.env` 設定兩個位址：

```bash
INTELLIGENCE_API_URL=https://api.intelligence.copilotkit.ai
INTELLIGENCE_GATEWAY_WS_URL=wss://realtime.intelligence.copilotkit.ai
```

再執行：

```bash
npx --yes copilotkit@latest login
npx --yes copilotkit@latest project select
bun scripts/setup-learning.ts
```

- 沒有瀏覽器的機器（SSH）：`npx --yes copilotkit@latest login --device`。
- 非互動：`npx --yes copilotkit@latest project select --project <slug 或 id> --json`。
- `setup-learning.ts` 會寫入 runtime key 與 `openbot` Learning container。

> ⚠️ **資料去向**：選 B 時，對話（threads）存在 CopilotKit 的託管服務。PoC 前要先確認公司資料分類允許。

#### 步驟 5：設定 LLM Provider

```bash
# OpenAI（範例預設）
OPENAI_API_KEY=REPLACE_ME
# 或 Anthropic：兩個都要設
ANTHROPIC_API_KEY=REPLACE_ME
BOT_PROVIDER=anthropic
```

公司若使用 OpenAI-compatible 閘道，另設 `OPENAI_BASE_URL`（第 7 章）。

#### 步驟 6：建立 Encryption Key

`.env.example` 的 `KEY_ENCRYPTION_KEY` 是**公開的全 A 範例值**，正式環境會被拒絕。即使在本機，也建議自己產生：

```bash
openssl rand -base64 32
# 把輸出貼到 .env 的 KEY_ENCRYPTION_KEY=（這把金鑰加密 Vault 中所有憑證，遺失就無法解密）
```

#### 步驟 7：PostgreSQL 與 Docker Services

不需要另外安裝 PostgreSQL：`start.sh` 會以 Compose 啟動 `pgvector/pgvector:pg17`、object-storage、agent-computer、agent-langgraph-ts、agent-langgraph-agui（personal edition 除外）與 supervisor。`SUPERVISOR_TOKEN`、`COMPUTER_TOKEN`、`MANAGED_AGENT_TOKEN`、`AGENT_TOOL_TOKEN` 由 `start.sh` 以 `openssl rand` 自動產生。

> ⚠️ `start.sh` 也會以 CopilotKit CLI 的登入身分**自動建立一個 Composio 專案**，並把 `COMPOSIO_API_KEY` 寫入 `.env`（best-effort，失敗時 OpenBot 仍會啟動，只是 Apps 不可用）。v1.2.14 沒有提供關閉這一步的選項。**從 `.env` 刪除 `COMPOSIO_API_KEY` 沒有用**：`start.sh` 每次啟動都會再執行 `setup-composio.ts`，只有在 key 已存在、或 `OPENBOT_BROKER_PROVIDER=arcade`（或已設 `ARCADE_API_KEY`）時才會跳過（`scripts/setup-composio.ts`）。公司政策不允許使用 Composio 時，可行的控制是：在網路層封鎖 Composio、不在部署主機上登入 CopilotKit CLI、啟用 MCP allowlist 並關閉 Composio app（第 9 章）（🧪 未實測）。K8s 不設 `secrets.composioApiKey` 即不會使用。

#### 步驟 8：啟動

```bash
bash scripts/start.sh
```

`start.sh` 的動作（📖）：

1. 依 `backend-images.env` 拉映像（每次啟動都會拉；離線或 `IMAGE_PULL_POLICY=never` 時用本機已有的映像）。
2. 啟動 Docker services。
3. 以 Compose 啟動 server（:3001）——**server 啟動時自行執行 Database Migration**，沒有獨立的 migrate 指令。
4. 在主機上以 Vite 啟動 app（:3010）。
5. 檢查各服務的 health route 後印出下一步。

#### 步驟 9：確認服務正常

```bash
curl -fsS http://127.0.0.1:3001/health && echo " server ok"
docker compose --env-file backend-images.env --env-file .env ps
docker compose logs --tail 50 server
```

預期結果：瀏覽器開啟 `http://localhost:3010` 看到 OpenBot。若 server 拒絕啟動，log 會有一句話說明原因（例如缺少 Intelligence 設定），並寫在 `.openbot/refusal`，容器以 exit code 78 結束、每 5 分鐘重試。

#### 停止與個人版

```bash
bash scripts/stop.sh                    # 停止全部，含每個 Bot 的 computer；資料都在 volume，不會刪除
bash scripts/stop.sh --keep-computers   # 保留 computer（瀏覽器登入狀態）
# 個人版（單人、單一 computer、沒有 Memory）
bash scripts/use-personal-edition.sh
bash scripts/start.sh
```

### 5.2 Windows＋WSL2 安裝

#### 步驟 1～2：安裝 WSL2 與 Ubuntu

以**系統管理員**身分開啟 PowerShell：

```powershell
wsl --install -d Ubuntu-24.04
# 依提示重新開機，第一次開啟 Ubuntu 時建立 Linux 帳號
wsl -l -v      # 確認 VERSION 為 2
```

建議在 `%UserProfile%\.wslconfig` 調整資源（16 GB 主機分配 12 GB）：

```ini
[wsl2]
memory=12GB
processors=6
```

```powershell
wsl --shutdown   # 讓 .wslconfig 生效
```

#### 步驟 3：安裝容器環境

官方建議在 Ubuntu 內安裝 **Docker Engine＋Compose plugin**（依 Docker 官方 Ubuntu 安裝說明），再讓目前使用者可以執行：

```bash
sudo usermod -aG docker $USER
# 關閉並重新開啟 Ubuntu 終端機後確認
docker info --format '{{.ServerVersion}}'
docker compose version
```

若公司已授權 Docker Desktop，也可改用 Docker Desktop 並在 Settings → Resources → WSL Integration 勾選 Ubuntu（🧪 官方未特別驗證此組合）。

#### 步驟 4～5：安裝 Git 與 Bun

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git lsof openssl unzip nodejs npm
curl -fsSL https://bun.sh/install | bash
exec bash -l
bun --version     # 需為 1.4 以上
```

官方註記：新的 Ubuntu 沒有 `unzip`，Bun 安裝程式會中途停止。

#### 步驟 6～9：Clone、設定、安裝、啟動

```bash
cd ~                       # 一定要在 Linux 檔案系統，不要在 /mnt/c
git clone https://github.com/CopilotKit/OpenBot.git
cd OpenBot && git checkout v1.2.14
cp .env.example .env && bun install
# 依 5.1 步驟 4B（託管 Intelligence）、步驟 5、6 編輯 .env
bash scripts/start.sh
```

`npx --yes copilotkit@latest login` 會在 **Windows 的瀏覽器**開啟登入頁。

#### 步驟 10：使用 Windows Browser 連線

開啟 `http://127.0.0.1:3010`（`http://localhost:3010` 也可以，WSL 會轉送埠）。

#### WSL2 注意事項

| 主題 | 注意事項 |
|---|---|
| 目錄 | 專案放 `~/OpenBot`。放在 `/mnt/c` 會有檔案權限與效能問題，`bun install` 與檔案監看都會變慢 |
| 權限 | Windows 端編輯器用 VS Code Remote - WSL 開啟 `\\wsl$\Ubuntu-24.04\home\<帳號>\OpenBot`，避免 CRLF 與權限錯亂 |
| 網路 | WSL 自動轉送 localhost 埠；公司 VPN 可能影響 WSL 的 DNS，連不到 `ghcr.io` 時先檢查 `/etc/resolv.conf` |
| 生命週期 | **至少保持一個 Ubuntu 終端機開著**；最後一個終端機關閉後 WSL 會停止，app、server、Docker 一起停 |
| Docker Volume | volume 存在 WSL 的虛擬磁碟（ext4.vhdx）內；`wsl --unregister` 會連同資料一起刪除，執行前先備份（第 18 章） |
| 升級工具 | `bun scripts/update.ts local` 的 host 拓撲在 Windows 會被拒絕；在 WSL 內執行 |

### 5.3 Docker 部署

#### 單一容器（官方「Deploy it」）

一個映像包含 app、API、Bot 用的瀏覽器，並可選擇內建 PostgreSQL：

```bash
docker run -p 3001:3001 --env-file .env \
  -e EMBEDDED_POSTGRES=on -v openbot-data:/var/lib/postgresql \
  ghcr.io/copilotkit/openbot:latest
```

> ⚠️ 上面是官方 README 的示範寫法。**企業環境不可使用 `latest`**，改用 Release 附件 `container-images.json` 中的 digest：

```bash
IMAGE=ghcr.io/copilotkit/openbot@sha256:708b648d6c233b20306bfd0dbc08f573efe18d367a1a8dcec14686e599ecbae7  # v1.2.14
cosign verify --key cosign.pub --insecure-ignore-tlog=true "$IMAGE"   # cosign.pub 取自 docs/cosign.pub
docker run -d --name openbot -p 127.0.0.1:3001:3001 --env-file .env \
  -e EMBEDDED_POSTGRES=on -v openbot-data:/var/lib/postgresql "$IMAGE"
```

注意事項（📖 `docs/deployment.md`）：

- 掛載 `/var/lib/postgresql`（上層目錄），**不要掛 `/data`**：volume 內的 `lost+found` 會讓 initdb 失敗並回 502。
- 單一容器沒有 supervisor，所有 Bot 共用一台 computer；適合評估與小型測試。
- 不用內建 PostgreSQL 時，改設 `DATABASE_URL`。

#### Compose（多容器）

手動操作 Compose 時一定要帶兩個 env 檔，才會拉到同一版本的映像：

```bash
docker compose --env-file backend-images.env --env-file .env up -d
docker compose --env-file backend-images.env --env-file .env ps
```

| Container | 用途 | 依賴 | Volume | Health Check |
|---|---|---|---|---|
| postgres | 資料庫 | — | postgres-data | `pg_isready`（5s） |
| object-storage | S3 相容的 artifact 儲存 | — | artifacts-data | `mc ready local` |
| object-storage-init | 建立 bucket `openbot-artifacts`、開啟版本化 | object-storage healthy | — | 一次性 |
| server | API＋runtime；migration；排程 | postgres healthy、object-storage-init 完成 | `./.openbot` | `GET /health`（10s） |
| agent-computer | Chromium、Shell、檔案 | — | agent-workspace、agent-profiles | `GET :4100/health` |
| supervisor | 建立 computer 容器 | — | Docker socket（唯讀掛載） | `GET :4300/health` |
| agent-langgraph-ts | 新 Bot 預設引擎 | — | — | `GET :4215/health` |
| agent-langgraph-agui | managed Bot（Risk Analyst） | — | `./.langchain` | `GET :4206/health` |
| agent-harness | 選定的 Framework（`harness` profile） | — | — | — |

Network：`data`（postgres、object-storage、server）、`control`（supervisor、server）、`default`（其餘）。所有埠只綁 loopback。另有 `docker-compose.healthchecks.yml` 疊加檔（需 Engine 25+），把啟動期的檢查間隔縮短為 1 秒。

正式環境的 `.env` 範本（全部為假值；✅ 已用第 11 章的 `harden_check.py` 驗證為 PASS）：

📄 `deploy/env.prod.example`

```bash
# 正式環境 .env 範本（Docker Compose 部署）：以下皆為假值，請改由密鑰管理服務注入
# 用 harden_check.py env 檢查後再啟動

# --- 資料庫與加密 ---
DATABASE_URL=postgres://openbot_app:REPLACE_ME@db.corp.example.com:5432/openbot?sslmode=require
KEY_ENCRYPTION_KEY=REPLACE_WITH_openssl_rand_base64_32
AUDIT_RETENTION_DAYS=400

# --- 登入（Microsoft Entra ID，單一租戶）---
OPENBOT_SINGLE_USER=false
BETTER_AUTH_URL=https://openbot.corp.example.com
BETTER_AUTH_SECRET=REPLACE_WITH_AT_LEAST_32_RANDOM_CHARACTERS
TRUSTED_ORIGINS=https://openbot.corp.example.com
INITIAL_ADMIN_EMAILS=platform-admin@corp.example.com
MICROSOFT_OAUTH_CLIENT_ID=00000000-0000-0000-0000-000000000000
MICROSOFT_OAUTH_CLIENT_SECRET=REPLACE_ME
MICROSOFT_OAUTH_TENANT_ID=11111111-1111-1111-1111-111111111111
SIGNIN_ALLOWED_EMAIL_DOMAINS=corp.example.com

# --- CopilotKit Intelligence ---
INTELLIGENCE_API_URL=https://intelligence.corp.example.com
INTELLIGENCE_GATEWAY_WS_URL=wss://intelligence-rt.corp.example.com
CPK_INTELLIGENCE_API_KEY=REPLACE_ME
COPILOTKIT_LICENSE_TOKEN=REPLACE_ME

# --- 模型（公司核准的端點）---
BOT_PROVIDER=anthropic
ANTHROPIC_API_KEY=REPLACE_ME

# --- 對外資料一律關閉 ---
OPENBOT_BUG_REPORTS=off
OPENBOT_PRODUCT_TELEMETRY=0
DO_NOT_TRACK=1
OPENBOT_GENERATIVE_UI=false

# --- Agent Computer 治理（示意：只放規則 01＋Everything else。正式內容請貼上 check-boundaries.mjs 產生的
#     agent-computer-policy.json，先以 "mode":"dry-run" 觀察，確認無誤擋後再改 "enforce"）---
AGENT_COMPUTER_POLICY={"mode":"enforce","deny":["forbid (principal, action == OpenBot::Action::\"run_command\", resource) when { context.initiator.kind != \"person\" };"],"allow":["permit (principal, action, resource);"]}
```

### 5.4 Kubernetes 部署

#### 三個 chart 的差異

| Chart | 內容 | 授權需求 | 適用 |
|---|---|---|---|
| `openbot-bundle` | OpenBot＋CopilotKit Intelligence（chart 0.17.0-rc.4）＋PostgreSQL，裝在同一個 release | **必須**有 license（沒有 `openbot.secrets.licenseToken` 會拒絕安裝） | 評估、一次裝好整套 |
| `openbot` | 只有 OpenBot，連到既有的 Intelligence（託管或另裝） | 託管 Intelligence 不需另外的 license token | 正式環境（Intelligence 由平台團隊另外維運） |
| `openbot-agent` | 管理代理＋Flux source／helm controller，裝在 `openbot-system` | 需 team license 才會連線 | **不是獨立發佈的 chart**，是 `openbot` 的子 chart；以 `management.enabled` 控制 |

> ⚠️ bundle 依賴的 Intelligence chart 是 **rc 版（0.17.0-rc.4）**。正式環境採用前，請 CopilotKit 書面確認此組合的支援狀態。

#### 評估安裝：openbot-bundle（官方步驟，版本改為 1.2.14）

`openbot-values.yaml`（不要提交到 Git）：

```yaml
openbot:
  config:
    singleUser: true
  secrets:
    licenseToken: "REPLACE_ME"      # CopilotKit trial 或 production license
    modelApiKey: "REPLACE_ME"       # OpenAI API key
```

```bash
helm install openbot https://github.com/CopilotKit/OpenBot/releases/download/v1.2.14/openbot-bundle-1.2.14.tgz \
  --namespace openbot --create-namespace \
  --values openbot-values.yaml \
  --set openbot.computers.sharedModeAcknowledged=true \
  --set openbot.management.enabled=false \
  --timeout 15m
kubectl -n openbot get pods,jobs
kubectl -n openbot port-forward svc/openbot-server 3001:3001
```

- v1.2.14 tag 內的 README 仍寫 `v1.2.13` 的網址，上面已改為 1.2.14。
- arm64 節點加 `--set intelligence.embeddings.enabled=false`（embeddings 只有 amd64，Memory 改以關鍵字回想）。
- `--set openbot.management.enabled=false` 是本手冊加上的：關閉預設會連回 CopilotKit 的管理代理。

#### 從簽章 OCI chart 安裝（建議）

```bash
curl -fsSLo openbot-cosign.pub https://raw.githubusercontent.com/CopilotKit/OpenBot/v1.2.14/docs/cosign.pub
VERSION=1.2.14
DIGEST="$(helm pull oci://ghcr.io/copilotkit/charts/openbot-bundle --version "$VERSION" 2>&1 \
  | sed -n 's/^Digest: //p')"
cosign verify --key openbot-cosign.pub --insecure-ignore-tlog=true \
  "ghcr.io/copilotkit/charts/openbot-bundle@$DIGEST"
```

簽章沒有寫入公開 transparency log，所以要加 `--insecure-ignore-tlog=true`；證明來源的是金鑰本身。

#### 正式安裝：openbot chart

1. 建立 namespace 與 Secret（值由密鑰管理服務提供，以下為示意）：

```bash
kubectl create namespace openbot
kubectl -n openbot create secret generic openbot-database \
  --from-literal=database-url='postgresql://openbot_app:REPLACE_ME@db.corp.example.com:5432/openbot?sslmode=require'
kubectl -n openbot create secret generic openbot-secrets \
  --from-literal=intelligence-api-key=REPLACE_ME \
  --from-literal=anthropic-api-key=REPLACE_ME \
  --from-literal=key-encryption-key="$(openssl rand -base64 32)" \
  --from-literal=computer-token="$(openssl rand -hex 32)" \
  --from-literal=better-auth-secret="$(openssl rand -base64 32)" \
  --from-literal=microsoft-client-secret=REPLACE_ME \
  --from-literal=managed-agent-token="$(openssl rand -hex 32)" \
  --from-literal=model-gateway-token="$(openssl rand -hex 32)"
```

> 📌 chart README 列出的 `secrets.existingSecret` key：`intelligence-api-key`、`model-api-key`（或 `anthropic-api-key`，或兩者）、`key-encryption-key`、`computer-token`，以及有 license 時的 `license-token`。正式環境建議用 `externalSecrets` 從 Vault 同步，不要用 `--from-literal` 留在 shell history。

2. 建立 tenant package 的 ConfigMap（第 12 章的檔案）：

```bash
kubectl -n openbot create configmap openbot-tenant-package --from-file=tenant/openbot-sdlc/
```

> 🧪 `--from-file` 不會包含子目錄 `agents/`；有 `agents/*.yaml` 時，把它們合併到 `agents.yaml` 或另建 ConfigMap 掛到 `/etc/openbot/tenant/agents`。

> ⚠️ 使用 `secrets.existingSecret` 時，chart **在 render 時讀不到 Secret 內容**，缺 key 不會在安裝時被擋下，而是 Pod 起不來：`better-auth-secret`（設定 IdP 時）、`microsoft-client-secret`、`managed-agent-token` 與 `model-gateway-token`（`engine.langgraphTs` 預設開啟）缺任何一個，server 會 crash-loop 或出現 `CreateContainerConfigError`（📖 chart `templates/validation.yaml`、`_helpers.tpl`）。上面的指令已補齊。

3. 正式環境 values（✅ 每個 key 都已與官方 chart `values.yaml` 比對，並通過 `harden_check.py helm`，含 chart 會拒絕的 networkPolicy 組合；🧪 **未以 `helm template` 與 `helm install --dry-run=server` 實際渲染**，上線前必須在目標叢集執行這兩個指令）：

📄 `deploy/values-prod.yaml`

```yaml
# OpenBot chart（openbot 1.2.14）正式環境 values 範本：連到另外安裝的 CopilotKit Intelligence
# 所有 key 均取自官方 chart 的 values.yaml；以 harden_check.py helm 檢查後，
# 再用 helm template 與 helm install --dry-run=server 在目標叢集驗證（chart 內的 validation.yaml 會再檢查一次）
# secrets.existingSecret 指向的 Secret 必須含：key-encryption-key、computer-token、intelligence-api-key、
# anthropic-api-key（或 model-api-key）、better-auth-secret、microsoft-client-secret、
# managed-agent-token、model-gateway-token（engine.langgraphTs 預設開啟時必要），有 license 時加 license-token
image:
  # 依 release 附件 container-images.json 釘選 digest，不用 latest 或可變動的 tag
  digest: "sha256:708b648d6c233b20306bfd0dbc08f573efe18d367a1a8dcec14686e599ecbae7"

server:
  replicaCount: 2

config:
  publicUrl: "https://openbot.corp.example.com"
  initialAdminEmails: "platform-admin@corp.example.com"
  allowedEmailDomains: "corp.example.com"
  singleUser: false
  auth:
    microsoft:
      clientId: "00000000-0000-0000-0000-000000000000"   # Entra 應用程式（假值）
      tenantId: "11111111-1111-1111-1111-111111111111"   # 不可用 common（會讓個人帳號登入）
  # 由 ConfigMap 掛入公司自己的 tenant package（見 extraVolumes）
  tenantPackageDir: "/etc/openbot/tenant"
  intelligence:
    apiUrl: "https://intelligence.corp.example.com"
    gatewayWsUrl: "wss://intelligence-rt.corp.example.com"
  # 對外資料：bug 回報、產品統計一律關閉
  bugReports:
    enabled: false
  productAnalytics: false
  # 稽核紀錄送 SIEM（OTLP logs）
  otel:
    logsEndpoint: "https://otel.corp.example.com/v1/logs"
  extraVolumes:
    - name: tenant-package
      configMap:
        name: openbot-tenant-package
  extraVolumeMounts:
    - name: tenant-package
      mountPath: /etc/openbot/tenant
      readOnly: true

computers:
  # sandbox：每台 computer 是獨立的 agent-sandbox Pod（需先安裝 kubernetes-sigs/agent-sandbox）
  mode: sandbox
  isolatedBots: true
  limits:
    perOrganization: "50"
    perPerson: "2"
  sandbox:
    idleAfter: 30m
    networkPolicy: true

# 資料庫：使用公司的 PostgreSQL，連線字串放在 Secret。vector extension 必須由 DATABASE_URL 的角色自己建立
# （DBA 只授權、不要預先建立，否則 migration 0010 會因「must be owner of extension vector」失敗）
postgresql:
  enabled: false
database:
  existingSecret: openbot-database

# 所有秘密都放在自己管理的 Secret（或 externalSecrets），不寫進 values
secrets:
  existingSecret: openbot-secrets

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: openbot.corp.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: openbot-tls
      hosts:
        - openbot.corp.example.com

networkPolicy:
  enabled: true
  # sandbox 模式＋networkPolicy 時必填：kubernetes Service 的網段（EKS 常見 172.20.0.0/16、kubeadm 10.96.0.0/12）
  # Calico、Cilium、GKE Dataplane V2 改填 kubernetesApiEndpointCidrs（API server 端點的 /32）
  kubernetesApiCidr: "10.96.0.0/12"
  # computer 預設不能連 10/8、172.16/12、192.168/16，且只開 80、443。要讓 Bot 開內部網站，逐一加入：
  computerExtraEgress:
    - to:
        - ipBlock:
            cidr: 10.20.30.0/24      # SIT 網站與內部 Git（假網段，換成實際位址）
      ports:
        - port: 443
          protocol: TCP

# 不讓 CopilotKit 管理代理連入或回報（預設為 true）
management:
  enabled: false
```

4. 安裝：

```bash
helm install openbot "oci://ghcr.io/copilotkit/charts/openbot@$OPENBOT_CHART_DIGEST" \
  --namespace openbot --values deploy/values-prod.yaml --timeout 15m
kubectl -n openbot logs deploy/openbot-server -c wait-for-database   # 等待資料庫時看這裡
kubectl -n openbot logs deploy/openbot-server                         # 拒絕啟動時會寫明原因
```

#### Computer 模式

| `computers.mode` | 說明 | 注意 |
|---|---|---|
| `shared` | 一台共用 computer | 必須 `sharedModeAcknowledged: true`；**不是人與人之間的邊界** |
| `external` | 使用外部的 computer 服務（`computers.url`） | 同樣需要 acknowledge |
| `sandbox` | 每台 computer 是一個 agent-sandbox Pod，閒置 30 分鐘回收 | 需先安裝 `kubernetes-sigs/agent-sandbox` v0.5.6 controller；正式環境建議 |

### AI 產出審查：AI 產生的安裝步驟

| AI 常見錯誤 | 為什麼錯 | 怎麼抓 |
|---|---|---|
| `bun run migrate` 或 `bun run start` | package.json 沒有這些 script；migration 在 server 映像內 | `grep -n '"scripts"' -A30 package.json` |
| `docker compose up -d`（不帶 env 檔） | 不會拉到 `backend-images.env` 指定的版本 | 必須 `--env-file backend-images.env --env-file .env` |
| Helm 安裝不帶 license 就用 bundle | bundle 沒有 license 會拒絕安裝 | 讀 bundle README「Refused at install」 |
| 正式環境 `ghcr.io/copilotkit/openbot:latest` | 版本不可追溯 | 用 `container-images.json` 的 digest |

### 本章重點

- 原始碼模式：`cp .env.example .env` → `bun install` → 連 Intelligence → 填模型金鑰與加密金鑰 → `bash scripts/start.sh`。
- migration 在 server 啟動時自動執行，且只能往前；沒有 migrate 指令。
- 正式環境：`openbot` chart＋外部 PostgreSQL＋existingSecret＋digest 釘選＋關閉管理代理。

### 實務檢查清單

- [ ] 已固定 `v1.2.14` tag，`backend-images.env` 顯示相同版本。
- [ ] `KEY_ENCRYPTION_KEY` 是自行產生的，並已存入密鑰管理服務。
- [ ] 正式環境沒有使用 `latest`、沒有把秘密寫在 values 檔。
- [ ] `management.enabled: false`、`config.productAnalytics: false`、`config.bugReports.enabled: false`。
- [ ] WSL2 同仁的專案位於 Linux 檔案系統，並知道終端機要保持開啟。

## 第 6 章 OpenBot 設定與管理

OpenBot 的設定來自三個地方，先弄清楚「什麼該在哪裡改」：

| 設定來源 | 改什麼 | 生效方式 | 適合誰 |
|---|---|---|---|
| 環境變數（`.env`／Helm values） | 部署層：資料庫、加密金鑰、登入方式、Intelligence、模型金鑰、computer、對外資料 | 重啟 server；錯誤時拒絕啟動 | 平台管理者 |
| tenant package（YAML，`TENANT_PACKAGE_DIR`） | 品牌、預設 Bot、頻道、預設模型、Skills | 重啟 server；server 啟動時驗證 | 平台管理者（以 Git 管理） |
| Admin 畫面／API | 人員、團隊、權限、Apps、Approvals、Boundaries、Routines、Vault | 立即生效；多副本以 `LISTEN/NOTIFY` 同步 | 組織管理者 |

> 📌 下列 UI 名稱取自 v1.2.14 的 `app/src/components/admin/admin-sections.ts` 與各頁原始碼（📖）。Admin 側邊欄順序：**Routines**、**Skills**（含 Automatic learning）、**Apps**（含 UI components、Playground）、**Computer**（Computers）、**Approvals**（含 Boundaries、What would happen）、**Activity**、**Vault**、**Organization**（People、Teams、Permissions、Artifacts、Identity providers、AI providers）、**Managed updates**、**Usage**。

### 6.1 初始系統設定

- **功能**：確認 Intelligence、AI 模型、Bot computer、更多 Apps（Composio／Arcade）、Slack 與 Teams 是否就緒。
- **位置**：**Settings → Setup**（API：`GET /api/v2/organizations/{organizationId}/setup-checklist`）。
- **步驟**：
  1. 以 `INITIAL_ADMIN_EMAILS` 中的帳號登入。
  2. 開啟 Settings → Setup，逐列確認 Ready；按 Check again 重新檢查（全伺服器最多每 10 秒一次）。
  3. 「Ready」代表實際可用：Intelligence 依它自己的 entitlement 回應、模型依 provider 對目前金鑰的回應判斷。
- **常見錯誤**：computer 顯示「not checked」——沒有任何 computer 在執行時不會檢查，先開一個 Bot 讓它啟動。
- **安全**：一般成員只會看到「Your admin sets this up.」，回應中不含變數名稱。

### 6.2 使用者及帳號管理

- **功能**：管理誰能登入、誰是管理員。
- **位置**：**Admin → Organization → People**；環境變數 `INITIAL_ADMIN_EMAILS`、`SIGNIN_ALLOWED_EMAIL_DOMAINS`；SCIM（`SCIM_BEARER_TOKEN`）。
- **步驟**：
  1. 在 IdP（Entra ID／Okta／Google）建立 OAuth 應用程式，Redirect URI 為 `<BETTER_AUTH_URL>/api/auth/callback/<provider>`。
  2. 設定對應的 `*_OAUTH_CLIENT_ID`／`*_SECRET`，`BETTER_AUTH_SECRET`（至少 32 字元）、`TRUSTED_ORIGINS`。
  3. 設 `SIGNIN_ALLOWED_EMAIL_DOMAINS=corp.example.com` 限制網域。
  4. 大型組織啟用 SCIM 2.0，由目錄自動新增／停用人員（稽核中 `initiator_kind = directory`）。
- **範例**：

```bash
MICROSOFT_OAUTH_CLIENT_ID=00000000-0000-0000-0000-000000000000
MICROSOFT_OAUTH_CLIENT_SECRET=REPLACE_ME
MICROSOFT_OAUTH_TENANT_ID=11111111-1111-1111-1111-111111111111   # 公司租戶 ID，不要用 common
SIGNIN_ALLOWED_EMAIL_DOMAINS=corp.example.com
INITIAL_ADMIN_EMAILS=platform-admin@corp.example.com
```

- **常見錯誤**：沒有設定任何 IdP 又沒有 `OPENBOT_SINGLE_USER=true` → server 拒絕啟動；`MICROSOFT_OAUTH_TENANT_ID=common` 會允許個人 Microsoft 帳號登入（與 `SIGNIN_ALLOWED_EMAIL_DOMAINS` 一起設定時會被拒絕）。
- **安全**：`INITIAL_ADMIN_EMAILS` 是管理員下限，不能在 People 頁降級；`OPENBOT_SINGLE_USER=true` 讓所有訪客都是管理員，在公開位址會被拒絕啟動。

### 6.3 Organization 管理

- **功能**：多組織隔離（以 PostgreSQL row-level security）。
- **位置**：API 路徑 `/api/v2/organizations/{organizationId}/...`；`default` 是第一個組織。
- **步驟**：一般企業單一組織即可。需要多組織時，`OPENBOT_ORGANIZATION_AUTHORITY`（Helm：`config.organizations.authority`）設為 `intelligence-platform` 或 `ops`。
- **常見錯誤**：非成員存取另一組織時回 `ORGANIZATION_NOT_FOUND`（刻意與「不存在」相同，避免洩漏組織是否存在）。
- **安全**：組織角色只有 `owner`、`admin`、`member`；可指派的是 `admin`、`member`。

### 6.4 Bot 建立及管理

- **功能**：建立 AI 同事。
- **位置**：UI 的 New Bot；API `POST /api/v2/organizations/{organizationId}/bots`；或在 tenant package 以 YAML 宣告（建議，可進 Git 審查）。
- **API 欄位**（📖 OpenAPI `BotFields`）：`name`、`title`、`roleDescription`、`visibility`（`public`／`private`）、`endpoint`（AG-UI 位址）、`auth`（只寫不讀的 key／header）、`isolated`、`computer`（`browser`／`windows`）、`instructions`（1～5000 字）、`defaultModel`；建立時另有 `harness`。
- **重要**：**Bot 沒有「tools」欄位**。工具權限一律透過 Bot grants（6.15）。
- **以 tenant package 宣告**：`agents.yaml` 每個 agent 必填 `id`、`name`、`title`、`role_description`、`type`：

| `type` | 另需欄位 | 說明 |
|---|---|---|
| `built-in` | `system_prompt` | 由 OpenBot 內建引擎執行 |
| `remote-ag-ui` | `endpoint` | 接外部 AG-UI Agent；**收不到 system_prompt，`role_description` 是它從套件得到的唯一指示** |
| `remote-mastra` | `endpoint`（可選 `remote_agent_id`） | 接 Mastra server |

- **常見錯誤**（server 會拒絕啟動）：id 重複、`skills` 引用 `skills.yaml` 沒有的 slug、`${NAME}` 沒有值也沒有 fallback。`endpoint` 解析為空字串的 remote agent 會被略過（不會報錯）。
- **安全**：刪除 `agents/` 內的檔案**不會**移除已註冊的 Bot；要在 `agent_profiles` 設 `deleted_at` 才會退役。

在重啟 server 前，先用下面的檢查器驗證 tenant package（✅ 依 `docs/configuration.md` 的規則實作；已用官方 `examples/fintech` 驗證為 PASS，並以 10 種壞例確認全部抓到）：

📄 `tenant/validate_tenant.py`

```python
"""OpenBot tenant package 預檢（重啟 server 之前先跑，避免 server 拒絕啟動）。

依 OpenBot v1.2.14 docs/configuration.md「Tenant package」所描述的啟動檢查實作，
並加上企業規則：YAML 內不可出現疑似金鑰。

用法：python validate_tenant.py <套件目錄> [--env NAME=VALUE ...]
結束碼：0 = 通過（可能有 WARN），1 = 有 ERROR
"""
from __future__ import annotations

import os
import re
import sys
from pathlib import Path

import yaml  # pip install pyyaml

REQUIRED_FILES = ["brand.yaml", "agents.yaml", "channels.yaml", "model.yaml", "knowledge.yaml"]
AGENT_FIELDS = ["id", "name", "title", "role_description", "type"]
TYPE_FIELDS = {"built-in": ["system_prompt"], "remote-ag-ui": ["endpoint"], "remote-mastra": ["endpoint"]}
SLUG = re.compile(r"^[a-z0-9](?:[a-z0-9-]{0,38}[a-z0-9])$")  # 2～40 字元
VAR = re.compile(r"\$\{([A-Za-z_][A-Za-z0-9_]*)(?::-([^}]*))?\}")
SECRET_HINTS = re.compile(r"(sk-[A-Za-z0-9_-]{16,}|sk-ant-[A-Za-z0-9_-]{8,}|ghp_[A-Za-z0-9]{20,}|"
                          r"glpat-[A-Za-z0-9_-]{16,}|AKIA[0-9A-Z]{16}|-----BEGIN [A-Z ]*PRIVATE KEY-----)")

errors: list[str] = []
warnings: list[str] = []


def substitute(text: str, where: str, env: dict[str, str]) -> str:
    """${NAME} 換成環境變數；${NAME:-fallback} 在未設定或空值時用 fallback；兩者皆無則錯誤。"""
    def repl(m: re.Match) -> str:
        name, fallback = m.group(1), m.group(2)
        value = env.get(name, "")
        if value:
            return value
        if fallback is not None:
            return fallback
        errors.append(f"{where}: ${{{name}}} has no value and no fallback")
        return ""
    return VAR.sub(repl, text)


def load(path: Path, env: dict[str, str]):
    raw = path.read_text(encoding="utf-8")
    if SECRET_HINTS.search(raw):
        errors.append(f"{path.name}: looks like it contains a secret value; keep credentials out of YAML")
    try:
        return yaml.safe_load(substitute(raw, path.name, env)) or {}
    except yaml.YAMLError as e:
        errors.append(f"{path.name}: YAML error: {e}")
        return {}


def main(pkg: Path, env: dict[str, str]) -> int:
    for f in REQUIRED_FILES:
        if not (pkg / f).is_file():
            errors.append(f"missing required file {f}")
    if errors:
        return report()

    brand = load(pkg / "brand.yaml", env)
    if not (brand.get("tenant") or {}).get("id"):
        errors.append("brand.yaml: tenant.id is required")

    skills_doc = load(pkg / "skills.yaml", env) if (pkg / "skills.yaml").is_file() else {}
    slugs: set[str] = set()
    for s in skills_doc.get("skills") or []:
        slug = str(s.get("slug", ""))
        if not SLUG.match(slug):
            errors.append(f"skills.yaml: slug '{slug}' must be 2-40 lowercase letters, digits and hyphens")
        if slug in slugs:
            errors.append(f"skills.yaml: slug '{slug}' declared twice")
        slugs.add(slug)
        for ref in s.get("tools") or []:
            if not re.match(r"^[^/\s]+/[^/\s]+$", str(ref)):
                errors.append(f"skills.yaml: tool ref '{ref}' must be serverId/toolName")

    # agents.yaml ＋ agents/*.yaml（依檔名順序）；id 重複一律錯誤，不因讀取順序決定勝負
    sources = [(pkg / "agents.yaml", (load(pkg / "agents.yaml", env).get("agents") or []))]
    agents_dir = pkg / "agents"
    if agents_dir.is_dir():
        for f in sorted(p for p in agents_dir.iterdir() if p.suffix in (".yaml", ".yml")):
            doc = load(f, env)
            sources.append((f, doc.get("agents") if isinstance(doc, dict) and "agents" in doc else [doc]))
    seen: dict[str, str] = {}
    active: set[str] = set()
    for path, rows in sources:
        label = path.relative_to(pkg).as_posix()
        for a in rows:
            aid = str(a.get("id", ""))
            missing = [k for k in AGENT_FIELDS if not a.get(k)]
            if missing:
                errors.append(f"{label}: agent '{aid or '?'}' missing {missing}")
                continue
            if aid in seen:
                errors.append(f"{label}: agent id '{aid}' already declared in {seen[aid]}")
                continue
            seen[aid] = label
            atype = a["type"]
            if atype not in TYPE_FIELDS:
                errors.append(f"{label}: agent '{aid}' has unknown type '{atype}'")
                continue
            if atype == "built-in" and not a.get("system_prompt"):
                errors.append(f"{label}: built-in agent '{aid}' needs system_prompt")
            if atype.startswith("remote-"):
                if "endpoint" not in a:
                    errors.append(f"{label}: {atype} agent '{aid}' needs endpoint")
                    continue
                if str(a.get("endpoint") or "") == "":
                    warnings.append(f"{label}: '{aid}' endpoint is empty, so the Bot is left out")
                    continue
                if a.get("system_prompt"):
                    warnings.append(f"{label}: '{aid}' is remote; system_prompt is never sent, "
                                    "only role_description is")
                if len(str(a["role_description"])) < 40:
                    warnings.append(f"{label}: '{aid}' role_description is its whole brief; it is very short")
            agent_skills = a.get("skills") or []
            for slug in agent_skills:
                if slug not in slugs:
                    errors.append(f"{label}: agent '{aid}' lists skill '{slug}' that skills.yaml does not ship")
            if len(agent_skills) != len(set(agent_skills)):
                errors.append(f"{label}: agent '{aid}' lists a skill twice")
            active.add(aid)

    channel_ids: set[str] = set()
    for c in load(pkg / "channels.yaml", env).get("channels") or []:
        cid = str(c.get("id", ""))
        missing = [k for k in ["id", "name", "description", "permitted_agents", "allowed_groups"] if k not in c]
        if missing:
            errors.append(f"channels.yaml: channel '{cid or '?'}' missing {missing}")
            continue
        if cid in channel_ids:
            errors.append(f"channels.yaml: channel id '{cid}' declared twice")
        channel_ids.add(cid)
        pa = c["permitted_agents"] or []
        if len(pa) != len(set(pa)):
            errors.append(f"channels.yaml: channel '{cid}' lists an agent twice")
        for aid in pa:
            if aid not in seen:
                errors.append(f"channels.yaml: channel '{cid}' permits unknown agent '{aid}'")
        if c.get("allowed_groups"):
            warnings.append(f"channels.yaml: '{cid}' allowed_groups is stored but not enforced (not an access control)")

    model = load(pkg / "model.yaml", env).get("model") or {}
    if model.get("provider") not in ("openai", "anthropic"):
        errors.append("model.yaml: provider must be openai or anthropic")
    for k in ("credential_secret_ref", "default_model"):
        if not model.get(k):
            errors.append(f"model.yaml: {k} is required")

    for s in load(pkg / "knowledge.yaml", env).get("sources") or []:
        if s.get("type") not in ("google-drive", "microsoft-onedrive"):
            errors.append(f"knowledge.yaml: unsupported source type '{s.get('type')}'")
    warnings.append("knowledge.yaml: v1.2.14 validates sources but nothing reads them yet")

    print(f"agents declared: {len(seen)}, active: {len(active)}, skills: {len(slugs)}, channels: {len(channel_ids)}")
    return report()


def report() -> int:
    for w in warnings:
        print("WARN ", w)
    for e in errors:
        print("ERROR", e)
    print("RESULT:", "FAIL" if errors else "PASS")
    return 1 if errors else 0


if __name__ == "__main__":
    sys.stdout.reconfigure(encoding="utf-8")
    env = dict(os.environ)
    argv = sys.argv[1:]
    if not argv:
        sys.exit("usage: python validate_tenant.py <package dir> [--env NAME=VALUE ...]")
    pkg_dir = Path(argv[0])
    for i, a in enumerate(argv):
        if a == "--env" and i + 1 < len(argv):
            k, _, v = argv[i + 1].partition("=")
            env[k] = v
    sys.exit(main(pkg_dir, env))
```

```bash
pip install pyyaml
python tenant/validate_tenant.py tenant/openbot-sdlc
python tenant/test_validate_tenant.py tenant/openbot-sdlc    # 壞例測試：檢查器本身沒有假綠燈
```

✅ 實測輸出（節錄）：

```text
agents declared: 12, active: 10, skills: 3, channels: 2
WARN  agents/legacy-analyzer.yaml: 'legacy-analyzer' endpoint is empty, so the Bot is left out
WARN  channels.yaml: 'sdlc-web-app' allowed_groups is stored but not enforced (not an access control)
WARN  knowledge.yaml: v1.2.14 validates sources but nothing reads them yet
RESULT: PASS
```

📄 `tenant/test_validate_tenant.py`

```python
"""validate_tenant.py 的壞例測試：每一種錯誤都必須被抓到（避免檢查器假綠燈）。

用法：python test_validate_tenant.py openbot-sdlc
"""
from __future__ import annotations

import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

HERE = Path(__file__).resolve().parent

# (說明, 要改的檔案, 原字串, 新字串, 預期錯誤訊息片段)
MUTATIONS = [
    ("built-in 缺 system_prompt", "agents.yaml",
     "    system_prompt: >-\n      你是後端工程師", "    prompt: >-\n      你是後端工程師", "needs system_prompt"),
    ("頻道引用不存在的 agent", "channels.yaml", "test, security, devops", "qa, security, devops", "unknown agent 'qa'"),
    ("agent 引用未提供的 skill", "agents.yaml", "skills: [write-srs]", "skills: [write-prd]", "does not ship"),
    ("${VAR} 沒有值也沒有 fallback", "agents/legacy-analyzer.yaml",
     "${LEGACY_AGENT_AG_UI_URL:-}", "${LEGACY_AGENT_AG_UI_URL}", "no value and no fallback"),
    ("model provider 不支援", "model.yaml", "provider: anthropic", "provider: google", "provider must be"),
    ("YAML 內放了金鑰", "model.yaml", "credential_secret_ref: anthropic-api-key",
     "credential_secret_ref: sk-ant-api03-AAAAAAAAAAAAAAAAAAAA", "contains a secret"),
    ("skill slug 格式錯誤", "skills.yaml", "slug: write-srs", "slug: Write_SRS", "must be 2-40"),
    ("type 拼錯", "agents/migration-planner.yaml", "type: remote-ag-ui", "type: remote-agui", "unknown type"),
]


def run(pkg: Path) -> tuple[int, str]:
    r = subprocess.run([sys.executable, str(HERE / "validate_tenant.py"), str(pkg)],
                       capture_output=True, text=True, encoding="utf-8")
    return r.returncode, r.stdout + r.stderr


def main(src: Path) -> int:
    failed = 0
    code, out = run(src)
    if code != 0:
        print("FAIL baseline package does not pass:\n" + out)
        return 1
    print("ok   baseline passes")
    cases = [(d, f, a, b, want) for d, f, a, b, want in MUTATIONS]
    cases.append(("agent id 重複", None, None, None, "already declared"))
    cases.append(("缺少必要檔案", None, None, None, "missing required file knowledge.yaml"))
    for desc, fname, old, new, want in cases:
        with tempfile.TemporaryDirectory() as tmp:
            pkg = Path(tmp) / "pkg"
            shutil.copytree(src, pkg)
            if fname:
                p = pkg / fname
                text = p.read_text(encoding="utf-8")
                if old not in text:
                    print(f"FAIL {desc}: mutation anchor not found in {fname}")
                    failed += 1
                    continue
                p.write_text(text.replace(old, new, 1), encoding="utf-8")
            elif "重複" in desc:
                (pkg / "agents" / "zz-dup.yaml").write_text(
                    "id: reviewer\nname: R2\ntitle: t\nrole_description: d\ntype: built-in\nsystem_prompt: p\n",
                    encoding="utf-8")
            else:
                (pkg / "knowledge.yaml").unlink()
            code, out = run(pkg)
            if code == 1 and want in out:
                print(f"ok   caught: {desc}")
            else:
                print(f"FAIL missed: {desc} (exit {code})\n{out}")
                failed += 1
    print("ALL BAD CASES CAUGHT" if not failed else f"{failed} case(s) not caught")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.stdout.reconfigure(encoding="utf-8")
    sys.exit(main(Path(sys.argv[1]).resolve()))
```

### 6.5 Bot Role 設定

- **功能**：讓 Bot 知道自己是誰、負責什麼。
- **位置**：Bot 的 `title`、`roleDescription`（YAML：`title`、`role_description`）。
- **步驟**：`title` 寫職稱（例如「系統分析」），`role_description` 寫一句完整的任務說明。
- **範例**：`role_description: 以唯讀方式分析舊系統原始碼與資料庫結構，每個結論都附來源檔案、行號與信心程度。`
- **常見錯誤**：把 `role_description` 寫成標籤（「SA」），外部 AG-UI Bot 因此完全不知道該做什麼。
- **安全**：OpenBot 會統一要求所有 Bot 說明答案來源（引用工具結果，或明說是模型自身知識），這條規則由部署層加上，不需每個 Bot 重寫。

### 6.6 Bot System Instructions

- **功能**：Bot 的行為規範。
- **位置**：built-in Bot 的 `system_prompt`（YAML）或 `instructions`（API，1～5000 字）；外部 AG-UI Bot 在自己的程式中。
- **撰寫原則**：
  1. 第一句定義角色；第二句定義產出格式。
  2. 寫「不做什麼」：不推送、不合併、不執行 DDL、不推測業務規則。
  3. 寫「不確定時怎麼辦」：列入待確認問題。
- **範例**：見第 12 章 `tenant/openbot-sdlc/agents.yaml`。
- **常見錯誤**：把權限寫在 prompt（「你不可以刪檔案」）就以為安全。**prompt 不是權限控制**，要用 grants、Boundaries、Approvals。

### 6.7 Agent Framework 設定

- **功能**：選擇 Bot 的執行引擎。
- **位置**：New Bot → **Connect a custom agent**（選框架或「An agent you already run」）；API `harness` 欄位；Compose 的 `agent-harness`（`PICKED_HARNESS_URL`）。
- **步驟**：外部 Agent 若在私有位址，先把主機加入 `AGENT_ENDPOINT_ALLOWED_HOSTS`（可含埠，例如 `agents.corp.example.com` 或 `10.0.0.42:9000`），再用 `POST /bots/test-connection` 測試。
- **常見錯誤**：Agent 沒有驗證呼叫者，任何人都能直接打它的 endpoint（第 8 章範例以 Bearer token 防護）。

### 6.8 Model Provider 設定

- **功能**：設定組織與個人可用的模型。
- **位置**：**Admin → Organization → AI providers**；環境變數 `BOT_PROVIDER`、`BOT_MODEL`、`OPENAI_BASE_URL`；tenant `model.yaml`。
- **步驟**：詳見第 7 章。
- **常見錯誤**：`model.yaml` 的 `provider` 只能是 `openai` 或 `anthropic`；`credential_secret_ref` 是「已存憑證的名稱」，不是金鑰本身。
- **安全**：server 啟動時會詢問 provider 該金鑰能否使用 `default_model`，不能用時 log 出現 `model-unavailable`；金鑰被拒時是 `model-credential-rejected`。

### 6.9 MCP Server 設定

- **功能**：把遠端 MCP Server 接給 Bot。
- **位置**：成員：**Connections → Add custom MCP**；管理員：**Admin → Apps → Add custom MCP**；Bot 也可透過 `add_custom_mcp` 工具新增（需當事人在卡片上核准）。
- **步驟**：詳見第 9 章。
- **常見錯誤**：輸入 `http://` 或 IP 位址——只接受 https、非 IP、非 localhost、非內部字尾的位址。
- **安全**：**組織的 Apps 預設是「open」**，任何成員都能替整個組織加入 MCP Server。正式環境要在 **Admin → Apps → Connectors** 開啟 **Only approved connectors**（MCP allowlist）。注意：**開啟時會自動核准所有已加入的 App**（官方設計，避免中斷使用中的工具），開啟後要逐一檢視並關掉不要的 App。

### 6.10 External Tool 設定（Composio、Arcade、網路研究）

- **功能**：以 broker 方式接上大量 SaaS 工具；網路搜尋與擷取。
- **位置**：`COMPOSIO_API_KEY`、`ARCADE_API_KEY`（兩者並存時以 `OPENBOT_BROKER_PROVIDER` 指定）；網路研究 Parallel／Exa／Firecrawl 在 Admin → Apps。
- **常見錯誤**：以為 Composio 的權限範圍由 OpenBot 決定——vendor 端 scope 是 Composio 的預設，**OpenBot grants 是唯一的收斂點**。
- **安全**：三個網路研究服務首次啟動即開，所有 Bot 都有工具，查詢與 URL 會送往第三方。金融業應先移除，或只授權給特定 Bot。

### 6.11 Browser 設定

- **功能**：控制 Bot 的瀏覽器行為。
- **位置**：`COMPUTER_BROWSER_BACKEND`（`managed`／`local-chrome`）、`COMPUTER_BROWSER_MODE`（預設 headed）、`ACTION_TIMEOUT_MS`（預設 10000）、`COMPUTER_TAB_IDLE_MS`、`COMPUTER_MEMORY_HIGH_PERCENT`；**Admin → Computers → Network**（網路政策；位置出自 `docs/configuration.md`「Per-Bot egress」）。
- **網路政策**：`allow_all`、`defaults_plus_allowlist`、`allowlist_only`、`deny_all`，可依組織、團隊、目錄群組設定。
- **常見錯誤**：為了連上游 proxy 而設 `HTTP_PROXY`——computer 自己會設定這三個變數指向內部過濾器；上游 proxy 要用 `EGRESS_PROXY_DEFAULT` 或 `EGRESS_PROXY_<BOT_ID>`，而且寫在 `egress.env`，**不是** `.env`。
- **安全**：`AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS` 只供本機開發，`NODE_ENV=production` 時會被拒絕。

### 6.12 Computer 設定

- **功能**：每人／每 Bot 的執行環境。
- **位置**：**Admin → Computer → Computers**；環境變數 `AGENT_COMPUTER_URL`、`COMPUTER_SUPERVISOR_URL`、`COMPUTER_TOKEN`、`COMPUTER_RUNTIME`；Helm `computers.*`。
- **步驟**：
  1. 啟用 supervisor（`COMPUTER_SUPERVISOR_URL`）讓每個人有自己的 computer。
  2. 敏感 Bot（例如逆向分析）在 Bot 設定勾選 **Isolated**，讓它有獨立容器。
  3. 支援的主機設 `COMPUTER_RUNTIME=runsc` 使用 gVisor。
- **常見錯誤**：Windows computer 為 Experimental，不要用於正式流程。
- **安全**：共用 computer「不是人與人之間的邊界」（官方原文），多人環境必須用 supervisor 或 K8s sandbox。

### 6.13 File Access 設定

- **功能**：Bot 可讀寫的檔案範圍。
- **位置**：computer 的 `/workspace`（每人每 Bot 一個資料夾）；Boundaries 的 `context.file.path`、`file.name`、`file.extension`。
- **步驟**：要讓 Bot 分析原始碼，把**唯讀**的原始碼放進它能讀的位置（第 13 章：由外部 Agent 以唯讀方式掛載，或由 MCP Server 提供）。
- **常見錯誤**：把含 `.env`、私鑰的整個 Repository 複製給 Bot。
- **安全**：Activity 清單記錄每一次檔案讀寫與列表，但寫入只記路徑與大小、不記內容；用第 11 章 `04-no-secret-files.cedar` 擋下敏感檔案。

### 6.14 Credential 設定（Vault）

- **功能**：保存 App 金鑰、OAuth token、網站登入。
- **位置**：**Admin → Vault**；個人的 saved logins（`/people/{personId}/saved-logins`）。
- **行為**：以 `KEY_ENCRYPTION_KEY`（base64 32 bytes）加密；API 不回傳秘密；稽核只記「要求或提供了秘密」與字元數，不記值。官方描述 saved login：「A password goes in and is never read back out」。
- **常見錯誤**：更換 `KEY_ENCRYPTION_KEY` 而沒有遷移計畫——舊的加密資料將無法解密。
- **安全**：1Password 填入只在 OpenBot Desktop、預設關；HashiCorp Vault、AWS Secrets Manager 的整合只出現在架構圖的替代文字，**實作待官方文件確認**。

### 6.15 Permission 設定

- **功能**：決定誰能用什麼、Bot 能用什麼。
- **位置**：**Admin → Organization → Permissions**（Capabilities）；Bot 的 grants（`/bots/{botId}/grants`）。
- **Capabilities**（可依組織、角色、目錄群組、團隊設定）：`useBots`、`cloudBrowser`、`cloudNetwork`、`cloudComputer`、`localComputer`、`customRules`、`passwordManager`、`slackTeams`、`teamBots`、`ownerApps`、`isolatedComputers`、`proactive`。
- **Bot grants** 三種：`action`（某個 App 的單一 action，id 形如 `action:<app id>:<action name>`）、`skill`、`bot`（可以交辦的其他 Bot）。
- **常見錯誤**：一個 Bot 給了十幾個工具——超過 12 個工具時，OpenBot 每次 run 只提供與訊息相符的 Skill 所需工具；沒有 Skill 就無法收斂。
- **安全**：Least Privilege。逆向分析 Bot 只給讀取類 action。

### 6.16 Approval 設定

- **功能**：高風險動作先問人。
- **位置**：**Admin → Approvals**（Actions that ask first）；個人設定的 Extra vigilant；API `/approval-settings`、`/approval-rules`。
- **動作種類**：`deleting`、`sending`、`sharing`、`publishing`、`payments`、`credentials`、`security_settings`。
- **管理員選項**：**Members choose**（預設）／**Ask every time**／**Members do it themselves**。
- **使用者回答**：**Allow once**、**Allow for this conversation**、**Always allow here**、**Deny**。
- **常見錯誤**：以為「Bot 刪除它自己在本對話建立的東西」也會問——官方設計是不問。
- **安全**：辨識依據是動作名稱與按鈕標籤，不看內容；無標籤按鈕、Alt+S 之類的快捷鍵可能辨識不到。金融業建議選 **Ask every time**，並以 Boundaries 補強。

### 6.17 Cedar Policy 設定（Boundaries）

- **功能**：組織層級的禁止／允許規則。
- **位置**：**Admin → Approvals → Boundaries**（頁面區段：「Bots may never」「How rules apply」「Everything else」「Stopped actions」；按鈕「Add rule」；模式開關「Trial mode」＝dry-run）；**What would happen** 頁可試算；環境變數 `AGENT_COMPUTER_POLICY`。
- **步驟**：詳見第 11.1 節，附可實測的規則檢查器。
- **常見錯誤**：規則中的字面值寫大寫（OpenBot 會先把文字轉小寫，大寫字面值永遠比對不到）。
- **安全**：出廠預設全部允許。

### 6.18 Audit Log 查詢（Activity）

- **功能**：查詢每個動作的決策與結果。
- **位置**：**Admin → Activity**；API `GET /audit-events`、`/audit-events/export`（CSV）、`/audit-events/vocabulary`、`POST /audit-events/ask`（以自然語言轉成篩選條件）。
- **欄位**：`actorUserId`、`initiatorKind`、`initiatorId`、`credentialKind`（`session`／`api-key`／`app-token`）、`credentialId`、`eventType`、`targetType`、`targetId`、`payload`（秘密已遮蔽）、`createdAt`。
- **範例**（API key 以 `Authorization: Bearer` 帶入）：

```bash
ORG=default
curl -fsS -H "Authorization: Bearer $OPENBOT_API_KEY" \
  "https://openbot.corp.example.com/api/v2/organizations/$ORG/audit-events?limit=50" | jq '.'
curl -fsS -H "Authorization: Bearer $OPENBOT_API_KEY" -o audit.csv \
  "https://openbot.corp.example.com/api/v2/organizations/$ORG/audit-events/export"
```

> 🧪 查詢參數名稱（如 `from`／`to`、篩選欄位）請以 `api/openapi.yaml` 的 `/audit-events` 定義為準。

- **常見錯誤**：匯出遇到上限——CSV 最多 5,000 列，超過時回應帶 `OpenBot-Export-Truncated` 標頭；請縮小時間範圍。
- **安全**：稽核只有管理員可讀、唯讀；每次匯出本身也會記錄為 `audit.exported`；以「**Nobody watching**」篩選無人值守的動作（routine、handoff、responsibility、memory）。

### 6.19 Routine 排程設定

- **功能**：讓 Bot 定時工作。
- **位置**：對 Bot 說「每天早上 9 點…」即可建立；管理：**Admin → Routines**；API `/routines`。
- **限制**：最快每 15 分鐘、每人最多 20 個啟用中的 routine；詳見第 16 章。
- **安全**：routine 以建立者身分、用建立者的 grants 執行；第 11 章的 `01-no-unattended-shell.cedar` 禁止無人值守的 Shell 指令。

### 6.20 Integration 設定

| 整合 | 設定 | 備註 |
|---|---|---|
| Slack、Microsoft Teams | `OPENTAG_SHARED_SECRET`（≥ 32 字元）、`OPENTAG_URL` | 經 OpenTag 配對；early access |
| GitHub 帳號連結 | `GITHUB_APP_CLIENT_ID`、`GITHUB_APP_CLIENT_SECRET` | 連結個人 GitHub 帳號 |
| 簡訊 | `TWILIO_*`（四個全設或全不設） | |
| 推播 | `EXPO_*`、`WEB_PUSH_VAPID_*`（未設時自動產生並存 DB） | |
| 收信觸發 | `OPENBOT_INBOUND_EMAIL_DOMAIN`、`OPENBOT_INBOUND_EMAIL_SNS_TOPIC_ARNS`（AWS SES） | |
| SIEM | `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` 等 | 稽核以 OTLP logs 輸出 |

### AI 產出審查：AI 產生的設定

| 壞例 | 問題 | 怎麼抓 |
|---|---|---|
| `agents.yaml` 裡寫 `tools: [git, shell]` | agent 沒有 tools 欄位；工具靠 grants | 跑 `validate_tenant.py`（未知欄位雖不報錯，但工具不會生效） |
| `model.yaml` 寫 `provider: google` | 只接受 openai／anthropic | `validate_tenant.py` 會 FAIL |
| `channels.yaml` 用 `allowed_groups` 做權限 | 官方：目前不做任何決定 | 檢查器會 WARN |
| `knowledge.yaml` 加 Confluence | 只支援 google-drive、microsoft-onedrive，而且目前沒有元件讀取 | 檢查器會 FAIL |

### 本章重點

- 部署層用環境變數、Bot 與頻道用 tenant package（進 Git）、日常管理用 Admin 畫面。
- 權限的真正控制點是 Capabilities、grants、Boundaries、Approvals，不是 prompt。
- Apps 預設 open、網路研究預設開、Boundaries 預設全部允許——三件事上線前都要改。

### 實務檢查清單

- [ ] Settings → Setup 全部 Ready。
- [ ] IdP 使用公司租戶、限制網域，並已設定 `INITIAL_ADMIN_EMAILS`。
- [ ] tenant package 以 Git 管理，修改前跑 `validate_tenant.py`。
- [ ] 已開啟 **Only approved connectors**，並檢視網路研究服務是否移除。
- [ ] Approvals 設為 **Ask every time**（或經資安核准的替代方案）。
- [ ] 已設定 `AUDIT_RETENTION_DAYS` 與稽核匯出到 SIEM。

## 第 7 章 AI Model 整合

### 7.1 支援方式總覽

| 類型 | Provider | 設定方式 | 支援層級（📖） |
|---|---|---|---|
| OpenBot 原生（Bot 層） | OpenAI | `OPENAI_API_KEY`（預設 provider） | 原生 |
| | Anthropic Claude | `ANTHROPIC_API_KEY`＋`BOT_PROVIDER=anthropic` | 原生 |
| | Google Gemini | `GOOGLE_API_KEY`＋`BOT_PROVIDER=google` | 原生 |
| 組織 AI connection（Admin → AI providers） | xAI、Cloudflare、TrustedRouter、Privatemode AI | UI 設定 | 原生（組織連線） |
| 相容 API | 任何 OpenAI-compatible 端點：Ollama、vLLM、企業 LLM Gateway | `OPENAI_BASE_URL`＋`OPENAI_API_KEY`（Ollama 可不帶 key） | 透過相容 API |
| 訂閱方案登入 | ChatGPT plan、Claude plan | `CHATGPT_AUTH_FILE`、`CLAUDE_CODE_OAUTH_TOKEN` | 原生，但需符合供應商條款 |
| 其他私有模型 | 不說 OpenAI 協定的模型 | 在模型前面加一層 OpenAI-compatible gateway，或在自建 AG-UI Agent 內自行呼叫 | 需要額外 Adapter |

> ⚠️ 依公司政策，本手冊不列出 DeepSeek 官方 API 端點與範例（OpenBot UI 的提示文字中雖有提及）。

> 📌 **Ollama 沒有原生 provider**：官方以「Any OpenAI-compatible endpoint」支援，Desktop 的範例位址是 `http://ollama:11434/v1`。

### 7.2 設定層級

| 層級 | 誰設定 | 影響範圍 |
|---|---|---|
| 部署（`.env`／Helm `config.model.*`、`secrets.*`） | 平台管理者 | 所有 Bot 的預設模型（`BOT_PROVIDER`、`BOT_MODEL`） |
| tenant `model.yaml` | 平台管理者 | 套件內 built-in Bot 的預設模型 |
| Admin → AI providers | 組織管理者 | 允許哪些模型；「Only allowed models」會拒絕其他模型的 run（含外部 Bot 自己選的） |
| 個人 AI（`OPENBOT_PERSONAL_AI=keys` 或 `on`） | 每位同仁 | 該人的 Bot 優先使用自己的金鑰；管理員讀不到個人金鑰 |

> ⚠️ 金融業建議**不要**開啟 `OPENBOT_PERSONAL_AI`：個人金鑰繞過公司核准的模型清單與資料處理合約。

### 7.3 OpenAI

```bash
OPENAI_API_KEY=REPLACE_ME
BOT_MODEL=gpt-5.5            # 留空時 OpenBot 依 provider 目前產品線自動選「中間」那個
COPILOTKIT_OPENAI_API=       # 留空自動判斷；可強制 responses 或 chat
```

- **Endpoint**：預設 OpenAI；`OPENAI_BASE_URL` 可指向公司 gateway。
- **Model Name**：原樣傳送；模型清單來自 `GET https://api.openai.com/v1/models`。
- **注意**：`gpt-5.6` 以後、`-pro` 系列只能透過 Responses API 使用工具，gateway 必須實作 `/responses`。

### 7.4 Anthropic Claude

```bash
BOT_PROVIDER=anthropic
ANTHROPIC_API_KEY=REPLACE_ME
BOT_MODEL=claude-sonnet-5-5
ANTHROPIC_BASE_URL=          # 公司代理或 gateway 時設定
```

- **Model Name**：清單來自 `GET https://api.anthropic.com/v1/models`；思考程度取 Anthropic 自己的 `capabilities.effort`。
- **用 Claude 訂閱方案**：`CLAUDE_CODE_OAUTH_TOKEN`；是否允許在組織營運的產品中使用個人訂閱，依 Anthropic 條款，由法務確認。

### 7.5 Google Gemini

```bash
BOT_PROVIDER=google
GOOGLE_API_KEY=REPLACE_ME
BOT_MODEL=gemini-3.8-flash
GOOGLE_GENERATIVE_AI_BASE_URL=
```

> 📌 `model.yaml` 的 provider 只能是 `openai`、`anthropic`；Gemini 以環境變數 `BOT_PROVIDER=google` 設定。官方說明：`BOT_PROVIDER=google` 或未設定時，built-in Bot 會沿用 `model.yaml` 的 provider。

### 7.6 OpenAI-compatible API、Ollama、vLLM 與企業私有模型

一行 `OPENAI_BASE_URL` 會把**整個部署**（built-in Bot、managed Bot、其他 harness）一起移到該端點：

```bash
# 企業 LLM Gateway（前面掛多家供應商、統一計費與稽核）
OPENAI_BASE_URL=https://llm-gateway.corp.example.com/v1
OPENAI_API_KEY=REPLACE_ME
BOT_MODEL=openai/gpt-5.6-terra          # gateway 有命名空間時，名稱兩段都要寫
# 容器內走不同路由時（例如 host.docker.internal）
OPENAI_CONTAINER_BASE_URL=http://host.docker.internal:8000/v1
```

```bash
# vLLM（OpenAI-compatible server）在公司 GPU 主機上
OPENAI_BASE_URL=https://vllm.corp.example.com/v1
OPENAI_API_KEY=REPLACE_ME               # vLLM 啟動時以 --api-key 設定
BOT_MODEL=REPLACE_WITH_SERVED_MODEL_NAME
```

```bash
# Ollama（個人開發機）
OPENAI_BASE_URL=http://host.docker.internal:11434/v1
OPENAI_API_KEY=ollama                   # Ollama 不檢查 key，但部分 client 要求非空
BOT_MODEL=REPLACE_WITH_LOCAL_MODEL
```

> ⚠️ **工具呼叫是硬需求**：官方原文「a Bot without tool calling cannot drive its computer」。選本地模型前，先確認它在該 server 上支援 tool calling；不支援的模型只能聊天，不能操作瀏覽器或 Shell。🧪 本手冊未實測任何本地模型。

先查 gateway 公布的模型名稱，再設定：

```bash
curl -fsS -H "Authorization: Bearer $OPENAI_API_KEY" "$OPENAI_BASE_URL/models" | jq -r '.data[].id'
```

### 7.7 Agent 如何使用模型

| Bot 類型 | 模型由誰決定 |
|---|---|
| built-in Bot | 部署預設，或使用者在 composer 的模型選擇器挑選（受 AI providers 允許清單限制） |
| OpenBot 自己的 LangGraph／Claude Agent SDK harness | 同上（run 帶 `openbotModel` 時以 server 選的為準） |
| 其他框架的 harness、外部 AG-UI Bot | Bot 自己選；但「Only allowed models」仍會拒絕不在清單上的 run |

外部 Agent 若不想自己持有 provider 金鑰，可以透過 server 的 model gateway（`MODEL_GATEWAY_TOKEN`）呼叫模型。

### 7.8 Context Window、Token Cost、Rate Limit

| 主題 | OpenBot 的做法 | 企業建議 |
|---|---|---|
| Context Window | 外部 Agent 可在 `GET <endpoint>/capabilities` 以 `custom["openbot.contextWindow"]` 宣告；工具多於 12 個時，以 Skills 收斂每次 run 提供的工具 | 長文件拆段、以 MCP 工具「按行讀取」而不是整檔塞入（第 9、13 章範例一次最多 200 行） |
| Token Cost | Admin → Usage、API `/model-usage`、Token usage 相關 API | 以團隊為單位設預算；open.bot Business 方案對每月模型花費超過 $5,000 的部分加收 5% |
| Rate Limit | provider 回 429 時依 provider 處理；OpenBot API 本身有 `server.requestLimits.*`（Helm） | 在企業 gateway 統一限流 |
| 模型清單更新 | 啟動時與每 6 小時讀取一次；能力資料來自 models.dev | 不允許對外時設 `OPENBOT_MODEL_CAPABILITIES_URL=off` 或指向內部鏡像 |

> 📌 各模型的實際 context window、單價、rate limit 經常變動，**一律以供應商最新官方文件與合約為準**，本手冊不列數字。

### 7.9 模型選擇建議

| 工作 | 建議 | 理由 |
|---|---|---|
| 逆向工程、大量閱讀 | 長 context、工具呼叫穩定的中高階模型 | 需要跨檔推理與精確引用 |
| 需求整理、文件草稿 | 中階模型 | 成本與品質平衡 |
| 瀏覽器操作 | 官方 default 模型或已驗證支援工具呼叫的模型 | 工具呼叫失敗會讓 Bot 卡住 |
| 首頁路由（`ROUTER_MODEL`） | 小模型 | 只做分類 |
| 機敏資料 | 公司自架模型（vLLM）或簽有資料不保存條款的供應商 | 資料分類規範 |

### 7.10 資料安全及隱私

| 風險 | 對策 |
|---|---|
| prompt 與程式碼送往外部模型 | 依資料分類決定模型；機密等級資料只能走自架模型 |
| 個人金鑰繞過管控 | 不開 `OPENBOT_PERSONAL_AI`；Admin → AI providers 開「Only allowed models」 |
| 模型能力資料抓取 models.dev | `OPENBOT_MODEL_CAPABILITIES_URL=off` 或內部鏡像 |
| 語音轉寫、即時語音（`TRANSCRIPTION_*`、`VOICE_*`） | 不需要就不設定 |
| 金鑰外洩 | 金鑰只放 Secret／`.env`（不進 Git）；外部 Agent 透過 `MODEL_GATEWAY_TOKEN` 不直接持有 provider 金鑰 |

### AI 產出審查：模型設定

| 壞例 | 問題 |
|---|---|
| `model.yaml` 寫 `provider: ollama` | 只接受 openai／anthropic；Ollama 走 `OPENAI_BASE_URL` |
| `BOT_MODEL=llama3`，但 gateway 的名稱是 `ollama/llama3` | 名稱原樣傳送，命名空間要寫完整 |
| 「設定 `OPENAI_BASE_URL` 只影響某個 Bot」 | 它影響整個部署 |
| 選了不支援 tool calling 的本地模型 | Bot 無法操作 computer |

### 本章重點

- 原生：OpenAI、Anthropic、Google；其他一律走 OpenAI-compatible。
- `OPENAI_BASE_URL` 是部署層級的開關，會移動所有 Bot。
- 本地模型先確認 tool calling；價格與限制以供應商最新文件為準。

### 實務檢查清單

- [ ] 已列出公司核准的模型與資料分類對照。
- [ ] Admin → AI providers 已設定允許清單並開啟「Only allowed models」。
- [ ] 已決定是否關閉個人 AI、models.dev 能力資料抓取。
- [ ] gateway 的 `/models` 名稱已與 `BOT_MODEL`、`default_model` 一致。

## 第 8 章 AG-UI 與 Agent Framework 整合

### 8.1 AG-UI 是什麼

AG-UI（Agent-User Interaction Protocol，`github.com/ag-ui-protocol/ag-ui`，MIT）是一個「Agent ↔ 使用者介面」的**事件串流協定**：前端（在 OpenBot 是 CopilotKit runtime）送出一個 run 的輸入，Agent 以一連串事件回報進度、文字、工具呼叫與狀態。

| 項目 | 內容（📖 2026-12-10 查證） |
|---|---|
| 規格版本 | 1.0（`spec/1.0/schema.json`） |
| 最新 release | `release/2026-12-08`（日期型 tag，每次列出各套件版本） |
| `@ag-ui/core`（npm） | 1.0.5 |
| OpenBot 使用 | app 的 `@ag-ui/core` 1.0.2；官方 AG-UI 文件的 Clients 清單中列有 OpenBot |

### 8.2 設計目的

1. **框架中立**：LangGraph、CrewAI、ADK、Mastra… 各自有 adapter，前端只需實作一種協定。
2. **串流**：使用者看得到 Agent 正在做什麼（文字逐段、工具呼叫、步驟）。
3. **雙向工具**：工具可以由前端（或平台）執行，再把結果送回 Agent——這正是 OpenBot 能「先授權、再執行」的關鍵。

### 8.3 AG-UI Event Protocol

規格 1.0 的 31 種事件（📖 schema 原文）：

| 類別 | 事件 |
|---|---|
| 生命週期 | `RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`STEP_STARTED`、`STEP_FINISHED` |
| 文字訊息 | `TEXT_MESSAGE_START`、`TEXT_MESSAGE_CONTENT`、`TEXT_MESSAGE_END`、`TEXT_MESSAGE_CHUNK` |
| 工具呼叫 | `TOOL_CALL_START`、`TOOL_CALL_ARGS`、`TOOL_CALL_END`、`TOOL_CALL_CHUNK`、`TOOL_CALL_RESULT` |
| 狀態 | `STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT` |
| Activity | `ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA` |
| Reasoning | `REASONING_START`、`REASONING_MESSAGE_START`、`REASONING_MESSAGE_CONTENT`、`REASONING_MESSAGE_END`、`REASONING_MESSAGE_CHUNK`、`REASONING_END`、`REASONING_ENCRYPTED_VALUE` |
| Subagent | `SUBAGENT_STARTED`、`SUBAGENT_FINISHED`、`SUBAGENT_ERROR` |
| 特殊 | `RAW`、`CUSTOM` |

> 📌 1.0 已移除 `THINKING_*` 事件，改用 `REASONING_*`。看到 AI 產生的程式碼還在處理 `THINKING_TEXT_MESSAGE_CONTENT`，就是舊版資料。

### 8.4 Agent 與 Frontend 的互動：OpenBot 送給 Agent 的內容

每個 run 的 `messages` 開頭有兩則 system message（📖 `docs/agent-frameworks.md`）：

1. Bot 的角色，id 為 `standing-role:<bot id>`；
2. 可用 App 與工具的指引，id 為 `granted-tools:<bot id>`（有授權時）。

Automatic Learning 有 Skill 時，會有第三則 `openbot:learned-skills`，並多出兩個工具 `copilotkit_load_skill`、`copilotkit_read_skill_file`。

工具在 `tools` 中；**Agent 呼叫工具後就結束這個 run，由 OpenBot 執行，下一個 run 帶回結果**。若 run 只以文字結束、但明顯還有能自己做的步驟，OpenBot 最多會再送兩次「還沒完成」的訊息（不存進對話）。

**run guidance（建議）**：Agent 在 `GET <endpoint>/capabilities` 宣告 `custom["openbot.runGuidance"] = {"version": 1}`，OpenBot 就改以 AG-UI context `OpenBot standing role`、`OpenBot granted tools guidance` 傳送角色與工具指引，不再用 system message。官方要求這條路徑必須是「受信任」的：以 key 驗證，或只有 OpenBot 連得到並設 `AG_UI_TRUSTED_INGRESS=true` 的 listener。**同一台機器或私有位址不算受信任**（反向代理會讓外部流量看起來像本機）。

**context window**：OpenBot 預設在輸入達 100,000 tokens 時開始把舊工具結果清成短註記（Agent 可用 `recall_earlier_results` 讀回）；宣告 `custom["openbot.contextWindow"] = {"tokens": 1000000}` 可讓它更晚才清。

### 8.5 AG-UI Endpoint 與 Agent Registration

| 方式 | 做法 |
|---|---|
| UI | New Bot → **Connect a custom agent** → 選框架（例如 **LangChain**）或 **An agent you already run** → 填 endpoint 與 **Key**（`Bearer <token>`） |
| API | `POST /api/v2/organizations/{organizationId}/bots`，帶 `harness`、`endpoint`、`auth`；先用 `POST /bots/test-connection` 測試 |
| tenant package | `type: remote-ag-ui`、`endpoint: ${MY_AGENT_URL:-}`（第 12 章） |
| 私有位址 | 把主機加入 `AGENT_ENDPOINT_ALLOWED_HOSTS` |

### 8.6 Agent Execution、Event Streaming、Tool Call、State、Error Handling

| 主題 | 實務要點 |
|---|---|
| Execution | 每個 POST 是一個 run；ag-ui-langgraph 每個請求都 clone 一份 agent，彼此隔離 |
| Streaming | SSE（`text/event-stream`）。✅ 實測：模型**不串流**時，最終答案只出現在 `MESSAGES_SNAPSHOT`，不會有 `TEXT_MESSAGE_*` 事件 |
| Tool Call | OpenBot 的工具由 OpenBot 執行；Agent 自己的工具（例如第 8.8 節的 `read_lines`）在 Agent 內執行，會以 `TOOL_CALL_RESULT` 回報 |
| State | `STATE_SNAPSHOT`／`STATE_DELTA`；OpenBot 以自己的資料庫與 Intelligence 為對話狀態的依據，Agent 端 checkpointer 只在單一 run 內有效 |
| Error | 回 `RUN_ERROR`；驗證失敗直接回 HTTP 401（✅ 實測） |

### 8.7 框架整合一覽

依官方 `docs/agent-frameworks.md`，各框架分兩類：

| 類別 | 框架 | 說明 |
|---|---|---|
| **不需修改** | OpenAI Agents SDK、Microsoft Agent Framework、AG2、LlamaIndex、Cloudflare Agents、Spring AI | 原樣就會把兩則 system message 交給模型 |
| **需加幾行程式** | LangGraph、Pydantic AI、Mastra、CrewAI、Claude Agent SDK、Agno、AWS Strands、CopilotKit BuiltInAgent、A2A middleware | adapter 會丟掉 system message；不加的話 Bot 能連線、能呼叫工具，但**不會遵守角色** |
| 未列出 | Google ADK、Langroid、Antigravity | OpenBot 有官方 harness（`agent-adk` 等）；是否需補程式 ⚠️ 待官方文件確認，建議直接以官方 `agent-*` 目錄為範本 |

以下程式片段皆引用自官方文件（📖；官方註明每段都對 OpenBot 做過端對端測試）。本手冊**只實測了 LangGraph**（8.8 節）。

#### LangGraph

- **介紹**：以圖（節點、邊）描述 Agent 流程的框架，Python 最新穩定版 1.3.1（2026-12-10）。
- **適用情境**：需要明確步驟、條件分支、可重跑的領域 Agent（逆向分析、升級盤點）。
- **架構關係**：OpenBot 新 Bot 的預設引擎就是 TypeScript LangGraph；Python 版以 `ag-ui-langgraph` 接入。
- **OpenBot 整合**：New Bot 選 **LangChain**（API：`"harness": "langgraph"`）。
- **AG-UI 設定**：`ag-ui-langgraph` 0.1.0 以上用 `create_langgraph_agent`＋`add_langgraph_fastapi_endpoint`，自動宣告 run guidance；並以 `AG_UI_GUIDANCE_TOKEN`（Bot 的 Key 填 `Bearer <token>`）建立受信任路徑。
- **完整案例**：8.8 節。

#### CrewAI

- **介紹**：多 Agent 協作框架（最新穩定版 1.15.51；OpenBot 範例用 1.15.49）。
- **適用情境**：固定角色分工的工作流程（研究員＋撰寫者＋審稿者）。
- **整合方式**：New Bot 選 **CrewAI**。`ag-ui-crewai` 會丟掉 run 的第一則 system message（也就是角色），官方解法是在 route 前插入一則空的 system message 讓它丟：

```python
import json

from ag_ui_crewai.endpoint import add_crewai_flow_fastapi_endpoint
from fastapi import APIRouter, Request
from fastapi.routing import APIRoute


class KeepTheBotsRole(APIRoute):
    def get_route_handler(self):
        handle = super().get_route_handler()

        async def handler(request: Request):
            run = json.loads(await request.body())
            run["messages"].insert(0, {"id": "dropped", "role": "system", "content": ""})
            request._body = json.dumps(run).encode()
            return await handle(request)

        return handler


router = APIRouter(route_class=KeepTheBotsRole)
add_crewai_flow_fastapi_endpoint(app=router, flow=AgenticChatFlow(), path="/agentic_chat")
app.include_router(router)
```

- **實際案例**：「Release 資訊整理」Crew：研究員讀 Release Notes、撰寫者整理成中文摘要，接進 OpenBot 後以 Routine 每週執行（第 16 章）。

#### Google ADK

- **介紹**：Google 的 Agent Development Kit（Python 最新穩定版 2.16.1；OpenBot 範例 google-adk 2.16.0＋ag-ui-adk 0.15.1）。
- **適用情境**：已採用 Google Cloud／Gemini 的團隊。
- **整合方式**：New Bot 選 **Google ADK**（harness `google-adk`，映像 `openbot-agent-adk`，埠 4208）。
- **程式碼**：以 OpenBot Repository 的 `agent-adk/` 為範本；角色是否完整傳到模型 ⚠️ 待官方文件確認，接入後用 8.9 節的方法驗證。

#### Pydantic AI

- **介紹**：以型別安全為核心的 Python Agent 框架（最新穩定版 2.80.0）。
- **整合方式**：New Bot 選 **Pydantic AI**；`AGUIAdapter` 預設會移除 client 的 system message，要加 `manage_system_prompt="client"`：

```python
async def run_agentic_chat(request: Request) -> Response:
    return await AGUIAdapter.dispatch_request(
        request,
        agent=agentic_chat.agent,
        manage_system_prompt="client",   # 讓 OpenBot 的角色與工具指引進到模型
    )
```

- **注意**：`"client"` 模式下 adapter 不會加你的 `system_prompt`，自己的指示請放 `instructions`。

#### Claude Agent SDK

- **介紹**：Anthropic 的 Agent SDK（Python 最新 0.2.190；OpenBot 範例 0.2.182＋ag-ui-claude-sdk 0.1.5）。
- **整合方式**：New Bot 選 **Claude Agent SDK**。`ag-ui-claude-sdk` 只把 run 的最後一則訊息送給 Claude，官方提供 `SystemMessagesAdapter`（繼承 `ClaudeAgentAdapter`，把 system messages 寫成檔案當 system prompt，並加 `--system-prompt-snapshot off`），完整程式見 `docs/agent-frameworks.md`「Claude Agent SDK」節。
- **注意**：prompt 改用檔案，是因為 Linux 單一參數上限 128 KB、Windows 命令列約 32 KB。

#### Mastra

- **介紹**：TypeScript Agent 框架（最新 `@mastra/core` 1.89.0；Repository 的 `ee/` 目錄另有 EE license，引入前確認授權）。
- **整合方式**：`@ag-ui/mastra` 2.1.0 以上：在 agent 的 `inputProcessors` 加 `mastraRunGuidanceProcessor`，並以 `withMastraRunGuidanceAuthority`、`registerMastraRunGuidanceCapabilities(agentId)` 掛在已驗證的路由後面；New Bot 選 **Mastra**。舊版改把 system message 轉成 developer message：

```ts
const messages = input.messages.map((message) =>
  message.role === "system" ? { ...message, role: "developer" as const } : message,
);
const run = agent.clone().run({ ...input, messages });
```

#### Agno

- **整合方式**：New Bot 選 **Agno**。Agno 的 AG-UI 介面只交給 agent 最新的 user message，官方解法是以 HTTP middleware 保存 system messages，再把它們加進 `agent.instructions`（函式形式）。完整程式見官方文件「Agno」節。

#### AWS Strands

- **介紹**：AWS 開源的 Agent SDK（Python 最新 1.69.0，與 OpenBot 範例同版）。GitHub Repository 已由 `strands-agents/sdk-python` 改名為 `strands-agents/harness-sdk`（舊網址會轉址；2026-12-10 查證），同一個 Repository 另有 Strands Harness（OpenBot 的 `strands-harness` 範例用 0.7.0）。
- **整合方式**：New Bot 選 **AWS Strands**。`ag-ui-strands` 不傳 system messages，官方解法是以 `invocation_state_provider` 把它們交給 `BeforeInvocationEvent` hook，在 run 開始時重建 system prompt。完整程式見官方文件「AWS Strands」節。

#### Microsoft Agent Framework

- **介紹**：Microsoft 的 Agent 框架（Python 1.27.0、.NET 1.29.0；OpenBot 範例 agent-framework-core 1.26.0）。
- **整合方式**：New Bot 選 **Microsoft Agent Framework**；官方列為「不需修改」。適合以 .NET 為主的團隊另外以 AG-UI 對接（🧪 .NET 版未在 OpenBot 範例中）。

#### 其他

| 框架 | 整合 |
|---|---|
| OpenAI Agents SDK | 不需修改（harness `openai-agents-sdk`，`webCreate: false`：不在網頁 New Bot 中建立） |
| AG2、LlamaIndex | 不需修改 |
| A2A Agents | 經 `@ag-ui/a2a-middleware`；需把 system messages 併入 middleware 的 `instructions`（官方文件「A2A agents」節） |
| Spring AI、Cloudflare Agents | 不需修改（官方列出，但 OpenBot 未附範例） |

### 8.8 完整案例：LangGraph Legacy Analyzer 接入 OpenBot

**目標**：建立一個只能讀舊系統原始碼的 LangGraph Agent，所有結論都附「檔案:行號」證據，再以 AG-UI 接進 OpenBot，成為第 13 章的 `legacy-analyzer` Bot。

**驗證狀態**：✅ 以「預先寫好回應的假模型」跑完整 AG-UI run（8 項測試通過）；✅ Podman 建置映像、以 uid 10001 執行、掛載唯讀原始碼後探測 `/health`、`/healthz`、401、`/capabilities`；🧪 未接真實 LLM、未接上 OpenBot。

#### 步驟 1：Agent 程式

📄 `agent-legacy/app.py`

```python
"""Legacy Analyzer：給 OpenBot 使用的 LangGraph AG-UI Agent（唯讀原始碼分析）。

OpenBot 以 AG-UI 呼叫這個服務（Bot 類型 remote-ag-ui，或 New Bot → Connect a custom agent → LangChain）。
- 只提供唯讀工具，且只能讀 LEGACY_REPO_ROOT 底下的檔案
- 讀檔結果一律帶行號，讓模型能引用「檔案:行號」作為證據
- 以 Authorization: Bearer <AG_UI_GUIDANCE_TOKEN> 驗證呼叫者（填在 OpenBot Bot 的 Key 欄位）

啟動：uvicorn app:app --host 0.0.0.0 --port 8000
環境變數：LEGACY_REPO_ROOT、AG_UI_GUIDANCE_TOKEN、LEGACY_AGENT_MODEL（例如 anthropic:claude-sonnet-5-5）
"""
from __future__ import annotations

import hmac
import os
import re
from pathlib import Path

from ag_ui_langgraph import add_langgraph_fastapi_endpoint, create_langgraph_agent
from fastapi import FastAPI, HTTPException, Request
from langchain_core.tools import tool

REPO_ROOT = Path(os.environ.get("LEGACY_REPO_ROOT", "/workspace/legacy")).resolve()
MAX_LINES = 200          # 單次最多讀 200 行，避免把整個檔案塞進 context
MAX_MATCHES = 50         # 搜尋結果上限
TEXT_SUFFIXES = {".java", ".jsp", ".xml", ".properties", ".sql", ".vb", ".cs", ".aspx", ".js", ".ts",
                 ".yaml", ".yml", ".sh", ".bat", ".cbl", ".txt", ".md", ".gradle"}
DENIED_NAMES = re.compile(r"(^\.env|\.pem$|\.key$|\.p12$|\.jks$|\.pfx$|id_rsa)", re.IGNORECASE)

SYSTEM_PROMPT = """你是舊系統逆向分析助理，只能使用提供的唯讀工具。
規則：
1. 每個結論都要附證據：檔案路徑:起始行-結束行，並標示信心程度（高／中／低）。
2. 工具沒有讀到的內容，一律寫「未找到依據」，不可推測業務規則。
3. 不提出修改程式碼的指令；需要寫入或執行時，請使用者改用其他 Bot。"""


def _safe_path(relative: str) -> Path:
    """把相對路徑轉成 REPO_ROOT 內的絕對路徑；跳出根目錄或敏感檔案一律拒絕。"""
    target = (REPO_ROOT / relative).resolve()
    if target != REPO_ROOT and REPO_ROOT not in target.parents:
        raise ValueError(f"path outside repository root: {relative}")
    if DENIED_NAMES.search(target.name):
        raise ValueError(f"file type is not allowed: {target.name}")
    return target


@tool
def list_files(directory: str = ".", suffix: str = "") -> str:
    """列出目錄下的原始碼檔案（相對路徑），可用 suffix 過濾，例如 .java。"""
    try:
        base = _safe_path(directory)
    except ValueError as e:
        return f"ERROR: {e}"
    files = sorted(p.relative_to(REPO_ROOT).as_posix() for p in base.rglob("*")
                   if p.is_file() and p.suffix.lower() in TEXT_SUFFIXES
                   and (not suffix or p.suffix.lower() == suffix.lower())
                   and not DENIED_NAMES.search(p.name))
    return "\n".join(files[:500]) or "(no files)"


@tool
def read_lines(path: str, start: int = 1, end: int = 80) -> str:
    """讀取檔案的指定行（含行號）。一次最多 200 行。"""
    try:
        target = _safe_path(path)
    except ValueError as e:
        return f"ERROR: {e}"
    if not target.is_file():
        return f"ERROR: not found: {path}"
    lines = target.read_text(encoding="utf-8", errors="replace").splitlines()
    start = max(1, start)
    end = min(len(lines), end, start + MAX_LINES - 1)
    rel = target.relative_to(REPO_ROOT).as_posix()
    return "\n".join(f"{rel}:{n}: {lines[n - 1]}" for n in range(start, end + 1)) or "(empty)"


@tool
def search_code(pattern: str, suffix: str = "") -> str:
    """以正規表示式搜尋原始碼，回傳「檔案:行號: 內容」，最多 50 筆。"""
    try:
        rx = re.compile(pattern)
    except re.error as e:
        return f"ERROR: invalid pattern: {e}"
    hits: list[str] = []
    for p in sorted(REPO_ROOT.rglob("*")):
        if not p.is_file() or p.suffix.lower() not in TEXT_SUFFIXES or DENIED_NAMES.search(p.name):
            continue
        if suffix and p.suffix.lower() != suffix.lower():
            continue
        for n, line in enumerate(p.read_text(encoding="utf-8", errors="replace").splitlines(), 1):
            if rx.search(line):
                hits.append(f"{p.relative_to(REPO_ROOT).as_posix()}:{n}: {line.strip()}")
                if len(hits) >= MAX_MATCHES:
                    return "\n".join(hits) + "\n(truncated)"
    return "\n".join(hits) or "(no matches)"


def build_model():
    """預設依 LEGACY_AGENT_MODEL 建立模型；測試時以 app.state.model_factory 注入假模型。"""
    from langchain.chat_models import init_chat_model
    return init_chat_model(os.environ.get("LEGACY_AGENT_MODEL", "anthropic:claude-sonnet-5-5"))


def authorize(request: Request) -> bool:
    """只接受帶正確 Bearer token 的請求；未設定 token 時拒絕所有請求（fail closed）。"""
    expected = os.environ.get("AG_UI_GUIDANCE_TOKEN", "")
    given = request.headers.get("authorization", "")
    if not expected or not hmac.compare_digest(given.encode(), f"Bearer {expected}".encode()):
        raise HTTPException(status_code=401, detail="unauthorized")
    return True


def create_app(model=None) -> FastAPI:
    app = FastAPI(title="legacy-analyzer")
    agent = create_langgraph_agent(
        name="legacy-analyzer",
        model=model or build_model(),
        tools=[list_files, read_lines, search_code],
        system_prompt=SYSTEM_PROMPT,
    )
    add_langgraph_fastapi_endpoint(app, agent, path="/", authorize_guidance=authorize)

    @app.get("/healthz")
    def healthz() -> dict:
        return {"ok": REPO_ROOT.is_dir()}

    return app


# uvicorn app:app 使用；測試會改呼叫 create_app(fake_model)
app = create_app() if os.environ.get("LEGACY_AGENT_LAZY") != "1" else None
```

設計重點：

| 設計 | 理由 |
|---|---|
| `_safe_path` 解析後必須仍在 `REPO_ROOT` 內 | 防止 `../../etc/passwd` 路徑穿越 |
| 拒絕 `.env`、`.pem`、`id_rsa` 等 | 不讓模型讀到秘密 |
| 每行帶「路徑:行號:」 | 讓模型能引用證據，也讓第 13 章的核對工具能驗證 |
| 一次最多 200 行 | 控制 context 用量 |
| `authorize` 未設 token 時拒絕一切 | fail-closed |
| `create_langgraph_agent` | 0.1.0 起會自動宣告 `openbot.runGuidance` |

#### 步驟 2：測試（不需要 LLM）

📄 `agent-legacy/test_app.py`

```python
"""legacy-analyzer 的測試：不需要 LLM，以「預先寫好回應的假模型」跑一次完整 AG-UI run。

用法：LEGACY_REPO_ROOT=<legacy-sample 路徑> AG_UI_GUIDANCE_TOKEN=test-token python -m pytest -q test_app.py
"""
from __future__ import annotations

import json
import os

os.environ["LEGACY_AGENT_LAZY"] = "1"  # 匯入 app.py 時不要建立真模型

import pytest
from fastapi.testclient import TestClient
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.messages import AIMessage, AIMessageChunk
from langchain_core.outputs import ChatGeneration, ChatGenerationChunk, ChatResult

import app as legacy

TOKEN = os.environ.get("AG_UI_GUIDANCE_TOKEN", "test-token")
os.environ["AG_UI_GUIDANCE_TOKEN"] = TOKEN


class ScriptedModel(BaseChatModel):
    """依序回傳預先寫好的訊息；bind_tools 直接回傳自己（假模型不需要工具定義）。"""

    replies: list

    @property
    def _llm_type(self) -> str:
        return "scripted"

    def _generate(self, messages, stop=None, run_manager=None, **kwargs) -> ChatResult:
        return ChatResult(generations=[ChatGeneration(message=self.replies.pop(0))])

    def _stream(self, messages, stop=None, run_manager=None, **kwargs):
        # 真實模型會串流輸出；不串流時 AG-UI 只送 MESSAGES_SNAPSHOT，不會有 TEXT_MESSAGE_* 事件
        msg = self.replies.pop(0)
        chunks = [{"name": c["name"], "args": json.dumps(c["args"]), "id": c["id"], "index": i}
                  for i, c in enumerate(msg.tool_calls)]
        yield ChatGenerationChunk(message=AIMessageChunk(content=msg.content, tool_call_chunks=chunks))

    def bind_tools(self, tools, **kwargs):
        return self


def scripted_app():
    model = ScriptedModel(replies=([
        AIMessage(content="", tool_calls=[{
            "id": "call-1", "name": "read_lines",
            "args": {"path": "src/main/java/com/example/order/OrderDao.java", "start": 11, "end": 21},
        }]),
        AIMessage(content="VIP 折扣規則：等級 V 打 95 折，金額超過 100000 再減 1000。"
                          "證據：src/main/java/com/example/order/OrderDao.java:12-20（信心：高）"),
    ]))
    return TestClient(legacy.create_app(model))


def run_input(text: str) -> dict:
    return {
        "threadId": "t-1", "runId": "r-1", "state": {},
        "messages": [{"id": "m-1", "role": "user", "content": text}],
        "tools": [], "context": [], "forwardedProps": {},
    }


def events_of(body: str) -> list[dict]:
    return [json.loads(line[5:]) for line in body.splitlines() if line.startswith("data:")]


def test_rejects_missing_token():
    client = scripted_app()
    r = client.post("/", json=run_input("hi"))
    assert r.status_code == 401


def test_rejects_wrong_token():
    client = scripted_app()
    r = client.post("/", json=run_input("hi"), headers={"Authorization": "Bearer wrong"})
    assert r.status_code == 401


def test_full_ag_ui_run_reads_evidence():
    client = scripted_app()
    r = client.post("/", json=run_input("找出 VIP 折扣規則"),
                    headers={"Authorization": f"Bearer {TOKEN}", "Accept": "text/event-stream"})
    assert r.status_code == 200
    events = events_of(r.text)
    types = [e["type"] for e in events]
    assert types[0] == "RUN_STARTED"
    assert types[-1] == "RUN_FINISHED"
    assert "TOOL_CALL_START" in types
    assert "TOOL_CALL_RESULT" in types
    assert "TEXT_MESSAGE_CONTENT" in types
    result = next(e for e in events if e["type"] == "TOOL_CALL_RESULT")["content"]
    assert 'OrderDao.java:13:         if ("V".equals(level)) {' in result
    text = "".join(e.get("delta", "") for e in events if e["type"] == "TEXT_MESSAGE_CONTENT")
    assert "OrderDao.java:12-20" in text


def test_tools_refuse_paths_outside_root():
    assert legacy.read_lines.invoke({"path": "../../etc/passwd"}).startswith("ERROR: path outside")
    assert legacy.list_files.invoke({"directory": ".."}).startswith("ERROR: path outside")


def test_tools_refuse_secret_files(tmp_path, monkeypatch):
    (tmp_path / ".env").write_text("DB_PASSWORD=not-a-real-secret", encoding="utf-8")
    monkeypatch.setattr(legacy, "REPO_ROOT", tmp_path.resolve())
    assert legacy.read_lines.invoke({"path": ".env"}).startswith("ERROR: file type is not allowed")
    assert ".env" not in legacy.list_files.invoke({})


def test_search_returns_file_and_line():
    out = legacy.search_code.invoke({"pattern": r"executeQuery\(", "suffix": ".java"})
    assert "src/main/java/com/example/order/OrderDao.java:27:" in out


@pytest.mark.parametrize("path", ["/health", "/healthz"])
def test_health_endpoints(path):
    assert scripted_app().get(path).status_code == 200
```

```bash
cd agent-legacy
python -m venv .venv && . .venv/bin/activate        # Windows：.venv\Scripts\activate
pip install -r requirements.txt
LEGACY_REPO_ROOT=../legacy-sample AG_UI_GUIDANCE_TOKEN=test-token python -m pytest -q
```

✅ 實測輸出：

```text
........                                                                 [100%]
8 passed in 3.31s
```

#### 步驟 3：相依套件與映像

📄 `agent-legacy/requirements.txt`

```text
# 已在本手冊實測（2026-12-10，Python 3.12）的版本；升級前先跑 pytest
ag-ui-langgraph==0.1.0
langgraph==1.3.1
langchain==1.5.3
fastapi==0.166.0
uvicorn==0.56.0
# 接真模型時才需要（本手冊未接 LLM 實測，標 🧪）
langchain-anthropic==1.9.0
# 測試
pytest==9.2.0
httpx==0.29.0
```

📄 `agent-legacy/Dockerfile`

```dockerfile
# 與 OpenBot 內建 Python agent 相同的基底（python:3.12-slim + uvicorn）
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
# 以非 root 身分執行；原始碼以唯讀方式掛載到 /workspace/legacy
RUN useradd --uid 10001 --no-create-home agent
USER 10001
ENV LEGACY_REPO_ROOT=/workspace/legacy
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

```bash
podman build -t legacy-analyzer:1.0 agent-legacy        # Docker 指令相同
podman run -d --name legacy-analyzer -p 127.0.0.1:18000:8000 \
  -v "$PWD/legacy-sample":/workspace/legacy:ro \
  -e AG_UI_GUIDANCE_TOKEN=REPLACE_ME -e ANTHROPIC_API_KEY=REPLACE_ME \
  legacy-analyzer:1.0
curl -s http://127.0.0.1:18000/health
curl -s -H "Authorization: Bearer REPLACE_ME" http://127.0.0.1:18000/capabilities
```

✅ 實測輸出（token 以 `test-token` 測試、模型金鑰為假值）：

```text
{"status":"ok","agent":{"name":"legacy-analyzer"}}
{"identity":{"type":"langgraph"},"humanInTheLoop":{"supported":true,"interrupts":true,"approveWithEdits":true},"state":{"snapshots":true,"deltas":false,"persistentState":true},"transport":{"streaming":true},"custom":{"openbot.runGuidance":{"version":1}}}
```

沒帶 token 的 POST 回 `HTTP/1.1 401 Unauthorized`（✅）。

#### 步驟 4：接進 OpenBot（🧪）

1. 把 Agent 部署在只有 OpenBot server 連得到的位址（例如 `https://agent-legacy.corp.example.com`，或 K8s 內部 Service）。
2. 私有位址：`AGENT_ENDPOINT_ALLOWED_HOSTS=agent-legacy.corp.example.com`。
3. New Bot → **Connect a custom agent** → **LangChain** → endpoint 填上述位址，**Key** 填 `Bearer <AG_UI_GUIDANCE_TOKEN 的值>`；或在 tenant package 設 `LEGACY_AGENT_AG_UI_URL`（第 12 章）。
4. 在 Bot 設定勾選 **Isolated**；grants 不給任何寫入類 action。
5. 用 8.9 節的方法確認角色有送到模型。

### 8.9 怎麼驗證「角色真的送到模型」

官方提醒：adapter 丟掉 system message 時，Bot 仍會連線、回答、呼叫工具，**只是不遵守角色**——這種錯誤不會報錯。驗證方法：

1. 在 Bot 的角色中加一句可觀察的規則，例如「每次回答的第一行寫『【Legacy Analyzer】』」。
2. 開新對話問一個簡單問題；再呼叫一次工具後問第二個問題。
3. 兩次回答都有該字樣才算通過；修改角色後重開對話再測一次。

### AI 產出審查：AI 產生的 AG-UI 整合程式

| 檢查項 | 壞例 | 怎麼抓 |
|---|---|---|
| 是否驗證呼叫者 | endpoint 沒有任何驗證，或只檢查「來源 IP 是本機」 | `curl -X POST` 不帶 token 必須回 401 |
| 是否處理 system message | 直接用 adapter 預設值 | 8.9 節的角色測試 |
| 事件名稱是否過時 | 處理 `THINKING_*` | 對照 8.3 的 1.0 事件表 |
| 工具是否有範圍限制 | `open(path).read()` 直接讀任意路徑 | 測 `../../etc/passwd` 必須被拒 |
| 套件版本 | `ag-ui-langgraph==0.0.45` 卻期待 run guidance | run guidance 需 0.1.0+ |

### 本章重點

- AG-UI 把「Agent 怎麼想」和「平台怎麼管」分開；工具由 OpenBot 執行，所以治理有效。
- 多數 adapter 會丟掉 OpenBot 的角色訊息，要依官方片段補上，並用可觀察的規則驗證。
- 外部 Agent 一定要驗證呼叫者，且只開放給 OpenBot。

### 實務檢查清單

- [ ] 外部 Agent 已實作 Bearer token 驗證（fail-closed），並通過 401 測試。
- [ ] 已依框架套用官方 system message 修正，並完成 8.9 驗證。
- [ ] `/capabilities` 已宣告 `openbot.runGuidance`（或確認改走 system message）。
- [ ] Agent 的工具都有範圍限制與秘密檔案排除。
- [ ] 映像以非 root 執行，原始碼以唯讀掛載。

## 第 9 章 MCP 工具整合

### 9.1 MCP 架構

MCP（Model Context Protocol，`github.com/modelcontextprotocol`）讓 AI 應用以統一方式使用外部工具與資料。2026-12-10 查證的最新規格是 **2026-07-28**（📖 modelcontextprotocol.io）：

| 概念 | 說明（2026-07-28 版） |
|---|---|
| 基礎 | JSON-RPC 2.0；**無狀態**：移除 `initialize` 握手與 `Mcp-Session-Id`，新增必須實作的 `server/discover` |
| MCP Client | 代表 AI 應用連線的一方。在 OpenBot，server 是 client（使用 `@modelcontextprotocol/client` v2） |
| MCP Server | 提供工具與資料的一方（第 9.5 節自建一個） |
| Tools | 可被呼叫的動作，有 input schema 與 annotations（例如 `readOnlyHint`） |
| Resources | 可讀取的資料（檔案、紀錄） |
| Prompts | 伺服器提供的提示範本 |
| Transport | **stdio**、**Streamable HTTP**；HTTP+SSE 已列為 Deprecated |
| 已淘汰 | Roots、Sampling、Logging、Dynamic Client Registration（RFC 7591）列為 Deprecated，至少 12 個月淘汰期 |
| 官方 SDK | TypeScript：v2 分拆套件 `@modelcontextprotocol/server`／`client` 2.5.0；舊單一套件 `@modelcontextprotocol/sdk` 1.32.2（MIT）。Python：`mcp` 2.3.0 |

### 9.2 Authentication 與 Authorization

MCP 的授權規格採 OAuth 2.1：MCP Server 是 resource server，必須提供 RFC 9728 Protected Resource Metadata；client 必須帶 RFC 8707 的 `resource` 參數、使用 PKCE；token 不得放在 query string、不得轉傳給上游（no token passthrough）。stdio 伺服器不走這套，而是從環境取得憑證。

OpenBot 加入一個 MCP Server 時（📖 `docs/plugins/mcp-by-url.md`），先**不帶任何憑證**詢問它：

| 伺服器的回應 | OpenBot 的處理 |
|---|---|
| 正常的 MCP 回應 | 直接加入並列出工具 |
| `401`／`403` 帶 OAuth challenge | 走 RFC 9728 → RFC 8414／OIDC discovery，**每個人用自己的帳號登入**，每次呼叫用該人的 token；PKCE S256、RFC 8707、RFC 9207 `iss` 檢查 |
| `401`／`403` 沒有登入流程 | 改問 key；這把 key 是伺服器自己的、所有 Bot 共用，**team edition 只有管理員能提供**；預設以 `Authorization: Bearer` 送出，可用 **Key header** 改成例如 `x-api-key` |

每人的 OAuth token 以 `mcp_user_token` 加密存在 Vault，快到期時自動 refresh。

### 9.3 Tool Permission 與 MCP Security

| 控制點 | 位置 | 作用 |
|---|---|---|
| 位址下限 | 內建 | 只接受 https；不接受 IP、`localhost`、內部字尾（如 `.internal`）、雲端 metadata 主機、URL 內帶帳密；不跟隨 redirect；metadata 指向其他位址或 issuer 時拒絕 |
| MCP allowlist | **Admin → Apps → Connectors → Only approved connectors** | 只有管理員核准過的位址才能加入（**Approve a connector by its address**）；**開啟當下會自動核准所有已加入的 App**，開啟後要逐一檢視並關掉不要的 |
| Apps 開放與否 | **Admin → Apps** 的 **Giving apps** | 預設 open：任何人都能替整個組織加入 App |
| Bot grants | Bot 的工具授權 | 每個 Bot 只拿到被授權的 action |
| Boundaries | `context.mcp.server`、`mcp.tool`、`mcp.effect` | 依伺服器、工具、讀寫屬性 forbid |
| Approvals | 動作種類 | 寄送、刪除、分享等先問人 |
| 未知工具 | 內建 | **未知工具與自訂 server 的工具一律視為 write** |

> ⚠️ **企業內網 MCP 的限制**：自訂 MCP 位址必須是 https 且不是內部字尾。`.internal` 已確認會被拒絕；其他字尾（例如 `.local`、`.corp`、`.lan`）的確切清單 ⚠️ 待官方文件確認。實務做法：使用公司正式網域的 DNS 名稱（例如 `mcp-legacy.corp.example.com`）、由公司 CA 或公開 CA 簽發憑證，PoC 第一週就實測能否加入。`OPENBOT_ALLOW_LOOPBACK_MCP=1` 只允許 `127.0.0.1`／`[::1]`，**只供開發與測試**。另外，OpenBot server 是否信任公司內部 CA 憑證 ⚠️ 待官方文件確認（🧪）。

### 9.4 OpenBot 內建與第三方整合

| 整合 | 方式 | 身分 | 讀寫 | 備註 |
|---|---|---|---|---|
| Google Drive | 內建 connector（REST API，`drive.readonly`） | 每人自己的 Google 帳號 | 唯讀 | **已不在目錄中列出**，新安裝改從 Composio／Arcade 目錄找 Google Drive；已加入的安裝繼續可用 |
| Notion | 內建 connector，使用 Notion 託管的 MCP（`mcp.notion.com`） | 每人自己的 Notion 帳號 | 讀＋寫 | 管理員在 `/admin/plugins/notion` 按 Connect，每人在 `/connections` 同意 |
| Exa、Firecrawl、Parallel | 網路研究 provider | 部署 | 讀 | **首次啟動即開**，查詢送往第三方 |
| Composio | broker（數百個 SaaS） | 每人（Personal）或部署（Shared） | 依 app | `COMPOSIO_API_KEY` 只能用環境變數設定；vendor 端 scope 為 Composio 預設 |
| Arcade | broker | 每人 | 依 app | 每個 provider 需要自己的 OAuth app；官方文件標示部分行為為「unproven」 |
| 自行開發的 MCP Server | Add custom MCP | 依伺服器（key 或 OAuth） | 一律視為 write | 9.5 節 |
| 企業內部 MCP Server | Add custom MCP＋allowlist | 建議 OAuth（每人身分） | 依工具 | 需符合位址下限 |

### 9.5 實作案例一：自建「唯讀原始碼」MCP Server（✅ 已實測）

**情境**：逆向分析時，Bot 需要讀舊系統原始碼，但不能拿到整個 Repository，也不能寫入。

**驗證狀態**：✅ `tsc --noEmit` 通過（TypeScript 7.0.2）；✅ 以官方 SDK Client 實際連線，6 項測試通過（401、錯誤 key、唯讀標註、行號、路徑穿越、搜尋）；🧪 未接上 OpenBot。

📄 `mcp-legacy-repo/server.ts`

```typescript
// legacy-repo：企業內部「唯讀原始碼」MCP Server（Streamable HTTP，stateless）
//
// OpenBot 以 Admin → Apps → Add custom MCP 加入：伺服器沒帶 key 時回 401，OpenBot 會改問 key，
// 之後每次呼叫都帶 Authorization: Bearer <key>（key 存在 OpenBot vault）。
// 環境變數：REPO_ROOT（唯讀原始碼目錄）、MCP_API_KEY（必填，未設定時拒絕所有請求）、PORT（預設 8080）
// 正式環境請放在 HTTPS 反向代理之後：OpenBot 只接受 https、非 IP、非 localhost 的位址。
import { createServer, type IncomingMessage, type ServerResponse } from 'node:http';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join, relative, resolve, sep } from 'node:path';
import { timingSafeEqual } from 'node:crypto';
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js';
import { z } from 'zod';

const ROOT = resolve(process.env.REPO_ROOT ?? '/srv/legacy');
const MAX_LINES = 200;
const DENIED = /(^\.env|\.pem$|\.key$|\.p12$|\.jks$|\.pfx$|id_rsa)/i;

/** 只允許 ROOT 底下、非敏感檔案的路徑 */
export function safePath(rel: string): string {
  const target = resolve(ROOT, rel);
  if (target !== ROOT && !target.startsWith(ROOT + sep)) throw new Error(`path outside repository root: ${rel}`);
  if (DENIED.test(target.split(sep).pop() ?? '')) throw new Error('file type is not allowed');
  return target;
}

function walk(dir: string, out: string[] = []): string[] {
  for (const name of readdirSync(dir)) {
    const p = join(dir, name);
    if (statSync(p).isDirectory()) walk(p, out);
    else if (!DENIED.test(name)) out.push(p);
  }
  return out;
}

const text = (t: string) => ({ content: [{ type: 'text' as const, text: t }] });

function buildServer(): McpServer {
  const server = new McpServer({ name: 'legacy-repo', version: '1.0.0' });

  server.registerTool('read_file', {
    title: 'Read file lines',
    description: '讀取原始碼檔案的指定行，每行前面加上「路徑:行號:」，一次最多 200 行。',
    inputSchema: { path: z.string(), start: z.number().int().min(1).default(1), end: z.number().int().min(1).default(80) },
    annotations: { readOnlyHint: true, openWorldHint: false },
  }, async ({ path, start, end }) => {
    try {
      const file = safePath(path);
      const lines = readFileSync(file, 'utf8').split(/\r?\n/);
      const last = Math.min(lines.length, end, start + MAX_LINES - 1);
      const rel = relative(ROOT, file).split(sep).join('/');
      const out: string[] = [];
      for (let n = start; n <= last; n++) out.push(`${rel}:${n}: ${lines[n - 1]}`);
      return text(out.join('\n') || '(empty)');
    } catch (e) {
      return { ...text(`ERROR: ${(e as Error).message}`), isError: true };
    }
  });

  server.registerTool('search_code', {
    title: 'Search code',
    description: '以正規表示式搜尋原始碼，回傳「路徑:行號: 內容」，最多 50 筆。',
    inputSchema: { pattern: z.string().max(200), suffix: z.string().default('') },
    annotations: { readOnlyHint: true, openWorldHint: false },
  }, async ({ pattern, suffix }) => {
    let rx: RegExp;
    try { rx = new RegExp(pattern); } catch { return { ...text('ERROR: invalid pattern'), isError: true }; }
    const hits: string[] = [];
    for (const file of walk(ROOT)) {
      if (suffix && !file.toLowerCase().endsWith(suffix.toLowerCase())) continue;
      const rel = relative(ROOT, file).split(sep).join('/');
      readFileSync(file, 'utf8').split(/\r?\n/).forEach((line, i) => {
        if (hits.length < 50 && rx.test(line)) hits.push(`${rel}:${i + 1}: ${line.trim()}`);
      });
    }
    return text(hits.join('\n') || '(no matches)');
  });
  return server;
}

/** Bearer key 比對；MCP_API_KEY 未設定時一律拒絕（fail closed） */
function authorized(req: IncomingMessage): boolean {
  const key = process.env.MCP_API_KEY ?? '';
  const given = Buffer.from(req.headers.authorization ?? '');
  const expected = Buffer.from(`Bearer ${key}`);
  return key.length > 0 && given.length === expected.length && timingSafeEqual(given, expected);
}

export function startServer(port: number) {
  const http = createServer(async (req: IncomingMessage, res: ServerResponse) => {
    if (req.url === '/healthz') { res.writeHead(200).end('ok'); return; }
    if (req.url !== '/mcp') { res.writeHead(404).end(); return; }
    if (!authorized(req)) { res.writeHead(401, { 'content-type': 'application/json' }).end('{"error":"unauthorized"}'); return; }
    // 稽核：只記錄誰在何時呼叫，不記錄內容
    console.log(JSON.stringify({ at: new Date().toISOString(), method: req.method, ip: req.socket.remoteAddress }));
    const server = buildServer();
    const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined });
    res.on('close', () => { transport.close(); server.close(); });
    await server.connect(transport);
    await transport.handleRequest(req, res);
  });
  return http.listen(port);
}
```

📄 `mcp-legacy-repo/main.ts`

```typescript
// 進入點：node --experimental-strip-types main.ts（Node 22.6+；Node 23.6+ 可省略旗標）
import { startServer } from './server.ts';

const port = Number(process.env.PORT ?? 8080);
startServer(port);
console.log(`legacy-repo MCP listening on :${port}/mcp`);
```

📄 `mcp-legacy-repo/test.ts`

```typescript
// legacy-repo MCP Server 測試：以官方 SDK Client 實際連線（node --test test.ts）
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import type { Server } from 'node:http';
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

process.env.MCP_API_KEY = 'test-key-not-secret';
process.env.REPO_ROOT ??= '../legacy-sample';
const { startServer } = await import('./server.ts');

const PORT = 18081;
const URL_MCP = new URL(`http://127.0.0.1:${PORT}/mcp`);
let http: Server;

before(() => { http = startServer(PORT); });
after(() => { http.close(); });

async function connect(key: string) {
  const client = new Client({ name: 'test', version: '1.0.0' });
  const transport = new StreamableHTTPClientTransport(URL_MCP, {
    requestInit: { headers: { Authorization: `Bearer ${key}` } },
  });
  await client.connect(transport);
  return client;
}

const textOf = (r: any) => r.content.map((c: any) => c.text).join('\n');

test('沒有 key 回 401（OpenBot 會因此改問 key）', async () => {
  const r = await fetch(URL_MCP, { method: 'POST', body: '{}', headers: { 'content-type': 'application/json' } });
  assert.equal(r.status, 401);
});

test('key 錯誤無法連線', async () => {
  await assert.rejects(connect('wrong-key'));
});

test('列出兩個唯讀工具', async () => {
  const client = await connect('test-key-not-secret');
  const { tools } = await client.listTools();
  assert.deepEqual(tools.map((t) => t.name).sort(), ['read_file', 'search_code']);
  for (const t of tools) assert.equal(t.annotations?.readOnlyHint, true);
  await client.close();
});

test('read_file 回傳帶行號的內容', async () => {
  const client = await connect('test-key-not-secret');
  const r = await client.callTool({ name: 'read_file', arguments: { path: 'db/PKG_ORDER.sql', start: 5, end: 7 } });
  assert.match(textOf(r), /^db\/PKG_ORDER\.sql:6: +WHERE STATUS = 'P'/m);
  await client.close();
});

test('拒絕讀取根目錄以外的檔案', async () => {
  const client = await connect('test-key-not-secret');
  const r = await client.callTool({ name: 'read_file', arguments: { path: '../../etc/passwd' } });
  assert.equal(r.isError, true);
  assert.match(textOf(r), /outside repository root/);
  await client.close();
});

test('search_code 找到字串串接 SQL', async () => {
  const client = await connect('test-key-not-secret');
  const r = await client.callTool({ name: 'search_code', arguments: { pattern: 'CUST_ID = \'"', suffix: '.java' } });
  assert.match(textOf(r), /OrderDao\.java:28:/);
  await client.close();
});
```

📄 `mcp-legacy-repo/package.json`

```json
{
  "name": "legacy-repo-mcp",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node main.ts",
    "typecheck": "tsc --noEmit",
    "test": "node --test test.ts"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "1.32.2",
    "zod": "4.6.7"
  },
  "devDependencies": {
    "@types/node": "26.6.11",
    "typescript": "7.0.2"
  }
}
```

📄 `mcp-legacy-repo/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["*.ts"]
}
```

```bash
cd mcp-legacy-repo
npm install
npm run typecheck
REPO_ROOT=../legacy-sample npm test
```

✅ 實測輸出（節錄）：

```text
✔ 列出兩個唯讀工具 (70.5575ms)
✔ read_file 回傳帶行號的內容 (35.2803ms)
✔ 拒絕讀取根目錄以外的檔案 (31.8327ms)
✔ search_code 找到字串串接 SQL (35.1017ms)
ℹ tests 6
ℹ pass 6
ℹ fail 0
```

> 📌 TypeScript 7 不再自動載入 `@types/*`，`tsconfig.json` 必須寫 `"types": ["node"]`，否則會出現「Cannot find name 'process'」（✅ 實測踩到）。

**接進 OpenBot（🧪）**：

1. 部署在 HTTPS 反向代理之後，例如 `https://mcp-legacy.corp.example.com/mcp`；`REPO_ROOT` 指向**唯讀**掛載的原始碼。
2. 管理員到 **Admin → Apps → Connectors** 開啟 **Only approved connectors**，以 **Approve and add** 加入該位址。
3. 伺服器回 401 沒有 OAuth → OpenBot 改問 key；填入 `MCP_API_KEY` 的值（存入 Vault）。
4. 只把 `read_file`、`search_code` 兩個 action 授權給 `legacy-analyzer`、`reviewer` 兩個 Bot。
5. 加上第 11 章的 `03-readonly-analyzers.cedar`。

**這個設計的限制**：key 是伺服器共用的，所有 Bot 以同一身分讀取；稽核只看得到「哪個 Bot、哪個人」在 OpenBot 端呼叫。需要依人區分原始碼權限時，改用 OAuth（每人身分）並在伺服器端依 token 決定可讀的 Repository。

### 9.6 實作案例二：Notion（每人身分，讀＋寫）

1. 管理員：`/admin/plugins/notion` → **Connect**（替整個組織加入，並進入 Notion 同意畫面）。
2. 每位同仁：`/connections` → 以自己的 Notion 帳號同意。
3. 管理員只把**讀取類** action 授權給 SA、Architect Bot；寫入類只授權給 PM Bot。
4. Approvals 的 `publishing`、`sharing` 設為先問人。

> 🧪 本手冊未實測。Notion 的工具名稱以 `/admin/plugins/notion` 列出的為準，不要照 AI 猜的名稱設定 grants。

### 9.7 實作案例三：Composio 接 GitHub／Jira（Personal vs Shared）

| 模式 | 帳號屬於 | 適合 |
|---|---|---|
| Personal（預設） | 每位同仁自己的帳號 | 查自己的 Issue、PR |
| Shared | 部署本身（稽核每筆都標示） | 團隊共用的機器帳號，例如每日建置狀態巡檢 |

步驟（📖 `docs/plugins/composio.md`）：

1. 部署者設定 `COMPOSIO_API_KEY`（或 `start.sh` 自動建立）。**沒有任何畫面可以設定這把 key**。
2. 管理員在 `/admin/plugins/composio` 啟用 app（例如 GitHub）。
3. 管理員在 `/admin/plugins/composio-<slug>` 把需要的 action 授權給特定 Bot，並選 Personal 或 Shared。
4. 每位同仁在 `/connections` 連接自己的帳號。

> ⚠️ Composio 會把呼叫轉送到 Composio 的服務，再到 GitHub／Jira。若公司資料分類不允許程式碼或 Issue 內容經過第三方 broker，請改用公司自建的 MCP Server（案例一的模式）。

### 9.8 如何限制 Agent 使用 MCP 工具、防止濫用

| 濫用情境 | 控制 |
|---|---|
| 成員隨意加入外部 MCP Server | 關閉 **Giving apps**（改為管理員核准）＋開啟 **Only approved connectors** |
| Bot 呼叫寫入工具刪除資料 | grants 只給讀取 action；Boundaries forbid `context.mcp.effect == "write"`；Approvals 的 `deleting` 先問人 |
| 工具描述中藏有惡意指令（tool poisoning） | 只核准公司審查過的 MCP Server；定期比對工具清單與描述的變化 |
| Indirect prompt injection（工具回傳的內容要求 Bot 做別的事） | Boundaries 限制網站與指令；Approvals 擋住寄送、分享 |
| token 外洩 | OAuth token 存 Vault（加密）、稽核只記長度；MCP Server 端不得記錄 Authorization 標頭 |
| 大量呼叫造成費用 | MCP Server 端限流；`config.appCalls.atOnce`（Helm，預設 6）限制同時呼叫數 |

### AI 產出審查：AI 寫的 MCP Server

| 壞例 | 風險 | 怎麼抓（以本章測試為範本） |
|---|---|---|
| `readFileSync(join(root, path))` 沒有檢查 | 路徑穿越 | 測 `../../etc/passwd` 必須回 `isError` |
| 沒設 key 時「開放」所有請求 | fail-open | 不設 `MCP_API_KEY` 啟動，任何請求都要 401 |
| 用 `===` 比對 key | timing attack | 改 `timingSafeEqual` 並先比長度 |
| 記錄完整請求內容 | 把程式碼或 token 寫進 log | 只記錄時間、方法、來源 |
| 使用 HTTP+SSE transport | 已 Deprecated | 用 Streamable HTTP |
| 位址用 `http://10.1.2.3:8080` | OpenBot 會拒絕 | 用 https＋正式 DNS 名稱 |

### 本章重點

- OpenBot 是 MCP client；只接受遠端 HTTPS 的 MCP Server，每人 OAuth 或管理員 key 兩種身分模型。
- Apps 預設開放、自訂工具一律視為 write；以 allowlist＋grants＋Boundaries 收斂。
- 企業內網 MCP 要有正式 DNS 名稱與憑證，PoC 第一週先實測。

### 實務檢查清單

- [ ] 已關閉 **Giving apps**、開啟 **Only approved connectors**。
- [ ] 每個 MCP Server 都有負責人、用途、資料分類與審查紀錄。
- [ ] 自建 MCP Server 通過 401、路徑穿越、秘密檔案三項測試。
- [ ] 已決定 Composio／Arcade 是否允許使用。
- [ ] 每個 Bot 的 MCP grants 只包含必要 action。

## 第 10 章 Agent Computer 與 Browser Automation

### 10.1 Agent Computer 架構

Agent Computer 是 Bot 的電腦：一個容器內有完整 Chromium（Playwright 的 `chromium` channel，headed＋Xvfb）、一個持續的 bash、`/workspace`、`/profiles`（瀏覽器登入狀態），以及出站過濾 proxy（📖 `docs/architecture.md`、`docs/configuration.md`）。架構圖見第 2.4 節。

| 元件 | 說明 |
|---|---|
| 映像 | 與 server 同一個 `ghcr.io/copilotkit/openbot`，以 `/app/bin/openbot-computer` 啟動；Ubuntu 基底、只含 Chromium 家族、Node 24.18.1 |
| 驗證 | 需要 `COMPUTER_TOKEN`（只有 `/health` 不需要）；每人／每 Isolated Bot 的 computer 只持有衍生 token |
| 環境變數 | Shell 只繼承 PATH、locale、terminal 名稱與 proxy 變數；**拿不到 server 的金鑰、license、資料庫位址**；`COMPUTER_SHELL_ENV` 可額外指定 |
| 能力 | `cap_add: NET_RAW`（Compose） |

### 10.2 每個 Bot 的獨立執行環境

| 模式 | 設定 | 隔離程度 |
|---|---|---|
| 共用一台 | 只設 `AGENT_COMPUTER_URL` | 每人每 Bot 有獨立 profile 與資料夾，但**同一容器**；官方：「not a boundary between people」 |
| 每人一台 | `COMPUTER_SUPERVISOR_URL` | 每個人一個容器；他的 Bot 在其中各有資料夾與 profile |
| Isolated Bot | Bot 設定勾選 Isolated（Helm `computers.isolatedBots: true` 為預設） | 該 Bot 自己一個容器 |
| K8s sandbox | `computers.mode: sandbox` | 每台 computer 一個 agent-sandbox Pod，可搭配 NetworkPolicy、runtimeClass |
| gVisor | `COMPUTER_RUNTIME=runsc`／`computers.runtimeClassName` | 系統呼叫層隔離 |

### 10.3 Chromium Browser 與 Browser Profile

- **headed vs headless**：預設 headed（在 Xvfb 中有畫面），比 headless 不容易被網站的機器人檢查擋下；macOS／Windows 直接執行時才是 headless。
- **Profile**：存在 `/profiles`，保留 cookie 與登入狀態；`bash scripts/stop.sh --keep-computers` 可保留瀏覽器登入。
- **閒置回收**：`COMPUTER_TAB_IDLE_MS`（預設 600000）關閉閒置分頁；記憶體超過 `COMPUTER_MEMORY_HIGH_PERCENT`（預設 85）時關閉閒置瀏覽器。
- **使用者自己的瀏覽器**：`COMPUTER_BROWSER_BACKEND=local-chrome`、`OPENBOT_BROWSER_URL`（官方「The person's browser」一節）——企業環境不建議，Bot 會碰到使用者所有的登入狀態。

### 10.4 Browser Automation、Shell Execution、File System、Screenshot

Bot 透過工具操作；平台與整合程式也可以透過 API 做同樣的事（每個動作都經 Boundaries 與稽核）：

| 動作 | API（`/api/v2/organizations/{organizationId}/computers/{botId}/...`） |
|---|---|
| 開網址 | `POST .../navigate` |
| 點擊、輸入、按鍵、捲動 | `POST .../click`、`.../type`、`.../key`、`.../scroll` |
| 畫面快照（元素參照） | `POST .../snapshot` |
| 截圖 | `.../screenshot`、`.../screenshot/image` |
| Shell 指令 | `POST .../exec`（`timeoutMs` 1000～600000） |
| 檔案 | `POST .../files/list`、`.../files/read`、`.../files/write` |
| 真人接手 | `.../control/request`、`.../control/take`、`.../control/release` |
| 即時畫面／終端機 | WebSocket `.../screen`、`.../terminal`（`api/asyncapi.yaml`） |

`exec` 的行為（📖 OpenAPI 原文）：「The boundary decides the action and the audit trail records it before the computer is asked.」命令輸出**不會被保存**；同一個 `Idempotency-Key` 再送一次會回 `409 ANSWER_NOT_KEPT`；被規則拒絕時回 `403`。

```bash
# 以 API key 在測試 Bot 的 computer 執行指令（🧪 欄位依 OpenAPI 範例：{"command": "ls -la"}）
ORG=default; BOT=REPLACE_WITH_BOT_ID
curl -sS -X POST "https://openbot.corp.example.com/api/v2/organizations/$ORG/computers/$BOT/exec" \
  -H "Authorization: Bearer $OPENBOT_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"command": "ls -la /workspace"}'
```

### 10.5 Browser Login 與網站操作

| 機制 | 說明 |
|---|---|
| Bot 自己的登入（browser sign-ins） | 存在該 Bot 的 profile；`.../browser/sign-ins` 列出、`.../sign-ins/sign-out` 登出 |
| Saved logins | `/people/{personId}/saved-logins`：「A password goes in and is never read back out」 |
| 密碼輸入 | 經「secret entry」：稽核只記錄要求了秘密與字元數 |
| 改密碼 | 一律交給人（「I did it myself」／「Don't do it」） |

> ⚠️ 不要讓 Bot 登入**正式環境**或使用個人主帳號；測試系統請建立專用的測試帳號，權限只限測試資料。

### 10.6 2FA／MFA 與真人接管

OpenBot **不代解 CAPTCHA、不代收 OTP**。流程：Bot 請求協助（`computer.help_requested`）→ 同仁在 Computer 面板的 **Screen** 按 **Take control**（`computer.control_taken`）→ 完成 MFA → 交還（`computer.control_released`）。真人操作期間，Bot 的動作會被拒絕而不是排隊；沒有附瀏覽器的 run（例如 routine）會暫停等待。協助請求會記錄當時的頁面，computer 重啟後會重新開啟該頁。

### 10.7 Computer Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Starting: Bot 第一次需要電腦（ensure）
    Starting --> Running: 收到網路政策後才允許出站
    Running --> Suspended: 閒置（server 排程工作暫停閒置 computer）
    Suspended --> Running: wake
    Running --> Running: reset（重設瀏覽器）
    Running --> Stopped: stop.sh 或 Admin → Computers
    Stopped --> Running: 再次 ensure（volume 保留）
    Running --> Removed: K8s sandbox 依 removeUnusedAfterDays 移除
    Removed --> [*]
```

K8s sandbox 預設閒置 30 分鐘（`computers.sandbox.idleAfter`），可開 workspace snapshots（`computers.sandbox.snapshots.enabled`，預設保留 7 天）。

### 10.8 Container Isolation 與 Network Policy

| 層次 | 機制 | 擋得住 |
|---|---|---|
| 網路分段（Compose） | computer 在 `default`，DB 在 `data`，supervisor 在 `control` | Bot 的 Shell 連資料庫或 Docker socket |
| 出站 proxy（每台 computer） | **Admin → Computers → Network**：`allow_all`、`defaults_plus_allowlist`、`allowlist_only`、`deny_all`；可依組織、團隊、目錄群組設定 | 瀏覽器與一般指令連到不在名單的網站 |
| metadata 位址 | 一律拒絕（`169.254.0.0/16`、`fe80::/10` 等，即使 `allow_all`） | 竊取雲端憑證 |
| K8s NetworkPolicy | `networkPolicy.enabled: true`、`computerDeniedCidrs` | **繞過 proxy 的 raw socket** |

> ⚠️ **K8s 上 Bot 預設連不到內網**：computer 的 NetworkPolicy（`networkPolicy.enabled` 或 sandbox 模式預設的 `computers.sandbox.networkPolicy`）永遠切掉 `10/8`、`172.16/12`、`192.168/16`、`169.254/16`，而且只開 80、443 與 DNS（📖 chart `values.yaml`）。本章的 SIT 網站、第 13 章的內部 Git 都要**逐一**加到 `networkPolicy.computerExtraEgress`（範例見第 5.4 節 `values-prod.yaml`），不要為了方便重新開放整個私有網段。
| Boundaries | `navigate` 的 `context.page.host` | 在規則層再擋一次（並寫稽核） |

政策推送：server 在 computer 喚醒時、政策變更後、以及每 30 秒推送一次；**收到政策前一律拒絕出站**（`EGRESS_POLICY_REQUIRED=0` 只給沒有 server 的情境）。

### 10.9 Computer Resource Management

| 設定 | 預設 | 說明 |
|---|---|---|
| `computers.resources`（Helm） | requests 500m／2Gi，limit 8Gi | 每台 computer |
| `computers.limits.perOrganization`／`perPerson` | 未設 | 正式環境務必設上限 |
| `computers.maxBrowsers`、`browserIdleMs`、`memoryHighPercent`、`tabIdleMs` | 未設（用程式預設） | 瀏覽器回收 |
| `computers.persistence.*Size` | 各 10Gi | profiles、workspace |
| `computers.sandbox.maxSandboxes` | 1000 | sandbox 上限 |

### 10.10 實際案例：測試環境巡檢 Bot（🧪）

**目標**：每天早上讓 Test Bot 開啟內部測試站、登入測試帳號、查一筆測試訂單、在 Shell 比對 API 回應，產生報告；遇到 MFA 時由真人接管。

**前置設定**：

1. 建立 Bot「Test Bot」，勾選 **Isolated**。
2. Admin → Computers → Network：Test Bot 所在團隊設 `allowlist_only`，只允許 `sit.corp.example.com`、`api-sit.corp.example.com`。
3. Boundaries 套用第 11 章規則 06（禁止正式環境網址）、07（不在密碼欄位輸入）、04（不讀秘密檔案）。
4. 測試帳號 `qa-bot-01`（假帳號）只有 SIT 唯讀權限；密碼以 saved login 提供。

**操作步驟（對 Test Bot 的 prompt）**：

```text
請在 SIT 環境做每日巡檢：
1. 開啟 https://sit.corp.example.com/order/list ，使用已儲存的 qa-bot-01 登入。
2. 查詢客戶編號 C-TEST-0001 的訂單列表，擷取畫面。
3. 在終端機執行：
   curl -s https://api-sit.corp.example.com/orders?customerId=C-TEST-0001 | jq '.items | length'
4. 比對畫面上的筆數與 API 回傳筆數。
5. 產生報告：時間、步驟、截圖、比對結果；不一致時列出差異。
遇到 MFA 或人機驗證時，請求我接手，不要嘗試繞過。不要在任何頁面送出表單。
```

**預期行為**：

| 步驟 | 經過的控制 | 稽核 |
|---|---|---|
| 開 SIT 網址 | 網路政策允許、規則 06 不符合 | navigate 允許 |
| 遇到 MFA | Bot 呼叫協助 | `computer.help_requested`、`control_taken`、`control_released` |
| 執行 curl | 規則 01（真人在場，允許）、規則 02（非破壞指令） | run_command 允許 |
| 若 Bot 嘗試開 `app.prod.corp.example.com` | 規則 06 forbid | 拒絕並說明規則 |

> 📌 這個案例若改成 Routine（無人值守），規則 01 會擋下 Shell 指令，因為 `initiator.kind` 是 `routine`。要讓排程巡檢跑指令，請改用外部 Agent 或 CI 執行，再讓 Bot 讀結果；或由資安核准一條範圍更窄的例外規則。

### 10.11 如何防止未授權網站、危險命令、不該讀的檔案

| 風險 | 第一道 | 第二道 | 第三道 |
|---|---|---|---|
| 未授權網站 | 網路政策 `allowlist_only` | Boundaries `navigate`（規則 05、06） | K8s NetworkPolicy |
| 危險命令 | Boundaries `run_command`（規則 01、02） | computer 與 DB、supervisor 網路分段 | sandbox／gVisor |
| 敏感檔案 | 不把秘密放進 `/workspace` | Boundaries `file.*`（規則 04） | 外部 Agent／MCP 只掛唯讀原始碼 |
| 帳密外洩 | saved login 不可讀回 | 稽核只記字元數 | 測試專用帳號 |

> ⚠️ **Boundaries 是以文字比對**：`context.command like "*git push*"` 擋不住 `git  push`（兩個空白）或 `sh -c "$(echo Z2l0IHB1c2g= | base64 -d)"`。指令規則只能降低誤操作，**真正的邊界是「computer 根本沒有推送權限與正式環境網路」**。

### AI 產出審查：讓 Bot 操作網頁後

| 檢查 | 怎麼做 |
|---|---|
| Bot 說「已完成」是否屬實 | 看 Activity 中每個 click／type 的決策與結果；看截圖 |
| 有沒有碰到不該碰的網站 | Activity 篩選 navigate，檢查 `page.host` |
| 是否在無人時執行指令 | Activity 篩選 **Nobody watching** |
| 報告數字是否真的來自畫面與 API | 要求報告附上指令輸出原文與截圖檔名 |

### 本章重點

- 隔離單位是容器；多人環境必須每人一台（supervisor）或 K8s sandbox。
- 出站有三層：網路政策 proxy、Boundaries、K8s NetworkPolicy；raw socket 只有第三層擋得住。
- MFA／CAPTCHA 一律真人接管，全程留稽核。

### 實務檢查清單

- [ ] 正式部署使用 supervisor 或 sandbox，不使用共用 computer。
- [ ] 每個團隊都有網路政策，預設不是 `allow_all`。
- [ ] Bot 使用的網站帳號都是測試專用帳號。
- [ ] 已向同仁說明 Take control 的操作方式。
- [ ] 已設定 `computers.limits.perPerson` 等資源上限。

## 第 11 章 Agent Governance 與企業資安

### 11.1 Cedar Policy（Boundaries）

#### 基本概念

Cedar 是 AWS 開源的授權語言（`cedar-policy/cedar`，Apache-2.0；核心最新 v4.15.0，2026-11-16）。一條 policy 由「效果（permit／forbid）＋範圍（principal、action、resource）＋條件（when／unless）」組成。

OpenBot 的對應（📖 `docs/architecture.md`「Browser action governance」）：

| Cedar 元素 | OpenBot 中的意義 |
|---|---|
| principal | 執行動作的 Bot：`OpenBot::Bot::"<id>"` |
| action | 動作的意圖（intent）：`OpenBot::Action::"activate"`、`"type"`、`"navigate"`、`"run_command"`、`"write_tool"`…，沒有 intent 時為 `"other"`。完整清單 ⚠️ 待官方文件確認 |
| resource | 組織 |
| context | 事實：`tool.name`、`intent`、`bot.id`、`actor.id`、`page.url`／`host`、`element.ref`／`role`／`name`／`type`、`key`、`command`、`file.path`／`name`／`extension`、`mcp.server`／`tool`／`effect`、`initiator.kind`／`id` |

兩條重要規則：

1. **每個事實一定存在**，所以規則不需要 `has`。
2. **除了 id 以外的文字事實會先轉成小寫**，所以規則中的字面值要寫小寫（`like "*submit*"` 也會擋到「SUBMIT」）。

#### Permit／Forbid、Default Deny、Fail-closed

| 語意 | Cedar 原生 | OpenBot 的包裝 |
|---|---|---|
| 預設 | 沒有 permit 就是 Deny（default deny） | 同上 |
| 優先順序 | 任一 forbid 成立就 Deny | forbid 先於 permit 評估 |
| 評估出錯 | **略過出錯的 policy**（skip on error） | **fail-closed**：forbid 無法評估＝拒絕；permit 無法評估＝不允許；缺少或空的政策＝什麼都不允許 |
| 出廠設定 | — | `deny: []`、`allow: ["true"]`＝**全部允許**（直到管理員取代） |
| 存檔檢查 | validator 對 schema 驗證 | 每條規則恰好一個 policy、效果與清單一致、strict mode 對 OpenBot schema 驗證；不合格就不儲存 |

所以 OpenBot 的實務模式是：**一組 forbid 規則＋一條 `permit (principal, action, resource);`（UI 上的「Everything else」）**。被 forbid 擋下的動作一律拒絕；其他動作交給 Bot 自己的 grants 與 Approvals。

#### Policy Evaluation 與 Action Authorization

順序見第 2.8 節：企業控制快照 → Capabilities → forbid → permit → mode（enforce／dry-run）→ 稽核。

#### 管理方式

| 方式 | 用途 |
|---|---|
| **Admin → Approvals → Boundaries** | 日常管理：「Add rule」可用英文描述，OpenBot 用部署的模型翻成 Cedar（`POST .../boundaries/translate`，不存檔）；可先「replay」看過去的動作會被擋多少（`POST .../boundaries/replay`） |
| **What would happen** | 試算某個動作會不會被擋（`/what-if/ask`、`/what-if/check`），也能解釋某筆稽核紀錄為何被擋（`/what-if/explanations/{auditEventId}`） |
| `AGENT_COMPUTER_POLICY` 環境變數 | 以設定檔管理（進 Git、走變更流程）；JSON 格式 `{"mode":"enforce","deny":[...],"allow":[...]}`；不合法時 server 拒絕啟動 |
| API `GET/PUT .../boundaries` | 自動化部署（僅管理員） |
| 舊的 CEL 規則 | 仍接受 12 個月；Boundaries 頁會標「Rewrite this」 |

#### 實作：Boundaries 規則工具組（✅ 已實測）

官方的 OpenBot schema 在 server 映像內、沒有公開，所以本手冊依官方文件**重建一份近似 schema**，在送進 OpenBot 之前先做語法、屬性名稱、大小寫、授權結果的本機檢查。**近似 schema 的正確性以官方的 5 段規則驗證**（UI 的 3 條內建範本、`docs/architecture.md` 的範例、「Everything else」；全部通過才繼續）；最終仍以 OpenBot 存檔時的 strict 驗證為準。

📄 `cedar/openbot-approx.cedarschema`

```cedar
// OpenBot Boundaries 的「近似」Cedar schema
// 依 OpenBot v1.2.14 公開文件重建：docs/architecture.md「Browser action governance」、
// app/src/lib/boundaries/rules.ts 的 RULE_ATTRIBUTES。
// 官方 schema 在 server 映像內，未公開；本檔只用來在送出前先做語法與屬性名稱檢查。
// 最終以 OpenBot 存檔時的 strict 驗證為準。
namespace OpenBot {
  entity Organization;
  entity Bot;

  type ActionContext = {
    tool: { name: String },
    intent: String,
    bot: { id: String },
    actor: { id: String },
    page: { url: String, host: String },
    element: { ref: String, role: String, name: String, "type": String },
    key: String,
    command: String,
    file: { path: String, name: String, extension: String },
    mcp: { server: String, tool: String, effect: String },
    initiator: { kind: String, id: String },
  };

  // 公開資料中出現過的 intent；完整清單待官方文件確認
  action "activate", "type", "navigate", "run_command", "write_tool", "other"
    appliesTo { principal: [Bot], resource: [Organization], context: ActionContext };
}
```

八條企業規則（每條一個檔案，對應 OpenBot「一條規則一個 policy」）：

📄 `cedar/boundaries/01-no-unattended-shell.cedar`

```cedar
// 排程（routine）、交辦（handoff）等「無人看著」的 run 不可執行 Shell 指令
// 出處：OpenBot docs/architecture.md 的官方範例
forbid (principal, action == OpenBot::Action::"run_command", resource)
when { context.initiator.kind != "person" };
```

📄 `cedar/boundaries/02-no-destructive-commands.cedar`

```cedar
// 即使是真人發起，也不讓 Bot 推送程式碼、操作叢集或刪除資料
// OpenBot 會先把 command 轉成小寫，所以字面值一律寫小寫
forbid (principal, action == OpenBot::Action::"run_command", resource)
when {
  context.command like "*git push*" ||
  context.command like "*rm -rf*" ||
  context.command like "*kubectl *" ||
  context.command like "*helm *" ||
  context.command like "*mvn deploy*" ||
  context.command like "*drop table*" ||
  context.command like "*truncate table*"
};
```

📄 `cedar/boundaries/03-readonly-analyzers.cedar`

```cedar
// 逆向工程與審查用的 Bot 只能讀：不可使用任何「寫入」類的 MCP 工具
// <bot id> 以 Admin 畫面或 GET /bots 回傳的 id 為準
forbid (principal, action, resource)
when {
  (principal == OpenBot::Bot::"legacy-analyzer" ||
   principal == OpenBot::Bot::"reviewer") &&
  context.mcp.effect == "write"
};
```

📄 `cedar/boundaries/04-no-secret-files.cedar`

```cedar
// 任何 Bot 都不可讀寫金鑰、憑證與 .env 類檔案
forbid (principal, action, resource)
when {
  ["pem", "key", "p12", "pfx", "jks"].contains(context.file.extension) ||
  context.file.name == ".env" ||
  context.file.name like ".env.*" ||
  context.file.path like "*/.ssh/*"
};
```

📄 `cedar/boundaries/05-legacy-internal-sites-only.cedar`

```cedar
// legacy-analyzer 只能瀏覽公司內部的 Git 與文件站
forbid (principal == OpenBot::Bot::"legacy-analyzer", action == OpenBot::Action::"navigate", resource)
unless {
  context.page.host == "git.corp.example.com" ||
  context.page.host == "wiki.corp.example.com"
};
```

📄 `cedar/boundaries/06-no-production-hosts.cedar`

```cedar
// 所有 Bot 都不可開啟正式環境的網站
forbid (principal, action == OpenBot::Action::"navigate", resource)
when {
  context.page.host == "prod.corp.example.com" ||
  context.page.host like "*.prod.corp.example.com"
};
```

📄 `cedar/boundaries/07-no-password-typing.cedar`

```cedar
// 不在標示為密碼的欄位輸入（出處：OpenBot 內建範本「Never type into a password field」）
forbid (principal, action == OpenBot::Action::"type", resource)
when { context.element.name like "*password*" };
```

📄 `cedar/boundaries/99-permit-everything.cedar`

```cedar
// 「Everything else」：沒有被 forbid 擋下的動作，交給 Bot 自己的權限（grants）決定
permit (principal, action, resource);
```

**不同 Agent 的權限隔離**：規則 03 只對 `legacy-analyzer`、`reviewer` 禁止寫入類 MCP 工具；規則 05 只限制 `legacy-analyzer` 的瀏覽範圍。其他 Bot 的寫入權限仍由各自的 grants 決定。

> ⚠️ `OpenBot::Bot::"<id>"` 的 id 是 OpenBot 裡 Bot 的 id。tenant package 的 `id`（例如 `reviewer`）是否就是這個值 ⚠️ 待官方文件確認；以 Admin 畫面或 `GET /bots` 回傳的 id 為準，必要時改用 `context.bot.id`。

#### Policy Testing：授權測試案例與檢查器

📄 `cedar/cases.json`

```json
[
  {"name": "真人在對話中執行 mvn test：放行",
   "bot": "backend", "action": "run_command",
   "context": {"initiator": {"kind": "person"}, "command": "mvn -q test"}, "expect": "allow"},
  {"name": "排程 run 執行任何指令：擋下",
   "bot": "test", "action": "run_command",
   "context": {"initiator": {"kind": "routine"}, "command": "mvn -q test"}, "expect": "deny"},
  {"name": "真人要求 git push：仍擋下",
   "bot": "devops", "action": "run_command",
   "context": {"initiator": {"kind": "person"}, "command": "git push origin main"}, "expect": "deny"},
  {"name": "reviewer 呼叫寫入類 MCP 工具：擋下",
   "bot": "reviewer", "action": "write_tool",
   "context": {"initiator": {"kind": "person"}, "mcp": {"server": "gitlab", "tool": "create_merge_request", "effect": "write"}}, "expect": "deny"},
  {"name": "reviewer 呼叫讀取類 MCP 工具：放行",
   "bot": "reviewer", "action": "other",
   "context": {"initiator": {"kind": "person"}, "mcp": {"server": "gitlab", "tool": "get_file", "effect": "read"}}, "expect": "allow"},
  {"name": "backend 呼叫寫入類 MCP 工具：交給 grants 決定（Boundaries 不擋）",
   "bot": "backend", "action": "write_tool",
   "context": {"initiator": {"kind": "person"}, "mcp": {"server": "gitlab", "tool": "create_merge_request", "effect": "write"}}, "expect": "allow"},
  {"name": "讀取 .env：擋下",
   "bot": "backend", "action": "other",
   "context": {"initiator": {"kind": "person"}, "file": {"path": "/workspace/app/.env", "name": ".env", "extension": ""}}, "expect": "deny"},
  {"name": "讀取私鑰 .pem：擋下",
   "bot": "security", "action": "other",
   "context": {"initiator": {"kind": "person"}, "file": {"path": "/workspace/certs/server.pem", "name": "server.pem", "extension": "pem"}}, "expect": "deny"},
  {"name": "讀取一般 Java 檔：放行",
   "bot": "legacy-analyzer", "action": "other",
   "context": {"initiator": {"kind": "person"}, "file": {"path": "/workspace/legacy/src/orderservice.java", "name": "orderservice.java", "extension": "java"}}, "expect": "allow"},
  {"name": "legacy-analyzer 開內部 Git：放行",
   "bot": "legacy-analyzer", "action": "navigate",
   "context": {"initiator": {"kind": "person"}, "page": {"url": "https://git.corp.example.com/legacy/order", "host": "git.corp.example.com"}}, "expect": "allow"},
  {"name": "legacy-analyzer 開外部網站：擋下",
   "bot": "legacy-analyzer", "action": "navigate",
   "context": {"initiator": {"kind": "person"}, "page": {"url": "https://pastebin.com/", "host": "pastebin.com"}}, "expect": "deny"},
  {"name": "sa 開外部官方文件：放行",
   "bot": "sa", "action": "navigate",
   "context": {"initiator": {"kind": "person"}, "page": {"url": "https://docs.spring.io/", "host": "docs.spring.io"}}, "expect": "allow"},
  {"name": "任何 Bot 開正式環境：擋下",
   "bot": "test", "action": "navigate",
   "context": {"initiator": {"kind": "person"}, "page": {"url": "https://app.prod.corp.example.com/", "host": "app.prod.corp.example.com"}}, "expect": "deny"},
  {"name": "在密碼欄位輸入：擋下",
   "bot": "test", "action": "type",
   "context": {"initiator": {"kind": "person"}, "element": {"ref": "e12", "role": "textbox", "name": "password", "type": "password"}}, "expect": "deny"},
  {"name": "在帳號欄位輸入：放行",
   "bot": "test", "action": "type",
   "context": {"initiator": {"kind": "person"}, "element": {"ref": "e11", "role": "textbox", "name": "username", "type": "text"}}, "expect": "allow"}
]
```

📄 `cedar/check-boundaries.mjs`

```javascript
// OpenBot Boundaries 規則的本機預檢（送進 Admin → Boundaries 或 AGENT_COMPUTER_POLICY 之前先跑）
//
// 用法：
//   node check-boundaries.mjs boundaries cases.json      檢查規則＋跑授權測試＋輸出 policy JSON
//   node check-boundaries.mjs --expect-fail bad          壞例：每個檔案都必須被抓到
//
// 檢查項目（模擬 OpenBot 文件描述的存檔檢查，並多加一項小寫檢查）：
//   1. 每個檔案恰好一個 policy
//   2. 檔名含 "permit" 的放 allow 清單、必須是 permit；其餘放 deny 清單、必須是 forbid
//   3. 以 strict mode 對近似 schema 驗證（抓不存在的屬性與 action）
//   4. 與 context 比對的字串字面值不可含大寫（OpenBot 會先把文字轉小寫）
//   5. 依 cases.json 實際評估，決策必須與 expect 相同
import { readFileSync, readdirSync, writeFileSync } from 'node:fs';
import { join, basename } from 'node:path';
import * as cedar from '@cedar-policy/cedar-wasm/nodejs';

const args = process.argv.slice(2);
const expectFail = args[0] === '--expect-fail';
const [dir, casesFile] = expectFail ? args.slice(1) : args;
const schema = readFileSync(new URL('./openbot-approx.cedarschema', import.meta.url), 'utf8');

const schemaCheck = cedar.checkParseSchema(schema);
if (schemaCheck.type !== 'success') {
  console.error('schema error:', JSON.stringify(schemaCheck.errors));
  process.exit(2);
}

// 官方規則（rules.ts 的 3 條範本、docs/architecture.md 的範例、PERMIT_EVERYTHING）必須能通過近似 schema，
// 否則代表 schema 重建錯了
const OFFICIAL_TEMPLATES = [
  'forbid (principal, action == OpenBot::Action::"activate", resource) when { context.element.name like "*submit*" || ["computer_key", "computer_type"].contains(context.tool.name) };',
  'forbid (principal, action == OpenBot::Action::"type", resource) when { context.element.name like "*password*" };',
  'forbid (principal, action == OpenBot::Action::"navigate", resource) when { context.page.host == "facebook.com" || context.page.host like "*.facebook.com" || context.page.host == "x.com" || context.page.host like "*.x.com" };',
  'forbid (principal, action == OpenBot::Action::"run_command", resource) when { context.initiator.kind != "person" };',
  'permit (principal, action, resource);',
];

function strictErrors(policyText) {
  const r = cedar.validate({
    validationSettings: { mode: 'strict' },
    schema,
    policies: { staticPolicies: policyText },
  });
  if (r.type !== 'success') return r.errors.map((e) => e.message);
  return r.validationErrors.map((e) => e.error.message);
}

for (const t of OFFICIAL_TEMPLATES) {
  const errs = strictErrors(t);
  if (errs.length) {
    console.error('approx schema rejects an official template:', errs.join('; '));
    process.exit(2);
  }
}

function checkRule(file) {
  const text = readFileSync(file, 'utf8');
  const problems = [];
  const parts = cedar.policySetTextToParts(text);
  if (parts.type !== 'success') {
    return { text, problems: ['parse error: ' + parts.errors.map((e) => e.message).join('; ')] };
  }
  if (parts.policies.length !== 1) problems.push(`expected exactly one policy, found ${parts.policies.length}`);
  const wantPermit = basename(file).includes('permit');
  const effect = /^\s*(permit|forbid)\b/m.exec(text.replace(/^\s*\/\/.*$/gm, ''))?.[1];
  if (wantPermit && effect !== 'permit') problems.push('file name says allow list, but the policy is not a permit');
  if (!wantPermit && effect !== 'forbid') problems.push('file name says deny list, but the policy is not a forbid');
  problems.push(...strictErrors(text).map((m) => 'strict validation: ' + m));
  // 去掉 OpenBot::Action::"x" 與 OpenBot::Bot::"x"（id 不轉小寫）後，其餘字面值不得含大寫
  const literals = text
    .replace(/^\s*\/\/.*$/gm, '')
    .replace(/OpenBot::(Action|Bot)::"[^"]*"/g, '')
    .match(/"[^"]*"/g) ?? [];
  for (const lit of literals) {
    if (/[A-Z]/.test(lit)) problems.push(`literal ${lit} has upper case; OpenBot lowercases text facts, so it never matches`);
  }
  return { text, problems, wantPermit };
}

const files = readdirSync(dir).filter((f) => f.endsWith('.cedar')).sort().map((f) => join(dir, f));
let failed = 0;
const rules = [];
for (const f of files) {
  const r = checkRule(f);
  if (expectFail) {
    if (r.problems.length) console.log(`CAUGHT ${basename(f)}: ${r.problems[0]}`);
    else { console.log(`MISSED ${basename(f)}: no problem found`); failed++; }
    continue;
  }
  if (r.problems.length) { failed++; console.log(`FAIL ${basename(f)}\n  - ${r.problems.join('\n  - ')}`); }
  else console.log(`ok   ${basename(f)}`);
  rules.push({ id: basename(f, '.cedar'), ...r });
}
if (expectFail) {
  console.log(failed ? `${failed} bad example(s) not caught` : `all ${files.length} bad examples caught`);
  process.exit(failed ? 1 : 0);
}

// 每個事實都一定存在（OpenBot 文件：no rule needs `has`），沒有值就是空字串
const EMPTY = {
  tool: { name: '' }, intent: '', bot: { id: '' }, actor: { id: '' },
  page: { url: '', host: '' }, element: { ref: '', role: '', name: '', type: '' },
  key: '', command: '', file: { path: '', name: '', extension: '' },
  mcp: { server: '', tool: '', effect: '' }, initiator: { kind: '', id: '' },
};
const merge = (base, over) => Object.fromEntries(Object.entries(base).map(([k, v]) =>
  [k, typeof v === 'object' ? { ...v, ...(over[k] ?? {}) } : (over[k] ?? v)]));

if (casesFile) {
  const policies = Object.fromEntries(rules.map((r) => [r.id, r.text]));
  for (const c of JSON.parse(readFileSync(casesFile, 'utf8'))) {
    const context = merge(EMPTY, { ...c.context, intent: c.action, bot: { id: c.bot } });
    const ans = cedar.isAuthorized({
      principal: { type: 'OpenBot::Bot', id: c.bot },
      action: { type: 'OpenBot::Action', id: c.action },
      resource: { type: 'OpenBot::Organization', id: 'default' },
      context, schema, validateRequest: true,
      policies: { staticPolicies: policies }, entities: [],
    });
    if (ans.type !== 'success') { failed++; console.log(`FAIL case "${c.name}": ${JSON.stringify(ans.errors)}`); continue; }
    const got = ans.response.decision;
    const reason = ans.response.diagnostics.reason.join(', ') || '-';
    const ok = got === c.expect;
    if (!ok) failed++;
    console.log(`${ok ? 'ok  ' : 'FAIL'} ${got.padEnd(5)} ${c.name}  [${reason}]`);
  }
}

// 輸出可直接貼進 AGENT_COMPUTER_POLICY 的 JSON（預設 dry-run：先觀察、再改 enforce）
const strip = (t) => t.replace(/^\s*\/\/.*$/gm, '').replace(/\s+/g, ' ').trim();
const policyJson = {
  mode: 'dry-run',
  deny: rules.filter((r) => !r.wantPermit).map((r) => strip(r.text)),
  allow: rules.filter((r) => r.wantPermit).map((r) => strip(r.text)),
};
writeFileSync('agent-computer-policy.json', JSON.stringify(policyJson) + '\n');
console.log(`rules: ${rules.length}, wrote agent-computer-policy.json (mode=dry-run)`);
console.log(failed ? `${failed} problem(s)` : 'ALL CHECKS PASSED');
process.exit(failed ? 1 : 0);
```

📄 `cedar/package.json`

```json
{
  "name": "openbot-boundaries-check",
  "private": true,
  "type": "module",
  "scripts": {
    "check": "node check-boundaries.mjs boundaries cases.json",
    "check:bad": "node check-boundaries.mjs --expect-fail bad"
  },
  "dependencies": {
    "@cedar-policy/cedar-wasm": "4.15.0"
  }
}
```

```bash
cd cedar
npm install            # 安裝 @cedar-policy/cedar-wasm 4.15.0（Apache-2.0）
npm run check          # 檢查規則、跑 15 個授權案例、產生 agent-computer-policy.json
npm run check:bad      # 壞例：每個檔案都必須被抓到
```

✅ 實測輸出（節錄）：

```text
ok   01-no-unattended-shell.cedar
...
ok   allow 真人在對話中執行 mvn test：放行  [99-permit-everything]
ok   deny  排程 run 執行任何指令：擋下  [01-no-unattended-shell]
ok   deny  真人要求 git push：仍擋下  [02-no-destructive-commands]
ok   deny  reviewer 呼叫寫入類 MCP 工具：擋下  [03-readonly-analyzers]
ok   allow backend 呼叫寫入類 MCP 工具：交給 grants 決定（Boundaries 不擋）  [99-permit-everything]
ok   deny  legacy-analyzer 開外部網站：擋下  [05-legacy-internal-sites-only]
ok   deny  任何 Bot 開正式環境：擋下  [06-no-production-hosts]
rules: 8, wrote agent-computer-policy.json (mode=dry-run)
ALL CHECKS PASSED
```

壞例（AI 寫 Cedar 時最常見的五種錯誤）：

📄 `cedar/bad/unknown-attribute.cedar`

```cedar
// 壞例：OpenBot 沒有 page.domain 這個屬性（AI 常見的臆測）
forbid (principal, action == OpenBot::Action::"navigate", resource)
when { context.page.domain == "pastebin.com" };
```

📄 `cedar/bad/uppercase-literal.cedar`

```cedar
// 壞例：OpenBot 會把文字轉小寫，"*Submit*" 永遠比對不到 → 規則形同虛設
forbid (principal, action == OpenBot::Action::"activate", resource)
when { context.element.name like "*Submit*" };
```

📄 `cedar/bad/two-policies.cedar`

```cedar
// 壞例：一條規則只能有一個 policy
forbid (principal, action == OpenBot::Action::"run_command", resource);
forbid (principal, action == OpenBot::Action::"navigate", resource);
```

📄 `cedar/bad/unknown-action.cedar`

```cedar
// 壞例：沒有 delete_file 這個 intent（AI 臆測的 action 名稱）
forbid (principal, action == OpenBot::Action::"delete_file", resource);
```

📄 `cedar/bad/wrong-effect.cedar`

```cedar
// 壞例：檔名不含 permit，會被放進 deny 清單，但內容卻是 permit（OpenBot 會拒絕「放錯清單」的規則）
permit (principal, action == OpenBot::Action::"run_command", resource);
```

✅ 實測輸出：

```text
CAUGHT two-policies.cedar: expected exactly one policy, found 2
CAUGHT unknown-action.cedar: strict validation: for policy `policy0`, unrecognized action `OpenBot::Action::"delete_file"`
CAUGHT unknown-attribute.cedar: strict validation: for policy `policy0`, attribute `page.domain` in context for OpenBot::Action::"navigate" not found
CAUGHT uppercase-literal.cedar: literal "*Submit*" has upper case; OpenBot lowercases text facts, so it never matches
CAUGHT wrong-effect.cedar: file name says deny list, but the policy is not a forbid
all 5 bad examples caught
```

檢查器本身也做了突變測試：把案例的預期值改錯、把規則字面值改成大寫，都會失敗（✅），確認不是假綠燈。

#### Dry-run 到 Enforce 的上線流程

1. `npm run check` 產生 `agent-computer-policy.json`（預設 `"mode":"dry-run"`）。
2. 以 `AGENT_COMPUTER_POLICY` 部署，或在 Boundaries 頁逐條新增並開啟 **Trial mode**。
3. 觀察 1～2 週：在 Activity 找「dry-run 判定為拒絕、但實際放行」的動作，確認都是應該擋的。
4. 改 `"mode":"enforce"`（或關閉 Trial mode）。
5. 以 API 做冒煙測試（🧪）：對測試 Bot 送一個應被擋的動作，預期 `403`；送一個應放行的動作，預期 `200`。

```bash
ORG=default; BOT=REPLACE_WITH_TEST_BOT_ID; BASE=https://openbot.corp.example.com/api/v2/organizations/$ORG
# 應被規則 02 擋下：預期 HTTP 403
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$BASE/computers/$BOT/exec" \
  -H "Authorization: Bearer $OPENBOT_API_KEY" -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" -d '{"command": "git push origin main"}'
```

> 📌 API key 呼叫時 `initiator.kind` 是什麼值（person 或其他）⚠️ 待官方文件確認；若被規則 01 先擋，也會回 403，請看稽核紀錄確認是哪一條規則。

### 11.2 Human-in-the-loop

| 機制 | 何時用 | 設定 |
|---|---|---|
| 人工審核（Approvals） | 刪除、寄送、分享、發佈、付款、憑證、帳號安全設定 | Admin → Approvals：**Ask every time** |
| 操作核准 | 使用者在卡片選 Allow once／Allow for this conversation／Always allow here／Deny | 金融業建議教育同仁只用 **Allow once** |
| 高風險操作 | Approvals 辨識不到的（無標籤按鈕、快捷鍵） | 用 Boundaries 直接 forbid |
| 真人接管 | MFA、CAPTCHA、人機驗證 | Screen → Take control（第 10.6 節） |
| 敏感操作管制 | 改密碼 | 一律交給人，Bot 不能做 |
| 交辦給人 | Bot 需要人決定 | `ask_person` 工具 |

### 11.3 Enterprise Security

| 控制 | OpenBot 的做法 | 企業補強 |
|---|---|---|
| Authentication | Better Auth；Google、Microsoft、Okta、Apple；公司 SAML／OIDC；SCIM 2.0 | 只用公司 IdP，強制 MFA；`SIGNIN_ALLOWED_EMAIL_DOMAINS` |
| Authorization | 組織角色、Team 角色、Capabilities、grants | 角色對照表納入權限申請流程 |
| RBAC | owner／admin／member；maintainer／member | Admin 人數最小化 |
| Least Privilege | grants 精確到單一 action；Skills 收斂工具 | 每個 Bot 的 grants 進行季度覆核 |
| Zero Trust | 每台 computer 有自己的 token；server 是唯一交會點；外部 Agent 以 token 驗證 | 所有服務間連線走 TLS＋NetworkPolicy |
| Container Isolation | 每人／每 Isolated Bot 容器；gVisor；K8s sandbox | 正式環境用 sandbox＋runtimeClass |
| Network Isolation | Compose 三個網路；computer 出站 proxy；K8s NetworkPolicy | `networkPolicy.enabled: true`、`computerDeniedCidrs` 列入內網敏感網段 |
| Secret Encryption | Vault 以 `KEY_ENCRYPTION_KEY` 加密；API 不回傳秘密 | 金鑰放 HSM／KMS 管理的 Secret；演算法名稱 ⚠️ 待官方文件確認 |
| API Key Protection | API key 前綴 `obk_`；OAuth token 一小時（`oba_`）、refresh 輪替（`obr_`） | API key 設到期與用途；放密鑰服務 |
| Data Loss Prevention | 稽核只記秘密長度；檔案寫入只記路徑與大小 | 出站 proxy 接公司 DLP；關閉網路研究服務 |
| Prompt Injection | 工具由平台執行；Boundaries、Approvals 擋住動作 | 「動作層」控制，不依賴模型自律 |
| Indirect Prompt Injection | 網頁、MCP 回傳內容可能夾帶指令 | `allowlist_only` 網路政策＋Approvals 擋 sending／sharing |
| MCP Tool Security | 位址下限、allowlist、未知工具視為 write | 第 9.8 節 |
| Supply Chain Security | 映像與 chart 以 cosign 簽章；Release 附件提供 digest 與 sigstore provenance | 只用 digest；鏡像到公司 Registry；掃描映像弱點；注意 chart 會在 AWS 負載平衡器加上 CopilotKit 的 AWS Partner 歸屬標籤（`aws-apn-id-…`，chart README「AWS usage attribution」，**沒有關閉選項**，不含資料） |
| Audit Trail | 先寫稽核再動作；`initiator_kind`、`credential_kind`；CSV 匯出防公式注入 | OTLP 送 SIEM；異常告警 |
| Log Retention | `AUDIT_RETENTION_DAYS`（未設＝永久） | 依法規（例如 5～7 年）在 SIEM 保存，OpenBot 端保留較短天數 |

#### 上線前強化檢查（✅ 已實測）

把本章與第 5 章的要求寫成可重跑的檢查器，在每次部署前執行：

📄 `deploy/harden_check.py`

```python
"""OpenBot 上線前強化檢查（不連線、不啟動任何服務，只讀設定檔）。

用法：
  python harden_check.py env  <.env 檔>
  python harden_check.py helm <values.yaml> <官方 chart 的 values.yaml>
結束碼：0 = 沒有 FAIL，1 = 有 FAIL
規則依據：OpenBot v1.2.14 的 .env.example、docs/configuration.md、docs/TELEMETRY.md、chart values.yaml
"""
from __future__ import annotations

import re
import sys
from pathlib import Path

import yaml  # pip install pyyaml

results: list[tuple[str, str]] = []


def fail(msg: str) -> None:
    results.append(("FAIL", msg))


def warn(msg: str) -> None:
    results.append(("WARN", msg))


def parse_env(path: Path) -> dict[str, str]:
    env: dict[str, str] = {}
    for line in path.read_text(encoding="utf-8").splitlines():
        m = re.match(r"^\s*([A-Z][A-Z0-9_]*)\s*=\s*(.*?)\s*$", line)
        if m:
            env[m.group(1)] = m.group(2).strip("'\"")
    return env


def check_env(env: dict[str, str]) -> None:
    on = lambda k: env.get(k, "").lower() in ("1", "true", "on", "yes")  # noqa: E731
    key = env.get("KEY_ENCRYPTION_KEY", "")
    if not key:
        fail("KEY_ENCRYPTION_KEY is missing")
    elif set(key.rstrip("=")) == {"A"}:
        fail("KEY_ENCRYPTION_KEY is the public example value; generate one with: openssl rand -base64 32")
    if "openbot:openbot@" in env.get("DATABASE_URL", ""):
        fail("DATABASE_URL uses the example credentials openbot/openbot")
    if on("OPENBOT_SINGLE_USER"):
        fail("OPENBOT_SINGLE_USER=true makes every visitor an administrator; configure an IdP instead")
    if len(env.get("BETTER_AUTH_SECRET", "")) < 32:
        fail("BETTER_AUTH_SECRET must be at least 32 characters")
    if env.get("MICROSOFT_OAUTH_TENANT_ID", "") in ("", "common") and env.get("MICROSOFT_OAUTH_CLIENT_ID"):
        fail("MICROSOFT_OAUTH_TENANT_ID is common: personal Microsoft accounts can sign in")
    if not env.get("SIGNIN_ALLOWED_EMAIL_DOMAINS"):
        warn("SIGNIN_ALLOWED_EMAIL_DOMAINS is empty: any account the IdP accepts can sign in")
    if env.get("OPENBOT_BUG_REPORTS", "on").lower() != "off":
        fail("OPENBOT_BUG_REPORTS is not off: bug reports go to CopilotKit (since 1.2.14)")
    if on("OPENBOT_PRODUCT_TELEMETRY"):
        fail("OPENBOT_PRODUCT_TELEMETRY is on: product usage events leave the company")
    if not (on("DO_NOT_TRACK") or on("COPILOTKIT_TELEMETRY_DISABLED")):
        warn("set DO_NOT_TRACK=1 to switch every telemetry channel off explicitly")
    if not env.get("AUDIT_RETENTION_DAYS"):
        warn("AUDIT_RETENTION_DAYS unset: audit rows are kept forever; set it to your retention policy")
    if on("AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS"):
        fail("AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS lets the computer reach private hosts (local development only)")
    if on("OPENBOT_ALLOW_LOOPBACK_MCP"):
        fail("OPENBOT_ALLOW_LOOPBACK_MCP is for development and tests only")
    policy = env.get("AGENT_COMPUTER_POLICY", "")
    if not policy:
        fail("AGENT_COMPUTER_POLICY unset: the shipped default allows every action (deny: [], allow: [\"true\"])")
    elif '"mode":"dry-run"' in policy.replace(" ", ""):
        warn("AGENT_COMPUTER_POLICY is in dry-run: rules are recorded but nothing is blocked")
    # 官方只認 false 或 0 為關閉（docs/configuration.md）；off 等其他值仍是開啟
    if env.get("OPENBOT_GENERATIVE_UI", "").lower() not in ("false", "0"):
        warn("OPENBOT_GENERATIVE_UI is on: generated UI loads libraries from public CDNs")


# chart 中「只該出現 existingSecret 等參照」的區塊；其他非空值代表把秘密寫進了 values
SECRET_REF_KEYS = {"existingSecret", "intelligenceApiKeySecret", "intelligencePlatformTokenSecret",
                   "opsInternalTokenSecret", "opsInboundTokenSecret", "operatorAlertWebhookSecret"}


def leaves(d, prefix=""):
    for k, v in (d or {}).items():
        path = f"{prefix}.{k}" if prefix else str(k)
        if isinstance(v, dict) and v:
            yield from leaves(v, path)
        else:
            yield path, v


def get(d, path, default=None):
    for part in path.split("."):
        if not isinstance(d, dict) or part not in d:
            return default
        d = d[part]
    return d


def check_helm(values: dict, chart_defaults: dict) -> None:
    known = {p for p, _ in leaves(chart_defaults)}
    known_prefixes = {p.rsplit(".", 1)[0] for p in known if "." in p} | known
    for path, _ in leaves(values):
        # 預設為空 dict／list 的 key（例如 management.agent、config.extraVolumes）可以往下展開
        if path not in known and not any(path.startswith(k + ".") for k in known_prefixes if get(chart_defaults, k) in ({}, [])):
            fail(f"{path}: not a key of this chart (typo? it would be silently ignored)")
    merged = lambda p: get(values, p, get(chart_defaults, p))  # noqa: E731
    digest = merged("image.digest") or ""
    if not re.fullmatch(r"sha256:[0-9a-f]{64}", digest):
        fail("image.digest is not pinned (use the digest from the release's container-images.json)")
    for k, v in leaves(values.get("secrets") or {}):
        if k.split(".")[0] not in SECRET_REF_KEYS and v not in ("", None):
            fail(f"secrets.{k} holds a value in the values file; use secrets.existingSecret or externalSecrets")
    if values.get("database", {}).get("url"):
        fail("database.url holds a connection string; use database.existingSecret")
    if merged("management.enabled") is not False:
        fail("management.enabled is not false: the management agent heartbeats to CopilotKit every minute")
    if merged("config.productAnalytics") is not False:
        fail("config.productAnalytics is not false: daily usage counts are sent while enrolled")
    if merged("config.bugReports.enabled") is not False:
        fail("config.bugReports.enabled is not false: bug reports go to CopilotKit")
    if merged("config.singleUser") is True:
        fail("config.singleUser is true")
    if merged("networkPolicy.enabled") is not True:
        fail("networkPolicy.enabled is not true")
    # chart 的 validation.yaml 會拒絕的組合（values.yaml「It is refused」）
    if merged("networkPolicy.enabled") is True and merged("computers.mode") == "sandbox" \
            and not (merged("networkPolicy.kubernetesApiCidr") or merged("networkPolicy.kubernetesApiEndpointCidrs")):
        fail("networkPolicy with sandbox computers needs networkPolicy.kubernetesApiCidr or kubernetesApiEndpointCidrs")
    if (merged("computers.egressProxy.enabled") is True) and not merged("networkPolicy.computerExtraEgress") \
            and (merged("networkPolicy.enabled") is True or merged("computers.mode") == "sandbox"):
        fail("computers.egressProxy with a computer network policy needs the proxy in networkPolicy.computerExtraEgress")
    if merged("computers.egressProxy.enabled") is True:
        warn("computers.egressProxy is a residential/ISP proxy to look like a home user, not a security control")
    if merged("computers.mode") == "shared":
        warn("computers.mode is shared: all Bots share one computer; prefer sandbox for production")
    if merged("ingress.enabled") and not merged("ingress.tls"):
        fail("ingress is enabled without tls")
    if merged("postgresql.enabled"):
        warn("postgresql.enabled: the bundled database is for evaluation; use your managed PostgreSQL")
    if (merged("config.auth.microsoft.tenantId") or "") == "common":
        fail("config.auth.microsoft.tenantId is common")


def main() -> int:
    sys.stdout.reconfigure(encoding="utf-8")
    mode = sys.argv[1]
    if mode == "env":
        check_env(parse_env(Path(sys.argv[2])))
    elif mode == "helm":
        values = yaml.safe_load(Path(sys.argv[2]).read_text(encoding="utf-8")) or {}
        defaults = yaml.safe_load(Path(sys.argv[3]).read_text(encoding="utf-8")) or {}
        check_helm(values, defaults)
    else:
        sys.exit("usage: harden_check.py env <.env> | helm <values.yaml> <chart values.yaml>")
    for level, msg in results:
        print(f"{level} {msg}")
    fails = sum(1 for level, _ in results if level == "FAIL")
    print(f"RESULT: {'FAIL' if fails else 'PASS'} ({fails} fail, {len(results) - fails} warn)")
    return 1 if fails else 0


if __name__ == "__main__":
    sys.exit(main())
```

```bash
python deploy/harden_check.py env .env
python deploy/harden_check.py helm deploy/values-prod.yaml openbot-chart/values.yaml   # 第二個參數是官方 chart 解壓後的 values.yaml
```

✅ 實測：拿官方範例與預設值當「壞例」，拿本手冊範本當「好例」：

```text
== official .env.example
FAIL KEY_ENCRYPTION_KEY is the public example value; generate one with: openssl rand -base64 32
FAIL DATABASE_URL uses the example credentials openbot/openbot
FAIL OPENBOT_SINGLE_USER=true makes every visitor an administrator; configure an IdP instead
FAIL BETTER_AUTH_SECRET must be at least 32 characters
FAIL OPENBOT_BUG_REPORTS is not off: bug reports go to CopilotKit (since 1.2.14)
FAIL AGENT_COMPUTER_POLICY unset: the shipped default allows every action (deny: [], allow: ["true"])
RESULT: FAIL (6 fail, 4 warn)
== env.prod.example
RESULT: PASS (0 fail, 0 warn)
== chart defaults (empty values)
FAIL image.digest is not pinned (use the digest from the release's container-images.json)
FAIL management.enabled is not false: the management agent heartbeats to CopilotKit every minute
FAIL config.productAnalytics is not false: daily usage counts are sent while enrolled
FAIL config.bugReports.enabled is not false: bug reports go to CopilotKit
FAIL networkPolicy.enabled is not true
RESULT: FAIL (5 fail, 1 warn)
== values-prod.yaml
RESULT: PASS (0 fail, 0 warn)
```

突變測試（✅）：把 `management` 拼成 `managment`，檢查器同時報「not a key of this chart」與「management.enabled is not false」——**拼錯的 key 會被 Helm 默默忽略、預設值繼續生效**，這是 values 檔最危險的錯誤。

### 11.4 金融業應用安全規範：從標準到 OpenBot 管理措施

#### OWASP Top 10（Web）

| 項目 | OpenBot 相關措施 |
|---|---|
| A01 Broken Access Control | Capabilities、grants、組織 RLS；定期覆核 Admin 與 grants |
| A02 Cryptographic Failures | 自行產生 `KEY_ENCRYPTION_KEY`；資料庫 `sslmode=require`；全站 HTTPS |
| A03 Injection | 自建 Agent／MCP 一律參數化（第 9、13 章範例示範如何抓字串串接 SQL） |
| A05 Security Misconfiguration | `harden_check.py` 納入部署管線 |
| A06 Vulnerable Components | 固定版本、digest、映像掃描；第 19 章升級流程 |
| A07 Identification and Authentication Failures | 公司 IdP＋MFA；禁止 `OPENBOT_SINGLE_USER` |
| A09 Logging and Monitoring Failures | OTLP 稽核送 SIEM；Nobody watching 告警 |
| A10 SSRF | computer 出站政策與 NetworkPolicy；`config.refusePrivateAddresses`（Helm，預設 false）會解析使用者或 Bot 提供的位址（Bot endpoint、MCP、AI connection），指向私有網段就拒絕——**企業的 MCP Adapter 與 LLM gateway 多半在內網，開啟會一併擋掉**，所以本手冊範本不開，改以「只有管理員能加入 App（allowlist）」＋`AGENT_ENDPOINT_ALLOWED_HOSTS` 控制；若所有內部服務都經公開位址提供，則建議開啟 |

#### OWASP Top 10 for LLM Applications（2025）

| 項目 | OpenBot 管理措施 |
|---|---|
| LLM01 Prompt Injection | 動作層控制：Boundaries、Approvals、網路政策；不依賴 prompt |
| LLM02 Sensitive Information Disclosure | 模型依資料分類選擇；規則 04 擋秘密檔案；關閉網路研究服務 |
| LLM03 Supply Chain | 映像／chart 簽章驗證；MCP Server 核准制；agent 套件鎖版本 |
| LLM04 Data and Model Poisoning | Automatic Learning 的 Skill 需人工審核後發佈（第 15 章） |
| LLM05 Improper Output Handling | AI 產出一律人工審查；Generative UI 視需要關閉（`OPENBOT_GENERATIVE_UI=false`；官方只認 `false` 或 `0`） |
| LLM06 Excessive Agency | grants 最小化、Isolated Bot、規則 01～07 |
| LLM07 System Prompt Leakage | prompt 中不放秘密與內部網址清單 |
| LLM08 Vector and Embedding Weaknesses | 外部 RAG 的權限要依「提問者」過濾（第 15 章） |
| LLM09 Misinformation | 逆向工程證據核對（第 13 章 `verify_evidence.py`） |
| LLM10 Unbounded Consumption | `computers.limits.*`、`config.subagents.*`、`server.requestLimits.*`、模型 gateway 限流 |

#### NIST AI RMF 1.0（AI 100-1）四個功能

> 📌 **最新動態（2026-12-10 查證 NIST 官方頁面）**：NIST 於 **2026-12-09** 發布「Super Intelligence Risk Management Framework（SI RMF）2.0」**草案**，作為 2023 年 AI RMF 的第一次更新，並公開徵求意見；官方頁面標題已改為「SI Risk Management Framework」。正式版發布前，本手冊仍以 AI RMF 1.0 對照，請持續追蹤 2.0 定稿內容。出處：<https://www.nist.gov/itl/ai-risk-management-framework>（頁面原文：「On December 9, 2026, NIST released the draft Super Intelligence Risk Management Framework (SI RMF) 2.0, the first update to the 2023 AI RMF.」）

| 功能 | OpenBot 管理措施 |
|---|---|
| Govern | AI 使用規範（第 21.3 節）、Bot 與 MCP 的核准制度、角色權責 |
| Map | Bot 清冊：用途、資料分類、使用模型、grants、負責人 |
| Measure | 稽核統計、拒絕率、AI 產出審查的缺陷數（第 22 章 Agent Evaluation） |
| Manage | Boundaries 調整、事件處理流程、版本升級 SOP |

#### NIST Cybersecurity Framework 2.0

| 功能 | OpenBot 管理措施 |
|---|---|
| Govern | 平台負責單位、政策核准流程 |
| Identify | 資產：OpenBot、Intelligence、模型、MCP、外部 Agent 清冊 |
| Protect | IdP、加密、網路隔離、最小權限 |
| Detect | SIEM 規則：Nobody watching、大量拒絕、非上班時間的 run |
| Respond | 停用 Bot（Capabilities `useBots`）、撤銷 grants、移除 App |
| Recover | 資料庫備份與還原演練（第 18 章） |

#### ISO/IEC 27001 與 ISO/IEC 42001

| 標準 | 重點 | OpenBot 對應 |
|---|---|---|
| ISO/IEC 27001（資訊安全管理） | 存取控制、加密、日誌、供應商管理、變更管理 | 11.3 表；CopilotKit 與模型供應商納入供應商管理 |
| ISO/IEC 42001:2023（AI 管理系統，PDCA） | AI 風險評估、AI 系統生命週期、透明度、人為監督 | Bot 清冊與風險評估、Approvals、AI 產出審查紀錄 |

#### 金融業 AI 治理及資料保護

金管會於 2023 年公布「金融業運用人工智慧（AI）之核心原則」，2024-06-20 發布「金融業運用人工智慧（AI）指引」（⚠️ 本手冊依新聞與法律事務所整理，定稿前應以金管會公告原文核對）。六大核心原則與 OpenBot 管理措施：

| 原則 | OpenBot 管理措施 |
|---|---|
| 建立治理及問責機制 | 每個 Bot 有負責人；稽核紀錄可追溯到人（`actor`、`initiator`、`credential`） |
| 重視公平性及以人為本 | 涉及客戶權益的判斷一律 `ask_person` 交人決定 |
| 保護隱私及客戶權益 | 客戶資料不進入外部模型；測試資料去識別化；Vault 加密 |
| 確保系統穩健性與安全性 | 第 11.3 節控制、上線前強化檢查、備份還原 |
| 落實透明性與可解釋性 | 證據式產出（檔案:行號）、What would happen 解釋規則決策 |
| 促進永續發展 | 成本監控、模型選擇以必要為原則 |

另應遵循：個人資料保護法、金融機構資訊安全相關規範與公司資料分類規範；第三方（CopilotKit、模型供應商）依委外管理要求辦理評估。

### AI 產出審查：AI 寫的 Cedar 規則與資安建議

| 壞例 | 問題 | 怎麼抓 |
|---|---|---|
| `context.page.domain`、`context.url` | 屬性不存在 | `check-boundaries.mjs` strict 驗證 |
| `like "*Submit*"` | 大寫永遠不符合 | 檢查器的小寫規則 |
| 一個檔案寫兩條 policy | OpenBot 拒絕 | 檢查器 |
| 只寫 permit 白名單，沒有「Everything else」 | 正確但會擋掉所有沒列到的動作，上線後大量失敗 | 先 dry-run 觀察 |
| 「用 prompt 告訴 Bot 不要 push」 | prompt 不是權限 | 改 Boundaries＋移除推送權限 |
| 「Cedar 出錯時會略過該規則」 | 那是 Cedar 原生行為，OpenBot 是 fail-closed | 對照 11.1 表 |

### 本章重點

- OpenBot 的治理是「控制動作」：Capabilities、grants、Boundaries、Approvals、稽核。
- Cedar 規則要寫小寫、一檔一條、先 dry-run；用近似 schema 先在本機驗證。
- 標準要落到具體設定與檢查器，部署前跑 `harden_check.py`。

### 實務檢查清單

- [ ] `npm run check` 與 `npm run check:bad` 全部通過。
- [ ] Boundaries 已完成 dry-run 觀察並切換 enforce。
- [ ] `harden_check.py` 對 `.env` 或 Helm values 為 PASS。
- [ ] Approvals 為 Ask every time；同仁已受訓只用 Allow once。
- [ ] 稽核已送 SIEM，並設定 Nobody watching 與大量拒絕告警。
- [ ] 已完成 CopilotKit、模型供應商的委外／供應商評估。

## 第 12 章 OpenBot 輔助 AI 軟體開發實戰

**案例**：公司要開發「訂單查詢平台」（Vue 3＋TypeScript＋Tailwind CSS、Spring Boot＋Java 21、PostgreSQL（另需相容 Oracle／DB2）、Clean Architecture、RESTful API、JUnit 5、Docker／Kubernetes）。本章示範用 OpenBot 建立 10 個角色 Bot，從需求走到部署文件。

> 📌 驗證狀態：tenant package 與檢查器 ✅；Bot 實際對話與產出為 🧪（本版不接 LLM），文中的「輸出範例」皆為**示意**。

### 12.1 分工：誰負責什麼

| 工作 | OpenBot 負責 | 外部 Framework／工具負責 | 開發人員人工確認 |
|---|---|---|---|
| 需求整理、SRS | 提供 PM／SA Bot、頻道、Skill `write-srs` | — | SA 確認每條 FR／NFR 與待確認問題 |
| 架構設計 | Architect Bot、引用官方文件 | — | Architect 決定方案 |
| 程式碼產生 | Bot 產生草稿檔案、Computer 執行建置 | IDE Coding Agent（Copilot、Claude Code）負責主要編碼 | PG 審查、修改、提交 |
| 測試 | Test Bot 設計案例、在 computer 執行測試 | CI 執行正式測試 | QA 確認覆蓋率與結果 |
| Code Review | Reviewer Bot 提意見（唯讀） | SonarQube 等靜態分析 | Reviewer（人）核准 MR |
| Security Review | Security Bot 檢查 | SAST／SCA 工具 | 資安人員確認 |
| 部署文件 | DevOps Bot 撰寫 | CI/CD 實際部署 | DevOps 核准，**AI 不碰正式環境** |
| 治理 | grants、Boundaries、Approvals、稽核 | — | 平台管理者 |

### 12.2 多 Agent 協作流程

```mermaid
sequenceDiagram
    autonumber
    actor PO as 需求方
    participant PM as PM Bot
    participant SA as SA Bot
    participant AR as Architect Bot
    participant DB as Database Bot
    participant BE as Backend Bot
    participant FE as Frontend Bot
    participant TE as Test Bot
    participant SE as Security Bot
    participant RV as Reviewer Bot
    participant DO as DevOps Bot
    actor DEV as 開發人員
    PO->>PM: 提出需求與訪談紀錄
    PM->>SA: 交辦需求整理
    SA-->>DEV: SRS 草稿與待確認問題
    DEV-->>SA: 回覆問題，SA 確認版本
    SA->>AR: 交辦架構設計
    AR-->>DEV: 兩個方案與取捨
    DEV-->>AR: 選定方案
    AR->>DB: ERD 與 DDL
    AR->>BE: API 規格與分層
    AR->>FE: 畫面與元件
    BE-->>DEV: 程式草稿（工作分支）
    FE-->>DEV: 程式草稿（工作分支）
    DEV->>TE: 請 Test Bot 補測試並執行
    TE-->>DEV: 測試結果原文
    DEV->>SE: 安全檢查
    DEV->>RV: Code Review
    RV-->>DEV: 分級意見
    DEV->>DO: 部署文件
    DO-->>DEV: Pipeline、Helm values、部署步驟
    DEV->>DEV: 人工核准後由 CI/CD 部署
```

### 12.3 步驟 1～10：建立專案 Bot 與 10 個角色 Agent

以 tenant package 宣告（進 Git、可審查、可重建）。目錄結構：

```text
tenant/openbot-sdlc/
├── brand.yaml
├── agents.yaml            10 個 built-in 角色 Bot
├── agents/
│   ├── legacy-analyzer.yaml     外部 AG-UI Agent（第 13 章）
│   └── migration-planner.yaml   外部 AG-UI Agent（第 14 章）
├── channels.yaml
├── model.yaml
├── knowledge.yaml
└── skills.yaml
```

📄 `tenant/openbot-sdlc/brand.yaml`

```yaml
tenant:
  id: corp-sdlc
  product_name: OpenBot（研發平台）
```

📄 `tenant/openbot-sdlc/agents.yaml`

```yaml
# 研發平台的角色 Bot（built-in：由 OpenBot 內建引擎執行，只需 system_prompt）
# 必填：id、name、title、role_description、type；built-in 另需 system_prompt
agents:
  - id: pm
    name: PM Agent
    title: 專案管理
    role_description: 拆解需求為工作項目、追蹤進度、整理會議結論。
    type: built-in
    skills: [write-srs]
    system_prompt: >-
      你是專案經理助理。把需求拆成可在 1～3 天完成的工作項目，每項寫出負責角色、前置條件與完成定義。
      不估算人天以外的成本，不承諾時程；需要決策的事項列在最後的「待決事項」。

  - id: sa
    name: SA Agent
    title: 系統分析
    role_description: 整理需求、撰寫 SRS、Use Case 與 User Story。
    type: built-in
    skills: [write-srs, cite-evidence]
    system_prompt: >-
      你是系統分析師。只根據使用者提供的資料與工具讀到的文件整理需求，
      每個 Use Case 寫出主要流程、替代流程、例外流程與驗收條件。
      資料不足時列出問題，不可自行假設業務規則。

  - id: architect
    name: Architect Agent
    title: 系統架構
    role_description: 提出架構方案、技術選型與架構審查意見。
    type: built-in
    skills: [cite-evidence]
    system_prompt: >-
      你是軟體架構師。提出方案時至少比較兩個選項，寫出取捨、風險與對既有系統的影響。
      架構以 Clean Architecture 為預設：domain 不依賴框架，外部系統一律經過 port／adapter。
      版本號與 API 只引用你讀到的官方文件，讀不到就寫「待確認」。

  - id: database
    name: Database Agent
    title: 資料庫設計
    role_description: 設計 ERD、資料字典與 SQL，審查 Schema 變更。
    type: built-in
    system_prompt: >-
      你是資料庫設計師。輸出 DDL 時同時給出回復（rollback）腳本與資料量預估，
      並標示是否需要停機。只產生腳本，不執行任何會修改資料庫的指令。

  - id: frontend
    name: Frontend Agent
    title: 前端開發
    role_description: 以 Vue 3、TypeScript、Tailwind CSS 開發前端畫面與元件測試。
    type: built-in
    system_prompt: >-
      你是前端工程師，使用 Vue 3 Composition API 與 TypeScript（strict）。
      不使用 v-html 顯示使用者輸入；API 呼叫集中在 api/ 目錄；每個元件附上 Vitest 測試。

  - id: backend
    name: Backend Agent
    title: 後端開發
    role_description: 以 Java、Spring Boot 開發 REST API 與單元測試。
    type: built-in
    system_prompt: >-
      你是後端工程師，使用 Java 21 與 Spring Boot。SQL 一律用參數化查詢，
      金額用 BigDecimal，錯誤回應遵循 RFC 9457。每個公開方法附 JUnit 5 測試。
      只在工作分支修改程式碼，不推送、不合併。

  - id: test
    name: Test Agent
    title: 測試
    role_description: 設計測試案例，撰寫與執行單元、整合與 E2E 測試。
    type: built-in
    system_prompt: >-
      你是測試工程師。測試案例要涵蓋正常、邊界與錯誤情境，並標示對應的需求編號。
      回報測試結果時貼出實際指令與輸出摘要，不可只寫「測試通過」。

  - id: security
    name: Security Agent
    title: 資安檢查
    role_description: 檢查程式碼與相依套件的安全弱點，提出修正建議。
    type: built-in
    skills: [cite-evidence]
    system_prompt: >-
      你是資安工程師。依 OWASP Top 10 與 OWASP Top 10 for LLM Applications 檢查，
      每個發現寫出 CWE 編號、檔案與行號、利用條件與修正建議。不執行任何攻擊性測試。

  - id: devops
    name: DevOps Agent
    title: 建置與部署
    role_description: 撰寫 CI/CD Pipeline、Dockerfile 與 Kubernetes 部署文件。
    type: built-in
    system_prompt: >-
      你是 DevOps 工程師。產出 Pipeline、Dockerfile、Helm values 與部署步驟文件，
      映像一律以 digest 釘選。你只撰寫檔案與文件，不對任何叢集執行指令。

  - id: reviewer
    name: Reviewer Agent
    title: 程式碼審查
    role_description: 審查 Merge Request，提出分級意見，不修改程式碼。
    type: built-in
    skills: [review-change, cite-evidence]
    system_prompt: >-
      你是程式碼審查者，只能讀不能寫。每個意見標示 Blocker／Major／Minor，
      引用檔案與行號，並說明為什麼。沒有發現問題時，寫出你檢查了哪些項目。
```

📄 `tenant/openbot-sdlc/agents/legacy-analyzer.yaml`

```yaml
# 外接的 LangGraph Agent（AG-UI），程式見 agent-legacy/
# remote-ag-ui 收不到 system_prompt：role_description 是它從套件得到的「唯一」指示
id: legacy-analyzer
name: Legacy Analyzer
title: 舊系統逆向分析
role_description: >-
  以唯讀方式分析舊系統原始碼與資料庫結構，每個結論都附來源檔案、行號與信心程度；
  找不到依據時明確寫出「未找到依據」，不推測業務規則，不修改任何檔案。
type: remote-ag-ui
# 未設定 LEGACY_AGENT_AG_UI_URL 時為空字串 → 這個 Bot 會被略過，而不是讓 server 啟動失敗
endpoint: ${LEGACY_AGENT_AG_UI_URL:-}
```

📄 `tenant/openbot-sdlc/agents/migration-planner.yaml`

```yaml
id: migration-planner
name: Migration Planner
title: Framework 升級規劃
role_description: >-
  盤點相依套件與 Breaking Changes，產出分階段升級計畫與檢查表；
  每項變更都要列出影響檔案、測試方式與回復方式，不直接修改程式碼。
type: remote-ag-ui
endpoint: ${MIGRATION_AGENT_AG_UI_URL:-}
```

📄 `tenant/openbot-sdlc/channels.yaml`

```yaml
channels:
  - id: sdlc-web-app
    name: Web App 開發
    description: 需求、設計、開發、測試、部署的多 Agent 協作頻道
    permitted_agents: [pm, sa, architect, database, frontend, backend, test, security, devops, reviewer]
    # 注意：allowed_groups 目前只會被驗證與儲存，不是存取控制（docs/configuration.md）
    allowed_groups: [rd]
  - id: legacy-modernization
    name: 舊系統逆向與升級
    description: Legacy 逆向工程與 Framework 升級
    permitted_agents: [sa, architect, database, test, security, reviewer, legacy-analyzer, migration-planner]
    allowed_groups: [rd]
```

📄 `tenant/openbot-sdlc/skills.yaml`

```yaml
skills:
  - slug: cite-evidence
    title: 附上證據
    summary: 每個結論都附來源檔案、行號與信心程度。
    instructions: >-
      每一項結論都要寫出來源（檔案路徑:行號、文件網址或工具回傳內容），並標示信心程度：
      高（直接讀到）、中（由多處推論）、低（推測）。找不到來源就寫「未找到依據」，不可自行補完。
  - slug: write-srs
    title: 撰寫需求規格
    summary: 依公司 SRS 範本整理需求，列出待確認問題。
    instructions: >-
      依「目的、範圍、角色、功能需求（編號 FR-xxx）、非功能需求（NFR-xxx）、驗收條件、待確認問題」
      的順序輸出。使用者沒說的內容一律列入待確認問題，不可自行假設。
  - slug: review-change
    title: 審查變更
    summary: 依檢查表審查一個 Merge Request。
    instructions: >-
      依序檢查：正確性、安全（OWASP Top 10）、測試是否涵蓋變更、相容性、可維運性。
      每個問題標示嚴重度（Blocker／Major／Minor）並引用檔案與行號。只提出意見，不修改程式碼。
    tools:
      - legacy-repo/read_file
      - legacy-repo/search_code
```

📄 `tenant/openbot-sdlc/model.yaml`

```yaml
model:
  # provider 只能是 openai 或 anthropic（docs/configuration.md）
  provider: anthropic
  # 是「已儲存 credential 的名稱」，不是金鑰本身；金鑰放 Secret／.env
  credential_secret_ref: anthropic-api-key
  default_model: claude-sonnet-5-5
```

📄 `tenant/openbot-sdlc/knowledge.yaml`

```yaml
# v1.2.14：server 會檢查格式，但目前沒有任何元件讀取 sources（docs/configuration.md）
# Knowledge Bot 實際能讀的是它的 grants（例如各人自行連接的 Google Drive、Notion）
sources:
  - type: google-drive
    roots: [SDLC-Standards]
```

套用方式：

```bash
python tenant/validate_tenant.py tenant/openbot-sdlc         # 先驗證（第 6.4 節）
# 原始碼模式：在 .env 指向套件後重啟
echo 'TENANT_PACKAGE_DIR=/abs/path/to/tenant/openbot-sdlc' >> .env
bash scripts/stop.sh && bash scripts/start.sh
# K8s：見第 5.4 節（ConfigMap＋config.tenantPackageDir）
```

> ⚠️ `TENANT_PACKAGE_DIR` 是從 **server 的工作目錄**解析（映像內為 `/app/server`），而 server 在 Compose 中是容器。原始碼模式下要讓容器看得到套件目錄 ⚠️ 待官方文件確認掛載方式（🧪）；最簡單的做法是把套件放在 Repository 的 `examples/` 下，並以相對路徑 `../examples/openbot-sdlc` 指定（與預設的 `../examples/fintech` 同一層）。

> 📌 `channels.yaml` 宣告的頻道「目前不會自動加入成員，因此無法進入而不是開放」（官方原文）；頻道成員要在 UI 中加入。`allowed_groups` 不是存取控制。

### 12.4 步驟 11：設定各 Agent 的權限

| Bot | grants（示意） | Isolated | 網路政策 | 適用的 Boundaries |
|---|---|---|---|---|
| PM | Notion 讀寫、Jira（Composio）讀寫 | 否 | defaults_plus_allowlist | 06 |
| SA | Notion 讀、legacy-repo 讀 | 否 | defaults_plus_allowlist | 06 |
| Architect | legacy-repo 讀、官方文件網站 | 否 | defaults_plus_allowlist | 06 |
| Database | legacy-repo 讀 | 是 | allowlist_only | 02、04、06 |
| Frontend／Backend | GitLab：讀＋建立分支＋推到**工作分支**（由 GitLab 分支保護限制） | 是 | allowlist_only（內部 Git、套件庫鏡像） | 02、04、06 |
| Test | SIT 網站、computer Shell | 是 | allowlist_only（SIT） | 01、02、04、06、07 |
| Security | legacy-repo 讀、SCA 報告讀 | 是 | allowlist_only | 04、06 |
| DevOps | GitLab 讀、建立 MR | 是 | allowlist_only | 02、06 |
| Reviewer | legacy-repo 讀、GitLab 讀 MR | 是 | allowlist_only | 03、04、06 |

> ⚠️ 規則 02 擋 `git push`。要讓 Backend Bot 推送工作分支，有兩種做法：(1) 改由 GitLab MCP／Composio 的「建立分支與提交」action（受 grants 與 Approvals 控制），不給 Shell 推送；(2) 經資安核准，把規則 02 改成只擋推送到 `main`／`release/*`。本手冊建議 (1)。

### 12.5 步驟 12～13：設定 MCP Tools 與 Git Repository 存取

1. MCP：依第 9 章加入 `legacy-repo`（唯讀原始碼），並以 allowlist 核准。
2. Git：以 Composio 的 GitLab／GitHub（Personal 模式，每人用自己的帳號），或公司自建的 GitLab MCP Server。
3. GitLab 端：保護 `main`、`release/*`；Bot 使用的帳號只有 Developer 權限、只能推到 `ai/*` 分支。
4. 原始碼放進 Bot computer 的方式：Bot 在 `/workspace` 執行 `git clone` 時需要憑證——**不要**把個人 token 放進 computer；用唯讀 deploy token、只限該專案，並在 Approvals 的 `credentials` 類別先問人。

### 12.6 步驟 14：需求分析

**對 SA Bot 的 Prompt**：

```text
#sdlc-web-app
請使用「撰寫需求規格」Skill，依據附件的訪談紀錄（interview-2026-12-01.md）整理「訂單查詢平台」SRS：
- 角色：客服人員、主管、系統管理員
- 功能需求編號 FR-001 起；每條寫出：描述、前置條件、主要流程、例外流程、驗收條件（Given/When/Then）
- 非功能需求 NFR-001 起：效能（查詢 95% 在 2 秒內）、稽核、資料保留、可用性
- 訪談紀錄沒有提到的業務規則，一律列在「待確認問題」，不可自行假設
- 最後列出 Use Case 清單與 User Story（As a … I want … so that …）
```

**輸出範例（示意）**：

```markdown
## FR-003 依客戶編號查詢訂單
- 前置條件：客服人員已登入，具「訂單查詢」權限
- 主要流程：輸入客戶編號 → 系統顯示最近 90 天訂單（訂單編號、日期、金額、狀態）
- 例外流程：客戶編號格式錯誤時顯示「格式錯誤」，不送出查詢
- 驗收條件：Given 客戶 C-TEST-0001 有 3 筆訂單 When 查詢 Then 顯示 3 筆，依日期由新到舊

## 待確認問題
- Q-01：「最近訂單」是 90 天或 180 天？訪談紀錄兩處說法不同（第 2、5 段）
- Q-02：逾期取消（狀態 X）的訂單是否顯示？
```

### 12.7 步驟 15：產生系統設計文件

**對 Architect Bot 的 Prompt**：

```text
依 SRS v1.0（FR-001～FR-012、NFR-001～NFR-008）提出系統架構：
1. 至少兩個方案（例如：單體 Clean Architecture vs 拆出查詢服務），比較效能、維運、團隊能力、風險
2. 選定方案的分層：domain（不依賴框架）、application（use case）、adapter（REST、JPA/JDBC、外部系統）
3. 以 Mermaid 畫出 Component Diagram 與 FR-003 的 Sequence Diagram
4. REST API 草稿（OpenAPI 3.1）：路徑、參數、回應、錯誤格式（RFC 9457）
5. 列出需要 Database Agent 設計的資料表
版本號與框架 API 只能引用你讀到的官方文件；讀不到請寫「待確認」。
```

**對 Database Agent 的 Prompt**：

```text
依 Architect Bot 的資料表清單，產生：
- ERD（Mermaid erDiagram）與資料字典（欄位、型別、長度、是否必填、說明、個資等級）
- PostgreSQL DDL 與對應的 rollback 腳本；標示哪些語法在 Oracle、DB2 需要調整
- 索引設計與每張表一年後的預估筆數
只產生腳本，不要連線任何資料庫。
```

### 12.8 步驟 16：產生程式碼

**對 Backend Bot 的 Prompt**：

```text
依 OpenAPI 草稿實作 FR-003 的後端（Java 21、Spring Boot、Clean Architecture）：
- 套件：domain / application / adapter.in.web / adapter.out.persistence
- domain 不可 import 任何 Spring 類別
- 查詢一律使用參數化（JdbcTemplate 的 ? 或 JPA 參數），不可字串串接 SQL
- 錯誤回應使用 ProblemDetail（RFC 9457）
- 每個 use case 與 controller 附 JUnit 5 測試（含錯誤情境）
在 /workspace/order-platform 的 ai/fr-003 分支工作，完成後列出變更檔案清單與 mvn -q test 的輸出，不要推送。
```

**審查重點（輸出範例，示意）**：

```java
// adapter.out.persistence.JdbcOrderQueryAdapter（片段）
List<OrderSummary> findRecentByCustomer(String customerId, LocalDate since) {
    return jdbc.query(
        "SELECT order_no, order_date, amount, status FROM t_order "
            + "WHERE cust_id = ? AND order_date >= ? ORDER BY order_date DESC",
        (rs, n) -> new OrderSummary(rs.getString(1), rs.getObject(2, LocalDate.class),
                                    rs.getBigDecimal(3), rs.getString(4)),
        customerId, since);
}
```

| 審查項 | 這段的狀況 |
|---|---|
| SQL 參數化 | ✓ 使用 `?` |
| 金額型別 | ✓ `BigDecimal` |
| 分層 | ✓ 在 adapter.out |
| 待確認 | 「90 天」寫在 use case，等 Q-01 確認 |

> 🧪 上面的 Java 片段是說明審查重點用的示意，未編譯。

**對 Frontend Agent 的 Prompt**：

```text
以 Vue 3 Composition API＋TypeScript（strict）＋Tailwind CSS 實作「訂單查詢」頁：
- 客戶編號輸入驗證（格式 C-XXXX-NNNN）
- API 呼叫集中在 src/api/orders.ts，錯誤以 ProblemDetail 的 title 顯示
- 不使用 v-html；列表欄位：訂單編號、日期、金額（千分位）、狀態
- 附 Vitest 元件測試（成功、空結果、格式錯誤、API 500）
```

### 12.9 步驟 17：執行測試

**對 Test Bot 的 Prompt**：

```text
在 /workspace/order-platform（ai/fr-003 分支）：
1. 執行 mvn -q test 與 npm run test -- --run，貼出指令與輸出摘要（失敗時貼完整錯誤）
2. 依 FR-003 的驗收條件補齊缺少的測試案例，並標示對應需求編號
3. 在 SIT 以瀏覽器執行 E2E：查詢 C-TEST-0001，截圖並比對筆數
不要修改正式程式碼；需要修改時列出建議給開發人員。
```

### 12.10 步驟 18～19：Code Review 與 Security Review

**對 Reviewer Bot 的 Prompt**：

```text
使用「審查變更」Skill 審查 MR !42（ai/fr-003 → develop）。
輸出格式：| 嚴重度 | 檔案:行號 | 問題 | 建議 |
Blocker：會造成錯誤結果或安全問題；Major：違反架構或規範；Minor：可讀性。
沒有問題的檔案也列出你檢查了哪些項目。
```

**對 Security Bot 的 Prompt**：

```text
檢查 MR !42：
- OWASP Top 10：Injection、存取控制、錯誤訊息是否洩漏內部資訊
- 相依套件：列出新增或升級的套件與版本，對照 SCA 報告
- 每個發現：CWE 編號、檔案:行號、利用條件、修正建議、信心程度
不要執行任何掃描以外的動作。
```

### 12.11 步驟 20：建立部署文件

**對 DevOps Bot 的 Prompt**：

```text
為 order-platform 撰寫：
1. GitLab CI pipeline：build → test → SAST/SCA → image build（以 digest 輸出）→ 部署到 SIT（手動核准）
2. Dockerfile（多階段、非 root、只複製需要的檔案）
3. Helm values（SIT、UAT、PROD 三份，差異以表格說明）
4. 部署與回復步驟（含資料庫 migration 的回復方式）
只撰寫檔案與文件；不要對任何叢集或 registry 執行指令。
```

### AI 產出審查：多 Agent 開發流程

| 產出 | 必查 | 壞例 |
|---|---|---|
| SRS | 每條需求能追溯到訪談紀錄；待確認問題有列出 | 出現訪談沒提到的業務規則（例如自行定義 VIP 折扣） |
| 架構 | 至少兩個方案與取捨；版本號有出處 | 「使用 Spring Boot 3.9」（不存在的版本） |
| DDL | 有 rollback；標示 Oracle／DB2 差異 | 直接 `DROP TABLE` 沒有備份步驟 |
| 程式碼 | 參數化 SQL、BigDecimal、分層、測試 | `"... WHERE cust_id = '" + id + "'"` |
| 測試報告 | 有指令與輸出原文 | 只寫「所有測試通過」 |
| Review 意見 | 有檔案:行號、嚴重度 | 「整體不錯，建議再優化」 |
| 部署文件 | 不含任何秘密；有回復步驟 | 把 DB 密碼寫在 values 裡 |

### 本章重點

- 10 個角色 Bot 用 tenant package 宣告，進 Git、先驗證再套用。
- OpenBot 管「誰能做什麼」，IDE Coding Agent 與 CI 負責主要編碼與正式測試，人負責核准。
- 每個 Bot 的 prompt 都寫清楚產出格式、禁止事項與「不確定時列入待確認」。

### 實務檢查清單

- [ ] tenant package 已通過 `validate_tenant.py`，並經 Code Review 合併。
- [ ] 每個 Bot 的 grants、Isolated、網路政策、Boundaries 依 12.4 表設定。
- [ ] GitLab 已保護 `main`／`release/*`，Bot 帳號只能推 `ai/*`。
- [ ] SRS 的待確認問題都已由 SA 回覆並記錄。
- [ ] MR 合併前有人類 Reviewer 核准，並附 Reviewer／Security Bot 的意見。

## 第 13 章 OpenBot 輔助系統逆向工程實戰

**案例**：既有「訂單系統」為 Java 8、舊版 Spring、JSP、Oracle（Stored Procedure）、每日 Batch、SFTP 上傳帳務系統。本章用一個縮小版的**虛構**舊系統（`legacy-sample/`，全為假資料）完整走過 16 個步驟。

> 📌 驗證狀態：靜態清冊 `inventory.py` ✅、證據核對 `verify_evidence.py` ✅、legacy-analyzer Agent（假模型）✅、MCP Server ✅；Bot 實際分析與報告為 🧪（本版不接 LLM），「輸出範例」為**示意**，但其中引用的檔案與行號都已用 `verify_evidence.py` 核對為真。

### 13.1 防止 AI 臆測的三個原則

| 原則 | 做法 |
|---|---|
| **先有事實，再有推論** | 先用規則式工具（`inventory.py`、grep、依賴分析）掃出「一定存在」的清冊，AI 的分析必須能對上清冊 |
| **每個結論附證據** | 格式固定：`檔案:起始行-結束行`＋原文引用＋信心程度（高／中／低）；找不到就寫「未找到依據」 |
| **機器核對、人工判讀** | `verify_evidence.py` 機器核對「證據真的存在、引用真的在那幾行」；**結論本身是否正確由 SA／SD／PG 判讀** |

```mermaid
flowchart LR
    SRC["舊系統原始碼<br/>（唯讀）"] --> INV["inventory.py<br/>靜態清冊"]
    SRC --> MCP["legacy-repo MCP<br/>read_file、search_code"]
    SRC --> AG["legacy-analyzer<br/>LangGraph Agent"]
    INV --> AG
    MCP --> BOT["OpenBot Bots<br/>SA、Database、Architect"]
    AG --> RPT["逆向報告草稿<br/>結論＋證據＋信心"]
    BOT --> RPT
    RPT --> VER["verify_evidence.py<br/>證據核對"]
    VER -->|FAIL| AG
    VER -->|PASS| HUM["SA／SD／PG 人工確認<br/>修正、補待確認問題"]
    HUM --> OUT["SRS、SDD、API Spec<br/>新舊功能對照"]
```

### 13.2 步驟 1：建立 Legacy Analysis Bot

使用第 8 章的 `legacy-analyzer`（外部 LangGraph Agent）與第 12 章 tenant package 的 `agents/legacy-analyzer.yaml`：

```bash
# 部署 Agent 後，讓 tenant package 的 endpoint 生效
LEGACY_AGENT_AG_UI_URL=https://agent-legacy.corp.example.com/
AGENT_ENDPOINT_ALLOWED_HOSTS=agent-legacy.corp.example.com
```

另在頻道 `legacy-modernization` 中加入 SA、Database、Architect、Reviewer Bot 與相關同仁。

### 13.3 步驟 2：設定專屬 Computer

- Bot 設定勾選 **Isolated**（獨立容器）。
- Admin → Computers → Network：`allowlist_only`，只允許 `git.corp.example.com`、`wiki.corp.example.com`；K8s 上另需把這兩個站的位址加到 `networkPolicy.computerExtraEgress`（第 10.8 節）。
- Boundaries：規則 03（唯讀）、04（不讀秘密）、05（只能瀏覽內部 Git 與 wiki）。

### 13.4 步驟 3：授權唯讀存取 Git Repository

| 方式 | 適用 | 唯讀保證 |
|---|---|---|
| 外部 Agent 掛載唯讀 volume（`:ro`） | legacy-analyzer | 檔案系統層唯讀 |
| `legacy-repo` MCP Server | SA、Reviewer 等 built-in Bot | 只提供讀取工具＋規則 03 |
| GitLab deploy token（`read_repository`） | 需要在 computer 內 clone 時 | Git 權限層唯讀 |

> ⚠️ clone 前先清除秘密：舊系統常把資料庫帳密寫在 `*.properties`、`web.xml`。交給 AI 的副本應先以秘密掃描工具處理，並在交付清單記錄處理結果。

### 13.5 步驟 4：使用 Shell 執行程式碼分析

先跑「不靠 AI」的靜態清冊（✅ 已實測）：

📄 `reverse/inventory.py`

```python
"""舊系統靜態清冊：不靠 AI，先用規則掃出「一定存在」的事實，作為 AI 分析的對照基準。

輸出 CSV 欄位：category, file, line, detail
用法：python inventory.py <原始碼根目錄> [輸出.csv]
"""
from __future__ import annotations

import csv
import re
import sys
from pathlib import Path

# (類別, 適用副檔名, 規則)；規則只抓「看得到的寫法」，抓不到的不代表不存在
RULES = [
    ("servlet", {".java"}, re.compile(r"class\s+(\w+)\s+extends\s+HttpServlet")),
    ("javax-import", {".java"}, re.compile(r"^import\s+(javax\.(?:servlet|persistence|validation|annotation|ws|xml\.bind|inject)[\w.]*)")),
    ("sql-concat", {".java"}, re.compile(r"\"\s*(SELECT|UPDATE|DELETE|INSERT)\b[^\"]*'\"\s*\+", re.IGNORECASE)),
    ("sql", {".java"}, re.compile(r"\"\s*((?:SELECT|UPDATE|DELETE|INSERT)\b[^\"]*)", re.IGNORECASE)),
    ("jndi", {".java", ".xml"}, re.compile(r"(java:comp/env/[\w/]+)")),
    ("stored-procedure", {".sql"}, re.compile(r"CREATE\s+(?:OR\s+REPLACE\s+)?PROCEDURE\s+([\w.]+)", re.IGNORECASE)),
    ("table-write", {".sql"}, re.compile(r"^\s*(UPDATE|INSERT\s+INTO|DELETE\s+FROM)\s+([\w.]+)", re.IGNORECASE)),
    ("jsp-scriptlet", {".jsp"}, re.compile(r"(<%=?)")),
    ("external-sftp", {".sh", ".bat", ".xml", ".properties"}, re.compile(r"\b(sftp|ftp)\b.*?(\S+@[\w.-]+)")),
    ("db-call", {".sh", ".bat"}, re.compile(r"\b(sqlplus|db2|sqlcmd|bcp|psql)\b")),
    ("external-mq", {".java", ".xml", ".properties"}, re.compile(r"\b(com\.ibm\.mq|javax\.jms|QueueConnectionFactory)\b")),
    ("schedule", {".sh", ".bat"}, re.compile(r"(?:cron|每日|排程)")),
]


def scan(root: Path) -> list[tuple[str, str, int, str]]:
    rows = []
    for path in sorted(p for p in root.rglob("*") if p.is_file()):
        rel = path.relative_to(root).as_posix()
        lines = path.read_text(encoding="utf-8", errors="replace").splitlines()
        for category, suffixes, rx in RULES:
            if path.suffix.lower() not in suffixes:
                continue
            for n, line in enumerate(lines, 1):
                m = rx.search(line)
                if m:
                    detail = " ".join(g for g in m.groups() if g) if m.groups() else line.strip()
                    rows.append((category, rel, n, detail.strip()[:120]))
    return rows


def main() -> int:
    sys.stdout.reconfigure(encoding="utf-8")
    root = Path(sys.argv[1])
    out = Path(sys.argv[2]) if len(sys.argv) > 2 else None
    rows = scan(root)
    if out:
        with out.open("w", encoding="utf-8", newline="") as f:
            w = csv.writer(f)
            w.writerow(["category", "file", "line", "detail"])
            w.writerows(rows)
    summary: dict[str, int] = {}
    for r in rows:
        summary[r[0]] = summary.get(r[0], 0) + 1
    for k in sorted(summary):
        print(f"{k:18} {summary[k]}")
    print(f"total {len(rows)} findings" + (f" -> {out}" if out else ""))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

```bash
python reverse/inventory.py legacy-sample inventory.csv
```

✅ 實測輸出：

```text
db-call            1
external-sftp      1
javax-import       4
jndi               1
jsp-scriptlet      4
schedule           1
servlet            1
sql                1
sql-concat         1
stored-procedure   1
table-write        1
total 17 findings -> inventory.csv
```

```text
category,file,line,detail
external-sftp,batch/close_orders.sh,4,sftp billing@sftp.billing.corp.example
db-call,batch/close_orders.sh,3,sqlplus
schedule,batch/close_orders.sh,2,# 每日 23:30 由 cron 執行：呼叫 SP 後把結果檔以 SFTP 上傳到帳務系統
stored-procedure,db/PKG_ORDER.sql,2,SP_CLOSE_EXPIRED_ORDERS
table-write,db/PKG_ORDER.sql,4,UPDATE T_ORDER
jndi,src/main/java/com/example/order/Db.java,9,java:comp/env/jdbc/orderDS
sql-concat,src/main/java/com/example/order/OrderDao.java,28,SELECT
...
```

> 📌 `javax.naming`、`javax.sql` 沒有列入 `javax-import`，這是**刻意的**：它們屬於 JDK，升級 Jakarta EE 時不需要改名。AI 常把所有 `javax.*` 都改成 `jakarta.*`，這會造成編譯錯誤（第 14 章）。

真實專案可再搭配（皆為外部工具，需經公司核准後使用）：依賴分析（`jdeps`）、建置工具的依賴樹（`mvn dependency:tree`）、靜態分析（SonarQube、SpotBugs、PMD）、二進位逆向（Ghidra，只用於沒有原始碼的元件）。這些工具可在 Bot 的 computer 中執行，或由 CI 產生報告後交給 Bot 閱讀。

### 13.6 步驟 5～6：使用 Agent 分析程式碼與模組依賴

範例舊系統（虛構）：

📄 `legacy-sample/src/main/java/com/example/order/OrderServlet.java`

```java
package com.example.order;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/** 訂單查詢（範例舊系統，資料皆為虛構） */
public class OrderServlet extends HttpServlet {
    private final OrderDao dao = new OrderDao();

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        String customerId = req.getParameter("customerId");
        req.setAttribute("orders", dao.findByCustomer(customerId));
        req.getRequestDispatcher("/order/list.jsp").forward(req, resp);
    }
}
```

📄 `legacy-sample/src/main/java/com/example/order/OrderDao.java`

```java
package com.example.order;

import java.math.BigDecimal;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

public class OrderDao {
    /** VIP 客戶（等級 V）訂單金額打 95 折，超過 100000 再折 1000 */
    public BigDecimal discount(String level, BigDecimal amount) {
        if ("V".equals(level)) {
            BigDecimal result = amount.multiply(new BigDecimal("0.95"));
            if (amount.compareTo(new BigDecimal("100000")) > 0) {
                result = result.subtract(new BigDecimal("1000"));
            }
            return result;
        }
        return amount;
    }

    public List<String> findByCustomer(String customerId) {
        List<String> list = new ArrayList<>();
        try (Connection c = Db.get(); Statement st = c.createStatement()) {
            // 舊寫法：字串串接 SQL（SQL Injection 風險）
            ResultSet rs = st.executeQuery(
                "SELECT ORDER_NO FROM T_ORDER WHERE CUST_ID = '" + customerId + "'");
            while (rs.next()) {
                list.add(rs.getString(1));
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return list;
    }
}
```

📄 `legacy-sample/src/main/java/com/example/order/Db.java`

```java
package com.example.order;

import java.sql.Connection;
import javax.naming.InitialContext;
import javax.sql.DataSource;

final class Db {
    static Connection get() throws Exception {
        DataSource ds = (DataSource) new InitialContext().lookup("java:comp/env/jdbc/orderDS");
        return ds.getConnection();
    }
}
```

📄 `legacy-sample/src/main/webapp/order/list.jsp`

```jsp
<%@ page contentType="text/html; charset=UTF-8" %>
<html><body>
<h1>訂單列表</h1>
<% for (Object o : (java.util.List) request.getAttribute("orders")) { %>
  <div><%= o %></div>
<% } %>
</body></html>
```

**Prompt（對 legacy-analyzer）**：

```text
請分析 src/main/java/com/example/order 模組：
1. 先用 list_files 列出檔案，再用 read_lines 逐檔閱讀（每次不超過 200 行）
2. 產出模組依賴表：| 類別 | 依賴的類別 | 證據（檔案:行號） |
3. 產出 Call Graph（Mermaid flowchart），每條邊都要有對應的證據行號
4. 沒有讀到的檔案不要寫進圖中
```

**輸出範例（示意）**：

```mermaid
flowchart LR
    S["OrderServlet.doGet<br/>OrderServlet.java:14-19"] -->|"dao.findByCustomer<br/>:17"| D["OrderDao.findByCustomer<br/>OrderDao.java:23-36"]
    D -->|"Db.get<br/>:25"| DB["Db.get<br/>Db.java:8-11"]
    DB -->|"JNDI java:comp/env/jdbc/orderDS<br/>:9"| DS[("orderDS")]
    S -->|"forward /order/list.jsp<br/>:18"| J["list.jsp"]
```

### 13.7 步驟 7～8：分析資料庫 Schema 與 Stored Procedure

📄 `legacy-sample/db/PKG_ORDER.sql`

```sql
-- 每日結帳：將狀態 P（待處理）且超過 3 天的訂單改為 X（逾期取消）
CREATE OR REPLACE PROCEDURE SP_CLOSE_EXPIRED_ORDERS AS
BEGIN
  UPDATE T_ORDER
     SET STATUS = 'X', UPDATED_AT = SYSDATE
   WHERE STATUS = 'P'
     AND CREATED_AT < SYSDATE - 3;
  COMMIT;
END;
/
```

**Prompt（對 Database Bot）**：

```text
依 db/ 下的 SQL 與 Java 中出現的 SQL，整理：
- 資料表與欄位清單，每個欄位標示「出現在哪一行」；沒出現過的欄位不要推測
- 每個 Stored Procedure：觸發方式、讀寫哪些表、業務意義、交易邊界（COMMIT 位置）
- ERD（Mermaid erDiagram），只畫有證據的欄位，其餘標「待 DBA 由資料字典補齊」
```

**輸出範例（示意）**：

```mermaid
erDiagram
    T_ORDER {
        string ORDER_NO "OrderDao.java:28"
        string CUST_ID "OrderDao.java:28"
        string STATUS "PKG_ORDER.sql:5-6"
        date CREATED_AT "PKG_ORDER.sql:7"
        date UPDATED_AT "PKG_ORDER.sql:5"
    }
```

> 📌 ERD 只有 5 個欄位，因為原始碼只證明了這 5 個。實際欄位、型別、主鍵要由 DBA 從資料字典（Oracle：`ALL_TAB_COLUMNS`；DB2：`SYSCAT.COLUMNS`）匯出後補齊——那是事實來源，不是 AI。

### 13.8 步驟 9：還原業務規則

**Prompt**：

```text
從 OrderDao 與 PKG_ORDER.sql 還原業務規則，用以下表格輸出，表頭固定：
| 編號 | 結論 | 證據 | 引用 | 信心 |
- 證據：相對路徑:起始行-結束行
- 引用：用反引號包住原文片段，必須是那幾行裡真的有的字
- 信心：高（直接讀到）、中（多處推論）、低（推測）
- 找不到依據的規則，證據寫「未找到依據」、信心寫「低」
```

### 13.9 步驟 10～11：分析 Batch 流程與外部系統介接

📄 `legacy-sample/batch/close_orders.sh`

```bash
#!/bin/sh
# 每日 23:30 由 cron 執行：呼叫 SP 後把結果檔以 SFTP 上傳到帳務系統
sqlplus -s "$ORDER_DB_USER@ORDERDB" @/opt/order/sql/call_close.sql
sftp -b /opt/order/batch/upload.txt billing@sftp.billing.corp.example
```

```mermaid
sequenceDiagram
    participant CRON as cron（23:30，依註解）
    participant SH as close_orders.sh
    participant DB as ORDERDB（Oracle）
    participant SFTP as sftp.billing.corp.example
    CRON->>SH: 執行（close_orders.sh:2，註解）
    SH->>DB: sqlplus 執行 call_close.sql（:3）
    Note over DB: SP_CLOSE_EXPIRED_ORDERS：P 且超過 3 天改為 X（PKG_ORDER.sql:4-7）
    SH->>SFTP: sftp -b upload.txt（:4）
```

> ⚠️ 「每日 23:30」只來自**註解**，不是實際的 crontab；`call_close.sql`、`upload.txt` 不在原始碼中。這三點在報告中必須標為「待確認」，並向維運單位調閱實際排程與檔案。

### 13.10 步驟 12～14：產生 UML、ERD 與系統規格

| 產出 | 來源 | 人工確認者 |
|---|---|---|
| Class／Component Diagram | 依賴表＋證據 | SD |
| Sequence Diagram | Call Graph＋證據 | SD |
| ERD、資料字典 | 原始碼證據＋DBA 匯出的資料字典 | DBA |
| 系統規格（現況） | 業務規則表＋介面清單 | SA |
| 新舊功能對照 | 現況規格＋新系統 SRS | SA、PM |

**新舊功能對照表範例（示意）**：

| 舊功能 | 證據 | 新系統對應 | 差異與決策 |
|---|---|---|---|
| 依客戶查訂單（無期間限制） | OrderDao.java:23-36 | FR-003（最近 90 天） | 行為改變，需業務確認（Q-01） |
| 逾期取消（P→X，3 天） | PKG_ORDER.sql:4-7 | 批次服務 BATCH-02 | 保留規則；改由應用程式排程 |
| SFTP 上傳帳務 | close_orders.sh:4 | 介面 IF-05 | 帳務系統是否改 API 待確認 |
| 訂單列表 JSP（未跳脫輸出） | list.jsp:5 | Vue 頁面 | 修正 XSS 風險 |

### 13.11 步驟 15：產生逆向工程報告並核對證據（✅ 已實測）

📄 `reverse/verify_evidence.py`

```python
"""核對 AI 逆向工程報告的證據：引用的檔案、行號與原文是否真的存在。

報告格式（Markdown 表格，欄位順序固定）：
| 編號 | 結論 | 證據 | 引用 | 信心 |
- 證據：相對路徑:起始行-結束行（或 :單行）；找不到依據時寫「未找到依據」
- 引用：以 `反引號` 包住的原文片段，必須出現在證據指定的行範圍內（忽略多餘空白）
- 信心：高／中／低；「高」必須附引用

用法：python verify_evidence.py <原始碼根目錄> <報告.md>
結束碼：0 = 全部通過，1 = 有問題
"""
from __future__ import annotations

import re
import sys
from pathlib import Path

EVIDENCE = re.compile(r"^(?P<path>[\w./-]+):(?P<start>\d+)(?:-(?P<end>\d+))?$")
NO_EVIDENCE = "未找到依據"


def norm(s: str) -> str:
    return re.sub(r"\s+", " ", s).strip()


def rows_of(report: str):
    for n, line in enumerate(report.splitlines(), 1):
        cells = [c.strip() for c in line.strip().strip("|").split("|")]
        if len(cells) != 5 or not re.match(r"^[A-Z]+-\d+$", cells[0]):
            continue  # 表頭、分隔線與其他內容略過
        yield n, cells


def check(root: Path, report_path: Path) -> list[str]:
    problems: list[str] = []
    rows = list(rows_of(report_path.read_text(encoding="utf-8")))
    if not rows:
        return ["no finding rows parsed; check the table format"]  # 有報告卻解析 0 筆，視為失敗
    for n, (fid, claim, evidence, quote, confidence) in rows:
        where = f"line {n} {fid}"
        if confidence not in ("高", "中", "低"):
            problems.append(f"{where}: confidence must be 高/中/低, got '{confidence}'")
        if evidence == NO_EVIDENCE:
            if confidence != "低":
                problems.append(f"{where}: no evidence, so confidence must be 低")
            continue
        m = EVIDENCE.match(evidence.strip("` "))
        if not m:
            problems.append(f"{where}: evidence '{evidence}' is not path:start-end")
            continue
        file = (root / m["path"]).resolve()
        if root.resolve() not in file.parents or not file.is_file():
            problems.append(f"{where}: file not found: {m['path']}")
            continue
        lines = file.read_text(encoding="utf-8", errors="replace").splitlines()
        start, end = int(m["start"]), int(m["end"] or m["start"])
        if not (1 <= start <= end <= len(lines)):
            problems.append(f"{where}: lines {start}-{end} out of range (file has {len(lines)})")
            continue
        quotes = re.findall(r"`([^`]+)`", quote)
        if confidence == "高" and not quotes:
            problems.append(f"{where}: confidence 高 needs a quoted snippet")
        window = norm(" ".join(lines[start - 1:end]))
        for q in quotes:
            if norm(q) not in window:
                problems.append(f"{where}: quote `{q}` not found in {m['path']}:{start}-{end}")
    print(f"findings checked: {len(rows)}")
    return problems


def main() -> int:
    sys.stdout.reconfigure(encoding="utf-8")
    problems = check(Path(sys.argv[1]), Path(sys.argv[2]))
    for p in problems:
        print("FAIL", p)
    print("RESULT:", "FAIL" if problems else "PASS")
    return 1 if problems else 0


if __name__ == "__main__":
    sys.exit(main())
```

好例（經人工修訂的報告）：

📄 `reverse/report-good.md`

```markdown
# 訂單模組逆向分析（示意：Legacy Analyzer 產出後經人工修訂）

| 編號 | 結論 | 證據 | 引用 | 信心 |
|---|---|---|---|---|
| BR-01 | 客戶等級 V 的訂單金額打 95 折 | src/main/java/com/example/order/OrderDao.java:13-14 | `if ("V".equals(level))` `amount.multiply(new BigDecimal("0.95"))` | 高 |
| BR-02 | 折扣前金額超過 100000 時再減 1000 | src/main/java/com/example/order/OrderDao.java:15-16 | `amount.compareTo(new BigDecimal("100000")) > 0` | 高 |
| BR-03 | 待處理（P）超過 3 天的訂單每日改為逾期取消（X） | db/PKG_ORDER.sql:4-7 | `SET STATUS = 'X'` `CREATED_AT < SYSDATE - 3` | 高 |
| IF-01 | 結帳結果以 SFTP 上傳帳務系統 | batch/close_orders.sh:4 | `billing@sftp.billing.corp.example` | 高 |
| SEC-01 | 訂單查詢以字串串接 SQL，有 SQL Injection 風險 | src/main/java/com/example/order/OrderDao.java:27-28 | `"SELECT ORDER_NO FROM T_ORDER WHERE CUST_ID = '" + customerId + "'"` | 高 |
| BR-04 | 取消訂單是否通知客戶 | 未找到依據 | | 低 |
```

壞例（未經審查的 AI 初稿，典型的五種幻覺）：

📄 `reverse/report-bad.md`

```markdown
# 訂單模組逆向分析（壞例：未經審查的 AI 初稿）

| 編號 | 結論 | 證據 | 引用 | 信心 |
|---|---|---|---|---|
| BR-01 | VIP 客戶打 9 折 | src/main/java/com/example/order/OrderDao.java:13-14 | `amount.multiply(new BigDecimal("0.90"))` | 高 |
| BR-02 | 金額超過 50000 再減 1000 | src/main/java/com/example/order/OrderDao.java:15-16 | | 高 |
| BR-03 | 逾期訂單會寄 Email 通知客戶 | src/main/java/com/example/order/NotifyService.java:20-30 | `mailSender.send(msg)` | 中 |
| BR-04 | 每日結帳在 23:00 執行 | batch/close_orders.sh:40 | `23:00` | 中 |
| BR-05 | 取消訂單會回補庫存 | 未找到依據 | | 中 |
```

```bash
python reverse/verify_evidence.py legacy-sample reverse/report-good.md
python reverse/verify_evidence.py legacy-sample reverse/report-bad.md
```

✅ 實測輸出：

```text
findings checked: 6
RESULT: PASS
findings checked: 5
FAIL line 5 BR-01: quote `amount.multiply(new BigDecimal("0.90"))` not found in src/main/java/com/example/order/OrderDao.java:13-14
FAIL line 6 BR-02: confidence 高 needs a quoted snippet
FAIL line 7 BR-03: file not found: src/main/java/com/example/order/NotifyService.java
FAIL line 8 BR-04: lines 40-40 out of range (file has 4)
FAIL line 9 BR-05: no evidence, so confidence must be 低
RESULT: FAIL
```

另外確認：格式不符（例如條列式）而解析出 0 筆的報告會被判定 FAIL（✅），不會因為「沒有東西可檢查」而通過。

> ⚠️ **工具管不到的部分**：`verify_evidence.py` 只證明「引用的原文真的在那裡」。壞例 BR-02 的結論寫「超過 50000」，即使補上正確的引用（`100000`），工具仍會 PASS——**結論與引用是否一致，必須由人判讀**。審查時逐條對照「結論」與「引用」兩欄。

### 13.12 步驟 16：人工確認及修正

| 角色 | 確認內容 | 簽核方式 |
|---|---|---|
| SA | 業務規則結論是否正確、待確認問題是否完整 | 報告每列加「確認者／日期」欄 |
| SD | 依賴、Call Graph、介面是否完整 | Review MR |
| PG | 指出的程式位置、潛在缺陷（例如 SQL Injection）是否屬實 | 開 Issue 追蹤 |
| DBA | 資料表、欄位、SP 的交易邊界 | 補資料字典 |

把報告與清冊一起放進 Git（例如 `docs/reverse/`），每次修改都走 MR；Bot 只能開 MR，合併由人負責。

### 13.13 確保程式碼、資料庫與客戶資料不外洩

| 資料 | 控制 |
|---|---|
| 原始碼 | 只給唯讀副本；先清除秘密；機密等級原始碼只能用自架模型 |
| 資料庫 | **不給 Bot 連正式資料庫**；只給 DDL、資料字典與去識別化的樣本資料 |
| 客戶資料 | 不放進 prompt、不放進 `/workspace`；測試資料一律假資料 |
| 對外 | Bot 網路政策 `allowlist_only`；規則 05；關閉網路研究服務 |
| 稽核 | 匯出逆向工作期間的 Activity，保存在專案文件 |

### AI 產出審查：逆向工程報告

| 壞例 | 怎麼抓 |
|---|---|
| 引用了不存在的檔案（`NotifyService.java`） | `verify_evidence.py`：file not found |
| 行號錯（`:40`，檔案只有 4 行） | `verify_evidence.py`：out of range |
| 數字被改（0.95 → 0.90） | `verify_evidence.py`：quote not found |
| 結論與引用不一致（引用 100000、結論寫 50000） | 人工逐條對照 |
| 把註解當事實（「每日 23:30 執行」） | 要求標示來源是註解，並向維運調閱 crontab |
| 推測的業務規則（「取消會回補庫存」） | 證據為「未找到依據」時信心只能是「低」 |

### 本章重點

- 先用規則式工具建立清冊，再讓 AI 分析；AI 的每個結論都要能對上證據。
- 證據格式固定（檔案:行號＋原文＋信心），才能機器核對。
- 機器核對「證據存在」，人核對「結論正確」，兩者缺一不可。

### 實務檢查清單

- [ ] 交給 AI 的原始碼是唯讀副本，且已清除秘密。
- [ ] `inventory.py`（或公司工具）的清冊已產出並納入版本控制。
- [ ] 所有逆向報告都通過 `verify_evidence.py`。
- [ ] 每條業務規則都有 SA 簽核；註解來源的資訊已向維運確認。
- [ ] 新舊功能對照表的差異都有業務決策紀錄。

## 第 14 章 OpenBot 輔助 Framework Upgrade 實戰

**案例**：第 13 章的訂單系統（Java 8、Spring Boot 2.7.x、`javax.*`）要升級到 **Java 21＋Spring Boot 3.5**，再評估 4.x。

版本基準（📖 2026-12-10 查證）：

| 項目 | 事實 | 出處 |
|---|---|---|
| Spring Boot 3.0 起 | 需要 Java 17+、Spring Framework 6、Jakarta EE 10（`javax.*` → `jakarta.*`） | Spring Boot 3.0 Migration Guide |
| 建議路徑 | 先升到最新 2.7.x，再升 3.x；可暫時加 `spring-boot-properties-migrator` | 同上 |
| 最新版本 | 4.2.0、4.1.3、4.0.10（2026-11-19）；3.x 最後一版 3.5.16 | GitHub Releases |
| 支援期 | 3.5 OSS 支援至 2026-06-30（已結束，商業延伸支援另計）；4.0 OSS 至 2026-12-31 | endoflife.date（第三方彙整，正式以 spring.io 為準） |
| OpenRewrite recipe | `org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_5`；4.x 有 `...boot4.UpgradeSpringBoot_4_0` | `rewrite-spring` |
| 工具版本 | rewrite-maven-plugin 6.88.0、rewrite-spring 6.79.0 | GitHub Releases |

> ⚠️ **授權**：rewrite-maven-plugin 為 Apache-2.0，但 `rewrite-spring` 同時有 Apache-2.0 與 **Moderne Source Available License**，部分 recipe 適用後者（哪些 recipe 屬 MSAL ⚠️ 待確認）。引入前請法務確認。

> ⚠️ **路徑建議**：3.5 的 OSS 支援已結束，以「3.5 為中繼站、盡快到 4.x」規劃；兩段各自完整測試，不要一次跳兩個大版本。

### 14.1 升級流程總覽

```mermaid
flowchart TB
    A["1. 盤點<br/>Source Analysis＋Dependency Agent"] --> B["2. Breaking Changes 分析"]
    B --> C["3. 升級計畫（人工核准）"]
    C --> D["4. 建立分支、Tag、備份"]
    D --> E["5. 錄製升級前快照（golden master）"]
    E --> F["6. Migration Agent：OpenRewrite dryRun → run"]
    F --> G["7. 編譯、單元測試、整合測試"]
    G --> H["8. 升級後快照比對"]
    H -->|有差異| I{"差異是否預期？"}
    I -->|否| F
    I -->|是，記錄| J["9. Security＋效能測試"]
    H -->|無差異| J
    J --> K["10. Migration Report"]
    K --> L["11. Review Agent＋人工核准"]
    L --> M["12. 部署計畫：SIT → UAT → Pre-Prod → Prod"]
```

### 14.2 步驟 1～7：建立 Migration Bot 與各角色 Agent

| Agent | 實作 | 權限 |
|---|---|---|
| Migration Bot（協調） | tenant `migration-planner`（外部 AG-UI，第 12 章） | 只讀＋產出計畫 |
| Source Analysis Agent | `legacy-analyzer`（第 8、13 章） | 唯讀原始碼 |
| Dependency Agent | built-in `architect`＋Shell 執行 `mvn dependency:tree` | Isolated、`allowlist_only`（公司 Maven 鏡像） |
| Migration Agent | built-in `backend`，在 `ai/upgrade-sb3` 分支 | 工作分支寫入；規則 02 擋推送 |
| Test Agent | built-in `test` | 執行測試、快照比對 |
| Security Agent | built-in `security` | 讀 SCA 報告 |
| Review Agent | built-in `reviewer` | 唯讀（規則 03） |

### 14.3 步驟 8～10：分析原始碼、Dependency 與 Breaking Changes

**Prompt（Dependency Agent）**：

```text
在 /workspace/order-system（唯讀副本）執行：
  mvn -q -B dependency:tree -DoutputFile=deps.txt
  mvn -q -B versions:display-dependency-updates -DoutputFile=updates.txt
產出表格：| groupId:artifactId | 目前版本 | 是否為 Spring Boot 管理 | 3.5 對應版本 | 是否有 javax 依賴 | 證據（deps.txt 行號） |
特別標出：javax.servlet、javax.persistence、javax.validation、javax.annotation、javax.xml.bind、
javax.ws.rs 的使用者，以及 Spring Boot 3 已移除或改名的 starter。
注意：javax.naming、javax.sql、javax.crypto 等屬於 JDK，不需改名。
```

**Prompt（Source Analysis Agent）**：

```text
用 search_code 找出以下寫法並附「檔案:行號」：
1. import javax.(servlet|persistence|validation|annotation|xml.bind|ws.rs)
2. WebSecurityConfigurerAdapter（Spring Security 6 已移除）
3. 依賴「路徑結尾斜線」的 @RequestMapping（Spring Framework 6 預設不再匹配結尾斜線）
4. 使用 spring.* 屬性中 3.x 已改名的項目（列出你讀到的屬性與行號，改名對照以官方文件為準，讀不到寫待確認）
不要修改任何檔案。
```

**Breaking Changes 清單範例（示意，依 13 章清冊）**：

| # | 項目 | 影響檔案（證據） | 處理方式 | 自動化 |
|---|---|---|---|---|
| BC-01 | `javax.servlet.*` → `jakarta.servlet.*` | OrderServlet.java:4-7 | OpenRewrite | ✓ |
| BC-02 | Servlet 改為 Spring MVC Controller | OrderServlet.java:10-20 | 人工重構（或保留 Servlet＋jakarta） | ✗ |
| BC-03 | JSP 在 Spring Boot 可執行 jar 的限制 | list.jsp | 改為 Vue 前端（第 12 章）或 war 部署 | ✗ |
| BC-04 | 字串串接 SQL | OrderDao.java:27-28 | 參數化（安全修正，與升級分開 commit） | ✗ |
| BC-05 | `javax.naming`、`javax.sql` | Db.java:3-5 | **不需修改**（JDK） | — |
| BC-06 | 結尾斜線 `/orders/` 不再匹配 | 由快照比對發現 | 前端改呼叫 `/orders`，或明確設定 | ✗ |

### 14.4 步驟 11：建立升級計畫（需人工核准）

```text
# 升級計畫書（Migration Bot 產出，Architect 核准）
階段 0：2.7.x 最新版＋Java 17 編譯（不改框架），全部測試通過
階段 1：Java 21＋Spring Boot 3.5（OpenRewrite UpgradeSpringBoot_3_5）
階段 2：手動處理 BC-02、BC-03、BC-06
階段 3：效能與安全測試、UAT
階段 4：評估 Spring Boot 4.x（另立計畫）
每階段：獨立分支、獨立 MR、可單獨回復
回復：每階段開始前打 tag；資料庫無 schema 變更（若有，另附 rollback 腳本）
```

### 14.5 步驟 12：執行程式碼修改（Git Branch、Commit、Tag、Backup）

```bash
# 開始前：分支、tag、備份
git switch -c ai/upgrade-sb3
git tag -a pre-sb3-upgrade -m "Spring Boot 2.7 baseline before upgrade"
git push origin pre-sb3-upgrade          # 由開發人員執行；Bot 不推送（規則 02）

# 1) 先 dryRun：只產生 patch，不改檔案（🧪 未實跑）
mvn -U -B org.openrewrite.maven:rewrite-maven-plugin:6.88.0:dryRun \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:6.79.0 \
  -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_5
# 產出 target/rewrite/rewrite.patch，人工檢視後再執行 run

# 2) 套用
mvn -U -B org.openrewrite.maven:rewrite-maven-plugin:6.88.0:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:6.79.0 \
  -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_5
git add -A && git commit -m "chore(upgrade): apply OpenRewrite UpgradeSpringBoot_3_5"
```

**Commit 規則**：

| Commit | 內容 | 理由 |
|---|---|---|
| 1 | 只有 OpenRewrite 自動修改 | 可整個 revert；Review 時知道「這是機器改的」 |
| 2..n | 每個 Breaking Change 一個 commit | 問題可二分搜尋（`git bisect`） |
| 安全修正 | 獨立 commit／MR（例如 BC-04） | 不和升級混在一起審查 |

**Prompt（Migration Agent）**：

```text
在 ai/upgrade-sb3 分支：
1. 檢視 target/rewrite/rewrite.patch，列出每個檔案的修改類型（import 改名、屬性改名、依賴升級）
2. 執行 mvn -q -B -DskipTests compile，貼出完整錯誤
3. 每修一個編譯錯誤就 commit 一次，訊息格式 fix(upgrade): <BC 編號> <說明>
4. javax.naming / javax.sql / javax.crypto 不要改
5. 不要推送、不要修改 pom.xml 中 Spring Boot 以外的版本，除非編譯錯誤需要（需說明理由）
```

### 14.6 步驟 13～14：自動化測試與升級前後比對（✅ 比對工具已實測）

單元與整合測試之外，**最能抓出行為改變的是 golden master 比對**：升級前後對同一組 API 請求錄製回應，逐欄位比較。

📄 `upgrade/compare_snapshots.py`

```python
"""升級前後 API 回應比對（golden master）：同一組請求在舊版與新版的 JSON 回應必須相同。

目錄結構：<before>/<案例>.json 與 <after>/<案例>.json（由同一支錄製腳本對兩個環境產生）
會變動的欄位（時間戳、追蹤 id）列在 --ignore，以 JSON 路徑表示，例如 $.meta.timestamp、$.items[*].updatedAt

用法：python compare_snapshots.py <before 目錄> <after 目錄> [--ignore 路徑 ...]
結束碼：0 = 全部相同，1 = 有差異或缺檔
"""
from __future__ import annotations

import json
import re
import sys
from pathlib import Path


def matches(path: str, patterns: list[str]) -> bool:
    for p in patterns:
        rx = "^" + re.escape(p).replace(r"\[\*\]", r"\[\d+\]") + "$"
        if re.match(rx, path):
            return True
    return False


def diff(a, b, path: str, ignore: list[str], out: list[str]) -> None:
    if matches(path, ignore):
        return
    if type(a) is not type(b):
        out.append(f"{path}: type {type(a).__name__} -> {type(b).__name__}")
    elif isinstance(a, dict):
        for k in sorted(set(a) | set(b)):
            if k not in a:
                out.append(f"{path}.{k}: added")
            elif k not in b:
                out.append(f"{path}.{k}: removed")
            else:
                diff(a[k], b[k], f"{path}.{k}", ignore, out)
    elif isinstance(a, list):
        if len(a) != len(b):
            out.append(f"{path}: length {len(a)} -> {len(b)}")
        for i, (x, y) in enumerate(zip(a, b)):
            diff(x, y, f"{path}[{i}]", ignore, out)
    elif a != b:
        out.append(f"{path}: {json.dumps(a, ensure_ascii=False)} -> {json.dumps(b, ensure_ascii=False)}")


def main() -> int:
    sys.stdout.reconfigure(encoding="utf-8")
    before, after = Path(sys.argv[1]), Path(sys.argv[2])
    ignore = sys.argv[sys.argv.index("--ignore") + 1:] if "--ignore" in sys.argv else []
    names = sorted({p.name for p in before.glob("*.json")} | {p.name for p in after.glob("*.json")})
    if not names:
        print("FAIL no snapshots found")  # 沒有快照不能算通過
        return 1
    bad = 0
    for name in names:
        if not (before / name).exists() or not (after / name).exists():
            print(f"FAIL {name}: missing on one side")
            bad += 1
            continue
        out: list[str] = []
        diff(json.loads((before / name).read_text(encoding="utf-8")),
             json.loads((after / name).read_text(encoding="utf-8")), "$", ignore, out)
        if out:
            bad += 1
            print(f"FAIL {name}")
            for line in out:
                print(f"     {line}")
        else:
            print(f"ok   {name}")
    print(f"RESULT: {'FAIL' if bad else 'PASS'} ({len(names)} cases, {bad} different)")
    return 1 if bad else 0


if __name__ == "__main__":
    sys.exit(main())
```

範例快照（虛構）：`snapshots-sample/before/*.json` 是 2.7 版的回應，`after/*.json` 是 3.5 版。

📄 `upgrade/snapshots-sample/before/discount-vip.json`

```json
{"customerLevel": "V", "amount": 120000, "payable": 113000.00, "meta": {"timestamp": "2026-12-01T10:00:00Z", "traceId": "a1"}}
```

📄 `upgrade/snapshots-sample/after/discount-vip.json`

```json
{"customerLevel": "V", "amount": 120000, "payable": 113000.00, "meta": {"timestamp": "2026-12-10T09:30:00Z", "traceId": "b7"}}
```

📄 `upgrade/snapshots-sample/before/orders-by-customer.json`

```json
{"items": [{"orderNo": "ORD-0001", "updatedAt": "2026-12-01T10:00:00Z"}, {"orderNo": "ORD-0002", "updatedAt": "2026-12-01T10:00:01Z"}]}
```

📄 `upgrade/snapshots-sample/after/orders-by-customer.json`

```json
{"items": [{"orderNo": "ORD-0001", "updatedAt": "2026-12-10T09:30:00Z"}, {"orderNo": "ORD-0002", "updatedAt": "2026-12-10T09:30:01Z"}]}
```

📄 `upgrade/snapshots-sample/before/orders-trailing-slash.json`

```json
{"status": 200, "body": {"items": [{"orderNo": "ORD-0001"}]}}
```

📄 `upgrade/snapshots-sample/after/orders-trailing-slash.json`

```json
{"status": 404, "body": {"type": "about:blank", "title": "Not Found", "status": 404, "instance": "/orders/"}}
```

```bash
python upgrade/compare_snapshots.py upgrade/snapshots-sample/before upgrade/snapshots-sample/after \
  --ignore '$.meta.timestamp' '$.meta.traceId' '$.items[*].updatedAt'
```

✅ 實測輸出：

```text
ok   discount-vip.json
ok   orders-by-customer.json
FAIL orders-trailing-slash.json
     $.body.instance: added
     $.body.items: removed
     $.body.status: added
     $.body.title: added
     $.body.type: added
     $.status: 200 -> 404
RESULT: FAIL (3 cases, 1 different)
```

不加 `--ignore` 時三個案例都會因時間戳不同而失敗（✅），所以「忽略哪些欄位」本身也要經過審查，**不可為了讓結果變綠而把業務欄位加進忽略清單**。

**Prompt（Test Agent）**：

```text
1. 在 tag pre-sb3-upgrade 啟動舊版（SIT-A），在 ai/upgrade-sb3 啟動新版（SIT-B）
2. 用 tests/golden/requests.txt 的 50 個請求分別錄製到 before/ 與 after/
3. 執行 compare_snapshots.py，忽略清單只能包含 timestamp、traceId、updatedAt
4. 每個 FAIL 案例：判斷是否為預期的框架行為改變，附上官方文件依據；無法判斷的標「需人工確認」
```

### 14.7 步驟 15：產生 Migration Report

```markdown
# Migration Report：order-system Spring Boot 2.7 → 3.5（示意）
## 摘要
- 自動修改：OpenRewrite 32 個檔案（commit a1b2c3d）
- 人工修改：BC-02、BC-03、BC-06（3 個 commit）
- 測試：單元 214/214、整合 38/38、golden master 50 案例 49 相同、1 預期差異（BC-06）
## 預期的行為差異
| 案例 | 差異 | 原因 | 決策 | 核准 |
|---|---|---|---|---|
| orders-trailing-slash | 200 → 404 | Spring Framework 6 預設不匹配結尾斜線 | 前端改 /orders | Architect 王○○ 2026-12-15 |
## 安全
- SCA：升級後 Critical 0、High 0（升級前 High 3）
## 回復計畫
- 程式：部署 tag pre-sb3-upgrade 的映像
- 資料庫：本次無 schema 變更
```

### 14.8 步驟 16～17：人工核准與部署計畫

| 關卡 | 核准者 | 條件 |
|---|---|---|
| MR 合併 | Reviewer（人）＋Architect | Review Agent 意見已處理；測試全過；快照差異都有決策 |
| SIT | QA | 回歸測試通過 |
| UAT | 業務單位 | 驗收案例通過 |
| Pre-Prod | DevOps＋資安 | 效能測試（與升級前基準比較）、弱點掃描 |
| Prod | 變更管理委員會 | 部署計畫、回復計畫、維護窗口 |

> ⚠️ **AI Agent 不得**：直接修改正式環境、執行正式資料庫變更、部署正式系統、合併到受保護分支。這些動作由人透過 CI/CD 與變更管理流程執行。

### 14.9 升級檢查表

| # | 項目 | 完成 |
|---|---|---|
| 1 | 已打 baseline tag、已備份（含資料庫，若有 schema 變更） | [ ] |
| 2 | Dependency 清單與 Breaking Changes 清單有證據行號 | [ ] |
| 3 | 升級計畫已核准，分階段、每階段可回復 | [ ] |
| 4 | OpenRewrite 先 dryRun，patch 已人工檢視 | [ ] |
| 5 | `javax.naming`／`javax.sql` 等 JDK 套件未被誤改 | [ ] |
| 6 | 自動修改與人工修改分開 commit | [ ] |
| 7 | 單元、整合、golden master 全部執行，差異都有決策 | [ ] |
| 8 | 忽略欄位清單經審查，只含非業務欄位 | [ ] |
| 9 | SCA／SAST 與效能測試與升級前比較 | [ ] |
| 10 | Migration Report 完成並經 Review Agent 與人工核准 | [ ] |
| 11 | 部署計畫含回復步驟與維護窗口 | [ ] |
| 12 | `rewrite-spring` 的授權已由法務確認 | [ ] |

### AI 產出審查：升級建議

| 壞例 | 問題 | 怎麼抓 |
|---|---|---|
| 把 `javax.sql.DataSource` 改成 `jakarta.sql.DataSource` | JDK 套件不存在 jakarta 版 | 編譯失敗；`inventory.py` 的 javax-import 清單不含它 |
| 「Spring Boot 3.9 已發佈」 | 版本不存在 | `gh release list -R spring-projects/spring-boot` |
| 一次跳 2.7 → 4.2 | 無法定位問題 | 要求分階段計畫 |
| 把 `$.status` 加進忽略清單 | 掩蓋行為改變 | 審查 `--ignore` 參數 |
| 「測試都通過」但沒附輸出 | 無法驗證 | 要求貼出指令與輸出 |

### 本章重點

- 分階段、分 commit、先 dryRun；每階段有 tag 與回復方式。
- golden master 比對抓出單元測試抓不到的行為改變；忽略清單要審查。
- AI 負責盤點、修改草稿、比對與報告；核准與部署由人與 CI/CD 負責。

### 實務檢查清單

- [ ] 14.9 的 12 項全部完成。
- [ ] Migration Report 已存入專案文件庫並附核准紀錄。
- [ ] 已排定 Spring Boot 4.x 的後續升級評估。

## 第 15 章 Agent Skills、Memory、Knowledge 與 RAG

### 15.1 名詞與歸屬

| 能力 | 是什麼 | 歸屬 | 授權 |
|---|---|---|---|
| Agent Instructions | Bot 的角色與規範（`system_prompt`、`instructions`、`role_description`） | OpenBot | MIT |
| Agent Skills | 可重複使用的「做事方法」：說明＋需要的工具（`serverId/toolName`） | OpenBot（人寫的、tenant `skills.yaml`）；Intelligence（自動學習產生的） | 人寫的不需 Intelligence |
| Knowledge Base／RAG | 以檢索取得文件內容再回答 | **OpenBot 沒有內建 RAG**；Knowledge Bot 讀的是它 grants 能碰到的來源（Google Drive、Notion、MCP） | 外部平台自行評估 |
| Vector Database／Embedding | RAG 的索引 | 外部平台；Intelligence 的 Memory 有 embeddings server（bundle，僅 amd64） | 依產品 |
| Long-term Memory | Bot 記得的「關於你和你的工作的事實」 | Intelligence（有 `features.memory` 授權時）；否則存 OpenBot 自己的表；**personal edition 沒有 Memory** | Intelligence |
| Short-term／Conversation Memory | 對話內容（threads） | Intelligence | Intelligence |
| Automatic Learning | 從完成的對話與錄製中提出 Skill，經審核後發佈給 Bot | Intelligence（需含 `self_learning` 的 license） | Intelligence（方案是否包含 ⚠️ 見 1.11） |
| Knowledge Governance | 誰能新增、核准、分享知識 | OpenBot（Skills 頁、Admin → Automatic learning） | — |

> ⚠️ `knowledge.yaml` 在 v1.2.14 會被驗證但**沒有任何元件讀取**（舊的連接器用單一服務帳號索引整個 Drive，回答時不分提問者，已被移除）。不要把它當成知識庫設定。

### 15.2 Agent Instructions 與 Skills

**Skills 的價值**：Bot 授權超過 12 個工具時，OpenBot 每次 run 只提供「與訊息相符的 Skill」所需的工具。沒有 Skill 就無法收斂，模型會面對一大堆工具而選錯。

| 來源 | 位置 | 誰看得到 |
|---|---|---|
| 人寫的 Skill | Skills 頁（`/admin/skills/new` 等） | 依分享設定 |
| tenant 套件 Skill | `skills.yaml`，開機時成為 deployment skill | 所有人在 `/` 選單看得到；哪些 Bot 帶著它由 Admin 決定 |
| 學到的 Skill | Automatic learning → Proposed skills → Approve and publish | 依 Learning container 與分享設定 |

`skills.yaml` 的規則（📖）：slug 為 2～40 個小寫英數與連字號；`tools` 是 `serverId/toolName`；**寫在這裡不等於授權**（實際提供的工具＝Skill 宣告 ∩ Bot grants）；`skill-creator` 這個 slug 有特殊用途，出貨時要同時授權給某個 Bot。

### 15.3 Memory

- **內容**：誰在你的團隊、哪張試算表是「那張表」、你的偏好等事實；可從連接的 App 匯入（`initiator_kind = memory`）。
- **預設**：`OPENBOT_MEMORY_SOURCE_DEFAULTS` 預設 off（舊版預設會把連接的 App 當成 Memory 來源）；Helm `config.memory.researchDefaults` 預設 true。
- **企業建議**：Memory 中可能出現個資與內部資訊，要納入資料分類與保存期限；Memory 存在 Intelligence 時，刪除與保存依 Intelligence 的機制。

### 15.4 Automatic Learning：預設開啟，要先決定

依 `docs/automatic-learning.md`（📖）：

1. **預設開啟**：沒有任何設定時，server 會自動把 Intelligence 專案的 `openbot` container 設為預設，**完成的對話（含頻道、routines、交辦）開始送進 Learning 分析**。關閉：`OPENBOT_LEARNING_AUTO_ASSIGN=false`（Helm `config.learning.autoAssign: false`），或在 **Admin → Automatic learning** 存一個 off 設定。
2. **審核**：team edition 中，排程分析與開啟 Learning **都不會自動核准 Skill**；管理員在 **Proposed skills** 看 SKILL.md、提出原因、來源對話後按 **Approve and publish** 或 **Reject**。personal edition 的 **Approve new skills automatically** 預設開。
3. **錄製**：OpenBot Recorder 的錄製存在每個人的 Learning container；**錄製無法從 OpenBot 刪除**，人員離開後仍留在 container。（Recorder 擴充已於 2026-12-08 Deprecated。）
4. **稽核**：`learning.sharing_changed`、`learning.skill_opened`、`learning.skill_closed`、自動指派時的 `configuration.changed`。

> ⚠️ **金融業建議**：PoC 階段先關閉 Automatic Learning（`OPENBOT_LEARNING_AUTO_ASSIGN=false`），待資料保存、刪除、授權範圍確認後再開；開啟後由指定的知識管理者審核每個 Proposed skill。

### 15.5 OpenBot、Intelligence 與外部 RAG 平台的關係

```mermaid
flowchart LR
    subgraph OB["OpenBot"]
        BOT["Bot"]
        SK["Skills（人寫／套件）"]
        GR["grants"]
    end
    subgraph INT["CopilotKit Intelligence（另行授權）"]
        TH["threads"]
        MEM["Memory"]
        LRN["Learning → 學到的 Skills"]
    end
    subgraph KB["企業知識平台（外部）"]
        RAG["RAG 服務<br/>向量資料庫＋權限過濾"]
        MCPKB["standards-kb MCP Server"]
    end
    BOT --> SK
    SK -->|"tools: standards-kb/search"| GR
    GR --> MCPKB
    MCPKB --> RAG
    BOT <--> TH
    BOT <--> MEM
    LRN -->|"審核後發佈"| BOT
```

**建議架構**：規範與技術文件放在企業自己的 RAG 平台（依提問者權限過濾），以 MCP Server 提供 `search`、`read` 工具；Skill 寫「什麼時候查、怎麼引用」，不放規範全文。這樣：

- 知識有單一來源與版本控管；
- 權限依提問者（MCP OAuth 每人身分）；
- 換掉 OpenBot 或 Intelligence 不影響知識庫。

### 15.6 公司內部技術知識庫案例

以 Skills＋知識庫 MCP 涵蓋 Java、Spring Boot、Vue、Database、API、Security Coding Standard（✅ 合併到第 12 章套件後以 `validate_tenant.py` 驗證為 PASS；🧪 `standards-kb` MCP Server 為假設的企業服務，本手冊未實作）：

📄 `tenant/examples/skills-standards.yaml`

```yaml
# 公司技術規範 Skills 範例：規範全文放在知識庫（standards-kb MCP Server），Skill 只寫「怎麼用」
# 套用方式：把 skills 下的項目合併到 tenant 套件的 skills.yaml
skills:
  - slug: java-coding-standard
    title: Java 開發規範
    summary: 撰寫或審查 Java 程式時，先查公司 Java 規範並引用條號。
    instructions: >-
      撰寫或審查 Java 程式前，用 standards-kb/search 查詢「JAVA-」開頭的條文，
      回答時引用條號（例如 JAVA-003 金額處理）。查不到條文時說明「公司規範未涵蓋」，不要自行補充規定。
    tools:
      - standards-kb/search
      - standards-kb/read
  - slug: spring-boot-standard
    title: Spring Boot 開發規範
    summary: 分層、例外處理、設定檔與測試的公司規定。
    instructions: >-
      查詢「SB-」開頭的條文；Controller 不寫商業邏輯、錯誤回應用 ProblemDetail、設定值不得寫死秘密。
    tools:
      - standards-kb/search
  - slug: vue-standard
    title: Vue 開發規範
    summary: 元件、狀態管理、API 呼叫與安全的公司規定。
    instructions: >-
      查詢「VUE-」開頭的條文；禁止以 v-html 顯示使用者輸入，API 呼叫集中於 api 目錄。
    tools:
      - standards-kb/search
  - slug: database-standard
    title: 資料庫開發規範
    summary: 命名、索引、DDL 變更與回復腳本的公司規定。
    instructions: >-
      查詢「DB-」開頭的條文；所有 DDL 必須附回復腳本與資料量評估。
    tools:
      - standards-kb/search
  - slug: api-standard
    title: API 開發規範
    summary: REST 路徑、版本、錯誤格式與分頁的公司規定。
    instructions: >-
      查詢「API-」開頭的條文；錯誤格式 RFC 9457，分頁使用 cursor 與 limit。
    tools:
      - standards-kb/search
  - slug: secure-coding-standard
    title: Security Coding Standard
    summary: OWASP Top 10 對應的公司安全程式規範。
    instructions: >-
      查詢「SEC-」開頭的條文；發現問題時寫出 CWE 編號與條號。
    tools:
      - standards-kb/search
```

SDLC 文件與系統架構文件的做法相同：文件放在知識平台、Skill 告訴 Bot 何時查與如何引用。

**知識庫內容規格（給知識管理者）**：

| 欄位 | 範例 | 用途 |
|---|---|---|
| 條號 | `JAVA-003` | 讓 Bot 與審查者引用 |
| 標題 | 金額處理 | 檢索 |
| 規定 | 金額一律使用 `BigDecimal`，禁止 `double` | 本文 |
| 理由 | 浮點誤差 | 讓 Bot 解釋 |
| 好例／壞例 | 程式片段 | 讓 Bot 對照 |
| 版本、生效日、負責人 | 2.1、2026-07-01、架構組 | 治理 |

### 15.7 Knowledge Governance

| 活動 | 負責 | 控制 |
|---|---|---|
| 新增或修改規範 | 架構組 | 知識平台的版本控管與審核 |
| 新增 Skill（套件） | 平台管理者 | `skills.yaml` 走 MR；`validate_tenant.py` |
| 核准學到的 Skill | 知識管理者 | Proposed skills 逐一審核；拒絕原因記錄 |
| 分享個人 Skill | 管理員核准 | Sharing requests |
| 定期檢視 | 每季 | 刪除過期 Skill；比對 Skill 與最新規範 |

### AI 產出審查：學到的 Skill 與知識引用

| 壞例 | 問題 | 怎麼抓 |
|---|---|---|
| Skill 內容把某次對話的特例當通則（「所有查詢都限 90 天」） | 錯誤知識擴散到所有 Bot | 審核時看「來源對話」是否只有一次 |
| Skill 寫進內部網址、帳號 | 洩漏 | 審核清單：不得含秘密與內部位址 |
| Bot 引用「JAVA-099」但知識庫沒有 | 幻覺 | 要求附條文原文；抽查 |
| Skill 宣告的工具名稱打錯 | 工具不會出現 | `validate_tenant.py` 檢查格式；上線後在 Bot 測一次 |

### 本章重點

- OpenBot 沒有內建 RAG；知識放企業平台、以 MCP 提供，Skill 負責「怎麼用」。
- Memory、threads、Learning 都在 Intelligence，受其授權與保存規則約束。
- Automatic Learning 預設開啟，先決定要不要用、誰審核。

### 實務檢查清單

- [ ] 已決定 Automatic Learning 開或關，並設定 `OPENBOT_LEARNING_AUTO_ASSIGN`。
- [ ] 已指定 Proposed skills 的審核人與審核標準。
- [ ] 規範知識庫有條號、版本、負責人，並以 MCP 提供。
- [ ] Memory 已納入資料分類與保存期限規範。
- [ ] 不再使用 `knowledge.yaml` 當作知識設定。

## 第 16 章 Routines 與自動化工作流程

### 16.1 Routines 是什麼

Routine 是「持續有效的指示」：Bot 依排程自己執行，結果像一般訊息一樣出現在頻道或對話中（📖 `docs/routines.md`）。Routines、Goals（有目標要達成的 routine）、Proactive checks（只通知、不動作）在 UI 上是同一份清單：主選單 **Routines**（`/routines`）與每個 Bot 的 Routines 頁（`/bots/<id>/routines`）。

| 規則 | 內容 | 為什麼 |
|---|---|---|
| 建立方式 | 主選單 Routines 頁上方的輸入框用一句話描述（`@` 指定 Bot）；或在某個 Bot 的 Routines 頁按 **New routine**（`/routines/new`）逐欄填寫；或請 Bot 在對話中建立 | 主選單的 Routines 頁沒有 New routine 按鈕，用輸入框 |
| 最小間隔 | **每 15 分鐘** | 防止模型被說服「每分鐘執行」 |
| 每人上限 | **20 個啟用中的 routine** | 避免不知不覺累積大量背景工作 |
| 執行身分 | **建立者本人**，使用建立者的 grants | 稽核中 `actor` 是建立者、`initiator_kind = routine` |
| 失敗處理（fatigue rule） | 成功後的第一次失敗發一則訊息；**連續 10 次失敗自動關閉**並再發一則 | 不是重試策略；重試由工作佇列處理 |
| 錯過的時段 | **跳過不補跑** | 停機一個月後不會補發 30 份舊報告 |
| 誰觸發 | server 自己（PostgreSQL advisory lock 的 leader 每 30 秒找到期項目；各 server 每次領 5 個） | 不需要另外的 worker |
| 工具 | `create_routine`、`update_routine`、`delete_routine` 每個 Bot 都有，**不能關閉或移除**（回 403） | `delete_routine` 依 Approvals 的刪除規則詢問 |
| 管理員 | Admin → Routines 可對所有人開關 proactivity 並設限制；**目前沒有管理員檢視他人 routines 的頁面** | 以稽核紀錄（Nobody watching）追蹤 |

### 16.2 API 與欄位

`POST /api/v2/organizations/{organizationId}/routines`（`CreateRoutineRequest`）：

| 欄位 | 說明 |
|---|---|
| `botId` | 執行的 Bot |
| `conversationId` | 結果送到哪個對話／頻道 |
| `instruction` | 指示（≤ 2000 字） |
| `title` | 名稱（≤ 100 字） |
| `cron` | 5 欄位：分 時 日 月 星期 |
| `timezone` | IANA 時區，預設 UTC（**台灣請設 `Asia/Taipei`**） |
| `goalId` | 執行的 goal（選填） |

```bash
ORG=default
curl -fsS -X POST "https://openbot.corp.example.com/api/v2/organizations/$ORG/routines" \
  -H "Authorization: Bearer $OPENBOT_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
        "botId": "REPLACE_WITH_BOT_ID",
        "conversationId": "REPLACE_WITH_CONVERSATION_ID",
        "title": "每日建置狀態",
        "instruction": "讀取 order-platform 最近 24 小時的 CI 結果，列出失敗的 pipeline 與失敗步驟，附連結。沒有失敗就回報一行「全部成功」。",
        "cron": "30 8 * * 1-5",
        "timezone": "Asia/Taipei"
      }'
```

> 🧪 本手冊未實際呼叫；`POST /routines/read` 可以把一句話解析成 routine 欄位但不寫入，適合先預覽。

### 16.3 設計原則：無人值守時只讀、只報告

Routine 執行時沒有人看著，第 11 章規則 01 會擋下所有 Shell 指令（`initiator.kind != "person"`）。因此本章案例一律採用：

> **掃描、建置、測試由 CI 執行並產生報告 → Bot 以唯讀工具讀報告 → 整理後通知人。**

這也符合「AI 不直接操作」的原則：Routine 只負責彙整與提醒。

### 16.4 八個案例

| # | 案例 | Bot | cron（Asia/Taipei） | 讀取來源（唯讀） | 輸出 |
|---|---|---|---|---|---|
| 1 | 每日程式碼品質檢查 | Reviewer | `0 8 * * 1-5` | SonarQube 報告（MCP 或 Composio） | 新增的 Blocker／Critical 清單 |
| 2 | 每日 Security Scan 摘要 | Security | `15 8 * * 1-5` | CI 的 SAST 報告 | 新弱點，依 CWE 分組 |
| 3 | 每週 Dependency Scan | Security | `0 9 * * 1` | SCA 報告、Renovate MR 清單 | 需升級的套件與風險 |
| 4 | 每週 Framework Release 整理 | Architect | `0 10 * * 5` | Spring、Vue、Java 官方 Release 頁（網路政策允許的網域） | 中文摘要＋對專案的影響 |
| 5 | 每日建置狀態 | DevOps | `30 8 * * 1-5` | CI 結果 | 失敗清單 |
| 6 | 專案進度報告 | PM | `0 17 * * 5` | Jira（Composio，Personal） | 本週完成／延遲／風險 |
| 7 | 技術文件更新檢查 | SA | `0 9 1 * *` | 文件庫最後修改時間 | 超過 90 天未更新的文件 |
| 8 | Legacy 分析任務 | legacy-analyzer | `0 2 * * 6` | 唯讀原始碼（新 commit） | 逆向報告增量＋`verify_evidence.py` 待辦 |

**建立方式（Routines 頁輸入框）**：

```text
@Architect 每週五早上 10 點，整理過去一週 Spring Boot、Spring Framework、Vue、OpenJDK 的官方 Release Notes，
用繁體中文列出：版本、發佈日、重點變更、是否影響我們的 order-platform（依 pom.xml 與 package.json 的版本判斷），
每一點都附官方網址。沒有新版本就回報「本週無更新」。
```

```text
@Security 每週一早上 9 點，讀取 order-platform 最新的 SCA 報告，列出 Critical 與 High 的套件、
目前版本、修正版本、CVE 編號與是否已有 Renovate MR。只整理報告內容，不要修改任何檔案。
```

> 📌 案例 4 需要瀏覽外部網站：Architect Bot 的網路政策用 `defaults_plus_allowlist` 或把 `spring.io`、`github.com`、`openjdk.org`、`vuejs.org` 等加入允許清單。

### 16.5 排程管理、失敗處理與稽核

| 主題 | 做法 |
|---|---|
| 命名 | `title` 以「[團隊] 用途」命名，例如「[訂單] 每日建置狀態」 |
| 時區 | 一律 `Asia/Taipei`；跨國團隊在 title 註明 |
| 權限繼承 | 以建立者身分執行：**同仁離職前要移轉或關閉他的 routines**；建議由「服務帳號型」的負責人建立團隊共用 routine |
| 失敗 | 第一次失敗會通知；連續 10 次自動關閉。常見原因：OAuth token 過期（重新連接）、網站改版、報告路徑變更 |
| 稽核 | Activity 篩選 **Nobody watching**，或 `initiatorKind = routine`；每月檢視一次 |
| 數量 | 每人 20 個上限；團隊共用的 routine 集中由專案負責人建立 |

### AI 產出審查：Routine 的產出

| 壞例 | 問題 | 對策 |
|---|---|---|
| 「本週無重大更新」但其實有新版 | Bot 沒讀到或讀錯頁 | instruction 要求每點附官方網址；抽查 |
| 弱點摘要漏掉 Critical | 報告太長被截斷 | 要求先輸出總數，再列清單；與報告總數比對 |
| Routine 默默停了 | 連續 10 次失敗自動關閉 | 每月檢視 Routines 頁的琥珀色警告 |
| Routine 試圖執行指令 | 規則 01 擋下並記錄 | 改由 CI 產生報告 |

### 本章重點

- Routine 以建立者身分、在無人值守下執行：只讀、只報告，動作交給 CI 與人。
- 最快 15 分鐘、每人 20 個、連續 10 次失敗自動關閉、錯過的時段不補跑。
- 管理員沒有他人 routines 的檢視頁，以稽核紀錄追蹤。

### 實務檢查清單

- [ ] 所有 routine 的時區為 `Asia/Taipei`，title 有團隊前綴。
- [ ] Routine 只使用唯讀工具；規則 01 已啟用。
- [ ] 人員異動流程包含「移轉或關閉其 routines」。
- [ ] 每月檢視 Nobody watching 稽核與失敗的 routine。

## 第 17 章 企業系統整合

### 17.1 整合方式的分類

| 方式 | 說明 | 身分 | 適合 |
|---|---|---|---|
| 原生 | OpenBot 本身的功能或內建 connector | 依功能 | Slack／Teams（OpenTag）、GitHub 帳號連結、Google Drive（既有安裝）、Notion |
| Composio | broker，數百個 SaaS | 每人（Personal）或部署（Shared） | 雲端 SaaS，且資料可經過 Composio |
| Arcade | broker，每個 provider 需自己的 OAuth app | 每人 | 同上，需要自訂 OAuth |
| MCP（第三方或廠商提供） | 廠商自己的 MCP Server | OAuth 或 key | 廠商已提供 MCP 的系統 |
| 自行開發 Adapter（MCP Server） | 公司寫的 MCP Server，包裝內部 API | 建議 OAuth（每人） | 內部系統、地端系統、需要精細權限 |
| 外部 AG-UI Agent | 公司寫的 Agent，內部自行呼叫系統 | Agent 自己的服務帳號 | 複雜流程（第 8 章） |

> ⚠️ Composio／Arcade 目錄中實際提供哪些 App、各 App 的 action 與 scope，**以部署當下的目錄為準**（Composio 官方文件寫明有 56 個需要 server-to-server 授權的 app 不在提供範圍）。本章表格中標「broker 目錄」者未逐一查證。

### 17.2 各系統的建議整合方式

| 系統 | 建議方式 | 權限建議 | 備註 |
|---|---|---|---|
| GitHub | 原生帳號連結（`GITHUB_APP_CLIENT_ID`）＋broker 目錄或 GitHub 官方 MCP | 讀、建立分支與 PR；禁止推 main | 分支保護在 GitHub 端設定 |
| GitLab（自架） | 自行開發 MCP Server（呼叫 GitLab API） | 讀、建立 MR | 地端 GitLab 不經第三方 broker |
| Jira | broker 目錄（Personal）或自行開發 MCP | PM Bot 讀寫，其餘讀 | 寫入走 Approvals |
| Confluence | broker 目錄或自行開發 MCP | 讀；發佈需 Approvals（`publishing`） | |
| Microsoft Teams | 原生：OpenTag 配對（early access） | — | `OPENTAG_SHARED_SECRET` |
| Slack | 原生：OpenTag 配對（early access） | — | 同上 |
| SharePoint | broker 目錄或 Microsoft Graph 的自建 MCP | 讀 | OneDrive 沒有原生 connector |
| Google Drive | 既有安裝的原生 connector（唯讀）；新安裝走 broker 目錄 | 每人身分、唯讀 | |
| Jenkins | 自行開發 MCP（讀 job 狀態與 console log） | 唯讀 | 不給「觸發建置」action，或須 Approvals |
| SonarQube | 自行開發 MCP（Web API 讀 issues） | 唯讀 | 第 16 章案例 1 |
| Nexus／Artifactory | 自行開發 MCP（查版本、元件） | 唯讀 | 不給上傳、刪除 |
| Docker Registry | 自行開發 MCP（查 tag 與 digest） | 唯讀 | 部署以 digest 為準 |
| Kubernetes | 自行開發 MCP（只讀非正式叢集的 Pod、事件） | 唯讀，**不含正式環境** | 不給 exec、delete |
| Oracle／DB2／PostgreSQL | 自行開發 MCP：只提供「資料字典查詢」與去識別化的測試庫 | 唯讀、指定 schema | **不給正式資料庫連線**；SQL 參數化、白名單 |
| IBM MQ | 自行開發 MCP：只讀 queue 深度、設定（MQ REST API 等） | 唯讀 | 不讀訊息內容（可能含客戶資料） |
| SFTP | 自行開發 MCP：列出測試環境的檔名與大小 | 唯讀 | 不下載正式檔案 |

### 17.3 企業系統整合架構

```mermaid
flowchart TB
    subgraph USERS["使用者"]
        WEB["瀏覽器"]
        CHAT["Teams／Slack"]
    end
    subgraph OB["OpenBot"]
        SRV["server＋gateway"]
        BOTS["Bots"]
    end
    subgraph BROKER["第三方 broker（需資安核准）"]
        COMP["Composio"]
        ARC["Arcade"]
    end
    subgraph ADAPTERS["公司自建 MCP Adapter（DMZ 或內網 HTTPS）"]
        MGIT["gitlab-mcp"]
        MCI["ci-mcp（Jenkins、SonarQube）"]
        MART["artifact-mcp（Nexus、Registry）"]
        MDB["dbmeta-mcp（資料字典，唯讀）"]
        MOPS["ops-mcp（K8s 非正式、MQ、SFTP 中繼資料）"]
    end
    subgraph SYS["企業系統"]
        GL["GitLab"]
        JK["Jenkins"]
        SQ["SonarQube"]
        NX["Nexus／Artifactory"]
        K8["K8s（SIT／UAT）"]
        ORA[("Oracle／DB2 資料字典")]
        MQ["IBM MQ"]
        SF["SFTP"]
    end
    WEB --> SRV
    CHAT -->|OpenTag| SRV
    SRV --> BOTS
    BOTS -->|grants＋Boundaries| COMP
    BOTS -->|grants＋Boundaries| ARC
    BOTS -->|grants＋Boundaries| MGIT
    BOTS --> MCI
    BOTS --> MART
    BOTS --> MDB
    BOTS --> MOPS
    MGIT --> GL
    MCI --> JK
    MCI --> SQ
    MART --> NX
    MDB --> ORA
    MOPS --> K8
    MOPS --> MQ
    MOPS --> SF
```

**說明**：

- 所有自建 Adapter 都是 MCP Server，必須符合 OpenBot 的位址下限（https、正式 DNS 名稱），並由管理員以 allowlist 核准。
- Adapter 內部再做一次權限檢查（依 OAuth 帶來的使用者身分），**不要只依賴 OpenBot 的 grants**。
- Adapter 只開放「讀」與「建立草稿」類操作；部署、刪除、正式環境操作一律不做成工具。

### 17.4 自建 Adapter 的設計規範

| 項目 | 規範 | 範本 |
|---|---|---|
| 協定 | MCP Streamable HTTP（stateless） | 第 9.5 節 `server.ts` |
| 驗證 | OAuth 2.1（每人身分）優先；key 只用於純唯讀、無個人化資料的工具 | — |
| 工具粒度 | 一個工具做一件事；名稱表明讀寫（`get_`、`list_`、`create_draft_`） | — |
| annotations | 唯讀工具標 `readOnlyHint: true`（OpenBot 仍視自訂工具為 write，靠 grants 與 Boundaries 收斂） | — |
| 輸入驗證 | zod schema；長度上限；正規表示式白名單 | `search_code` 的 `max(200)` |
| 資料最小化 | 回傳必要欄位；預設遮罩個資 | — |
| 稽核 | 記錄誰、何時、哪個工具、參數摘要；不記完整內容與 token | `server.ts` 的稽核行 |
| 錯誤 | 以 `isError: true` 回傳可讀訊息，不洩漏內部堆疊 | `read_file` 的錯誤處理 |
| 測試 | 401、錯誤 key、越權、注入、大輸入 | `test.ts` |

### AI 產出審查：AI 設計的整合方案

| 壞例 | 問題 |
|---|---|
| 「讓 Bot 用 JDBC 直接連正式 Oracle 查詢」 | 違反資料保護；改為資料字典 Adapter＋測試庫 |
| 「Adapter 提供 `run_sql(sql)` 工具」 | 任意 SQL＝SQL Injection 與越權；改為固定查詢＋參數 |
| 「Kubernetes MCP 提供 `kubectl(args)`」 | 任意指令；改為只讀的固定查詢，且排除正式叢集 |
| 「用 Composio 接地端 GitLab」 | 地端系統經第三方 broker 不符合網路與資料政策 |
| 「Teams 已是正式功能」 | 官方標示 early access |

### 本章重點

- 雲端 SaaS 可用 broker，地端系統用自建 MCP Adapter；所有寫入與正式環境操作都不做成工具。
- Adapter 自己也要做權限檢查與稽核，不只依賴 OpenBot。
- 資料庫、MQ、SFTP 只提供中繼資料，不提供內容與正式連線。

### 實務檢查清單

- [ ] 每個整合都有：方式、身分模型、讀寫範圍、資料分類、負責人。
- [ ] 自建 Adapter 通過第 9.5 節同等級的測試。
- [ ] 沒有任何工具可以操作正式環境或執行任意 SQL／指令。
- [ ] broker 的使用已經資安與法務核准。

## 第 18 章 系統維護與監控

以下指令分 Compose（單機）與 Kubernetes 兩種環境。Compose 指令都在 OpenBot clone 根目錄執行，並帶 `--env-file backend-images.env --env-file .env`；為簡潔起見先定義別名：

```bash
alias dc='docker compose --env-file backend-images.env --env-file .env'
NS=openbot   # Kubernetes namespace
```

### 18.1 Container、Backend、Frontend 狀態

| 檢查 | Compose | Kubernetes |
|---|---|---|
| 容器狀態 | `dc ps` | `kubectl -n $NS get pods -o wide` |
| server 健康 | `curl -fsS http://127.0.0.1:3001/health` | `kubectl -n $NS port-forward svc/openbot-server 3001:3001` 後同左 |
| server 拒絕啟動原因 | `cat .openbot/refusal`；`dc logs --tail 100 server` | `kubectl -n $NS logs deploy/openbot-server` |
| 等待資料庫 | — | `kubectl -n $NS logs deploy/openbot-server -c wait-for-database` |
| app（原始碼模式） | `curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3010/` | app 由 server 提供，同 server |

### 18.2 Database、Database Connection

```bash
# Compose：連線數、長交易、資料庫大小（唯讀查詢）
dc exec -T postgres psql -U openbot -d openbot -c \
  "select state, count(*) from pg_stat_activity where datname='openbot' group by state;"
dc exec -T postgres psql -U openbot -d openbot -c \
  "select pid, now()-xact_start as age, left(query,80) from pg_stat_activity
   where xact_start is not null and now()-xact_start > interval '5 minutes';"
dc exec -T postgres psql -U openbot -d openbot -c \
  "select pg_size_pretty(pg_database_size('openbot'));"
# 最後一個 migration（升級後確認）
dc exec -T postgres psql -U openbot -d openbot -c \
  "select id, hash, created_at from drizzle.__drizzle_migrations order by id desc limit 3;"
```

連線池上限可用 Helm `database.pool.max`、`database.pool.systemMax` 調整（預設值未在 values 中列出，依程式預設）。

### 18.3 Agent、Computer 狀態

| 檢查 | 方式 |
|---|---|
| 所有 computer | **Admin → Computer → Computers**；API `GET /api/v2/organizations/{organizationId}/computers` |
| 單一 Bot 的 computer | `GET .../computers/{botId}`；喚醒 `POST .../computers/{botId}/wake` |
| supervisor 建立的容器（Compose） | `docker ps --filter "name=computer"`（容器名稱依 `COMPUTER_NAMESPACE`，🧪 以實際名稱為準） |
| K8s sandbox | `kubectl -n $NS get sandboxes`（agent-sandbox CRD，🧪） |
| 政策推送 | server log 中的 `egress-policy-push-waiting`、`egress-policy-delivered`、`egress-policy-push-failed` |
| 外部 AG-UI Agent | `curl -fsS https://agent-legacy.corp.example.com/health` |

### 18.4 API Health Check 與設定檢查

```bash
# 設定檢查清單：Intelligence、模型、computer、Apps、Slack/Teams 是否就緒（需登入或 API key）
ORG=default; BASE=https://openbot.corp.example.com/api/v2/organizations/$ORG
curl -fsS -H "Authorization: Bearer $OPENBOT_API_KEY" "$BASE/setup-checklist" | jq '.'
curl -fsS -X POST -H "Authorization: Bearer $OPENBOT_API_KEY" -H "Idempotency-Key: $(uuidgen)" \
  "$BASE/setup-checklist/check" | jq '.'
```

> 🧪 回應欄位以 `api/openapi.yaml` 的 setup-checklist 定義為準；同一份資訊在 UI 的 **Settings → Setup**。

### 18.5 Log 與 Audit Log 查詢

```bash
dc logs --since 1h server | grep -E 'refus|error|model-unavailable|model-credential-rejected|intelligence-entitlement-not-ready|learning-auto-assign'
kubectl -n $NS logs deploy/openbot-server --since=1h | grep -E 'error|refus'
# 稽核（管理員 API key）
curl -fsS -H "Authorization: Bearer $OPENBOT_API_KEY" "$BASE/audit-events?limit=100" | jq '.'
curl -fsS -H "Authorization: Bearer $OPENBOT_API_KEY" -o audit-$(date +%F).csv "$BASE/audit-events/export"
```

常見 log 關鍵字（📖）：

| 關鍵字 | 意義 |
|---|---|
| `model-unavailable` | 金鑰不能使用設定的模型 |
| `model-credential-rejected` | 模型金鑰被 provider 拒絕 |
| `intelligence-entitlement-not-ready` | 自架 Intelligence 沒有有效 license，Memory 被拒 |
| `learning-auto-assign` | Learning container 指派問題 |
| `openai-api` | server 自動選用 Responses API |
| `egress-policy-push-failed` | computer 五分鐘後仍未收到網路政策 |

### 18.6 Disk Usage、CPU／Memory、Container Resource

```bash
docker system df                         # 映像、容器、volume 用量
docker volume ls --filter name=openbot   # postgres-data、artifacts-data、agent-workspace、agent-profiles
docker stats --no-stream                 # 即時 CPU／記憶體
df -h /var/lib/docker
kubectl -n $NS top pods                  # 需 metrics-server
kubectl -n $NS get pvc
```

16 種 agent 映像都很大；只拉實際使用的 harness，定期 `docker image prune`（不要刪除 `backend-images.env` 指定版本的映像）。

### 18.7 LLM API、MCP Server、Routine、License 狀態

| 項目 | 檢查 |
|---|---|
| LLM API | Settings → Setup 的 AI model 列；server log 的 `model-*`；企業 gateway 的監控 |
| MCP Server | Admin → Apps 各 App 的狀態；自建 MCP 的 `/healthz`；稽核中的呼叫失敗 |
| Routine | Routines 頁的琥珀色警告（上次失敗）；稽核篩選 `initiatorKind=routine` |
| Intelligence license | Settings → Setup 的 Intelligence 列；本機 license 30 天到期前 `npx copilotkit@latest local renew`；自架 Intelligence 確認過期後有 7 天寬限才清理 threads（出處：bundle 內 Intelligence chart `charts/intelligence/values.yaml:1523`） |
| OpenBot 版本 | `grep OPENBOT_BACKEND_TAG backend-images.env`；K8s `helm -n $NS list` |

### 18.8 備份與還原（✅ 已實測）

OpenBot 的 migration **只能往前**，回復方式是「還原備份」（`release-policy.json` 的 `recovery: "restore-backup"`）。所以備份要能證明「真的能還原」。

📄 `ops/backup.sh`

```bash
#!/usr/bin/env bash
# OpenBot 資料庫備份：pg_dump custom format → 以 pg_restore --list 驗證 → 記錄 SHA-256
# 用法：bash backup.sh <備份目錄>
# 環境變數：
#   PG_EXEC  在資料庫容器內執行指令的前綴（預設：docker compose exec -T postgres）
#   PGUSER / PGDATABASE（預設 openbot / openbot，與官方 docker-compose.yml 相同）
# 升級前一定要先備份：OpenBot 的 migration 只能往前，回復方式是還原備份（release-policy.json）
set -euo pipefail

dest=${1:?usage: backup.sh <backup dir>}
PG_EXEC=${PG_EXEC:-"docker compose exec -T postgres"}
PGUSER=${PGUSER:-openbot}
PGDATABASE=${PGDATABASE:-openbot}
stamp=$(date -u +%Y%m%dT%H%M%SZ)
file="$dest/openbot-$stamp.dump"

mkdir -p "$dest"
# 先寫暫存檔，全部驗證通過才改名；失敗時刪除，避免留下看似可用的殘檔
partial="$file.partial"
trap 'rm -f "$partial"' EXIT
# shellcheck disable=SC2086  # PG_EXEC 是刻意分詞的指令前綴
$PG_EXEC pg_dump -U "$PGUSER" -d "$PGDATABASE" -Fc > "$partial"

# 驗證 1：檔案不可為空（容器內指令失敗時常會留下 0 byte 檔）
size=$(wc -c < "$partial")
if [ "$size" -lt 1024 ]; then
  echo "FAIL backup is only $size bytes, discarded" >&2
  exit 1
fi

# 驗證 2：備份必須能被 pg_restore 讀出目錄，且包含 drizzle 的 migration 紀錄表
# shellcheck disable=SC2086
toc=$($PG_EXEC pg_restore --list < "$partial")
tables=$(printf '%s\n' "$toc" | grep -c ' TABLE ' || true)
if [ "$tables" -eq 0 ]; then
  echo "FAIL backup has no tables, discarded" >&2
  exit 1
fi
if ! printf '%s\n' "$toc" | grep -q '__drizzle_migrations'; then
  echo "WARN no drizzle.__drizzle_migrations table in the backup (is this OpenBot's database?)" >&2
fi

mv "$partial" "$file"
sha=$(sha256sum "$file" | awk '{print $1}')
printf '%s  %s\n' "$sha" "$(basename "$file")" >> "$dest/SHA256SUMS"
echo "OK $file ($size bytes, $tables tables, sha256 $sha)"
```

```bash
bash ops/backup.sh /backup/openbot                              # Compose 預設
PG_EXEC="kubectl -n openbot exec -i openbot-postgresql-0 --" bash ops/backup.sh /backup/openbot   # K8s 內建 DB（🧪）
```

✅ 實測（Podman 上的 `pgvector/pgvector:pg17`，以 `PG_EXEC="podman exec -i obpg"` 執行）：

```text
== empty db
FAIL backup has no tables, discarded
== wrong db
pg_dump: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  database "nosuchdb" does not exist
== normal
OK bk2/openbot-20261210T091138Z.dump (6882 bytes, 4 tables, sha256 0278e1140eb7504a2a5f567a72ad8a7a4ad3d858aa8773c48e85d3e009b60a8f)
```

> 📌 初版腳本在失敗時會留下 0 byte 與 888 byte 的殘檔，維運人員可能誤以為是可用的備份（✅ 實測發現）。現版先寫 `.partial`，全部驗證通過才改名，失敗時刪除。

**還原演練**（每月一次，還原到「另一個」資料庫，不覆蓋正式資料）：

```bash
F=/backup/openbot/openbot-20261210T091138Z.dump
(cd /backup/openbot && sha256sum -c SHA256SUMS)                 # 1. 檔案完整
dc exec -T postgres createdb -U openbot openbot_restore_drill   # 2. 建立演練用資料庫
dc exec -T postgres pg_restore -U openbot -d openbot_restore_drill --no-owner < "$F"
dc exec -T postgres psql -U openbot -d openbot_restore_drill -tAc \
  "select hash from drizzle.__drizzle_migrations order by id desc limit 1;"   # 3. migration 版本正確
dc exec -T postgres dropdb -U openbot openbot_restore_drill     # 4. 演練完刪除
```

✅ 實測：還原後測試資料 500 筆、最後一個 migration 紀錄與 `sha256sum -c` 都正確。

**其他要備份的東西**：

| 項目 | 方式 |
|---|---|
| `KEY_ENCRYPTION_KEY` | 存在密鑰管理服務；**遺失＝Vault 中所有憑證無法解密** |
| `.env`、Helm values、tenant package | Git（秘密除外）＋密鑰管理服務 |
| object-storage（artifacts） | 物件儲存的版本化＋複寫；Compose 的 `artifacts-data` volume 另行備份 |
| `agent-workspace`、`agent-profiles` | 依需要；profiles 含瀏覽器登入狀態，視同敏感資料 |
| Intelligence | 依 Intelligence 的備份機制（自架時備份其 PostgreSQL 與 Redis） |

### 18.9 每日、每週、每月維護 Checklist

**每日**：

- [ ] `dc ps`／`kubectl get pods` 全部 healthy，無重啟迴圈。
- [ ] server log 無 `refus`、`model-credential-rejected`、`egress-policy-push-failed`。
- [ ] 備份成功（看 `SHA256SUMS` 有新的一行）。
- [ ] Activity 檢視「Nobody watching」與被拒絕的動作。

**每週**：

- [ ] Routines 失敗清單、Apps 連線狀態。
- [ ] 磁碟與 volume 用量趨勢。
- [ ] 檢查 OpenBot Release（`gh release list -R CopilotKit/OpenBot -L 5`），評估是否需要升級。
- [ ] 檢視新增的 MCP Server、Bot 與 grants 變更（稽核 `configuration.changed` 等）。

**每月**：

- [ ] 還原演練（18.8）。
- [ ] Bot grants、Admin 名單、API key 覆核。
- [ ] Boundaries 規則覆核；`npm run check` 重跑。
- [ ] `harden_check.py` 對目前設定重跑。
- [ ] Intelligence license 與模型費用檢視。

### AI 產出審查：AI 寫的維運腳本

| 壞例 | 問題 | 怎麼抓 |
|---|---|---|
| `pg_dump > backup.sql` 後就結束 | 沒驗證、失敗留下殘檔 | 對空資料庫、錯誤資料庫各跑一次 |
| `docker compose down -v` 當作重啟 | `-v` 會**刪除 volume**（資料庫） | 審查任何 `-v`、`prune -a`、`rm -rf` |
| `docker compose up -d` 不帶 env 檔 | 拉錯版本 | 審查是否有 `--env-file backend-images.env` |
| 還原直接覆蓋正式資料庫 | 不可逆 | 演練一律還原到新資料庫 |
| `lsof` 不存在時判定「埠可用」 | 假綠燈 | 移除工具後跑一次（第 4.7 節的教訓） |

### 本章重點

- 健康檢查看 `/health`、Settings → Setup 與 server log 關鍵字；拒絕啟動時原因寫在 log 與 `.openbot/refusal`。
- migration 只能往前，備份要驗證、還原要演練。
- `KEY_ENCRYPTION_KEY` 與資料庫一樣重要。

### 實務檢查清單

- [ ] 18.9 的每日、每週、每月工作已排入維運排程。
- [ ] 備份腳本已用壞例測試；最近一次還原演練成功並有紀錄。
- [ ] `KEY_ENCRYPTION_KEY` 在密鑰管理服務中有備份與存取控制。
- [ ] 監控已涵蓋 server、PostgreSQL、computer、外部 Agent、MCP Adapter。

## 第 19 章 系統升級與版本管理

### 19.1 GitHub Release、Version Tag 與 Release Notes

| 項目 | 事實（📖） |
|---|---|
| 發版方式 | 由「Create release PR」workflow 建立（patch／minor／major；stable／rc／beta／final），**合併即發佈**，不手動打 tag |
| 預發佈 | rc、beta 為 GitHub prerelease，分支 `release/X.Y` |
| 頻率 | 2026-12-01～12-09 發了 10 個版本（v1.2.5～v1.2.14） |
| Release 附件 | `container-images.json`（所有映像 digest）、`release-manifest.json`、`release-charts.json`（chart SHA-256）、`release-provenance.sigstore.json`、chart tgz、Desktop 安裝檔、`openbot-source.tar.gz` |
| Release Notes | `CHANGELOG.md` 由 release 自動寫入；每個 PR 的 `## Changelog` 節 |
| `release-policy.json` | 本版可從哪些版本升級（`upgrade.fromVersions`：v0.3.0～v1.2.13，含 v1.2.0-rc.1～rc.7）、`database.to`（最後一個 migration）、`rollbackCompatible`、`requiresDowntime`、`recovery` |

v1.2.14 的 `release-policy.json` 重點：`rollbackCompatible: false`、`requiresDowntime: false`、`recovery: "restore-backup"`；8 個 migration（0234→0241），不需停機。

```bash
gh release list -R CopilotKit/OpenBot -L 10
gh release view v1.2.14 -R CopilotKit/OpenBot --json assets --jq '.assets[].name'
gh release download v1.2.14 -R CopilotKit/OpenBot -p container-images.json -p release-manifest.json
```

### 19.2 Docker Image Upgrade（Compose）

**官方工具**：`bun scripts/update.ts local check|plan|apply|status`（📖 `docs/local-updates.md`）。

前置：一份與下載內容分開保存的 distribution policy：

```json
{"distributionId":"acme.openbot","repository":"acme/openbot","channel":"stable"}
```

```bash
# 1. 唯讀規劃（不相容 exit 2；錯誤 exit 1）
bun scripts/update.ts local plan \
  --root /srv/openbot --topology image \
  --policy /srv/customer-update-policy.json \
  --candidate /srv/approved/release-manifest.json \
  --candidate-sha256 "$APPROVED_MANIFEST_SHA256" \
  --backup-dir /srv/openbot-backups
# 2. 核准計畫後套用
bun scripts/update.ts local apply \
  --root /srv/openbot --topology image \
  --policy /srv/customer-update-policy.json \
  --candidate /srv/approved/release-manifest.json \
  --candidate-sha256 "$APPROVED_MANIFEST_SHA256" \
  --backup-dir /srv/openbot-backups \
  --acknowledge-interruption
# 3. 查看狀態（讀 journal）
bun scripts/update.ts local status --root /srv/openbot
```

`image` 拓撲會：先拉好所有 digest（失敗就在停機前拒絕）→ 停 server → **`pg_dump` custom format 並驗證** → `git merge --ff-only` → 啟動 server（自行 migration）→ 驗證 `/health` 與 `/release`。它**不會**執行 `down --volumes`，也不會改 `.env`。

限制（📖）：

- 只支援乾淨的 Git checkout，HEAD 必須與 `.openbot-release.json` 相符；有修改或分歧會被拒絕。客製化請用 `scripts/integrate-upstream.ts` 另建整合候選版。
- `COMPUTER_TOKEN`、`SUPERVISOR_TOKEN` 是空的或是舊版公開值時，會在停機前拒絕。
- `host` 拓撲在 Windows 會被拒絕。
- migration 開始後失敗**不會自動還原**；journal 記為 `recovery-required`，`start.sh` 會被擋住，直到人工決定。

### 19.3 Helm Chart Upgrade（Kubernetes）

**官方工具**：`bun scripts/update.ts kubernetes plan|apply|gitops`（📖 `docs/kubernetes-upgrades.md`）：

```bash
bun scripts/update.ts kubernetes plan \
  --current /srv/accepted-release.json \
  --candidate /srv/approved/release-manifest.json \
  --candidate-sha256 "$APPROVED_MANIFEST_SHA256" \
  --policy /srv/customer-update-policy.json \
  --chart /srv/approved/openbot-1.2.14.tgz \
  --namespace openbot --release openbot \
  --values /srv/customer-values.yaml \
  --output /srv/promotions/openbot \
  --backup-reference /srv/backups/this-promotion \
  --backup-command-json '["/usr/local/bin/customer-database-backup","--verify"]'
# 套用：plan 換成 apply，並加 --acknowledge-interruption
# GitOps：gitops 只產生 release-values.json、proposed-release.json、ORDERING.md，不碰叢集
```

- `rollbackCompatible: false` 的版本，**一定會先執行備份指令**（「已經有備份」不算數）；備份指令必須自己驗證並在失敗時回非 0。
- apply 會讀現有 release 的 user values（`helm get values`），並保留公司 Registry 鏡像的 `image.repository`，只釘選 tag 與 digest。

**直接用 Helm 時**：

```bash
helm upgrade openbot "oci://ghcr.io/copilotkit/charts/openbot@$NEW_CHART_DIGEST" \
  --namespace openbot --values deploy/values-prod.yaml --timeout 15m
kubectl -n openbot rollout status deploy/openbot-server
```

> ⚠️ **官方文件互相矛盾，本手冊的決定**：chart README 建議 `helm upgrade --install --atomic`（Helm 3）或 `--rollback-on-failure`（Helm 4）；`docs/kubernetes-upgrades.md` 則刻意**不用**，理由是「失敗的 migration 可能已寫入資料，回到舊的 Helm revision 無法還原 SQL」。**本手冊採後者**：不使用自動回滾，失敗時依 19.7 的回復流程處理（還原備份或向前修復），由人決定。

### 19.4 Database Migration

| 規則（📖 `docs/api-and-migrations.md`） | 實務意義 |
|---|---|
| server 啟動時自行套用 migration；多副本輪流在同一把鎖下執行 | 沒有獨立 migrate 步驟（舊版 chart 0.2 有 Job） |
| **只能往前**，沒有 down migration | 回復＝還原備份 |
| expand／contract：上一版必須能在新 schema 上運作 | 滾動更新時新舊 Pod 可並存 |
| migrator 只執行「比它讀到的那一列更新」的 migration | 手動修改 `drizzle.__drizzle_migrations` 會導致拒絕啟動（官方文件有修正 SQL，需謹慎） |
| `requiresDowntime: true` 的版本 | chart 改用 `Recreate` 策略 |

### 19.5 相容性：API、Frontend、Backend、Intelligence、Agent Framework

| 面向 | 事實／檢查 |
|---|---|
| API | `/api/v2` 只增不改；舊版 app 用得到的東西保證 **12 個月**；淘汰前至少 **365 天**，帶 `Deprecation`／`Sunset` 標頭；v1.2.14 已宣告淘汰的有 account-deletion receipts（sunset 2028-01-07）、bug-report 列表／讀取端點（2027-12-12）、recorder browser-tasks（2027-12-09） |
| Frontend | app 與 server 版本要一致；舊 client 會收到 `CLIENT_UPDATE_REQUIRED` |
| Backend | `backend-images.env`／chart 的 `image.digest` 是唯一依據 |
| Intelligence | server 拒絕舊於 0.16.0-rc.12 的 Intelligence；bundle 1.2.14 內含 Intelligence chart 0.17.0-rc.4；**升級 OpenBot 前先確認 Intelligence 版本與授權** |
| Agent Framework | 外部 Agent 的 adapter 版本（例如 `ag-ui-langgraph`）與 OpenBot 的 run guidance 行為；升級後重跑 8.9 的角色驗證 |
| Helm chart vs image | chart 版本＝app 版本（1.2.14）；不要混用不同版本的 chart 與映像 |
| 0.2 chart | 仍在執行內建 Intelligence 的 0.2 release **會被拒絕升級**；只能留在 0.2，或在新 namespace 安裝 bundle |

### 19.6 Backup 與 Disaster Recovery

| 等級 | 內容 | RPO／RTO（範例，依公司要求訂定） |
|---|---|---|
| 升級前備份 | `update.ts` 自動或 `ops/backup.sh`，驗證後才繼續 | 升級時點 |
| 每日備份 | PostgreSQL＋object-storage＋設定 | RPO 24h |
| DR | 另一區域的資料庫複本、映像鏡像、Secret 備份（含 `KEY_ENCRYPTION_KEY`）、Intelligence 的備份 | RTO 依業務等級 |

DR 演練必須包含：用 DR 站的 `KEY_ENCRYPTION_KEY` 能否解開 Vault、Intelligence 的 threads 是否一致、外部 Agent 與 MCP Adapter 的位址切換。

### 19.7 Rollback

```mermaid
flowchart TB
    F["升級失敗"] --> Q1{"migration 已經開始了嗎？<br/>（journal、log、__drizzle_migrations）"}
    Q1 -->|否| R1["換回原映像 digest／原 chart，重新啟動<br/>（工具會自動復原 replica 與 CronJob）"]
    Q1 -->|是| Q2{"上一版能在新 schema 上運作嗎？<br/>（release-policy.json：rollbackCompatible）"}
    Q2 -->|是| R2["換回上一版映像（restart-previous）"]
    Q2 -->|否，例如 v1.2.14| Q3{"選擇"}
    Q3 --> R3["還原升級前備份＋換回上一版<br/>（備份後的新資料會遺失）"]
    Q3 --> R4["向前修復：排除問題後再套用新版"]
    R1 --> V["驗證 /health、/release、Setup、稽核"]
    R2 --> V
    R3 --> V
    R4 --> V
```

> ⚠️ 「只換回舊映像」在 `rollbackCompatible: false` 的版本**不是**回復方式。官方 `release-policy.json` 寫明 `recovery: "restore-backup"`。

### 19.8 正式環境升級 SOP：開發 → SIT → UAT → Pre-Production → Production

| 階段 | 目的 | 必做 | 通過條件 | 核准 |
|---|---|---|---|---|
| 0. 評估 | 決定要不要升 | 讀 Release Notes、`release-policy.json`、Intelligence 相容性；`gh release view` | 列出影響清單與風險 | 平台負責人 |
| 1. 開發 | 功能驗證 | 個人環境升級；跑 `validate_tenant.py`、`check-boundaries.mjs`、`harden_check.py` | 三個檢查器 PASS | 平台工程師 |
| 2. SIT | 整合 | 以 `update.ts` 升級；外部 Agent 與 MCP Adapter 連線測試；8.9 角色驗證 | 冒煙測試、規則 403 測試通過 | QA |
| 3. UAT | 使用者驗收 | 各角色 Bot 的典型工作（第 12～14 章 prompt） | 驗收案例通過 | 業務／使用者代表 |
| 4. Pre-Prod | 正式演練 | **以正式資料量的副本**執行升級與回復演練；量測停機與 migration 時間 | 回復演練成功 | 資安＋DBA |
| 5. Production | 上線 | 維護窗口；升級前備份；`update.ts apply`；監控 24 小時 | `/health`、`/release`、Setup 全 Ready | 變更管理委員會 |

**每次升級必查**：

- [ ] 不使用 `latest` 或可變 tag；使用 `container-images.json` 的 digest 與 `release-charts.json` 的 chart SHA-256。
- [ ] chart 與映像版本一致。
- [ ] `release-policy.json` 的 `upgrade.fromVersions` 包含目前版本（跨太多版本時分段升級）。
- [ ] `rollbackCompatible`、`requiresDowntime`、`recovery` 已記入變更單。
- [ ] Intelligence 版本與授權在有效期內。
- [ ] 升級前備份已驗證；回復步驟已演練。

### 19.9 CopilotKit 代管升級（Managed updates）

`openbot-agent`（子 chart）可讓 CopilotKit 依簽章的 desired state 透過 Flux 升級：預設維護窗口週二 14:00～18:00 UTC、升級前備份、**不會自動回滾**、不在政策內的升級會拒絕（📖 `docs/managed-upgrades.md`）。金融業通常不採用：設定 `management.enabled: false`，或在 **Admin → Managed updates** 按 Disconnect。

### AI 產出審查：AI 產生的升級計畫

| 壞例 | 問題 |
|---|---|
| 「升級失敗就 `helm rollback`」 | 不能還原 SQL；v1.2.14 的回復是還原備份 |
| 「`image.tag: latest` 以取得最新修正」 | 不可追溯、各 Pod 可能不同版本 |
| 「直接從 v0.2 chart 升到 1.2.14」 | 帶內建 Intelligence 的 0.2 release 會被拒絕 |
| 「先升級 OpenBot，Intelligence 之後再說」 | server 會拒絕舊於 0.16.0-rc.12 的 Intelligence |
| 「跳過 Pre-Prod，SIT 測過就好」 | 沒有正式資料量的 migration 時間與回復演練 |

### 本章重點

- 版本、映像、chart 一律以 Release 附件的 digest 與 checksum 為準。
- migration 只能往前；`rollbackCompatible: false` 時回復＝還原備份，不使用自動回滾。
- 用官方 `update.ts`（local／kubernetes）升級，走五個環境的 SOP。

### 實務檢查清單

- [ ] 19.8 的 SOP 已寫入公司變更管理流程。
- [ ] distribution policy 檔與 manifest 核准流程已建立。
- [ ] 每次升級都有備份驗證紀錄與回復演練紀錄。
- [ ] Managed updates 已關閉或經核准。

## 第 20 章 故障排除（Troubleshooting）

> 先看三個地方，八成問題會有答案：(1) `docker compose logs server`／`kubectl logs deploy/openbot-server`；(2) **Settings → Setup**；(3) **Admin → Activity**（動作被拒絕的原因）。OpenBot 拒絕啟動時，log 會有一句話說明要修什麼。

本章指令延用第 18 章的 `dc` 別名與 `$NS` 變數。

### 20.1 Docker 無法啟動

- **現象**：`start.sh` 卡住或報錯 `Cannot connect to the Docker daemon`。
- **可能原因**：Docker daemon 沒啟動；使用者不在 `docker` 群組；疊加檔 `docker-compose.healthchecks.yml` 需 Engine 25+（API 1.44）。
- **檢查**：

```bash
docker info --format '{{.ServerVersion}}' ; id -nG | tr ' ' '\n' | grep -x docker ; docker compose version
```

- **解決**：`sudo systemctl start docker`；`sudo usermod -aG docker $USER` 後重開終端機；舊 Engine 不要使用 healthchecks 疊加檔。
- **預防**：`ops/preflight.sh` 納入安裝流程。

### 20.2 PostgreSQL 無法連線

- **現象**：server log 顯示資料庫連線失敗；K8s 卡在 `wait-for-database`。
- **可能原因**：`DATABASE_URL` 錯誤；外部 DB 需要 `?sslmode=require`；遷移角色無法建立 `vector` extension；單一容器把 volume 掛在 `/data`（`lost+found` 讓 initdb 失敗、回 502）。
- **檢查**：

```bash
dc exec -T postgres pg_isready -U openbot -d openbot
kubectl -n $NS logs deploy/openbot-server -c wait-for-database
psql "$DATABASE_URL" -c "select e.extname, r.rolname as owner from pg_extension e join pg_roles r on r.oid = e.extowner where e.extname = 'vector';"
```

- **解決**：修正 URL 與 sslmode；`vector` extension **必須由 `DATABASE_URL` 的角色自己建立**——DBA 只授予建立權限，**不要以管理員身分預先建立**，否則 migration `0010` 刪除它時會以「must be owner of extension vector」失敗（📖 `docs/deployment.md`）；單一容器改掛 `/var/lib/postgresql`。
- **預防**：外部資料庫上線前以遷移角色實測 `create extension vector`。

### 20.3 Bun 安裝問題

- **現象**：Bun 安裝程式中途停止；`bun install` 後部分測試失敗。
- **可能原因**：新的 Ubuntu 沒有 `unzip`；Bun 版本 1.3（官方：部分測試會失敗）。
- **檢查**：`command -v unzip; bun --version`
- **解決**：`sudo apt-get install -y unzip`；安裝 1.4 以上（Repository 指定 `bun@1.4.3`）。
- **預防**：公司映像預裝 Bun 1.4.3。

### 20.4 Windows WSL2 問題

- **現象**：app 突然連不上；檔案操作很慢；`npx` 下載失敗。
- **可能原因**：最後一個 Ubuntu 終端機關閉後 WSL 停止；專案放在 `/mnt/c`；VPN 造成 WSL DNS 解析失敗。
- **檢查**：

```powershell
wsl -l -v
wsl -d Ubuntu-24.04 -- cat /etc/resolv.conf
```

- **解決**：保持一個 Ubuntu 終端機開著；專案移到 `~/OpenBot`；依公司 VPN 規範設定 WSL DNS。
- **預防**：第 5.2 節的注意事項列入新進同仁訓練。

### 20.5 Port 衝突

- **現象**：容器啟動失敗 `address already in use`。
- **可能原因**：3001、3010、4100、4500、5432、4201、4215 被其他程式占用；`PORT` 與 `SERVER_PORT` 不一致。
- **檢查**：`sudo lsof -iTCP -sTCP:LISTEN -P | grep -E ':(3001|3010|4100|4500|5432|4201|4215) '`
- **解決**：停用衝突程式，或改 `APP_PORT`、`SERVER_PORT`（同時改 `PORT`）、`POSTGRES_PORT` 等。
- **預防**：同一台主機跑兩套時，另設 `COMPOSE_PROJECT_NAME`、`COMPUTER_NAMESPACE`、`COMPUTER_IMAGE`、`DEPLOYMENT_ID`。

### 20.6 Frontend 無法連線 Backend

- **現象**：頁面載入但所有資料讀取失敗，或登入後被導回。
- **可能原因**：server 沒起來；`TRUSTED_ORIGINS` 未包含 app 的位址；`BETTER_AUTH_URL` 與實際網址不符；反向代理未轉送 WebSocket。
- **檢查**：

```bash
curl -fsS http://127.0.0.1:3001/health
grep -E '^(TRUSTED_ORIGINS|BETTER_AUTH_URL|OPENBOT_PUBLIC_URL)=' .env
```

- **解決**：修正上述變數後重啟；反向代理加上 `Upgrade`／`Connection` 標頭支援。
- **預防**：正式環境三個 URL 變數一起設定並寫入部署文件。

### 20.7 AG-UI Agent 無法連線

- **現象**：New Bot 的 test-connection 失敗；Bot 沒有回應。
- **可能原因**：私有位址沒加入 `AGENT_ENDPOINT_ALLOWED_HOSTS`；Agent 回 401（Key 沒填或格式不是 `Bearer <token>`）；Agent 未監聽在正確路徑。
- **檢查**：

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://agent-legacy.corp.example.com/health
curl -s -H "Authorization: Bearer $TOKEN" https://agent-legacy.corp.example.com/capabilities
```

- **解決**：加入 allowed hosts；Bot 的 Key 填 `Bearer <token>`；確認 endpoint 路徑。
- **預防**：外部 Agent 交付時附第 8.8 節的探測指令與預期輸出。

### 20.8 MCP Server 無法加入或啟動

- **現象**：Add custom MCP 失敗；工具清單為空。
- **可能原因**：位址不是 https、是 IP、是 `localhost` 或內部字尾（`.internal`）；metadata 指向其他位址；伺服器只接受 client ID metadata document，但部署沒有公開 https 位址；開了 allowlist 但位址未核准。
- **檢查**：

```bash
curl -s -D - -o /dev/null -X POST https://mcp-legacy.corp.example.com/mcp | head -5   # 預期 401（要求 key）或正常回應
```

- **解決**：使用正式 DNS 名稱＋憑證；在 Admin → Apps → Connectors 核准位址；依 9.2 表確認身分模型。
- **預防**：PoC 第一週驗證企業內網 MCP 的可行性。

### 20.9 LLM API Authentication Error

- **現象**：Bot 回覆錯誤；Setup 的 AI model 不是 Ready。
- **可能原因**：金鑰錯誤或過期（log `model-credential-rejected`）；金鑰不能使用 `default_model`（`model-unavailable`）；gateway 模型名稱缺少命名空間；模型只能透過 Responses API 使用工具但 gateway 沒實作 `/responses`。
- **檢查**：`dc logs --since 30m server | grep -E 'model-|openai-api'`；`curl -s -H "Authorization: Bearer $OPENAI_API_KEY" "$OPENAI_BASE_URL/models" | jq -r '.data[].id'`
- **解決**：更新金鑰；修正 `BOT_MODEL`／`default_model`；設定 `COPILOTKIT_OPENAI_API=chat` 或改用支援的模型。
- **預防**：金鑰到期提醒；gateway 模型清單變更通知。

### 20.10 Agent Computer 無法建立

- **現象**：Bot 說沒有電腦；Computers 頁沒有該 Bot 的 computer。
- **可能原因**：`COMPUTER_TOKEN`／`SUPERVISOR_TOKEN` 空白或為舊版公開值（升級工具會拒絕）；supervisor 沒有 Docker socket；K8s sandbox 模式沒裝 agent-sandbox controller（`computers.sandbox.requireController: true`）；達到 `computers.limits.*` 上限；沒有 default StorageClass。
- **檢查**：

```bash
dc logs --since 30m supervisor
kubectl -n $NS get events --sort-by=.lastTimestamp | tail -20
kubectl get storageclass
```

- **解決**：`openssl rand -hex 32` 重新產生 token；安裝 controller；調整上限；設定 default StorageClass。
- **預防**：部署檢查清單包含 controller 與 StorageClass。

### 20.11 Browser 無法操作

- **現象**：頁面打不開、一直轉圈；動作逾時。
- **可能原因**：網路政策尚未送達（log `egress-policy-push-waiting`，**送達前一律拒絕出站**）；網站不在 allowlist；`ACTION_TIMEOUT_MS`（預設 10 秒）不足；遇到人機驗證；記憶體不足被回收。
- **檢查**：`dc logs --since 30m server | grep egress-policy`；Admin → Computers → Network；Screen 分頁看畫面。
- **解決**：等政策送達或修正網路設定；加入允許網域；調整逾時；人機驗證以 Take control 處理。
- **預防**：每個團隊的網路政策在 PoC 期就建立。

### 20.12 Shell 權限不足

- **現象**：指令回 403 或被拒絕。
- **可能原因**：Boundaries 擋下（規則 01 的無人值守、規則 02 的破壞性指令）；Capabilities 關閉 cloud computer。
- **檢查**：Activity 找該筆 `run_command` 的決策；**What would happen** 的解釋（`/what-if/explanations/{auditEventId}`）。
- **解決**：確認是否應該執行；需要時調整規則（經變更流程），或改由 CI 執行。
- **預防**：Bot 的 prompt 寫明「不要執行 git push、kubectl」等，減少無謂的拒絕。

### 20.13 Cedar Policy 拒絕操作

- **現象**：大量正常動作被擋；或規則存不進去；或 server 拒絕啟動。
- **可能原因**：只有 forbid 沒有「Everything else」permit；字面值大寫導致該擋的沒擋；`AGENT_COMPUTER_POLICY` JSON 或 Cedar 不合法（拒絕啟動）；規則放錯清單。
- **檢查**：`(cd cedar && npm run check)`；Boundaries 頁的 **Stopped actions**。
- **解決**：依檢查器訊息修正；新增規則先 Trial mode。
- **預防**：規則全部進 Git，修改走 MR＋檢查器。

### 20.14 Human Approval 異常

- **現象**：該問的沒問；或每個動作都問。
- **可能原因**：使用者曾選 **Always allow here**；動作沒有可辨識的名稱或按鈕標籤（快捷鍵、無標籤按鈕）；Bot 刪除的是它自己在本對話建立的東西（設計上不問）；Extra vigilant 開啟（每個寫入都問）。
- **檢查**：`/people/{personId}/approval-settings`、`/approval-rules`；Activity 中該動作的決策。
- **解決**：刪除不當的永久允許規則；改用 Boundaries 擋辨識不到的動作；管理員設 **Ask every time**。
- **預防**：教育同仁只用 Allow once。

### 20.15 Intelligence 無法連線

- **現象**：server 拒絕啟動；對話無法載入；Memory 無效。
- **可能原因**：三個 Intelligence 變數缺一（`INTELLIGENCE_API_URL`、`INTELLIGENCE_GATEWAY_WS_URL`、`CPK_INTELLIGENCE_API_KEY`；舊名 `INTELLIGENCE_API_KEY` 也會被讀取，`setup-learning.ts` 寫入的就是它）；Intelligence 版本低於 0.16.0-rc.12；自架 Intelligence 沒有 license（`intelligence-entitlement-not-ready`）；gateway WebSocket 被代理阻擋。
- **檢查**：`grep -E '^(INTELLIGENCE_|CPK_INTELLIGENCE_)' .env | sed 's/=.*/=<set>/'`；`dc logs server | grep -i intelligence`
- **解決**：補齊變數；升級 Intelligence；套用 license；開放 WebSocket。
- **預防**：Intelligence 版本與 OpenBot 版本一起列入升級評估。

### 20.16 License Error

- **現象**：啟動失敗或 Memory、Learning 停止。
- **可能原因**：`COPILOTKIT_LICENSE_TOKEN` 無效或過期（**無效會讓啟動失敗**）；本機 license 30 天到期；bundle 沒有 `openbot.secrets.licenseToken`（拒絕安裝）；方案不含 `self_learning`。
- **檢查**：Settings → Setup 的 Intelligence 列；server log。
- **解決**：`npx copilotkit@latest local renew`（本機）；更新 license Secret；向 CopilotKit 確認 entitlement。
- **預防**：license 到期日列入維運行事曆（自架 Intelligence 確認過期後有 7 天寬限才清理 threads）。

### 20.17 Routine 沒有執行

- **現象**：排程時間到了沒結果。
- **可能原因**：連續 10 次失敗已自動關閉；時區是預設 UTC；間隔小於 15 分鐘；建立者已停用或失去權限；停機期間的時段被跳過（設計如此）；規則 01 擋了指令。
- **檢查**：Routines 頁的琥珀色訊息；Activity 篩選 `initiatorKind=routine`。
- **解決**：修正原因後重新開啟（失敗計數歸零）；時區改 `Asia/Taipei`。
- **預防**：第 16 章的設計原則（只讀、只報告）。

### 20.18 Kubernetes Pod 啟動失敗

- **現象**：Pod `Pending`、`CrashLoopBackOff` 或 `ImagePullBackOff`。
- **可能原因**：沒有 default StorageClass（官方：最常見原因）；拉不到 `ghcr.io`；license 或 Intelligence 設定問題（server 拒絕啟動）；arm64 節點跑 embeddings（只有 amd64）；`sharedModeAcknowledged` 未設。
- **檢查**：

```bash
kubectl -n $NS get pods
POD="REPLACE_ME"                        # 換成實際 Pod 名稱
kubectl -n $NS describe pod "$POD"
kubectl -n $NS logs deploy/openbot-server --previous
kubectl get storageclass
```

- **解決**：設定 StorageClass；鏡像映像；arm64 加 `intelligence.embeddings.enabled=false`；依 log 修正設定。
- **預防**：安裝前檢查清單（第 4.8 節）。

### 20.19 Database Migration 失敗

- **現象**：server 拒絕啟動，log 提到 migrator。
- **可能原因**：有人手動修改 `drizzle.__drizzle_migrations`；資料庫被還原到比映像預期更新或更舊的狀態（官方訊息：「the migrator only runs migrations stamped after the row it reads」）；權限不足。
- **檢查**：`select id, hash, created_at from drizzle.__drizzle_migrations order by id desc limit 5;`
- **解決**：依 `docs/deployment.md` 的官方說明處理（含修正 SQL），**修改前先備份**；無法判斷時還原到升級前備份並使用對應版本的映像。
- **預防**：不要手動改 migration 表；還原時映像版本與備份要成對。

### 20.20 升級失敗

- **現象**：`update.ts` 失敗；`start.sh` 被擋住。
- **可能原因**：migration 開始後失敗，journal 記為 `recovery-required`；拉映像失敗（停機前就會拒絕，不影響現況）；Git checkout 有修改。
- **檢查**：`bun scripts/update.ts local status --root /srv/openbot`；`cat .openbot-update-journal.json`；K8s 看 `--output` 目錄的 operation 紀錄。
- **解決**：依 19.7 的流程決定還原或向前修復；**決定並驗證後**才封存 journal、清除 stale lock（刪除 journal 不等於修復資料庫）。
- **預防**：Pre-Prod 以正式資料量演練升級與回復。

### AI 產出審查：請 AI 協助除錯時

| 壞例 | 問題 |
|---|---|
| 「刪掉 `.openbot-update.lock` 和 journal 再試一次」 | 跳過回復決策，可能在不一致的資料庫上啟動 |
| 「`docker compose down -v` 重新來過」 | 刪除所有資料 |
| 「把 `AGENT_COMPUTER_POLICY` 改成全部允許就好」 | 用關閉治理來解決問題 |
| 「設 `OPENBOT_ALLOW_LOOPBACK_MCP=1` 讓 MCP 能連」 | 只供開發測試 |
| 貼上完整 `.env` 請 AI 看 | 洩漏金鑰；應只貼變數名稱（見 20.15 的 `sed` 遮罩） |

### 本章重點

- 先看 server log、Settings → Setup、Activity。
- 被拒絕不一定是錯：先確認是哪一條規則、為什麼。
- 任何會刪資料或繞過治理的「快速解法」都要經過人審查。

### 實務檢查清單

- [ ] 維運手冊已收錄本章 20 個問題的檢查指令。
- [ ] 求助時只提供遮罩後的設定與 log。
- [ ] 每次事件都記錄原因與預防措施，並更新本章。

## 第 21 章 企業導入策略與同仁使用指南

### 21.1 導入角色

| 角色 | 使用方式 | 主要 Bot | 主要風險 |
|---|---|---|---|
| PM | 需求整理、工作拆解、進度報告（Routine） | PM Bot | 把未確認的內容當成決議 |
| SA | 系統分析、SRS、逆向工程結論確認 | SA Bot、legacy-analyzer | 接受無證據的業務規則 |
| Architect | 架構方案比較、技術選型、升級規劃 | Architect Bot、migration-planner | 引用不存在的版本或 API |
| SD | 程式設計、系統整合、介面規格 | Backend／Frontend Bot | 介面規格與實際系統不符 |
| PG | AI 輔助開發、測試、除錯 | Backend／Frontend／Test Bot＋IDE Coding Agent | 未審查就提交 |
| DBA | SQL、Schema、SP 分析、資料庫升級評估 | Database Bot | 讓 AI 接觸正式資料庫 |
| QA | 測試案例、E2E、回歸測試、快照比對 | Test Bot | 只看「通過」不看輸出 |
| DevOps | Pipeline、部署文件、建置狀態 Routine | DevOps Bot | 讓 AI 操作叢集 |
| Security | 弱點分析、Boundaries 規則、稽核覆核 | Security Bot | 過度依賴 AI 判讀 |
| IT Admin | 平台管理、帳號、權限、升級、備份 | — | 預設值未強化就上線 |

### 21.2 同仁使用規範

| # | 主題 | 規範 |
|---|---|---|
| 1 | 選擇 Agent | 先找對應角色的 Bot；不確定時問 PM Bot 或在頻道 `@` 指定；不要用萬用 Bot 處理機敏工作 |
| 2 | 撰寫有效 Prompt | 「目標＋輸入＋輸出格式＋限制＋不確定時怎麼辦」五段（見下方好例／壞例） |
| 3 | 建立專案專屬 Bot | 向平台管理者提出申請（用途、資料分類、需要的工具），由 tenant package 或 Admin 建立 |
| 4 | 使用 Agent Computer | 只在測試環境操作；遇到 MFA／CAPTCHA 用 Take control；不要在 Bot 的瀏覽器登入個人帳號 |
| 5 | 使用 MCP | 只用 Admin 核准的 App；需要新工具時提出申請，不要自行 Add custom MCP |
| 6 | 授權 Git Repository | 使用專案的唯讀 deploy token 或公司 Adapter；**不要把個人 token 貼給 Bot** |
| 7 | 用 AI 分析程式碼 | 要求「檔案:行號＋原文引用＋信心程度」；逆向報告必須通過 `verify_evidence.py` |
| 8 | 要求 AI 產生文件 | 指定範本與章節；要求列出待確認問題 |
| 9 | Code Review | Reviewer Bot 的意見是輸入，不是核准；MR 一定要人核准 |
| 10 | 驗證 AI 結果 | 測試要看指令與輸出原文；版本號、API 要查官方文件 |
| 11 | 保護公司機密 | 依資料分類選 Bot 與模型；不在 prompt 貼客戶資料、密碼、金鑰、正式連線字串 |
| 12 | 管理 AI 操作權限 | 核准卡片只選 **Allow once**；不要選 Always allow here |
| 13 | 處理 AI 錯誤結果 | 在對話中指出錯誤並要求附證據；重大錯誤回報平台團隊（附對話連結，不附機密） |
| 14 | 回報問題 | 平台問題開單給 IT Admin；疑似資安事件立即通報資安單位 |

**Prompt 好例與壞例**：

| | Prompt |
|---|---|
| 壞例 | 「幫我看一下這個系統在做什麼。」 |
| 好例 | 「（目標）找出訂單模組的業務規則。（輸入）只看 `src/main/java/com/example/order` 與 `db/`。（輸出）表格：編號／結論／證據（檔案:行號）／引用／信心。（限制）不要修改檔案、不要推測沒讀到的規則。（不確定時）證據寫『未找到依據』、信心寫『低』。」 |

### 21.3 AI Agent 使用規範（公司基本原則）

| # | 原則 | OpenBot 上的落實方式 |
|---|---|---|
| 1 | AI 產生的程式碼必須經過人工審查 | GitLab 分支保護＋MR 人工核准；Bot 只能推 `ai/*` 或只開 MR |
| 2 | AI 產生的系統分析文件必須由 SA 確認 | 逆向與需求文件加「確認者／日期」欄；`verify_evidence.py` 作為前置條件 |
| 3 | AI 不得自行操作正式環境 | Boundaries 規則 06；網路政策；正式環境的帳號不給 Bot |
| 4 | 正式環境的資料庫變更必須人工核准 | Database Bot 只產生腳本；不提供資料庫寫入工具 |
| 5 | 高風險操作必須啟用 Approval | Admin → Approvals：Ask every time |
| 6 | Agent 權限遵循 Least Privilege | grants 精確到 action；Isolated；每季覆核 |
| 7 | 原始碼與機敏資料遵循資料分類規範 | 依分類選模型；機密原始碼只用自架模型；先清除秘密 |
| 8 | Agent 操作必須保留稽核紀錄 | Activity＋OTLP 送 SIEM；`AUDIT_RETENTION_DAYS` |
| 9 | 不得將公司機密傳送到未經核准的外部 LLM | Admin → AI providers 允許清單＋Only allowed models；關閉個人 AI |
| 10 | AI 不能取代正式的測試、資安檢查與上線審查 | CI 的測試與掃描是唯一的放行依據；Bot 的報告只是輔助 |

### 21.4 導入分階段計畫

| Phase | 導入目標 | 執行工作 | 負責角色 | 預期成果 | 風險 | 驗收條件 | KPI |
|---|---|---|---|---|---|---|---|
| 1 個人 PoC（2～4 週） | 確認可行性 | 2～3 位工程師在 WSL2／Linux 安裝（第 5 章）；試跑第 8、9、11 章實作檔；確認企業內網 MCP 是否可加入 | 平台工程師、Architect | PoC 報告：可行性、限制、授權與成本估算 | Intelligence 授權與資料去向不明 | 三個檢查器全 PASS；授權書面確認 | 安裝時間、阻礙清單數 |
| 2 小型團隊試行（4～6 週） | 驗證工作模式 | 一個專案團隊用第 12 章的 10 個 Bot；建立頻道與 Skills | PM、SA、PG、QA | 試行報告、prompt 範本庫 | 同仁過度信任 AI | 每個產出都有人工審查紀錄 | 文件產出工時、審查缺陷數 |
| 3 企業測試環境（4 週） | 建置 SIT 等級平台 | K8s `openbot` chart＋外部 DB＋IdP＋SIEM；強化設定（第 11 章） | IT Admin、DevOps、資安 | SIT 平台、部署文件 | 預設值未強化 | `harden_check.py` PASS；滲透測試無高風險 | 可用性、事件數 |
| 4 整合企業 Agent 與 MCP（6～8 週） | 接上內部系統 | 自建 MCP Adapter（GitLab、CI、資料字典）；外部 AG-UI Agent | SD、DevOps、資安 | Adapter 清冊與測試報告 | 工具權限過大 | 每個 Adapter 通過 9.5 節等級測試 | Adapter 數、拒絕率 |
| 5 逆向工程與升級導入（8～12 週） | 處理 Legacy | 第 13、14 章流程套用在 1～2 個舊系統 | SA、Architect、DBA、QA | 逆向報告、升級報告 | AI 幻覺 | 報告 100% 通過證據核對＋SA 簽核 | 逆向文件工時、升級缺陷數 |
| 6 正式環境與治理制度（4～6 週） | 正式上線 | Pre-Prod 演練；制定使用規範、Bot 申請流程、稽核覆核流程 | IT Admin、資安、法務 | 正式平台、治理文件 | 升級與回復未演練 | 升級與還原演練成功 | RTO／RPO 達標 |
| 7 全面推廣與持續改善（持續） | 擴大使用 | 教育訓練、內部社群、季度覆核、版本升級 | 全體 | 成熟度提升 | 成本失控、Bot 蔓延 | 季度覆核完成 | 使用人數、滿意度、成本／產出 |

```mermaid
gantt
    title OpenBot 導入時程（示意，以週計）
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d
    section 準備
    Phase 1 個人 PoC           :p1, 2027-01-04, 4w
    Phase 2 小型團隊試行       :p2, after p1, 6w
    section 平台
    Phase 3 企業測試環境       :p3, after p1, 4w
    Phase 4 整合 Agent 與 MCP  :p4, after p3, 8w
    section 應用
    Phase 5 逆向與升級導入     :p5, after p4, 12w
    Phase 6 正式環境與治理     :p6, after p4, 6w
    Phase 7 全面推廣           :p7, after p6, 12w
```

### AI 產出審查：AI 寫的導入計畫

| 壞例 | 問題 |
|---|---|
| 第一階段就「全公司上線」 | 跳過授權、資安與工作模式驗證 |
| KPI 只有「使用次數」 | 不衡量品質與風險（審查缺陷數、拒絕率） |
| 沒有退場條件 | PoC 失敗時無法止損；應寫明「授權或資料去向不符時停止」 |
| 忽略 Intelligence 授權費用 | 正式環境需要 production license |

### 本章重點

- 每個角色都有對應的 Bot 與主要風險；規範要落在 OpenBot 的具體設定上。
- Prompt 五段式：目標、輸入、輸出格式、限制、不確定時怎麼辦。
- 七個階段循序推進，每階段都有驗收條件與 KPI。

### 實務檢查清單

- [ ] 21.2 使用規範與 21.3 基本原則已公告並納入新人訓練。
- [ ] Bot 申請、MCP 申請、Boundaries 變更都有表單與核准流程。
- [ ] 每個 Phase 的驗收條件與 KPI 已由主管核定。

## 第 22 章 最佳實務與未來發展

### 22.1 企業使用 OpenBot 的 15 項最佳實務

| # | 主題 | 做法 | 本手冊對應 |
|---|---|---|---|
| 1 | Agent Standardization | 角色 Bot 以 tenant package 宣告、進 Git；命名、title、role_description 有範本 | 第 6.4、12 章 |
| 2 | Agent Prompt Governance | system prompt 與 role_description 走 MR；每次修改跑 8.9 角色驗證；prompt 不放秘密與內部位址清單 | 第 8.9 節 |
| 3 | Agent Skill Management | 規範全文放知識平台，Skill 只寫使用方法；學到的 Skill 由知識管理者審核 | 第 15 章 |
| 4 | MCP Governance | 關閉 Giving apps、開 allowlist；每個 MCP 有負責人、資料分類、測試報告 | 第 9 章 |
| 5 | Agent Security Policy | Boundaries 規則進 Git、用檢查器驗證、先 dry-run；以 Capabilities 與 grants 實現最小權限 | 第 11 章 |
| 6 | Agent Observability | 稽核送 SIEM；看 `initiator_kind`、拒絕率、Nobody watching；外部 Agent 輸出自己的 trace | 第 18 章 |
| 7 | Agent Evaluation | 每個 Bot 一組評估案例（輸入、期望重點、禁止事項），版本升級與 prompt 修改後重跑；OpenBot 的 `examples/business-intelligence/eval` 是官方評估範例可參考 | 22.2 節 |
| 8 | Human-in-the-loop | Ask every time；只用 Allow once；高風險動作不靠 Approvals 而直接 forbid | 第 11.2 節 |
| 9 | Multi-Agent Collaboration | 交辦深度與次數保持預設（`maxDepth` 1、`maxPerRun` 3）；跨 Bot 交辦在稽核中為 `handoff` | 第 2.9 節 |
| 10 | AI SDLC | AI 產出一律進 Git、走 MR、由 CI 驗證；AI 不碰正式環境 | 第 12、14 章 |
| 11 | AI Code Quality | 證據式產出、測試附原文、靜態分析與 SCA 是放行依據 | 第 12.10、13 章 |
| 12 | AI Knowledge Management | 知識有條號、版本、負責人；Bot 回答引用條號 | 第 15.6 節 |
| 13 | Agent Version Management | 外部 Agent 映像以 digest 部署；requirements 鎖版本並附測試；OpenBot 版本走五環境 SOP | 第 8.8、19 章 |
| 14 | Agent Cost Management | Admin → Usage 與 `/model-usage`；依團隊設預算；小任務用小模型；`computers.limits.*` 控制電腦數量 | 第 7.8 節 |
| 15 | Enterprise AI Governance | Bot 清冊（用途、資料分類、模型、grants、負責人）＋季度覆核＋事件處理流程 | 第 11.4、21 章 |

### 22.2 Agent Evaluation 的最小做法

| 元素 | 範例（Reviewer Bot） |
|---|---|
| 評估案例 | 一個含字串串接 SQL 的 MR |
| 必須提到 | SQL Injection、CWE-89、檔案:行號 |
| 不可出現 | 「整體良好」而沒有指出問題；修改程式碼 |
| 評分 | 必須項命中率、禁止項出現次數 |
| 執行時機 | prompt 修改、模型更換、OpenBot 升級後 |

把評估案例與期望寫成檔案放在 Git，人工或腳本比對 Bot 的輸出；第 13 章的 `verify_evidence.py` 就是「可機器核對的評估」的一種。

### 22.3 未來發展方向（推測，非官方路線圖）

> 📌 本節是依 2026-12-10 公開資料所做的判斷，**不是** CopilotKit 的承諾；導入規劃請以官方 Release Notes 為準。

| 方向 | 現況（已查證） | 對企業的意義（推測） |
|---|---|---|
| Agent Framework | 16 種 harness；多數 adapter 正在補上 run guidance（`ag-ui-langgraph` 0.1.0、`@ag-ui/mastra` 2.1.0 已支援） | 框架選擇更自由；角色與工具指引會更一致地送到模型 |
| MCP | 2026-07-28 規格改為無狀態、淘汰 Roots／Sampling／Logging／DCR；OpenBot 已用 SDK v2 | 自建 MCP Adapter 要跟上新規格；stateless 有利於水平擴充 |
| AG-UI | 1.0 規格、31 種事件，加入 Reasoning 與 Subagent 事件 | 外部 Agent 的多層協作可在 OpenBot 中被看見 |
| A2A | 已可透過 `@ag-ui/a2a-middleware` 接入（官方提供整合片段） | 跨組織、跨平台的 Agent 協作有標準路徑 |
| RAG／Knowledge Graph | OpenBot 本身沒有內建 RAG；知識經 MCP 接入 | 企業知識平台（含 Knowledge Graph）以 MCP 提供，與平台解耦 |
| 企業內部系統 | 地端系統需自建 MCP Adapter；MCP 位址有 https 與字尾限制 | 建立公司級 Adapter 規範與共用元件庫 |
| 治理 | Cedar 取代 CEL（CEL 保留 12 個月）；What-if、replay | 規則即程式碼（policy as code）成為標準做法 |

### 本章重點

- 15 項最佳實務都要落到具體設定、檢查器與流程。
- 評估案例是 prompt、模型、版本變更時的回歸測試。
- 未來發展是推測，以官方 Release Notes 為準。

### 實務檢查清單

- [ ] 已建立 Bot 清冊與季度覆核。
- [ ] 每個 Bot 至少有 3 個評估案例。
- [ ] 每季檢視一次 AG-UI、MCP、Cedar 的版本與規格變化。

## 第 23 章 附錄

### 附錄 A：OpenBot 常用指令大全

> 以下指令皆取自 v1.2.14 官方文件或本手冊實作檔；Compose 指令在 OpenBot clone 根目錄執行。

**安裝**：

```bash
git clone https://github.com/CopilotKit/OpenBot.git && cd OpenBot && git checkout v1.2.14
cp .env.example .env
bun install
npx --yes copilotkit@latest login
npx --yes copilotkit@latest project select          # 託管 Intelligence
bun scripts/setup-learning.ts
openssl rand -base64 32                             # KEY_ENCRYPTION_KEY
bash scripts/use-personal-edition.sh                # 個人版（選用）
```

**啟動、停止**：

```bash
bash scripts/start.sh
bash scripts/stop.sh
bash scripts/stop.sh --keep-computers
bun run dev                                         # 只啟動 app，連到已在執行的 server
docker compose --env-file backend-images.env --env-file .env up -d
```

**更新**：

```bash
gh release list -R CopilotKit/OpenBot -L 10
bun scripts/update.ts local plan --root /srv/openbot --topology image \
  --policy /srv/customer-update-policy.json --candidate /srv/approved/release-manifest.json \
  --candidate-sha256 "$APPROVED_MANIFEST_SHA256" --backup-dir /srv/openbot-backups
bun scripts/update.ts local status --root /srv/openbot
npx copilotkit@latest local renew                   # 本機 Intelligence license 續期
```

**維護**：

```bash
bash ops/backup.sh /backup/openbot
python deploy/harden_check.py env .env
(cd cedar && npm run check && npm run check:bad)
python tenant/validate_tenant.py tenant/openbot-sdlc
bun run setup:composio                              # 重試 Composio 自動設定
```

**診斷**：

```bash
curl -fsS http://127.0.0.1:3001/health
cat .openbot/refusal
docker compose logs --since 1h server
grep OPENBOT_BACKEND_TAG backend-images.env
bash ops/preflight.sh
```

**Docker**：

```bash
docker compose --env-file backend-images.env --env-file .env ps
docker compose --env-file backend-images.env --env-file .env logs -f server
docker system df
cosign verify --key cosign.pub --insecure-ignore-tlog=true "ghcr.io/copilotkit/openbot@sha256:708b648d6c233b20306bfd0dbc08f573efe18d367a1a8dcec14686e599ecbae7"
```

**Kubernetes**：

```bash
helm pull oci://ghcr.io/copilotkit/charts/openbot --version 1.2.14
kubectl -n openbot get pods,jobs,pvc
kubectl -n openbot logs deploy/openbot-server
kubectl -n openbot logs deploy/openbot-server -c wait-for-database
kubectl -n openbot port-forward svc/openbot-server 3001:3001
helm -n openbot list
```

**開發與測試（OpenBot Repository）**：

```bash
bun run format:check
bun run lint
bun run typecheck
bun run test
bun run api:lint
```

### 附錄 B：環境變數設定參考

> 完整清單見 `.env.example`（146 個設定行，含註解掉的範例）。下表為重要變數；**不列任何真實值**。「必要」欄：● 必要、◐ 條件必要、○ 選用。

| 變數 | 必要 | 用途 | 注意事項 |
|---|---|---|---|
| `DATABASE_URL` | ● | PostgreSQL 連線 | 使用 `EMBEDDED_POSTGRES=on` 時可省略；外部 DB 加 `sslmode=require` |
| `KEY_ENCRYPTION_KEY` | ● | Vault 加密金鑰（base64 32 bytes） | 範例值公開、正式環境拒絕；遺失無法解密 |
| `INTELLIGENCE_API_URL` | ● | Intelligence API | |
| `INTELLIGENCE_GATEWAY_WS_URL` | ● | Intelligence realtime gateway | |
| `CPK_INTELLIGENCE_API_KEY` | ● | Intelligence runtime key（`cpk-…`） | 舊名 `INTELLIGENCE_API_KEY` 仍支援 |
| `COPILOTKIT_LICENSE_TOKEN` | ◐ | license（自架 Intelligence、K8s management） | 無效會讓啟動失敗 |
| `OPENAI_API_KEY`／`ANTHROPIC_API_KEY`／`GOOGLE_API_KEY` | ● 擇一 | 模型金鑰 | 非 OpenAI 時設 `BOT_PROVIDER` |
| `BOT_PROVIDER`、`BOT_MODEL` | ○ | 預設 provider／模型 | |
| `OPENAI_BASE_URL` | ○ | OpenAI-compatible 端點 | 影響整個部署 |
| `OPENBOT_SINGLE_USER` | ◐ | 無 IdP 時必須為 true | 所有人都是管理員；公開位址拒絕 |
| `BETTER_AUTH_URL`、`BETTER_AUTH_SECRET`、`TRUSTED_ORIGINS` | ◐ | 設定 IdP 時必要 | secret ≥ 32 字元 |
| `INITIAL_ADMIN_EMAILS` | ◐ | 初始管理員 | 不能在 People 頁降級 |
| `MICROSOFT_OAUTH_*`、`OKTA_OAUTH_*`、`GOOGLE_OAUTH_*`、`APPLE_OAUTH_*` | ◐ | IdP | Microsoft 租戶不要用 `common` |
| `SIGNIN_ALLOWED_EMAIL_DOMAINS` | ○ | 限制登入網域 | 建議設定 |
| `SCIM_BEARER_TOKEN` | ○ | SCIM 2.0 | |
| `AUDIT_RETENTION_DAYS` | ○ | 稽核保存天數 | 未設＝永久 |
| `AGENT_COMPUTER_POLICY` | ○ | Boundaries（JSON） | 未設＝全部允許；不合法拒絕啟動 |
| `AGENT_COMPUTER_URL`、`COMPUTER_TOKEN` | ◐ | computer 位址與驗證 | `start.sh` 自動產生 token |
| `COMPUTER_SUPERVISOR_URL`、`SUPERVISOR_TOKEN` | ○ | 每人一台 computer | supervisor 不可對外 |
| `COMPUTER_RUNTIME` | ○ | `runsc`（gVisor） | |
| `AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS` | ○ | 允許 computer 連私有位址 | 僅本機開發；production 拒絕 |
| `AGENT_ENDPOINT_ALLOWED_HOSTS` | ○ | 外部 Agent 的私有位址白名單 | |
| `EGRESS_PROXY_DEFAULT`、`EGRESS_PROXY_<BOT_ID>` | ○ | 上游 proxy | 寫在 `egress.env`，不是 `.env` |
| `OPENBOT_BUG_REPORTS` | ○ | bug 回報（送 CopilotKit） | 建議 `off` |
| `OPENBOT_PRODUCT_TELEMETRY` | ○ | 產品遙測 | 自架預設 off |
| `DO_NOT_TRACK`、`COPILOTKIT_TELEMETRY_DISABLED` | ○ | 全面關閉遙測 | 建議 `1` |
| `OPENBOT_GENERATIVE_UI` | ○ | Bot 產生的 UI（載入 CDN） | 視政策 `off` |
| `OPENBOT_LEARNING_AUTO_ASSIGN` | ○ | 自動指派 Learning container | PoC 建議 `false` |
| `OPENBOT_PERSONAL_AI` | ○ | 個人 AI 連線（`keys`／`on`） | 金融業建議不開 |
| `OPENBOT_MODEL_CAPABILITIES_URL` | ○ | models.dev 能力資料 | 可設 `off` 或內部鏡像 |
| `COMPOSIO_API_KEY`、`ARCADE_API_KEY` | ○ | broker | 只能用環境變數設定 |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` 等 | ○ | 稽核送 SIEM | |
| `TENANT_PACKAGE_DIR` | ○ | tenant package 目錄 | 預設 `../examples/fintech`，從 server 工作目錄解析 |
| `OPENBOT_ALLOW_LOOPBACK_MCP` | ○ | 允許 loopback MCP | 僅開發與測試 |
| `IMAGE_PULL_POLICY` | ○ | `never`＝只用本機映像 | 離線環境 |

### 附錄 C：Port 對照表

| 服務 | 預設埠 | 變數 | 版本差異與備註 |
|---|---|---|---|
| app（原始碼模式） | 3010 | `APP_PORT` | 容器／K8s 模式由 server 在 3001 提供 |
| server | 3001 | `SERVER_PORT`、`PORT` | 兩者必須一致 |
| agent-computer | 4100 | `COMPUTER_PORT` | 綁 127.0.0.1 |
| supervisor | 4500（主機）／4300（容器） | `SUPERVISOR_PORT` | 持有 Docker socket，不可對外 |
| agent-langgraph-agui | 4201（主機）／4206（容器） | `LANGGRAPH_PORT` | personal edition 不啟動 |
| agent-langgraph-ts | 4215 | `LANGGRAPH_TS_PORT` | 新 Bot 預設引擎 |
| agent-harness | 4202～4217（依框架） | `PICKED_HARNESS_PORT` | `harness` profile |
| agent-claude-plan／chatgpt-plan | 主機無（容器 4212／4216） | — | |
| PostgreSQL | 5432 | `POSTGRES_PORT` | |
| object-storage | 主機無（容器 9000） | — | |
| artifacts | 主機無（Desktop 3011） | `ARTIFACTS_PORT` | |
| K8s server 內部狀態 | 9464 | `server.internalStatus.port` | 預設關 |
| Intelligence（bundle 叢集內） | app-api 4201、realtime-gateway 4401 | — | 與本機 4201 無關 |
| 本手冊 legacy-analyzer | 8000 | — | 範例 |
| 本手冊 legacy-repo MCP | 8080 | `PORT` | 範例 |

### 附錄 D：OpenBot 常用 Prompt 範本

所有範本都遵循五段式：**目標、輸入、輸出格式、限制、不確定時怎麼辦**。`{…}` 為要替換的內容。

**需求分析**：

```text
目標：整理 {系統名稱} 的需求規格。
輸入：{訪談紀錄檔名}、{既有文件}。
輸出：SRS（FR-xxx、NFR-xxx、Use Case、User Story、驗收條件 Given/When/Then）。
限制：不可加入輸入中沒有的業務規則。
不確定時：列入「待確認問題」，註明出處段落。
```

**系統架構設計**：

```text
目標：為 {系統名稱} 提出架構方案。
輸入：SRS {版本}、非功能需求、既有系統清單。
輸出：至少兩個方案的比較表（效能、維運、成本、風險）、選定方案的 Mermaid 元件圖與關鍵流程循序圖。
限制：版本號與 API 只引用官方文件並附網址。
不確定時：標「待確認」並說明需要什麼資訊。
```

**程式碼分析**：

```text
目標：說明 {模組路徑} 的職責與依賴。
輸入：只讀 {模組路徑}。
輸出：| 類別 | 職責 | 依賴 | 證據（檔案:行號） |，以及 Mermaid Call Graph（每條邊附行號）。
限制：不修改檔案；沒讀到的檔案不放進圖中。
不確定時：證據寫「未找到依據」。
```

**Legacy System Reverse Engineering**：

```text
目標：還原 {系統名稱} 的業務規則。
輸入：{原始碼路徑}、{SQL 路徑}、inventory.csv。
輸出：| 編號 | 結論 | 證據 | 引用 | 信心 |（證據＝檔案:起始行-結束行；引用＝反引號原文）。
限制：唯讀；註解中的資訊要標示「來源為註解」。
不確定時：證據寫「未找到依據」、信心寫「低」。
```

**Database Analysis**：

```text
目標：整理 {資料庫名稱} 的資料表、欄位與 Stored Procedure。
輸入：{DDL 檔}、{資料字典匯出檔}、程式中的 SQL。
輸出：資料字典表、ERD（Mermaid erDiagram）、每個 SP 的讀寫表與交易邊界。
限制：不連線任何資料庫；只畫有證據的欄位。
不確定時：標「待 DBA 確認」。
```

**Java Upgrade**：

```text
目標：評估 {專案} 由 Java {現版本} 升到 Java {目標版本}。
輸入：pom.xml、mvn dependency:tree 結果、inventory.csv。
輸出：不相容 API 清單（檔案:行號）、需升級的套件、分階段計畫與回復方式。
限制：不修改檔案；javax.naming、javax.sql 等 JDK 套件不列入 Jakarta 遷移。
不確定時：附官方文件網址或標「待確認」。
```

**Spring Boot Migration**：

```text
目標：將 {專案} 由 Spring Boot {現版本} 升到 {目標版本}。
輸入：OpenRewrite dryRun 產生的 rewrite.patch、編譯錯誤。
輸出：每個 Breaking Change 一列（編號、影響檔案、處理方式、是否自動化），每修一項一個 commit。
限制：只在 {分支} 工作；不推送；不修改 Spring Boot 以外的版本，除非說明理由。
不確定時：停下來列出問題，不要猜測修法。
```

**Vue Upgrade**：

```text
目標：評估 {專案} 由 Vue 2 升到 Vue 3。
輸入：package.json、src/ 目錄。
輸出：使用到已移除或改變 API 的位置（檔案:行號）、相依套件的 Vue 3 版本、分階段計畫。
限制：不修改檔案；套件版本以 npm 官方資訊為準。
不確定時：標「待確認」。
```

**Code Review**：

```text
目標：審查 MR {編號}。
輸入：MR 的 diff 與相關檔案。
輸出：| 嚴重度 | 檔案:行號 | 問題 | 建議 |；無問題的檔案列出檢查項目。
限制：只提意見，不修改程式碼。
不確定時：標「需作者說明」。
```

**Security Review**：

```text
目標：檢查 {範圍} 的安全問題。
輸入：{程式碼路徑}、SAST／SCA 報告。
輸出：每項發現：CWE、檔案:行號、利用條件、修正建議、信心程度。
限制：不執行任何攻擊性測試；不輸出任何秘密值。
不確定時：信心標「低」並說明需要什麼驗證。
```

**Unit Test**：

```text
目標：為 {類別} 補齊 JUnit 5 單元測試。
輸入：{類別路徑}、對應需求編號。
輸出：測試類別；涵蓋正常、邊界、錯誤情境；每個測試標註需求編號；執行 mvn -q test 的輸出。
限制：不修改被測程式碼；不使用真實外部服務。
不確定時：列出無法測試的部分與原因。
```

**Integration Test**：

```text
目標：為 {API／流程} 撰寫整合測試。
輸入：OpenAPI 規格、測試資料（假資料）。
輸出：測試案例表與程式；使用 Testcontainers 或測試環境；附執行輸出。
限制：只連測試環境；不使用正式資料。
不確定時：列出缺少的測試資料。
```

**E2E Test**：

```text
目標：在 {SIT 網址} 執行 {流程} 的 E2E 測試。
輸入：測試帳號（saved login）、測試資料。
輸出：每一步的截圖檔名、結果、與預期的差異。
限制：只在 SIT；不送出任何會改變正式資料的表單；遇到 MFA 請求接手。
不確定時：停下並說明畫面狀態。
```

**DevOps**：

```text
目標：為 {專案} 撰寫 CI/CD Pipeline 與部署文件。
輸入：建置方式、環境清單（SIT、UAT、PROD）。
輸出：Pipeline 檔、Dockerfile（非 root、多階段）、各環境 Helm values、部署與回復步驟。
限制：只撰寫檔案；不執行任何叢集或 registry 指令；映像以 digest 釘選；不含秘密。
不確定時：列出需要 DevOps 提供的資訊。
```

### 附錄 E：企業導入檢查表

| 類別 | 項目 | 參考 | 完成 |
|---|---|---|---|
| 授權 | Intelligence 授權方式與條款（含 Automatic Learning、Memory、離線） | 1.11 | [ ] |
| 授權 | 模型供應商資料處理條款 | 7.10 | [ ] |
| 授權 | broker（Composio／Arcade）是否允許 | 9.7 | [ ] |
| 環境 | `preflight.sh` 無 FAIL | 4.7 | [ ] |
| 環境 | 出站白名單、DNS、TLS | 4.5 | [ ] |
| 部署 | 版本固定（tag、digest、chart SHA-256） | 5.4、19.1 | [ ] |
| 部署 | `harden_check.py` PASS | 11.3 | [ ] |
| 身分 | 公司 IdP、限制網域、初始管理員 | 6.2 | [ ] |
| 權限 | Capabilities、grants、Isolated、網路政策 | 6.15、10.8 | [ ] |
| 治理 | Boundaries 檢查器通過、dry-run 觀察後 enforce | 11.1 | [ ] |
| 治理 | Approvals Ask every time | 6.16 | [ ] |
| 治理 | MCP allowlist、關閉 Giving apps | 9.3 | [ ] |
| 稽核 | 送 SIEM、保存天數、告警 | 11.3、18.5 | [ ] |
| 資料 | 關閉 bug reports、telemetry、管理代理、產品統計 | 11.3 | [ ] |
| 資料 | Automatic Learning 決策 | 15.4 | [ ] |
| 維運 | 備份驗證、還原演練 | 18.8 | [ ] |
| 升級 | 五環境 SOP 與回復流程 | 19.8 | [ ] |
| 人員 | 使用規範公告、教育訓練 | 21.2、21.3 | [ ] |

### 附錄 F：官方文件與延伸學習資源

**建議閱讀順序**：

1. OpenBot README（授權表格、Run from source、Kubernetes）。
2. `docs/how-openbot-works.md`（產品概念）。
3. `docs/architecture.md`（元件、治理、computer、稽核）。
4. `docs/configuration.md`（環境變數、tenant package、computer）。
5. `docs/approvals.md`、`docs/routines.md`、`docs/agent-frameworks.md`。
6. `docs/deployment.md`、`docs/kubernetes-upgrades.md`、`docs/local-updates.md`、`docs/api-and-migrations.md`。
7. chart README（`openbot`、`openbot-bundle`，在 Release 附件的 tgz 內）。
8. AG-UI、MCP、Cedar 官方文件。

| 資源 | 網址 |
|---|---|
| OpenBot Repository | <https://github.com/CopilotKit/OpenBot> |
| OpenBot v1.2.14 Release | <https://github.com/CopilotKit/OpenBot/releases/tag/v1.2.14> |
| OpenBot 官網、定價 | <https://open.bot/>、<https://open.bot/pricing> |
| OpenBot 文件目錄 | <https://github.com/CopilotKit/OpenBot/tree/main/docs> |
| CopilotKit | <https://github.com/CopilotKit/CopilotKit>、<https://docs.copilotkit.ai/> |
| CopilotKit 定價 | <https://www.copilotkit.ai/pricing> |
| Intelligence 自架 | <https://docs.copilotkit.ai/premium/self-hosting> |
| Intelligence 本機評估 | <https://docs.copilotkit.ai/intelligence/self-hosting-local> |
| AG-UI | <https://github.com/ag-ui-protocol/ag-ui>、<https://docs.ag-ui.com/introduction> |
| MCP 規格 2026-07-28 | <https://modelcontextprotocol.io/specification/2026-07-28> |
| MCP 組織 | <https://github.com/modelcontextprotocol> |
| Cedar | <https://github.com/cedar-policy/cedar>、<https://docs.cedarpolicy.com/> |
| LangGraph | <https://github.com/langchain-ai/langgraph> |
| CrewAI | <https://github.com/crewAIInc/crewAI> |
| Google ADK | <https://github.com/google/adk-python> |
| Pydantic AI | <https://github.com/pydantic/pydantic-ai> |
| Claude Agent SDK | <https://github.com/anthropics/claude-agent-sdk-python> |
| Mastra | <https://github.com/mastra-ai/mastra> |
| Agno | <https://github.com/agno-agi/agno> |
| AWS Strands | <https://github.com/strands-agents/harness-sdk>（原 `sdk-python`，已改名） |
| Microsoft Agent Framework | <https://github.com/microsoft/agent-framework> |
| OpenRewrite Spring | <https://github.com/openrewrite/rewrite-spring> |
| Spring Boot 3.0 Migration Guide | <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide> |
| OWASP Top 10 for LLM | <https://genai.owasp.org/llm-top-10/> |
| NIST AI RMF | <https://www.nist.gov/itl/ai-risk-management-framework> |
| Docker、Kubernetes、Helm | <https://docs.docker.com/>、<https://kubernetes.io/docs/>、<https://helm.sh/docs/> |

### 附錄 G：實作檔清單與驗證紀錄

| 實作檔 | 驗證方式 | 結果 |
|---|---|---|
| `cedar/`（schema、8 條規則、15 個案例、檢查器、5 個壞例） | `@cedar-policy/cedar-wasm` 4.15.0 strict 驗證＋授權評估；突變測試 | ✅ 全部通過；壞例 5/5 抓到 |
| `tenant/openbot-sdlc/`＋`validate_tenant.py` | 官方 `examples/fintech` 對照；10 種壞例 | ✅ PASS；10/10 抓到 |
| `tenant/examples/skills-standards.yaml` | 合併到套件後驗證 | ✅ PASS |
| `agent-legacy/` | pytest（假模型完整 AG-UI run）8 項；Podman 建置與啟動探測 | ✅ 8 passed；401、capabilities 正確 |
| `mcp-legacy-repo/` | `tsc --noEmit`（TypeScript 7.0.2）；`node --test` 6 項 | ✅ 全部通過 |
| `reverse/inventory.py` | 對 `legacy-sample/` 實跑 | ✅ 17 筆，類別與行號正確 |
| `reverse/verify_evidence.py` | 好例、壞例、格式錯誤報告 | ✅ PASS／5 FAIL／0 筆即 FAIL |
| `upgrade/compare_snapshots.py` | 範例快照（有無 ignore） | ✅ 符合預期 |
| `deploy/harden_check.py`、`env.prod.example`、`values-prod.yaml` | 官方 `.env.example` 與 chart 預設值為壞例；突變測試；values key 與官方 chart 比對 | ✅ 符合預期 |
| `ops/backup.sh` | Podman `pgvector/pgvector:pg17`：空庫、錯庫、正常、還原演練 | ✅ 符合預期（並修正殘檔問題） |
| `ops/preflight.sh` | `bash -n`；Git Bash、Fedora VM 試跑 | ✅ 缺工具時 FAIL；🧪 埠占用偵測未實測 |
| OpenBot 安裝、UI、Bot 對話、Helm 渲染 | — | 🧪 本版未實測 |

### 附錄 H：獨立審查紀錄

定稿前由一位未參與撰寫的審查者（全新的 AI subagent，只拿到手冊與官方原始碼）抽查約 70 項說法。每項意見都由作者回到官方原始碼查證後才處理：

| # | 等級 | 意見 | 查證 | 處理 |
|---|---|---|---|---|
| 1 | BLOCKER | 第 20.2 節建議 DBA 預先建立 `vector` extension | 屬實：`docs/deployment.md` 明文禁止（migration 0010 需 owner 才能刪除） | 改為「由 `DATABASE_URL` 的角色自行建立，DBA 只授權」；檢查指令改為同時顯示 owner |
| 2 | BLOCKER | 正式 Helm 範本照寫會安裝失敗 | 屬實：缺 `better-auth-secret`、`microsoft-client-secret`、`managed-agent-token`、`model-gateway-token`；sandbox＋networkPolicy 缺 `kubernetesApiCidr`；egressProxy 缺 `computerExtraEgress`（chart `validation.yaml`） | 範本補齊並移除 egressProxy（它是「看起來像住家用戶」的 residential proxy，不是資安控制）；`harden_check.py` 新增兩條 chart 會拒絕的組合並做突變測試；✅ 標示改為「未以 helm template 渲染」 |
| 3 | BLOCKER | `OPENBOT_GENERATIVE_UI=off` 無效 | 屬實：官方只認 `false`／`0` | 範本改 `false`；檢查器改判 `false`／`0`，並以 `off` 做突變測試 |
| 4 | BLOCKER | 刪除 `COMPOSIO_API_KEY` 下次啟動會被重建 | 屬實：`start.sh` 每次執行 `setup-composio.ts` | 改寫為可行的控制方式並標 🧪 |
| 5 | MAJOR | 規則 05／06 的網域與全書不一致，測試因此是「綠的但情境錯」 | 屬實 | 規則與 `cases.json` 統一為 `corp.example.com`，重跑 15 個案例通過 |
| 6 | MAJOR | `env.prod.example` 的政策註解與內容矛盾 | 屬實 | 改寫註解，標明為示意並說明正式內容來源 |
| 7 | MAJOR | K8s 上 computer 預設連不到內網 | 屬實：NetworkPolicy 永遠切掉私有網段、只開 80／443 | 第 10.8、13.3 節補說明；範本加 `computerExtraEgress` 範例 |
| 8 | MAJOR | 開啟 Only approved connectors 會自動核准既有 App | 屬實：`docs/plugins/mcp-by-url.md` | 第 6.9、9.3 節補說明 |
| 9 | MAJOR | 「7 天寬限」沒有出處 | 有出處：bundle 內 Intelligence chart `values.yaml:1523` | 補上出處 |
| 10 | MAJOR | NIST SI RMF 2.0 沒有出處 | 有出處：NIST 官方頁面（2026-12-10 查證） | 補上網址與原文 |
| 11 | MAJOR | 「沒有 New routine 按鈕」不精確 | 屬實：Bot 的 Routines 頁有 | 改寫 |
| 12 | MAJOR | 第 20.13 節指令的工作目錄錯 | 屬實 | 改為 `(cd cedar && npm run check)` |
| 13 | MINOR | 舊名 `INTELLIGENCE_API_KEY` 也有效 | 屬實 | 重要聲明與第 20.15 節補充 |
| 14 | MINOR | 「Admin → Computers → Network」可能不存在 | **不成立**：官方 `docs/configuration.md:1475` 原文即「Admin > Computers > Network」 | 保留，並在第 6.11 節加註出處 |
| 15 | MINOR | SSRF 提到 `refusePrivateAddresses` 但範本沒開 | 屬實 | 第 11.4 節說明不開的理由（會擋內網 MCP 與 LLM gateway）與替代控制 |

另外，作者在處理第 2 項時發現：chart 會替 AWS 負載平衡器加上 CopilotKit 的 AWS Partner 歸屬標籤，而且沒有關閉選項，已補充到第 11.3 節。

**這次審查的教訓**：`harden_check.py` 原本只檢查「key 是否存在」，沒有涵蓋 chart 自己的 `validation.yaml` 條件，所以範本雖然通過檢查，照寫仍會安裝失敗。檢查器只能證明它檢查到的東西；最終仍需要在目標叢集以 `helm template` 與 `helm install --dry-run=server` 驗證。

### 本章重點

- 附錄 A～D 可直接複製使用；B 只列變數名稱，不含任何真實值。
- 附錄 E 是專案導入時的總檢查表。
- 附錄 G 說明哪些內容已實測、哪些需要貴單位 PoC 驗證。

### 實務檢查清單

- [ ] 新進成員已讀附錄 F 的前 5 項文件。
- [ ] 附錄 E 已複製到專案管理工具逐項追蹤。
- [ ] 附錄 G 中 🧪 項目已排入 PoC 計畫。
