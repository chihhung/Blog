+++
date = '2026-11-30T20:00:16+08:00'
draft = false
title = 'GitDiagram 教學手冊'
tags = ['教學', 'AI開發']
categories = ['教學']
+++
# GitDiagram 企業級安裝、設定、操作與 AI Agent 整合教學手冊

> GitDiagram Enterprise Installation, Configuration, Operation and AI Agent Integration Handbook

## 文件資訊

| 項目 | 內容 |
|------|------|
| 文件名稱 | GitDiagram 企業級安裝、設定、操作與 AI Agent 整合教學手冊 |
| 文件版本 | v1.0.0 |
| 建立日期 | 2026-11-30 |
| 最後更新 | 2026-11-30 |
| 研究日期 | 2026-11-30 |
| 查證基準 | GitHub `ahmedkhaleel2004/gitdiagram`，`main` 分支，commit `66744ed`（查證日 2026-11-30） |
| 應用版本 | `package.json` 版本 `0.1.0`（`private: true`，官方未以 npm 套件發佈） |
| MCP Server 版本 | `server.json` 版本 `1.0.0`，名稱 `com.gitdiagram/gitdiagram` |
| 官方 Release | 查證日官方以 `main` 分支持續部署（push 到 `main` 即部署正式環境），未以 GitHub Release 作為主要版本機制 |
| 授權 | MIT License |
| 適用環境 | Windows 10 / 11（WSL2）、Linux（Ubuntu 22.04 / 24.04）、Docker |
| 文件分類 | 內部技術標準 / 教育訓練教材 |
| 機密等級 | 內部使用（Internal） |
| 撰寫單位 | AI 軟體工程顧問團隊（架構、前端、後端、AI、DevOps、資安、教育訓練） |

### 版本紀錄

| 版本 | 日期 | 修改內容 | 修改人 |
|------|------|----------|--------|
| v1.0.0 | 2026-11-30 | 初版：完成第 1 章至第 15 章與附錄 A 至 H | AI 軟體工程顧問團隊 |

### 適用對象

| 角色 | 建議閱讀章節 | 閱讀目的 |
|------|--------------|----------|
| PM / 專案經理 | 第 1、5、13 章 | 了解工具定位、使用規範與 KPI |
| SA / 系統分析師 | 第 1、5、7、8、9 章 | 使用架構圖理解既有系統並產出分析文件 |
| 系統架構師 | 第 2、6、7、8、12、15 章 | 架構分析、AI Agent 整合、技術選型與治理 |
| SD / PG | 第 5、6、7、8、9 章 | 操作 GitDiagram、搭配 AI Agent 開發 |
| QA | 第 7、8、13 章 | 理解架構分析結果的驗證方式 |
| DevOps / 維運 | 第 3、4、10、11、14 章 | 自建部署、監控、升級、故障排除 |
| 資安人員 | 第 6.10、12 章 | 資料外送風險、Token 管理、稽核 |

### 閱讀指南

1. **第一次接觸 GitDiagram**：依序閱讀第 1、2 章建立觀念，再到第 5 章實際操作公開 Repository。
2. **只想讓 AI Agent 使用 GitDiagram**：直接閱讀第 6 章，搭配第 9 章 Prompt 範本。
3. **要做逆向工程或 Framework 升級**：閱讀第 7、8 章。
4. **要在公司內自行部署**：必讀第 3.2、4、10、11、12 章。
5. **資安審查**：閱讀第 12 章，並使用 12.18 審查清單。
6. **新進成員**：完成附錄 F 實作 Lab 與附錄 H 檢查清單。

本手冊使用下列標記，區分資訊可信度：

> **[官方]**：已於官方 Repository 原始碼、官方文件或官方網站查證的事實。
>
> **[企業建議]**：本手冊依企業實務提出的做法，非 GitDiagram 官方功能。
>
> **[企業自建]**：需由公司自行開發或改造的方案，官方未提供、也不提供支援。
>
> **[待確認]**：查證日無法從官方來源確認，使用前必須再次驗證。
>
> **[操作示範]**：示範指令與預期結果，撰寫時未在公司環境實際執行，請依實際輸出判讀。

---

## 目錄

- [文件資訊](#文件資訊)
  - [版本紀錄](#版本紀錄)
  - [適用對象](#適用對象)
  - [閱讀指南](#閱讀指南)
- [第 1 章：GitDiagram 簡介與核心概念](#第-1-章gitdiagram-簡介與核心概念)
  - [1.1 GitDiagram 是什麼](#11-gitdiagram-是什麼)
  - [1.2 GitDiagram 解決什麼問題](#12-gitdiagram-解決什麼問題)
  - [1.3 傳統閱讀程式碼的困難](#13-傳統閱讀程式碼的困難)
  - [1.4 AI 程式碼庫理解的重要性](#14-ai-程式碼庫理解的重要性)
  - [1.5 GitDiagram 核心功能](#15-gitdiagram-核心功能)
  - [1.6 GitDiagram 的使用情境](#16-gitdiagram-的使用情境)
  - [1.7 GitDiagram 與 Mermaid.js 的關係](#17-gitdiagram-與-mermaidjs-的關係)
  - [1.8 GitDiagram 與一般程式碼分析工具的差異](#18-gitdiagram-與一般程式碼分析工具的差異)
  - [1.9 GitDiagram 與 Gitingest、DeepWiki 的差異](#19-gitdiagram-與-gitingestdeepwiki-的差異)
  - [1.10 優點、限制及適用範圍](#110-優點限制及適用範圍)
- [第 2 章：GitDiagram 系統架構](#第-2-章gitdiagram-系統架構)
  - [2.1 前端架構（Frontend Architecture）](#21-前端架構frontend-architecture)
  - [2.2 後端架構（Backend Architecture）](#22-後端架構backend-architecture)
  - [2.3 AI 處理架構（AI Processing Architecture）](#23-ai-處理架構ai-processing-architecture)
  - [2.4 Repository 分析管線（Repository Analysis Pipeline）](#24-repository-分析管線repository-analysis-pipeline)
  - [2.5 Mermaid 圖表產生（Mermaid Diagram Generation）](#25-mermaid-圖表產生mermaid-diagram-generation)
  - [2.6 GitHub API 整合（GitHub API Integration）](#26-github-api-整合github-api-integration)
  - [2.7 MCP Server 架構（MCP Server Architecture）](#27-mcp-server-架構mcp-server-architecture)
  - [2.8 解說影片架構（Video Explainer Architecture）](#28-解說影片架構video-explainer-architecture)
  - [2.9 快取架構（Cache Architecture）](#29-快取架構cache-architecture)
  - [2.10 儲存架構（Storage Architecture）](#210-儲存架構storage-architecture)
  - [2.11 部署架構（Deployment Architecture）](#211-部署架構deployment-architecture)
  - [2.12 安全架構（Security Architecture）](#212-安全架構security-architecture)
- [第 3 章：GitDiagram 環境需求與安裝](#第-3-章gitdiagram-環境需求與安裝)
  - [3.1 雲端服務使用模式](#31-雲端服務使用模式)
  - [3.2 自行部署模式（Self-hosted）](#32-自行部署模式self-hosted)
- [第 4 章：GitDiagram 環境設定](#第-4-章gitdiagram-環境設定)
  - [4.1 GitHub Repository 設定](#41-github-repository-設定)
  - [4.2 GitHub Token 設定](#42-github-token-設定)
  - [4.3 AI Provider 設定](#43-ai-provider-設定)
  - [4.4 OpenAI API Key](#44-openai-api-key)
  - [4.5 Anthropic API Key](#45-anthropic-api-key)
  - [4.6 OpenRouter API Key](#46-openrouter-api-key)
  - [4.7 Redis 設定](#47-redis-設定)
  - [4.8 Cloudflare R2 設定](#48-cloudflare-r2-設定)
  - [4.9 Video Explainer 設定](#49-video-explainer-設定)
  - [4.10 MCP Server 設定](#410-mcp-server-設定)
  - [4.11 Cache 設定](#411-cache-設定)
  - [4.12 API Rate Limit 設定](#412-api-rate-limit-設定)
  - [4.13 Local Development 設定](#413-local-development-設定)
  - [4.14 Production 設定](#414-production-設定)
  - [4.15 環境變數總表](#415-環境變數總表)
- [第 5 章：GitDiagram 基本操作教學](#第-5-章gitdiagram-基本操作教學)
  - [5.1 開啟 GitDiagram](#51-開啟-gitdiagram)
  - [5.2 輸入 GitHub Repository](#52-輸入-github-repository)
  - [5.3 使用 URL 快速轉換](#53-使用-url-快速轉換)
  - [5.4 產生系統架構圖](#54-產生系統架構圖)
  - [5.5 閱讀 AI 架構說明](#55-閱讀-ai-架構說明)
  - [5.6 點擊模組查看原始碼](#56-點擊模組查看原始碼)
  - [5.7 展開架構圖](#57-展開架構圖)
  - [5.8 取得 Mermaid Source](#58-取得-mermaid-source)
  - [5.9 匯出 PNG](#59-匯出-png)
  - [5.10 產生一分鐘語音影片](#510-產生一分鐘語音影片)
  - [5.11 下載 MP4](#511-下載-mp4)
  - [5.12 橫向與直向影片使用方式](#512-橫向與直向影片使用方式)
  - [5.13 Markdown 格式輸出](#513-markdown-格式輸出)
  - [5.14 與其他開發工具整合](#514-與其他開發工具整合)
- [第 6 章：GitDiagram 與 MCP 整合](#第-6-章gitdiagram-與-mcp-整合)
  - [6.1 MCP 是什麼](#61-mcp-是什麼)
  - [6.2 MCP Client 與 MCP Server](#62-mcp-client-與-mcp-server)
  - [6.3 GitDiagram MCP 架構](#63-gitdiagram-mcp-架構)
  - [6.4 Remote MCP Server 的能力邊界](#64-remote-mcp-server-的能力邊界)
  - [6.5 MCP Tool Discovery](#65-mcp-tool-discovery)
  - [6.6 MCP Tool Invocation](#66-mcp-tool-invocation)
  - [6.7 AI Agent 如何取得架構資料](#67-ai-agent-如何取得架構資料)
  - [6.8 Mermaid Source 如何交給 AI Agent](#68-mermaid-source-如何交給-ai-agent)
  - [6.9 AI Agent 如何使用架構資訊](#69-ai-agent-如何使用架構資訊)
  - [6.10 MCP 權限與安全性](#610-mcp-權限與安全性)
  - [6.11 Claude Code 整合](#611-claude-code-整合)
  - [6.12 OpenAI Codex CLI 整合](#612-openai-codex-cli-整合)
  - [6.13 Gemini CLI 整合](#613-gemini-cli-整合)
  - [6.14 GitHub Copilot CLI 與 VS Code Copilot 整合](#614-github-copilot-cli-與-vs-code-copilot-整合)
  - [6.15 Cursor / Windsurf 整合](#615-cursor--windsurf-整合)
  - [6.16 ChatGPT 整合](#616-chatgpt-整合)
  - [6.17 各工具設定格式比較](#617-各工具設定格式比較)
- [第 7 章：GitDiagram 協助 AI Agent 開發 Web Application](#第-7-章gitdiagram-協助-ai-agent-開發-web-application)
  - [7.1 新系統開發](#71-新系統開發)
  - [7.2 既有系統逆向工程](#72-既有系統逆向工程)
  - [7.3 Framework 升級](#73-framework-升級)
  - [7.4 系統重構](#74-系統重構)
  - [7.5 多 Repository 系統分析](#75-多-repository-系統分析)
  - [7.6 GitDiagram + AI Agent 標準流程](#76-gitdiagram--ai-agent-標準流程)
- [第 8 章：企業級 AI Agent 實戰案例](#第-8-章企業級-ai-agent-實戰案例)
  - [8.1 案例一：分析陌生 Vue 3 專案](#81-案例一分析陌生-vue-3-專案)
  - [8.2 案例二：分析 Spring Boot 專案](#82-案例二分析-spring-boot-專案)
  - [8.3 案例三：分析 Vue + Spring Boot Web Application](#83-案例三分析-vue--spring-boot-web-application)
  - [8.4 案例四：舊系統逆向工程](#84-案例四舊系統逆向工程)
  - [8.5 案例五：Spring Boot Framework 升級](#85-案例五spring-boot-framework-升級)
  - [8.6 案例六：Vue 2 升級 Vue 3](#86-案例六vue-2-升級-vue-3)
  - [8.7 案例七：開源 Framework 技術評估](#87-案例七開源-framework-技術評估)
- [第 9 章：企業 AI Agent Prompt 範本](#第-9-章企業-ai-agent-prompt-範本)
  - [9.1 共同規則區塊](#91-共同規則區塊)
  - [9.2 Repository 架構分析 Prompt](#92-repository-架構分析-prompt)
  - [9.3 前端架構分析 Prompt](#93-前端架構分析-prompt)
  - [9.4 後端架構分析 Prompt](#94-後端架構分析-prompt)
  - [9.5 API 架構分析 Prompt](#95-api-架構分析-prompt)
  - [9.6 Database 架構分析 Prompt](#96-database-架構分析-prompt)
  - [9.7 系統逆向工程 Prompt](#97-系統逆向工程-prompt)
  - [9.8 Framework 升級分析 Prompt](#98-framework-升級分析-prompt)
  - [9.9 系統重構分析 Prompt](#99-系統重構分析-prompt)
  - [9.10 技術債分析 Prompt](#910-技術債分析-prompt)
  - [9.11 多 Repository 整合分析 Prompt](#911-多-repository-整合分析-prompt)
  - [9.12 系統架構文件產生 Prompt](#912-系統架構文件產生-prompt)
  - [9.13 新系統設計 Prompt](#913-新系統設計-prompt)
  - [9.14 SA 系統分析 Prompt](#914-sa-系統分析-prompt)
  - [9.15 SD 程式開發 Prompt](#915-sd-程式開發-prompt)
  - [9.16 PG 程式碼理解 Prompt](#916-pg-程式碼理解-prompt)
  - [9.17 Code Review Prompt](#917-code-review-prompt)
  - [9.18 AI Agent 自動化分析 Prompt](#918-ai-agent-自動化分析-prompt)
- [第 10 章：GitDiagram 系統維護](#第-10-章gitdiagram-系統維護)
  - [10.1 服務監控](#101-服務監控)
  - [10.2 Application Log](#102-application-log)
  - [10.3 Error Log](#103-error-log)
  - [10.4 AI API 使用量](#104-ai-api-使用量)
  - [10.5 AI API 成本](#105-ai-api-成本)
  - [10.6 Redis Cache](#106-redis-cache)
  - [10.7 Cloudflare R2 Storage](#107-cloudflare-r2-storage)
  - [10.8 GitHub API Rate Limit](#108-github-api-rate-limit)
  - [10.9 MCP Server 連線](#109-mcp-server-連線)
  - [10.10 Repository 分析失敗](#1010-repository-分析失敗)
  - [10.11 Diagram Generation 失敗](#1011-diagram-generation-失敗)
  - [10.12 Video Generation 失敗](#1012-video-generation-失敗)
  - [10.13 API Timeout](#1013-api-timeout)
  - [10.14 系統效能監控](#1014-系統效能監控)
  - [10.15 資料備份與還原](#1015-資料備份與還原)
  - [10.16 Secret Rotation](#1016-secret-rotation)
  - [10.17 Dependency Vulnerability Scan](#1017-dependency-vulnerability-scan)
  - [10.18 維運檢查清單與故障排除程序](#1018-維運檢查清單與故障排除程序)
- [第 11 章：GitDiagram 系統升級](#第-11-章gitdiagram-系統升級)
  - [11.1 GitDiagram 版本追蹤](#111-gitdiagram-版本追蹤)
  - [11.2 GitHub Release](#112-github-release)
  - [11.3 Git Commit 變更分析](#113-git-commit-變更分析)
  - [11.4 Dependency Upgrade](#114-dependency-upgrade)
  - [11.5 Bun Upgrade](#115-bun-upgrade)
  - [11.6 Node.js Upgrade](#116-nodejs-upgrade)
  - [11.7 Next.js Upgrade](#117-nextjs-upgrade)
  - [11.8 Mermaid Upgrade](#118-mermaid-upgrade)
  - [11.9 AI SDK Upgrade](#119-ai-sdk-upgrade)
  - [11.10 MCP Protocol Upgrade](#1110-mcp-protocol-upgrade)
  - [11.11 Redis Upgrade](#1111-redis-upgrade)
  - [11.12 Cloudflare API Upgrade](#1112-cloudflare-api-upgrade)
  - [11.13 Database / Storage 相容性](#1113-database--storage-相容性)
  - [11.14 Breaking Changes](#1114-breaking-changes)
  - [11.15 Migration Plan](#1115-migration-plan)
  - [11.16 Rollback Plan](#1116-rollback-plan)
  - [11.17 標準升級程序](#1117-標準升級程序)
- [第 12 章：資訊安全與企業治理](#第-12-章資訊安全與企業治理)
  - [12.1 GitHub Token 管理](#121-github-token-管理)
  - [12.2 API Key 管理](#122-api-key-管理)
  - [12.3 Private Repository 保護](#123-private-repository-保護)
  - [12.4 Source Code Privacy](#124-source-code-privacy)
  - [12.5 AI API 資料傳輸](#125-ai-api-資料傳輸)
  - [12.6 MCP 權限管理](#126-mcp-權限管理)
  - [12.7 Repository 存取權限](#127-repository-存取權限)
  - [12.8 Secret 不可寫入 Prompt](#128-secret-不可寫入-prompt)
  - [12.9 敏感資料遮罩](#129-敏感資料遮罩)
  - [12.10 程式碼外洩風險](#1210-程式碼外洩風險)
  - [12.11 第三方服務風險](#1211-第三方服務風險)
  - [12.12 Open Source License](#1212-open-source-license)
  - [12.13 Audit Log](#1213-audit-log)
  - [12.14 AI 產生內容驗證](#1214-ai-產生內容驗證)
  - [12.15 AI Agent 最小權限原則](#1215-ai-agent-最小權限原則)
  - [12.16 Production 環境使用限制](#1216-production-環境使用限制)
  - [12.17 公開與私有的關鍵差異總整理](#1217-公開與私有的關鍵差異總整理)
  - [12.18 金融業內部導入資安審查清單](#1218-金融業內部導入資安審查清單)
- [第 13 章：公司內部導入標準與使用規範](#第-13-章公司內部導入標準與使用規範)
  - [13.1 適用人員](#131-適用人員)
  - [13.2 各角色使用方式](#132-各角色使用方式)
  - [13.3 標準作業程序](#133-標準作業程序)
  - [13.4 開發團隊導入規範](#134-開發團隊導入規範)
  - [13.5 導入效益及 KPI](#135-導入效益及-kpi)
- [第 14 章：常見問題與故障排除](#第-14-章常見問題與故障排除)
  - [14.1 故障排除總表](#141-故障排除總表)
  - [14.2 自建環境特有問題](#142-自建環境特有問題)
  - [14.3 MCP 診斷流程](#143-mcp-診斷流程)
- [第 15 章：最佳實務與未來發展建議](#第-15-章最佳實務與未來發展建議)
  - [15.1 GitDiagram 最佳使用方式](#151-gitdiagram-最佳使用方式)
  - [15.2 GitDiagram 與 DeepWiki 整合](#152-gitdiagram-與-deepwiki-整合)
  - [15.3 GitDiagram 與 Gitingest 整合](#153-gitdiagram-與-gitingest-整合)
  - [15.4 GitDiagram 與 Spec-Kit 整合](#154-gitdiagram-與-spec-kit-整合)
  - [15.5 GitDiagram 與 OpenSpec 整合](#155-gitdiagram-與-openspec-整合)
  - [15.6 GitDiagram 與 Claude Code 整合](#156-gitdiagram-與-claude-code-整合)
  - [15.7 GitDiagram 與 Codex 整合](#157-gitdiagram-與-codex-整合)
  - [15.8 GitDiagram 與 GitHub Copilot 整合](#158-gitdiagram-與-github-copilot-整合)
  - [15.9 GitDiagram 與 Multi-Agent 整合](#159-gitdiagram-與-multi-agent-整合)
  - [15.10 GitDiagram 與企業知識庫整合](#1510-gitdiagram-與企業知識庫整合)
  - [15.11 GitDiagram 與 RAG 整合](#1511-gitdiagram-與-rag-整合)
  - [15.12 GitDiagram 與 Software Modernization 整合](#1512-gitdiagram-與-software-modernization-整合)
  - [15.13 企業未來 AI Software Engineering 工作模式](#1513-企業未來-ai-software-engineering-工作模式)
- [附錄 A：指令速查表](#附錄-a指令速查表)
- [附錄 B：MCP 設定範本彙整](#附錄-bmcp-設定範本彙整)
- [附錄 C：參考資料](#附錄-c參考資料)
  - [C.1 GitDiagram 官方](#c1-gitdiagram-官方)
  - [C.2 MCP](#c2-mcp)
  - [C.3 AI 工具](#c3-ai-工具)
  - [C.4 技術文件](#c4-技術文件)
- [附錄 D：驗收對照表](#附錄-d驗收對照表)
- [附錄 E：名詞對照表](#附錄-e名詞對照表)
- [附錄 F：教育訓練課程規劃與實作 Lab](#附錄-f教育訓練課程規劃與實作-lab)
  - [F.1 課程規劃](#f1-課程規劃)
  - [F.2 Lab 1：網站操作](#f2-lab-1網站操作)
  - [F.3 Lab 2：MCP 設定](#f3-lab-2mcp-設定)
  - [F.4 Lab 3：架構驗證](#f4-lab-3架構驗證)
  - [F.5 Lab 4：自建環境（DevOps）](#f5-lab-4自建環境devops)
- [附錄 G：常見問答（FAQ）](#附錄-g常見問答faq)
- [附錄 H：新進成員檢查清單（Checklist）](#附錄-h新進成員檢查清單checklist)
  - [H.1 第一天：認識工具](#h1-第一天認識工具)
  - [H.2 第一週：AI Agent 整合](#h2-第一週ai-agent-整合)
  - [H.3 資安必知](#h3-資安必知)
  - [H.4 文件產出](#h4-文件產出)
  - [H.5 自建環境（DevOps）](#h5-自建環境devops)

---

## 第 1 章：GitDiagram 簡介與核心概念

### 1.1 GitDiagram 是什麼

GitDiagram 是由 Ahmed Khaleel 開發、以 MIT License 開源的 AI 程式碼庫視覺化工具（AI Codebase Visualization Tool）。它讀取 GitHub Repository 的檔案樹（File Tree）、README 與部分原始碼摘錄，交給大型語言模型（Large Language Model, LLM）產生一份「架構圖結構」，再由伺服器端以確定性編譯器（Deterministic Compiler）轉換為 Mermaid 圖表，在瀏覽器中呈現為可點擊的互動式架構圖。

| 項目 | 內容 | 標記 |
|------|------|------|
| 官方網站 | <https://gitdiagram.com/> | [官方] |
| 原始碼 | <https://github.com/ahmedkhaleel2004/gitdiagram> | [官方] |
| Remote MCP Server | `https://gitdiagram.com/mcp`（Streamable HTTP，免金鑰、免登入） | [官方] |
| 授權 | MIT License | [官方] |
| 核心技術 | Next.js 16 App Router、React 19、TypeScript、Tailwind CSS 4、Mermaid 12 | [官方] |
| 正式環境 | Cloudflare Workers（以 OpenNext 建置） | [官方] |

最直覺的使用方式是把 GitHub 網址中的 `hub` 換成 `diagram`：

```text
https://github.com/fastapi/fastapi
        ↓ 把 hub 換成 diagram
https://gitdiagram.com/fastapi/fastapi
```

### 1.2 GitDiagram 解決什麼問題

接手陌生 Repository 時，工程師常見的第一個問題是「這個專案的主要元件在哪裡、彼此怎麼連接」。GitDiagram 把這個問題轉成一張圖：

1. **縮短第一次理解的時間**：不用從數百個目錄逐一開啟，先看高層架構。
2. **提供可點擊的導覽**：圖中元件連結到 GitHub 上實際存在的檔案或目錄（伺服器會驗證每一個路徑）。
3. **提供 AI Agent 可讀的結構化資料**：透過 MCP 或 `.md` 網址，AI Agent 可直接取得架構說明、元件、連線與 Mermaid 原始碼。
4. **形成溝通共同語言**：PM、SA、SD、PG 對著同一張圖討論，降低溝通落差。

### 1.3 傳統閱讀程式碼的困難

| 困難 | 說明 | 對專案的影響 |
|------|------|--------------|
| 目錄結構不等於架構 | 目錄依技術分層或歷史因素命名，無法直接看出責任邊界 | 新人花大量時間找進入點 |
| 文件過時 | README 或設計文件未隨程式更新 | 依文件理解反而產生誤解 |
| 隱性依賴 | 設定檔、反射、事件、訊息佇列造成的連結不易察覺 | 修改後出現非預期影響 |
| 規模過大 | 大型 Monorepo 有數萬個檔案 | 人工閱讀無法完整覆蓋 |
| 知識集中 | 架構知識只存在少數資深人員腦中 | 人員異動造成知識斷層 |

### 1.4 AI 程式碼庫理解的重要性

AI Agent（例如 Claude Code、GitHub Copilot、Codex CLI）寫程式時，最大限制是上下文視窗（Context Window）。若一開始就把整個 Repository 塞給模型，不只成本高，也容易讓模型迷失在細節中。

建議採取「由粗到細」的理解策略：

```mermaid
flowchart LR
    A["高層架構<br/>GitDiagram"] --> B["模組與介面<br/>目錄、API 定義"]
    B --> C["關鍵原始碼<br/>進入點、核心類別"]
    C --> D["執行驗證<br/>測試、Log、追蹤"]
```

GitDiagram 負責第一層「高層架構」，讓 AI Agent 先知道「要去哪裡讀」，再用 IDE、搜尋與測試做精準驗證。

### 1.5 GitDiagram 核心功能

| 編號 | 功能 | 說明 | 狀態 |
|------|------|------|------|
| 1 | 架構視覺化 | 產生互動式 Mermaid 架構圖 | [官方] 正式功能 |
| 2 | AI 架構說明 | 以串流（Streaming）方式顯示簡短架構概述 | [官方] 正式功能 |
| 3 | 原始碼導覽 | 點擊元件開啟 GitHub 上對應的檔案或目錄 | [官方] 正式功能 |
| 4 | PNG 匯出 | 將架構圖匯出為 PNG | [官方] 正式功能 |
| 5 | Mermaid 原始碼 | 複製 Mermaid 原始碼 | [官方] 正式功能 |
| 6 | Markdown 版本 | `gitdiagram.com/owner/repo.md` 取得 Markdown 格式內容 | [官方] 正式功能 |
| 7 | 私有 Repository | 透過 GitHub Token 或「Continue with GitHub」存取 | [官方] 正式功能 |
| 8 | 一分鐘解說影片 | 約一分鐘的旁白影片，可下載橫向或直向（9:16）MP4 | [官方] 觀看為正式功能；**產生新影片為 Early Access** |
| 9 | Remote MCP Server | `https://gitdiagram.com/mcp`，提供 3 個唯讀 Tools | [官方] 正式功能 |
| 10 | Agent Plugin | Claude Code、Cursor、Gemini CLI、ChatGPT / Codex 外掛 | [官方] 正式功能 |
| 11 | 瀏覽與影片牆 | `/browse` 瀏覽已產生的架構圖、`/videos` 影片牆 | [官方] 正式功能 |

### 1.6 GitDiagram 的使用情境

| 情境 | 說明 | 主要角色 | 對應章節 |
|------|------|----------|----------|
| 新系統開發 | 分析參考 Framework 或開源專案架構，作為設計依據 | 架構師、SA | 7.1、8.7 |
| 既有系統逆向工程 | 理解舊系統模組、依賴與進入點 | SA、SD | 7.2、8.4 |
| Framework 升級 | 比較新舊版本 Framework 架構差異 | 架構師、SD | 7.3、8.5、8.6 |
| 系統重構 | 找出模組耦合、責任不清 | 架構師、SD | 7.4 |
| 技術交接與教育訓練 | 新人以架構圖與影片快速入門 | PM、全體 | 13.3 |

### 1.7 GitDiagram 與 Mermaid.js 的關係

Mermaid 是以文字描述圖表的開源 JavaScript 函式庫。GitDiagram 與 Mermaid 的關係如下：

| 面向 | Mermaid | GitDiagram |
|------|---------|------------|
| 角色 | 圖表描述語言與渲染引擎 | 架構分析與圖表產生服務 |
| 輸入 | 人工撰寫的 Mermaid 文字 | GitHub Repository |
| 輸出 | SVG 圖表 | Mermaid 原始碼 + 互動式 SVG + 架構說明 |
| AI | 無 | 由 LLM 產生圖表結構 |

重點：GitDiagram 的 LLM **並不直接輸出 Mermaid 文字**。[官方] 模型輸出的是嚴格的圖形結構（群組、節點、連線、形狀、標籤、Repository 路徑），伺服器驗證後，再由確定性編譯器 `compileDiagramGraph` 轉成 Mermaid。這種設計讓輸出的 Mermaid 語法穩定、可被解析，也降低 XSS 風險。

### 1.8 GitDiagram 與一般程式碼分析工具的差異

| 面向 | 靜態分析工具（例如 SonarQube、jdeps） | GitDiagram |
|------|------------------------------------|------------|
| 分析方法 | 解析語法樹、位元組碼，規則式 | 抽樣讀取檔案樹與原始碼，由 LLM 推論 |
| 精確度 | 高，可追到每個呼叫 | 中，屬於高層概念性架構 |
| 覆蓋範圍 | 完整掃描 | 有界摘錄（Bounded Excerpts） |
| 輸出 | 依賴矩陣、品質指標 | 人類可讀的架構圖與說明 |
| 適合用途 | 品質管控、精確依賴分析 | 快速理解、溝通、AI Agent 導航 |

> **注意**：GitDiagram 不能取代靜態分析。精確的套件依賴、呼叫鏈與安全漏洞，仍應使用專門工具（例如 `jdeps`、`mvn dependency:tree`、ArchUnit、SonarQube、Trivy）。

### 1.9 GitDiagram 與 Gitingest、DeepWiki 的差異

| 工具 | 定位 | 輸入 | 輸出 | AI 整合 | 適用場景 |
|------|------|------|------|---------|----------|
| GitDiagram | 架構圖視覺化 | GitHub Repository URL | 互動式 Mermaid 架構圖、簡短說明、影片 | Remote MCP（3 個唯讀 Tools）、`.md` 網址、Plugin | 快速掌握高層架構、AI Agent 導航 |
| Gitingest | 程式碼轉文字摘要 | Repository URL 或本機目錄 | 適合貼給 LLM 的純文字（目錄樹 + 檔案內容） | 輸出直接當 Prompt 上下文；可本機 CLI | 把程式碼餵給 LLM 做細部分析 |
| DeepWiki | 自動產生 Wiki 文件 | Repository URL | 多頁 Wiki、圖表、問答 | Devin 版 DeepWiki 提供 MCP；開源版可自建 | 深入理解、文件化、問答 |
| Mermaid | 圖表描述語言 | Mermaid 文字 | SVG / PNG | 無（但 LLM 很擅長產生） | 文件中維護架構圖 |
| Sourcegraph | 程式碼搜尋與導覽平台 | 已索引的 Repository | 搜尋結果、跨 Repo 參照、程式碼智慧 | Cody / Deep Search 等 AI 功能（依版本） | 大規模程式碼搜尋、跨 Repo 參照 |

> [官方] GitDiagram README 註明其靈感來自 Romain Courtois 的 Gitingest。實務上兩者互補：GitDiagram 給「地圖」，Gitingest 給「內容」。

### 1.10 優點、限制及適用範圍

#### 優點

1. 使用門檻極低：換掉網址即可。
2. 輸出穩定：確定性編譯器保證 Mermaid 可解析。
3. 路徑可信度高：連結路徑經伺服器驗證必須存在於 Repository。
4. AI Agent 友善：MCP、`.md` 網址、Plugin 都已提供。
5. 開源可自建：MIT License，可在公司內部部署。

#### 限制

| 限制 | 說明 | 因應方式 |
|------|------|----------|
| 只支援 GitHub | 讀取來源為 GitHub API | GitLab / Azure DevOps 需鏡像或自行改造（[企業自建]） |
| 有界摘錄 | 大型 Repository 只看到部分檔案樹與摘錄 | 對子模組分別分析，或搭配 Gitingest |
| AI 推論可能錯誤 | 官方 Terms 明確說明可能不完整或錯誤 | 必須以原始碼驗證 |
| 公開 MCP 只讀公開且已存在的圖 | 不會觸發新產生、不讀私有 Repo | 先在網站產生，或自建 |
| 私有程式碼會送往 AI 供應商 | 私有 Repo 內容會送 OpenAI / OpenRouter 等 | 依公司資安規範審核（第 12 章） |

#### 適用範圍建議

- 適用：公開開源專案分析、技術選型、新人導覽、經核准的內部 Repository（自建環境）。
- 不適用：未經核准的機密程式碼上傳雲端服務、作為唯一架構文件依據、精確依賴或安全分析。

> **本節注意事項**：GitDiagram 是「理解工具」，不是「設計文件」。任何進入正式文件的架構圖，都要經過人工審查並標示資訊來源。

---

## 第 2 章：GitDiagram 系統架構

本章依據官方 `docs/architecture.md`、`docs/dev-setup.md`、`CLAUDE.md`、`package.json` 與 `.env.example`（commit `66744ed`）整理。

### 2.1 前端架構（Frontend Architecture）

[官方] 技術組成：

| 元件 | 版本（package.json） | 用途 |
|------|----------------------|------|
| Next.js | `~16.4.6`（App Router） | 頁面與 Route Handlers |
| React / React DOM | `^19.3.1` | UI |
| TypeScript | `^6.0.3`（另以 `typescript@7.0.2` 做型別檢查） | 語言 |
| Tailwind CSS | `^4.3.5` | 樣式 |
| Radix UI | Dialog、Switch、Tooltip | 無障礙元件 |
| Mermaid | `^12.3.0` | 瀏覽器端渲染架構圖 |
| DOMPurify | `^3.5.0` | SVG 消毒（Sanitize） |
| next-themes、lucide-react、sonner | — | 主題、圖示、通知 |
| PostHog | `posthog-js` | 使用分析 |

主要頁面路由：

| 路由 | 用途 |
|------|------|
| `/` | 首頁，輸入 Repository |
| `/[username]/[repo]` | 架構圖頁 |
| `/[username]/[repo].md` 或 `Accept: text/markdown` | Markdown 版本（[官方] 不依 User-Agent 判斷） |
| `/[username]/[repo]/video` | 解說影片觀看頁 |
| `/videos` | 影片牆 |
| `/browse` | 已產生架構圖瀏覽 |
| `/admin` | 營運者儀表板（以 `VIDEO_ADMIN_TOKEN` 登入） |
| `/privacy`、`/terms`、`/support` | 政策頁 |

### 2.2 後端架構（Backend Architecture）

[官方] GitDiagram 是**單一 Next.js 應用程式**，UI 與 API 在同一個程序，沒有獨立的 FastAPI、Postgres 或 Neon（舊版曾有 Python 後端，目前已移除）。API 位於 `src/app/api/`，伺服器端程式位於 `src/server/`，並以 `server-only` 保護。

| API 路由 | 用途 |
|----------|------|
| `/api/generate/cost` | 有界讀取 GitHub 後估算本次產生成本（同源、限流） |
| `/api/generate/stream` | 以 Server-Sent Events（SSE）串流說明與圖形進度 |
| `/api/generate/cancel` | 記錄已驗證、同源的取消訊號 |
| `/api/diagram-state` | 讀寫已保存的結果 |
| `/api/healthz` | 健康檢查（回應中 `redis: false` 代表免費產生會全部失敗） |
| `/api/github/callback` | 「Continue with GitHub」OAuth 回呼 |
| `/api/video/*` | 解說影片產生與渲染 |
| `/api/internal/*` | 排程（Cron）呼叫的內部路由，需 `CRON_SECRET` |
| `/mcp` | Remote MCP Server |

長時間產生使用 300 秒路由預算，並保留較短的應用程式截止時間，以確保額度結算與保存能完成。

### 2.3 AI 處理架構（AI Processing Architecture）

[官方] 以環境變數 `AI_PROVIDER` 選擇供應商：

| `AI_PROVIDER` | 必要金鑰 | 預設模型 | 說明 |
|---------------|----------|----------|------|
| `openai`（預設） | `OPENAI_API_KEY` | `OPENAI_MODEL=gpt-6-luna` | 預設使用單次請求產生「概述 + 圖形」 |
| `openrouter` | `OPENROUTER_API_KEY` | `OPENROUTER_MODEL=openai/gpt-5.6-terra` | 保留兩階段流程 |
| `meta` | `META_API_KEY` | `META_MODEL`（預設 `muse-ember-1.0`） | 官方標示「已建置但關閉」 |

重要澄清：

1. **Anthropic API 不用於架構圖產生**，只用於解說影片的腳本與場景設計。
2. 使用者若在網站輸入自己的 OpenAI Key，該請求仍送往 OpenAI，並採用標準服務層級與其設定的模型。
3. 模型輸出的是圖形結構，由伺服器驗證後再編譯為 Mermaid。

### 2.4 Repository 分析管線（Repository Analysis Pipeline）

[官方] 產生流程 7 步驟：

1. 透過 GitHub API 取得預設分支、遞迴檔案樹與 README。超大型 Repository 若檔案樹被截斷，會額外讀取被遺漏的頂層資料夾（一層深度）；模型只會看到有界的檔案樹摘錄。過大的 README 會在模型工作前被拒絕。
2. 取得有界、經完整性檢查的原始碼摘錄，優先選擇實質的執行期模組，並保留 import 綁定。
3. 單次模型請求串流輸出簡短架構概述與嚴格圖形。
4. 伺服器驗證識別碼、圖形連通性、限制，以及**每一個連結路徑是否真的存在於 Repository**；不合格時以聚焦回饋重試。
5. 確定性編譯器將驗證後的抽象語法樹（Abstract Syntax Tree, AST）轉為 Mermaid，並完整跳脫文字、只允許 GitHub 連結。
6. 瀏覽器消毒原始碼，以 `securityLevel: "antiscript"`、`htmlLabels: false` 渲染，再以 DOMPurify 消毒 SVG，並再次執行 GitHub-only 連結白名單。
7. 成功結果與最終稽核狀態保存，之後造訪不需再呼叫模型。

```mermaid
flowchart TD
    U["使用者輸入 owner/repo"] --> C1["/api/generate/cost<br/>估算成本"]
    C1 --> G1["GitHub API<br/>預設分支、檔案樹、README"]
    G1 --> G2["有界原始碼摘錄<br/>完整性檢查"]
    G2 --> M["LLM 單次請求<br/>概述 + 嚴格圖形"]
    M --> V{"伺服器驗證<br/>路徑存在、連通性、限制"}
    V -- 不合格 --> R["聚焦回饋重試"]
    R --> M
    V -- 合格 --> K["確定性編譯器<br/>compileDiagramGraph"]
    K --> S["保存至 R2"]
    S --> B["瀏覽器渲染<br/>antiscript + DOMPurify"]
```

### 2.5 Mermaid 圖表產生（Mermaid Diagram Generation）

```mermaid
sequenceDiagram
    participant Browser as 瀏覽器
    participant API as Route Handler
    participant LLM as AI 供應商
    participant Compiler as 確定性編譯器
    participant R2 as Cloudflare R2
    Browser->>API: POST stream 請求
    API->>LLM: 檔案樹與原始碼摘錄
    LLM-->>API: 串流 概述文字
    LLM-->>API: 圖形結構 群組 節點 連線
    API->>API: 驗證路徑與連通性
    API->>Compiler: 已驗證 AST
    Compiler-->>API: Mermaid 原始碼
    API->>R2: 保存成果
    API-->>Browser: SSE 進度與結果
    Browser->>Browser: 消毒與渲染 SVG
```

[官方] 設計重點：

- `mermaid-validator.ts` 與完整 Mermaid 解析器只存在測試中，作為編譯器契約測試（Contract Test），不載入正式環境函式。
- 不使用 Mermaid `strict` 模式，因為它會停用讓節點連到 GitHub 的 `click` 指令，所以由連結白名單承擔安全責任。
- 圖表安全分三層：伺服器驗證、確定性編譯器、用戶端消毒；修改任一層都不應削弱其他層。

### 2.6 GitHub API 整合（GitHub API Integration）

[官方] GitHub 認證方式（全部選用）：

| 方式 | 變數 | 用途 |
|------|------|------|
| 單一 PAT | `GITHUB_PAT` | 提高 GitHub API Rate Limit |
| PAT 池 | `GITHUB_PATS`（逗號或換行分隔） | 多 Token 輪替 |
| GitHub App | `GITHUB_APP_ID` 或 `GITHUB_CLIENT_ID`、`GITHUB_PRIVATE_KEY`、`GITHUB_INSTALLATION_ID` | 未提供 PAT 時使用 |
| Continue with GitHub | `GITHUB_CONNECT_CLIENT_ID`、`GITHUB_CONNECT_CLIENT_SECRET`、`GITHUB_CONNECT_APP_SLUG`、`NEXT_PUBLIC_GITHUB_CONNECT=1` | 讓訪客以自己的身分授權私有 Repo |

「Continue with GitHub」使用另一個獨立的公開 GitHub App，權限為 Contents: read、Metadata: read，使用到期型使用者 Token；伺服器只用 Client ID 與 Secret，**從不使用 Private Key**，因此只能以訪客自己的 Token 讀私有 Repo。登入狀態存在以 `CACHE_KEY_SECRET` 衍生金鑰加密的 HttpOnly Cookie 中。

### 2.7 MCP Server 架構（MCP Server Architecture）

[官方] 事實：

| 項目 | 內容 |
|------|------|
| 端點 | `https://gitdiagram.com/mcp` |
| 傳輸 | Streamable HTTP |
| 認證 | 無需金鑰、無需登入 |
| SDK | `@modelcontextprotocol/server ^2.4.0`、`@modelcontextprotocol/ext-apps 2.0.4` |
| Tools | `get_repository_diagram`、`find_repository_diagrams`、`get_explainer_video` |
| 行為 | 公開、唯讀、**永遠不會觸發新的產生** |
| 範圍 | 只回傳已保存的**公開** Repository 架構圖與影片 |
| 限流 | `MCP_RATE_LIMIT_MAX=120` / `MCP_RATE_LIMIT_WINDOW_SECONDS=3600`（每網路每小時 120 次）；ChatGPT 傳送匿名使用者 ID 時改為每人 120 次、網路 20 倍 |
| MCP App | ChatGPT 中以互動視圖顯示架構圖，只開啟 github.com 與 gitdiagram.com 連結 |

```mermaid
flowchart LR
    subgraph Client["MCP Client"]
        A1["Claude Code"]
        A2["Codex CLI"]
        A3["Gemini CLI"]
        A4["Copilot CLI / VS Code"]
        A5["Cursor / Windsurf"]
        A6["ChatGPT"]
    end
    subgraph GD["gitdiagram.com"]
        M["/mcp<br/>Streamable HTTP"]
        RL["Upstash Redis<br/>限流計數"]
        R2["Cloudflare R2<br/>公開架構圖與影片"]
    end
    A1 & A2 & A3 & A4 & A5 & A6 -->|"HTTPS tools/call"| M
    M --> RL
    M -->|"唯讀查詢"| R2
```

> **[待確認]**：三個 Tool 的完整輸入參數 Schema（例如參數名稱是 `repo` 或 `owner`/`repo`）。請以 MCP Client 的 Tool 清單（例如 Claude Code `/mcp`、MCP Inspector）實際查看為準，詳見 6.5 節。

### 2.8 解說影片架構（Video Explainer Architecture）

[官方] 影片功能預設關閉，需 `VIDEO_EXPLAINER_ENABLED=1` 且 `NEXT_PUBLIC_VIDEO_EXPLAINER=1`。

| 角色 | 預設模型 / 服務 | 金鑰 |
|------|----------------|------|
| 腳本撰寫（Director） | Claude Opus（`VIDEO_STANDARD_DIRECTOR_MODEL` 預設 `claude-opus-5-5`） | `ANTHROPIC_API_KEY` |
| 場景設計（Designer） | Claude Haiku（`VIDEO_STANDARD_MODEL`） | `ANTHROPIC_API_KEY` |
| 備援 | GPT-6.2 Sol（`VIDEO_FALLBACK_MODEL`） | `OPENAI_API_KEY` |
| 旁白語音 | OpenRouter TTS（Gemini 3.8 Flash TTS，voice Charon） | `OPENROUTER_API_KEY` |
| 字詞時間軸 | OpenAI `whisper-1` | `OPENAI_API_KEY` |
| MP4 渲染 | Headless Chromium（`puppeteer-core`）+ ffmpeg | Cloudflare Containers |
| 儲存 | 開發 `VIDEO_STORE=local`（`.video-cache/`）；正式 `r2`（`video/v1/`） | R2 |

```mermaid
flowchart TD
    D["已存在的架構圖"] --> P["Planner<br/>決定模型與等級"]
    P --> W["Director 撰寫腳本<br/>Claude Opus"]
    W --> S["Designer 設計場景<br/>Claude Haiku"]
    S --> V["TTS 旁白<br/>OpenRouter"]
    V --> T["whisper-1<br/>字詞時間軸"]
    T --> L["網頁即時播放"]
    L --> MP4["MP4 渲染<br/>Chromium + ffmpeg"]
    MP4 --> R2["R2 video/v1/"]
    W -. 失敗 .-> FB["備援 GPT-6.2 Sol"]
    FB --> S
```

### 2.9 快取架構（Cache Architecture）

[官方] Upstash Redis 不是一般「頁面快取」，而是**協調層（Coordination Layer）**：

| 用途 | 說明 |
|------|------|
| 額度計算 | 免費（Complimentary）每日 Token 額度 |
| 取消權杖 | 分散式取消（Distributed Cancellation） |
| 分散式鎖 | 同一 Repository 並行寫入時，最新 Session 勝出 |
| 失敗狀態 | 未保存成果的最終失敗，短期保存 |
| 限流計數 | 產生、MCP、影片的速率限制 |
| 管理開關 | `/admin` 即時開關（`admin:v1:controls`） |

頁面快取則由 Cloudflare 邊緣 Worker（`gitdiagram-edge`）處理。

> [官方] 濫用限流器在 Redis 錯誤時採「失敗開放（Fail Open）」，由每日額度限制總花費。自建時需了解此行為。

### 2.10 儲存架構（Storage Architecture）

| 資料 | 位置 | 說明 |
|------|------|------|
| 公開架構圖 | R2 `R2_PUBLIC_BUCKET`，以 Repository 為 Key | 任何人開啟相同 Repo 即可看到 |
| 私有架構圖 | R2 `R2_PRIVATE_BUCKET`，以伺服器密鑰衍生的獨立命名空間 | 只能以產生時的同一 Token 或同一 GitHub 帳號讀取 |
| 影片 | R2 `video/v1/` | 公開 |
| 協調狀態 | Upstash Redis | 短期資料 |

### 2.11 部署架構（Deployment Architecture）

[官方] 正式環境為 Cloudflare Workers，以 OpenNext 從一次建置產生 4 個 Worker：

| Worker | 設定檔 | 職責 |
|--------|--------|------|
| `gitdiagram-edge` | `wrangler.edge.jsonc` | 路由與靜態檔，在各據點回應快取頁面 |
| `gitdiagram` | `wrangler.jsonc` | 站台 Worker：防火牆、路由、頁面快取、渲染容器、Cron |
| `gitdiagram-server` | `wrangler.server.jsonc` | Next.js 伺服器，靠近 Redis 與 R2 |
| `gitdiagram-server-local` | `wrangler.server-local.jsonc` | 同一伺服器，部署在訪客附近，處理長時間或高記憶體工作 |

另有 `workers/presence`（`/admin` 即時線上狀態）與 `workers/errors`。`Dockerfile` + `railway.json` 是**離線災難復原配方**，平常不接收流量。

```mermaid
flowchart TB
    User["使用者 / AI Agent"] --> Edge["gitdiagram-edge<br/>路由、靜態檔、快取頁"]
    Edge --> Site["gitdiagram<br/>防火牆、Cron、容器"]
    Site --> Server["gitdiagram-server<br/>Next.js 伺服器"]
    Site --> Local["gitdiagram-server-local<br/>長時間工作"]
    Site --> Container["Cloudflare Containers<br/>MP4 渲染"]
    Server --> R2[("Cloudflare R2")]
    Server --> Redis[("Upstash Redis")]
    Server --> GH["GitHub API"]
    Server --> AI["OpenAI / OpenRouter / Anthropic"]
    DR["Dockerfile + railway.json<br/>離線災備"] -.-> Server
```

### 2.12 安全架構（Security Architecture）

| 層次 | 官方控制措施 |
|------|--------------|
| 輸入 | 同源檢查（Same-Origin）、變更型路由需同源 |
| 模型輸出 | 路徑存在驗證、圖形連通性、限制檢查 |
| 編譯 | 確定性編譯器、完整跳脫、GitHub-only 連結 |
| 瀏覽器 | `antiscript`、`htmlLabels: false`、DOMPurify、連結白名單 |
| 憑證 | 訪客 Token 存 HttpOnly Cookie（最多 30 天），不寫入伺服器 |
| 私有資料 | 私有圖存於獨立 R2 命名空間，Key 以 `CACHE_KEY_SECRET` 衍生 |
| 濫用 | Upstash 限流、每日額度、影片每人限制 |
| 內部路由 | `CRON_SECRET` Bearer 驗證 |
| 依賴 | `bun run audit`（`scripts/audit.sh`）、Dependabot、`overrides` 鎖定修補版本 |

[官方] 已知弱點：影片受眾與國家規則信任 Worker 寫入的標頭（`x-vercel-ip-*`、`x-forwarded-for`）。在不會改寫這些標頭的主機（例如 Railway、自建 Docker）上，呼叫端可偽造標頭，繞過影片地區限制與每網路限流。

> **本章實務案例**：某團隊自建 GitDiagram 於內網 Docker，但未在反向代理清除 `x-forwarded-for`，導致單一使用者可繞過每 IP 限流，短時間消耗大量 AI Token。改善方式：在 Nginx 以 `proxy_set_header X-Forwarded-For $remote_addr;` 覆寫標頭，並調低 `GENERATION_RATE_LIMIT_MAX`（詳見 12.11）。

---

## 第 3 章：GitDiagram 環境需求與安裝

GitDiagram 有兩種使用模式：

| 模式 | 說明 | 適用 |
|------|------|------|
| 雲端服務模式 | 直接使用 `gitdiagram.com` | 公開 Repository、經核准的私有 Repository |
| 自行部署模式（Self-hosted） | 在公司環境部署官方原始碼 | 需控管資料流、成本、存取權限的情境 |

### 3.1 雲端服務使用模式

#### 3.1.1 官方網站與 URL 轉換

[官方] 已於查證日確認的 URL 格式：

| 格式 | 範例 | 用途 |
|------|------|------|
| `https://gitdiagram.com/owner/repo` | `https://gitdiagram.com/spring-projects/spring-petclinic` | 互動式架構圖 |
| `https://gitdiagram.com/owner/repo.md` | `https://gitdiagram.com/spring-projects/spring-petclinic.md` | Markdown 版本（AI Agent 讀取用） |
| `https://gitdiagram.com/owner/repo/video` | `https://gitdiagram.com/ahmedkhaleel2004/gitdiagram/video` | 解說影片 |
| `https://gitdiagram.com/videos` | — | 影片牆 |
| `https://gitdiagram.com/browse` | — | 瀏覽已產生的架構圖 |

PowerShell 快速轉換函式（可放入 `$PROFILE`）：

```powershell
function ConvertTo-GitDiagramUrl {
    param(
        [Parameter(Mandatory)][string]$GitHubUrl,
        [ValidateSet('diagram','md','video')][string]$Type = 'diagram'
    )
    if ($GitHubUrl -notmatch '^https://github\.com/([^/]+)/([^/#?]+)') {
        throw "不是有效的 GitHub Repository 網址：$GitHubUrl"
    }
    $base = "https://gitdiagram.com/$($Matches[1])/$($Matches[2] -replace '\.git$','')"
    switch ($Type) {
        'md'    { "$base.md" }
        'video' { "$base/video" }
        default { $base }
    }
}

# 使用範例
ConvertTo-GitDiagramUrl 'https://github.com/spring-projects/spring-petclinic'
ConvertTo-GitDiagramUrl 'https://github.com/spring-projects/spring-petclinic' -Type md
```

以命令列取得 Markdown 版本：

```powershell
Invoke-WebRequest -Uri 'https://gitdiagram.com/spring-projects/spring-petclinic.md' `
    -OutFile '.\petclinic-architecture.md'
```

```bash
curl -fsSL https://gitdiagram.com/spring-projects/spring-petclinic.md -o petclinic-architecture.md
# 或以 Accept 標頭取得（官方以 .md 或 Accept: text/markdown 判斷，不看 User-Agent）
curl -fsSL -H "Accept: text/markdown" https://gitdiagram.com/spring-projects/spring-petclinic
```

#### 3.1.2 公開 Repository 使用步驟

1. 開啟 `https://gitdiagram.com/`。
2. 在輸入框貼上 GitHub 網址（或 `owner/repo`），按下產生。
3. 若該 Repository 已有架構圖，直接顯示；否則開始產生，畫面串流顯示架構說明與進度。
4. 產生完成後，即可點擊元件、匯出 PNG、複製 Mermaid。

> [官方] 公開 Repository 的架構圖與影片會**公開保存**，任何人開啟相同 Repository 都看得到。

#### 3.1.3 私有 Repository 使用步驟

[官方] 兩種方式：

##### 方式 A：個人存取權杖（Personal Access Token, PAT）

1. 在 GitHub 建立 Fine-grained PAT：`Settings` → `Developer settings` → `Personal access tokens` → `Fine-grained tokens` → `Generate new token`。
2. 設定：
   - Repository access：**Only select repositories**，只勾選要分析的 Repository。
   - Permissions：`Contents: Read-only`、`Metadata: Read-only`（必要）。
   - Expiration：建議 7 天以內。
3. 在 GitDiagram 頁首點選 **Private Repos**，貼上 Token。
4. 輸入私有 Repository 網址產生架構圖。

##### 方式 B：Continue with GitHub

若官方站台開啟了此功能（`NEXT_PUBLIC_GITHUB_CONNECT=1`），可在 GitHub 存取對話框中選擇「Continue with GitHub」，以 GitHub App 授權方式取得到期型使用者 Token。

[官方] 隱私行為：

| 項目 | 行為 |
|------|------|
| Token 保存 | 存於瀏覽器 HttpOnly Cookie，最多 30 天，不寫入伺服器 |
| 私有架構圖 | 存於獨立位置，只能以同一 Token 或同一 GitHub 帳號再次讀取 |
| 程式碼內容 | **會送往 AI 供應商（OpenAI、Anthropic、OpenRouter）**以產生結果 |
| 移除 | 可在同一設定處移除 Token |

> **企業規範**：公司私有程式碼**未經資安單位核准不得**使用雲端模式（詳見第 12 章）。

#### 3.1.4 權限需求與使用限制

| 項目 | 限制 | 來源 |
|------|------|------|
| 來源平台 | 只支援 GitHub | [官方] |
| 免費產生 | 伺服器出資的產生，每 IP 預設每小時 8 次（`GENERATION_RATE_LIMIT_MAX=8`） | [官方] `.env.example` 預設值，官方站實際設定[待確認] |
| 自帶 OpenAI Key | 不受上述限制，但仍受基礎設施限流（預設每小時 60 次） | [官方] |
| MCP 呼叫 | 每網路每小時 120 次（預設） | [官方] |
| 新影片 | Early Access，每人每日額度有限，可能需付費 | [官方] |
| 大型 Repository | 只看到有界摘錄；README 過大會被拒絕 | [官方] |

### 3.2 自行部署模式（Self-hosted）

#### 3.2.1 環境需求

[官方] 依 `docs/dev-setup.md` 與 `package.json`：

| 項目 | 需求 | 說明 |
|------|------|------|
| Node.js | `22.x`（`engines.node`）；Next.js 需 `22.12+`；執行測試需 `22.22.2+` | Node `24.15+` 本機也可 |
| Bun | `1.3.14`（`packageManager` 釘選，`engines.bun >=1.3.14 <2`） | **不要升到 Bun 1.4**，會改寫 `bun.lock` |
| Shell | Bash | `dev`、`gate`、`prepare` 腳本都使用 Bash |
| Cloudflare R2 | 必要 | 架構圖儲存 |
| Upstash Redis | 必要 | 協調與限流 |
| AI 供應商 | OpenAI、OpenRouter 或 Meta 擇一 | 架構圖產生 |
| Git | 2.40 以上（建議） | — |

##### Bun 與 Node.js 相容性說明

- Bun 負責套件安裝（`bun install`）與執行腳本（`bun run`）。
- Next.js 正式建置使用 `bun run --bun next build`。
- MP4 本機渲染例外：Bun 開發伺服器無法載入渲染外部模組，需以 Node 執行 `next dev`。
- CI 使用 Node 22。

#### 3.2.2 Windows 10/11 前置準備（PowerShell）

因為官方腳本 `scripts/dev-turbo.sh`、`scripts/gate.sh` 都是 Bash，本手冊以 **WSL2（Ubuntu）** 作為 Windows 標準開發環境，PowerShell 只負責前置安裝。

##### 步驟 1：以系統管理員 PowerShell 安裝 WSL2

```powershell
# 檢查 Windows 版本（需 Windows 10 2004 以上或 Windows 11）
[System.Environment]::OSVersion.Version

# 安裝 WSL2 與 Ubuntu 24.04
wsl --install -d Ubuntu-24.04

# 重新開機後確認
wsl --list --verbose
wsl --set-default-version 2
```

預期結果：`wsl --list --verbose` 顯示 `Ubuntu-24.04` 的 `VERSION` 為 `2`。

##### 步驟 2：安裝 Windows 端工具（選用）

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
# 若要以 Docker 方式驗證
winget install --id Docker.DockerDesktop -e
```

##### 步驟 3：VS Code 連線 WSL

```powershell
code --install-extension ms-vscode-remote.remote-wsl
wsl -d Ubuntu-24.04
```

> **注意**：原始碼請放在 WSL 檔案系統內（例如 `~/work/gitdiagram`），不要放在 `/mnt/c/...`，否則檔案監看與 `bun install` 效能會明顯下降。

#### 3.2.3 WSL2 / Linux 安裝步驟

以下指令在 WSL2 Ubuntu 或 Linux 主機中執行。

##### 步驟 1：安裝基本套件

```bash
sudo apt-get update
sudo apt-get install -y git curl unzip ca-certificates build-essential
```

##### 步驟 2：安裝 Node.js 22（以 nvm）

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22
node --version   # 需 >= v22.12，跑測試需 >= v22.22.2
```

##### 步驟 3：安裝指定版本 Bun 1.3.14

```bash
curl -fsSL https://bun.sh/install | bash -s "bun-v1.3.14"
source ~/.bashrc
bun --version    # 預期 1.3.14
```

##### 步驟 4：取得原始碼

```bash
mkdir -p ~/work && cd ~/work
git clone https://github.com/ahmedkhaleel2004/gitdiagram.git
cd gitdiagram
# 企業環境建議鎖定查證過的 commit
git checkout 66744ed
```

##### 步驟 5：安裝套件

```bash
bun install          # 一般安裝，同時設定 .githooks
# 或 CI / 正式建置使用凍結鎖定檔
bun ci
```

[官方] `bun install` 會透過 `prepare` 腳本設定 `core.hooksPath=.githooks`，pre-push hook 會執行格式、lint、typecheck、knip。

##### 步驟 6：建立環境設定

```bash
cp .env.example .env
chmod 600 .env
```

接著依第 4 章填入 `.env`。

##### 步驟 7：啟動開發模式

```bash
bun run dev
```

[官方] `dev` 會先執行 `build:mcp-app`（建置 MCP App 視圖），再執行 `scripts/dev-turbo.sh`。開啟 `http://localhost:3000`。WSL2 會自動轉送 localhost，Windows 瀏覽器可直接開啟。

##### 步驟 8：驗證

```bash
curl -s http://localhost:3000/api/healthz
bun run gate          # 完整 CI 檢查：lint、format、knip、audit、test、build、typecheck
bun run gate test lint   # 只跑指定檢查
```

#### 3.2.4 Production Build 與本機正式模式

```bash
bun run build
bun run start
```

[官方] `build` 會執行 `build:mcp-app` 與 `bun run --bun next build`。`NEXT_PUBLIC_*` 變數在建置時寫入，**建置後修改不會生效**。

#### 3.2.5 Production Deployment

##### 選項 A：Cloudflare Workers（官方正式方式）

```bash
# 需 CLOUDFLARE_API_TOKEN 與 CLOUDFLARE_ACCOUNT_ID
bun run cf:build
bun run cf:deploy             # 部署
bun run cf:deploy --secrets   # 同步 secrets
```

> **注意**：官方 `wrangler*.jsonc` 內含官方帳號與資源設定（Durable Objects、Containers、Cron、路由），自建時必須全面改為公司自己的 Cloudflare 帳號、Bucket、網域。這屬於 [企業自建] 工作，請先在 staging 驗證（官方有 `node scripts/cf-staging.mjs deploy`）。

##### 選項 B：Docker standalone（官方災備配方，適合內網）

[官方] `Dockerfile` 使用 Next.js `output: "standalone"`、以非 root 使用者執行、遵循平台提供的 `PORT`、以 `/api/healthz` 作健康檢查。

```bash
# 建置（NEXT_PUBLIC_* 必須以 build-arg 傳入）
docker build \
  --build-arg NEXT_PUBLIC_VIDEO_EXPLAINER= \
  --build-arg NEXT_PUBLIC_GITHUB_CONNECT= \
  -t gitdiagram:66744ed .

# 執行（以 env-file 傳入 secrets，避免進入 shell history）
docker run -d --name gitdiagram \
  --env-file /secure/gitdiagram/prod.env \
  -e PORT=3000 \
  -p 127.0.0.1:3000:3000 \
  --read-only --tmpfs /tmp \
  --restart unless-stopped \
  gitdiagram:66744ed

curl -s http://127.0.0.1:3000/api/healthz
```

> **[待確認]**：`Dockerfile` 宣告的 `NEXT_PUBLIC_*` build-arg 完整清單，請以 `grep -n "ARG" Dockerfile` 實際確認後再補齊。`--read-only` 若造成啟動失敗，請先移除並檢查寫入路徑。

##### 選項 C：Railway（官方災備）

依官方 `docs/deployment-failover.md`，僅在 Cloudflare 必須被取代時使用：

```bash
railway init --name gitdiagram
railway add --service gitdiagram-api
railway variable set VARIABLE_NAME --stdin --service gitdiagram-api
railway up --service gitdiagram-api
```

[官方] 在 Cloudflare 以外的主機，地區與每網路限流可被偽造標頭繞過，導入流量前應先在 `/admin` 暫停新影片。

#### 3.2.6 開發環境與正式環境差異

| 項目 | 開發環境 | 正式環境 |
|------|----------|----------|
| 啟動 | `bun run dev` | Cloudflare Workers 或 `bun run start` / Docker |
| 影片儲存 | `VIDEO_STORE=local`（`.video-cache/`） | `r2` |
| 標頭信任 | 不重要 | 必須由可信代理覆寫 |
| `.env` | 本機檔案（`chmod 600`） | Secret Manager / Wrangler Secrets / Vault |
| R2 / Redis | 建議獨立的開發 Bucket 與資料庫 | 正式資源 |
| `NEXT_PUBLIC_*` | 修改後重啟即可 | 需重新建置 |
| Git hooks | 啟用 | 不適用 |

#### 3.2.7 內網自建與內部 AI 端點參考架構 [企業自建]

> **重要聲明**：本節為本手冊提出的企業擴充方案，**非官方支援**。官方程式碼預設依賴 Cloudflare R2、Upstash Redis REST API、GitHub API 與公有雲 AI 供應商。下列調整可能需要修改原始碼，升級時需自行維護差異。

```mermaid
flowchart LR
    Dev["開發人員瀏覽器"] --> RP["公司反向代理<br/>SSO、WAF、覆寫 XFF"]
    RP --> GD["GitDiagram 容器<br/>內網 Kubernetes / Docker"]
    GD --> GHE["GitHub Enterprise<br/>或 GitHub.com 私有 Repo"]
    GD --> AIGW["公司 AI Gateway<br/>OpenAI 相容端點"]
    AIGW --> LLM["核准的模型<br/>Azure OpenAI / 地端模型"]
    GD --> OBJ[("S3 相容物件儲存<br/>R2 或 MinIO")]
    GD --> RR[("Redis + REST 轉接層")]
    GD --> LOG["SIEM / 稽核 Log"]
```

| 元件 | 官方需求 | 企業擴充做法 | 修改程度 |
|------|----------|--------------|----------|
| 物件儲存 | Cloudflare R2（使用 `@aws-sdk/client-s3`） | 使用公司 Cloudflare 帳號的 R2；或改造 S3 端點指向 MinIO | R2：設定即可；MinIO：[待確認] 需修改端點組成程式碼 |
| Redis | Upstash Redis REST（`UPSTASH_REDIS_REST_URL`/`TOKEN`） | 使用 Upstash 私有區域；或以 Upstash REST 相容轉接層包裝自建 Redis | 轉接層方案 [待確認] 相容性 |
| AI 供應商 | OpenAI / OpenRouter / Meta | 以 OpenAI SDK 的 `OPENAI_BASE_URL` 指向公司 AI Gateway | [待確認] 是否支援所有呼叫路徑，需原始碼驗證 |
| GitHub | GitHub.com API | GitHub Enterprise Server 需修改 API Base URL | [企業自建] 需修改原始碼 |
| 影片 | 預設關閉 | 保持關閉 | 無 |
| 分析、贊助、付費 | PostHog、Sponsor、Stripe | 全部留空不啟用 | 無 |

> **本節注意事項**：自建前請先完成第 12 章資安審查；若無法讓 AI 端點留在核准範圍，私有程式碼就不應使用 GitDiagram 分析。

---

## 第 4 章：GitDiagram 環境設定

本章以官方 `.env.example`（commit `66744ed`）為唯一依據。官方原話：「`.env.example` lists every setting with its default and is the source of truth」。

### 4.1 GitHub Repository 設定

自建時建議以公司 Fork 管理：

```bash
# 在公司 GitHub Organization 建立 fork 後
git clone https://github.com/<your-org>/gitdiagram.git
cd gitdiagram
git remote add upstream https://github.com/ahmedkhaleel2004/gitdiagram.git
git fetch upstream
# 建立公司設定分支，避免直接修改 main
git switch -c enterprise/main
```

| 建議 | 說明 |
|------|------|
| 分支保護 | `enterprise/main` 需 PR 與審查 |
| Secret Scanning | 啟用 GitHub Secret Scanning 與 Push Protection |
| Dependabot | 啟用安全更新 |
| `.env` | 確認在 `.gitignore` 內，絕不提交 |

### 4.2 GitHub Token 設定

| 變數 | 用途 | 建議 |
|------|------|------|
| `GITHUB_PAT` | 伺服器讀取公開 Repo 時提高 Rate Limit | Fine-grained PAT，**Public repositories (read-only)**，不需任何私有權限 |
| `GITHUB_PATS` | 多個 PAT 輪替 | 每個 PAT 分屬不同服務帳號 |
| `GITHUB_APP_ID` / `GITHUB_CLIENT_ID` | GitHub App JWT 簽發者 | 擇一 |
| `GITHUB_PRIVATE_KEY` | GitHub App 私鑰 | 存放於 Secret Manager |
| `GITHUB_INSTALLATION_ID` | GitHub App 安裝 ID | — |

> **最小權限**：伺服器端 Token 只用於公開 Repo 讀取；私有 Repo 一律使用「使用者自己的 Token」或「Continue with GitHub」，不要把可讀私有 Repo 的 Token 設成伺服器全域變數。

### 4.3 AI Provider 設定

```dotenv
# 預設 OpenAI
AI_PROVIDER=openai
OPENAI_API_KEY=<由 Secret Manager 注入>
OPENAI_MODEL=gpt-6-luna
```

```dotenv
# OpenRouter
AI_PROVIDER=openrouter
OPENROUTER_API_KEY=<由 Secret Manager 注入>
OPENROUTER_MODEL=openai/gpt-5.6-terra
OPENROUTER_SITE_URL=http://localhost:3000
OPENROUTER_APP_NAME=GitDiagram
```

```dotenv
# Meta（官方標示已建置但預設關閉）
AI_PROVIDER=meta
META_API_KEY=<由 Secret Manager 注入>
META_MODEL=
```

### 4.4 OpenAI API Key

用途：

1. `AI_PROVIDER=openai` 時的架構圖產生。
2. 影片的備援模型（GPT-6.2 Sol）與 `whisper-1` 字詞時間軸（啟用影片時**必要**）。
3. `/admin` AI 能見度面板（選用）。

建議以專用 Project Key 建立，設定使用上限（Usage Limit）與允許模型清單。

### 4.5 Anthropic API Key

`ANTHROPIC_API_KEY` **只用於解說影片**（腳本與場景設計，預設為 Claude 模型時必要）以及 AI 能見度面板。不啟用影片時可留空。`ANTHROPIC_ADMIN_KEY`（`sk-ant-admin...`）只用於 `/admin` 顯示剩餘額度，一般自建不需要。

### 4.6 OpenRouter API Key

`OPENROUTER_API_KEY` 用於：

1. `AI_PROVIDER=openrouter` 時的架構圖產生。
2. 影片旁白 TTS（啟用影片時**必要**）。[官方] OpenRouter 餘額用完時新影片會暫停。

### 4.7 Redis 設定

```dotenv
UPSTASH_REDIS_REST_URL=https://<your-db>.upstash.io
UPSTASH_REDIS_REST_TOKEN=<由 Secret Manager 注入>
```

建立步驟：

1. 登入 <https://console.upstash.com/>，建立 Redis Database。
2. 區域選擇靠近部署位置（官方伺服器 Worker 放在靠近 Redis 與 R2 的位置）。
3. 在 Database 頁面複製 **REST URL** 與 **REST Token**。
4. 開發與正式使用不同 Database。

驗證：

```bash
curl -s -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN" "$UPSTASH_REDIS_REST_URL/ping"
# 預期：{"result":"PONG"}
```

### 4.8 Cloudflare R2 設定

```dotenv
R2_ACCOUNT_ID=<Cloudflare Account ID>
R2_ACCESS_KEY_ID=<R2 API Token Access Key>
R2_SECRET_ACCESS_KEY=<由 Secret Manager 注入>
R2_PUBLIC_BUCKET=gitdiagram-public-dev
R2_PRIVATE_BUCKET=gitdiagram-private-dev
CACHE_KEY_SECRET=<32 bytes 以上隨機字串>
```

建立步驟：

```bash
# 以 wrangler 建立 bucket（需先 bunx wrangler login）
bunx wrangler r2 bucket create gitdiagram-public-dev
bunx wrangler r2 bucket create gitdiagram-private-dev
```

1. Cloudflare Dashboard → R2 → **Manage R2 API Tokens** → 建立 Token。
2. 權限：**Object Read & Write**，範圍只限上述兩個 Bucket。
3. 複製 Access Key ID 與 Secret Access Key。

產生 `CACHE_KEY_SECRET`：

```bash
openssl rand -base64 48
```

```powershell
[Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }) -as [byte[]])
```

> **重要**：`CACHE_KEY_SECRET` 用於衍生私有架構圖儲存位置，以及加密 GitHub 登入 Cookie。更換後，既有私有架構圖將無法以原方式找到，且所有登入 Cookie 失效。輪替前請參考 10.16。

### 4.9 Video Explainer 設定

影片預設關閉。企業自建**建議保持關閉**，因為需要同時送資料給 Anthropic、OpenAI、OpenRouter，且成本與資源需求較高。

若需啟用：

```dotenv
VIDEO_EXPLAINER_ENABLED=1
NEXT_PUBLIC_VIDEO_EXPLAINER=1
ANTHROPIC_API_KEY=<注入>
OPENAI_API_KEY=<注入>
OPENROUTER_API_KEY=<注入>
VIDEO_STORE=r2
VIDEO_DAILY_LIMIT=25
VIDEO_PERSON_DAILY_LIMIT=1
VIDEO_MAX_PAID_RUNS=10
VIDEO_ADMIN_TOKEN=<32 字元以上>
# 本機 MP4 渲染需要 Chromium，並以 Node 執行 next dev
VIDEO_RENDER_CHROME_PATH=/usr/bin/chromium
```

### 4.10 MCP Server 設定

自建 GitDiagram 時，`/mcp` 端點隨應用程式一起提供。相關變數：

| 變數 | 預設 | 說明 |
|------|------|------|
| `MCP_RATE_LIMIT_MAX` | `120` | 每視窗每網路可呼叫次數 |
| `MCP_RATE_LIMIT_WINDOW_SECONDS` | `3600` | 限流視窗秒數 |
| `MCP_APP_ORIGIN` | `https://gitdiagram.com` | MCP App 圖表視圖腳本來源；自建時應改為自己的網域 |
| `OPENAI_APPS_CHALLENGE` | 空 | OpenAI 外掛網域驗證，企業通常不需要 |

> 自建 MCP 端點為 `https://<your-domain>/mcp`。[官方] 其讀取範圍為**公開命名空間**，不會讀取私有架構圖（CLAUDE.md：「public reads use only the public R2 namespace」）。

### 4.11 Cache 設定

GitDiagram 沒有獨立的「快取 TTL」環境變數。快取行為：

| 類型 | 控制方式 |
|------|----------|
| 架構圖結果 | 永久保存於 R2，直到被取代或刪除 |
| 頁面快取 | Cloudflare 邊緣 Worker；每次部署清空 |
| 失敗狀態 | Redis 短期保存 |

刪除特定架構圖（官方腳本，預設為 dry run）：

```bash
bun run diagram:delete owner/repo           # dry run
bun run diagram:delete owner/repo --apply   # 實際刪除
```

### 4.12 API Rate Limit 設定

```dotenv
# 伺服器出資的產生：每 IP 每小時
GENERATION_RATE_LIMIT_MAX=8
GENERATION_RATE_LIMIT_WINDOW_SECONDS=3600
# 所有呼叫者（含自帶 Key）的 cost/stream 基礎設施限流
GENERATION_INFRASTRUCTURE_RATE_LIMIT_MAX=60
GENERATION_INFRASTRUCTURE_RATE_LIMIT_WINDOW_SECONDS=3600
# 每日免費 Token 上限（預設關閉）
OPENAI_COMPLIMENTARY_GATE_ENABLED=false
OPENAI_COMPLIMENTARY_DAILY_LIMIT_TOKENS=10000000
OPENAI_COMPLIMENTARY_MODEL_FAMILY=gpt-6-luna
# 1 = 使用 OpenAI Fast lane（價格加倍、約快 3 秒）
GENERATION_FAST_LANE=
```

企業建議值：

| 變數 | 建議 | 原因 |
|------|------|------|
| `OPENAI_COMPLIMENTARY_GATE_ENABLED` | `true` | 啟用每日 Token 上限，控制成本 |
| `OPENAI_COMPLIMENTARY_DAILY_LIMIT_TOKENS` | 依預算計算 | 見 10.5 成本估算 |
| `GENERATION_RATE_LIMIT_MAX` | `20`（內網，代理覆寫 XFF 後） | 內部使用者共用出口 IP 時需放寬 |
| `GENERATION_FAST_LANE` | 留空 | 避免雙倍費用 |

### 4.13 Local Development 設定

`.env` 最小可運作範例（開發）：

```dotenv
R2_ACCOUNT_ID=<dev account>
R2_ACCESS_KEY_ID=<dev key id>
R2_SECRET_ACCESS_KEY=<dev secret>
R2_PUBLIC_BUCKET=gitdiagram-public-dev
R2_PRIVATE_BUCKET=gitdiagram-private-dev
CACHE_KEY_SECRET=<openssl rand -base64 48>

UPSTASH_REDIS_REST_URL=https://<dev-db>.upstash.io
UPSTASH_REDIS_REST_TOKEN=<dev token>

AI_PROVIDER=openai
OPENAI_API_KEY=<dev key，設定低用量上限>
OPENAI_MODEL=gpt-6-luna

GITHUB_PAT=<public read-only PAT>
CRON_SECRET=<openssl rand -hex 32>
```

### 4.14 Production 設定

| 項目 | 規範 |
|------|------|
| Secret 來源 | Wrangler Secrets（`bunx wrangler secret put NAME`）、Kubernetes Secret + External Secrets、HashiCorp Vault |
| 禁止 | `.env` 進版控、Secret 寫入 CI Log、Secret 寫入 Dockerfile |
| `NEXT_PUBLIC_*` | 建置時決定，列入建置參數清單並審查 |
| PostHog、Sponsor、Stripe、Resend、IndexNow、AI Visibility | 企業內部部署全部留空 |
| `CRON_SECRET` | 必填，否則內部路由拒絕所有呼叫 |

### 4.15 環境變數總表

| 變數名稱 | 用途 | 必要性 | 範例 | 安全性 |
|---|---|---|---|---|
| `R2_ACCOUNT_ID` | Cloudflare 帳號 ID | 必要 | `0123abcd...` | 中 |
| `R2_ACCESS_KEY_ID` | R2 存取金鑰 ID | 必要 | `<id>` | 高 |
| `R2_SECRET_ACCESS_KEY` | R2 秘密金鑰 | 必要 | `<secret>` | 機密 |
| `R2_PUBLIC_BUCKET` | 公開架構圖 Bucket | 必要 | `gitdiagram-public` | 低 |
| `R2_PRIVATE_BUCKET` | 私有架構圖 Bucket | 必要 | `gitdiagram-private` | 低 |
| `CACHE_KEY_SECRET` | 私有命名空間與 Cookie 加密 | 必要 | `<48 bytes base64>` | 機密 |
| `UPSTASH_REDIS_REST_URL` | Redis REST URL | 必要 | `https://x.upstash.io` | 中 |
| `UPSTASH_REDIS_REST_TOKEN` | Redis REST Token | 必要 | `<token>` | 機密 |
| `AI_PROVIDER` | AI 供應商 | 選用（預設 `openai`） | `openai` | 低 |
| `OPENAI_API_KEY` | OpenAI 金鑰 | `openai` 時必要；影片必要 | `sk-...` | 機密 |
| `OPENAI_MODEL` | OpenAI 模型 | 選用 | `gpt-6-luna` | 低 |
| `GENERATION_FAST_LANE` | Fast lane | 選用 | `1` | 低 |
| `OPENAI_COMPLIMENTARY_GATE_ENABLED` | 每日 Token 上限開關 | 選用 | `true` | 低 |
| `OPENAI_COMPLIMENTARY_DAILY_LIMIT_TOKENS` | 每日 Token 上限 | 選用 | `10000000` | 低 |
| `OPENAI_COMPLIMENTARY_MODEL_FAMILY` | 計算額度的模型家族 | 選用 | `gpt-6-luna` | 低 |
| `GENERATION_RATE_LIMIT_MAX` / `_WINDOW_SECONDS` | 伺服器出資產生的限流 | 選用 | `8` / `3600` | 低 |
| `GENERATION_INFRASTRUCTURE_RATE_LIMIT_MAX` / `_WINDOW_SECONDS` | 全體呼叫者限流 | 選用 | `60` / `3600` | 低 |
| `MCP_RATE_LIMIT_MAX` / `_WINDOW_SECONDS` | MCP 限流 | 選用 | `120` / `3600` | 低 |
| `MCP_APP_ORIGIN` | MCP App 視圖腳本來源 | 選用 | `https://gitdiagram.corp.example` | 低 |
| `OPENAI_APPS_CHALLENGE` | OpenAI 外掛網域驗證 | 選用 | — | 低 |
| `META_API_KEY` / `META_MODEL` | Meta 模型 | `meta` 時必要 | — | 機密 |
| `OPENROUTER_API_KEY` | OpenRouter 金鑰 | `openrouter` 時必要；影片必要 | `sk-or-...` | 機密 |
| `OPENROUTER_MODEL` / `_SITE_URL` / `_APP_NAME` | OpenRouter 設定 | 選用 | `openai/gpt-5.6-terra` | 低 |
| `GITHUB_PAT` / `GITHUB_PATS` | GitHub API 限額 | 選用（強烈建議） | `github_pat_...` | 機密 |
| `GITHUB_APP_ID` / `GITHUB_CLIENT_ID` / `GITHUB_PRIVATE_KEY` / `GITHUB_INSTALLATION_ID` | GitHub App 認證 | 選用 | — | 機密（私鑰） |
| `GITHUB_CONNECT_CLIENT_ID` / `_CLIENT_SECRET` / `_APP_SLUG` | Continue with GitHub | 選用 | — | 機密（Secret） |
| `NEXT_PUBLIC_GITHUB_CONNECT` | 顯示 Continue with GitHub（建置時） | 選用 | `1` | 低 |
| `CRON_SECRET` | 內部路由 Bearer | 正式環境必要 | `<hex 64>` | 機密 |
| `VIDEO_EXPLAINER_ENABLED` / `NEXT_PUBLIC_VIDEO_EXPLAINER` | 影片開關 | 選用 | `1` | 低 |
| `ANTHROPIC_API_KEY` | 影片腳本與場景 | 影片時必要 | `sk-ant-...` | 機密 |
| `ANTHROPIC_ADMIN_KEY` | `/admin` 顯示額度 | 選用 | `sk-ant-admin...` | 機密 |
| `VIDEO_*`（模型、額度、渲染、儲存等約 30 項） | 影片細部設定 | 選用 | 見 `.env.example` | 低至中 |
| `VIDEO_ADMIN_TOKEN` | `/admin` 登入、略過限制 | 選用 | 32 字元以上 | 機密 |
| `STRIPE_SECRET_KEY` / `VIDEO_PRICE_CENTS` | 影片付費 | 選用（企業不用） | — | 機密 |
| `RESEND_API_KEY` / `RESEND_EMAIL_DOMAIN` / `VIDEO_FEEDBACK_TO` | 影片回饋信 | 選用（企業不用） | — | 機密 |
| `NEXT_PUBLIC_PRESENCE_URL` / `PRESENCE_SECRET` | `/admin` 即時線上 | 選用 | — | 機密（Secret） |
| `NEXT_PUBLIC_POSTHOG_KEY` / `POSTHOG_PERSONAL_API_KEY` / `POSTHOG_PROJECT_ID` | 使用分析 | 選用（企業建議留空） | — | 中 |
| `SPONSOR_*` | 贊助廣告 | 選用（企業不用） | — | 低 |
| `AI_VISIBILITY_*` | AI 能見度面板 | 選用（企業不用） | — | 低 |
| `INDEXNOW_KEY` / `INDEXNOW_ENABLED` | 搜尋引擎通知 | 選用（企業**必須**留空） | — | 低 |

> **安全提醒**：`INDEXNOW_*` 會把新產生的公開架構圖通知搜尋引擎；內部自建必須留空，避免內部網址外洩。

> **本章實務案例**：某團隊自建後發現所有私有架構圖「消失」，原因是在 Secret 輪替時一併更換了 `CACHE_KEY_SECRET`。改善方式：將 `CACHE_KEY_SECRET` 列為「長期金鑰」，輪替前先評估並通知使用者重新產生。

---

## 第 5 章：GitDiagram 基本操作教學

本章以公開 Repository `spring-projects/spring-petclinic` 為示範。各操作依「目的、步驟、範例、預期結果、常見錯誤、注意事項」說明。畫面按鈕名稱以查證日官方網站為準，介面可能隨版本調整。

### 5.1 開啟 GitDiagram

- **目的**：進入服務首頁。
- **步驟**：瀏覽器開啟 `https://gitdiagram.com/`（自建為 `http://localhost:3000` 或公司網域）。
- **預期結果**：顯示 Repository 輸入框、範例 Repository、Videos、Browse 等入口。
- **常見錯誤**：公司 Proxy 阻擋 `gitdiagram.com`，請向網管申請或改用自建服務。
- **注意事項**：首頁可能顯示贊助廣告，屬官方營運內容。

### 5.2 輸入 GitHub Repository

- **目的**：指定要分析的 Repository。
- **步驟**：
  1. 在輸入框貼上 `https://github.com/spring-projects/spring-petclinic`。
  2. 按下產生（Diagram）按鈕。
- **範例**：輸入 `spring-projects/spring-petclinic` 亦可（[待確認] 是否接受無網址前綴的簡寫，以畫面提示為準）。
- **預期結果**：導向 `https://gitdiagram.com/spring-projects/spring-petclinic`。
- **常見錯誤**：
  - 網址含 `/tree/main/...` 子路徑：GitDiagram 以 Repository 為單位分析，請只貼根網址。
  - Repository 名稱打錯：顯示讀取失敗。
- **注意事項**：GitDiagram 分析的是**預設分支**，不支援指定分支或 Tag（[待確認] 查證日原始碼只讀 default branch）。

### 5.3 使用 URL 快速轉換

- **目的**：從 GitHub 頁面一鍵跳轉。
- **步驟**：在 GitHub 網址列把 `github.com` 改成 `gitdiagram.com`（也就是把 `hub` 換成 `diagram`）。
- **範例**：

```text
https://github.com/vuejs/core       →  https://gitdiagram.com/vuejs/core
https://github.com/vuejs/core.md    ✗  （錯誤：.md 要加在 gitdiagram 網址）
https://gitdiagram.com/vuejs/core.md  ✓
```

- **預期結果**：直接開啟架構圖頁。
- **常見錯誤**：把 `.md` 加在 GitHub 網址。
- **注意事項**：可在瀏覽器建立書籤小工具（Bookmarklet）：

```javascript
javascript:(()=>{const m=location.href.match(/^https:\/\/github\.com\/([^/]+)\/([^/#?]+)/);if(m){location.href=`https://gitdiagram.com/${m[1]}/${m[2]}`;}else{alert('請在 GitHub Repository 頁面使用');}})();
```

### 5.4 產生系統架構圖

- **目的**：取得 AI 產生的架構圖。
- **步驟**：
  1. 若無既有架構圖，頁面會先估算成本（`/api/generate/cost`）。
  2. 確認後開始產生，畫面以串流顯示進度（`/api/generate/stream`）。
  3. 可隨時取消（`/api/generate/cancel`）。
- **預期結果**：數十秒內顯示架構說明與 Mermaid 架構圖，之後造訪不再重新產生。
- **常見錯誤**：
  - 達到免費額度或限流：改天再試、自帶 OpenAI Key，或使用自建服務。
  - README 過大被拒：屬官方限制。
- **注意事項**：已存在的公開架構圖是**其他人先前產生的結果**，不一定反映最新程式碼。重新產生的權限與條件依畫面提示（[待確認] 一般訪客能否強制重新產生）。

### 5.5 閱讀 AI 架構說明

- **目的**：快速理解專案用途與元件關係。
- **步驟**：閱讀圖上方的串流說明文字，對照圖中群組（Subgraph）與節點。
- **預期結果**：理解主要分層，例如 PetClinic 的 Web 層、Service、Repository、資料庫設定。
- **常見錯誤**：把說明文字當成完整規格。
- **注意事項**：說明是**簡短概述**，官方 Terms 明確提醒「可能不完整或錯誤」。建議在筆記中以「GitDiagram AI 推論」標記。

### 5.6 點擊模組查看原始碼

- **目的**：從架構圖跳到實際程式碼。
- **步驟**：點擊帶有連結的節點。
- **預期結果**：新分頁開啟 GitHub 上對應檔案或目錄。
- **常見錯誤**：節點沒有連結，代表該元件屬概念性元件（例如外部服務），未對應到路徑。
- **注意事項**：[官方] 連結僅允許 GitHub，且路徑在伺服器端已驗證存在，這是 GitDiagram 圖中可信度最高的資訊。

### 5.7 展開架構圖

- **目的**：在大型圖中放大閱讀。
- **步驟**：使用頁面提供的縮放 / 平移 / 全螢幕控制（實際按鈕依介面）。
- **預期結果**：可清楚檢視節點文字。
- **常見錯誤**：瀏覽器縮放導致模糊，請使用圖表內縮放功能。
- **注意事項**：若圖太大，代表 Repository 規模大，建議改看 `.md` 版本或分模組分析。

### 5.8 取得 Mermaid Source

- **目的**：取得可版控、可修改的 Mermaid 原始碼。
- **步驟**：點擊「Copy Mermaid」（複製 Mermaid）按鈕，貼到 `docs/architecture/petclinic.gitdiagram.mmd`。
- **範例**（示意，非實際輸出）：

```mermaid
flowchart TD
    subgraph Web["Web Layer"]
        OC["OwnerController"]
        VC["VetController"]
    end
    subgraph Domain["Domain"]
        OR["OwnerRepository"]
        VR["VetRepository"]
    end
    DB[("Database<br/>H2 / MySQL / PostgreSQL")]
    OC --> OR
    VC --> VR
    OR --> DB
    VR --> DB
```

- **預期結果**：取得以 `flowchart` 開頭的 Mermaid 文字。
- **常見錯誤**：貼到不支援 Mermaid 的平台。
- **注意事項**：原始碼含 `click` 連結，貼進內部文件前確認連結指向的是公開或有權限的 GitHub。

### 5.9 匯出 PNG

- **目的**：將架構圖放入簡報或 Word 文件。
- **步驟**：點擊「Export PNG」（匯出 PNG）。
- **預期結果**：下載 PNG 檔。
- **常見錯誤**：瀏覽器封鎖下載、圖太大匯出失敗（見第 14 章）。
- **注意事項**：PNG 不能版控差異比對，正式文件以 Mermaid 原始碼為主，PNG 為輔。

### 5.10 產生一分鐘語音影片

- **目的**：給新人或非技術角色快速認識專案。
- **步驟**：
  1. 在架構圖頁點擊 **Video**，或開啟 `https://gitdiagram.com/owner/repo/video`。
  2. 若影片已存在，直接播放。
  3. 若不存在，依畫面提示申請產生（Early Access，有每人每日額度，可能提供付費選項）。
- **預期結果**：約一分鐘、含旁白與字幕的影片：先說明專案用途，再簡述主要元件如何配合，以及一個底層設計決策。
- **常見錯誤**：不在 Early Access 開放範圍、當日額度已滿。
- **注意事項**：影片內容同樣由 AI 產生，不可作為正式教材唯一依據。

### 5.11 下載 MP4

- **目的**：離線播放或放入內部教育訓練平台。
- **步驟**：在影片頁選擇下載 MP4。
- **預期結果**：取得已燒錄字幕的 MP4。
- **常見錯誤**：MP4 渲染有每日上限（預設每人 8 次、整體 300 次），已渲染過的會快取。
- **注意事項**：放入內部平台前確認該開源專案授權與影片使用條款。

### 5.12 橫向與直向影片使用方式

| 格式 | 比例 | 建議用途 |
|------|------|----------|
| 橫向（Landscape） | 16:9 | 教育訓練簡報、會議投影 |
| 直向（Vertical） | 9:16 | 行動裝置、內部社群短影音 |

### 5.13 Markdown 格式輸出

- **目的**：讓 AI Agent 或文件系統讀取純文字版本。
- **步驟**：

```powershell
Invoke-RestMethod 'https://gitdiagram.com/spring-projects/spring-petclinic.md' |
    Set-Content -Encoding utf8 '.\docs\architecture\petclinic.gitdiagram.md'
```

- **預期結果**：取得包含架構說明、元件與 Mermaid 的 Markdown（實際欄位以輸出為準）。
- **常見錯誤**：尚未產生過的 Repository 可能沒有內容可回傳（[待確認] 實際回應格式）。
- **注意事項**：這是 AI Agent **不經 MCP** 取得架構的最簡方式，適合禁止安裝 MCP 的環境。

### 5.14 與其他開發工具整合

| 工具 | 整合方式 |
|------|----------|
| VS Code | Markdown Preview Mermaid Support 擴充，直接預覽 `.mmd` / Markdown 中的 Mermaid |
| GitHub / GitLab | 原生渲染 Markdown 中的 ` ```mermaid ` 區塊 |
| Confluence | Mermaid 外掛（依公司授權） |
| Mermaid CLI | 在 CI 中將 `.mmd` 轉成 SVG / PNG |
| AI Agent | MCP（第 6 章）或 `.md` 網址 |

Mermaid CLI 範例：

```bash
npx -y @mermaid-js/mermaid-cli -i docs/architecture/petclinic.gitdiagram.mmd -o docs/architecture/petclinic.svg
```

> **本章實務案例**：新進 PG 接手 Spring PetClinic 維護工作，先用 GitDiagram 看懂分層，再點擊 `OwnerController` 節點直接進入原始碼，最後用 Mermaid 原始碼放入團隊 Wiki。整個「建立地圖」的過程不需要先閱讀全部檔案；但團隊規定：放入 Wiki 的圖必須由資深 SD 依原始碼審查並標示「已審查日期」。

---

## 第 6 章：GitDiagram 與 MCP 整合

### 6.1 MCP 是什麼

模型上下文協定（Model Context Protocol, MCP）是 Anthropic 於 2024 年提出的開放協定，定義 AI 應用程式（Host / Client）如何以標準方式連線外部工具與資料來源（Server）。MCP 以 JSON-RPC 2.0 為訊息格式，提供三種主要能力：

| 能力 | 說明 | GitDiagram 是否提供 |
|------|------|---------------------|
| Tools | 可被模型呼叫的函式 | 是（3 個唯讀 Tools） |
| Resources | 可被讀取的資料 | 用於 MCP App 視圖（[待確認] 細節） |
| Prompts | 預先定義的提示範本 | [待確認] |

官方文件：<https://modelcontextprotocol.io/>

### 6.2 MCP Client 與 MCP Server

```mermaid
flowchart LR
    H["Host 應用<br/>Claude Code、VS Code"] --> C["MCP Client<br/>內建於 Host"]
    C -->|"JSON-RPC over Streamable HTTP"| S["MCP Server<br/>gitdiagram.com/mcp"]
    S --> D[("已保存的公開架構圖")]
```

| 傳輸方式 | 說明 | GitDiagram |
|----------|------|------------|
| stdio | 本機子程序 | 不適用 |
| Streamable HTTP | 遠端 HTTP，可回傳 SSE | **使用** |
| SSE（舊版） | 舊式 HTTP + SSE | 不使用 |

### 6.3 GitDiagram MCP 架構

[官方] `server.json`：

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "com.gitdiagram/gitdiagram",
  "title": "GitDiagram",
  "description": "Architecture diagrams, explanations and Mermaid source for public GitHub repositories.",
  "version": "1.0.0",
  "remotes": [
    { "type": "streamable-http", "url": "https://gitdiagram.com/mcp" }
  ]
}
```

[官方] Tools 說明：

| Tool | 用途 | 回傳 |
|------|------|------|
| `get_repository_diagram` | 取得公開 Repository 架構圖 | 架構說明、元件（含原始碼路徑）、連線、Mermaid 原始碼 |
| `find_repository_diagrams` | 在 GitDiagram 已有的架構圖中找出專案正確的 `owner/repo` | 候選 Repository 清單 |
| `get_explainer_video` | 取得解說影片 | 影片連結與逐字稿（Transcript），若存在 |

### 6.4 Remote MCP Server 的能力邊界

這是企業最容易誤解的地方，請務必區分：

| 情境 | 可否讀私有 Repo | 可否觸發新產生 | 說明 |
|------|----------------|----------------|------|
| GitDiagram 網站 + 使用者 Token | 可以 | 可以 | 程式碼會送往 AI 供應商 |
| 官方 Remote MCP（`gitdiagram.com/mcp`） | **不可以** | **不可以** | 只回傳已保存的公開架構圖 |
| 自建 GitDiagram 的 `/mcp` | 不可以（只讀公開命名空間） | 不可以 | 「公開」指自建環境中以非私有模式產生的圖 |

> **實務含意**：若 AI Agent 呼叫 `get_repository_diagram` 得到「找不到」，請先在網站上產生該 Repository 的架構圖，再讓 AI Agent 查詢。

### 6.5 MCP Tool Discovery

#### 方法 A：MCP Inspector

```powershell
npx -y @modelcontextprotocol/inspector
```

在 Inspector 介面選擇 Transport = **Streamable HTTP**，URL 輸入 `https://gitdiagram.com/mcp`，Connect 後點 **List Tools**，可看到 3 個 Tools 及其輸入 Schema。

#### 方法 B：直接 HTTP 查看說明

```bash
curl -s https://gitdiagram.com/mcp
```

[官方] 以 GET 開啟時會回傳純文字說明，列出 Tools 與各 Client 安裝方式。

#### 方法 C：JSON-RPC 手動呼叫 [操作示範]

```bash
curl -s https://gitdiagram.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl-test","version":"0.0.1"}}}'

curl -s https://gitdiagram.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

> [待確認]：伺服器是否為無狀態模式（不需 `Mcp-Session-Id`）。若第二個請求要求 Session，請把 `initialize` 回應標頭中的 `Mcp-Session-Id` 加入後續請求。建議以 MCP Inspector 為主。

### 6.6 MCP Tool Invocation

[操作示範] `tools/call` 範例（參數名稱 [待確認]，請以 `tools/list` 的 `inputSchema` 為準）：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "get_repository_diagram",
    "arguments": { "repo": "spring-projects/spring-petclinic" }
  }
}
```

一般使用者不需要手動呼叫，只要在 AI Agent 中以自然語言提問即可，例如：

```text
使用 gitdiagram MCP，說明 spring-projects/spring-petclinic 的架構，列出主要元件與原始碼路徑。
```

### 6.7 AI Agent 如何取得架構資料

```mermaid
sequenceDiagram
    participant Dev as 開發人員
    participant Agent as AI Agent
    participant MCP as GitDiagram MCP
    participant Repo as 本機 Repository
    Dev->>Agent: 說明 owner/repo 的架構
    Agent->>MCP: find_repository_diagrams 確認名稱
    MCP-->>Agent: owner/repo 候選
    Agent->>MCP: get_repository_diagram
    MCP-->>Agent: 說明 元件 連線 Mermaid
    Agent->>Repo: 依元件路徑讀取原始碼驗證
    Repo-->>Agent: 實際程式碼
    Agent-->>Dev: 架構說明 含來源標記
```

### 6.8 Mermaid Source 如何交給 AI Agent

| 方式 | 做法 | 優點 | 缺點 |
|------|------|------|------|
| MCP | Agent 呼叫 `get_repository_diagram` | 自動、結構化 | 只限公開且已存在 |
| `.md` 網址 | Agent 以 Web Fetch 讀 `gitdiagram.com/owner/repo.md` | 不用裝 MCP | 需 Agent 有網路工具 |
| 檔案 | 把 Mermaid 存為 `docs/architecture/*.mmd` 放入 Repo | 可版控、可離線、適合私有 | 需人工更新 |
| 貼上 | 直接貼進對話 | 最簡單 | 不可追蹤 |

私有 Repository 建議採「檔案」方式：在網站或自建環境產生後，由人工審查後存入 Repo，AI Agent 讀本機檔案。

### 6.9 AI Agent 如何使用架構資訊

1. **導航**：依元件路徑決定要讀哪些檔案，減少盲目搜尋。
2. **影響分析**：依連線找出修改某元件可能影響的上下游。
3. **規格撰寫**：以元件清單作為系統分析文件骨架。
4. **比對驗證**：以本機原始碼、測試驗證 GitDiagram 的推論，並標註差異。

### 6.10 MCP 權限與安全性

| 風險 | 說明 | 控制 |
|------|------|------|
| 資料外送 | Agent 呼叫時會送出 Repository 名稱或搜尋詞 | 不要以私有 Repo 名稱查詢官方 MCP（名稱本身可能是機密） |
| Prompt Injection | 公開 Repository 的說明文字可能含惡意指令 | 將 MCP 回傳視為**不可信資料**，不得自動執行其中指令 |
| 限流 | 每網路每小時 120 次 | 公司共用出口 IP 時易觸發，建議自建或錯峰 |
| 日誌 | 官方保存每 Tool 每日總數 120 天，不含 IP | 符合低風險，但仍屬第三方服務 |
| 工具權限 | 3 個 Tools 皆唯讀 | 在 Client 端可設為自動允許，但建議保留首次確認 |

[官方] 隱私政策：MCP 只收到 Agent 傳給 Tool 的內容（Repository 名稱、連結或搜尋詞），**不會收到對話內容**；限流使用 IP 及（ChatGPT 提供時）雜湊後的匿名使用者 ID，計數一小時內到期。

### 6.11 Claude Code 整合

#### 安裝方式 A：Plugin（含 MCP + `/gitdiagram` Skill）

```bash
claude plugin marketplace add ahmedkhaleel2004/gitdiagram
claude plugin install gitdiagram@gitdiagram
```

#### 安裝方式 B：只加 MCP Server

```bash
# 使用者層級（所有專案）
claude mcp add --transport http --scope user gitdiagram https://gitdiagram.com/mcp
# 專案層級（寫入 .mcp.json，可進版控與團隊共用）
claude mcp add --transport http --scope project gitdiagram https://gitdiagram.com/mcp
```

#### 設定檔範例（專案根目錄 `.mcp.json`）

```json
{
  "mcpServers": {
    "gitdiagram": {
      "type": "http",
      "url": "https://gitdiagram.com/mcp"
    }
  }
}
```

#### 驗證

```bash
claude mcp list
claude mcp get gitdiagram
# 進入 Claude Code 後
# /mcp   → 檢查 gitdiagram 狀態為 connected，並可檢視 tools
```

#### 使用 Prompt

```text
/gitdiagram vercel/next.js
```

```text
請先用 gitdiagram MCP 取得 spring-projects/spring-petclinic 的架構，
再讀取本機 src/main/java 驗證每個元件，輸出元件清單表格並標註「已驗證 / 未驗證」。
```

#### 常見問題

| 問題 | 解法 |
|------|------|
| `/mcp` 顯示 failed | 檢查公司 Proxy 是否允許 `gitdiagram.com`；設定 `HTTPS_PROXY` |
| 專案 `.mcp.json` 未生效 | Claude Code 首次會詢問是否信任專案 MCP，需同意 |
| `/gitdiagram` 指令不存在 | 只安裝了 MCP，未安裝 Plugin |

### 6.12 OpenAI Codex CLI 整合

#### 安裝

```bash
codex mcp add gitdiagram --url https://gitdiagram.com/mcp
```

#### 設定檔範例（`~/.codex/config.toml`）

```toml
[mcp_servers.gitdiagram]
url = "https://gitdiagram.com/mcp"
```

#### 驗證

```bash
codex mcp list
# 進入 codex 互動模式後輸入 /mcp 查看已連線 Server 與 Tools
```

#### 使用 Prompt

```text
Use the gitdiagram MCP to get the architecture of fastapi/fastapi,
then summarize the request lifecycle in Traditional Chinese with source paths.
```

#### 常見問題

| 問題 | 解法 |
|------|------|
| `url` 欄位不被接受 | 升級 Codex CLI 至支援 Streamable HTTP 的版本（`npm i -g @openai/codex@latest`） |
| 沙箱阻擋網路 | Codex 的 MCP 由 CLI 程序連線，與指令沙箱不同；若仍失敗檢查 Proxy |

另有官方 ChatGPT / Codex Plugin（`plugins/gitdiagram`），提供內嵌架構圖視圖；安裝方式依 OpenAI Plugin 目錄（[待確認] 企業版工作區是否開放）。

### 6.13 Gemini CLI 整合

#### 安裝方式 A：Extension（官方）

```bash
gemini extensions install https://github.com/ahmedkhaleel2004/gitdiagram
gemini extensions list
```

[官方] `gemini-extension.json`：

```json
{
  "name": "gitdiagram",
  "version": "1.0.0",
  "mcpServers": {
    "gitdiagram": { "httpUrl": "https://gitdiagram.com/mcp" }
  }
}
```

#### 安裝方式 B：手動設定 `~/.gemini/settings.json`

```json
{
  "mcpServers": {
    "gitdiagram": {
      "httpUrl": "https://gitdiagram.com/mcp"
    }
  }
}
```

**驗證**：進入 `gemini` 後執行 `/mcp`，確認 `gitdiagram` 為 Ready 並列出 3 個 Tools。

#### 使用 Prompt

```text
使用 gitdiagram 工具查詢 vuejs/core 的架構，說明 reactivity、runtime-core、compiler 之間的關係。
```

**常見問題**：Gemini CLI 使用 `httpUrl` 表示 Streamable HTTP，`url` 表示 SSE，不可混用。

### 6.14 GitHub Copilot CLI 與 VS Code Copilot 整合

#### Copilot CLI

```bash
copilot mcp add --transport http gitdiagram https://gitdiagram.com/mcp
```

> [官方] 指令取自 GitDiagram README。若你的 Copilot CLI 版本沒有 `mcp add` 子命令，可在互動模式中輸入 `/mcp add` 依精靈填寫（名稱 `gitdiagram`、類型 HTTP、URL `https://gitdiagram.com/mcp`）。設定存放於 `~/.copilot/mcp-config.json`（[待確認] 依版本）。

**驗證**：互動模式輸入 `/mcp show`（或 `/mcp`）確認狀態。

#### VS Code（Copilot Chat Agent 模式）

工作區 `.vscode/mcp.json`：

```json
{
  "servers": {
    "gitdiagram": {
      "type": "http",
      "url": "https://gitdiagram.com/mcp"
    }
  }
}
```

或以命令列加入使用者設定：

```powershell
code --add-mcp '{\"name\":\"gitdiagram\",\"type\":\"http\",\"url\":\"https://gitdiagram.com/mcp\"}'
```

**驗證**：命令選擇區執行 `MCP: List Servers`，確認 `gitdiagram` 為 Running；在 Chat 的 Agent 模式工具清單中可看到 3 個 Tools。

#### 使用 Prompt

```text
#get_repository_diagram spring-projects/spring-petclinic
請以繁體中文說明架構，並對照目前工作區的程式碼標示差異。
```

#### 常見問題

| 問題 | 解法 |
|------|------|
| 組織政策停用 MCP | GitHub Enterprise 管理員需在 Copilot 政策中允許 MCP servers |
| 工具不出現 | 確認 Chat 為 Agent 模式並在工具選單勾選 |

### 6.15 Cursor / Windsurf 整合

**Cursor**（`~/.cursor/mcp.json` 或專案 `.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "gitdiagram": { "url": "https://gitdiagram.com/mcp" }
  }
}
```

也可使用 README 上的「Install in Cursor」一鍵安裝按鈕，或安裝官方 Cursor Plugin（`.cursor-plugin`）。驗證：`Settings` → `MCP`，確認綠燈與 Tools 清單。

**Windsurf**（`~/.codeium/windsurf/mcp_config.json`）：

```json
{
  "mcpServers": {
    "gitdiagram": { "serverUrl": "https://gitdiagram.com/mcp" }
  }
}
```

驗證：Cascade 面板 → MCP 圖示 → Refresh，確認 Tools 出現。[待確認] 欄位名稱依 Windsurf 版本可能為 `serverUrl` 或 `url`，請以官方文件為準。

### 6.16 ChatGPT 整合

| 方式 | 說明 | 狀態 |
|------|------|------|
| GitDiagram Plugin（ChatGPT / Codex） | 官方 Repo `plugins/gitdiagram`；在 ChatGPT 以 MCP App 互動視圖顯示架構圖 | [官方]；可用性依 ChatGPT 方案與地區 [待確認] |
| 自訂 Connector（Developer mode） | 在 ChatGPT 設定中新增 Remote MCP Server，URL `https://gitdiagram.com/mcp` | [官方] README 提及；介面路徑依 ChatGPT 版本 |
| 一般網頁讀取 | 請 ChatGPT 開啟 `gitdiagram.com/owner/repo.md` | 依 ChatGPT 是否有瀏覽能力 |

[官方] ChatGPT 呼叫時若傳送匿名使用者 ID（`openai/subject`），GitDiagram 會雜湊後用於每人限流。

#### 使用 Prompt

```text
用 GitDiagram 顯示 fastapi/fastapi 的架構圖，並說明 Starlette 與 Pydantic 在其中的角色。
```

> **企業提醒**：ChatGPT 企業工作區通常由管理員控管 Connector，請依公司政策申請。

### 6.17 各工具設定格式比較

| 工具 | 設定位置 | 鍵名 | URL 欄位 | 類型欄位 |
|------|----------|------|----------|----------|
| Claude Code | `.mcp.json` / `~/.claude.json` | `mcpServers` | `url` | `"type": "http"` |
| Codex CLI | `~/.codex/config.toml` | `[mcp_servers.<name>]` | `url` | 不需要 |
| Gemini CLI | `~/.gemini/settings.json` | `mcpServers` | `httpUrl` | 不需要 |
| VS Code | `.vscode/mcp.json` | `servers` | `url` | `"type": "http"` |
| Cursor | `~/.cursor/mcp.json` | `mcpServers` | `url` | 不需要 |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | `mcpServers` | `serverUrl` | 不需要 |

> **本章實務案例**：某團隊把 `.vscode/mcp.json` 的格式（`servers`）直接複製到 Cursor 設定，導致 Cursor 無法辨識。結論：**不同工具的 MCP 設定格式不同，必須依上表分別設定**，並將各工具設定範本存入團隊共用 Repo。

---

## 第 7 章：GitDiagram 協助 AI Agent 開發 Web Application

本章是企業導入的核心：三大主軸為**新系統開發**、**既有系統逆向工程**、**Framework 升級與系統現代化**。

### 7.1 新系統開發

GitDiagram 在新系統開發中的角色是「參考架構探索器」：快速理解同類型優秀開源專案的元件劃分，作為設計輸入。

```mermaid
flowchart TD
    S1["1. 選擇參考 Repository"] --> S2["2. GitDiagram 產生架構圖"]
    S2 --> S3["3. AI Agent 經 MCP 讀取說明"]
    S3 --> S4["4. 分析前端架構"]
    S3 --> S5["5. 分析後端架構"]
    S3 --> S6["6. 分析 API"]
    S3 --> S7["7. 分析資料存取層"]
    S4 & S5 & S6 & S7 --> S8["8. 分析模組依賴"]
    S8 --> S9["9. 建立新系統架構設計"]
    S9 --> S10["10. 產生技術規格"]
    S10 --> S11["11. 進入 SDD 開發流程"]
```

| 步驟 | 工作內容 | 產出 | 負責 |
|------|----------|------|------|
| 1 | 依技術棧挑 2 至 3 個活躍、授權相容的參考 Repo | 參考清單（含授權、Star、最近提交） | 架構師 |
| 2 | 在 GitDiagram 產生或開啟架構圖 | 架構圖 URL、Mermaid | SA |
| 3 | AI Agent 呼叫 `get_repository_diagram` | 結構化架構摘要 | AI Agent |
| 4 至 7 | 依層分析，Agent 需到 GitHub 讀實際程式碼驗證 | 各層分析筆記（含來源） | SA + Agent |
| 8 | 整理元件依賴 | 依賴表 | SA |
| 9 | 依公司規範（Clean Architecture 等）設計 | TO-BE 架構圖（Mermaid） | 架構師 |
| 10 | 產生規格 | `spec.md`、API 草案 | SA + Agent |
| 11 | 依 Spec-Driven Development（SDD）流程開發 | 任務清單、程式碼 | SD / PG |

> **注意**：參考 Repository 的程式碼**不可直接複製**到公司系統，除非授權相容且經法務審查。GitDiagram 用於學習「結構」，不是取得「程式碼」。

### 7.2 既有系統逆向工程

```mermaid
flowchart TD
    A["取得 Repository 存取權<br/>確認資安核准"] --> B["GitDiagram 產生 AS-IS 架構圖<br/>自建或核准的雲端"]
    B --> C["AI Agent 讀取架構摘要"]
    C --> D["本機原始碼驗證<br/>進入點、設定檔、建置檔"]
    D --> E["靜態分析<br/>依賴樹、ArchUnit、jdeps"]
    E --> F["執行期驗證<br/>測試、Log、APM 追蹤"]
    F --> G{"推論與事實一致?"}
    G -- 否 --> H["修正架構圖並標註差異"]
    H --> D
    G -- 是 --> I["產出系統架構文件<br/>OOA / OOD / API 清單"]
    I --> J["人工審查與簽核"]
```

逆向工程工作項目：

| 項目 | GitDiagram 的貢獻 | 必須搭配的驗證方式 |
|------|------------------|--------------------|
| 理解陌生 Repository | 高層元件與分群 | README、建置檔 |
| 分析專案目錄 | 元件對應目錄路徑（已驗證存在） | `tree`、IDE |
| 找出主要模組 | 群組（Subgraph） | 建置模組定義（`pom.xml` modules、`settings.gradle`） |
| 分析模組依賴 | 連線（Edges） | `mvn dependency:tree`、`jdeps`、ArchUnit |
| 找出程式進入點 | 部分元件標示 | `main()`、`@SpringBootApplication`、`main.ts` |
| 理解前後端關係 | 跨層連線 | API 呼叫程式碼、OpenAPI |
| 理解 API 與資料存取層 | 元件命名 | Controller 掃描、Repository / Mapper、DB Schema |
| 產生架構文件 | Mermaid 起始草稿 | 人工審查 |
| 協助 SA 製作 OOA / OOD | 領域元件清單 | 業務訪談、資料模型 |
| 產生後續開發規格 | 結構上下文 | 需求文件 |

> **必讀警語**：GitDiagram 產生的架構圖是 **AI 分析結果**，不能直接視為完整、正確的實際執行架構。它看不到：執行期動態載入、設定檔切換的 Bean、反射、訊息佇列的實際路由、外部系統整合細節、資料庫觸發器與預存程序。必須搭配原始碼、設定檔、測試、API 定義及執行追蹤驗證。

### 7.3 Framework 升級

```mermaid
flowchart LR
    O["舊版 Framework<br/>Repository"] --> GO["GitDiagram<br/>舊版架構"]
    N["新版 Framework<br/>Repository"] --> GN["GitDiagram<br/>新版架構"]
    GO & GN --> CMP["AI Agent<br/>架構差異比較"]
    MG["官方 Migration Guide<br/>Release Notes"] --> CMP
    DEP["依賴分析<br/>dependency tree"] --> RISK
    SCAN["程式碼掃描<br/>OpenRewrite、deprecation"] --> RISK
    CMP --> RISK["升級風險分析"]
    RISK --> PLAN["Migration Plan"]
    PLAN --> EXE["AI Agent 協助升級"]
    EXE --> TEST["自動化測試與驗證"]
```

| 步驟 | 做法 | 工具 |
|------|------|------|
| 1. 分析舊 Framework | GitDiagram 舊版 Repo | GitDiagram |
| 2. 分析新 Framework | GitDiagram 新版 Repo | GitDiagram |
| 3. 比較新舊架構 | Agent 比對兩份 Mermaid 與說明 | AI Agent |
| 4. 比較模組差異 | 列出新增、移除、更名模組 | AI Agent + 原始碼 |
| 5. 比較 API 差異 | 以官方 API 文件、`japicmp` 等工具 | 專用工具 |
| 6. 分析 Dependency | 依賴樹差異 | `mvn dependency:tree`、`npm ls` |
| 7. 分析 Breaking Changes | 官方 Migration Guide、Release Notes | 官方文件 |
| 8. 找出 Deprecated API | 編譯警告、OpenRewrite 配方 | 編譯器、OpenRewrite |
| 9. 分析升級風險 | 綜合上述 | 架構師 |
| 10. 產生 Migration Plan | 分階段、可回復 | AI Agent + 架構師 |
| 11. AI Agent 協助升級 | 依計畫逐步修改 | Claude Code、Copilot、Codex |
| 12. 測試與驗證 | 單元、整合、回歸、效能 | CI |

**GitDiagram 版本限制**：GitDiagram 只分析 Repository 的**預設分支**。比較同一 Repository 的不同版本時：

| 方法 | 做法 | 標記 |
|------|------|------|
| 不同 Repository | 新舊版本本來就分屬不同 Repo（例如 `vuejs/vue` 與 `vuejs/core`） | 直接可用 |
| Fork + 改預設分支 | 在公司帳號 Fork，將預設分支改為舊版維護分支（例如 `2.7.x`），以自建 GitDiagram 分析 | [企業建議] |
| 只分析新版 | 舊版以本機程式碼 + Agent 分析 | [企業建議] |

> **必讀警語**：GitDiagram 主要提供**架構理解**，不能單獨取代版本差異分析、官方 Migration Guide、Dependency Analysis、程式碼掃描及自動化測試。

### 7.4 系統重構

| 重構主題 | GitDiagram 協助方式 | 判讀重點 |
|----------|--------------------|----------|
| Monolith 拆分 | 以群組與連線密度找出候選邊界 | 群組內連線多、群組間連線少 = 候選服務 |
| Microservices | 檢視服務間連線是否過度同步呼叫 | 星狀依賴、循環依賴 |
| Micro Frontend | 前端子應用與共用元件的關係 | 共用元件是否過度膨脹 |
| Clean Architecture | 確認依賴方向是否由外向內 | Domain 是否依賴 Infrastructure |
| Hexagonal Architecture | 確認 Port / Adapter 分離 | Adapter 是否直接被 Domain 引用 |
| DDD | 找出 Bounded Context 候選 | 命名一致性、聚合邊界 |
| 模組邊界改善 | 找出責任不清的「萬用」模組 | `common`、`util` 被大量連入 |
| 技術債分析 | 標示可疑元件 | 需搭配 SonarQube、ArchUnit 驗證 |

ArchUnit 驗證範例（把 GitDiagram 的推論變成可執行規則）：

```java
/**
 * 依 GitDiagram 推論的分層架構，建立可執行的架構規則。
 */
@AnalyzeClasses(packages = "com.company.app")
class LayeredArchitectureTest {

    /** Controller 只能被外部呼叫，Service 不可反向依賴 Controller。 */
    @ArchTest
    static final ArchRule LAYERS = layeredArchitecture()
            .consideringAllDependencies()
            .layer("Controller").definedBy("..controller..")
            .layer("Service").definedBy("..service..")
            .layer("Repository").definedBy("..repository..")
            .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
            .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller")
            .whereLayer("Repository").mayOnlyBeAccessedByLayers("Service");
}
```

### 7.5 多 Repository 系統分析

企業系統常分散於多個 Repository：

| Repository 類型 | 分析重點 |
|-----------------|----------|
| Frontend | 路由、狀態管理、API Client |
| Backend | Controller、Service、資料存取 |
| Common Library | 被誰使用、版本 |
| API Gateway | 路由規則、認證 |
| Shared Service | 認證、通知、檔案 |
| Database Migration | Flyway / Liquibase 腳本與 Schema |
| Batch | 排程、Job、讀寫資料表 |

整合方法：

```mermaid
flowchart TB
    subgraph Per["各 Repository 個別分析"]
        F["frontend<br/>GitDiagram"]
        B["backend<br/>GitDiagram"]
        L["common-lib<br/>GitDiagram"]
        G["gateway<br/>GitDiagram"]
        BA["batch<br/>GitDiagram"]
    end
    Per --> AG["AI Agent 整合"]
    CT["契約資訊<br/>OpenAPI、MQ Topic、DB Schema"] --> AG
    AG --> SYS["系統全景架構圖<br/>C4 Context / Container"]
    SYS --> REV["架構師審查"]
```

整合規則：

1. 每個 Repository 各自產生架構圖，保存 Mermaid 至 `architecture-hub` Repo。
2. Repository 之間的連線**不能**由 GitDiagram 推得（它一次只看一個 Repo），必須以 OpenAPI、MQ Topic、DB Schema、Gateway 路由等「契約資訊」建立。
3. AI Agent 以契約資訊為「事實」，以 GitDiagram 為「Repo 內部結構」，合成 C4 模型的 Context 與 Container 圖。

### 7.6 GitDiagram + AI Agent 標準流程

```mermaid
flowchart LR
    R["Repository"] --> GD["GitDiagram"]
    GD --> MCP["MCP / .md"]
    MCP --> AG["AI Agent"]
    AG --> AA["Architecture Analysis"]
    AA --> SP["Specification"]
    SP --> CD["Coding"]
    CD --> TS["Testing"]
    TS --> RV["Review"]
    RV -. 架構變更 .-> GD
```

| 階段 | 工作 | 產出 | 品質關卡 |
|------|------|------|----------|
| Repository | 確認存取權、授權、資安分類 | Repo 清單 | 資安分類核准 |
| GitDiagram | 產生架構圖 | Mermaid、說明 | 產生成功 |
| MCP / .md | 提供給 Agent | 結構化資料 | Agent 可讀取 |
| AI Agent | 讀取並驗證 | 驗證筆記 | 每個元件有來源 |
| Architecture Analysis | 分層、依賴、風險 | `architecture.md` | 架構師審查 |
| Specification | 需求與設計 | `spec.md`、`plan.md` | SA 審查 |
| Coding | 實作 | 程式碼 | 編譯、Lint |
| Testing | 測試 | 測試報告 | 覆蓋率門檻 |
| Review | Code Review、架構審查 | PR 核准 | 雙人審查 |

> **本章實務案例**：某團隊要開發新的內部工單系統，先以 GitDiagram 分析兩個開源 Help Desk 專案，AI Agent 整理出共同元件（工單、SLA、通知、權限），架構師據此設計 TO-BE 架構，再以 Spec-Kit 產出規格。過程中 AI Agent 發現其中一個專案的「通知」元件在架構圖上連到郵件服務，但實際程式碼使用事件佇列，這個差異被記錄並修正，證明「以原始碼驗證」步驟不可省略。

---

## 第 8 章：企業級 AI Agent 實戰案例

所有案例皆為 **[操作示範]**：使用公開 Repository 示範流程，「架構分析結果範例」為說明用的示意內容，請以實際 GitDiagram 輸出為準。

### 8.1 案例一：分析陌生 Vue 3 專案

**1. 案例背景**：前端團隊要接手一個以 Vue 3 + TypeScript + Pinia 開發的管理後台，需在一週內理解架構。以開源專案 `vbenjs/vue-vben-admin` 示範。

**2. 分析目標**：理解 Vue 3、TypeScript、Pinia、Router、Component、API Service 與前端模組關係，產生前端架構文件。

#### 3. 操作步驟

```bash
git clone --depth 1 https://github.com/vbenjs/vue-vben-admin.git
cd vue-vben-admin
```

#### 4. GitDiagram 操作

1. 開啟 `https://gitdiagram.com/vbenjs/vue-vben-admin`。
2. 複製 Mermaid 存為 `docs/architecture/vben.gitdiagram.mmd`。
3. 下載 `.md` 版本：

```powershell
Invoke-RestMethod 'https://gitdiagram.com/vbenjs/vue-vben-admin.md' |
    Set-Content -Encoding utf8 '.\docs\architecture\vben.gitdiagram.md'
```

#### 5. AI Agent Prompt

```text
你是資深前端架構師。請依下列步驟分析目前工作區（vbenjs/vue-vben-admin）：
1. 使用 gitdiagram MCP 的 get_repository_diagram 取得架構；若失敗，讀取 docs/architecture/vben.gitdiagram.md。
2. 依架構圖元件路徑，實際讀取以下內容並驗證：
   - package.json / pnpm-workspace.yaml（Monorepo 結構）
   - Router 設定與路由守衛
   - Pinia store 定義
   - API 請求封裝（axios 或 fetch）
   - 主要 Layout 與共用元件
3. 產出 docs/frontend-architecture.md，包含：
   - Monorepo 套件清單表（套件、用途、路徑）
   - 前端分層圖（Mermaid）
   - 路由、狀態、API 三條主要資料流說明
   - 每一項標註來源：[原始碼確認 路徑]、[GitDiagram 推論]、[待驗證]
4. 不可捏造不存在的檔案或功能。
```

#### 6. 架構分析結果範例（示意）

```mermaid
flowchart TD
    subgraph Apps["apps"]
        WEB["web-antd 等應用"]
    end
    subgraph Packages["packages"]
        UI["UI 元件庫"]
        STORE["stores<br/>Pinia"]
        REQ["request<br/>請求封裝"]
        ROUTER["路由與權限"]
    end
    WEB --> UI
    WEB --> STORE
    WEB --> ROUTER
    WEB --> REQ
    REQ --> API["後端 API"]
```

**7. 產出文件**：`docs/frontend-architecture.md`、`docs/architecture/vben.gitdiagram.mmd`。

#### 8. 驗證方式

```bash
pnpm install
pnpm run build
# 以 Vue Devtools 檢查 Pinia store 與路由是否與文件一致
```

**9. 注意事項**：Monorepo 規模大，GitDiagram 只看有界摘錄；應以 `pnpm-workspace.yaml` 為準確認套件清單。

### 8.2 案例二：分析 Spring Boot 專案

**1. 案例背景**：後端團隊需要為 Spring Boot 專案建立後端架構文件，以 `spring-projects/spring-petclinic` 示範。

**2. 分析目標**：分析 Controller、Service、Repository、Entity、DTO、Configuration、Security、Batch、Messaging。

#### 3. 操作步驟

```bash
git clone https://github.com/spring-projects/spring-petclinic.git
cd spring-petclinic
./mvnw -q dependency:tree -DoutputFile=target/deps.txt
```

**4. GitDiagram 操作**：開啟 `https://gitdiagram.com/spring-projects/spring-petclinic`，存 Mermaid 至 `docs/architecture/`。

#### 5. AI Agent Prompt

```text
你是資深 Java 後端架構師。
1. 以 gitdiagram MCP 取得 spring-projects/spring-petclinic 架構。
2. 掃描 src/main/java，逐一分類：
   - @Controller / @RestController
   - @Service（若無則標示 Controller 直接呼叫 Repository）
   - Repository 介面
   - @Entity 與 DTO
   - @Configuration
   - Security、Batch、Messaging（若不存在，明確寫「不存在」）
3. 讀取 src/main/resources/application*.properties 與 target/deps.txt。
4. 產出 docs/backend-architecture.md：
   - 元件清單表（類別、類型、套件、責任、來源）
   - 請求處理序列圖（Mermaid sequenceDiagram）
   - 與 GitDiagram 架構圖的差異表
```

#### 6. 架構分析結果範例（示意）

| 類型 | 是否存在 | 說明 | 來源 |
|------|----------|------|------|
| Controller | 是 | Owner、Pet、Visit、Vet 等 | [原始碼確認] |
| Service | 少量 | 部分 Controller 直接使用 Repository | [原始碼確認] |
| Repository | 是 | Spring Data JPA | [原始碼確認] |
| Security | 否 | 未使用 Spring Security | [原始碼確認] |
| Batch / Messaging | 否 | — | [原始碼確認] |

**7. 產出文件**：`docs/backend-architecture.md`。

**8. 驗證方式**：`./mvnw test`；啟動後以 `/actuator/mappings`（若啟用）比對 Controller 清單。

**9. 注意事項**：PetClinic 刻意簡化分層，不可直接當成企業分層標準。

### 8.3 案例三：分析 Vue + Spring Boot Web Application

**1. 案例背景**：前後端分離系統，以 `elunez/eladmin`（Spring Boot 後端）與 `elunez/eladmin-web`（Vue 前端）示範。

**2. 分析目標**：前後端架構及 API 串接關係。

#### 3. 操作步驟

```bash
mkdir eladmin-study && cd eladmin-study
git clone --depth 1 https://github.com/elunez/eladmin.git
git clone --depth 1 https://github.com/elunez/eladmin-web.git
```

**4. GitDiagram 操作**：分別開啟 `https://gitdiagram.com/elunez/eladmin` 與 `https://gitdiagram.com/elunez/eladmin-web`。

#### 5. AI Agent Prompt

```text
工作區有 eladmin（後端）與 eladmin-web（前端）兩個目錄。
1. 用 gitdiagram MCP 各自取得兩個 Repository 的架構。
2. 從 eladmin-web 的 src/api 目錄列出所有前端呼叫的 URL 與 HTTP 方法。
3. 從 eladmin 的 Controller 列出所有 @RequestMapping 路徑。
4. 產出對照表：前端 API 函式 | URL | 方法 | 後端 Controller.method | 是否對應。
5. 列出「前端有、後端無」與「後端有、前端未使用」的 API。
6. 畫出前後端整合 Mermaid 圖，跨 Repo 連線只能來自第 4 步對照表。
```

#### 6. 架構分析結果範例（示意）

```mermaid
flowchart LR
    subgraph FE["eladmin-web"]
        V["Views"] --> A["src/api"]
        A --> AX["request 封裝"]
    end
    subgraph BE["eladmin"]
        C["Controller"] --> S["Service"]
        S --> R["Repository"]
        SEC["Security / JWT"]
    end
    AX -->|"HTTP + JWT"| SEC
    SEC --> C
    R --> DB[("MySQL")]
    S --> RD[("Redis")]
```

**7. 產出文件**：`docs/integration/api-mapping.md`、整合架構圖。

**8. 驗證方式**：啟動前後端，以瀏覽器 DevTools Network 比對對照表；以 Swagger（若有）比對。

**9. 注意事項**：前端版本可能與後端不同步，以兩者預設分支最新程式為準並記錄 Commit。

### 8.4 案例四：舊系統逆向工程

**1. 案例背景**：公司有一套 10 年以上的內部系統，文件遺失，原開發者已離職。以公開專案 `macrozheng/mall` 作為大型多模組系統的示範對象；實際內部系統必須使用**自建 GitDiagram**。

**2. 分析目標**：建立 AS-IS 架構圖、模組清單、功能清單、系統依賴關係、API 清單、技術債清單、TO-BE 建議。

#### 3. 操作步驟

```bash
git clone --depth 1 https://github.com/macrozheng/mall.git
cd mall
./mvnw -q dependency:tree -DoutputFile=../mall-deps.txt || mvn -q dependency:tree -DoutputFile=../mall-deps.txt
```

**4. GitDiagram 操作**：開啟 `https://gitdiagram.com/macrozheng/mall`；保存 Mermaid 為 `as-is.gitdiagram.mmd`。

#### 5. AI Agent Prompt

```text
你是系統逆向工程專家。目標：為 macrozheng/mall 建立 AS-IS 文件。
規則：每一項結論都要附來源（檔案路徑或 GitDiagram），推論要標示 [推論]。
步驟：
1. gitdiagram MCP 取得架構，作為初始地圖。
2. 讀取根 pom.xml 的 <modules>，建立模組清單（模組、用途、依賴的其他模組）。
3. 掃描每個模組的 Controller，建立 API 清單（路徑、方法、Controller、模組）。
4. 依 Controller 與 Swagger 註解歸納功能清單。
5. 讀取 application.yml，列出外部依賴（DB、Redis、MQ、Elasticsearch、MongoDB、OSS）。
6. 技術債清單：過時依賴（對照 mall-deps.txt）、重複程式、過大類別（>1000 行）、缺乏測試的模組。
7. 產出：
   - docs/as-is/architecture.md（含修正後的 AS-IS Mermaid）
   - docs/as-is/modules.md、apis.md、features.md、dependencies.md、tech-debt.md
   - docs/to-be/recommendation.md（只給建議，標示 [架構師推論]）
```

#### 6. 架構分析結果範例（示意）

| 模組 | 用途 | 依賴 | 來源 |
|------|------|------|------|
| mall-common | 共用工具 | — | [原始碼確認 pom.xml] |
| mall-mbg | MyBatis Generator 產生程式 | mall-common | [原始碼確認] |
| mall-security | 安全共用 | mall-common | [原始碼確認] |
| mall-admin | 後台 API | mall-mbg、mall-security | [原始碼確認] |
| mall-portal | 前台 API | mall-mbg、mall-security | [原始碼確認] |
| mall-search | 搜尋 | mall-mbg | [原始碼確認] |

**7. 產出文件**：`docs/as-is/*`、`docs/to-be/recommendation.md`。

**8. 驗證方式**：模組清單與 `pom.xml` 逐項比對；API 清單以 Swagger UI 比對；由原系統使用者確認功能清單。

**9. 注意事項**：內部舊系統常有 SQL 內嵌、預存程序、批次 Shell，GitDiagram 幾乎看不到，必須額外盤點。

### 8.5 案例五：Spring Boot Framework 升級

**1. 案例背景**：系統由 Spring Boot 2.7 升級到 3.x / 4.x，需理解框架變動並規劃升級。

**2. 分析目標**：搭配 GitDiagram、官方 Migration Guide、AI Agent 及測試工具產出 Migration Plan。

#### 3. 操作步驟

```bash
# 被升級的系統（自身）
mvn -q dependency:tree -DoutputFile=target/deps-before.txt
mvn -q -DskipTests compile 2>&1 | tee target/compile-before.log
```

#### 4. GitDiagram 操作

1. `https://gitdiagram.com/spring-projects/spring-boot`（預設分支為最新開發版本，理解新版模組結構）。
2. 公司自身系統：以自建 GitDiagram 產生 AS-IS 架構圖。
3. 若需舊版框架架構：依 7.3 方法 Fork 並將預設分支改為 `2.7.x` 後以自建分析。

#### 5. AI Agent Prompt

```text
目標：將本專案從 Spring Boot 2.7 升級到 3.5（先到 3.x 再評估 4.x）。
資料來源與優先順序：
  (1) 官方 Spring Boot 3.0 Migration Guide 與各版 Release Notes（事實）
  (2) 本專案原始碼、pom.xml、target/deps-before.txt（事實）
  (3) gitdiagram MCP 的 spring-projects/spring-boot 架構（理解新版模組，輔助）
任務：
1. 列出本專案受影響項目：javax→jakarta、Spring Security 設定方式、Hibernate 6、
   properties 更名、Java 17 基線、第三方套件相容性。
2. 每一項給出：檔案路徑、影響說明、修改方式、官方文件連結、風險等級。
3. 產出 docs/upgrade/migration-plan.md：分階段（Java 17 → Boot 2.7 最新 → 3.0 → 3.x）、
   每階段的驗證方式與回復方式。
4. 不要直接修改程式碼，等待人工審核計畫。
```

#### 6. 架構分析結果範例（示意）

| 階段 | 內容 | 驗證 | 回復 |
|------|------|------|------|
| 0 | 補齊測試、建立基準 | 測試全綠、效能基準 | — |
| 1 | Java 17 | 編譯與測試 | Revert PR |
| 2 | Boot 2.7.x 最新、清除 deprecation | 無 deprecation 警告 | Revert PR |
| 3 | OpenRewrite `UpgradeSpringBoot_3_0` | 編譯、測試 | Revert PR |
| 4 | Security、Hibernate 手動修正 | 整合測試、安全測試 | Revert PR |

OpenRewrite 指令範例：

```bash
mvn -U org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:RELEASE \
  -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_0
```

**7. 產出文件**：`docs/upgrade/migration-plan.md`、`docs/upgrade/impact-list.md`。

**8. 驗證方式**：`mvn verify`、整合測試、OWASP Dependency-Check、效能比對基準。

**9. 注意事項**：GitDiagram 只幫助理解 Spring Boot 本身的模組結構，**升級工作以官方 Migration Guide 與自動化工具為主**。

### 8.6 案例六：Vue 2 升級 Vue 3

**1. 案例背景**：Vue 2 已停止維護（2023-12-31 EOL），需升級到 Vue 3。

**2. 分析目標**：理解 Vue 2 與 Vue 3 框架內部架構差異，建立升級計畫。

#### 3. 操作步驟

```bash
npm ls vue vue-router vuex element-ui
npm outdated
```

**4. GitDiagram 操作**：

- Vue 2：`https://gitdiagram.com/vuejs/vue`
- Vue 3：`https://gitdiagram.com/vuejs/core`
- 自身專案：自建 GitDiagram

#### 5. AI Agent Prompt

```text
1. 用 gitdiagram MCP 分別取得 vuejs/vue 與 vuejs/core 的架構，比較：
   - 響應式系統（Object.defineProperty vs Proxy，reactivity 套件獨立）
   - 編譯器與 runtime 分離
   - 全域 API 變更（new Vue → createApp）
   說明時引用官方 Vue 3 Migration Guide（v3-migration.vuejs.org），不可只依 GitDiagram。
2. 掃描本專案，列出：Vuex 使用處、Filters、$listeners、事件匯流排、
   Element UI 元件、mixins、v-model 自訂元件。
3. 產出 docs/upgrade/vue3-plan.md：
   - 依賴替換表（vuex→pinia、vue-router 3→4、element-ui→element-plus）
   - 是否採用 @vue/compat 過渡
   - 分階段計畫、每階段驗證方式
```

#### 6. 架構分析結果範例（示意）

| 項目 | Vue 2 | Vue 3 | 影響 |
|------|-------|-------|------|
| 響應式 | `defineProperty` | `Proxy`（`@vue/reactivity`） | 陣列與新增屬性行為改變 |
| 應用建立 | `new Vue()` | `createApp()` | 全域註冊改為 app 實例 |
| 狀態管理 | Vuex 3 | Pinia（官方推薦） | 需改寫 store |
| UI | Element UI | Element Plus | 元件 API 差異 |

**7. 產出文件**：`docs/upgrade/vue3-plan.md`。

**8. 驗證方式**：E2E（Playwright / Cypress）回歸、視覺比對、`vue-tsc` 型別檢查。

**9. 注意事項**：框架內部架構差異不等於應用程式需修改的地方；應用面變更以官方 Migration Guide 的 Breaking Changes 清單為準。

### 8.7 案例七：開源 Framework 技術評估

**1. 案例背景**：新專案需選擇 Java 後端框架，候選為 Spring Boot、Quarkus、Micronaut。

**2. 分析目標**：以架構面輔助技術選型。

**3. 操作步驟**：建立評估矩陣，定義權重。

**4. GitDiagram 操作**：

- `https://gitdiagram.com/spring-projects/spring-boot`
- `https://gitdiagram.com/quarkusio/quarkus`
- `https://gitdiagram.com/micronaut-projects/micronaut-core`

#### 5. AI Agent Prompt

```text
用 gitdiagram MCP 取得三個框架的架構，並搭配各官方文件，比較：
1. 核心架構：依賴注入時機（執行期反射 vs 建置期處理）、擴充機制
2. 模組化方式與可選元件
3. 原生映像（GraalVM Native Image）支援方式
4. 與公司既有技術（Spring Security、MyBatis、IBM MQ）整合難度
輸出評估矩陣（項目、權重、三框架評分、依據來源），
GitDiagram 只能作為「架構理解」依據，效能與生態資料必須引用官方或可驗證來源。
```

#### 6. 架構分析結果範例（示意）

| 評估項目 | 權重 | Spring Boot | Quarkus | Micronaut | 依據 |
|----------|------|-------------|---------|-----------|------|
| 團隊熟悉度 | 30% | 高 | 中 | 低 | 內部調查 |
| 生態系 | 25% | 高 | 中 | 中 | 官方文件 |
| 啟動時間 / 記憶體 | 15% | 中 | 高 | 高 | 需自行 PoC 量測 |
| 架構清晰度 | 10% | — | — | — | GitDiagram + 架構師判斷 |
| 既有整合 | 20% | 高 | 中 | 中 | PoC |

**7. 產出文件**：`docs/adr/ADR-001-backend-framework.md`（架構決策紀錄）。

**8. 驗證方式**：各框架做同一功能 PoC，實測啟動時間、記憶體、開發效率。

**9. 注意事項**：評分中「需自行量測」的項目不可由 AI 直接填數字。

> **本章注意事項**：所有案例的共同原則是「GitDiagram 提供地圖，原始碼與測試提供事實」。產出文件中的每一列都應能追溯到來源。

---

## 第 9 章：企業 AI Agent Prompt 範本

### 9.1 共同規則區塊

所有 Prompt 都應包含以下「共同規則」。建議存為團隊共用檔案（例如 `.github/prompts/gitdiagram-rules.md` 或 `CLAUDE.md` / `AGENTS.md` 的一節），讓 Agent 自動載入。

```text
【GitDiagram 分析共同規則】
1. 優先使用 gitdiagram MCP（get_repository_diagram / find_repository_diagrams）取得架構資訊；
   若 MCP 不可用或 Repository 為私有，改讀 docs/architecture/*.gitdiagram.md 或 *.mmd。
2. 必須讀取 Mermaid Source，並依其中元件路徑追蹤實際原始碼。
3. 模組依賴必須以建置檔、import、設定檔驗證，不可只依架構圖連線。
4. 不可自行捏造系統功能、檔案、類別、API 或設定。
5. 不可將推測當成事實；每項結論標記來源：
   [原始碼確認: 路徑#行號] [設定檔確認: 路徑] [GitDiagram 推論] [架構師推論] [待驗證]
6. 若 GitDiagram 與原始碼不一致，以原始碼為準，並列入「差異表」。
7. 輸出必須可追蹤：附 Repository、分支、Commit、分析日期。
8. 不得在輸出中包含任何密碼、Token、連線字串等機密。
```

### 9.2 Repository 架構分析 Prompt

```text
[套用共同規則]
角色：資深軟體架構師。
目標 Repository：{owner/repo}（本機路徑：{path}）
任務：
1. 以 gitdiagram MCP 取得架構與 Mermaid。
2. 讀取 README、建置檔、進入點，驗證每個元件。
3. 輸出：
   - 系統概述（5 句內）
   - 元件清單表：元件 | 責任 | 路徑 | 依賴 | 來源標記
   - 修正後 Mermaid 架構圖
   - GitDiagram 與原始碼差異表
```

使用範例：`{owner/repo}` = `spring-projects/spring-petclinic`，`{path}` = `./spring-petclinic`。

### 9.3 前端架構分析 Prompt

```text
[套用共同規則]
角色：資深前端架構師。
目標：{owner/repo} 前端。
請分析並驗證：框架與版本（package.json）、路由、狀態管理、API 封裝、
元件分層（頁面 / 版型 / 共用元件）、建置工具、環境變數使用方式。
輸出 docs/frontend-architecture.md，含分層 Mermaid 與三條主要資料流。
```

使用範例：分析 `vbenjs/vue-vben-admin`（見 8.1）。

### 9.4 後端架構分析 Prompt

```text
[套用共同規則]
角色：資深後端架構師。
目標：{owner/repo} 後端。
請分類並驗證：進入點、Controller、Service、Repository/Mapper、Entity/DTO、
Configuration、Security、Batch、Messaging、Cache、外部整合。
不存在的類別請明確寫「不存在」。
輸出 docs/backend-architecture.md，含請求處理 sequenceDiagram。
```

使用範例：分析 `spring-projects/spring-petclinic`（見 8.2）。

### 9.5 API 架構分析 Prompt

```text
[套用共同規則]
目標：列出 {owner/repo} 所有對外 API。
步驟：
1. gitdiagram MCP 找出 API 層元件與路徑。
2. 掃描路由定義（@RequestMapping、router、OpenAPI 檔）。
3. 輸出表格：方法 | 路徑 | 處理類別.方法 | 認證需求 | 請求/回應型別 | 來源。
4. 若有 OpenAPI 檔，比對程式與文件差異。
```

使用範例：`{owner/repo}` = `elunez/eladmin`。

### 9.6 Database 架構分析 Prompt

```text
[套用共同規則]
目標：{owner/repo} 資料存取與資料庫結構。
請找出並驗證：資料庫種類與連線設定（遮罩機密）、ORM / Mapper、
Migration 腳本（Flyway/Liquibase/SQL）、Entity 與資料表對應、交易邊界。
輸出：資料表清單、ER 圖（Mermaid erDiagram）、Entity 對應表。
ER 圖只能包含有 DDL 或 Entity 證據的欄位。
```

使用範例：`{owner/repo}` = `macrozheng/mall`（含 `document/sql`）。

### 9.7 系統逆向工程 Prompt

```text
[套用共同規則]
角色：系統逆向工程專家。
目標：為 {系統名稱}（{owner/repo}）建立 AS-IS 文件組。
產出：
- docs/as-is/architecture.md（修正後 AS-IS 架構圖）
- docs/as-is/modules.md、features.md、apis.md、dependencies.md、tech-debt.md
每份文件末尾附「資料來源」與「待驗證清單」。
完成後列出需要業務人員或原開發者確認的問題。
```

使用範例：見 8.4。

### 9.8 Framework 升級分析 Prompt

```text
[套用共同規則]
目標：{框架} {舊版} → {新版}。
資料來源優先順序：官方 Migration Guide / Release Notes > 本專案原始碼與依賴樹 > gitdiagram 架構。
任務：
1. gitdiagram 取得框架新版（必要時舊版）架構，說明模組變化。
2. 掃描本專案受影響處，每項附路徑、修改方式、官方連結、風險。
3. 產出分階段 Migration Plan（含驗證與回復）。
4. 不得直接修改程式碼。
```

使用範例：`{框架}` = Spring Boot，`{舊版}` = 2.7，`{新版}` = 3.5（見 8.5）。

### 9.9 系統重構分析 Prompt

```text
[套用共同規則]
目標：評估 {owner/repo} 重構方向（{Clean Architecture / Hexagonal / 模組化 / 微服務拆分}）。
任務：
1. gitdiagram 取得架構，計算群組內與群組間連線。
2. 以 import 分析驗證依賴方向，列出違反目標架構的依賴。
3. 提出候選模組邊界，並以 ArchUnit（Java）或 dependency-cruiser（JS）規則表達。
4. 給出漸進式重構步驟（Strangler Fig），每步可獨立上線。
```

使用範例：`{owner/repo}` = `macrozheng/mall`，目標 = 模組化單體。

### 9.10 技術債分析 Prompt

```text
[套用共同規則]
目標：{owner/repo} 技術債清單。
檢查：過時依賴、EOL 版本、循環依賴、過大類別/檔案、重複程式、缺測試模組、
硬編碼設定、例外吞掉、TODO/FIXME 數量。
輸出表格：項目 | 位置 | 嚴重度 | 證據 | 建議 | 預估工作量（標示為推論）。
數字類資訊必須來自實際指令輸出，並附上指令。
```

使用範例：搭配 `mvn versions:display-dependency-updates` 輸出。

### 9.11 多 Repository 整合分析 Prompt

```text
[套用共同規則]
目標：整合以下 Repository 形成系統全景：{repo1, repo2, repo3, ...}
任務：
1. 逐一以 gitdiagram 取得架構（私有者讀 docs/architecture/*.mmd）。
2. 跨 Repository 連線只能依據契約證據：OpenAPI、前端 API 呼叫、MQ Topic、共用 DB Schema、Gateway 路由。
3. 輸出 C4 Context 與 Container 圖（Mermaid flowchart），每條跨 Repo 連線附證據路徑。
4. 列出無法確認的連線於「待驗證」。
```

使用範例：`eladmin` + `eladmin-web`（見 8.3）。

### 9.12 系統架構文件產生 Prompt

```text
[套用共同規則]
依公司架構文件範本產生 docs/architecture.md，章節：
1. 系統概述 2. 架構原則 3. 系統內容圖 4. 容器 / 模組圖 5. 主要元件
6. 資料架構 7. 整合介面 8. 部署架構 9. 安全設計 10. 已知限制與技術債
11. 資料來源與驗證狀態
所有圖使用 Mermaid；每節末尾標示驗證狀態。
```

使用範例：完成 9.2 至 9.6 分析後彙整。

### 9.13 新系統設計 Prompt

```text
[套用共同規則]
目標：設計新系統 {系統名稱}，需求摘要：{需求}。
參考 Repository：{refRepo1, refRepo2}
任務：
1. gitdiagram 取得參考架構，萃取共同元件與差異。
2. 依公司標準（{Spring Boot + Vue 3 / Clean Architecture}）提出 TO-BE 架構。
3. 說明每個設計決策的理由與參考來源；參考專案的程式碼不得直接複製。
4. 產出 spec.md 草稿（功能、非功能、API 草案、資料模型草案）。
```

使用範例：工單系統，參考兩個開源 Help Desk 專案（見 7.6 案例）。

### 9.14 SA 系統分析 Prompt

```text
[套用共同規則]
角色：系統分析師（SA）。
目標：依 {owner/repo} 現況整理 OOA 產出。
輸出：使用案例清單（Actor、Use Case、對應 API/畫面、來源）、
領域類別圖（Mermaid classDiagram，只含有 Entity 證據的屬性）、
主要業務流程活動圖。
業務規則若只能從程式推論，標示 [推論] 並列入待訪談問題。
```

使用範例：分析 `spring-projects/spring-petclinic` 的 Owner / Pet / Visit 使用案例。

### 9.15 SD 程式開發 Prompt

```text
[套用共同規則]
角色：系統設計師（SD）。
需求：{功能需求}
任務：
1. 依 gitdiagram 架構與本機原始碼，找出應修改或新增的元件（附路徑）。
2. 依既有命名與分層慣例設計類別與方法簽章。
3. 列出影響範圍（上下游元件）與需新增/修改的測試。
4. 先輸出設計，待確認後再產生程式碼。
```

使用範例：在 PetClinic 新增「寵物疫苗紀錄」功能。

### 9.16 PG 程式碼理解 Prompt

```text
[套用共同規則]
角色：協助新進 PG 理解程式碼的導師。
問題：{例如：新增一筆 Owner 時，資料怎麼從畫面流到資料庫？}
任務：
1. 用 gitdiagram 架構定位相關元件。
2. 逐步追蹤實際程式碼（附檔案與行號）。
3. 以 sequenceDiagram 呈現，並用淺白語言說明每一步。
```

使用範例：如上問題，目標 `spring-projects/spring-petclinic`。

### 9.17 Code Review Prompt

```text
[套用共同規則]
角色：資深 Code Reviewer。
輸入：本次 PR 差異（git diff {base}...{head}）。
任務：
1. 依 gitdiagram 架構與 docs/architecture.md，判斷變更是否違反分層或模組邊界。
2. 檢查是否引入新的跨模組依賴，並說明是否合理。
3. 檢查安全（OWASP Top 10）、例外處理、測試是否足夠。
4. 若變更改變架構，提醒更新 docs/architecture/*.mmd。
輸出：問題清單（嚴重度、位置、說明、建議）。
```

使用範例：`git diff origin/main...HEAD`。

### 9.18 AI Agent 自動化分析 Prompt

```text
[套用共同規則]
你是自動化架構分析 Agent，請在無人介入下完成：
1. 讀取 repos.txt 中的 Repository 清單。
2. 每個 Repository：
   a. find_repository_diagrams 確認名稱
   b. get_repository_diagram 取得架構；若不存在，記錄「需先產生」並跳過
   c. 將 Mermaid 存為 out/{owner}__{repo}.mmd，說明存為 out/{owner}__{repo}.md
3. 產出 out/summary.md：Repository | 是否有圖 | 元件數 | 主要技術 | 取得時間
4. 遇到限流（rate limit）錯誤時停止並回報，不要重試超過 1 次。
5. 不可對私有 Repository 名稱呼叫官方 MCP。
```

使用範例：`repos.txt` 內容：

```text
spring-projects/spring-petclinic
vuejs/core
fastapi/fastapi
```

> **本章注意事項**：Prompt 範本應納入版控（例如 `.github/prompts/`），變更需經審查；請勿在 Prompt 中放入任何 Token、帳號或內部 IP。

---

## 第 10 章：GitDiagram 系統維護

本章適用**自建環境**。使用官方雲端服務時，維運責任在官方，公司只需監控可用性與使用政策。

### 10.1 服務監控

| 監控項目 | 方式 | 告警門檻（建議） |
|----------|------|------------------|
| 健康檢查 | `GET /api/healthz` | 連續 3 次失敗 |
| Redis 狀態 | `/api/healthz` 回應中 Redis 欄位 | 為 false 立即告警 |
| 回應時間 | 反向代理或 APM | 首頁 P95 > 2 秒 |
| 產生成功率 | Log 統計 | < 90% |
| MCP 錯誤率 | Log 統計 | > 5% |

健康檢查腳本：

```bash
#!/usr/bin/env bash
# gitdiagram-health.sh：供 cron 或監控系統呼叫
set -euo pipefail
URL="${GITDIAGRAM_URL:-http://127.0.0.1:3000}/api/healthz"
RESP=$(curl -fsS --max-time 10 "$URL") || { echo "CRITICAL: healthz 無回應"; exit 2; }
echo "$RESP" | grep -qi '"redis":false' && { echo "CRITICAL: Redis 不可用 $RESP"; exit 2; }
echo "OK: $RESP"
```

```powershell
# PowerShell 版本
$resp = Invoke-RestMethod -Uri 'http://127.0.0.1:3000/api/healthz' -TimeoutSec 10
$resp | ConvertTo-Json -Compress
```

> [待確認]：`/api/healthz` 回應欄位名稱，請以實際回應為準調整判斷式。

### 10.2 Application Log

[官方] GitDiagram 使用結構化 Log。

| 部署方式 | 查看方式 |
|----------|----------|
| Cloudflare Workers | `bunx wrangler tail gitdiagram`；錯誤 Worker `gitdiagram-errors` 每次失敗一行 |
| Docker | `docker logs -f --since 1h gitdiagram` |
| Kubernetes | `kubectl logs -f deploy/gitdiagram` |

建議將 Log 轉送 ELK / SIEM，並過濾機密欄位。

### 10.3 Error Log

```bash
docker logs --since 24h gitdiagram 2>&1 | grep -Ei 'error|failed|timeout' | tail -50
```

[官方] 設計原則「沒有替身資料、沒有靜默降級」：失敗時會顯示明確錯誤並記錄原因，方便追查。

### 10.4 AI API 使用量

| 供應商 | 查看位置 |
|--------|----------|
| OpenAI | Platform → Usage（依 Project 篩選） |
| OpenRouter | Activity 頁面 |
| Anthropic | Console → Usage |

[官方] 每日免費額度查詢腳本：

```bash
bun run quota:today
```

### 10.5 AI API 成本

成本估算方法（請以實際帳單為準）：

$$
\text{每月成本} \approx N_{\text{產生次數}} \times \left( T_{\text{in}} \times P_{\text{in}} + T_{\text{out}} \times P_{\text{out}} \right)
$$

| 符號 | 意義 | 取得方式 |
|------|------|----------|
| $N$ | 每月新產生架構圖次數 | Log 統計 |
| $T_{\text{in}}, T_{\text{out}}$ | 每次平均輸入 / 輸出 Token | 供應商 Usage 報表 |
| $P_{\text{in}}, P_{\text{out}}$ | 單價 | 供應商價格頁 |

控制措施：

1. 啟用 `OPENAI_COMPLIMENTARY_GATE_ENABLED=true` 並設定每日 Token 上限。
2. 不啟用 `GENERATION_FAST_LANE`（會使價格加倍）。
3. 在供應商端設定 Budget Alert 與硬上限。
4. 已產生的架構圖會保存，重複查詢不產生成本。

### 10.6 Redis Cache

```bash
# 連線測試
curl -s -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN" "$UPSTASH_REDIS_REST_URL/ping"
# 資料庫大小
curl -s -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN" "$UPSTASH_REDIS_REST_URL/dbsize"
```

注意：Redis 不保存架構圖本身，清空 Redis 不會遺失架構圖，但會重置額度、限流與 `/admin` 開關。[官方] 不要在未經授權下刪除正式環境 Redis Key。

### 10.7 Cloudflare R2 Storage

```bash
bunx wrangler r2 bucket list
bunx wrangler r2 object get gitdiagram-public/<key> --file=./sample.json   # 抽查
```

監控項目：物件數、容量、Class A / B 操作次數（費用相關）。[官方] 每次部署會清空頁面快取，大量部署會增加 R2 寫入並拖慢首次瀏覽。

### 10.8 GitHub API Rate Limit

```bash
curl -s -H "Authorization: Bearer $GITHUB_PAT" https://api.github.com/rate_limit | \
  python3 -c "import sys,json;c=json.load(sys.stdin)['resources']['core'];print(c)"
```

| 認證 | 每小時上限（GitHub 官方） |
|------|---------------------------|
| 未認證 | 60 |
| PAT | 5,000 |
| GitHub App 安裝 | 5,000 起，依規模增加 |

改善：設定 `GITHUB_PATS` 多 Token 池，或改用 GitHub App。

### 10.9 MCP Server 連線

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://gitdiagram.corp.example/mcp
npx -y @modelcontextprotocol/inspector   # 互動驗證 tools/list
```

### 10.10 Repository 分析失敗

| 現象 | 檢查 |
|------|------|
| Repository 讀取失敗 | Repo 名稱、可見性、Token 權限、GitHub Rate Limit |
| README 過大 | 官方限制，無設定可調 |
| 檔案樹截斷 | 大型 Repo，結果只涵蓋部分 |

### 10.11 Diagram Generation 失敗

| 現象 | 可能原因 | 處理 |
|------|----------|------|
| 驗證重試後仍失敗 | 模型輸出不符合圖形限制 | 換模型或稍後重試 |
| 額度用盡 | 每日 Token 上限 | 調整上限或隔日 |
| 被取消 | 使用者或逾時 | 重新產生 |

### 10.12 Video Generation 失敗

| 現象 | 處理 |
|------|------|
| 新影片暫停 | OpenRouter 餘額不足（官方行為） |
| Claude 失敗 | 自動切換 `VIDEO_FALLBACK_MODEL` |
| MP4 渲染失敗 | 檢查 Chromium 路徑、`VIDEO_RENDER_CHROME_ARGS`；本機需以 Node 跑 `next dev` |
| 健康度 | `node scripts/video-pipeline-test.mjs health` |

### 10.13 API Timeout

[官方] 產生路由預算 300 秒，應用程式截止時間較短；模型請求 18 秒緩慢時會啟動一次復原請求。反向代理逾時應**大於 300 秒**，且需支援 SSE（關閉緩衝）：

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;   # 覆寫，避免偽造
    proxy_set_header X-Real-IP $remote_addr;
    proxy_buffering off;                              # SSE 必要
    proxy_read_timeout 330s;
}
```

### 10.14 系統效能監控

| 指標 | 工具 |
|------|------|
| CPU / 記憶體 | `docker stats`、Prometheus node-exporter |
| 回應時間 | Nginx access log `$request_time`、APM |
| 建置產物大小 | [官方] `bun run perf:budget` |
| Cloudflare 用量 | [官方] `bun run cf:usage --site` |

### 10.15 資料備份與還原

| 資料 | 備份方式 | 頻率 |
|------|----------|------|
| R2 Bucket | `rclone sync` 到公司物件儲存 | 每日 |
| `.env` / Secrets | Secret Manager 版本控管 | 變更時 |
| 部署版本 | Git Commit + 容器映像 Tag | 每次部署 |
| Redis | 不需備份（短期協調資料） | — |

rclone 範例（R2 為 S3 相容）：

```bash
rclone config create r2 s3 provider=Cloudflare \
  access_key_id="$R2_ACCESS_KEY_ID" secret_access_key="$R2_SECRET_ACCESS_KEY" \
  endpoint="https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com"
rclone sync r2:gitdiagram-public /backup/gitdiagram/public --checksum
rclone sync r2:gitdiagram-private /backup/gitdiagram/private --checksum
```

還原：`rclone sync /backup/gitdiagram/public r2:gitdiagram-public`。私有架構圖還原後，**`CACHE_KEY_SECRET` 必須與備份時相同**才能找到。

### 10.16 Secret Rotation

| Secret | 建議週期 | 輪替影響 |
|--------|----------|----------|
| `OPENAI_API_KEY` / `OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` | 90 天 | 無 |
| `GITHUB_PAT(S)` | 90 天（或改 GitHub App） | 無 |
| `R2_*` 金鑰 | 180 天 | 無 |
| `UPSTASH_REDIS_REST_TOKEN` | 180 天 | 無 |
| `CRON_SECRET` | 180 天 | 需同步 Cron 設定 |
| `VIDEO_ADMIN_TOKEN` | 90 天 | `/admin` 需重新登入 |
| `CACHE_KEY_SECRET` | **僅在外洩時** | 私有架構圖無法以原 Key 找到、登入 Cookie 全部失效 |

輪替步驟：建立新 Secret → 更新 Secret Manager → 重新部署 → 驗證 healthz 與一次小型產生 → 撤銷舊 Secret。

### 10.17 Dependency Vulnerability Scan

```bash
bun run audit          # 官方 scripts/audit.sh，列出忽略的 advisory 與原因
bun run gate           # 含 audit 在內的完整檢查
trivy fs --scanners vuln,secret,misconfig .
trivy image gitdiagram:66744ed
```

### 10.18 維運檢查清單與故障排除程序

#### 每日

- [ ] `/api/healthz` 正常，Redis 可用
- [ ] 產生失敗率在門檻內
- [ ] AI 用量在預算內

#### 每週

- [ ] 檢視 Error Log 前 10 名
- [ ] GitHub Rate Limit 使用率
- [ ] R2 備份成功

#### 每月

- [ ] 依賴弱點掃描
- [ ] 上游 commit 檢視（是否需升級）
- [ ] 成本報告

```mermaid
flowchart TD
    A["告警或使用者回報"] --> B{"healthz 正常?"}
    B -- 否 --> C["檢查容器 / Worker 狀態與 Log"]
    C --> C1{"Redis 欄位異常?"}
    C1 -- 是 --> C2["檢查 Upstash URL / Token / 網路"]
    C1 -- 否 --> C3["檢查最近部署，必要時回復"]
    B -- 是 --> D{"只影響產生?"}
    D -- 是 --> E["檢查 AI Key、額度、GitHub Rate Limit"]
    D -- 否 --> F{"只影響 MCP?"}
    F -- 是 --> G["檢查 MCP 限流與代理設定"]
    F -- 否 --> H["檢查反向代理、DNS、憑證"]
    C2 & C3 & E & G & H --> I["修復後驗證並記錄事件"]
```

> **本章實務案例**：內部自建環境某日大量出現產生失敗，healthz 顯示 Redis 不可用。查明是 Upstash Token 在 Secret 輪替時只更新了 Secret Manager，未重新部署容器。改善：將「輪替後重新部署並驗證」寫入 SOP。

---

## 第 11 章：GitDiagram 系統升級

### 11.1 GitDiagram 版本追蹤

[官方] GitDiagram 採「主幹持續部署」：push 到 `main` 即部署正式環境，沒有以語意化版本（Semantic Versioning）發佈 Release。自建環境的「版本」就是 **Commit SHA**。

```bash
git fetch upstream
git log --oneline enterprise/main..upstream/main | head -50
git rev-parse --short HEAD     # 目前部署版本
```

建議以 `docs/gitdiagram-version.md` 記錄：部署 Commit、部署日期、主要依賴版本、修改差異（Patch 清單）。

### 11.2 GitHub Release

查證日官方未以 GitHub Release 作為主要版本機制，請以 Commit 歷史、`docs/HISTORY.md` 與 PR 為主要變更來源：

```bash
gh api repos/ahmedkhaleel2004/gitdiagram/releases --jq '.[].tag_name' | head
gh api repos/ahmedkhaleel2004/gitdiagram/commits --jq '.[0:10][] | .sha[0:7] + " " + (.commit.message | split("\n")[0])'
```

### 11.3 Git Commit 變更分析

```bash
# 變更檔案統計
git diff --stat 66744ed..upstream/main
# 重點檔案
git diff 66744ed..upstream/main -- package.json .env.example Dockerfile wrangler*.jsonc docs/
```

可交由 AI Agent 分析：

```text
請比較 git diff 66744ed..upstream/main，列出：
1. .env.example 新增/移除/更名的變數
2. package.json 依賴的主要版本變更
3. 影響部署的檔案變更（Dockerfile、wrangler、scripts）
4. MCP Tools 名稱或描述變更（server.json 版本）
5. 對我們企業 Patch 的衝突風險
```

### 11.4 Dependency Upgrade

官方由每週依賴更新與 Dependabot 維護。自建時建議**跟隨上游 Commit 升級**，不要自行大量升級依賴，以免與上游 `overrides`、`patchedDependencies` 衝突。

### 11.5 Bun Upgrade

[官方] Bun 釘選 `1.3.14`，且明確警告「Do not move to Bun 1.4 yet: it rewrites `bun.lock`」。只在上游 `packageManager` 更新後才跟著升級：

```bash
grep packageManager package.json
curl -fsSL https://bun.sh/install | bash -s "bun-v<上游指定版本>"
bun ci
```

### 11.6 Node.js Upgrade

`engines.node` 為 `22.x`。Node 24.15+ 本機可用，但 CI 與容器以 Node 22 為準。升級時檢查 `Dockerfile` 基底映像與 `.github/workflows/ci.yml`。

### 11.7 Next.js Upgrade

[官方] Next.js 16 有大量破壞性變更，官方 `AGENTS.md` 提醒 AI Agent 必須先讀 `node_modules/next/dist/docs/`。修改 Next.js 相關程式碼前，請讓 AI Agent 先讀該文件。

### 11.8 Mermaid Upgrade

Mermaid 升級風險：渲染差異、`securityLevel` 行為、`click` 指令支援。[官方] 測試套件包含真實 Mermaid 解析器的編譯器契約測試，升級後執行：

```bash
bun run test
```

並以 10 個以上既有架構圖目視比對。

### 11.9 AI SDK Upgrade

`openai`（`^7.65.0`）、`@anthropic-ai/sdk`（`^1.14.0`）升級可能影響串流格式、service tier 參數。升級後以小型 Repository 驗證一次完整產生，並確認成本估算正確。

### 11.10 MCP Protocol Upgrade

[官方] 使用 `@modelcontextprotocol/server ^2.4.0`、`ext-apps 2.0.4`，`server.json` 版本必須與程式中 `MCP_SERVER_VERSION` 一致。升級後驗證：

1. MCP Inspector `tools/list` 仍為 3 個 Tools，Schema 未非預期改變。
2. Claude Code、VS Code、Codex 各實測一次。

### 11.11 Redis Upgrade

Upstash 為託管服務，主要風險是 REST API 版本與區域遷移。遷移 Database 時只需更新 URL / Token；Redis 資料可不遷移。

### 11.12 Cloudflare API Upgrade

`wrangler`、`@opennextjs/cloudflare`、`@cloudflare/containers` 升級可能改變部署行為。[官方] 新的 Durable Object 類別必須比依賴它的伺服器早一次部署。

### 11.13 Database / Storage 相容性

GitDiagram 無關聯式資料庫。R2 物件格式由程式定義，升級前確認：

- 既有架構圖能否被新版讀取（抽查 5 至 10 個）。
- 是否有資料遷移腳本（例如 `bun run browse:migrate-index`）需要執行。

### 11.14 Breaking Changes

| 類型 | 檢查點 |
|------|--------|
| 環境變數 | `.env.example` 差異 |
| 部署 | `Dockerfile`、`wrangler*.jsonc`、`scripts/cf-*` |
| API | `src/app/api/` 路由增刪 |
| MCP | Tool 名稱、參數、`server.json` |
| 儲存 | R2 Key 格式、遷移腳本 |

### 11.15 Migration Plan

範本：

| 項目 | 內容 |
|------|------|
| 目前版本 | `66744ed` |
| 目標版本 | `<sha>` |
| 主要變更 | （依 11.3 分析） |
| 新增環境變數 | |
| 需執行遷移 | |
| 企業 Patch 衝突 | |
| 測試範圍 | 功能、MCP、安全、效能 |
| 停機需求 | 無（滾動部署） |
| 回復條件 | healthz 失敗、產生成功率 < 90%、MCP 失敗 |

### 11.16 Rollback Plan

| 部署方式 | 回復指令 |
|----------|----------|
| Cloudflare Workers | [官方] 依序：`bunx wrangler rollback -c wrangler.server.jsonc`、`-c wrangler.server-local.jsonc`、不帶 `-c`（站台）、`-c wrangler.edge.jsonc` |
| Docker | `docker stop gitdiagram && docker rm gitdiagram && docker run ... gitdiagram:<上一版 tag>` |
| Kubernetes | `kubectl rollout undo deploy/gitdiagram` |

### 11.17 標準升級程序

```mermaid
flowchart LR
    A["現況盤點"] --> B["版本差異分析"]
    B --> C["相容性檢查"]
    C --> D["升級規劃"]
    D --> E["備份"]
    E --> F["測試環境升級"]
    F --> G["整合測試"]
    G --> H["安全測試"]
    H --> I["效能測試"]
    I --> J["正式部署"]
    J --> K["驗證"]
    K --> L["回復準備"]
    K -- 失敗 --> R["執行 Rollback"]
```

| 步驟 | 工作 | 指令或產出 |
|------|------|------------|
| 現況盤點 | 記錄目前 Commit、映像、環境變數清單 | `git rev-parse HEAD` |
| 版本差異分析 | 依 11.3 | 差異報告 |
| 相容性檢查 | Node、Bun、環境變數、企業 Patch | 檢查表 |
| 升級規劃 | 填寫 11.15 範本 | Migration Plan |
| 備份 | R2、Secrets、映像 | 10.15 |
| 測試環境升級 | `bun ci && bun run gate` | gate 全綠 |
| 整合測試 | 產生 3 個不同規模 Repo、私有流程、MCP | 測試紀錄 |
| 安全測試 | `bun run audit`、Trivy、標頭偽造測試 | 報告 |
| 效能測試 | 首頁、產生時間、MCP 回應 | 與基準比較 |
| 正式部署 | 依部署方式 | 部署紀錄 |
| 驗證 | healthz、一次小型產生、MCP `tools/list` | 驗證紀錄 |
| 回復準備 | 保留上一版映像 7 天 | — |

> **本章實務案例**：某次上游更新將 `server.json` 版本與 MCP Tool 描述調整，團隊在測試環境以 MCP Inspector 比對 Schema 後發現一個參數更名，提前更新了 9.18 的自動化 Prompt，避免正式環境 Agent 呼叫失敗。

---

## 第 12 章：資訊安全與企業治理

### 12.1 GitHub Token 管理

| 規範 | 說明 |
|------|------|
| 優先 Fine-grained PAT | 限定 Repository 與權限 |
| 最小權限 | 只給 `Contents: Read-only`、`Metadata: Read-only` |
| 短效期 | 個人使用 7 天內；服務帳號 90 天內並輪替 |
| 不共用 | 每人使用自己的 Token，便於稽核 |
| 優先 GitHub App | 服務端使用 GitHub App，取代長效 PAT |
| 撤銷 | 離職、調動、外洩時立即撤銷 |

### 12.2 API Key 管理

1. 所有 AI 金鑰只存放於 Secret Manager（Vault、Azure Key Vault、Wrangler Secrets、Kubernetes Secret + External Secrets）。
2. 每個環境（dev / staging / prod）使用不同金鑰與不同 Project。
3. 在供應商端設定用量上限與告警。
4. 金鑰不得出現在：Git、Dockerfile、CI Log、Prompt、聊天紀錄、截圖。

### 12.3 Private Repository 保護

| 規範 | 說明 |
|------|------|
| 分級 | 依公司資料分級決定 Repository 可否使用 GitDiagram |
| 雲端模式 | 機密及以上分級的 Repository **禁止**使用 `gitdiagram.com` |
| 自建模式 | 需確認 AI 端點在核准範圍內 |
| 名稱保護 | 私有 Repository 名稱不得送往官方 MCP（名稱可能洩漏專案資訊） |

### 12.4 Source Code Privacy

[官方] 產生架構圖時，GitDiagram 會將檔案樹、README 與**部分原始碼摘錄**送往 AI 供應商。即使私有架構圖存在獨立命名空間，**程式碼內容仍已離開公司**。

### 12.5 AI API 資料傳輸

| 項目 | 雲端模式 | 自建模式 |
|------|----------|----------|
| 資料流向 | 公司 → GitHub → gitdiagram.com → OpenAI / Anthropic / OpenRouter | 公司 → 自建 GitDiagram → 公司核准 AI 端點 |
| 資料控制者 | 第三方 | 公司 |
| 合約 | 無（個人使用條款） | 依公司與 AI 供應商合約 |
| 適用 | 公開 Repository | 經核准的私有 Repository |

### 12.6 MCP 權限管理

1. 在 AI 工具中，GitDiagram MCP 可設為允許清單（Allowlist）內的唯一架構分析 MCP。
2. 團隊共用的 `.mcp.json` / `.vscode/mcp.json` 需經審查才可合併。
3. GitHub Copilot 企業版由管理員在政策中控管 MCP 使用。
4. 自建 MCP 端點需置於 SSO 之後（[企業自建]，官方 MCP 無認證機制）。

### 12.7 Repository 存取權限

GitDiagram 不會擴大權限：私有 Repo 只能以使用者自己的 Token 讀取。但使用者把 Token 交給 GitDiagram，等同允許第三方以其身分讀取程式碼，需納入權限管理政策。

### 12.8 Secret 不可寫入 Prompt

```text
✗ 錯誤：請用這個 Token ghp_xxxx 幫我分析私有 Repo
✓ 正確：請讀取 docs/architecture/app.gitdiagram.mmd 進行分析
```

建議在 Agent 端啟用 Secret 偵測（例如 pre-commit `gitleaks`、Copilot Secret Scanning）。

### 12.9 敏感資料遮罩

送出分析前（特別是 Gitingest 或自建 AI 流程），先移除：

| 類型 | 範例 | 工具 |
|------|------|------|
| 連線字串 | `jdbc:...password=` | `gitleaks detect` |
| 內部 IP / 主機名 | `10.x.x.x`、`*.corp.local` | 自訂 regex |
| 個資 | 測試資料中的身分證號 | DLP |

```bash
gitleaks detect --source . --no-git --redact --report-path gitleaks-report.json
```

### 12.10 程式碼外洩風險

| 風險 | 情境 | 控制 |
|------|------|------|
| 雲端服務保存 | 私有圖存於第三方 R2 | 禁止機密 Repo 使用雲端模式 |
| AI 供應商 | 程式碼摘錄送往模型 | 採用企業合約端點（不訓練、資料保留政策） |
| 公開誤用 | 把私有 Repo 公開後產生 → 架構圖公開保存 | 公開前不得產生；如已產生，聯絡官方刪除 |
| Token 外洩 | Cookie 30 天 | 使用短效 Token；共用電腦使用後移除 |

### 12.11 第三方服務風險

[官方] 隱私政策列出的處理者：Cloudflare、Upstash、PostHog、Resend、Stripe、GitHub、OpenAI、Anthropic、OpenRouter。另有：

- **無 SLA**：Terms 載明「as is」，不保證可用性。
- **標頭信任**：自建於非 Cloudflare 主機時，需在反向代理覆寫 `X-Forwarded-For` 並移除外部傳入的 `x-vercel-ip-*`：

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header x-vercel-ip-country "";
proxy_set_header x-vercel-ip-country-region "";
proxy_set_header x-vercel-ip-city "";
proxy_set_header x-vercel-ip-latitude "";
proxy_set_header x-vercel-ip-longitude "";
```

### 12.12 Open Source License

| 對象 | 授權 | 企業注意 |
|------|------|----------|
| GitDiagram 本身 | MIT | 可自建與修改，保留著作權聲明 |
| 被分析的 Repository | 各自授權 | 架構圖屬衍生理解，不等於可複製程式碼 |
| 依賴套件 | 多種 | 自建時以 SBOM 檢查（`syft`、`trivy sbom`） |

### 12.13 Audit Log

自建環境應記錄：誰（SSO 帳號）、何時、分析哪個 Repository、是否私有、使用哪個 AI 端點、結果。官方程式未提供企業稽核 Log，需在反向代理或 AI Gateway 層實作（[企業自建]）。

### 12.14 AI 產生內容驗證

| 等級 | 用途 | 驗證要求 |
|------|------|----------|
| L1 參考 | 個人理解 | 無 |
| L2 團隊分享 | Wiki、會議 | 標示「AI 產生、未審查」 |
| L3 正式文件 | 架構文件、規格 | 原始碼驗證 + 資深人員審查 + 標示審查日期 |
| L4 決策依據 | 技術選型、升級決策 | L3 + 架構委員會審查 + PoC 證據 |

### 12.15 AI Agent 最小權限原則

1. Agent 只連線需要的 MCP Server。
2. 分析任務使用唯讀模式（例如 Claude Code Plan Mode、Copilot Ask 模式）。
3. Agent 不得持有可寫入 Repository 的 Token 進行架構分析。
4. MCP 回傳內容視為不可信資料，防範 Prompt Injection。

### 12.16 Production 環境使用限制

- GitDiagram 是開發輔助工具，不得部署在正式營運系統的請求路徑上。
- 不得以 GitDiagram 分析正式環境設定檔或含機密的部署 Repository。
- 自建服務屬「內部開發工具」等級，但仍需符合公司伺服器基線（弱點掃描、修補、存取控制）。

### 12.17 公開與私有的關鍵差異總整理

| 問題 | 答案 |
|------|------|
| Public 與 Private Repository 的差異？ | 公開架構圖任何人可見；私有架構圖只有同一 Token / 帳號可讀，但程式碼仍送往 AI 供應商 |
| 公開 MCP Server 能讀私有 Repo 嗎？ | **不能**，且不會觸發產生 |
| 私有程式碼可以送往外部 AI API 嗎？ | 依公司資料分級；機密級以上**不可**，除非是公司合約核准的端點 |
| 私有 Repo 可以使用雲端服務嗎？ | 只有資安核准的低分級 Repository 可以 |
| GitHub Token 最小權限？ | Fine-grained、指定 Repo、`Contents: Read-only` + `Metadata: Read-only`、短效期 |
| API Key 可以提交到 Git 嗎？ | **絕對不可以**，並應啟用 Push Protection |
| 公司原始碼可以上傳第三方平台嗎？ | 未經授權**不可以** |

### 12.18 金融業內部導入資安審查清單

| 編號 | 審查項目 | 依據 / 方法 | 結果 |
|------|----------|-------------|------|
| S-01 | 資料分級：定義哪些 Repository 可用雲端、哪些只能自建、哪些禁止 | 公司資料分級辦法 | ☐ |
| S-02 | 第三方風險評估：gitdiagram.com 及其處理者清單 | 委外 / 第三方管理辦法 | ☐ |
| S-03 | AI 供應商合約：資料不用於訓練、保留期、資料所在地 | 合約審查 | ☐ |
| S-04 | 個資評估：程式碼或測試資料是否含個資 | 個資法 | ☐ |
| S-05 | 自建環境網路隔離：只允許必要對外連線（GitHub、AI 端點、R2、Upstash） | 防火牆規則 | ☐ |
| S-06 | 身分驗證：自建服務置於 SSO / MFA 之後 | IAM 規範 | ☐ |
| S-07 | 標頭偽造防護：反向代理覆寫 XFF、清除 `x-vercel-ip-*` | 12.11 | ☐ |
| S-08 | Secrets 管理：全部進 Secret Manager，輪替週期 | 10.16 | ☐ |
| S-09 | 弱點掃描：映像與依賴無 High / Critical 未處理 | Trivy、`bun run audit` | ☐ |
| S-10 | 停用非必要功能：PostHog、Sponsor、Stripe、Resend、IndexNow、影片 | 4.14 | ☐ |
| S-11 | 稽核 Log：記錄使用者、Repository、時間，保存期限符合規範 | 12.13 | ☐ |
| S-12 | MCP 管控：工具允許清單、私有 Repo 名稱不送官方 MCP | 12.6 | ☐ |
| S-13 | AI 內容驗證分級制度 | 12.14 | ☐ |
| S-14 | 授權合規：MIT 聲明保留、SBOM | 12.12 | ☐ |
| S-15 | 營運持續：備份、回復演練 | 10.15、11.16 | ☐ |
| S-16 | 教育訓練：使用者完成本手冊訓練並簽署使用規範 | 第 13 章 | ☐ |
| S-17 | 主管機關要求：符合金融主管機關對雲端委外與 AI 使用之相關規範 | 法遵單位確認 | ☐ |

> **本章實務案例**：某金融機構開發部門想用 GitDiagram 分析核心系統週邊的 API Gateway Repository。資安審查結果：該 Repo 含內部路由與主機名稱，屬「機密」等級，禁止使用雲端模式；最後以自建 GitDiagram + 公司合約 AI 端點，並置於 SSO 之後完成分析，所有使用紀錄進入 SIEM。

---

## 第 13 章：公司內部導入標準與使用規範

### 13.1 適用人員

PM、SA、系統架構師、SD、PG、QA、DevOps、系統維運人員。

### 13.2 各角色使用方式

| 角色 | 主要用途 | 工作責任 | 主要產出 |
|------|----------|----------|----------|
| PM | 看架構圖與影片掌握系統組成 | 確認專案是否需架構分析、追蹤 KPI | 專案架構概覽 |
| SA | 逆向工程、需求影響分析 | 產出 AS-IS 文件、OOA | 架構文件、使用案例 |
| 系統架構師 | 技術選型、重構、升級規劃 | 審查所有 L3 / L4 架構產出 | ADR、TO-BE 架構 |
| SD | 理解模組依賴、設計變更 | 依架構圖找影響範圍 | 設計文件 |
| PG | 快速導航程式碼 | 使用 Prompt 範本理解程式 | 程式碼、測試 |
| QA | 理解測試範圍 | 依元件規劃回歸測試 | 測試計畫 |
| DevOps | 自建部署與升級 | 維運 GitDiagram 服務 | 部署紀錄 |
| 系統維運人員 | 監控與故障排除 | 依第 10 章執行 | 維運報告 |

### 13.3 標準作業程序

#### 13.3.1 新專案架構分析 SOP

```mermaid
flowchart LR
    A["立案"] --> B["選定參考 Repo<br/>架構師"]
    B --> C["GitDiagram 分析<br/>SA"]
    C --> D["AI Agent 萃取元件<br/>9.13 Prompt"]
    D --> E["TO-BE 設計<br/>架構師"]
    E --> F["架構審查會議"]
    F --> G["spec.md 進入 SDD"]
```

1. 架構師選定 2 至 3 個參考 Repository，填寫授權與活躍度。
2. SA 產生架構圖並保存 Mermaid。
3. 使用 9.13 Prompt 由 Agent 產出比較與設計草稿。
4. 架構師完成 TO-BE 設計與 ADR。
5. 架構審查會議通過後進入 SDD。

#### 13.3.2 既有系統逆向工程 SOP

1. 申請：填寫 Repository 資料分級，取得資安核准（雲端 / 自建）。
2. 產生：GitDiagram 產生 AS-IS 草圖。
3. 分析：使用 9.7 Prompt 產出文件組。
4. 驗證：SD 以原始碼、測試、執行追蹤驗證；修正差異表。
5. 審查：架構師審查並標示 L3。
6. 歸檔：存入 Repo `docs/architecture/`。

#### 13.3.3 Framework 升級 SOP

1. 盤點：版本、依賴樹、測試覆蓋率。
2. 架構理解：GitDiagram 分析新舊框架（7.3）。
3. 差異分析：官方 Migration Guide + 自動化工具（OpenRewrite 等）。
4. 計畫：9.8 Prompt 產出，架構師審查。
5. 執行：分階段、每階段 PR、測試全綠。
6. 驗收：回歸、安全、效能測試。

#### 13.3.4 技術選型 SOP

1. 定義評估項目與權重。
2. GitDiagram 分析各候選框架架構（8.7）。
3. PoC 量測非功能指標。
4. 撰寫 ADR，架構委員會核定。

#### 13.3.5 程式碼交接 SOP

1. 移交方提供 Repository 清單與 GitDiagram 架構圖（已審查版）。
2. 接收方觀看解說影片（若有）與架構圖。
3. 以 9.16 Prompt 追蹤 3 條主要業務流程。
4. 移交方確認理解正確，雙方簽核交接清單。

#### 13.3.6 AI Agent 架構分析 SOP

1. 確認 MCP 或 `.md` / `.mmd` 來源可用。
2. 載入 9.1 共同規則。
3. 執行對應 Prompt。
4. 檢查輸出：每項有來源標記、無機密、無捏造檔案（以 `git ls-files` 抽查）。
5. 依 12.14 決定分享等級。

### 13.4 開發團隊導入規範

| 規範 | 內容 |
|------|------|
| 必須使用 | 新專案技術選型、既有系統首次交接、Framework 主要版本升級 |
| 應產生架構文件 | 所有對外服務、核心共用函式庫、超過 5 萬行的 Repository |
| 架構圖保存 | `docs/architecture/<repo>.gitdiagram.mmd`（原始）與 `<repo>.reviewed.mmd`（審查修正版） |
| Mermaid 版控 | 與程式碼同 Repo，由 PR 審查 |
| 更新時機 | 新增 / 移除模組、主要版本升級、每半年檢視一次 |
| 人工審查 | 審查人、審查日期寫在檔案開頭註解 |
| AI 結果管理 | 原始 AI 輸出與審查修正版分開保存，保留差異 |

Mermaid 檔頭範例：

```mermaid
%% source: GitDiagram https://gitdiagram.com/spring-projects/spring-petclinic
%% repo-commit: <sha>
%% generated: 2026-11-30
%% reviewed-by: <姓名>  reviewed-at: 2026-12-02  level: L3
flowchart TD
    A["Web Layer"] --> B["Repository Layer"]
```

CI 自動檢查 Mermaid 可解析：

```yaml
name: mermaid-check
on:
  pull_request:
    paths: ["docs/architecture/**.mmd"]
jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Render all diagrams
        run: |
          for f in docs/architecture/*.mmd; do
            npx -y @mermaid-js/mermaid-cli -i "$f" -o "/tmp/$(basename "$f" .mmd).svg"
          done
```

### 13.5 導入效益及 KPI

本手冊**不宣稱**已達成任何效益。以下為建議指標與基準值建立方法：

| KPI | 定義 | 量測方式 | 基準值建立 |
|-----|------|----------|------------|
| 新人理解系統架構時間 | 新人能正確畫出主要模組圖所需工作天 | 入職後測驗 + 時間紀錄 | 導入前 3 個月新人的平均值 |
| 逆向工程時間 | 完成 AS-IS 文件組所需人天 | 工時系統 | 導入前同規模專案 |
| 架構文件產出時間 | 從立案到 L3 架構文件完成 | 文件建立與審查日期 | 歷史文件紀錄 |
| Framework 升級分析時間 | 完成 Migration Plan 的人天 | 工時系統 | 上一次同類升級 |
| AI Agent 架構分析成功率 | Agent 依 SOP 完成且通過檢查的比例 | 13.3.6 檢查結果 | 前 20 次分析 |
| 架構文件正確率 | 審查時無需修正的元件比例 | 差異表統計 | 前 10 份文件 |
| 開發人員使用率 | 每月使用 GitDiagram 的人數 / 開發人數 | 自建 Log 或問卷 | 導入首月 |

> **本章注意事項**：KPI 用於改善流程，不用於個人考核；若正確率長期偏低，代表需加強驗證步驟，而不是減少使用。

---

## 第 14 章：常見問題與故障排除

### 14.1 故障排除總表

| 問題 | 可能原因 | 檢查方式 | 解決方法 |
|---|---|---|---|
| 1. GitHub Repository 無法載入 | 網址錯誤、Repo 為私有、Repo 被刪除或改名 | 直接開 GitHub 網址；檢查是否需登入 | 修正網址；私有 Repo 設定 Token |
| 2. GitDiagram 無法產生架構圖 | 額度用盡、限流、README 過大、模型輸出驗證失敗 | 畫面錯誤訊息；自建看 Log | 稍後重試、自帶 Key、改用自建；README 過大屬官方限制 |
| 3. Mermaid Diagram 顯示錯誤 | 瀏覽器外掛干擾、自行修改的 Mermaid 語法錯誤 | 無痕模式開啟；用 Mermaid Live Editor 驗證 | 停用外掛；修正語法（節點文字加引號） |
| 4. GitHub API Rate Limit | 未設定 PAT、共用出口 IP | `curl https://api.github.com/rate_limit` | 設定 `GITHUB_PAT` / `GITHUB_PATS` 或 GitHub App |
| 5. Private Repository 無法存取 | 未設定 Token、Token 未包含該 Repo | 在 GitHub 檢查 Token 的 Repository access | 重新產生 Fine-grained PAT 並勾選該 Repo |
| 6. GitHub Token 權限不足 | 缺 `Contents: Read-only` 或 `Metadata` | Token 設定頁 | 補齊權限；組織需核准 Fine-grained PAT |
| 7. AI API Key 錯誤 | Key 錯誤、過期、餘額不足 | 自建 Log 401 / 429；供應商 Console | 更新 Key、儲值、檢查 `AI_PROVIDER` 與 Key 是否對應 |
| 8. AI Provider 無法連線 | 公司防火牆、地區限制 | `curl -I https://api.openai.com` | 開通防火牆；[官方] Workers 透過 `US_RELAY` 處理地區限制，自建需自行處理 |
| 9. Redis 連線失敗 | URL / Token 錯誤、網路阻擋 | `/api/healthz`；`curl $UPSTASH_REDIS_REST_URL/ping` | 修正設定、開通 `*.upstash.io` |
| 10. Cloudflare R2 錯誤 | 金鑰權限不足、Bucket 名稱錯誤 | `wrangler r2 bucket list`；Log 中 S3 錯誤碼 | 確認 Token 範圍含兩個 Bucket、修正名稱 |
| 11. MCP Server 無法連線 | Proxy 阻擋、URL 錯誤、Client 不支援 Streamable HTTP | `curl -s https://gitdiagram.com/mcp` | 設定 `HTTPS_PROXY`、升級 Client、確認設定格式（6.17） |
| 12. AI Agent 無法呼叫 MCP Tools | 未啟用、權限未允許、Agent 模式錯誤、限流 | Client 的 `/mcp` 或 MCP 清單 | 啟用並允許 Tools；VS Code 切換 Agent 模式；等待限流視窗 |
| 13. Video Generation 失敗 | 非 Early Access 範圍、額度滿、OpenRouter 餘額不足 | 畫面訊息；自建 `/admin` | 隔日再試；自建檢查三家 Key 與限額 |
| 14. PNG 匯出失敗 | 圖過大、瀏覽器記憶體不足、下載被封鎖 | 瀏覽器 Console | 改用 Mermaid 原始碼以 mermaid-cli 匯出 SVG / PNG |
| 15. 系統部署失敗 | Node / Bun 版本不符、`NEXT_PUBLIC_*` 未於建置時提供、gate 失敗 | `node -v`、`bun -v`、建置 Log | 使用 Node 22、Bun 1.3.14；以 build-arg 傳入；先通過 `bun run gate` |

### 14.2 自建環境特有問題

| 問題 | 可能原因 | 檢查方式 | 解決方法 |
|---|---|---|---|
| `bun run dev` 在 PowerShell 失敗 | 腳本為 Bash | 錯誤訊息含 `.sh` | 改在 WSL2 執行（3.2.2） |
| typecheck / build 因 `.next/dev/types` 失敗 | [官方] 舊 checkout 殘留 | 錯誤路徑 | `rm -rf .next/dev` 後重新 `bun run dev` |
| `bun.lock` 被大量改寫 | 使用 Bun 1.4+ | `bun --version` | 降回 1.3.14，`git checkout bun.lock` |
| 本機 MP4 渲染失敗 | Bun 無法載入渲染外部模組 | 錯誤訊息 | 以 Node 執行 `next dev`，並設定 `VIDEO_RENDER_CHROME_PATH` |
| SSE 串流卡住 | 反向代理緩衝 | 瀏覽器 Network 看不到逐步事件 | Nginx `proxy_buffering off`、逾時 330 秒 |
| 私有架構圖找不到 | `CACHE_KEY_SECRET` 變更 | Secret 變更紀錄 | 還原舊值或重新產生 |
| 內部 Cron 路由 401 | `CRON_SECRET` 未設定或不一致 | Log | 設定並同步 Cron 呼叫端 |

### 14.3 MCP 診斷流程

```mermaid
flowchart TD
    A["Agent 無法使用 GitDiagram"] --> B{"curl /mcp 有回應?"}
    B -- 否 --> B1["網路 / Proxy / DNS"]
    B -- 是 --> C{"Client 顯示已連線?"}
    C -- 否 --> C1["檢查設定格式與傳輸類型"]
    C -- 是 --> D{"Tools 清單有 3 個?"}
    D -- 否 --> D1["Client 版本或工具被停用"]
    D -- 是 --> E{"呼叫回傳找不到?"}
    E -- 是 --> E1["先在網站產生該公開 Repo"]
    E -- 否 --> F{"回傳限流錯誤?"}
    F -- 是 --> F1["等待視窗或自建"]
    F -- 否 --> G["收集錯誤訊息回報"]
```

> **本章注意事項**：回報問題給官方時（GitHub Issues 或 `ahmed@gitdiagram.com`），不得附上 Token、私有 Repo 名稱或內部網址。

---

## 第 15 章：最佳實務與未來發展建議

### 15.1 GitDiagram 最佳使用方式

1. **先看圖、再讀碼、後驗證**：GitDiagram → 原始碼 → 測試 / 執行追蹤。
2. **保存原始輸出**：AI 原始 Mermaid 與審查修正版分開保存。
3. **大型 Repo 分而治之**：搭配子模組文件與 Gitingest 局部分析。
4. **把推論變成規則**：以 ArchUnit / dependency-cruiser 固化架構約束。
5. **公開 Repo 用雲端、私有 Repo 用自建**。

### 15.2 GitDiagram 與 DeepWiki 整合

| 工具 | 分工 |
|------|------|
| GitDiagram | 一張高層架構圖，快速定位 |
| DeepWiki | 多頁深度文件與問答 |

流程：GitDiagram 決定「要深入哪個模組」→ DeepWiki 對該模組問答 → AI Agent 讀原始碼驗證。

### 15.3 GitDiagram 與 Gitingest 整合

```bash
pip install gitingest
# 只擷取 GitDiagram 指出的關鍵模組
gitingest https://github.com/spring-projects/spring-petclinic \
  -i "src/main/java/org/springframework/samples/petclinic/owner/*" -o owner-digest.txt
```

GitDiagram 給「地圖」，Gitingest 給「指定區域的完整內容」，兩者合併交給 AI Agent，可兼顧廣度與深度並節省 Token。

### 15.4 GitDiagram 與 Spec-Kit 整合

在 Spec-Kit 的 `/specify` 或 `/plan` 階段，把 GitDiagram 架構作為上下文：

```text
/plan 參考 docs/architecture/petclinic.reviewed.mmd 的既有分層，
新增功能必須放在既有 owner 模組內，遵守 Controller → Repository 慣例。
```

### 15.5 GitDiagram 與 OpenSpec 整合

在 OpenSpec 的變更提案（proposal）中加入「受影響元件」章節，元件名稱與路徑引用 GitDiagram 架構圖，審查者可對照圖確認變更範圍。

### 15.6 GitDiagram 與 Claude Code 整合

- 安裝官方 Plugin 取得 `/gitdiagram` Skill。
- 在 `CLAUDE.md` 加入：

```markdown
## 架構分析規則
- 分析外部開源專案時，先使用 gitdiagram MCP。
- 分析本專案時，讀取 docs/architecture/*.reviewed.mmd。
- 所有架構結論必須附來源標記（見團隊 Prompt 共同規則）。
```

### 15.7 GitDiagram 與 Codex 整合

在 `AGENTS.md` 加入相同規則；Codex 的 `config.toml` 設定 MCP（6.12）。可使用官方 ChatGPT / Codex Plugin 取得內嵌圖表視圖。

### 15.8 GitDiagram 與 GitHub Copilot 整合

- 在 `.github/copilot-instructions.md` 加入架構分析規則。
- 在 `.vscode/mcp.json` 加入 GitDiagram，並納入版控。
- 將 9 章 Prompt 存為 `.github/prompts/*.prompt.md`，讓團隊以 `/` 指令呼叫。

範例 `.github/prompts/arch-analysis.prompt.md`：

```markdown
---
description: 以 GitDiagram 分析 Repository 架構並驗證
agent: agent
---
依團隊 GitDiagram 共同規則，分析 ${input:repo:owner/repo} 的架構，
輸出元件清單、修正後 Mermaid 與差異表。
```

### 15.9 GitDiagram 與 Multi-Agent 整合

```mermaid
flowchart LR
    O["協調 Agent"] --> A1["架構 Agent<br/>GitDiagram MCP"]
    O --> A2["程式碼 Agent<br/>讀原始碼驗證"]
    O --> A3["依賴 Agent<br/>dependency tree"]
    O --> A4["安全 Agent<br/>掃描工具"]
    A1 & A2 & A3 & A4 --> R["整合報告 Agent"]
    R --> H["人工審查"]
```

分工原則：架構 Agent 只負責「地圖」，驗證 Agent 必須獨立讀取原始碼，避免同一 Agent 自我確認偏誤。

### 15.10 GitDiagram 與企業知識庫整合

把審查後的架構文件（L3）同步到 Confluence / Wiki，並在頁面標示：來源 Repository、Commit、審查人、審查日期。定期（每半年）以 GitDiagram 重新產生並比對差異。

### 15.11 GitDiagram 與 RAG 整合

將 `*.reviewed.mmd` 與架構說明作為檢索增強生成（Retrieval-Augmented Generation, RAG）的知識來源：

| 欄位 | 說明 |
|------|------|
| `repo` | Repository |
| `commit` | 版本 |
| `component` | 元件名稱 |
| `path` | 原始碼路徑 |
| `level` | 驗證等級 L1 至 L4 |

檢索時優先回傳 L3 以上內容，並在答案中附來源。

### 15.12 GitDiagram 與 Software Modernization 整合

```mermaid
flowchart LR
    A["盤點<br/>GitDiagram AS-IS"] --> B["評估<br/>技術債、依賴、風險"]
    B --> C["規劃<br/>TO-BE、分階段"]
    C --> D["轉換<br/>AI Agent + OpenRewrite"]
    D --> E["驗證<br/>測試、ArchUnit"]
    E --> F["更新架構圖<br/>GitDiagram 再產生"]
    F --> A
```

### 15.13 企業未來 AI Software Engineering 工作模式

| 階段 | 人的角色 | AI Agent 角色 | GitDiagram 角色 |
|------|----------|---------------|-----------------|
| 理解 | 決定範圍、審查 | 讀取架構、追蹤原始碼 | 提供地圖 |
| 設計 | 決策、取捨 | 產生方案與比較 | 提供參考架構 |
| 實作 | 審查、整合 | 撰寫程式與測試 | 提供導航 |
| 驗證 | 驗收 | 執行測試、分析結果 | 確認架構未偏離 |
| 維護 | 治理 | 持續分析技術債 | 定期重新產生、比對差異 |

> **本章注意事項**：工具會持續演進（GitDiagram 主幹持續部署），每季應重新查證本手冊中標記為 [官方] 與 [待確認] 的內容。

---

## 附錄 A：指令速查表

| 用途 | 指令 |
|------|------|
| 轉 GitDiagram 網址 | `https://gitdiagram.com/owner/repo` |
| 取得 Markdown | `curl -fsSL https://gitdiagram.com/owner/repo.md` |
| 影片 | `https://gitdiagram.com/owner/repo/video` |
| Claude Code Plugin | `claude plugin marketplace add ahmedkhaleel2004/gitdiagram` → `claude plugin install gitdiagram@gitdiagram` |
| Claude Code MCP | `claude mcp add --transport http gitdiagram https://gitdiagram.com/mcp` |
| Codex CLI | `codex mcp add gitdiagram --url https://gitdiagram.com/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/ahmedkhaleel2004/gitdiagram` |
| Copilot CLI | `copilot mcp add --transport http gitdiagram https://gitdiagram.com/mcp` |
| MCP Inspector | `npx -y @modelcontextprotocol/inspector` |
| 自建安裝 | `git clone ...` → `bun install` → `cp .env.example .env` → `bun run dev` |
| 完整檢查 | `bun run gate` |
| 正式建置 | `bun run build` → `bun run start` |
| 健康檢查 | `curl -s http://localhost:3000/api/healthz` |
| 依賴稽核 | `bun run audit` |
| 刪除架構圖 | `bun run diagram:delete owner/repo [--apply]` |
| 每日額度 | `bun run quota:today` |
| Cloudflare 部署 | `bun run cf:deploy` |
| Cloudflare 回復 | `bunx wrangler rollback -c <config>` |

## 附錄 B：MCP 設定範本彙整

```json
{
  "_comment": "Claude Code .mcp.json",
  "mcpServers": {
    "gitdiagram": { "type": "http", "url": "https://gitdiagram.com/mcp" }
  }
}
```

```toml
# Codex CLI ~/.codex/config.toml
[mcp_servers.gitdiagram]
url = "https://gitdiagram.com/mcp"
```

```json
{
  "_comment": "Gemini CLI ~/.gemini/settings.json",
  "mcpServers": {
    "gitdiagram": { "httpUrl": "https://gitdiagram.com/mcp" }
  }
}
```

```json
{
  "_comment": "VS Code .vscode/mcp.json",
  "servers": {
    "gitdiagram": { "type": "http", "url": "https://gitdiagram.com/mcp" }
  }
}
```

```json
{
  "_comment": "Cursor ~/.cursor/mcp.json",
  "mcpServers": {
    "gitdiagram": { "url": "https://gitdiagram.com/mcp" }
  }
}
```

```json
{
  "_comment": "Windsurf ~/.codeium/windsurf/mcp_config.json",
  "mcpServers": {
    "gitdiagram": { "serverUrl": "https://gitdiagram.com/mcp" }
  }
}
```

> 上述 `_comment` 欄位僅為說明，實際設定檔請移除，以免部分 Client 嚴格驗證失敗。自建環境將 URL 換成 `https://<your-domain>/mcp`。

## 附錄 C：參考資料

### C.1 GitDiagram 官方

- GitHub Repository：<https://github.com/ahmedkhaleel2004/gitdiagram>
- 官方網站：<https://gitdiagram.com/>
- MCP Server：<https://gitdiagram.com/mcp>
- Privacy Policy（2026-10-08 版）：<https://gitdiagram.com/privacy>
- Terms of Service（2026-09-29 版）：<https://gitdiagram.com/terms>
- Support：<https://gitdiagram.com/support>
- Architecture：<https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/docs/architecture.md>
- Development Guide：<https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/docs/dev-setup.md>
- Deployment Recovery：<https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/docs/deployment-failover.md>
- `.env.example`：<https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/.env.example>
- `server.json`：<https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/server.json>
- Plugin：<https://github.com/ahmedkhaleel2004/gitdiagram/tree/main/plugins/gitdiagram>
- Issues：<https://github.com/ahmedkhaleel2004/gitdiagram/issues>

### C.2 MCP

- Model Context Protocol：<https://modelcontextprotocol.io/>
- MCP Servers：<https://github.com/modelcontextprotocol/servers>
- MCP Inspector：<https://github.com/modelcontextprotocol/inspector>

### C.3 AI 工具

- Claude Code MCP：<https://docs.anthropic.com/en/docs/claude-code/mcp>
- OpenAI Codex CLI：<https://github.com/openai/codex>
- Gemini CLI：<https://github.com/google-gemini/gemini-cli>
- GitHub Copilot MCP：<https://docs.github.com/en/copilot/customizing-copilot/extending-copilot-chat-with-mcp>
- VS Code MCP：<https://code.visualstudio.com/docs/copilot/chat/mcp-servers>
- Cursor MCP：<https://docs.cursor.com/context/model-context-protocol>
- Windsurf MCP：<https://docs.windsurf.com/windsurf/cascade/mcp>

### C.4 技術文件

- Mermaid：<https://mermaid.js.org/>
- GitHub REST API：<https://docs.github.com/en/rest>
- GitHub Authentication：<https://docs.github.com/en/authentication>
- Bun：<https://bun.sh/docs>
- Next.js：<https://nextjs.org/docs>
- Cloudflare Workers：<https://developers.cloudflare.com/workers/>
- Cloudflare R2：<https://developers.cloudflare.com/r2/>
- OpenNext Cloudflare：<https://opennext.js.org/cloudflare>
- Upstash Redis：<https://upstash.com/docs/redis/>
- OpenAI API：<https://platform.openai.com/docs>
- OpenRouter：<https://openrouter.ai/docs>
- Anthropic API：<https://docs.anthropic.com/>
- Docker：<https://docs.docker.com/>
- WSL：<https://learn.microsoft.com/windows/wsl/>
- OWASP：<https://owasp.org/>
- ArchUnit：<https://www.archunit.org/>
- OpenRewrite：<https://docs.openrewrite.org/>
- Gitingest：<https://github.com/coderamp-labs/gitingest>
- Spring Boot 3.0 Migration Guide：<https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide>
- Vue 3 Migration Guide：<https://v3-migration.vuejs.org/>

## 附錄 D：驗收對照表

| 驗收項目 | 驗收標準 | 對應章節 | 狀態 |
|---|---|---|---|
| 官方資料研究 | 已研究 GitDiagram 官方 Repository | 文件資訊、第 2 章、附錄 C | 完成 |
| 系統架構 | 有完整架構說明與 Mermaid 圖 | 第 2 章 | 完成 |
| 安裝教學 | 有 Windows 與 Linux 操作方式 | 第 3 章 | 完成 |
| 環境設定 | 有實際環境變數及說明 | 第 4 章 | 完成 |
| 基本操作 | 有完整圖表操作教學 | 第 5 章 | 完成 |
| MCP 整合 | 有 AI Agent 整合及設定範例 | 第 6 章、附錄 B | 完成 |
| 新系統開發 | 有完整案例 | 7.1、8.7 | 完成 |
| 逆向工程 | 有完整案例 | 7.2、8.4 | 完成 |
| Framework 升級 | 有完整案例 | 7.3、8.5、8.6 | 完成 |
| AI Prompt | 有可複製使用的 Prompt | 第 9 章 | 完成 |
| 系統維護 | 有維運及故障排除流程 | 第 10、14 章 | 完成 |
| 系統升級 | 有升級及回復程序 | 第 11 章 | 完成 |
| 資訊安全 | 有企業級安全規範 | 第 12 章 | 完成 |
| 公司導入 | 有角色分工及 SOP | 第 13 章 | 完成 |
| Mermaid | 圖表語法正確 | 全文 | 完成 |
| 參考資料 | 有官方來源及連結 | 附錄 C | 完成 |
| 文件格式 | 全部集中在同一 Markdown 檔案 | 全文 | 完成 |

## 附錄 E：名詞對照表

| 中文名稱 | 英文 | 說明 |
|----------|------|------|
| 模型上下文協定 | Model Context Protocol, MCP | AI 應用連線外部工具的開放協定 |
| 可串流 HTTP | Streamable HTTP | MCP 遠端傳輸方式，可回傳 SSE |
| 伺服器推送事件 | Server-Sent Events, SSE | 伺服器單向串流給瀏覽器 |
| 確定性編譯器 | Deterministic Compiler | 相同輸入必得相同輸出的轉換器；GitDiagram 用於圖形轉 Mermaid |
| 抽象語法樹 | Abstract Syntax Tree, AST | 結構化的語法表示 |
| 個人存取權杖 | Personal Access Token, PAT | GitHub 個人 API 憑證 |
| 細粒度權杖 | Fine-grained PAT | 可限定 Repository 與權限的 PAT |
| 速率限制 | Rate Limit | 單位時間內的呼叫上限 |
| 物件儲存 | Object Storage | 以 Key 存取檔案的儲存服務，如 R2、S3 |
| 失敗開放 | Fail Open | 依賴元件故障時放行而非阻擋 |
| 規格驅動開發 | Spec-Driven Development, SDD | 以規格文件驅動 AI 與人員開發 |
| 安全軟體開發生命週期 | Secure SDLC, SSDLC | 將安全納入每個開發階段 |
| 架構決策紀錄 | Architecture Decision Record, ADR | 記錄架構決策與理由 |
| 檢索增強生成 | Retrieval-Augmented Generation, RAG | 先檢索知識再交由 LLM 生成 |
| 提示注入 | Prompt Injection | 以資料中夾帶的指令操控 AI |
| 軟體物料清單 | Software Bill of Materials, SBOM | 軟體元件與版本清單 |
| 絞殺者模式 | Strangler Fig Pattern | 漸進式以新系統取代舊系統 |

## 附錄 F：教育訓練課程規劃與實作 Lab

### F.1 課程規劃

| 課程 | 對象 | 時數 | 內容 | 對應章節 |
|------|------|------|------|----------|
| 入門 | 全體 | 1 小時 | 工具定位、網站操作、資安規範 | 第 1、5、12 章 |
| AI Agent 整合 | SD、PG、SA | 2 小時 | MCP 設定、Prompt 範本、來源標記 | 第 6、9 章 |
| 逆向工程與升級實戰 | SA、架構師、SD | 3 小時 | 案例四、五、六實作 | 第 7、8 章 |
| 自建與維運 | DevOps | 3 小時 | 安裝、設定、監控、升級、回復 | 第 3、4、10、11 章 |
| 治理與導入 | PM、主管、資安 | 1 小時 | SOP、KPI、審查清單 | 第 12、13 章 |

### F.2 Lab 1：網站操作

1. 開啟 `https://gitdiagram.com/spring-projects/spring-petclinic`。
2. 點擊 `OwnerController` 相關節點，確認開啟 GitHub 檔案。
3. 複製 Mermaid 存為 `lab1.mmd`，於 VS Code 預覽。
4. 下載 `.md` 版本：

```powershell
Invoke-RestMethod 'https://gitdiagram.com/spring-projects/spring-petclinic.md' |
    Set-Content -Encoding utf8 '.\lab1.md'
```

驗收：能說出 PetClinic 的 3 個主要分層，並指出各自的原始碼路徑。

### F.3 Lab 2：MCP 設定

1. 依自己的工具完成第 6 章設定。
2. 以 `/mcp` 或 MCP Inspector 截圖 3 個 Tools。
3. 執行 Prompt：

```text
使用 gitdiagram MCP 找出 fastapi 的正確 owner/repo，再取得其架構，
用 5 句話說明，並列出 3 個元件與路徑。
```

驗收：輸出包含 `find_repository_diagrams` 與 `get_repository_diagram` 的呼叫紀錄。

### F.4 Lab 3：架構驗證

1. `git clone https://github.com/spring-projects/spring-petclinic.git`
2. 以 9.2 Prompt 分析本機程式碼。
3. 檢查輸出中每個路徑是否存在：

```bash
# 將 Agent 輸出的路徑存為 paths.txt 後逐一檢查
while read -r p; do [ -e "$p" ] && echo "OK  $p" || echo "MISSING  $p"; done < paths.txt
```

驗收：差異表至少列出 1 項 GitDiagram 與原始碼不一致或需補充之處（若完全一致，說明驗證方式）。

### F.5 Lab 4：自建環境（DevOps）

1. 依 3.2.3 在 WSL2 安裝並啟動。
2. 以測試用 R2 Bucket 與 Upstash Database 完成 `.env`。
3. 產生一個小型公開 Repository 架構圖。
4. 以 MCP Inspector 連線 `http://localhost:3000/mcp`，對剛產生的 Repository 呼叫 `get_repository_diagram`。
5. 執行 `bun run gate`。

驗收：healthz 正常、gate 全綠、MCP 可取回剛產生的架構圖。

## 附錄 G：常見問答（FAQ）

| 問題 | 回答 |
|------|------|
| GitDiagram 支援 GitLab 或 Azure DevOps 嗎？ | 不支援，官方只讀 GitHub API。可鏡像到 GitHub 私有 Repo（需資安核准）或自行改造（[企業自建]）。 |
| 可以指定分支或 Tag 嗎？ | 查證日只分析預設分支。比較版本請見 7.3。 |
| 架構圖會自動隨程式更新嗎？ | 不會。已保存的圖會一直顯示，直到被重新產生。 |
| 公開 MCP 找不到某 Repo 怎麼辦？ | 先在網站產生該公開 Repository 的架構圖，再查詢。 |
| GitDiagram 會訓練模型嗎？ | GitDiagram 本身不訓練模型；資料送往 AI 供應商後的處理依各供應商政策。 |
| Anthropic Key 是產生架構圖必要的嗎？ | 不是。只有解說影片（及 AI 能見度面板）需要。 |
| 可以不用 Cloudflare 自建嗎？ | 可用 Docker standalone 執行應用，但仍需 R2 與 Upstash（或自行改造替代方案）。 |
| 為什麼 Windows 要用 WSL2？ | 官方 `dev`、`gate`、`prepare` 腳本使用 Bash。 |
| 架構圖可以直接當正式設計文件嗎？ | 不可以，需依 12.14 驗證與審查。 |
| MCP 呼叫會把我的對話內容送出嗎？ | 依官方隱私政策，只送出 Tool 參數（Repo 名稱、連結或搜尋詞），不含對話。 |
| 自建後 `/mcp` 可以讀私有圖嗎？ | 不行，MCP 只讀公開命名空間。私有架構請以檔案方式提供給 Agent。 |

## 附錄 H：新進成員檢查清單（Checklist）

### H.1 第一天：認識工具

- [ ] 閱讀第 1 章，能說出 GitDiagram 的用途與限制
- [ ] 開啟 `https://gitdiagram.com/spring-projects/spring-petclinic` 並點擊至少 3 個元件
- [ ] 複製一份 Mermaid 原始碼並在 VS Code 預覽
- [ ] 取得一份 `.md` 版本
- [ ] 理解「公開架構圖任何人可見」

### H.2 第一週：AI Agent 整合

- [ ] 在自己使用的 AI 工具中設定 GitDiagram MCP（第 6 章）
- [ ] 以 MCP Inspector 或 `/mcp` 確認 3 個 Tools
- [ ] 使用 9.2 Prompt 完成一次公開 Repository 分析
- [ ] 產出結果每項都有來源標記
- [ ] 理解公開 MCP 不讀私有 Repo、不觸發產生

### H.3 資安必知

- [ ] 知道自己負責的 Repository 資料分級
- [ ] 不在雲端模式分析未核准的私有 Repository
- [ ] 不把 Token、API Key 寫進 Prompt 或 Git
- [ ] 使用 Fine-grained PAT、最小權限、短效期
- [ ] 不以私有 Repository 名稱查詢官方 MCP

### H.4 文件產出

- [ ] 架構圖存放於 `docs/architecture/`，原始與審查版分開
- [ ] Mermaid 檔頭含來源、Commit、審查人、日期
- [ ] 依 12.14 標示驗證等級

### H.5 自建環境（DevOps）

- [ ] WSL2 / Linux 安裝 Node 22 與 Bun 1.3.14
- [ ] `.env` 權限 600，正式環境使用 Secret Manager
- [ ] `bun run gate` 全部通過
- [ ] `/api/healthz` 正常
- [ ] 反向代理覆寫 `X-Forwarded-For`、關閉緩衝、逾時 330 秒
- [ ] PostHog、Sponsor、Stripe、IndexNow、影片已停用
- [ ] R2 備份與 Secret 輪替已排程
