+++
date = '2026-11-30T20:02:38+08:00'
draft = false
title = 'Gitingest 教學手冊'
tags = ['教學', 'AI開發']
categories = ['教學']
+++
<!-- markdownlint-disable MD013 MD024 MD025 MD028 MD029 MD033 MD036 MD060 -->

# Gitingest 教學用冊

> **Gitingest 企業級 AI 輔助軟體工程教學手冊（GITINGEST-TEACHING-HANDBOOK）**
> 將 Gitingest 納入 AI Agent 輔助「新系統開發」、「既有系統逆向工程」與「Software Framework Upgrade」的 Codebase Context Engineering 標準作業流程

---

## 文件資訊

| 項目 | 內容 |
| --- | --- |
| **文件版本** | 1.0 |
| **研究與查證日期** | 2026-11-30 |
| **目標 Gitingest 版本** | **0.3.1**（PyPI 與 GitHub Release 最新版，發布日 2025-07-31） |
| **官方 Repository** | <https://github.com/coderamp-labs/gitingest> |
| **官方網站** | <https://gitingest.com/> |
| **授權** | MIT License |
| **語言 / 技術堆疊** | Python（核心套件與 CLI）、FastAPI + Jinja2 + Tailwind CSS（Web Server）、tiktoken（Token 估算） |
| **Python 需求** | `>= 3.8`（PyPI classifiers 列出 3.8～3.13） |
| **適用對象** | PM、SA、SD、PG、軟體架構師、AI 架構師、DevOps / DevSecOps 工程師 |
| **文件定位** | 實戰與維運導向的企業內部開發規範文件 |

### 內容標記說明

本手冊嚴格區分「官方功能」與「企業自行整合的做法」，以下列標籤標示：

| 標記 | 意義 |
| --- | --- |
| **【官方】** | 已對照 Gitingest 官方原始碼、README、`compose.yml`、`Dockerfile` 或 Release Notes 確認的原生功能 |
| **【企業整合建議】** | 非 Gitingest 原生功能，是本公司依企業情境建議的整合方式、腳本或流程 |
| **【待確認】** | 無法從官方資料完全確認，導入前必須由 PoC 小組實測驗證 |

> **重要原則**：未經公司資安單位核准，不得將私有原始碼、銀行系統程式碼、客戶資料或機敏設定上傳至公開網站（包含 `gitingest.com`）或未核准的 AI 服務。

---

## 目錄

- [文件資訊](#文件資訊)
  - [內容標記說明](#內容標記說明)
- [第 1 章：Gitingest 簡介與核心概念](#第-1-章gitingest-簡介與核心概念)
  - [1.1 Gitingest 是什麼](#11-gitingest-是什麼)
  - [1.2 發展背景與設計目的](#12-發展背景與設計目的)
  - [1.3 Gitingest 解決什麼問題](#13-gitingest-解決什麼問題)
  - [1.4 Gitingest 核心功能](#14-gitingest-核心功能)
  - [1.5 與一般 Git Repository 瀏覽方式的差異](#15-與一般-git-repository-瀏覽方式的差異)
  - [1.6 與 LLM Context Engineering 的關係](#16-與-llm-context-engineering-的關係)
  - [1.7 在 AI-Assisted SDLC 的定位](#17-在-ai-assisted-sdlc-的定位)
  - [1.8 適合與不適合的使用情境](#18-適合與不適合的使用情境)
  - [1.9 MIT License 與企業使用注意事項](#19-mit-license-與企業使用注意事項)
  - [1.10 優缺點與限制](#110-優缺點與限制)
- [第 2 章：Gitingest 系統架構與運作原理](#第-2-章gitingest-系統架構與運作原理)
  - [2.1 系統整體架構](#21-系統整體架構)
  - [2.2 Web UI 架構](#22-web-ui-架構)
  - [2.3 Backend Server 架構](#23-backend-server-架構)
  - [2.4 API Router](#24-api-router)
  - [2.5 Repository URL Parser](#25-repository-url-parser)
  - [2.6 Git Clone 與 Repository 存取](#26-git-clone-與-repository-存取)
  - [2.7 Local Directory Processing](#27-local-directory-processing)
  - [2.8 File Filtering](#28-file-filtering)
  - [2.9 File Processing](#29-file-processing)
  - [2.10 Directory Tree Generator](#210-directory-tree-generator)
  - [2.11 Token Counter](#211-token-counter)
  - [2.12 Digest Output Formatter](#212-digest-output-formatter)
  - [2.13 Output Download](#213-output-download)
  - [2.14 Temporary File 與 Storage 管理](#214-temporary-file-與-storage-管理)
  - [2.15 Docker 與 Docker Compose 架構](#215-docker-與-docker-compose-架構)
  - [2.16 Metrics、Logging、Error Tracking](#216-metricsloggingerror-tracking)
  - [2.17 Environment Variables 總表](#217-environment-variables-總表)
  - [2.18 Repository Ingestion 完整流程](#218-repository-ingestion-完整流程)
  - [2.19 使用者操作流程（Web UI）](#219-使用者操作流程web-ui)
  - [2.20 主要模組職責表](#220-主要模組職責表)
- [第 3 章：安裝環境與前置準備](#第-3-章安裝環境與前置準備)
  - [3.1 Python 環境需求](#31-python-環境需求)
  - [3.2 pip 安裝](#32-pip-安裝)
  - [3.3 pipx 安裝](#33-pipx-安裝)
  - [3.4 Python Virtual Environment](#34-python-virtual-environment)
  - [3.5 Windows 10 / Windows 11](#35-windows-10--windows-11)
  - [3.6 Linux](#36-linux)
  - [3.7 macOS](#37-macos)
  - [3.8 Docker](#38-docker)
  - [3.9 Docker Compose](#39-docker-compose)
  - [3.10 Git 安裝與設定](#310-git-安裝與設定)
  - [3.11 GitHub PAT 設定](#311-github-pat-設定)
  - [3.12 Proxy / Firewall / DNS 注意事項](#312-proxy--firewall--dns-注意事項)
- [第 4 章：Gitingest 安裝與設定實作](#第-4-章gitingest-安裝與設定實作)
  - [4.1 A. pip 安裝](#41-a-pip-安裝)
  - [4.2 B. pipx 安裝](#42-b-pipx-安裝)
  - [4.3 C. Python Package 安裝及呼叫](#43-c-python-package-安裝及呼叫)
  - [4.4 D. Docker 安裝及執行](#44-d-docker-安裝及執行)
  - [4.5 E. Docker Compose 部署](#45-e-docker-compose-部署)
  - [4.6 F. 官方 Web UI 使用](#46-f-官方-web-ui-使用)
  - [4.7 G. Browser Extension 使用](#47-g-browser-extension-使用)
- [第 5 章：Gitingest CLI 完整操作教學](#第-5-章gitingest-cli-完整操作教學)
  - [5.1 CLI 參數總覽（0.3.1）【官方】](#51-cli-參數總覽031官方)
  - [5.2 基本使用](#52-基本使用)
  - [5.3 GitHub URL](#53-github-url)
  - [5.4 Local Directory](#54-local-directory)
  - [5.5 指定 Branch](#55-指定-branch)
  - [5.6 指定 Tag](#56-指定-tag)
  - [5.7 指定 Subdirectory](#57-指定-subdirectory)
  - [5.8 Private Repository](#58-private-repository)
  - [5.9 Include Patterns](#59-include-patterns)
  - [5.10 Exclude Patterns](#510-exclude-patterns)
  - [5.11 Max File Size](#511-max-file-size)
  - [5.12 Gitignored Files](#512-gitignored-files)
  - [5.13 Git Submodules](#513-git-submodules)
  - [5.14 輸出檔案設定](#514-輸出檔案設定)
  - [5.15 STDOUT 輸出](#515-stdout-輸出)
  - [5.16 Token 數量與輸出大小控制](#516-token-數量與輸出大小控制)
- [第 6 章：Gitingest Python API 教學](#第-6-章gitingest-python-api-教學)
  - [6.1 from gitingest import ingest【官方】](#61-from-gitingest-import-ingest官方)
  - [6.2 ingest_async【官方】](#62-ingest_async官方)
  - [6.3 範例一：Local Directory 產生 Digest 並儲存](#63-範例一local-directory-產生-digest-並儲存)
  - [6.4 範例二：Remote Repository、Branch、Tag 與 Subpath](#64-範例二remote-repositorybranchtag-與-subpath)
  - [6.5 範例三：Private Repository 與 Include / Exclude](#65-範例三private-repository-與-include--exclude)
  - [6.6 範例四：Exception Handling](#66-範例四exception-handling)
  - [6.7 範例五：非同步批次處理多個 Repository](#67-範例五非同步批次處理多個-repository)
  - [6.8 範例六：依模組分割 Digest（控制 Token）](#68-範例六依模組分割-digest控制-token)
  - [6.9 範例七：產生專案摘要（Tree-only Overview）](#69-範例七產生專案摘要tree-only-overview)
  - [6.10 範例八：整合企業內部 AI Agent 的概念範例【企業整合建議】](#610-範例八整合企業內部-ai-agent-的概念範例企業整合建議)
  - [6.11 原生 API 與自行整合的區分](#611-原生-api-與自行整合的區分)
- [第 7 章：Gitingest 檔案過濾與 Token 最佳化](#第-7-章gitingest-檔案過濾與-token-最佳化)
  - [7.1 Include Patterns](#71-include-patterns)
  - [7.2 Exclude Patterns](#72-exclude-patterns)
  - [7.3 Max File Size](#73-max-file-size)
  - [7.4 內建預設忽略清單（重點摘錄）【官方】](#74-內建預設忽略清單重點摘錄官方)
  - [7.5 .gitignore](#75-gitignore)
  - [7.6 .gitingestignore 的實際支援狀況](#76-gitingestignore-的實際支援狀況)
  - [7.7 過濾測試程式](#77-過濾測試程式)
  - [7.8 過濾 Build Output](#78-過濾-build-output)
  - [7.9 過濾 Dependencies](#79-過濾-dependencies)
  - [7.10 過濾 Log](#710-過濾-log)
  - [7.11 過濾大型檔案](#711-過濾大型檔案)
  - [7.12 避免重複內容](#712-避免重複內容)
  - [7.13 機敏資訊防護（Secret Scanning）](#713-機敏資訊防護secret-scanning)
  - [7.14 Token Budget 管理](#714-token-budget-管理)
  - [7.15 各技術建議過濾策略](#715-各技術建議過濾策略)
- [第 8 章：Gitingest 與 AI Agent 整合](#第-8-章gitingest-與-ai-agent-整合)
  - [8.1 整合總覽](#81-整合總覽)
  - [8.2 各工具共通原則](#82-各工具共通原則)
  - [8.3 ChatGPT](#83-chatgpt)
  - [8.4 Claude（Web / Desktop）](#84-claudeweb--desktop)
  - [8.5 Claude Code](#85-claude-code)
  - [8.6 GitHub Copilot（VS Code Chat / Agent Mode）](#86-github-copilotvs-code-chat--agent-mode)
  - [8.7 GitHub Copilot CLI](#87-github-copilot-cli)
  - [8.8 OpenAI Codex（CLI / IDE）](#88-openai-codexcli--ide)
  - [8.9 Gemini CLI](#89-gemini-cli)
  - [8.10 OpenCode](#810-opencode)
  - [8.11 其他支援檔案輸入的 AI Agent](#811-其他支援檔案輸入的-ai-agent)
  - [8.12 避免 Context Window 超載](#812-避免-context-window-超載)
  - [8.13 維護程式碼上下文的正確性](#813-維護程式碼上下文的正確性)
- [第 9 章：應用案例一 — AI Agent 開發 Web Application](#第-9-章應用案例一--ai-agent-開發-web-application)
  - [9.1 案例背景](#91-案例背景)
  - [9.2 整體流程](#92-整體流程)
  - [9.3 步驟 1～3：取得 Repository、產生 Digest、掃描](#93-步驟-13取得-repository產生-digest掃描)
  - [9.4 步驟 4～5：分析既有系統架構](#94-步驟-45分析既有系統架構)
  - [9.5 步驟 6：找出可重用元件](#95-步驟-6找出可重用元件)
  - [9.6 步驟 7：歸納 Coding Standards](#96-步驟-7歸納-coding-standards)
  - [9.7 步驟 8：分析 API 設計](#97-步驟-8分析-api-設計)
  - [9.8 步驟 9～10：新系統需求規格與系統設計](#98-步驟-910新系統需求規格與系統設計)
  - [9.9 步驟 11：產生程式碼（在實際工作目錄進行）](#99-步驟-11產生程式碼在實際工作目錄進行)
  - [9.10 步驟 12～13：測試與 Code Review](#910-步驟-1213測試與-code-review)
- [第 10 章：應用案例二 — Legacy System 逆向工程](#第-10-章應用案例二--legacy-system-逆向工程)
  - [10.1 案例背景](#101-案例背景)
  - [10.2 逆向工程流程](#102-逆向工程流程)
  - [10.3 步驟 1～2：取得 Repository 並補齊 Repository 外資料](#103-步驟-12取得-repository-並補齊-repository-外資料)
  - [10.4 步驟 3：產生 Digest](#104-步驟-3產生-digest)
  - [10.5 步驟 4～6：結構、模組與分層分析](#105-步驟-46結構模組與分層分析)
  - [10.6 步驟 7：業務邏輯](#106-步驟-7業務邏輯)
  - [10.7 步驟 8：SQL 與 Stored Procedure](#107-步驟-8sql-與-stored-procedure)
  - [10.8 步驟 9～10：外部介接與 Batch](#108-步驟-910外部介接與-batch)
  - [10.9 步驟 11～12：資料流、例外處理與安全](#109-步驟-1112資料流例外處理與安全)
  - [10.10 步驟 13～14：產生架構文件與逆向工程規格書](#1010-步驟-1314產生架構文件與逆向工程規格書)
  - [10.11 步驟 15：人工確認](#1011-步驟-15人工確認)
  - [10.12 常見風險與注意事項](#1012-常見風險與注意事項)
- [第 11 章：應用案例三 — Framework Upgrade](#第-11-章應用案例三--framework-upgrade)
  - [11.1 案例背景與目標](#111-案例背景與目標)
  - [11.2 升級流程](#112-升級流程)
  - [11.3 步驟 1：產生舊系統 Digest](#113-步驟-1產生舊系統-digest)
  - [11.4 步驟 2～6：AI 分析](#114-步驟-26ai-分析)
  - [11.5 步驟 7：查詢官方 Migration Guide](#115-步驟-7查詢官方-migration-guide)
  - [11.6 步驟 8：升級差異分析表（範例）](#116-步驟-8升級差異分析表範例)
  - [11.7 步驟 9：分階段升級計畫](#117-步驟-9分階段升級計畫)
  - [11.8 步驟 10～14：修改與驗證](#118-步驟-1014修改與驗證)
  - [11.9 步驟 15：升級報告與評估表](#119-步驟-15升級報告與評估表)
- [第 12 章：企業內部 Docker Self-hosting](#第-12-章企業內部-docker-self-hosting)
  - [12.1 自架前必須理解的安全特性](#121-自架前必須理解的安全特性)
  - [12.2 Dockerfile 分析與企業調整](#122-dockerfile-分析與企業調整)
  - [12.3 Docker Image 管理](#123-docker-image-管理)
  - [12.4 Docker Container 執行（單機最小範例）](#124-docker-container-執行單機最小範例)
  - [12.5 Docker Compose（企業正式環境範例）](#125-docker-compose企業正式環境範例)
  - [12.6 Environment Variables（正式環境 .env.prod）](#126-environment-variables正式環境-envprod)
  - [12.7 Application Server](#127-application-server)
  - [12.8 Network](#128-network)
  - [12.9 Volume、Temporary Storage 與 S3 / MinIO](#129-volumetemporary-storage-與-s3--minio)
  - [12.10 ALLOWED_HOSTS](#1210-allowed_hosts)
  - [12.11 Metrics](#1211-metrics)
  - [12.12 Sentry](#1212-sentry)
  - [12.13 Logging](#1213-logging)
  - [12.14 Health Check](#1214-health-check)
  - [12.15 Reverse Proxy 與 HTTPS / TLS](#1215-reverse-proxy-與-https--tls)
  - [12.16 內部 DNS](#1216-內部-dns)
  - [12.17 備份與還原](#1217-備份與還原)
  - [12.18 容器重啟與故障排除](#1218-容器重啟與故障排除)
  - [12.19 Windows 部署方式](#1219-windows-部署方式)
  - [12.20 Linux 部署方式](#1220-linux-部署方式)
  - [12.21 Podman 相容性評估](#1221-podman-相容性評估)
  - [12.22 企業正式環境建議架構](#1222-企業正式環境建議架構)
- [第 13 章：企業資訊安全與程式碼保護](#第-13-章企業資訊安全與程式碼保護)
  - [13.1 三種使用方式的安全風險比較](#131-三種使用方式的安全風險比較)
  - [13.2 Private Repository](#132-private-repository)
  - [13.3 PAT 管理與最小權限](#133-pat-管理與最小權限)
  - [13.4 Secret Management](#134-secret-management)
  - [13.5 敏感檔案排除](#135-敏感檔案排除)
  - [13.6 API 存取控制](#136-api-存取控制)
  - [13.7 HTTPS](#137-https)
  - [13.8 Network Isolation](#138-network-isolation)
  - [13.9 Docker Security](#139-docker-security)
  - [13.10 Temporary File 清理](#1310-temporary-file-清理)
  - [13.11 Storage Encryption](#1311-storage-encryption)
  - [13.12 Log 敏感資訊遮蔽](#1312-log-敏感資訊遮蔽)
  - [13.13 個人資料保護](#1313-個人資料保護)
  - [13.14 原始碼外洩風險](#1314-原始碼外洩風險)
  - [13.15 AI 模型資料使用政策](#1315-ai-模型資料使用政策)
  - [13.16 程式碼授權與 MIT License](#1316-程式碼授權與-mit-license)
  - [13.17 Audit Log](#1317-audit-log)
  - [13.18 資安弱點掃描](#1318-資安弱點掃描)
  - [13.19 企業 AI Governance](#1319-企業-ai-governance)
- [第 14 章：系統維護與版本升級](#第-14-章系統維護與版本升級)
  - [14.1 Gitingest 版本管理](#141-gitingest-版本管理)
  - [14.2 PyPI 套件更新](#142-pypi-套件更新)
  - [14.3 Docker Image 更新](#143-docker-image-更新)
  - [14.4 GitHub Release 追蹤](#144-github-release-追蹤)
  - [14.5 Breaking Changes](#145-breaking-changes)
  - [14.6 Python 相容性](#146-python-相容性)
  - [14.7 Dependency 更新](#147-dependency-更新)
  - [14.8 CVE 弱點管理](#148-cve-弱點管理)
  - [14.9 Docker Image 掃描](#149-docker-image-掃描)
  - [14.10 回歸測試](#1410-回歸測試)
  - [14.11 升級前備份](#1411-升級前備份)
  - [14.12 Rollback](#1412-rollback)
  - [14.13 Log 監控](#1413-log-監控)
  - [14.14 Metrics 監控](#1414-metrics-監控)
  - [14.15 維運 SOP](#1415-維運-sop)
  - [14.16 故障排除清單](#1416-故障排除清單)
- [第 15 章：企業標準作業流程（SOP）](#第-15-章企業標準作業流程sop)
  - [15.1 A. 新系統開發 SOP](#151-a-新系統開發-sop)
  - [15.2 B. 既有系統逆向工程 SOP](#152-b-既有系統逆向工程-sop)
  - [15.3 C. Framework Upgrade SOP](#153-c-framework-upgrade-sop)
  - [15.4 D. AI Code Review SOP](#154-d-ai-code-review-sop)
  - [15.5 E. Repository Context 更新 SOP](#155-e-repository-context-更新-sop)
  - [15.6 F. 私有 Repository 使用 SOP](#156-f-私有-repository-使用-sop)
  - [15.7 G. Gitingest 維護 SOP](#157-g-gitingest-維護-sop)
- [第 16 章：提供同仁使用的 AI Prompt 範本](#第-16-章提供同仁使用的-ai-prompt-範本)
  - [16.1 Prompt 1：Repository 整體架構分析](#161-prompt-1repository-整體架構分析)
  - [16.2 Prompt 2：專案目錄結構分析](#162-prompt-2專案目錄結構分析)
  - [16.3 Prompt 3：前端架構分析](#163-prompt-3前端架構分析)
  - [16.4 Prompt 4：後端架構分析](#164-prompt-4後端架構分析)
  - [16.5 Prompt 5：Database Access 分析](#165-prompt-5database-access-分析)
  - [16.6 Prompt 6：REST API 分析](#166-prompt-6rest-api-分析)
  - [16.7 Prompt 7：系統介接分析](#167-prompt-7系統介接分析)
  - [16.8 Prompt 8：業務流程逆向工程](#168-prompt-8業務流程逆向工程)
  - [16.9 Prompt 9：Legacy System 分析](#169-prompt-9legacy-system-分析)
  - [16.10 Prompt 10：Java Framework 升級](#1610-prompt-10java-framework-升級)
  - [16.11 Prompt 11：Spring Boot 升級](#1611-prompt-11spring-boot-升級)
  - [16.12 Prompt 12：Vue Framework 升級](#1612-prompt-12vue-framework-升級)
  - [16.13 Prompt 13：Angular Framework 升級](#1613-prompt-13angular-framework-升級)
  - [16.14 Prompt 14：Clean Architecture 分析](#1614-prompt-14clean-architecture-分析)
  - [16.15 Prompt 15：Security Code Review](#1615-prompt-15security-code-review)
  - [16.16 Prompt 16：Code Quality Review](#1616-prompt-16code-quality-review)
  - [16.17 Prompt 17：Test Case 產生](#1617-prompt-17test-case-產生)
  - [16.18 Prompt 18：系統文件產生](#1618-prompt-18系統文件產生)
  - [16.19 Prompt 19：程式碼重構](#1619-prompt-19程式碼重構)
  - [16.20 Prompt 20：新系統開發](#1620-prompt-20新系統開發)
- [第 17 章：Gitingest 與其他 Codebase Context 工具比較](#第-17-章gitingest-與其他-codebase-context-工具比較)
  - [17.1 比較對象](#171-比較對象)
  - [17.2 功能比較表](#172-功能比較表)
  - [17.3 本質差異](#173-本質差異)
  - [17.4 選擇建議](#174-選擇建議)
  - [17.5 是否需要組合使用](#175-是否需要組合使用)
  - [17.6 企業標準工具組合建議](#176-企業標準工具組合建議)
- [第 18 章：企業導入規劃與推廣建議](#第-18-章企業導入規劃與推廣建議)
  - [18.1 導入 Roadmap](#181-導入-roadmap)
  - [18.2 各階段內容](#182-各階段內容)
  - [18.3 導入目標](#183-導入目標)
  - [18.4 導入範圍](#184-導入範圍)
  - [18.5 人員角色](#185-人員角色)
  - [18.6 教育訓練](#186-教育訓練)
  - [18.7 工具管理、資安管理與維運管理](#187-工具管理資安管理與維運管理)
  - [18.8 成效評估（KPI）](#188-成效評估kpi)
  - [18.9 導入風險](#189-導入風險)
  - [18.10 未來擴充方向](#1810-未來擴充方向)
- [第 19 章：常見問題與故障排除（FAQ）](#第-19-章常見問題與故障排除faq)
  - [19.1 Gitingest 網站無法開啟](#191-gitingest-網站無法開啟)
  - [19.2 GitHub Repository 無法讀取](#192-github-repository-無法讀取)
  - [19.3 Private Repository 無法存取](#193-private-repository-無法存取)
  - [19.4 PAT 無效](#194-pat-無效)
  - [19.5 Digest 沒有包含某些檔案](#195-digest-沒有包含某些檔案)
  - [19.6 Token 數量過大](#196-token-數量過大)
  - [19.7 大型 Repository 處理失敗](#197-大型-repository-處理失敗)
  - [19.8 Docker 無法啟動](#198-docker-無法啟動)
  - [19.9 Port 衝突](#199-port-衝突)
  - [19.10 Python 套件安裝失敗](#1910-python-套件安裝失敗)
  - [19.11 Python 版本不相容](#1911-python-版本不相容)
  - [19.12 SSL / Proxy 問題](#1912-ssl--proxy-問題)
  - [19.13 AI Agent 無法完整讀取 Digest](#1913-ai-agent-無法完整讀取-digest)
  - [19.14 AI Context Window 超載](#1914-ai-context-window-超載)
  - [19.15 程式碼內容不完整](#1915-程式碼內容不完整)
  - [19.16 Digest 過期](#1916-digest-過期)
  - [19.17 Docker Volume 空間不足](#1917-docker-volume-空間不足)
  - [19.18 系統升級後功能異常](#1918-系統升級後功能異常)
  - [19.19 故障排除總表](#1919-故障排除總表)
- [第 20 章：企業最佳實務與結論](#第-20-章企業最佳實務與結論)
  - [20.1 Gitingest 的企業定位](#201-gitingest-的企業定位)
  - [20.2 AI Agent 開發的使用原則](#202-ai-agent-開發的使用原則)
  - [20.3 Repository Context 管理原則](#203-repository-context-管理原則)
  - [20.4 Token 最佳化原則](#204-token-最佳化原則)
  - [20.5 資訊安全原則](#205-資訊安全原則)
  - [20.6 逆向工程最佳實務](#206-逆向工程最佳實務)
  - [20.7 Framework Upgrade 最佳實務](#207-framework-upgrade-最佳實務)
  - [20.8 企業內部部署建議](#208-企業內部部署建議)
  - [20.9 未來 AI Agent 自動化整合方向](#209-未來-ai-agent-自動化整合方向)
  - [20.10 給各角色的使用建議](#2010-給各角色的使用建議)
  - [20.11 結論](#2011-結論)
- [附錄 A：Gitingest 企業導入檢查清單（Checklist）](#附錄-agitingest-企業導入檢查清單checklist)
  - [A.1 新進成員快速上手](#a1-新進成員快速上手)
  - [A.2 每次產生 Digest](#a2-每次產生-digest)
  - [A.3 交給 AI 分析](#a3-交給-ai-分析)
  - [A.4 自架服務上線](#a4-自架服務上線)
  - [A.5 定期維護](#a5-定期維護)
- [附錄 B：參考資料](#附錄-b參考資料)
  - [B.1 Gitingest 官方資料](#b1-gitingest-官方資料)
  - [B.2 相關工具與文件](#b2-相關工具與文件)
  - [B.3 研究說明](#b3-研究說明)
- [附錄 C：版本紀錄](#附錄-c版本紀錄)

---

## 第 1 章：Gitingest 簡介與核心概念

### 1.1 Gitingest 是什麼

Gitingest 是由 Coderamp Labs 維護的開源工具【官方】，可將「Git Repository URL」或「本機目錄」轉換成一份適合大型語言模型（LLM）閱讀的純文字摘要（Text Digest）。一份 Digest 由三個部分組成：

| 區段 | 說明 | 來源 |
| --- | --- | --- |
| **Summary** | Repository 名稱、Branch / Tag / Commit、Subpath、分析檔案數、預估 Token 數 | `output_formatter.py` 的 `_create_summary_prefix()` 與 `format_node()` |
| **Directory Tree** | 以 `├──`、`└──` 呈現的目錄樹，目錄後加 `/`，Symlink 以 `->` 顯示目標 | `_create_tree_structure()` |
| **Content** | 每個檔案的完整內容，以分隔線與檔名標頭串接 | `_gather_file_contents()` |

官方 README 的一句話定位是：「Turn any Git repository into a prompt-friendly text ingest for LLMs」。

**實務說明**：對 AI Agent 而言，Gitingest 扮演「把整個程式庫一次打包成可讀文字」的角色，是 Codebase Context Engineering 的入口工具之一。

### 1.2 發展背景與設計目的

1. **背景**：LLM 開始被大量用於程式碼理解，但使用者常需手動複製多個檔案到對話視窗，費時且容易遺漏。
2. **設計目的**：
   - 用最少操作取得「整個 Repository」的上下文。
   - 輸出格式針對 LLM Prompt 最佳化（README 稱為 Smart Formatting）。
   - 提供 Token 估算，讓使用者在送進模型前知道大小。
3. **演進重點**（依 Release Notes 整理）：

| 版本 | 日期 | 重點 |
| --- | --- | --- |
| 0.1.3 | 2025-02-13 | 支援 Windows；`ingest()` 改為同步、另提供 `ingest_async()` |
| 0.1.4 | 2025-03-07 | macOS 修正、支援 `gist.github.com`、Partial Clone |
| 0.1.5 | 2025-06-26 | 私有 Repository（PAT）、`--include-gitignored`、`--output -`、自架 GitLab 網域、`/llms.txt`、改用 `o200k_base` Tokenizer |
| 0.2.0 | 2025-07-26 | `include_submodules`、Tag-aware Cloning、後端改為 REST API、Prometheus、S3、Sentry、Windows Long Path 警告、暫存檔清理 |
| 0.2.1 | 2025-07-27 | Max File Size 以 KB 正確處理 |
| 0.3.0 | 2025-07-30 | 改用 loguru、提供 Cached Digest |
| 0.3.1 | 2025-07-31 | Cache 支援 Subpath |

### 1.3 Gitingest 解決什麼問題

| 痛點 | 傳統做法 | Gitingest 做法 |
| --- | --- | --- |
| AI 不了解既有系統 | 人工挑選檔案貼給 AI | 一次輸出整個 Repository 或指定子目錄 |
| 不知道 Context 會不會爆 | 送出後才發現超過 Context Window | Summary 直接給出 `Estimated tokens` |
| 雜訊檔案過多 | 人工刪除 `node_modules`、`target` | 內建預設忽略清單 + `.gitignore` + Include / Exclude Pattern |
| 目錄結構難以描述 | 手寫說明 | 自動產生 Directory Tree |
| 多個 Repository 分析 | 逐一整理 | CLI / Python API 可批次化 |

### 1.4 Gitingest 核心功能

| 功能 | 說明 | 標記 |
| --- | --- | --- |
| URL 快速轉換 | 把 `github.com` 換成 `gitingest.com`（即 hub → ingest） | 【官方】 |
| 程式碼上下文擷取 | Summary + Tree + Content | 【官方】 |
| Token 估算 | tiktoken `o200k_base`，以 `k` / `M` 顯示 | 【官方】 |
| 檔案過濾 | Include / Exclude Pattern、Max File Size、`.gitignore`、`.gitingestignore` | 【官方】 |
| CLI | `gitingest` 指令 | 【官方】 |
| Python API | `ingest()` / `ingest_async()` | 【官方】 |
| Web UI 與 REST API | 自架 Server 提供 `/api/ingest` 等端點 | 【官方】 |
| Docker / Compose | 官方 `Dockerfile` 與 `compose.yml` | 【官方】 |
| Browser Extension | 社群開源專案 `lcandy2/gitingest-extension`，官方 README 推薦 | 【官方推薦的社群專案】 |
| 私有 Repository | GitHub PAT（`--token` 或 `GITHUB_TOKEN`） | 【官方】 |

### 1.5 與一般 Git Repository 瀏覽方式的差異

| 面向 | GitHub / GitLab 網頁瀏覽 | `git clone` + IDE | Gitingest |
| --- | --- | --- | --- |
| 主要讀者 | 人 | 人 | LLM / AI Agent |
| 檔案呈現 | 逐檔點選 | 逐檔開啟 | 單一文字檔串接 |
| 結構概覽 | 需逐層展開 | IDE 檔案樹 | 自動產生 Tree 文字 |
| Token 資訊 | 無 | 無 | 有 |
| 過濾雜訊 | 無 | 無 | 有 |
| 可直接貼給 AI | 否 | 否 | 是 |

### 1.6 與 LLM Context Engineering 的關係

Context Engineering 是「在對的時間，把對的資訊，以對的格式提供給模型」。Gitingest 負責其中的 **「Codebase 原始資料擷取與整形」** 這一層：

```mermaid
flowchart LR
    A["Git Repository / 本機目錄"] --> B["Gitingest<br/>擷取 + 過濾 + 格式化"]
    B --> C["Digest 文字檔"]
    C --> D["Context 組裝<br/>（Prompt 範本、規格、限制）"]
    D --> E["AI Agent / LLM"]
    E --> F["分析報告 / 程式碼 / 文件"]
    F --> G["人工審查 + 編譯 + 測試"]
```

**圖說**：Gitingest 只負責 B 的部分；D（Prompt 與規格組裝）、E（AI 推理）、G（驗證）都需要其他工具與人員負責。企業導入時不可把 Gitingest 誤認為完整的 AI 開發平台。

### 1.7 在 AI-Assisted SDLC 的定位

| SDLC 階段 | Gitingest 角色 | 搭配工具 |
| --- | --- | --- |
| 需求分析 | 提供既有系統上下文給 SA | AI Agent、需求規格範本 |
| 系統設計 | 讓 AI 了解既有架構與共用元件 | ArchUnit、架構文件 |
| 開發 | 提供 Coding Standards 與範例程式 | GitHub Copilot、Claude Code、Codex |
| 測試 | 提供受測程式碼與既有測試 | JUnit、Vitest、Playwright |
| Code Review | 提供變更前後模組上下文 | AI Code Review、SonarQube |
| 維運 / 升級 | 提供升級前現況快照 | OpenRewrite、Migration Guide |

### 1.8 適合與不適合的使用情境

**適合**：

1. 中小型 Repository（Token 數可放入目標模型 Context Window）。
2. 大型 Repository 的「特定子目錄或模組」。
3. 快速了解陌生開源專案。
4. 為 AI 建立一次性、可重現的程式碼快照。
5. 逆向工程初期的整體盤點。

**不適合**：

1. 數百萬行等級的 Monorepo 全量送入單一 Prompt。
2. 需要語意檢索（RAG）或符號級導航的情境，應改用 Repository Map、Code Graph 或 IDE 內建索引。
3. 需要 Runtime 行為（實際呼叫鏈、SQL 執行計畫、Message 流量）的分析。
4. 二進位檔、圖片、資料庫內容（預設即被忽略）。
5. 未經核准就把機敏程式碼送到公開網站。

### 1.9 MIT License 與企業使用注意事項

| 項目 | 說明 |
| --- | --- |
| 使用 | 可商業使用、修改、散布、再授權 |
| 義務 | 散布時需保留原著作權聲明與授權文字 |
| 擔保 | **無任何擔保**（AS IS），官方不提供 SLA |
| 企業注意 | 1. 自行託管時 Gitingest 的相依套件授權須一併盤點（FastAPI、boto3、sentry-sdk、tiktoken 等）。<br/>2. Digest 內容是「貴公司原始碼」，其著作權與機密等級不因工具為 MIT 而改變。<br/>3. 若修改原始碼後對外提供服務，需保留 LICENSE。 |

### 1.10 優缺點與限制

| 類型 | 內容 |
| --- | --- |
| **優點** | 安裝簡單（`pip install gitingest`）、輸出格式直觀、有 Token 估算、CLI 與 Python API 一致、支援私有 GitHub Repository、可 Docker 自架 |
| **缺點** | 輸出為單一大型純文字、無語意壓縮（不像 Repomix `--compress` 或 Aider Repository Map）、無內建 Secret 掃描、Web UI 一次只能設定一種 Pattern 類型 |
| **內建上限**【官方】 | 單檔上限 10 MB（`MAX_FILE_SIZE`）、目錄深度 20（`MAX_DIRECTORY_DEPTH`）、檔案數 10,000（`MAX_FILES`）、總大小 500 MB（`MAX_TOTAL_SIZE_BYTES`）、預設逾時 60 秒（`DEFAULT_TIMEOUT`） |
| **專案活躍度風險** | GitHub 最新 Release 為 0.3.1（2025-07-31），`main` 分支最後一批功能 Commit（如 gitpython 改寫 #504）亦在 2025 年；PyPI 標示 `Development Status :: 3 - Alpha`。截至 2026-11-30 研究日，**已超過一年未發布新版本**。 |

> **注意（專案活躍度）**：企業導入時應把 Gitingest 視為「可替換的工具元件」，而非長期依賴的平台。建議：
>
> 1. 鎖定版本（`gitingest==0.3.1`）並保留內部 Wheel 或 Image 備份。
> 2. 每季檢視官方 Repository 活動與 Issue。
> 3. 在第 17 章評估 Repomix 等替代方案，保留切換能力。

**本章實務案例**：架構組在 PoC 前先用 `gitingest https://github.com/coderamp-labs/gitingest -o gitingest-self.txt` 讓 AI 分析 Gitingest 自己的原始碼，同時驗證工具輸出格式與 Token 規模，一舉兩得。

**本章注意事項**：Gitingest 是「上下文擷取工具」，不是「理解工具」；AI 的理解品質取決於過濾策略、Prompt 設計與人工驗證。

---

## 第 2 章：Gitingest 系統架構與運作原理

本章依官方 `main` 分支原始碼（對應 0.3.1 之後）整理，模組名稱皆為實際檔名。

### 2.1 系統整體架構

Gitingest 由兩大套件組成：

| 套件 | 路徑 | 角色 |
| --- | --- | --- |
| `gitingest` | `src/gitingest/` | 核心函式庫與 CLI，可單獨 `pip install gitingest` 使用 |
| `server` | `src/server/` | FastAPI Web Server，需 `pip install gitingest[server]`，提供 Web UI 與 REST API |

```mermaid
flowchart TB
    subgraph Client["使用端"]
        U1["瀏覽器 Web UI"]
        U2["Browser Extension"]
        U3["CLI: gitingest"]
        U4["Python: ingest / ingest_async"]
        U5["REST Client / AI Agent"]
    end

    subgraph Server["src/server（FastAPI）"]
        M["main.py<br/>TrustedHostMiddleware / slowapi / Sentry"]
        R1["routers/index.py"]
        R2["routers/ingest.py<br/>/api/ingest"]
        R3["routers/dynamic.py<br/>/{user}/{repo}"]
        QP["query_processor.py"]
        S3U["s3_utils.py"]
        MET["metrics_server.py<br/>Prometheus :9090"]
    end

    subgraph Core["src/gitingest（核心）"]
        EP["entrypoint.py<br/>ingest_async"]
        QPar["query_parser.py"]
        CL["clone.py（GitPython）"]
        ING["ingestion.py"]
        OF["output_formatter.py<br/>tiktoken"]
        UT["utils/<br/>ignore_patterns / pattern_utils / auth"]
    end

    U1 --> M
    U2 --> M
    U5 --> M
    M --> R1 & R2 & R3
    R2 --> QP
    R3 --> QP
    QP --> EP
    QP --> S3U
    U3 --> EP
    U4 --> EP
    EP --> QPar --> CL
    EP --> UT
    EP --> ING --> OF
    M -.-> MET
```

**圖說**：CLI 與 Python API 直接呼叫核心的 `ingest_async()`；Web UI 與 REST API 則經過 FastAPI 的 Router，再由 `query_processor.py` 呼叫核心流程。兩者共用同一套解析、Clone、過濾與格式化邏輯，因此 CLI 與網站的輸出格式一致。

### 2.2 Web UI 架構

| 元件 | 技術 | 說明 |
| --- | --- | --- |
| 頁面樣板 | Jinja2（`src/server/templates/`） | 首頁、Repository 頁、Swagger UI 樣板 |
| 樣式 | Tailwind CSS | 0.2.0 起加入 Tailwind Pipeline |
| 前端腳本 | JavaScript（`src/static/js/`） | Max File Size 滑桿（對數刻度）、Pattern 選擇、結果複製 |
| 靜態檔 | `/static` | 由 `StaticFiles` 掛載 |
| 版本顯示 | `APP_VERSION`、`APP_VERSION_URL` | 0.3.x 起頁尾顯示版本 |

Web UI 表單欄位對應 `QueryForm` / `IngestRequest`：`input_text`、`max_file_size`（KB）、`pattern_type`（`include` 或 `exclude`）、`pattern`、`token`。

> **注意**：Web UI 與 REST API 一次只能指定「一種」Pattern 類型（include 或 exclude），但 `pattern` 字串可用逗號或空白分隔多個 Pattern；CLI / Python API 則可同時指定 Include 與 Exclude。

### 2.3 Backend Server 架構

`src/server/main.py` 啟動流程【官方】：

1. `load_dotenv()` 讀取 `.env`。
2. 若設定 `GITINGEST_SENTRY_ENABLED` 且有 `GITINGEST_SENTRY_DSN`，初始化 Sentry。
3. 建立 `FastAPI(docs_url=None, redoc_url=None)`，掛上 slowapi Rate Limiter。
4. 若設定 `GITINGEST_METRICS_ENABLED`，以背景執行緒啟動 Prometheus Metrics Server。
5. 掛載 `/static`。
6. 依 `ALLOWED_HOSTS` 加入 `TrustedHostMiddleware`。
7. 註冊 `index`、`ingest`、`dynamic` 三個 Router。

啟動指令為 `python -m server`（Dockerfile 的 `CMD`）。

### 2.4 API Router

| Method | Path | 說明 | Rate Limit |
| --- | --- | --- | --- |
| GET | `/health` | 健康檢查，回傳 `{"status": "healthy"}` | 無 |
| HEAD | `/` | 輕量存活檢查 | 無 |
| GET | `/llms.txt` | 提供給 LLM 的網站說明 | 無 |
| GET | `/docs` | 自訂 Swagger UI | 無 |
| GET | `/api` | OpenAPI JSON | 無 |
| POST | `/api/ingest` | 以 JSON Body 執行 Ingest | `10/minute` |
| GET | `/api/{user}/{repository}` | 以 Query String 執行 Ingest（GitHub） | `10/minute` |
| GET | `/api/download/file/{ingest_id}` | 下載本機暫存 Digest（啟用 S3 時回 503） | 無 |
| GET | `/{user}/{repo}...` | Web 版 Repository 頁面（`routers/dynamic.py`） | 【待確認】 |

`POST /api/ingest` Request Body【官方】：

```json
{
  "input_text": "https://github.com/coderamp-labs/gitingest",
  "max_file_size": 5120,
  "pattern_type": "exclude",
  "pattern": "tests/ docs/",
  "token": null
}
```

- `max_file_size`：單位 **KB**，範圍 1～102400（`MAX_FILE_SIZE_KB = 100 MB`）；Web 預設 5120 KB。
- 成功回應欄位：`repo_url`、`short_repo_url`、`summary`、`digest_url`、`tree`、`content`、`default_max_file_size`、`pattern_type`、`pattern`。
- 失敗回應欄位：`error`。

### 2.5 Repository URL Parser

`gitingest/query_parser.py` 與 `utils/query_parser_utils.py` 負責解析輸入：

| 輸入格式 | 範例 | 處理方式 |
| --- | --- | --- |
| 完整 URL | `https://github.com/user/repo` | 驗證 Scheme（僅 http / https）與 Host |
| 無 Scheme 的 Host 路徑 | `github.com/user/repo` | 補上 `https://` |
| Slug | `user/repo` | 依序嘗試 `KNOWN_GIT_HOSTS` 找到存在的 Repository |
| 含 Branch / Tag / Subpath | `.../tree/main/src/utils` | 解析 `tree` / `blob` 類型與子路徑 |
| 單一檔案 | `.../blob/main/README.md` | 只輸出單檔 |
| 本機路徑 | `D:\developer\repos\app` | 走 `parse_local_dir_path()` |

`KNOWN_GIT_HOSTS`【官方】：`github.com`、`gitlab.com`、`bitbucket.org`、`gitea.com`、`codeberg.org`、`gist.github.com`。

自架 Git Server 判斷規則（`_looks_like_git_host`）【官方】：Host 以 `git.`、`gitlab.` 或 `github.` 開頭者視為 Git Host，例如 `gitlab.company.com`、`git.company.local`、`github.company.com`（GitHub Enterprise）。**不符合此命名的內部 Git Server 會出現 `Unknown domain` 錯誤**，此時應改為先 `git clone` 到本機再以本機目錄方式處理。

### 2.6 Git Clone 與 Repository 存取

`clone.py` 自 #504 起改用 **GitPython**【官方】：

- 先以 `ls-remote` 類操作確認 Repository 存在並解析 Ref 為 Commit SHA。
- 預設進行淺層（Shallow）Clone；指定 Subpath 時使用 Partial Clone / Sparse Checkout（0.1.4 起）。
- 指定 Tag 時 Tag 優先於 Branch（`_override_branch_and_tag()` 會發出警告）。
- 遠端 Repository 會 Clone 到暫存目錄，處理完以 `shutil.rmtree()` 刪除（`_clone_repo_if_remote()` 的 `finally` 區塊）。
- Windows 若未啟用 Git Long Path，會發出警告但不中止（0.2.0）。

> 【待確認】Shallow Clone 深度、Sparse Checkout 細節請以 `clone.py` 與 `utils/git_utils.py` 實際原始碼為準。

### 2.7 Local Directory Processing

本機路徑不經 Clone，直接以 `parse_local_dir_path()` 建立 `IngestionQuery`，之後與遠端流程相同。**本機模式不會刪除來源目錄**，只讀取檔案。

### 2.8 File Filtering

過濾順序【官方】（`entrypoint.py` + `pattern_utils.py` + `ingestion.py`）：

```mermaid
flowchart TD
    A["DEFAULT_IGNORE_PATTERNS<br/>內建忽略清單"] --> B["加入 exclude_patterns"]
    B --> C{"有 include_patterns?"}
    C -- 是 --> D["從忽略清單中移除<br/>與 include 完全相同的字串"]
    C -- 否 --> E["include = None"]
    D --> F{"include_gitignored?"}
    E --> F
    F -- 否 --> G["載入所有 .gitignore 與<br/>.gitingestignore 規則"]
    F -- 是 --> H["略過 gitignore"]
    G --> I["逐一走訪檔案"]
    H --> I
    I --> J{"符合忽略規則?"}
    J -- 是 --> X["略過"]
    J -- 否 --> K{"有 include 且不符合?"}
    K -- 是 --> X
    K -- 否 --> L{"檔案大於 max_file_size?"}
    L -- 是 --> X
    L -- 否 --> M["納入 Digest"]
```

**圖說重點**：

1. Pattern 採 **gitwildmatch** 語法（`pathspec` 套件），比對對象是「相對於 Repository 根目錄的路徑」。
2. Include Pattern 只會把「字面完全相同」的預設忽略規則移除；例如 `-i "*.gradle"` 會解除預設的 `*.gradle` 忽略。
3. `.gitignore` / `.gitingestignore` 規則是在 Include 處理之後才加入，因此 **Include 無法覆寫 `.gitignore`**，必須改用 `--include-gitignored`。
4. 目錄在 Include 判斷時一律保留，以便走訪子目錄；最後沒有任何子檔案的目錄不會出現在 Tree。

### 2.9 File Processing

`ingestion.py` 的 `_process_node()` 與 `_process_file()`：

- 超過 `max_file_size` 的檔案直接略過（記錄 debug log）。
- 檔案數達 `MAX_FILES`（10,000）或總大小達 `MAX_TOTAL_SIZE_BYTES`（500 MB）後停止納入，並記錄 warning。
- 目錄深度超過 `MAX_DIRECTORY_DEPTH`（20）停止往下走訪。
- Symlink 以節點記錄，Tree 中顯示 `name -> target`。
- 檔案編碼：支援 UTF-8 與 UTF-16 BOM（0.1.5）；非文字檔的判斷與顯示方式【待確認】（實作位於 `schemas/filesystem.py`）。

> **注意**：達到上限時 **不會報錯**，只會在 Log 中出現 warning，Digest 可能「靜默地不完整」。大型 Repository 一定要檢查 Summary 的 `Files analyzed` 是否合理。

### 2.10 Directory Tree Generator

`_create_tree_structure()` 遞迴產生 ASCII Tree，範例：

```text
Directory structure:
└── order-service/
    ├── pom.xml
    └── src/
        └── main/
            ├── java/
            │   └── com/
            │       └── bank/
            │           └── order/
            │               ├── OrderApplication.java
            │               └── OrderController.java
            └── resources/
                └── application.yml
```

### 2.11 Token Counter

- 使用 `tiktoken.get_encoding("o200k_base")`（GPT-4o 系列 Tokenizer）【官方】。
- 計算對象是 `tree + content`。
- 顯示格式：小於 1,000 顯示原數字；`>= 1,000` 顯示 `x.xk`；`>= 1,000,000` 顯示 `x.xM`。
- 若下載 Tokenizer 失敗（SSL / 網路錯誤），**不會中斷**，只是 Summary 中不會出現 `Estimated tokens`（0.3.0 修正）。

> **注意**：`o200k_base` 是 OpenAI 模型的 Tokenizer，Claude、Gemini 的實際 Token 數會有差異，僅能作為「量級參考」。另外，tiktoken 首次使用需下載編碼檔，企業內網需處理 Proxy（見第 3.12 節）。

### 2.12 Digest Output Formatter

Summary 範例（依 `format_node()` 實作）：

```text
Repository: coderamp-labs/gitingest
Commit: 4e259a02fe72115bee538271622f1234a81c8e1a
Files analyzed: 68

Estimated tokens: 120.5k
```

- 本機目錄會顯示 `Directory: <slug>`。
- Branch 不是 `main` / `master` 時顯示 `Branch:`；有 Tag 時顯示 `Tag:`；有 Subpath 時顯示 `Subpath:`。
- 單檔模式顯示 `File:` 與 `Lines:`。

寫出檔案時的格式為 `tree + "\n" + content`（`_write_output()`），**Summary 不會寫入輸出檔**，CLI 會把 Summary 顯示在終端機。

Content 區段中每個檔案以分隔線與 `FILE:` 標頭開始（格式由 `schemas/filesystem.py` 的 `content_string` 產生，已於 2026-11-30 以 0.3.1 實測確認）：

```text
================================================
FILE: src/main/java/com/bank/order/OrderController.java
================================================
package com.bank.order;
...
```

> **實務建議**【企業整合建議】：若希望 AI 看得到 Summary，可用 Python API 自行把 `summary` 寫在檔案最前面（第 6 章範例）。

### 2.13 Output Download

| 模式 | 行為 |
| --- | --- |
| 本機暫存（預設） | Digest 寫入 `TMP_BASE_PATH/<ingest_id>/*.txt`，由 `/api/download/file/{ingest_id}` 下載；會檢查路徑是否在 `TMP_BASE_PATH` 內以防 Path Traversal |
| S3 模式（`S3_ENABLED=true`） | Digest 上傳至 S3 / MinIO，回應中的 `digest_url` 為 S3 URL；本機下載端點回 503 |

### 2.14 Temporary File 與 Storage 管理

- `TMP_BASE_PATH = Path(tempfile.gettempdir()) / "gitingest"`【官方】。
  - Windows：通常為 `%TEMP%\gitingest`。
  - Linux 容器：`/tmp/gitingest`。
- 遠端 Clone 目錄在處理完成後刪除（0.2.0 / 0.3.0 皆有清理相關修正）。
- Server 端的 Digest 暫存檔清理策略【待確認】，自架時應以排程另行清理（第 12 章）。
- 0.3.0 起支援 **Cached Digest**：同一 Repository / Commit / Subpath 可直接回傳快取（S3 模式）【官方，細節待確認】。

### 2.15 Docker 與 Docker Compose 架構

官方 `Dockerfile` 重點【官方】：

| 項目 | 內容 |
| --- | --- |
| Base Image | `python:3.13.5-slim`（以 SHA256 Digest 固定） |
| 建置方式 | 多階段建置：Stage 1 安裝 `.[server,mcp]`，Stage 2 複製 site-packages |
| 執行身分 | `appuser`（UID / GID 預設 1000） |
| 安裝工具 | `git`、`curl` |
| 對外 Port | `8000`（Web）、`9090`（Metrics） |
| 啟動 | `CMD ["python", "-m", "server"]` |
| HEALTHCHECK | **未定義**（需自行補上） |

> 【待確認】Dockerfile 安裝 `.[server,mcp]`，但 0.3.1 `pyproject.toml` 與 PyPI 只列出 `dev`、`server` 兩個 extras，`mcp` extra 在 `main` 分支是否存在需實際建置確認。

官方 `compose.yml` 重點：

| Service | Profile | 說明 |
| --- | --- | --- |
| `app` | `prod` | 使用 `ghcr.io/coderamp-labs/gitingest:latest`、`restart: unless-stopped` |
| `app-dev` | `dev` | 本機建置、掛載 `./src:/app:ro`、`DEBUG=true`、`LOG_LEVEL=DEBUG`、`RELOAD=true` |
| `minio` | `dev` | S3 相容儲存，Port 9000 / 9001，預設帳密 `minioadmin` |
| `minio-setup` | `dev` | 以 `minio/mc` 建立 Bucket 與帳號 |

```mermaid
flowchart LR
    subgraph Host["Docker Host"]
        subgraph Prod["profile: prod"]
            APP["app<br/>ghcr.io/coderamp-labs/gitingest:latest<br/>:8000 / :9090"]
        end
        subgraph Dev["profile: dev"]
            APPD["app-dev<br/>本機 build + ./src 掛載"]
            MINIO["minio<br/>:9000 API / :9001 Console"]
            SETUP["minio-setup<br/>建立 Bucket"]
            VOL[("minio-data volume")]
        end
    end
    User["使用者瀏覽器"] -->|"APP_WEB_BIND:8000"| APP
    User --> APPD
    APPD -->|"S3 API"| MINIO
    SETUP --> MINIO
    MINIO --- VOL
    Prom["Prometheus"] -->|":9090"| APP
```

**圖說**：官方 `prod` Profile 只有應用程式容器，沒有 S3；`dev` Profile 才附帶 MinIO。企業正式環境的 S3 / MinIO 必須自行規劃（第 12 章）。

### 2.16 Metrics、Logging、Error Tracking

| 項目 | 實作 | 設定 |
| --- | --- | --- |
| Metrics | `prometheus-client`，計數器 `gitingest_ingest_total`（Labels：`status`、`url`） | `GITINGEST_METRICS_ENABLED`（設任何值即啟用）、`GITINGEST_METRICS_HOST`、`GITINGEST_METRICS_PORT` |
| Logging | loguru（0.3.0），以 `get_logger(__name__)` 取得；攔截標準 logging | `LOG_LEVEL`（dev Profile 使用）【細節待確認】 |
| Error Tracking | Sentry SDK（FastAPI Integration） | `GITINGEST_SENTRY_*` |
| Analytics | 官方網站使用 PostHog | 自架時是否送出【待確認】，建議阻擋外連 |

> **注意**：`gitingest_ingest_total` 的 `url` Label 會記錄 Repository URL（截斷 255 字元），私有 Repository 名稱可能出現在 Metrics 中，Prometheus 存取需管控。

### 2.17 Environment Variables 總表

| 變數 | 預設值 | 用途 | 來源 |
| --- | --- | --- | --- |
| `ALLOWED_HOSTS` | `gitingest.com,*.gitingest.com,localhost,127.0.0.1` | TrustedHostMiddleware 白名單 | README / main.py |
| `GITHUB_TOKEN` | 無 | 私有 Repository PAT | CLI / API |
| `GITINGEST_METRICS_ENABLED` | 未設定（compose 預設 `true`） | 啟用 Prometheus | main.py |
| `GITINGEST_METRICS_HOST` | `127.0.0.1`（compose 為 `0.0.0.0`） | Metrics 綁定位址 | main.py |
| `GITINGEST_METRICS_PORT` | `9090` | Metrics Port | main.py |
| `GITINGEST_SENTRY_ENABLED` | 未設定 | 啟用 Sentry | main.py |
| `GITINGEST_SENTRY_DSN` | 無 | Sentry DSN | main.py |
| `GITINGEST_SENTRY_TRACES_SAMPLE_RATE` | `1.0` | Trace 取樣率 | main.py |
| `GITINGEST_SENTRY_PROFILE_SESSION_SAMPLE_RATE` | `1.0` | Profile 取樣率 | main.py |
| `GITINGEST_SENTRY_PROFILE_LIFECYCLE` | `trace` | `manual` 或 `trace` | main.py |
| `GITINGEST_SENTRY_SEND_DEFAULT_PII` | `true` | 是否送出 PII（Header、IP） | main.py |
| `GITINGEST_SENTRY_ENVIRONMENT` | 空字串 | Sentry 環境名稱 | main.py |
| `S3_ENABLED` | 未設定 | 啟用 S3 儲存 Digest | .env.example |
| `S3_ENDPOINT` | 無 | S3 / MinIO 端點 | .env.example |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | 無（dev：`gitingest` / `gitingest123`） | S3 憑證 | .env.example |
| `S3_BUCKET_NAME` | `gitingest-bucket` | Bucket 名稱 | .env.example |
| `S3_REGION` | `us-east-1` | Region | .env.example |
| `S3_DIRECTORY_PREFIX` | 無 | 物件路徑前綴 | README |
| `S3_ALIAS_HOST` | `127.0.0.1:9000/gitingest-bucket` | 對外提供 Digest 的 URL 前綴 | README |
| `APP_WEB_BIND` | `8000` | compose Host Port | compose.yml |
| `APP_REPOSITORY` / `APP_VERSION` / `APP_VERSION_URL` | Repo URL / `unknown` | 頁尾版本資訊 | Dockerfile / server_config.py |
| `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` | `minioadmin` | MinIO 管理帳密（dev） | compose.yml |

> **企業資安重點**：`GITINGEST_SENTRY_SEND_DEFAULT_PII` 預設為 `true`，企業環境必須明確設為 `false`；`minioadmin` 與 `gitingest123` 等預設帳密只可用於本機開發。

### 2.18 Repository Ingestion 完整流程

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 工程師
    participant CLI as gitingest CLI
    participant EP as entrypoint.ingest_async
    participant QP as query_parser
    participant Git as clone.py / GitPython
    participant ING as ingestion.ingest_query
    participant OF as output_formatter
    participant FS as 暫存目錄

    Dev->>CLI: gitingest URL -i -e -o
    CLI->>EP: 傳入 source 與參數
    EP->>EP: resolve_token 讀取 GITHUB_TOKEN
    EP->>QP: parse_remote_repo 或 parse_local_dir_path
    QP-->>EP: IngestionQuery
    EP->>EP: process_patterns 合併忽略與包含規則
    alt 遠端 Repository
        EP->>Git: clone_repo 淺層 Clone
        Git->>FS: 寫入暫存目錄
    end
    EP->>EP: 載入 .gitignore 與 .gitingestignore
    EP->>ING: ingest_query
    ING->>ING: 走訪目錄 過濾 檢查上限
    ING->>OF: format_node
    OF-->>EP: summary tree content
    EP->>FS: 寫出 digest.txt
    EP->>FS: 刪除 Clone 暫存目錄
    EP-->>CLI: 回傳結果
    CLI-->>Dev: 顯示 Summary
```

**圖說**：遠端與本機唯一的差異是「是否 Clone」；過濾、走訪、格式化完全共用。刪除暫存目錄寫在 `finally` 區塊，即使中途失敗也會嘗試清理。

### 2.19 使用者操作流程（Web UI）

```mermaid
sequenceDiagram
    autonumber
    actor User as 使用者
    participant Web as Web UI
    participant API as FastAPI /api/ingest
    participant Core as gitingest 核心
    participant Store as 暫存目錄或 S3

    User->>Web: 輸入 Repo URL 調整 Max Size 設定 Pattern
    User->>Web: 選填 PAT
    Web->>API: POST JSON
    API->>API: Rate Limit 每分鐘 10 次
    API->>Core: 執行 Ingest
    Core-->>API: summary tree content
    API->>Store: 儲存 Digest
    API-->>Web: JSON 含 digest_url
    Web-->>User: 顯示 Summary Tree Content
    User->>Store: 下載或複製 Digest
```

### 2.20 主要模組職責表

| 模組 | 路徑 | 職責 |
| --- | --- | --- |
| CLI | `gitingest/__main__.py` | 以 Click 定義參數、呼叫 `ingest_async`、輸出 Summary |
| Entrypoint | `gitingest/entrypoint.py` | `ingest()` / `ingest_async()`、Token 解析、Branch / Tag 覆寫、gitignore 套用、寫出檔案 |
| Query Parser | `gitingest/query_parser.py`、`utils/query_parser_utils.py` | URL / Slug / 本機路徑解析、Host 驗證 |
| Clone | `gitingest/clone.py`、`utils/git_utils.py` | GitPython Clone、Ref 解析、Repository 存在檢查 |
| Ingestion | `gitingest/ingestion.py`、`utils/ingestion_utils.py` | 走訪、過濾、上限檢查 |
| Formatter | `gitingest/output_formatter.py` | Summary、Tree、Content、Token 估算 |
| Config | `gitingest/config.py` | 上限常數、輸出檔名、暫存路徑 |
| Patterns | `utils/ignore_patterns.py`、`utils/pattern_utils.py` | 內建忽略清單、ignore 檔解析、Pattern 正規化 |
| Auth | `utils/auth.py` | `resolve_token()` |
| Schemas | `gitingest/schemas/` | `IngestionQuery`、`FileSystemNode` 等資料模型 |
| Server Main | `server/main.py` | FastAPI App、Middleware、Health、Docs |
| Routers | `server/routers/` | `index`、`ingest`、`dynamic` |
| Query Processor | `server/query_processor.py` | Server 端 Ingest 處理、Cache |
| S3 Utils | `server/s3_utils.py` | S3 上傳、快取查詢 |
| Metrics | `server/metrics_server.py` | Prometheus Exporter |
| Server Config | `server/server_config.py` | `DEFAULT_FILE_SIZE_KB`、`MAX_FILE_SIZE_KB`、範例 Repository、版本資訊 |

**本章實務案例**：資安組審查自架方案時，依 2.4 與 2.17 節整理「對外端點清單」與「必改環境變數清單」，作為上線檢核表的基礎。

**本章注意事項**：本章架構以 0.3.1 之後的 `main` 分支為準；升級版本時須重新比對 `config.py`、`ignore_patterns.py`、`compose.yml` 與 `.env.example`。

---

## 第 3 章：安裝環境與前置準備

### 3.1 Python 環境需求

| 項目 | 需求 | 本公司建議 |
| --- | --- | --- |
| Python 版本 | `>= 3.8`【官方】 | **Python 3.12 或 3.13**（官方 Docker Image 使用 3.13.5） |
| 套件管理 | pip / pipx | 個人 CLI 用 pipx；自動化腳本用 venv + pip |
| Git | CLI 遠端模式需要 Git（GitPython 會呼叫 `git` 執行檔） | Git for Windows 2.45 以上 |
| 網路 | 存取 Git Host、PyPI、tiktoken 編碼檔下載 | 透過公司 Proxy |

> **注意**：Python 3.8 已於 2024-10 結束官方支援（EOL），企業環境請勿使用。

### 3.2 pip 安裝

```powershell
# 確認 Python 版本
python --version

# 升級 pip
python -m pip install --upgrade pip

# 安裝 Gitingest（鎖定版本）
python -m pip install "gitingest==0.3.1"

# 驗證
gitingest --help
```

**預期輸出**：顯示 `Usage: gitingest [OPTIONS] [SOURCE]` 與參數清單。

### 3.3 pipx 安裝

pipx 會為每個 CLI 建立獨立虛擬環境，避免污染全域套件，是官方 README 建議的方式。

```powershell
# 安裝 pipx（使用者範圍）
python -m pip install --user pipx
python -m pipx ensurepath

# 重新開啟 PowerShell 後
pipx install "gitingest==0.3.1"
gitingest --help

# 升級 / 移除
pipx upgrade gitingest
pipx uninstall gitingest
```

若希望 pipx 的虛擬環境放在 D 槽：

```powershell
# 於安裝 pipx 套件前設定（使用者層級環境變數）
[Environment]::SetEnvironmentVariable("PIPX_HOME", "D:\tools\pipx", "User")
[Environment]::SetEnvironmentVariable("PIPX_BIN_DIR", "D:\tools\pipx\bin", "User")
```

### 3.4 Python Virtual Environment

自動化腳本（第 6 章）建議使用專案專屬 venv：

```powershell
New-Item -ItemType Directory -Force -Path D:\tools\gitingest-runner | Out-Null
Set-Location D:\tools\gitingest-runner

python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install "gitingest==0.3.1"
python -m pip freeze > requirements.lock.txt
```

Linux / macOS：

```bash
mkdir -p ~/tools/gitingest-runner && cd ~/tools/gitingest-runner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "gitingest==0.3.1"
python -m pip freeze > requirements.lock.txt
```

### 3.5 Windows 10 / Windows 11

1. 安裝 Python：建議使用 `winget` 並安裝到 D 槽。

   ```powershell
   winget install --id Python.Python.3.13 --location "D:\tools\Python313"
   ```

2. 安裝 Git for Windows 並啟用 Long Path（Gitingest 0.2.0 起會在未啟用時警告）：

   ```powershell
   winget install --id Git.Git
   git config --global core.longpaths true
   ```

3. 系統層級 Long Path（需系統管理員，請由 IT 執行）：

   ```powershell
   # 由系統管理員執行
   New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
     -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
   ```

4. 將暫存目錄移到 D 槽（可選，避免大型 Repository Clone 佔用 C 槽）：

   ```powershell
   New-Item -ItemType Directory -Force -Path D:\tmp | Out-Null
   $env:TEMP = "D:\tmp"; $env:TMP = "D:\tmp"
   ```

   Gitingest 的暫存路徑為 `tempfile.gettempdir()/gitingest`，會跟著 `TEMP` / `TMP` 變更。

5. 終端機編碼：Digest 含中文時建議使用 PowerShell 7 並設定 UTF-8：

   ```powershell
   [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
   $env:PYTHONUTF8 = "1"
   ```

### 3.6 Linux

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install -y python3 python3-venv python3-pip pipx git
pipx ensurepath
pipx install "gitingest==0.3.1"

# RHEL / Rocky
sudo dnf install -y python3.12 python3.12-pip git
python3.12 -m pip install --user pipx
python3.12 -m pipx ensurepath
pipx install "gitingest==0.3.1"
```

### 3.7 macOS

```bash
brew install python@3.13 pipx git
pipx ensurepath
pipx install "gitingest==0.3.1"
```

### 3.8 Docker

用途：自架 Gitingest Web Server（第 12 章）。

```powershell
# Docker Desktop 或 Rancher Desktop
docker version
docker info --format "{{.ServerVersion}}"

# 建議把 Docker Desktop 的 Disk Image Location 移到 D:\docker（Settings > Resources > Advanced）
```

### 3.9 Docker Compose

```powershell
docker compose version
```

官方 `compose.yml` 使用 `profiles`、YAML Anchor 與 `depends_on.condition: service_completed_successfully`，需要 Docker Compose v2。

### 3.10 Git 安裝與設定

```powershell
git --version
git config --global user.name  "王小明"
git config --global user.email "ming.wang@company.com.tw"
git config --global core.autocrlf true
git config --global core.longpaths true

# 企業 Repository 統一放在 D:\developer\repos
New-Item -ItemType Directory -Force -Path D:\developer\repos | Out-Null
```

### 3.11 GitHub PAT 設定

官方 README 連結建立的是 Classic PAT（`scopes=repo`）；**本公司建議改用 Fine-grained PAT，最小權限**：

| 設定項目 | 建議值 |
| --- | --- |
| Token 類型 | Fine-grained personal access token |
| Resource owner | 公司 Organization |
| Repository access | Only select repositories（只勾需要分析的 Repository） |
| Repository permissions | **Contents: Read-only**、Metadata: Read-only（自動） |
| Expiration | 30 天以內 |
| 命名 | `gitingest-<員編>-<用途>` |

在 PowerShell 中「僅於本次 Session」設定 Token，避免寫入檔案或歷史紀錄：

```powershell
# 以安全字串輸入，不會顯示在畫面與 PSReadLine 歷史
$secure = Read-Host "請輸入 GitHub PAT" -AsSecureString
$env:GITHUB_TOKEN = [System.Net.NetworkCredential]::new("", $secure).Password
Remove-Variable secure

# 使用完畢立即清除
Remove-Item Env:\GITHUB_TOKEN
```

Linux / macOS：

```bash
read -rsp "GitHub PAT: " GITHUB_TOKEN && export GITHUB_TOKEN && echo
# 使用完畢
unset GITHUB_TOKEN
```

> **嚴禁**：把 PAT 寫在指令列參數（`--token github_pat_...`）中執行於共用主機，因為指令列可能被 `ps`、Process Explorer 或 Shell History 看到；也嚴禁提交到 Git 或貼到 AI 對話。

### 3.12 Proxy / Firewall / DNS 注意事項

| 連線目的 | 目標 | 說明 |
| --- | --- | --- |
| 安裝套件 | `pypi.org`、`files.pythonhosted.org` | 或改用公司 Nexus / Artifactory PyPI Proxy |
| Clone | `github.com`、內部 GitLab | Git 走 `http.proxy` 設定 |
| Token 估算 | `openaipublic.blob.core.windows.net` | tiktoken 首次下載 `o200k_base` 編碼檔【待確認：以實際 tiktoken 版本為準】 |
| Docker Image | `ghcr.io` | 或同步到公司內部 Registry |

```powershell
# Proxy 設定（Session 層級）
$env:HTTP_PROXY  = "http://proxy.company.local:8080"
$env:HTTPS_PROXY = "http://proxy.company.local:8080"
$env:NO_PROXY    = "localhost,127.0.0.1,.company.local"

# pip 使用內部套件庫
python -m pip config set global.index-url https://nexus.company.local/repository/pypi-proxy/simple

# Git Proxy
git config --global http.proxy http://proxy.company.local:8080

# 公司 SSL 檢查（TLS Inspection）憑證
$env:REQUESTS_CA_BUNDLE = "D:\tools\certs\company-root-ca.pem"
$env:SSL_CERT_FILE      = "D:\tools\certs\company-root-ca.pem"
git config --global http.sslCAInfo "D:\tools\certs\company-root-ca.pem"
```

**tiktoken 離線使用**【企業整合建議】：在可連網機器先執行一次 Token 估算，將快取目錄複製到內網機器，並設定 `TIKTOKEN_CACHE_DIR`：

```powershell
$env:TIKTOKEN_CACHE_DIR = "D:\tools\tiktoken-cache"
python -c "import tiktoken; tiktoken.get_encoding('o200k_base')"
```

**本章實務案例**：某同仁在內網執行 Gitingest 時 Summary 沒有 `Estimated tokens`，原因是 tiktoken 下載被 Proxy 擋住；設定 `TIKTOKEN_CACHE_DIR` 並預先放入編碼檔後恢復正常。

**本章注意事項**：所有工具與 Repository 優先放在 `D:\developer` 或 `D:\tools`；PAT 只以 Session 環境變數使用，用完即清除。

---

## 第 4 章：Gitingest 安裝與設定實作

### 4.1 A. pip 安裝

| 項目 | 內容 |
| --- | --- |
| 安裝 | `python -m pip install "gitingest==0.3.1"` |
| 自架 Server 依賴 | `python -m pip install "gitingest[server]==0.3.1"`（FastAPI、uvicorn、boto3、prometheus-client、sentry-sdk、slowapi） |
| 執行 | `gitingest .` |
| 設定 | 透過 CLI 參數與 `GITHUB_TOKEN` |
| 預期輸出 | 目前目錄產生 `digest.txt`，終端機顯示 Summary |

常見錯誤：

| 錯誤訊息 | 原因 | 處理 |
| --- | --- | --- |
| `gitingest : 無法辨識 'gitingest' 詞彙` | Scripts 目錄不在 PATH | 改用 `python -m gitingest` 或將 `%APPDATA%\Python\Python313\Scripts` 加入 PATH |
| `ERROR: Could not find a version that satisfies` | 無法連線 PyPI | 設定 Proxy 或內部 index-url |
| `SSL: CERTIFICATE_VERIFY_FAILED` | TLS Inspection | 設定 `REQUESTS_CA_BUNDLE`、`pip config set global.cert` |

### 4.2 B. pipx 安裝

```powershell
pipx install "gitingest==0.3.1"
pipx list
gitingest --help
```

| 情境 | 處理 |
| --- | --- |
| `pipx` 找不到 | 執行 `python -m pipx ensurepath` 後重開終端機 |
| 要附加套件到 gitingest 的 venv | `pipx inject gitingest <套件>` |
| 版本回退 | `pipx install --force "gitingest==<版本>"` |

### 4.3 C. Python Package 安裝及呼叫

```python
from gitingest import ingest

summary, tree, content = ingest(r"D:\developer\repos\java_tutorial")
print(summary)
print(tree[:2000])
```

**預期輸出**：印出 `Directory: java_tutorial`、`Files analyzed: N`、`Estimated tokens: ...` 與目錄樹前段。

### 4.4 D. Docker 安裝及執行

官方 README 方式（自行建置）：

```powershell
Set-Location D:\developer\repos
git clone https://github.com/coderamp-labs/gitingest.git
Set-Location gitingest
git checkout v0.3.1

docker build -t gitingest:0.3.1 .
docker run -d --name gitingest -p 127.0.0.1:8000:8000 `
  -e ALLOWED_HOSTS="localhost,127.0.0.1" `
  gitingest:0.3.1

# 驗證
Invoke-RestMethod http://127.0.0.1:8000/health
```

**預期輸出**：`status : healthy`。

也可使用官方 Image（compose `prod` Profile 使用的來源）：

```powershell
docker pull ghcr.io/coderamp-labs/gitingest:latest
docker image inspect ghcr.io/coderamp-labs/gitingest:latest --format "{{index .RepoDigests 0}}"
```

> **注意**：`:latest` 不適合正式環境，應記下 `RepoDigests` 並以 `image@sha256:...` 固定，或同步到內部 Registry 後以版本 Tag 使用。

### 4.5 E. Docker Compose 部署

```powershell
Set-Location D:\developer\repos\gitingest

# 正式 Profile（拉 ghcr.io Image）
docker compose --profile prod up -d

# 開發 Profile（本機建置 + MinIO）
docker compose --profile dev up

# 查看狀態與 Log
docker compose --profile prod ps
docker compose --profile prod logs -f app
```

| 常見錯誤 | 原因 | 處理 |
| --- | --- | --- |
| `Bind for 0.0.0.0:8000 failed: port is already allocated` | Port 衝突 | 設定 `APP_WEB_BIND=8080` |
| `Invalid host header` / 400 | `ALLOWED_HOSTS` 未包含存取網域 | 在 `.env` 加入實際 Host |
| `minio-setup` 失敗 | MinIO 尚未 Healthy | 查看 `docker compose logs minio` |

### 4.6 F. 官方 Web UI 使用

1. 開啟 <https://gitingest.com/>，或把 GitHub URL 的 `github.com` 改成 `gitingest.com`：
   - `https://github.com/coderamp-labs/gitingest` → `https://gitingest.com/coderamp-labs/gitingest`
2. 介面元素：
   - Repository URL 輸入框。
   - **Pattern 類型下拉**（Exclude / Include）與 Pattern 輸入框。
   - **File Size 滑桿**（對數刻度，預設 5 MB，上限 100 MB）。
   - **PAT 欄位**（私有 Repository 用，有 Tooltip 說明）。
3. 結果區：Summary、Directory Structure、Files Content，可複製或下載。

| 操作注意事項 | 說明 |
| --- | --- |
| 只能處理「可由 gitingest.com 存取」的 Repository | 公司內網 GitLab 無法使用 |
| 私有 Repository | 雖可輸入 PAT，但 **PAT 與原始碼會送到第三方服務**，本公司禁止 |
| Rate Limit | API 每分鐘 10 次 |
| 快取 | 相同 Repository 可能回傳 Cached Digest（0.3.0 起） |

> **本公司規定**：官方網站只可用於 **公開開源 Repository** 的學習與技術評估。

### 4.7 G. Browser Extension 使用

| 項目 | 內容 |
| --- | --- |
| 原始碼 | <https://github.com/lcandy2/gitingest-extension>（社群開源，官方 README 推薦） |
| 支援瀏覽器 | Chrome、Firefox、Edge |
| 功能 | 在 GitHub Repository 頁面加入按鈕，一鍵開啟對應的 gitingest.com 頁面 |
| 本公司政策 | 屬於「瀏覽器擴充套件」，安裝需依公司軟體白名單申請；**不得用於私有 Repository** |

> 【待確認】Extension 是否支援自訂 Gitingest Server URL（指向企業自架站台），須以 Extension 最新版實測。

**本章實務案例**：新進同仁在個人電腦用 pipx 安裝 CLI；架構組在測試 VM 以 Docker 自架；PM 只使用自架站台的 Web UI。依角色選擇安裝方式，可減少支援負擔。

**本章注意事項**：所有安裝都必須鎖定版本；Docker Image 必須固定 Digest；官方網站只能處理公開 Repository。

---

## 第 5 章：Gitingest CLI 完整操作教學

### 5.1 CLI 參數總覽（0.3.1）【官方】

```text
Usage: gitingest [OPTIONS] [SOURCE]

  SOURCE                      本機目錄或 Git Repository URL（預設為 "."）

Options:
  -s, --max-size INTEGER      單檔大小上限（bytes），預設 10485760（10 MB）
  -e, --exclude-pattern TEXT  排除 Pattern（可重複）
  -i, --include-pattern TEXT  包含 Pattern（可重複）
  -b, --branch TEXT           要 Clone 的 Branch
  --include-gitignored        納入 .gitignore / .gitingestignore 排除的檔案
  --include-submodules        納入 Git Submodules
  -t, --token TEXT            GitHub PAT（未提供時讀取 GITHUB_TOKEN）
  -o, --output TEXT           輸出檔案（預設 digest.txt；"-" 表示 STDOUT）
  --help                      顯示說明
```

> **重要**：CLI **沒有 `--tag` 參數**。指定 Tag 有兩種方式：
>
> 1. 使用 URL：`https://github.com/<owner>/<repo>/tree/<tag>`。
> 2. 使用 Python API 的 `tag=` 參數（第 6 章）。
>
> 請勿使用網路文章中出現的 `--tag`、`--format`、`--max-tokens` 等不存在的參數。

### 5.2 基本使用

```powershell
# 1. 分析目前目錄，輸出 digest.txt
gitingest

# 2. 分析指定目錄
gitingest D:\developer\repos\java_tutorial
```

```bash
gitingest
gitingest ~/developer/repos/java_tutorial
```

**執行結果說明**：終端機顯示 `Analyzing source, output will be written to 'digest.txt'...`，接著是 loguru 的 `INFO` 處理紀錄，完成後顯示 `Analysis complete! Output written to: digest.txt` 與 Summary。實測輸出範例（0.3.1）：

```text
Summary:
Directory: d:\developer\repos\java_tutorial\tools\markdown
Files analyzed: 3

Estimated tokens: 2.1k
```

> 首次執行時 tiktoken 需下載編碼檔，在公司 Proxy 環境下實測可能延遲數十秒；預先設定 `TIKTOKEN_CACHE_DIR` 可避免（第 3.12 節）。

### 5.3 GitHub URL

```powershell
# 3. 公開 Repository
gitingest https://github.com/coderamp-labs/gitingest -o D:\developer\digests\gitingest.txt

# 4. 使用 Slug（會依序嘗試 github.com、gitlab.com 等已知 Host）
gitingest coderamp-labs/gitingest -o gitingest.txt
```

> **建議**：企業內一律使用完整 URL，避免 Slug 被解析到非預期的 Host。

### 5.4 Local Directory

```powershell
# 5. 先 Clone 再分析本機目錄（企業私有 Repository 建議方式）
git clone https://gitlab.company.local/core/order-service.git D:\developer\repos\order-service
gitingest D:\developer\repos\order-service -o D:\developer\digests\order-service.txt
```

**優點**：Git 認證由公司既有機制（SSH Key、Git Credential Manager）處理，Gitingest 完全不需要 Token。

### 5.5 指定 Branch

```powershell
# 6. 指定 Branch
gitingest https://github.com/coderamp-labs/gitingest -b main -o gitingest-main.txt

# 也可寫在 URL 中
gitingest https://github.com/coderamp-labs/gitingest/tree/main -o gitingest-main.txt
```

若 URL 與 `-b` 指定不同 Branch，以 `-b` 為準並輸出警告。

### 5.6 指定 Tag

```powershell
# 7. 以 URL 指定 Tag（CLI 無 --tag）
gitingest https://github.com/coderamp-labs/gitingest/tree/v0.3.1 -o gitingest-v0.3.1.txt
```

```bash
gitingest https://github.com/coderamp-labs/gitingest/tree/v0.3.1 -o gitingest-v0.3.1.txt
```

> 【待確認】Tag 名稱含 `/`（例如 `release/2026.11`）時 URL 解析可能失敗，建議改用 Python API 的 `tag=`。

### 5.7 指定 Subdirectory

```powershell
# 8. 只分析子目錄
gitingest https://github.com/coderamp-labs/gitingest/tree/main/src/gitingest/utils -o gitingest-utils.txt

# 本機目錄直接指定子路徑
gitingest D:\developer\repos\order-service\src\main\java -o order-java.txt
```

### 5.8 Private Repository

```powershell
# 9. 使用環境變數（建議）
$secure = Read-Host "GitHub PAT" -AsSecureString
$env:GITHUB_TOKEN = [System.Net.NetworkCredential]::new("", $secure).Password
gitingest https://github.com/company-org/private-repo -o private-repo.txt
Remove-Item Env:\GITHUB_TOKEN
```

```bash
read -rsp "GitHub PAT: " GITHUB_TOKEN && export GITHUB_TOKEN && echo
gitingest https://github.com/company-org/private-repo -o private-repo.txt
unset GITHUB_TOKEN
```

| Git Server | Token 支援 | 建議 |
| --- | --- | --- |
| GitHub.com / GitHub Enterprise（`github.*`） | PAT【官方】 | 環境變數 + Fine-grained PAT |
| GitLab.com / 自架 GitLab（`gitlab.*`） | 依原始碼，存在性檢查只對 `github.` 網域送出 Token；GitLab 私有 Repository 支援程度【待確認】 | **先 `git clone` 再以本機目錄處理** |
| 其他內部 Git Server | Host 不符合規則時會被拒絕 | 先 Clone 再處理 |

### 5.9 Include Patterns

```powershell
# 10. 只納入 Java 與設定檔（PowerShell 請用雙引號避免萬用字元被展開）
gitingest D:\developer\repos\order-service `
  -i "*.java" -i "*.xml" -i "*.yml" -i "*.properties" `
  -o order-core.txt

# 單一參數內以逗號或空白分隔多個 Pattern 也可以
gitingest . -i "src/main/**/*.java, pom.xml" -o main-src.txt
```

```bash
gitingest ./order-service -i '*.java' -i '*.xml' -i '*.yml' -o order-core.txt
```

> **注意**：Bash 中 Pattern 必須加引號，否則會被 Shell 先展開。

### 5.10 Exclude Patterns

```powershell
# 11. 排除測試、文件與前端建置產物
gitingest D:\developer\repos\order-service `
  -e "src/test/" -e "docs/" -e "*.md" -e "frontend/dist/" `
  -o order-no-test.txt
```

### 5.11 Max File Size

```powershell
# 12. 單檔上限 200 KB（單位 bytes）
gitingest D:\developer\repos\order-service -s 204800 -o order-small.txt
```

| 需求 | 建議值 |
| --- | --- |
| 一般程式碼 | `102400`（100 KB） |
| 含大型設定或 SQL | `512000`（500 KB） |
| 預設 | `10485760`（10 MB） |

> **注意單位差異**：CLI / Python API 為 **bytes**；Web UI 與 REST API 為 **KB**。

### 5.12 Gitignored Files

```powershell
# 13. 納入被 .gitignore 排除的檔案（例如產生的 OpenAPI 文件）
gitingest D:\developer\repos\order-service --include-gitignored -i "build/generated/**" -o generated.txt
```

> **警告**：`--include-gitignored` 可能把 `.env`、本機設定、憑證檔納入 Digest。使用前務必搭配 Include Pattern 限縮範圍，並執行第 7.13 節的 Secret 掃描。

### 5.13 Git Submodules

```powershell
# 14. 納入 Submodule
gitingest https://github.com/company-org/platform --include-submodules -o platform-all.txt
```

### 5.14 輸出檔案設定

```powershell
# 15. 依日期與 Commit 命名
$repo = "D:\developer\repos\order-service"
$sha  = git -C $repo rev-parse --short HEAD
$out  = "D:\developer\digests\order-service_{0}_{1}.txt" -f (Get-Date -Format yyyyMMdd), $sha
gitingest $repo -o $out
```

### 5.15 STDOUT 輸出

```powershell
# 16. 輸出到 STDOUT，再交給其他工具（Summary 會輸出到 STDERR）
gitingest D:\developer\repos\order-service -o - | Set-Clipboard

# 只看前 50 行 Tree
gitingest D:\developer\repos\order-service -o - 2>$null | Select-Object -First 50
```

```bash
gitingest ./order-service -o - 2>/dev/null | head -n 50
gitingest ./order-service -o - | pbcopy   # macOS
```

> 【待確認】0.3.x 預設會輸出 loguru `INFO` 紀錄；使用 `-o -` 管線前，請先確認這些紀錄是輸出到 STDERR（不會混入 Digest）。若混入，改用 `-o <檔案>` 後再讀取檔案。

### 5.16 Token 數量與輸出大小控制

Gitingest 沒有 `--max-tokens` 參數，控制 Token 的方法是 **縮小輸入範圍**：

| 手段 | 指令範例 | 效果 |
| --- | --- | --- |
| 子目錄 | URL 加 `/tree/main/<path>` 或指定本機子目錄 | 最大 |
| Include | `-i "*.java"` | 大 |
| Exclude | `-e "src/test/"` | 中 |
| 單檔上限 | `-s 102400` | 中 |
| 分模組多次產生 | 每個 Maven Module 一份 Digest | 大 |

快速檢查 Token 的 PowerShell 範例【企業整合建議】：

```powershell
# 17. 先試算：寫到暫存檔，只擷取 Summary 中的檔案數與 Token 數
$probe = Join-Path $env:TEMP "gitingest-probe.txt"
gitingest D:\developer\repos\order-service -e "src/test/" -o $probe | Select-String "Files analyzed|Estimated tokens"
Remove-Item $probe
```

**本章實務案例**：同仁對 40 萬行的核心系統直接執行 `gitingest`，得到約 6M Tokens，遠超模型上限；改為逐一 Maven Module 執行並排除 `src/test/`，每份 Digest 控制在 150k Tokens 以內，才能讓 AI 正常分析。

**本章注意事項**：CLI 無 `--tag`；`-s` 單位是 bytes；PowerShell 與 Bash 的 Pattern 都要加引號；私有 Repository 優先「先 Clone 後分析」。

---

## 第 6 章：Gitingest Python API 教學

### 6.1 `from gitingest import ingest`【官方】

函式簽章（0.3.1）：

```python
def ingest(
    source: str,
    *,
    max_file_size: int = MAX_FILE_SIZE,          # bytes，預設 10 MB
    include_patterns: str | set[str] | None = None,
    exclude_patterns: str | set[str] | None = None,
    branch: str | None = None,
    tag: str | None = None,
    include_gitignored: bool = False,
    include_submodules: bool = False,
    token: str | None = None,
    output: str | None = None,                    # None 不寫檔；"-" 寫 STDOUT
) -> tuple[str, str, str]:                        # (summary, tree, content)
    ...
```

重點：

1. `ingest()` 是同步包裝，內部以 `asyncio.run()` 呼叫 `ingest_async()`。
2. 預設 **不寫檔**（與 CLI 預設寫 `digest.txt` 不同）。
3. 除 `source` 外全部是 Keyword-only 參數。

### 6.2 `ingest_async`【官方】

參數與 `ingest()` 相同。適用於：

- 已經在 Event Loop 中的程式（FastAPI、Jupyter）。
- 需要同時處理多個 Repository。

> **注意**：在已有 Event Loop 的環境（Jupyter、FastAPI Handler）呼叫同步 `ingest()` 會發生 `asyncio.run() cannot be called from a running event loop`，必須改用 `await ingest_async(...)`。

### 6.3 範例一：Local Directory 產生 Digest 並儲存

```python
"""範例一：本機目錄產生 Digest，並把 Summary 寫在檔頭。"""
from datetime import datetime
from pathlib import Path

from gitingest import ingest

REPO = Path(r"D:\developer\repos\order-service")
OUT_DIR = Path(r"D:\developer\digests")


def main() -> None:
    summary, tree, content = ingest(
        str(REPO),
        exclude_patterns={"src/test/", "*.md"},
        max_file_size=200 * 1024,
    )
    OUT_DIR.mkdir(parents=True, exist_ok=True)
    out = OUT_DIR / f"{REPO.name}_{datetime.now():%Y%m%d_%H%M}.txt"
    # 官方輸出檔不含 Summary，這裡自行補上方便 AI 了解範圍
    out.write_text(f"{summary}\n\n{tree}\n{content}", encoding="utf-8")
    print(summary)
    print(f"已輸出：{out}")


if __name__ == "__main__":
    main()
```

### 6.4 範例二：Remote Repository、Branch、Tag 與 Subpath

```python
"""範例二：遠端 Repository 的多種指定方式。"""
from gitingest import ingest

URL = "https://github.com/coderamp-labs/gitingest"

# 指定 Branch
summary, _, _ = ingest(URL, branch="main")

# 指定 Tag（CLI 沒有，API 才有）；同時給 branch 與 tag 時以 tag 為準
summary, _, _ = ingest(URL, tag="v0.3.1")

# 指定子目錄（寫在 URL）
summary, tree, content = ingest(f"{URL}/tree/main/src/gitingest/utils")

# 直接寫檔（等同 CLI -o）
ingest(URL, tag="v0.3.1", output=r"D:\developer\digests\gitingest-v0.3.1.txt")
```

### 6.5 範例三：Private Repository 與 Include / Exclude

```python
"""範例三：私有 Repository；Token 只從環境變數取得。"""
import os
import sys

from gitingest import ingest

URL = "https://github.com/company-org/payment-gateway"

if not os.environ.get("GITHUB_TOKEN"):
    sys.exit("請先於本次 Session 設定 GITHUB_TOKEN 環境變數")

summary, tree, content = ingest(
    URL,
    include_patterns={"src/main/java/**", "pom.xml", "src/main/resources/*.yml"},
    exclude_patterns={"**/*Test.java", "src/main/resources/*-prod.yml"},
    # 不傳 token=，由 resolve_token() 自動讀取 GITHUB_TOKEN，避免 Token 出現在程式碼
)
print(summary)
```

> **注意**：`include_patterns` / `exclude_patterns` 可以傳字串或 `set[str]`；字串中可用逗號或空白分隔多個 Pattern。

### 6.6 範例四：Exception Handling

```python
"""範例四：區分可預期錯誤與非預期錯誤。"""
import logging

from gitingest import ingest

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("digest")


def safe_ingest(source: str, **kwargs) -> tuple[str, str, str] | None:
    try:
        return ingest(source, **kwargs)
    except ValueError as exc:
        # URL 格式錯誤、Unknown domain、路徑不存在、Repository 找不到等
        log.error("輸入或 Repository 無效：%s（%s）", source, exc)
    except PermissionError as exc:
        log.error("檔案權限不足：%s", exc)
    except Exception:  # noqa: BLE001 - 網路、Git、逾時等非預期錯誤
        log.exception("Ingest 失敗：%s", source)
    return None


result = safe_ingest("https://github.com/coderamp-labs/not-exist-repo")
if result is None:
    log.warning("略過此 Repository，繼續處理下一個")
```

> 【待確認】各類失敗（Git 認證失敗、逾時）實際拋出的例外型別依版本而異；上例以 `ValueError` + 通用 `Exception` 兜底，請在 PoC 中實測並記錄。**Log 中不得輸出 Token。**

### 6.7 範例五：非同步批次處理多個 Repository

```python
"""範例五：以 ingest_async 平行處理多個 Repository，限制同時數量。"""
import asyncio
import json
from pathlib import Path

from gitingest import ingest_async

OUT_DIR = Path(r"D:\developer\digests\batch")
REPOS = [
    {"name": "common-ui", "source": r"D:\developer\repos\common-ui", "exclude": "node_modules/ dist/ **/*.spec.ts"},
    {"name": "common-api", "source": r"D:\developer\repos\common-api", "exclude": "src/test/"},
    {"name": "gitingest", "source": "https://github.com/coderamp-labs/gitingest", "exclude": "tests/ docs/"},
]
MAX_CONCURRENCY = 2


async def run_one(sem: asyncio.Semaphore, repo: dict) -> dict:
    async with sem:
        out = OUT_DIR / f"{repo['name']}.txt"
        try:
            summary, tree, content = await ingest_async(
                repo["source"],
                exclude_patterns=repo["exclude"],
                max_file_size=300 * 1024,
            )
            out.write_text(f"{summary}\n\n{tree}\n{content}", encoding="utf-8")
            return {"name": repo["name"], "status": "ok", "summary": summary, "output": str(out)}
        except Exception as exc:  # noqa: BLE001
            return {"name": repo["name"], "status": "error", "error": str(exc)}


async def main() -> None:
    OUT_DIR.mkdir(parents=True, exist_ok=True)
    sem = asyncio.Semaphore(MAX_CONCURRENCY)
    results = await asyncio.gather(*(run_one(sem, r) for r in REPOS))
    (OUT_DIR / "manifest.json").write_text(
        json.dumps(results, ensure_ascii=False, indent=2), encoding="utf-8"
    )
    for r in results:
        print(r["name"], r["status"])


if __name__ == "__main__":
    asyncio.run(main())
```

**設計說明**【企業整合建議】：`manifest.json` 記錄每份 Digest 的 Summary 與狀態，可作為 Repository Context 版本紀錄（第 15 章 E SOP）。

### 6.8 範例六：依模組分割 Digest（控制 Token）

```python
"""範例六：Maven 多模組專案，每個模組一份 Digest，並彙整 Token 數。"""
import re
from pathlib import Path

from gitingest import ingest

ROOT = Path(r"D:\developer\repos\core-banking")
OUT = Path(r"D:\developer\digests\core-banking")
TOKEN_RE = re.compile(r"Estimated tokens:\s*([\d.]+)([kM]?)")


def to_int(num: str, unit: str) -> int:
    factor = {"": 1, "k": 1_000, "M": 1_000_000}[unit]
    return int(float(num) * factor)


OUT.mkdir(parents=True, exist_ok=True)
report = []
for pom in sorted(ROOT.glob("*/pom.xml")):
    module = pom.parent
    summary, tree, content = ingest(
        str(module),
        exclude_patterns={"src/test/"},
        max_file_size=200 * 1024,
    )
    (OUT / f"{module.name}.txt").write_text(f"{summary}\n\n{tree}\n{content}", encoding="utf-8")
    m = TOKEN_RE.search(summary)
    tokens = to_int(*m.groups()) if m else -1
    report.append((module.name, tokens))

for name, tokens in sorted(report, key=lambda x: -x[1]):
    flag = "  <-- 超過 150k，需再拆分" if tokens > 150_000 else ""
    print(f"{name:30s} {tokens:>10,d}{flag}")
```

### 6.9 範例七：產生專案摘要（Tree-only Overview）

```python
"""範例七：只保留目錄樹與關鍵設定檔，作為 AI 第一輪「鳥瞰」輸入。"""
from gitingest import ingest

SRC = r"D:\developer\repos\order-service"

# 第一輪：只取 Tree（content 不使用），Token 很少
summary, tree, _ = ingest(SRC, exclude_patterns="src/test/")

# 第二輪：只取建置與設定檔內容
_, _, key_content = ingest(
    SRC,
    include_patterns={"pom.xml", "**/application*.yml", "**/application*.properties", "Dockerfile", "README*"},
)

overview = "\n\n".join([summary, tree, "=== 關鍵設定檔 ===", key_content])
open(r"D:\developer\digests\order-service-overview.txt", "w", encoding="utf-8").write(overview)
```

### 6.10 範例八：整合企業內部 AI Agent 的概念範例【企業整合建議】

以下 **不是 Gitingest 原生功能**，示範如何把 Digest 送給「經公司核准的內部 LLM Gateway」。

```python
"""範例八（概念）：Gitingest Digest + 內部 LLM Gateway。

- Gitingest 只負責產生 Digest（官方功能）
- Secret 掃描、Token 預算、LLM 呼叫皆為企業自行整合
"""
import os
import re

import httpx
from gitingest import ingest

LLM_GATEWAY = os.environ["COMPANY_LLM_GATEWAY_URL"]      # 例如 https://llm-gw.company.local/v1/chat
LLM_API_KEY = os.environ["COMPANY_LLM_API_KEY"]
TOKEN_BUDGET = 150_000

SECRET_PATTERNS = [
    re.compile(r"-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----"),
    re.compile(r"(?i)(password|passwd|pwd|secret|api[_-]?key)\s*[:=]\s*\S+"),
    re.compile(r"gh[pousr]_[A-Za-z0-9]{36,}|github_pat_[A-Za-z0-9_]{20,}"),
    re.compile(r"jdbc:\w+:[^\s\"']+password=[^\s\"';]+", re.IGNORECASE),
]


def assert_no_secrets(text: str) -> None:
    hits = [p.pattern for p in SECRET_PATTERNS if p.search(text)]
    if hits:
        raise RuntimeError(f"Digest 疑似含機敏資訊，已中止送出：{hits}")


summary, tree, content = ingest(
    r"D:\developer\repos\order-service",
    include_patterns={"src/main/java/**", "pom.xml"},
)
digest = f"{summary}\n\n{tree}\n{content}"
assert_no_secrets(digest)

tokens_line = next((l for l in summary.splitlines() if l.startswith("Estimated tokens")), "")
print("送出前檢查：", tokens_line)

prompt = (
    "你是資深 Java 架構師。以下是 order-service 的程式碼 Digest。"
    "請只根據 Digest 內容說明模組分層、主要 API 與資料存取方式；"
    "無法從 Digest 確認的內容請標示「待確認」。\n\n" + digest
)
resp = httpx.post(
    LLM_GATEWAY,
    headers={"Authorization": f"Bearer {LLM_API_KEY}"},
    json={"messages": [{"role": "user", "content": prompt}]},
    timeout=300,
)
resp.raise_for_status()
print(resp.json())
```

> **提醒**：上例的正規表示式只是「最低防線」，正式流程應改用 Gitleaks、TruffleHog 等專業掃描工具（第 7.13 節）。

### 6.11 原生 API 與自行整合的區分

| 能力 | Gitingest 原生 | 本手冊範例自行實作 |
| --- | --- | --- |
| 產生 Summary / Tree / Content | 是 | |
| Include / Exclude / Max Size / Branch / Tag / Submodule / Token | 是 | |
| 寫檔（`output=`） | 是（不含 Summary） | Summary 寫入檔頭 |
| 批次、平行處理 | 否 | `asyncio.Semaphore` |
| Token 數值解析與預算控管 | 否（只提供文字） | 正規表示式解析 |
| Secret 掃描 | 否 | 正規表示式 / Gitleaks |
| 送交 LLM | 否 | 內部 LLM Gateway |

**本章實務案例**：架構組以範例五 + 範例八建立每晚排程，對 12 個共用平台 Repository 產生 Digest 並做 Secret 掃描，結果存入內部檔案伺服器供 AI Agent 使用。

**本章注意事項**：API 預設不寫檔；Jupyter / FastAPI 中要用 `ingest_async`；Token 只透過 `GITHUB_TOKEN` 環境變數傳遞。

---

## 第 7 章：Gitingest 檔案過濾與 Token 最佳化

### 7.1 Include Patterns

- 語法：gitwildmatch（與 `.gitignore` 相同），比對 Repository 根目錄的相對路徑。
- 有 Include 時為 **白名單模式**：只有符合 Include 的檔案會被納入。
- 常用寫法：

| Pattern | 意義 |
| --- | --- |
| `*.java` | 任何層級的 `.java` 檔 |
| `src/main/java/**` | 該目錄下所有檔案 |
| `pom.xml` | 任何層級名為 `pom.xml` 的檔案 |
| `/pom.xml` | 只有根目錄的 `pom.xml` |
| `**/application*.yml` | 任何層級的 `application*.yml` |

### 7.2 Exclude Patterns

- 與內建忽略清單 `DEFAULT_IGNORE_PATTERNS` 合併。
- 目錄名稱即可排除整個目錄，例如 `src/test/`、`docs`。
- 支援 `!` 否定（gitwildmatch 語法），但可讀性差，建議改用 Include。

### 7.3 Max File Size

- CLI `-s` / API `max_file_size`：**bytes**。
- Web UI / REST API `max_file_size`：**KB**（1～102400）。
- 超過上限的檔案「靜默略過」，不會出現在 Tree 中。

### 7.4 內建預設忽略清單（重點摘錄）【官方】

`utils/ignore_patterns.py` 的 `DEFAULT_IGNORE_PATTERNS` 涵蓋（節錄）：

| 類別 | Pattern（節錄） |
| --- | --- |
| Python | `*.pyc`、`__pycache__`、`.pytest_cache`、`poetry.lock`、`Pipfile.lock` |
| JavaScript | `node_modules`、`package-lock.json`、`yarn.lock`、`.npm`、`.pnpm-store`、`bun.lock` |
| Java | `*.class`、`*.jar`、`*.war`、`*.ear`、`.gradle/`、`build/`、`.classpath`、`.project`、**`*.gradle`** |
| .NET | `obj/`、`bin/`、`*.suo`、`*.user`、`*.nupkg` |
| 版本控制 | `.git`、`.svn`、`.hg`、`.gitignore`、`.gitattributes`、`.gitmodules` |
| 圖片 / 媒體 | `*.svg`、`*.png`、`*.jpg`、`*.pdf`、`*.mp4` |
| 虛擬環境 | `venv`、`.venv`、`env`、`.env` |
| IDE | `.idea`、`.vscode`、`.vs`、`.settings` |
| 暫存 / Log | `*.log`、`*.bak`、`*.tmp`、`.cache`、`.DS_Store` |
| 建置 | `build`、`dist`、`target`、`out`、`.next`、`.nuxt` |
| 其他 | `*.min.js`、`*.min.css`、`*.map`、`*.tfstate*`、`vendor/`、`*.db`、`*.sqlite`、`digest.txt` |

> **重要陷阱**：
>
> 1. **`*.gradle` 預設被忽略**：Gradle 專案的 `build.gradle`、`settings.gradle` 不會出現在 Digest，框架升級分析時必須用 `-i "*.gradle"` 解除（同時要列出其他需要的 Include）。`*.gradle.kts` 不在清單中。
> 2. **`.env` 只忽略完全同名的檔案**：`.env.local`、`.env.prod`、`application-prod.yml`、`*.properties` **都不會被預設排除**。
> 3. **`bin/`、`out`、`env`、`pkg/` 等通用名稱**：若公司專案把原始碼放在這類目錄（例如 Shell 腳本放 `bin/`）會被誤排除。
> 4. **`*.svg` 被忽略**：前端 Icon 元件若以 SVG 檔存在，Digest 中看不到。

### 7.5 `.gitignore`

- 預設會遞迴尋找所有 `.gitignore`，並依其所在目錄轉換為相對路徑規則。
- 支援否定 `!` 與根目錄錨定 `/`。
- 規則在 Include 處理之後才加入，因此 Include **無法**覆寫 `.gitignore`；需要時使用 `--include-gitignored`。

### 7.6 `.gitingestignore` 的實際支援狀況

| 項目 | 狀態 |
| --- | --- |
| 是否支援 | **支援**【官方】：`entrypoint._apply_gitignores()` 依序載入 `.gitignore` 與 `.gitingestignore` |
| 語法 | 與 `.gitignore` 相同（gitwildmatch、`#` 註解、`!` 否定、`/` 錨定） |
| 位置 | 可放在任何層級，規則相對於檔案所在目錄 |
| 停用方式 | `--include-gitignored` 會同時略過 `.gitignore` 與 `.gitingestignore` |
| 舊版 `.gitingest`（TOML） | 0.1.4 曾加入，後續 Commit 已標示 **deprecate**，不建議使用 |

企業範本 `.gitingestignore`【企業整合建議】：

```gitignore
# ===== 公司標準 .gitingestignore（放在 Repository 根目錄）=====
# 機敏設定
.env*
*-prod.yml
*-prod.yaml
*-prod.properties
**/secrets/**
*.jks
*.keystore
*.p12
*.pfx
*.pem
*.key
*.crt
*.cer

# 測試資料與大型樣本
**/testdata/**
**/fixtures/**/*.json
*.csv
*.xlsx
*.dump

# 產生檔
**/generated/**
**/generated-sources/**
openapi-generated/

# 文件與圖檔
docs/**/*.drawio
*.vsdx
```

### 7.7 過濾測試程式

| 技術 | Exclude Pattern |
| --- | --- |
| Java / Maven | `src/test/` |
| JUnit 命名 | `**/*Test.java`、`**/*IT.java` |
| Vue / Angular | `**/*.spec.ts`、`**/*.test.ts`、`e2e/`、`cypress/`、`playwright/` |
| .NET | `**/*.Tests/` |

> **例外**：Framework 升級與 Test Case 產生時，測試程式反而是必要上下文，不應排除。

### 7.8 過濾 Build Output

多數已在內建清單（`target`、`build`、`dist`、`out`、`bin/`、`obj/`），額外建議：`.angular/`、`.vite/`、`coverage/`、`storybook-static/`、`.mvn/wrapper/*.jar`。

### 7.9 過濾 Dependencies

內建已排除 `node_modules`、`vendor/`、`.venv`；額外建議：`.m2/`、`lib/*.jar`（已含 `*.jar`）、`WEB-INF/lib/`、`packages/`（NuGet）。

### 7.10 過濾 Log

內建已排除 `*.log`；額外建議：`logs/`、`*.log.*`（輪替檔，例如 `app.log.2026-11-01`）、`*.out`、`nohup.out`。

### 7.11 過濾大型檔案

```powershell
# 先找出 Repository 中最大的 20 個檔案，再決定 -s 或 -e
Get-ChildItem D:\developer\repos\order-service -Recurse -File |
  Where-Object { $_.FullName -notmatch '\\(\.git|target|node_modules)\\' } |
  Sort-Object Length -Descending | Select-Object -First 20 FullName, @{n='KB';e={[int]($_.Length/1KB)}}
```

### 7.12 避免重複內容

| 重複來源 | 處理 |
| --- | --- |
| 多語系資源檔 `messages_*.properties` | 只保留 `messages.properties` 與一個語系 |
| 自動產生的 DTO / Client | 排除 `generated/` |
| 複製貼上的舊版程式（`*_bak.java`、`old/`） | 排除並在 Legacy 報告中列為技術債 |
| Lock 檔 | 內建已排除 `package-lock.json` 等 |
| 大量相似 SQL Migration | 只保留最新的 Baseline 與近期 Migration |

### 7.13 機敏資訊防護（Secret Scanning）

> **嚴格禁止**：密碼、Token、Private Key、憑證、連線字串、個人資料及銀行客戶資料不得放入 Digest。

Gitingest **沒有** 內建 Secret 掃描。本公司規定在 Digest 送出前執行掃描【企業整合建議】：

```powershell
# 方式一：掃描來源目錄（建議在產生 Digest 前）
docker run --rm -v "D:\developer\repos\order-service:/repo" zricethezav/gitleaks:latest `
  detect --source /repo --no-git --redact -v

# 方式二：掃描產生的 Digest 檔
docker run --rm -v "D:\developer\digests:/d" zricethezav/gitleaks:latest `
  detect --source /d --no-git --redact -v
```

若 Gitleaks 偵測到問題，**不可只刪除 Digest 中的那一行**；應：

1. 在 `.gitingestignore` 排除該檔案。
2. 通報資安單位評估是否需要輪替憑證。
3. 重新產生 Digest 並再次掃描。

### 7.14 Token Budget 管理

| 模型 Context Window（參考） | 建議 Digest 上限 | 預留給 Prompt / 輸出 |
| --- | --- | --- |
| 128k | 80k | 48k |
| 200k | 120k～150k | 50k |
| 1M | 500k～600k（仍建議分段） | 400k |

**原則**：

1. Digest 不超過模型 Context Window 的 **60%～70%**。
2. 先「鳥瞰」（Tree + 設定檔），再「深入」（指定模組）。
3. 大型系統依模組產生多份 Digest，建立 **Digest 索引表**（模組、Commit、Token 數、用途）。
4. `o200k_base` 的估算只是量級，Claude / Gemini 實際 Token 數會有差異，預留 20% 緩衝。

```mermaid
flowchart TD
    A["產生全量 Digest 試算"] --> B{"Token 小於預算?"}
    B -- 是 --> Z["直接使用"]
    B -- 否 --> C["排除測試 / 文件 / 產生檔"]
    C --> D{"Token 小於預算?"}
    D -- 是 --> Z
    D -- 否 --> E["依模組或子目錄拆分"]
    E --> F{"單一模組仍過大?"}
    F -- 否 --> Y["建立 Digest 索引表 分批提供"]
    F -- 是 --> G["只取 Tree + 介面層<br/>Controller / Service 介面 / DTO"]
    G --> Y
```

### 7.15 各技術建議過濾策略

#### 7.15.1 Java / Spring Boot（Maven）

```powershell
gitingest D:\developer\repos\order-service `
  -i "pom.xml" -i "src/main/java/**" -i "src/main/resources/*.yml" -i "src/main/resources/*.properties" `
  -i "src/main/resources/db/**" -i "Dockerfile" `
  -e "**/*-prod.yml" -e "**/*-prod.properties" `
  -o order-service-main.txt
```

#### 7.15.2 Java / Spring Boot（Gradle）

```powershell
# *.gradle 預設被忽略，必須明確 Include
gitingest D:\developer\repos\gradle-app `
  -i "*.gradle" -i "*.gradle.kts" -i "gradle/libs.versions.toml" -i "gradle.properties" `
  -i "src/main/**" `
  -o gradle-app.txt
```

#### 7.15.3 Vue 3 / TypeScript

```powershell
gitingest D:\developer\repos\portal-web `
  -i "package.json" -i "vite.config.*" -i "tsconfig*.json" -i "tailwind.config.*" `
  -i "src/**/*.vue" -i "src/**/*.ts" -i "src/**/*.css" `
  -e "**/*.spec.ts" -e "**/*.test.ts" -e "src/assets/" `
  -o portal-web.txt
```

#### 7.15.4 Angular

```powershell
gitingest D:\developer\repos\admin-console `
  -i "package.json" -i "angular.json" -i "tsconfig*.json" `
  -i "src/app/**/*.ts" -i "src/app/**/*.html" -i "src/app/**/*.scss" -i "src/environments/environment.ts" `
  -e "**/*.spec.ts" `
  -o admin-console.txt
```

#### 7.15.5 SQL / Database

```powershell
gitingest D:\developer\repos\core-db `
  -i "**/*.sql" -i "**/*.pls" -i "**/*.pkb" -i "**/*.pks" -i "**/*.ddl" `
  -i "**/changelog*.xml" -i "**/db/migration/**" `
  -e "**/data/**" -e "**/*_data.sql" `
  -s 512000 `
  -o core-db.txt
```

> 資料型 SQL（`INSERT` 大量測試資料、客戶資料匯出）一律排除。

#### 7.15.6 Legacy System（JSP / Servlet / Struts）

```powershell
gitingest D:\developer\repos\legacy-ebank `
  -i "**/*.java" -i "**/*.jsp" -i "**/*.jspf" -i "**/web.xml" -i "**/struts*.xml" `
  -i "**/applicationContext*.xml" -i "**/*.tld" -i "build.xml" -i "pom.xml" `
  -e "**/WEB-INF/lib/" -e "**/*_bak*" -e "**/old/**" `
  -o legacy-ebank.txt
```

#### 7.15.7 Microservices

- **每個服務一份 Digest**，另外產生一份「跨服務契約 Digest」：

```powershell
gitingest D:\developer\repos\platform `
  -i "**/openapi*.yml" -i "**/openapi*.yaml" -i "**/*.proto" -i "**/asyncapi*.yml" `
  -i "**/docker-compose*.yml" -i "**/helm/**/values.yaml" `
  -o platform-contracts.txt
```

#### 7.15.8 Micro-Frontend

```powershell
gitingest D:\developer\repos\mfe-shell `
  -i "package.json" -i "**/module-federation*.js" -i "**/module-federation*.ts" -i "**/vite.config.*" -i "**/webpack.config.*" `
  -i "src/bootstrap.*" -i "src/router/**" -i "src/shared/**" `
  -o mfe-shell.txt
```

> gitwildmatch 語法不支援 `{js,ts}` 大括號展開，多種副檔名請分開寫成多個 `-i`。

**本章實務案例**：Gradle 專案升級評估時，AI 一直回答「找不到相依套件設定」，原因是 `*.gradle` 被內建規則忽略；加入 `-i "*.gradle"` 後問題解決。

**本章注意事項**：Include 是白名單；`.gitignore` 無法被 Include 覆寫；`.env` 以外的機敏設定不會被預設排除，必須以 `.gitingestignore` + Gitleaks 雙重防護。

---

## 第 8 章：Gitingest 與 AI Agent 整合

本章是全手冊核心。首先釐清兩種整合模式：

| 模式 | 說明 | 是否 Gitingest 原生 |
| --- | --- | --- |
| **M1：手動提供** | 工程師產生 Digest 檔，再以上傳、貼上或檔案引用方式交給 AI | Digest 產生為原生；交付動作由人完成 |
| **M2：CLI 管線** | `gitingest ... -o -` 的 STDOUT 直接導入 AI CLI 的 STDIN | Gitingest 提供 STDOUT；管線由 Shell 組合 |
| **M3：程式整合** | Python API 產生 Digest 後由腳本呼叫 LLM API | 【企業整合建議】 |
| **M4：MCP / Agent Tool** | 把 Gitingest 包裝成 MCP Server 或 Agent Tool，讓 Agent 自行呼叫 | **非 0.3.1 原生功能**；社群有第三方 MCP 實作，官方 Dockerfile 雖出現 `mcp` extra 但狀態【待確認】 |

> **不可誤解**：Gitingest 本身不會「自動」把上下文送給任何 AI 工具，也不會讀取 AI 的回應。所有「自動化」都是外部整合。

### 8.1 整合總覽

```mermaid
sequenceDiagram
    autonumber
    actor Eng as 工程師
    participant GI as Gitingest CLI 或 API
    participant Scan as Secret 掃描
    participant Store as Digest 儲存區
    participant Agent as AI Agent
    participant Repo as Git Repository

    Eng->>Repo: git clone 或 pull 取得指定 Commit
    Eng->>GI: 產生 Digest 帶 Include Exclude
    GI-->>Eng: summary 與 digest 檔
    Eng->>Scan: Gitleaks 掃描 Digest
    Scan-->>Eng: 通過
    Eng->>Store: 存放 Digest 與索引
    Eng->>Agent: 提供 Digest 與分析 Prompt
    Agent-->>Eng: 架構分析 待確認清單
    Eng->>Agent: 追問特定模組 限制修改範圍
    Agent->>Repo: 在工作目錄修改程式 僅限允許路徑
    Eng->>Repo: 編譯 測試 Code Review
```

**圖說**：Digest 是「唯讀參考資料」；真正修改程式碼時，AI Agent 應在實際工作目錄中操作，並以 Git Diff、編譯與測試驗證。

### 8.2 各工具共通原則

1. **取得 Digest**：一律以 CLI / API 在本機或自架站台產生，檔名含 Repository、Commit、日期。
2. **提供 Digest**：優先使用工具的「檔案引用」能力，而不是貼上整份文字。
3. **下達 Prompt**：明確說明角色、範圍、輸出格式、「無法確認請標示待確認」。
4. **限制修改範圍**：Digest 僅供閱讀；修改只允許在指定目錄，並要求 AI 先列出計畫。
5. **後續查詢**：同一 Session 追問；若換 Session，重新提供 Digest 或摘要。
6. **避免 Context 超載**：先鳥瞰再深入（第 7.14 節）。
7. **維護正確性**：Digest 檔頭記錄 Commit SHA；程式碼更新後必須重新產生。

### 8.3 ChatGPT

| 項目 | 做法 |
| --- | --- |
| 取得 Digest | `gitingest <repo> -o digest.txt` |
| 提供方式 | 以檔案上傳方式附加 `digest.txt`（企業版 / 經核准的 Workspace） |
| Prompt | 使用第 16 章範本；第一句說明「附件為 Gitingest Digest，含目錄樹與檔案內容」 |
| 限制修改 | ChatGPT 不會直接改你的 Repository；要求「只輸出 Diff 或完整檔案，並標明路徑」 |
| 後續查詢 | 在同一對話追問「請引用 Digest 中的檔案路徑回答」 |
| 避免超載 | 單一附件過大時拆成多份，分批上傳並先請 AI 只做索引 |

> **資安**：只能使用公司核准、具資料不訓練承諾的企業方案；個人帳號禁止上傳公司程式碼。

### 8.4 Claude（Web / Desktop）

| 項目 | 做法 |
| --- | --- |
| 提供方式 | 上傳 Digest 檔，或放入 Project Knowledge（經核准的 Team / Enterprise 方案） |
| 建議 | 把「公司 Coding Standards Digest」放進 Project 作為長期知識；把「當次分析模組 Digest」作為對話附件 |
| Prompt 技巧 | 要求以 XML 標籤分段輸出，例如 `<architecture>`、`<risks>`、`<unknowns>` |

### 8.5 Claude Code

Claude Code 是能直接讀寫工作目錄的 Agent，Digest 的角色是「快速建立全貌」，細節仍由 Agent 讀實際檔案。

```powershell
# 1. 在 Repository 外建立 Context 目錄，避免 Digest 被 Commit
gitingest D:\developer\repos\order-service -e "src/test/" -o D:\developer\context\order-service.txt

# 2. 非互動模式：以管線傳入 Digest（M2）
Get-Content D:\developer\context\order-service.txt -Raw |
  claude -p "以下是 order-service 的 Gitingest Digest。請產出模組分層與主要 API 清單，無法確認處標示待確認。"
```

```bash
gitingest ./order-service -e 'src/test/' -o - 2>/dev/null | \
  claude -p "以下是 order-service 的 Gitingest Digest。請產出模組分層與主要 API 清單。"
```

互動模式建議：

1. 在 Repository 根目錄啟動 `claude`。
2. 以 `@` 引用 Digest 檔（例如 `@../context/order-service.txt`）。
3. 在 `CLAUDE.md` 寫入限制，例如：

   ```markdown
   ## AI 修改範圍
   - 只允許修改 src/main/java/com/bank/order/** 與對應測試
   - 不可修改 pom.xml 的相依版本，除非任務明確要求
   - Digest 檔僅供參考；以實際檔案內容為準
   ```

4. 使用 Plan Mode 先產生計畫，核可後再修改。

### 8.6 GitHub Copilot（VS Code Chat / Agent Mode）

| 項目 | 做法 |
| --- | --- |
| 提供方式 | 把 Digest 放在工作區的 `.context/`（加入 `.gitignore`），在 Chat 以 `#file:.context/order-service.txt` 引用，或拖曳檔案為附件 |
| 長期規範 | 把 Coding Standards 摘要寫進 `.github/copilot-instructions.md` 或 `*.instructions.md`，而非每次附 Digest |
| 限制修改 | Agent Mode 下要求「只修改列出的檔案」，並使用 Checkpoint / Git 檢視變更 |
| 注意 | Copilot 會自行索引工作區；Digest 對「跨 Repository」情境最有價值（例如參考另一個共用平台 Repository） |

```powershell
New-Item -ItemType Directory -Force .context | Out-Null
Add-Content .gitignore ".context/"
gitingest D:\developer\repos\common-ui -i "src/components/**" -i "package.json" -o .context\common-ui.txt
```

Chat Prompt 範例：

```text
#file:.context/common-ui.txt
這是公司共用元件庫 common-ui 的 Gitingest Digest。
請列出可用於「客戶查詢頁」的元件與其 Props，並用這些元件在 src/views/CustomerQuery.vue 實作畫面。
只可修改 src/views/CustomerQuery.vue 與 src/router/index.ts。
```

### 8.7 GitHub Copilot CLI

```powershell
# 以 @ 引用 Digest 檔（互動模式）
copilot
# 在提示中輸入：
# @D:\developer\context\order-service.txt 請說明此服務的交易流程，不要修改任何檔案
```

- 非互動模式可使用 `copilot -p "<prompt>"`，並以工具權限設定限制可執行的指令【細節依 Copilot CLI 版本，待確認】。
- 建議搭配 `--allow-tool` / `--deny-tool` 類設定，分析階段禁止寫檔。

### 8.8 OpenAI Codex（CLI / IDE）

```powershell
# 把 Digest 放在工作區外的 context 目錄，以唯讀 sandbox 執行分析
codex exec --sandbox read-only "請閱讀 D:\developer\context\order-service.txt（Gitingest Digest），產出 API 清單與資料存取分析，輸出 Markdown。"
```

- 在 `AGENTS.md` 中寫入修改範圍與驗證指令（`mvn -q test`）。
- 分析階段使用 `read-only` Sandbox；實作階段才改為 `workspace-write`。
- 【待確認】Codex 參數名稱依版本變動，請以 `codex --help` 為準。

### 8.9 Gemini CLI

```powershell
gemini
# 在提示中以 @ 引用檔案：
# @D:\developer\context\order-service.txt 請分析模組依賴並列出循環依賴
```

- 非互動模式：`gemini -p "<prompt>"`，可搭配 STDIN 管線。
- Gemini 模型 Context Window 較大，但仍建議遵守 60% 原則，以保留推理與輸出空間。
- 專案規範寫在 `GEMINI.md`。

### 8.10 OpenCode

```powershell
opencode
# 在 TUI 中以 @ 引用 Digest 檔，或：
opencode run "閱讀 ./.context/order-service.txt 並產生模組說明文件"
```

- 規範檔使用 `AGENTS.md`。
- 可連接公司核准的模型供應商或內部模型端點【依 OpenCode 設定，待確認】。

### 8.11 其他支援檔案輸入的 AI Agent

| 類型 | 整合建議 |
| --- | --- |
| 內部 LLM Gateway | 第 6.10 節範例（M3） |
| RAG 平台 | Digest 依 `=====` 檔案分隔切塊後建立索引；每塊保留檔案路徑 Metadata |
| MCP 客戶端 | 以 Python API 自行包裝 MCP Tool（下例），經資安審查後上架內部 MCP Registry |

MCP 包裝概念範例【企業整合建議，非官方】：

```python
"""以官方 MCP Python SDK 包裝 Gitingest 為唯讀工具（概念範例）。"""
from pathlib import Path

from gitingest import ingest_async
from mcp.server.fastmcp import FastMCP

ALLOWED_ROOT = Path(r"D:\developer\repos").resolve()
mcp = FastMCP("company-gitingest")


@mcp.tool()
async def digest_local_repo(relative_path: str, include: str = "", exclude: str = "src/test/") -> str:
    """產生公司本機 Repository 的 Gitingest Digest（僅限 D:\\developer\\repos 之下）。"""
    target = (ALLOWED_ROOT / relative_path).resolve()
    if not target.is_relative_to(ALLOWED_ROOT):
        raise ValueError("不允許存取指定路徑")
    summary, tree, content = await ingest_async(
        str(target),
        include_patterns=include or None,
        exclude_patterns=exclude or None,
        max_file_size=200 * 1024,
    )
    return f"{summary}\n\n{tree}\n{content}"


if __name__ == "__main__":
    mcp.run()
```

> **設計要點**：只允許本機白名單目錄（防 Path Traversal）、不接受任意 URL、不傳遞 Token、回傳前可再加入 Secret 掃描。

### 8.12 避免 Context Window 超載

| 技巧 | 說明 |
| --- | --- |
| 兩階段 | 第一階段只給 Tree + 關鍵設定（第 6.9 節），請 AI 指定想看的模組 |
| 模組化 Digest | 依 Maven Module、Angular Library、微服務拆分 |
| 摘要接力 | 每份 Digest 先產出「模組摘要」，最後只把摘要彙整給 AI |
| 限定問題 | 「只回答交易流程」比「分析整個系統」更省 Context |
| 新 Session | 長對話品質下降時，開新 Session 並只提供摘要 |

### 8.13 維護程式碼上下文的正確性

1. Digest 檔名與檔頭記錄 `Repository`、`Commit`、產生時間、Gitingest 版本、Include / Exclude 參數。
2. AI 回答必須引用檔案路徑；無引用的結論視為待確認。
3. Repository 有新 Commit 時 Digest 視為過期（第 15 章 E SOP）。
4. 修改程式時以「實際工作目錄」為準，不可把 Digest 內容貼回覆蓋原始檔。

**本章實務案例**：新系統團隊在 VS Code 以 Copilot 開發，跨 Repository 引用 `common-ui` 與 `common-api` 的 Digest，Copilot 正確使用了既有的 `BaseTable` 元件與 `ApiResponse` 包裝格式，避免重複開發。

**本章注意事項**：手動提供與自動整合要分清楚；MCP 包裝屬企業自建，必須經資安審查；任何 AI 工具都必須是公司核准的方案。

---

## 第 9 章：應用案例一 — AI Agent 開發 Web Application

### 9.1 案例背景

公司已有「共用平台」與多個既有 Web Application，新系統「企業授信額度查詢系統」需沿用既有技術規範：

| 層 | 技術 |
| --- | --- |
| Frontend | Vue 3、TypeScript、Tailwind CSS、PrimeVue、Pinia、Micro-Frontend（Module Federation） |
| Backend | Java 25、Spring Boot 4.x、REST API、Clean Architecture / Hexagonal Architecture |
| Database | Oracle（主）、DB2 / PostgreSQL / SQL Server（介接） |

參考 Repository：

| Repository | 內容 |
| --- | --- |
| `platform-ui` | 共用 Vue 元件、Design System、Layout、Auth Store |
| `platform-api-starter` | Spring Boot Starter：統一回應格式、例外處理、稽核 Log、Security |
| `sample-loan-app` | 既有參考系統（前後端） |
| `dev-standards` | Coding Standards、範本、Checklist |

### 9.2 整體流程

```mermaid
flowchart LR
    A["1 取得共用平台 Repo"] --> B["2 Gitingest 產生 Digest"]
    B --> C["3 Secret 掃描"]
    C --> D["4 提供 Digest 給 AI"]
    D --> E["5 分析既有架構"]
    E --> F["6 找出可重用元件"]
    F --> G["7 歸納 Coding Standards"]
    G --> H["8 分析 API 設計"]
    H --> I["9 新系統需求規格"]
    I --> J["10 系統設計"]
    J --> K["11 產生程式碼"]
    K --> L["12 測試"]
    L --> M["13 Code Review"]
    M -->|需修正| K
```

### 9.3 步驟 1～3：取得 Repository、產生 Digest、掃描

```powershell
$repos = "D:\developer\repos"
$ctx   = "D:\developer\context\credit-limit"
New-Item -ItemType Directory -Force $ctx | Out-Null

foreach ($r in "platform-ui","platform-api-starter","sample-loan-app","dev-standards") {
  if (-not (Test-Path "$repos\$r")) { git clone "https://gitlab.company.local/platform/$r.git" "$repos\$r" }
  git -C "$repos\$r" pull --ff-only
}

gitingest "$repos\platform-ui" -i "package.json" -i "src/components/**" -i "src/composables/**" -i "src/stores/**" -i "tailwind.config.*" -e "**/*.spec.ts" -e "**/*.stories.ts" -o "$ctx\platform-ui.txt"
gitingest "$repos\platform-api-starter" -i "pom.xml" -i "src/main/java/**" -i "src/main/resources/META-INF/**" -o "$ctx\platform-api-starter.txt"
gitingest "$repos\sample-loan-app" -e "src/test/" -e "**/*.spec.ts" -e "**/*-prod.yml" -o "$ctx\sample-loan-app.txt"
gitingest "$repos\dev-standards" -i "**/*.md" -o "$ctx\dev-standards.txt"

docker run --rm -v "${ctx}:/d" zricethezav/gitleaks:latest detect --source /d --no-git --redact
```

### 9.4 步驟 4～5：分析既有系統架構

Prompt：

```text
【角色】你是本公司資深軟體架構師，熟悉 Vue 3、Spring Boot 與 Hexagonal Architecture。
【輸入】附件 platform-ui.txt、platform-api-starter.txt、sample-loan-app.txt 為 Gitingest Digest（目錄樹 + 檔案內容）。
【任務】
1. 說明 sample-loan-app 前後端的分層結構與資料流。
2. 說明 platform-api-starter 提供哪些自動設定（AutoConfiguration）與共用類別。
3. 畫出 Mermaid 元件圖。
【限制】只根據 Digest 內容回答；每個結論附檔案路徑；無法確認的請列入「待確認」。
【輸出】Markdown：1. 架構摘要 2. 元件圖 3. 分層對照表 4. 待確認清單
```

### 9.5 步驟 6：找出可重用元件

```text
請依 platform-ui.txt 列出所有可重用元件，輸出表格：
| 元件 | 路徑 | 用途 | 主要 Props / Emits | 依賴的 PrimeVue 元件 | 適用於授信查詢頁？ |
並另外列出 Pinia Store 與 Composables（useAuth、useApi 等）的用途。
```

### 9.6 步驟 7：歸納 Coding Standards

```text
請比對 dev-standards.txt 的規範與 sample-loan-app.txt 的實際程式碼：
1. 整理前端與後端的命名、分層、例外處理、Log、API 回應格式規範。
2. 找出 sample-loan-app 違反規範之處（附路徑）。
3. 產出可放入 .github/copilot-instructions.md 的精簡規範（200 行以內）。
```

### 9.7 步驟 8：分析 API 設計

```text
請從 sample-loan-app.txt 擷取所有 REST API，輸出：
| Method | Path | Controller#Method | Request DTO | Response DTO | 權限註記 | 例外處理 |
並歸納 URL 命名、版本策略、分頁參數、錯誤碼格式的共同慣例。
```

### 9.8 步驟 9～10：新系統需求規格與系統設計

```text
【任務】依以下需求與前述分析結果，產出「企業授信額度查詢系統」的系統設計：
- 功能：依統編查詢授信額度、已動用額度、到期日；支援匯出 CSV（遮罩身分證號）。
- 規範：必須使用 platform-api-starter 與 platform-ui；後端採 Hexagonal Architecture。
【輸出】
1. 模組與套件結構（domain / application / adapter-in-web / adapter-out-persistence）
2. API 規格（OpenAPI YAML）
3. 前端頁面與元件組成
4. 資料表與查詢 SQL（Oracle），不得使用 SELECT *
5. 風險與待確認項目
```

### 9.9 步驟 11：產生程式碼（在實際工作目錄進行）

以 Claude Code / Copilot Agent Mode / Codex 在新 Repository 中實作：

```text
請依 docs/design/credit-limit-design.md 實作後端 domain 與 application 層：
- 只可建立或修改 src/main/java/com/bank/creditlimit/domain/** 與 application/**
- 必須沿用 platform-api-starter 的 ApiResponse 與 BusinessException（見 .context/platform-api-starter.txt）
- 每個 UseCase 需有 JUnit 5 單元測試
- 完成後執行 mvn -q test 並回報結果；失敗時說明原因，不可跳過測試
```

### 9.10 步驟 12～13：測試與 Code Review

| 項目 | 工具 / 方式 | 通過標準 |
| --- | --- | --- |
| 單元測試 | JUnit 5、Vitest | 全數通過、核心邏輯涵蓋率依公司標準 |
| 架構規則 | ArchUnit | domain 不可依賴 adapter |
| API 契約 | OpenAPI Diff | 與設計一致 |
| 靜態分析 | SonarQube | 無 Blocker / Critical |
| AI Code Review | 第 16 章 Prompt 15、16 | 無高風險未處理項目 |
| 人工 Review | Tech Lead | 核准合併 |

**本章實務案例重點**：AI 在設計階段建議自建 Table 元件，但 Digest 顯示 `platform-ui` 已有 `BaseDataTable`；以 Prompt 要求「必須優先使用共用元件」後修正，減少重複開發。

**本章注意事項**：Digest 是參考上下文，新系統程式碼必須在實際 Repository 產生並通過編譯、測試、Review；共用平台 Digest 應定期更新，以免 AI 依舊版 API 寫程式。

---

## 第 10 章：應用案例二 — Legacy System 逆向工程

### 10.1 案例背景

某銀行「外匯匯款系統」運行 15 年，原始設計文件遺失，技術組成：

| 類別 | 技術 |
| --- | --- |
| Web | JSP / Servlet、Struts 1、Spring Framework 3 |
| 後端 | Java 6～8、部分 Java EE（EJB 3） |
| 周邊 | VB.NET / C# 對帳工具 |
| 資料庫 | Oracle（Stored Procedure 大量使用）、DB2（主機介接）、SQL Server（報表） |
| 介接 | IBM MQ、SFTP / FTPS 檔案交換、Batch（Shell + Java Main） |

### 10.2 逆向工程流程

```mermaid
flowchart TD
    A["1 盤點並取得 Legacy Repository"] --> B["2 補齊 Repo 外資料<br/>DDL / SP / 排程 / 設定"]
    B --> C["3 產生 Digest<br/>全量鳥瞰 + 分模組"]
    C --> D["4 專案結構分析"]
    D --> E["5 程式模組分析"]
    E --> F["6 Controller / Service / DAO"]
    F --> G["7 業務邏輯"]
    G --> H["8 SQL 與 Stored Procedure"]
    H --> I["9 外部介接 MQ / SFTP"]
    I --> J["10 Batch"]
    J --> K["11 資料流"]
    K --> L["12 例外處理與安全"]
    L --> M["13 架構文件"]
    M --> N["14 逆向工程規格書"]
    N --> O{"15 人工確認<br/>SME + 實際執行驗證"}
    O -- 不一致 --> E
    O -- 一致 --> P["發布並納入知識庫"]
```

**圖說**：步驟 2 是成敗關鍵；步驟 15 的人工確認不可省略，AI 推論必須對照 Log、資料庫實際物件與業務窗口確認。

### 10.3 步驟 1～2：取得 Repository 並補齊 Repository 外資料

> **重要限制**：Gitingest 只能讀取「Repository 或本機目錄中存在的檔案」。下列資料若不在 Repository 中，Gitingest 無法自動取得：

| 資料 | 取得方式 | 放置位置 |
| --- | --- | --- |
| 資料庫 DDL | DBA 以 `DBMS_METADATA.GET_DDL` 匯出 | `re-workspace/db/ddl/` |
| Stored Procedure / Package | DBA 匯出原始碼 | `re-workspace/db/plsql/` |
| 排程設定 | Control-M / crontab 匯出（去除帳密） | `re-workspace/ops/schedule/` |
| 外部設定 | 應用伺服器設定（去除密碼） | `re-workspace/ops/config/` |
| 介接規格 | MQ Queue 定義、檔案格式規格 | `re-workspace/interface/` |

```powershell
$ws = "D:\developer\re-workspace\fx-remit"
New-Item -ItemType Directory -Force "$ws\src","$ws\db\ddl","$ws\db\plsql","$ws\ops","$ws\interface" | Out-Null
git clone https://gitlab.company.local/legacy/fx-remit.git "$ws\src"
# DBA 提供的 DDL / SP 檔案複製到 $ws\db\...（須先經資安確認不含資料）
```

### 10.4 步驟 3：產生 Digest

```powershell
$ctx = "D:\developer\context\fx-remit"
New-Item -ItemType Directory -Force $ctx | Out-Null

# 3-1 鳥瞰：只取 Tree 與建置 / 設定檔
gitingest "$ws\src" -i "build.xml" -i "pom.xml" -i "**/web.xml" -i "**/struts-config*.xml" -i "**/applicationContext*.xml" -i "**/ejb-jar.xml" -o "$ctx\00-overview.txt"

# 3-2 Web 層
gitingest "$ws\src" -i "**/*Action.java" -i "**/*Servlet.java" -i "**/*.jsp" -i "**/*Form.java" -o "$ctx\10-web.txt"

# 3-3 Service / DAO
gitingest "$ws\src" -i "**/service/**/*.java" -i "**/dao/**/*.java" -i "**/*Mapper.xml" -o "$ctx\20-service-dao.txt"

# 3-4 Batch 與介接
gitingest "$ws\src" -i "**/batch/**" -i "**/mq/**" -i "**/sftp/**" -i "**/*.sh" -o "$ctx\30-batch-interface.txt"

# 3-5 資料庫物件（Repository 外補齊的資料）
gitingest "$ws\db" -i "**/*.sql" -i "**/*.pkb" -i "**/*.pks" -o "$ctx\40-db.txt"

# 3-6 .NET 周邊工具
gitingest "$ws\src\tools-dotnet" -i "**/*.vb" -i "**/*.cs" -i "**/*.config" -e "**/bin/" -e "**/obj/" -o "$ctx\50-dotnet.txt"
```

### 10.5 步驟 4～6：結構、模組與分層分析

```text
【角色】你是銀行系統逆向工程專家。
【輸入】00-overview.txt（設定與目錄樹）、10-web.txt、20-service-dao.txt。
【任務】
1. 從 struts-config.xml 與 web.xml 建立「URL → Action → Service → DAO」對照表。
2. 依 Java Package 劃分功能模組，說明每個模組職責。
3. 標出跨模組直接呼叫 DAO、在 JSP 中寫 SQL 等反模式。
【限制】只能依 Digest 回答，所有結論附檔案路徑；推論內容標示「推論」。
【輸出】
| URL | Action 類別 | Service 方法 | DAO 方法 | 資料表 | 備註 |
```

模組分析範例（AI 產出格式示意）：

| 模組 | 主要類別 | 職責 | 相依模組 | 證據路徑 |
| --- | --- | --- | --- | --- |
| 匯款申請 | `RemitApplyAction`、`RemitApplyService` | 受理臨櫃與網銀匯出匯款 | 客戶、匯率、額度 | `src/com/bank/fx/remit/apply/*` |
| 匯率 | `FxRateService` | 取得牌告與議價匯率 | DB2 主機介接 | `src/com/bank/fx/rate/*` |
| 電文 | `SwiftMsgBuilder` | 組 MT103 電文送 MQ | MQ | `src/com/bank/fx/mq/*` |

### 10.6 步驟 7：業務邏輯

```text
請以「匯出匯款申請」為例，追蹤從 RemitApplyAction.execute 到資料寫入的完整流程：
1. 以 Mermaid sequenceDiagram 表示。
2. 列出每一步的驗證規則（金額上限、洗錢防制檢核、營業時間）。
3. 列出交易邊界（Transaction 開始與結束點）與 Rollback 條件。
4. 無法從程式碼確認的規則（可能在 SP 或設定中）列為待確認。
```

### 10.7 步驟 8：SQL 與 Stored Procedure

```text
【輸入】20-service-dao.txt、40-db.txt
【任務】
1. 列出所有 SQL 與呼叫的 Stored Procedure，對應呼叫端 Java 方法。
2. 為每個 SP 說明：參數、讀寫的資料表、主要邏輯、例外處理、COMMIT 位置。
3. 找出動態 SQL 串接（SQL Injection 風險）。
【輸出】
| 呼叫端 | SQL / SP | 讀取表 | 寫入表 | 交易控制 | 風險 |
```

### 10.8 步驟 9～10：外部介接與 Batch

```text
【輸入】30-batch-interface.txt、00-overview.txt
【任務】
1. 列出所有 MQ Queue（名稱、方向、電文格式、對應類別）。
2. 列出所有 SFTP / FTPS 傳輸（主機變數名稱、目錄、檔名規則、加解密、重送機制）。
3. 列出所有 Batch Job（進入點、參數、讀寫檔案與資料表、失敗重跑方式）。
【限制】主機位址、帳號密碼若出現在 Digest 中，請不要輸出原值，並在報告中標示「發現機敏設定」。
```

### 10.9 步驟 11～12：資料流、例外處理與安全

```text
1. 以 Mermaid flowchart 畫出「申請 → 審核 → 電文 → 對帳」資料流，標示同步 / 非同步與資料儲存位置。
2. 盤點例外處理：catch 後吞掉例外、只印 stack trace、未 Rollback 的地方。
3. 盤點 Authentication / Authorization：登入機制、權限檢查位置、是否有未檢查權限的 Action。
```

### 10.10 步驟 13～14：產生架構文件與逆向工程規格書

逆向工程規格書範本：

```markdown
# 外匯匯款系統 逆向工程規格書

## 0. 文件資訊
- 分析範圍：fx-remit @ <commit sha>，Digest 產生日期 2026-11-30
- 分析工具：Gitingest 0.3.1、<AI 工具與模型>、人工確認者 <姓名>

## 1. 系統概觀（架構圖、技術清單）
## 2. 模組說明（模組表、相依關係）
## 3. 功能清單（URL / 畫面 / 對應程式）
## 4. 業務流程（Sequence Diagram、驗證規則）
## 5. 資料存取（SQL / SP 清單、資料表 CRUD 矩陣）
## 6. 外部介接（MQ、SFTP、主機）
## 7. 批次作業
## 8. 例外處理與安全
## 9. 系統相依性清單（函式庫版本、EOL 狀態）
## 10. 待確認清單（AI 推論、缺少的資料、需 SME 確認）
## 11. 驗證紀錄（確認方式、確認人、日期）
```

### 10.11 步驟 15：人工確認

| 確認對象 | 方式 |
| --- | --- |
| 業務規則 | 業務窗口 / SME 訪談 |
| 呼叫關係 | APM（例如 Dynatrace、Elastic APM）實際 Trace |
| SQL | 資料庫 AWR / 稽核紀錄 |
| Batch | 排程系統執行紀錄 |
| 介接 | MQ 監控、SFTP 傳輸紀錄 |

### 10.12 常見風險與注意事項

| 風險 | 說明 | 對策 |
| --- | --- | --- |
| 資料不在 Repository | DDL、SP、排程、設定 | 步驟 2 補齊 |
| Runtime 行為不可見 | 反射、動態 Class 載入、設定驅動流程 | APM、Log 佐證 |
| AI 幻覺 | 編造不存在的類別或流程 | 強制附路徑、人工抽查 |
| 機敏資料外洩 | 舊系統常把密碼寫在程式或設定 | `.gitingestignore` + Gitleaks + 只用核准 AI |
| 編碼問題 | Big5 / MS950 原始碼 | 先轉 UTF-8 副本再產生 Digest【待確認：Gitingest 對 Big5 的處理】 |
| Digest 過大 | 數十萬行 | 分模組、分層 |

**本章注意事項**：Gitingest 只能提供檔案與程式碼上下文，**無法單獨保證** 還原完整業務邏輯、Runtime 行為、資料庫實際結構或執行時呼叫關係；逆向工程成果必須經人工確認後才可作為正式文件。

---

## 第 11 章：應用案例三 — Framework Upgrade

### 11.1 案例背景與目標

| 項目 | 升級前 | 升級後 |
| --- | --- | --- |
| Java | 8 | 25（LTS） |
| Spring Boot | 2.7.x | 4.x |
| Spring Framework | 5.3.x | 7.x |
| Java EE / Jakarta | `javax.*` | `jakarta.*` |
| 前端 | Vue 2.7 + Vuex + Element UI | Vue 3 + Pinia + PrimeVue |
| 建置 | Maven 3.6 | Maven 3.9.x（Maven 4 視相容性評估） |

> 版本目標需依專案實際狀況與各官方 Migration Guide、支援週期確認；本例僅示範流程。

### 11.2 升級流程

```mermaid
flowchart TD
    A["1 Gitingest 產生舊系統 Digest"] --> B["2 分析目前 Framework 與版本"]
    B --> C["3 分析 Dependencies"]
    C --> D["4 找出 Deprecated API"]
    D --> E["5 找出不相容程式碼"]
    E --> F["6 分析設定檔"]
    F --> G["7 查詢官方 Migration Guide<br/>與 Release Notes"]
    G --> H["8 升級差異分析表"]
    H --> I["9 分階段升級計畫"]
    I --> J["10 分階段修改程式"]
    J --> K["11 編譯"]
    K --> L["12 單元測試"]
    L --> M["13 整合測試"]
    M --> N["14 回歸測試"]
    N --> O{"通過?"}
    O -- 否 --> J
    O -- 是 --> P["15 升級報告"]
```

**圖說**：AI 分析只到步驟 9 的「計畫」；步驟 10 之後每一階段都必須以編譯與測試結果作為進入下一階段的條件。

### 11.3 步驟 1：產生舊系統 Digest

```powershell
$src = "D:\developer\repos\loan-system"
$ctx = "D:\developer\context\loan-upgrade"
New-Item -ItemType Directory -Force $ctx | Out-Null
$sha = git -C $src rev-parse --short HEAD

# 建置與設定（升級分析最重要）
gitingest $src -i "pom.xml" -i "**/pom.xml" -i "*.gradle" -i "**/application*.yml" -i "**/application*.properties" `
  -i "**/*.xml" -e "**/*-prod.*" -o "$ctx\build-config_$sha.txt"

# 後端原始碼（含測試：升級需要測試作為安全網）
gitingest "$src\backend" -i "src/**/*.java" -o "$ctx\backend_$sha.txt"

# 前端
gitingest "$src\frontend" -i "package.json" -i "vue.config.js" -i "babel.config.js" -i "src/**" -e "src/assets/" -o "$ctx\frontend_$sha.txt"
```

另外以建置工具取得「實際解析後」的相依樹（Gitingest 只看得到宣告）：

```powershell
mvn -f "$src\pom.xml" -q dependency:tree "-DoutputFile=$ctx\dependency-tree.txt" "-DappendOutput=true"
Set-Location "$src\frontend"; npm ls --all > "$ctx\npm-ls.txt"
```

### 11.4 步驟 2～6：AI 分析

```text
【角色】你是 Java / Spring 升級專家。
【輸入】build-config_*.txt、backend_*.txt、dependency-tree.txt
【任務】
1. 列出目前 Java、Spring Boot、Spring Framework、Hibernate、Servlet API 等版本。
2. 列出所有直接與間接相依中，已 EOL 或與 Spring Boot 4.x 不相容者。
3. 搜尋 javax.* import、WebSecurityConfigurerAdapter、spring.factories 自動設定、
   已移除的設定屬性、Java 8 以後被移除的 API（例如 javax.xml.bind）。
4. 分析 application*.yml 中需要更名或移除的屬性。
【限制】
- 不可只憑記憶判定相容性；每一項請標示「需查官方 Migration Guide 確認」或提供官方文件名稱。
- 每項附檔案路徑與出現次數。
【輸出】
| 類別 | 項目 | 目前狀態 | 位置 | 影響程度 | 建議處理 | 需查證文件 |
```

### 11.5 步驟 7：查詢官方 Migration Guide

| 對象 | 官方資料 |
| --- | --- |
| Spring Boot | Spring Boot 3.0 / 4.0 Migration Guide（GitHub Wiki）、各版 Release Notes |
| Spring Framework | Upgrading to Spring Framework 6.x / 7.x（GitHub Wiki） |
| Spring Security | Migration Guide |
| Jakarta EE | Jakarta EE Platform Specification、各實作的升級說明 |
| Java | Oracle JDK Migration Guide、各版 Removed APIs 清單 |
| Hibernate | ORM Migration Guide |
| Vue | Vue 3 Migration Guide（含 Migration Build） |
| Maven | Maven 4 相容性說明 |

> **規則**：AI 產出的每一項「不相容」判斷，都要能對應到官方文件的段落；對應不到者列為待確認。

### 11.6 步驟 8：升級差異分析表（範例）

| # | 類別 | 升級前 | 升級後 | 變更內容 | 影響檔案數 | 風險 | 自動化工具 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Namespace | `javax.servlet` | `jakarta.servlet` | import 更名 | 128 | 中 | OpenRewrite |
| 2 | Security | `WebSecurityConfigurerAdapter` | `SecurityFilterChain` Bean | 設定重寫 | 3 | 高 | 人工 |
| 3 | 設定屬性 | 舊屬性名 | 新屬性名 | 屬性更名 | 12 | 低 | spring-boot-properties-migrator |
| 4 | JAXB | JDK 內建 | 外部相依 | 加入相依 | 5 | 中 | 人工 |
| 5 | 前端狀態管理 | Vuex | Pinia | Store 改寫 | 18 | 中 | 人工 + AI |
| 6 | UI 元件庫 | Element UI | PrimeVue | 元件替換 | 96 | 高 | 人工 + AI |

### 11.7 步驟 9：分階段升級計畫

| 階段 | 內容 | 驗收條件 |
| --- | --- | --- |
| P0 | 建立測試安全網：補齊關鍵流程測試、建立回歸測試基準 | 基準測試全數通過並保存結果 |
| P1 | Java 8 → 17（維持 Spring Boot 2.7） | 編譯、單元與整合測試通過 |
| P2 | Spring Boot 2.7 → 3.x、`javax` → `jakarta` | 同上 + 安全測試 |
| P3 | Java 17 → 25、Spring Boot 3.x → 4.x | 同上 + 效能基準比對 |
| P4 | 前端 Vue 2 → Vue 3（可用 Migration Build 過渡） | E2E 測試通過 |
| P5 | 清理過渡設定、移除 properties-migrator | 回歸測試通過 |

### 11.8 步驟 10～14：修改與驗證

每階段 AI 實作 Prompt：

```text
請執行升級計畫 P2 的第 1 批：將 com.bank.loan.web 套件的 javax.servlet 改為 jakarta.servlet。
- 只修改 src/main/java/com/bank/loan/web/** 與對應測試
- 不可變更任何業務邏輯與交易邊界（@Transactional 位置與屬性不得改動）
- 完成後執行：mvn -q -pl backend clean verify
- 回報：修改檔案清單、編譯結果、測試結果；失敗時停止並說明，不可刪除或停用測試
```

驗證指令：

```powershell
mvn -q clean verify                       # 編譯 + 單元測試
mvn -q verify -Pintegration-test          # 整合測試（依專案 Profile）
npm run test:unit; npm run test:e2e       # 前端
```

### 11.9 步驟 15：升級報告與評估表

升級評估表：

| 評估項目 | 結果 | 證據 |
| --- | --- | --- |
| 編譯 | 通過 / 失敗 | CI Job 連結 |
| 單元測試 | 通過數 / 總數 | 報告 |
| 整合測試 | 通過數 / 總數 | 報告 |
| 回歸測試 | 與基準差異 | 差異報告 |
| 效能 | 與基準差異（TPS、P95） | 壓測報告 |
| 弱點掃描 | 高 / 中 / 低 | 掃描報告 |
| 業務邏輯保持 | 關鍵交易比對結果 | 對帳 / 交易比對 |
| 交易完整性 | Rollback 測試 | 測試紀錄 |
| 待處理項目 | 清單 | Issue 連結 |

**本章實務案例**：AI 在差異分析中漏掉了 `spring.factories` 自動設定的變更；因 P2 階段整合測試失敗而被發現。這說明「不得只依程式碼文字判定升級成功」，測試是必要的安全網。

**本章注意事項**：Gitingest 只提供「宣告層」的相依資訊，實際相依樹需以 `mvn dependency:tree`、`npm ls` 補充；每階段都要以編譯與測試結果作為放行條件。

---

## 第 12 章：企業內部 Docker Self-hosting

> **原則**：官方 `compose.yml` 的 `dev` Profile（含 MinIO 預設帳密、DEBUG、原始碼掛載）只能用於開發；正式環境設定必須依本章重新設計。

### 12.1 自架前必須理解的安全特性

| 特性 | 官方現況 | 企業影響 |
| --- | --- | --- |
| 使用者認證 | **無內建登入 / 認證機制** | 必須由 Reverse Proxy（SSO、OAuth2 Proxy）或網段隔離保護 |
| Rate Limit | slowapi，`/api/ingest` 每分鐘 10 次（依來源 IP） | 經 Reverse Proxy 後所有請求可能被視為同一 IP，需確認 Proxy Header 處理【待確認】 |
| 對外連線 | Server 會依使用者輸入的 URL 執行 Git Clone | 存在 SSRF 類風險，必須以 Egress 白名單限制只能連到核准的 Git Host |
| Host 驗證 | `TrustedHostMiddleware` + `ALLOWED_HOSTS` | 必須設定為內部網域 |
| PAT | 使用者可在網頁輸入 PAT | PAT 會經過 Server；需 HTTPS、禁止記錄 |

### 12.2 Dockerfile 分析與企業調整

官方 Dockerfile 已具備：多階段建置、Base Image 以 SHA 固定、非 root 使用者、`--no-install-recommends`。企業建議補強【企業整合建議】：

```dockerfile
# 企業版：以官方 Dockerfile 為基礎的覆寫層（概念範例）
ARG GITINGEST_IMAGE=registry.company.local/gitingest/gitingest:0.3.1
FROM ${GITINGEST_IMAGE}

USER root
# 加入公司 Root CA（TLS Inspection / 內部 GitLab 憑證）
COPY company-root-ca.crt /usr/local/share/ca-certificates/company-root-ca.crt
RUN update-ca-certificates
ENV REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
    SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
    GIT_SSL_CAINFO=/etc/ssl/certs/ca-certificates.crt \
    TIKTOKEN_CACHE_DIR=/opt/tiktoken-cache
# 預先放入 tiktoken 編碼快取，避免執行時對外下載
COPY --chown=1000:1000 tiktoken-cache/ /opt/tiktoken-cache/

USER appuser
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD curl -fsS http://127.0.0.1:8000/health || exit 1
```

### 12.3 Docker Image 管理

```powershell
# 1. 以官方 Tag 建置並推送內部 Registry
git -C D:\developer\repos\gitingest checkout v0.3.1
docker build -t registry.company.local/gitingest/gitingest:0.3.1 `
  --build-arg APP_VERSION=0.3.1 D:\developer\repos\gitingest
docker push registry.company.local/gitingest/gitingest:0.3.1

# 2. 取得 Digest 作為部署依據
docker image inspect registry.company.local/gitingest/gitingest:0.3.1 --format "{{index .RepoDigests 0}}"
```

### 12.4 Docker Container 執行（單機最小範例）

```powershell
docker run -d --name gitingest `
  -p 127.0.0.1:8000:8000 `
  --read-only --tmpfs /tmp:rw,size=2g `
  --cap-drop ALL --security-opt no-new-privileges `
  --memory 2g --cpus 2 `
  -e ALLOWED_HOSTS="gitingest.company.local,localhost,127.0.0.1" `
  -e GITINGEST_SENTRY_SEND_DEFAULT_PII=false `
  registry.company.local/gitingest/gitingest:0.3.1
```

> 【待確認】`--read-only` 下 Git 或應用程式是否需要寫入 `/home/appuser` 等其他路徑，需 PoC 驗證；若失敗，可額外加 `--tmpfs /home/appuser`。

### 12.5 Docker Compose（企業正式環境範例）

```yaml
# D:\tools\gitingest-deploy\compose.prod.yml（企業整合建議）
name: gitingest

services:
  app:
    image: registry.company.local/gitingest/gitingest:0.3.1@sha256:<固定 digest>
    command: ["python", "-m", "server"]
    user: "1000:1000"
    restart: unless-stopped
    env_file: .env.prod
    environment:
      PYTHONUNBUFFERED: "1"
      PYTHONDONTWRITEBYTECODE: "1"
    ports:
      - "127.0.0.1:8000:8000"          # 只給本機 Reverse Proxy
      - "127.0.0.1:9090:9090"          # Metrics 只給本機 Prometheus Agent
    read_only: true
    tmpfs:
      - /tmp:rw,size=4g
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 4g
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:8000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "5"
    networks: [gitingest-net]

  proxy:
    image: nginx:1.27-alpine
    restart: unless-stopped
    depends_on:
      app:
        condition: service_healthy
    ports:
      - "443:443"
    volumes:
      - ./nginx/gitingest.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro
    networks: [gitingest-net]

networks:
  gitingest-net:
    driver: bridge
```

> 上例 `proxy` 與 `app` 在同一網路，Nginx 以 `http://app:8000` 存取；此時 `app` 的 `ports` 也可完全移除，只保留內部網路。

### 12.6 Environment Variables（正式環境 `.env.prod`）

```dotenv
# ===== .env.prod（權限 600，不進 Git）=====
ALLOWED_HOSTS=gitingest.company.local

# Metrics：容器內綁 0.0.0.0，主機端由 compose 綁 127.0.0.1
GITINGEST_METRICS_ENABLED=true
GITINGEST_METRICS_HOST=0.0.0.0
GITINGEST_METRICS_PORT=9090

# Sentry：使用內部自架 Sentry；PII 一律關閉
GITINGEST_SENTRY_ENABLED=true
GITINGEST_SENTRY_DSN=https://<key>@sentry.company.local/12
GITINGEST_SENTRY_ENVIRONMENT=production
GITINGEST_SENTRY_SEND_DEFAULT_PII=false
GITINGEST_SENTRY_TRACES_SAMPLE_RATE=0.1
GITINGEST_SENTRY_PROFILE_SESSION_SAMPLE_RATE=0.0

# S3（選用，見 12.9）
# S3_ENABLED=true
# S3_ENDPOINT=https://minio.company.local
# S3_ACCESS_KEY=<由 Vault 注入>
# S3_SECRET_KEY=<由 Vault 注入>
# S3_BUCKET_NAME=gitingest-digests
# S3_REGION=us-east-1
# S3_DIRECTORY_PREFIX=prod
# S3_ALIAS_HOST=https://minio.company.local/gitingest-digests

# 不設定 GITHUB_TOKEN：Server 不持有共用 Token，由使用者逐次輸入或改用本機 CLI
```

> **注意**：`GITINGEST_METRICS_ENABLED` 只要「有設定」即啟用（即使值為 `false`），要停用必須整行移除。

### 12.7 Application Server

- 啟動方式：`python -m server`（官方），內部以 uvicorn 執行 FastAPI。
- Worker 數、uvicorn 參數是否可由環境變數調整【待確認】；需要水平擴充時，以「多個容器 + Reverse Proxy 負載平衡」為主。

### 12.8 Network

| 方向 | 允許 | 說明 |
| --- | --- | --- |
| Inbound | 僅 Reverse Proxy 443 | 來源限制為公司內網網段 |
| Outbound | 內部 GitLab / GitHub Enterprise、Sentry、Registry | **其他一律拒絕**，降低 SSRF 與外洩風險 |
| Metrics | 僅 Prometheus 主機 | 防止 Repository URL 標籤外流 |

### 12.9 Volume、Temporary Storage 與 S3 / MinIO

| 模式 | 適用 | 說明 |
| --- | --- | --- |
| 本機暫存（`/tmp/gitingest`） | 單機、使用量小 | 建議 `tmpfs` 或獨立 Volume，並排程清理 |
| S3 / MinIO | 多容器、需要快取 | 使用 `S3_*` 變數；Bucket 需加密、設定 Lifecycle（例如 7 天自動刪除） |

暫存清理排程【企業整合建議】：

```bash
# Linux crontab：每小時清除 60 分鐘前的暫存
0 * * * * docker exec gitingest-app-1 sh -c 'find /tmp/gitingest -mindepth 1 -maxdepth 1 -mmin +60 -exec rm -rf {} +'
```

MinIO Lifecycle：

```bash
mc ilm rule add company-minio/gitingest-digests --expire-days 7
```

### 12.10 ALLOWED_HOSTS

- 以逗號分隔，支援 `*.domain` 萬用字元（Starlette TrustedHostMiddleware）。
- 正式環境只列出實際對外網域，例如 `gitingest.company.local`；不要保留 `gitingest.com`。

### 12.11 Metrics

```yaml
# prometheus.yml 片段
scrape_configs:
  - job_name: gitingest
    static_configs:
      - targets: ["gitingest-host.company.local:9090"]
```

重點指標：`gitingest_ingest_total{status=...}`（依狀態碼統計成功 / 失敗）。建議告警：5 分鐘內非 200 比例超過 20%。

### 12.12 Sentry

- 使用公司自架 Sentry，**禁止**送往外部 SaaS（除非資安核准）。
- `GITINGEST_SENTRY_SEND_DEFAULT_PII=false`；Sentry 端再設定 Data Scrubbing（遮蔽 `token`、`authorization`）。

### 12.13 Logging

- 容器 Log 以 `json-file` 輪替，或送至公司 ELK / Loki。
- 檢查 Log 中是否出現 PAT（例如 Clone URL 內含 Token）；若發現，以 Log Pipeline 遮蔽並通報【待確認：0.3.1 Clone 時 Token 的傳遞方式與 Log 內容】。

### 12.14 Health Check

| 檢查 | 端點 | 預期 |
| --- | --- | --- |
| Liveness | `GET /health` | `{"status": "healthy"}` |
| 輕量檢查 | `HEAD /` | 200 |
| 功能檢查（Smoke Test） | `POST /api/ingest` 對內部測試 Repository | 200 且含 `summary` |

```powershell
Invoke-RestMethod https://gitingest.company.local/health
$body = @{ input_text = "https://gitlab.company.local/platform/smoke-test-repo"; max_file_size = 512; pattern_type = "exclude"; pattern = "" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri https://gitingest.company.local/api/ingest -ContentType "application/json" -Body $body | Select-Object short_repo_url, summary
```

### 12.15 Reverse Proxy 與 HTTPS / TLS

```nginx
# nginx/gitingest.conf（企業整合建議）
server {
    listen 443 ssl;
    http2 on;
    server_name gitingest.company.local;

    ssl_certificate     /etc/nginx/certs/gitingest.crt;
    ssl_certificate_key /etc/nginx/certs/gitingest.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    # 只允許公司內網
    allow 10.0.0.0/8;
    deny  all;

    client_max_body_size 1m;
    proxy_read_timeout   300s;

    # 不記錄 Query String，避免 GET /api/{user}/{repo}?token=... 寫入 Access Log
    log_format no_query '$remote_addr - $remote_user [$time_local] "$request_method $uri" $status $body_bytes_sent';
    access_log /var/log/nginx/access.log no_query;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;

    location / {
        # 建議前置 SSO（例如 oauth2-proxy 的 auth_request），此處省略
        proxy_pass http://app:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }

    # Metrics 不經 Proxy 對外
    location /metrics { return 404; }
}
```

### 12.16 內部 DNS

- 申請 `gitingest.company.local` A Record 指向 Reverse Proxy。
- 憑證由公司內部 CA 簽發，SAN 包含該網域。

### 12.17 備份與還原

| 項目 | 是否需備份 | 方式 |
| --- | --- | --- |
| 應用程式容器 | 否（無狀態） | 由 Image 重建 |
| Image | 是 | 內部 Registry 保留至少前 2 版 |
| `compose.prod.yml`、Nginx 設定 | 是 | 存入基礎設施 Git Repository |
| `.env.prod` | 是（加密） | Vault / 密碼保管系統 |
| S3 Digest | 通常否 | 屬可重產的暫存資料；Lifecycle 自動刪除 |

還原步驟：取得設定 → 拉取指定 Digest 的 Image → `docker compose -f compose.prod.yml up -d` → Health Check → Smoke Test。

### 12.18 容器重啟與故障排除

```powershell
docker compose -f compose.prod.yml ps
docker compose -f compose.prod.yml logs --tail 200 app
docker inspect --format "{{json .State.Health}}" gitingest-app-1
docker compose -f compose.prod.yml restart app
docker exec gitingest-app-1 sh -c "du -sh /tmp/gitingest 2>/dev/null; df -h /tmp"
```

### 12.19 Windows 部署方式

| 項目 | 建議 |
| --- | --- |
| 平台 | Docker Desktop（WSL2 Backend），Disk Image 放 `D:\docker` |
| 定位 | **僅限個人或小組 PoC**，不作為正式共用服務 |
| 部署目錄 | `D:\tools\gitingest-deploy` |
| 開機自動啟動 | Docker Desktop 設定「Start when you sign in」+ `restart: unless-stopped` |

### 12.20 Linux 部署方式

```bash
sudo mkdir -p /opt/gitingest && cd /opt/gitingest
sudo cp compose.prod.yml .env.prod ./ && sudo chmod 600 .env.prod
docker compose -f compose.prod.yml pull
docker compose -f compose.prod.yml up -d
docker compose -f compose.prod.yml ps
```

### 12.21 Podman 相容性評估

| 項目 | 評估 |
| --- | --- |
| Image 執行 | OCI 相容，可用 `podman run` 執行 |
| Compose | `podman compose`（委派給 docker-compose 或 podman-compose）；`profiles`、`depends_on.condition` 支援度依版本而異【待確認】 |
| Rootless UID | 容器內 `1000:1000` 會映射到主機 subuid；掛載 Volume 時可能需要 `--userns=keep-id` 或 `:U` 選項 |
| Health Check | Podman 支援 `HEALTHCHECK`，需 systemd timer 觸發 |
| 建議 | RHEL 環境可用 Podman + Quadlet（systemd）管理；導入前完成 PoC |

### 12.22 企業正式環境建議架構

```mermaid
flowchart LR
    subgraph Users["公司內網使用者"]
        B["瀏覽器 / AI Agent / CLI"]
    end
    subgraph DMZ["內部服務區"]
        SSO["SSO / OAuth2 Proxy"]
        RP["Nginx Reverse Proxy<br/>TLS / IP 白名單"]
    end
    subgraph App["Gitingest 服務區"]
        A1["gitingest app #1"]
        A2["gitingest app #2"]
        T[("tmpfs /tmp")]
    end
    subgraph Infra["共用基礎設施"]
        GL["內部 GitLab / GitHub Enterprise"]
        S3[("MinIO 加密 Bucket<br/>Lifecycle 7 天")]
        SEN["自架 Sentry"]
        PROM["Prometheus / Grafana"]
        LOG["ELK / Loki"]
        REG["內部 Registry"]
    end

    B --> RP
    RP --> SSO
    RP --> A1 & A2
    A1 & A2 --> T
    A1 & A2 -->|"Egress 白名單"| GL
    A1 & A2 --> S3
    A1 & A2 --> SEN
    PROM --> A1 & A2
    A1 & A2 --> LOG
    REG -.-> A1 & A2
```

**圖說**：Gitingest 本身無認證，因此 SSO 與 IP 白名單在 Proxy 層完成；Egress 只允許內部 Git Host，避免被當成跳板存取任意網址；所有觀測資料留在內部。

**本章注意事項**：不可直接把官方 `compose.yml` 的 `dev` 設定當成正式環境；Image 必須固定 Digest；Server 不應持有共用 PAT。

---

## 第 13 章：企業資訊安全與程式碼保護

### 13.1 三種使用方式的安全風險比較

| 面向 | 官方網站 gitingest.com | 本機 CLI / Python | 企業內部 Self-hosted |
| --- | --- | --- | --- |
| 原始碼離開公司 | **是**（第三方 Clone 與處理） | 否（Digest 留在本機） | 否（留在內部網路） |
| PAT 暴露給第三方 | **是**（私有 Repo 需輸入 PAT） | 否 | 否（但經過內部 Server） |
| 可處理內網 Git | 否 | 是 | 是 |
| 認證 / 存取控制 | 第三方控制 | 依個人電腦權限 | 需自建（SSO、IP 白名單） |
| 稽核紀錄 | 無法取得 | 需自行記錄 | 可整合 Proxy Log / SIEM |
| 第三方分析追蹤 | 官方網站使用 PostHog 等分析服務 | 無 | 可阻擋外連 |
| 快取 | 官方可能快取 Digest（0.3.0 起） | 無 | 自行控制 Lifecycle |
| 維運負擔 | 無 | 低 | 中～高 |
| **本公司允許範圍** | **只限公開開源 Repository** | 私有 Repo（遵守本章規範） | 私有 Repo（經資安核准上線後） |

### 13.2 Private Repository

1. 私有 Repository 一律在本機 CLI 或內部 Self-hosted 處理。
2. 優先「先 `git clone`，再以本機目錄產生 Digest」，認證交給 Git Credential Manager / SSH Key。
3. Digest 檔案存放在加密磁碟（BitLocker）與受控目錄，不放雲端同步資料夾。

### 13.3 PAT 管理與最小權限

| 規範 | 內容 |
| --- | --- |
| 類型 | Fine-grained PAT |
| 權限 | Contents: Read-only |
| 範圍 | 只選需要的 Repository |
| 期限 | 30 天以內 |
| 傳遞 | `GITHUB_TOKEN` Session 環境變數；不寫入指令列、檔案、程式碼 |
| 撤銷 | 專案結束或疑似外洩時立即撤銷，並通報資安 |

### 13.4 Secret Management

- 自架環境的 S3 金鑰、Sentry DSN 由 Vault / 密碼保管系統注入。
- `.env.prod` 權限 600，不進 Git。
- 自動化排程使用的 Token 存在 CI Secret（GitHub Actions Secrets、GitLab CI Variables 的 Masked + Protected）。

### 13.5 敏感檔案排除

三層防護：

1. **來源層**：Repository 本身不應有 Secret（Pre-commit Gitleaks）。
2. **擷取層**：`.gitingestignore` + `-e` Pattern（第 7.6 節範本）。
3. **輸出層**：Digest 產生後再掃描（第 7.13 節）。

### 13.6 API 存取控制

- 自架 Server 前置 SSO（OAuth2 Proxy 等）。
- 若需提供 AI Agent 以 API 呼叫，改發 Service Account 並以 mTLS 或 API Gateway 控管【企業整合建議】。

### 13.7 HTTPS

- 一律 TLS 1.2 以上；PAT 只能經 HTTPS 傳送。
- 內部憑證由公司 CA 簽發，容器內需信任公司 Root CA（第 12.2 節）。

### 13.8 Network Isolation

- Gitingest Server 置於獨立網段；Egress 僅允許核准 Git Host。
- 禁止 Gitingest Server 存取資料庫網段與主機（Mainframe）網段。

### 13.9 Docker Security

| 項目 | 做法 |
| --- | --- |
| 非 root | 官方已使用 `appuser`（UID 1000） |
| 唯讀檔案系統 | `read_only: true` + `tmpfs` |
| 權限 | `cap_drop: ALL`、`no-new-privileges` |
| 資源 | CPU / Memory 限制，避免大型 Repository 拖垮主機 |
| Image 掃描 | Trivy / Grype（第 14 章） |
| 來源 | 內部 Registry，固定 Digest |

### 13.10 Temporary File 清理

- 遠端 Clone 的暫存目錄由 Gitingest 於處理後刪除；Server 端 Digest 暫存需排程清理（第 12.9 節）。
- 個人電腦：定期清理 `%TEMP%\gitingest` 與 `D:\developer\context` 中的過期 Digest。

```powershell
# 刪除 30 天前的 Digest
Get-ChildItem D:\developer\context -Recurse -File -Filter *.txt |
  Where-Object LastWriteTime -lt (Get-Date).AddDays(-30) | Remove-Item -WhatIf
```

（確認清單無誤後移除 `-WhatIf` 再執行。）

### 13.11 Storage Encryption

- 個人電腦：BitLocker。
- S3 / MinIO：Server-Side Encryption（SSE-KMS / SSE-S3）、Bucket 不公開、Presigned URL 短效。

### 13.12 Log 敏感資訊遮蔽

- Nginx 不記錄 Query String（第 12.15 節範例）。
- Sentry 關閉 PII 並啟用 Data Scrubbing。
- Prometheus `url` Label 含 Repository 名稱，Metrics 端點不得對外。

### 13.13 個人資料保護

- 測試資料、範例資料（CSV、JSON、SQL INSERT）可能含真實客戶資料，**一律排除**。
- 若 Repository 中發現個資，停止產生 Digest，通報資料保護窗口。

### 13.14 原始碼外洩風險

| 外洩途徑 | 對策 |
| --- | --- |
| 上傳至公開網站 | 政策禁止 + Proxy 封鎖 gitingest.com 的 POST（視公司政策） |
| 上傳至未核准 AI | 只允許核准清單內的 AI 服務 |
| Digest 檔案外流 | 加密磁碟、DLP 監控 `.txt` 大檔外寄 |
| 共用資料夾 | 存取權限依專案成員設定 |

### 13.15 AI 模型資料使用政策

- 只使用契約明載「不使用客戶資料訓練模型」的企業方案。
- 確認資料保存期間、資料所在地區、刪除機制。
- 銀行核心系統程式碼是否可送外部模型，依公司 AI 治理委員會決議。

### 13.16 程式碼授權與 MIT License

- Gitingest 本身為 MIT，可內部使用與修改。
- 分析「第三方開源專案」時，AI 產生的程式碼若大量引用該專案內容，需檢查該專案授權（GPL 等傳染性授權）。

### 13.17 Audit Log

| 記錄項目 | 來源 |
| --- | --- |
| 誰、何時、分析哪個 Repository | Reverse Proxy Log（使用者身分由 SSO Header 取得）、CLI 包裝腳本紀錄 |
| Digest 送往哪個 AI 服務 | AI Gateway Log |
| Secret 掃描結果 | Gitleaks 報告 |

CLI 使用紀錄包裝範例【企業整合建議】：

```powershell
function Invoke-CompanyGitingest {
    param([Parameter(Mandatory)][string]$Source, [string[]]$GitingestArgs = @())
    $log = "D:\developer\context\gitingest-audit.csv"
    $sha = if (Test-Path $Source) { git -C $Source rev-parse --short HEAD 2>$null } else { "remote" }
    [pscustomobject]@{ Time = (Get-Date -Format s); User = $env:USERNAME; Source = $Source; Commit = $sha; Args = ($GitingestArgs -join " ") } |
        Export-Csv $log -Append -NoTypeInformation -Encoding UTF8
    gitingest $Source @GitingestArgs
}

# 使用方式
Invoke-CompanyGitingest -Source D:\developer\repos\order-service -GitingestArgs @("-e", "src/test/", "-o", "order.txt")
```

### 13.18 資安弱點掃描

- Python 相依：`pip-audit`。
- Image：Trivy、Grype。
- 原始碼：官方 Repository 有 CodeQL 與 OpenSSF Scorecard，可作為參考，但企業仍須自行掃描。

```powershell
python -m pip install pip-audit
pip-audit -r D:\tools\gitingest-runner\requirements.lock.txt
docker run --rm aquasec/trivy:latest image registry.company.local/gitingest/gitingest:0.3.1
```

### 13.19 企業 AI Governance

| 治理項目 | 規範 |
| --- | --- |
| 工具白名單 | Gitingest 版本、AI 工具與模型需列入核准清單 |
| 資料分級 | 機密等級「極機密」的系統不得產生 Digest 給外部模型 |
| 人工審查 | AI 產出的分析與程式碼須經人工確認 |
| 紀錄保存 | Digest 產生紀錄、AI 使用紀錄保存期限依公司規定 |
| 教育訓練 | 使用前完成本手冊與資安課程 |

**本章注意事項**：**未經公司資安單位核准，不得將私有原始碼、銀行系統程式碼、客戶資料或機敏設定上傳至公開網站或未核准的 AI 服務。**

---

## 第 14 章：系統維護與版本升級

### 14.1 Gitingest 版本管理

| 項目 | 規範 |
| --- | --- |
| 版本鎖定 | `gitingest==0.3.1`；Image 以 Digest 固定 |
| 版本登記 | 內部工具清冊記錄版本、安裝方式、負責人 |
| 內部鏡像 | Wheel 存放於 Nexus / Artifactory；Image 存於內部 Registry |

### 14.2 PyPI 套件更新

```powershell
python -m pip index versions gitingest      # 查詢可用版本
python -m pip install --upgrade "gitingest==<新版本>"
pipx upgrade gitingest
```

### 14.3 Docker Image 更新

```powershell
git -C D:\developer\repos\gitingest fetch --tags
git -C D:\developer\repos\gitingest checkout <新 Tag>
docker build -t registry.company.local/gitingest/gitingest:<新版本> D:\developer\repos\gitingest
```

### 14.4 GitHub Release 追蹤

- 在 GitHub 對 `coderamp-labs/gitingest` 設定 Watch → Custom → Releases。
- 每月檢查 `CHANGELOG.md` 與 Releases。
- **活躍度監控**：截至 2026-11-30，最新 Release 仍為 0.3.1（2025-07-31）。建議每季記錄「最近 Commit 日期、開啟 Issue 數、安全公告」，連續兩季無更新且出現未修補弱點時，啟動替代方案評估（第 17 章）。

### 14.5 Breaking Changes

歷史上曾發生的重大變更：

| 版本 | 變更 | 影響 |
| --- | --- | --- |
| 0.1.3 | `ingest()` 由 async 改為 sync | 舊腳本 `await ingest()` 需改用 `ingest_async()` |
| 0.2.0 | 後端改為 REST API | 依賴舊表單 POST 的整合需改用 `/api/ingest` |
| 0.2.1 | Web 的 Max File Size 改以 KB 處理 | API 呼叫端需確認單位 |
| 後續 Commit | `.gitingest` TOML 設定檔 deprecate | 改用 `.gitingestignore` |

### 14.6 Python 相容性

- 0.3.1 宣告 `>=3.8`，classifiers 至 3.13。
- Python 3.14 以上的相容性【待確認】，升級 Python 前需以回歸測試驗證。

### 14.7 Dependency 更新

主要相依：`click`、`gitpython`、`httpx`、`loguru`、`pathspec`、`pydantic`、`python-dotenv`、`starlette`、`tiktoken`；Server 另有 `fastapi`、`uvicorn`、`boto3`、`prometheus-client`、`sentry-sdk`、`slowapi`。官方以 Renovate 管理相依更新。

### 14.8 CVE 弱點管理

| 嚴重度 | 修補時限（建議） |
| --- | --- |
| Critical | 7 天內 |
| High | 30 天內 |
| Medium | 90 天內 |
| Low | 下次例行更新 |

若官方未及時修補，可在內部 Image 中單獨升級有弱點的相依套件，並以回歸測試驗證【企業整合建議】。

### 14.9 Docker Image 掃描

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 registry.company.local/gitingest/gitingest:0.3.1
```

### 14.10 回歸測試

建立固定的回歸測試集【企業整合建議】：

| 測試 | 內容 | 預期 |
| --- | --- | --- |
| R1 | 本機小型 Repository | `Files analyzed` 與基準一致 |
| R2 | Include / Exclude 組合 | Tree 與基準一致 |
| R3 | 私有 Repository（測試用） | 成功 |
| R4 | `.gitingestignore` | 被排除檔案不出現 |
| R5 | 大型 Repository | 無錯誤、時間在基準 ±20% |
| R6 | Server `/health`、`/api/ingest` | 200 |

```python
"""回歸測試：比較新舊版本 Digest 的 Tree 是否一致（pytest）。"""
from pathlib import Path

from gitingest import ingest

BASELINE = Path(r"D:\tools\gitingest-regression\baseline")
FIXTURE = r"D:\tools\gitingest-regression\fixtures\sample-spring-app"


def test_tree_matches_baseline():
    _, tree, _ = ingest(FIXTURE, exclude_patterns="src/test/")
    expected = (BASELINE / "sample-spring-app.tree.txt").read_text(encoding="utf-8")
    assert tree == expected


def test_gitingestignore_respected():
    _, _, content = ingest(FIXTURE)
    assert "application-prod.yml" not in content
```

### 14.11 升級前備份

- 保留舊版 Wheel / Image / 設定檔。
- 記錄目前版本與 Image Digest。

### 14.12 Rollback

```powershell
# CLI
pipx install --force "gitingest==0.3.1"

# Server：將 compose 中的 image 改回舊 Digest
docker compose -f compose.prod.yml up -d
```

### 14.13 Log 監控

| 關鍵字 | 意義 | 處理 |
| --- | --- | --- |
| `Maximum file limit reached` | 超過 10,000 檔 | 提醒使用者縮小範圍 |
| `Maximum total size limit reached` | 超過 500 MB | 同上 |
| `Failed to download tiktoken model` | Token 估算失敗 | 檢查 tiktoken 快取 |
| `Rate limit` / 429 | 超過每分鐘 10 次 | 檢查是否有自動化濫用 |

### 14.14 Metrics 監控

- `gitingest_ingest_total` 依 `status` 統計成功率。
- 容器 CPU / Memory / `/tmp` 使用率（cAdvisor / Node Exporter）。

### 14.15 維運 SOP

#### 14.15.1 日常維護 SOP

1. 檢查 Health Check 與 Grafana 儀表板。
2. 檢查錯誤率與 429 次數。
3. 檢查 `/tmp` 使用率是否超過 70%。
4. 檢視 Sentry 新錯誤。

#### 14.15.2 每月維護 SOP

1. 檢查官方 Release、Issue、安全公告。
2. 執行 `pip-audit` 與 Trivy 掃描。
3. 清理過期 Digest 與 Log。
4. 檢視使用量與 KPI（第 18 章）。
5. 撤銷過期或未使用的 PAT。

#### 14.15.3 版本升級 SOP

1. 閱讀新版 Release Notes 與 Compare Diff，標出 Breaking Changes。
2. 於測試環境建置新版 Image，執行弱點掃描。
3. 執行回歸測試（14.10）。
4. 更新本手冊相關章節（CLI 參數、環境變數）。
5. 變更申請核准後上線；保留舊版供 Rollback。
6. 上線後執行 Smoke Test，觀察 24 小時。

#### 14.15.4 緊急弱點修補 SOP

1. 接獲 CVE 通報，評估影響（是否使用受影響元件、是否對外）。
2. Critical：必要時先停用服務或限縮網段。
3. 升級受影響相依套件或 Gitingest 版本，建置修補 Image。
4. 快速回歸測試（R1、R4、R6）。
5. 緊急變更上線，事後補完整回歸與報告。

### 14.16 故障排除清單

| 症狀 | 檢查項目 |
| --- | --- |
| 服務無回應 | 容器狀態、Health Check、Proxy 設定 |
| 400 Invalid host header | `ALLOWED_HOSTS` |
| 429 | Rate Limit；Proxy 後的來源 IP 判斷 |
| Clone 失敗 | Egress、憑證、PAT 權限、Host 命名規則 |
| Token 數缺失 | tiktoken 快取 |
| 暫存爆滿 | 清理排程、tmpfs 大小 |

**本章注意事項**：官方不提供 SLA、支援週期或企業維護服務；維運責任完全由公司承擔。

---

## 第 15 章：企業標準作業流程（SOP）

### 15.1 A. 新系統開發 SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 讓 AI Agent 在開發前理解公司共用平台與規範，產出符合規範的新系統 |
| 使用角色 | SA（規格）、SD（設計）、PG（實作）、Tech Lead（審查） |
| 前置條件 | 共用平台 Repository 讀取權限；核准的 AI 工具；Gitingest 0.3.1 |
| 使用工具 | Gitingest CLI、Gitleaks、AI Agent、Maven / npm、SonarQube |
| 預期產出 | 架構分析報告、可重用元件清單、系統設計、程式碼與測試 |

操作步驟：

1. 從「共用 Repository 清單」取得最新 Commit。
2. 依第 7.15 節策略產生各共用 Repository 的 Digest，檔名含 Commit。
3. 執行 Gitleaks 掃描。
4. 依第 16 章 Prompt 1～6 分析架構、元件、API。
5. 以 Prompt 20 產出系統設計，經 SD / Tech Lead 審查。
6. 在新 Repository 以 AI Agent 實作，限制修改範圍。
7. 編譯、測試、SonarQube、AI Code Review、人工 Review。

檢查項目：

- [ ] Digest 的 Commit 與共用平台最新版本一致
- [ ] 設計中引用的共用元件確實存在
- [ ] 無重複開發既有功能
- [ ] 測試全數通過

注意事項：Digest 不得 Commit 進新系統 Repository（放 `.context/` 並加入 `.gitignore`）。

### 15.2 B. 既有系統逆向工程 SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 為缺乏文件的 Legacy System 產出可驗證的架構與規格文件 |
| 使用角色 | SA（主責）、資深 PG、DBA、業務 SME、架構師 |
| 前置條件 | Repository 存取權；DBA 提供 DDL / SP；排程與介接資料；資安核准 |
| 使用工具 | Gitingest、Gitleaks、AI Agent、APM、資料庫工具 |
| 預期產出 | 逆向工程規格書（第 10.10 節範本）、待確認清單、驗證紀錄 |

操作步驟：

1. 盤點 Repository 與 Repository 外資料，建立 `re-workspace`。
2. 產生鳥瞰 Digest，請 AI 提出模組劃分。
3. 依模組產生分層 Digest。
4. 依第 16 章 Prompt 7～9 逐項分析。
5. 彙整規格書，所有結論附證據路徑。
6. SME 訪談與 Runtime 佐證（APM、Log）。
7. 更新待確認清單直到關閉或標記為已知風險。

檢查項目：

- [ ] Repository 外資料已補齊或標示缺漏
- [ ] 每個模組都有證據路徑
- [ ] 待確認清單已逐項處理
- [ ] 規格書經 SME 簽核

注意事項：AI 推論不得直接作為正式規格；舊系統常含寫死密碼，Secret 掃描不可省略。

### 15.3 C. Framework Upgrade SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 以 AI 協助評估並分階段執行 Framework 升級，保持業務邏輯與交易完整性 |
| 使用角色 | 架構師（評估）、PG（實作）、QA（測試）、DevOps（CI/CD） |
| 前置條件 | 測試基準已建立；官方 Migration Guide 已收集 |
| 使用工具 | Gitingest、`mvn dependency:tree`、`npm ls`、OpenRewrite、AI Agent、CI |
| 預期產出 | 升級差異分析表、分階段計畫、升級報告（第 11.9 節） |

操作步驟：

1. 產生建置 / 設定 / 原始碼 Digest 與實際相依樹。
2. 以 Prompt 10～13 產出現況與不相容清單。
3. 逐項對照官方 Migration Guide。
4. 建立分階段計畫與驗收條件。
5. 每階段：AI 修改 → 編譯 → 單元 → 整合 → 回歸。
6. 產出升級報告，經架構師核准。

檢查項目：

- [ ] 每個不相容項目都有官方文件依據
- [ ] 每階段測試結果已保存
- [ ] 交易邊界未被改動
- [ ] 效能與基準比較在可接受範圍

注意事項：不得以「AI 說相容」作為升級完成依據。

### 15.4 D. AI Code Review SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 以 AI 輔助檢查變更的安全性、品質與一致性 |
| 使用角色 | PG（提交者）、Reviewer、資安窗口 |
| 前置條件 | PR / MR 已建立；CI 通過 |
| 使用工具 | Gitingest（變更模組上下文）、`git diff`、AI Agent |
| 預期產出 | Review 意見清單（嚴重度、位置、建議） |

操作步驟：

1. 取得變更檔案清單：`git diff --name-only origin/main...HEAD`。
2. 對受影響模組產生 Digest（提供周邊上下文）。
3. 以 Prompt 15（Security）與 16（Quality）提交 Diff + Digest。
4. Reviewer 逐項判斷 AI 意見是否成立。
5. 修正後重新執行 CI。

檢查項目：

- [ ] AI 意見已逐項標記採納或不採納及原因
- [ ] 高風險項目已修正

注意事項：AI Review 是輔助，不取代人工 Review 與 SAST。

### 15.5 E. Repository Context 更新 SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 確保 AI 使用的 Digest 與程式碼版本一致 |
| 使用角色 | 各專案 Tech Lead（負責人）、DevOps（排程） |
| 前置條件 | Digest 索引表 |
| 使用工具 | Gitingest Python API（第 6.7 節批次腳本）、排程器 |
| 預期產出 | 最新 Digest 與 `manifest.json` |

操作步驟：

1. 觸發條件：共用平台合併到 `main`、Release Tag、或每週定期。
2. 執行批次腳本，產生 Digest 與 manifest（含 Commit、Token 數、時間、參數）。
3. Gitleaks 掃描；失敗則不發布。
4. 發布到受控的 Digest 儲存區，舊版保留 2 版。
5. 通知使用者（Teams / Email）。

檢查項目：

- [ ] manifest 的 Commit 與 Repository HEAD 一致
- [ ] Token 數變化超過 30% 時人工確認原因

注意事項：Digest 一律標註產生日期；超過 30 天未更新視為過期。

### 15.6 F. 私有 Repository 使用 SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 安全地對私有 Repository 產生 Digest |
| 使用角色 | 所有使用者 |
| 前置條件 | Repository 存取權限；完成資安訓練 |
| 使用工具 | Git、Gitingest CLI、Gitleaks |
| 預期產出 | 經掃描的 Digest |

操作步驟：

1. 優先 `git clone` 到 `D:\developer\repos`（使用 Git Credential Manager）。
2. 以本機目錄方式執行 Gitingest。
3. 若必須以 URL 方式（GitHub），建立 Fine-grained 唯讀 PAT，以 Session 環境變數提供。
4. 產生後立即 `Remove-Item Env:\GITHUB_TOKEN`。
5. Gitleaks 掃描 Digest。
6. 只交給核准的 AI 工具。

檢查項目：

- [ ] 未使用 gitingest.com 處理私有 Repository
- [ ] PAT 未出現在指令歷史、程式碼、Log
- [ ] Digest 存放於加密磁碟

注意事項：疑似 PAT 外洩立即撤銷並通報。

### 15.7 G. Gitingest 維護 SOP

| 項目 | 內容 |
| --- | --- |
| 作業目的 | 維持 Gitingest 工具與自架服務的安全與可用 |
| 使用角色 | DevOps（主責）、資安、架構組 |
| 前置條件 | 工具清冊、回歸測試集、監控 |
| 使用工具 | pip-audit、Trivy、Prometheus、Sentry |
| 預期產出 | 月報、升級紀錄、弱點處理紀錄 |

操作步驟：依第 14.15 節日常、每月、版本升級、緊急弱點修補 SOP 執行。

檢查項目：

- [ ] 每月掃描報告已歸檔
- [ ] 版本與 Image Digest 已登記
- [ ] 每季活躍度評估已完成

注意事項：官方無 SLA，重大問題需有替代方案（第 17 章）。

---

## 第 16 章：提供同仁使用的 AI Prompt 範本

使用說明：

- `{{...}}` 為需替換的變數。
- 每個 Prompt 都包含：AI 角色、專案背景、Digest 輸入說明、分析任務、限制條件、輸出格式、驗證要求。
- 共通限制（可放在每個 Prompt 末尾）：「只根據提供的 Digest 回答；每個結論附檔案路徑；無法確認者標示『待確認』；不得輸出任何密碼、Token、連線字串原值。」

### 16.1 Prompt 1：Repository 整體架構分析

```text
【AI 角色】你是資深軟體架構師。
【專案背景】{{系統名稱}}，用途：{{業務說明}}，技術：{{主要技術}}。
【Digest 輸入】附件 {{digest 檔名}} 為 Gitingest 產生的 Digest，包含目錄樹與檔案內容，對應 Commit {{sha}}。
【分析任務】
1. 說明整體架構風格（分層、六角形、微服務等）與判斷依據。
2. 列出主要模組與職責。
3. 繪製 Mermaid 架構圖。
4. 列出技術堆疊與版本。
【限制條件】只依 Digest 回答；結論附檔案路徑；推論標示「推論」。
【輸出格式】Markdown：摘要、架構圖、模組表、技術表、待確認清單。
【驗證要求】列出 5 個關鍵結論與可用來人工驗證的檔案位置。
```

### 16.2 Prompt 2：專案目錄結構分析

```text
【AI 角色】你是資深工程師，負責新進人員導覽。
【專案背景】{{系統名稱}}。
【Digest 輸入】{{digest}} 的 Directory structure 區段。
【分析任務】逐層說明主要目錄用途、命名慣例、設定檔位置、測試位置；指出不符合慣例的目錄。
【限制條件】不推測未出現在目錄樹的內容。
【輸出格式】表格：| 路徑 | 用途 | 主要檔案類型 | 備註 |
【驗證要求】標示哪些用途是由檔名推測、哪些是由檔案內容確認。
```

### 16.3 Prompt 3：前端架構分析

```text
【AI 角色】你是資深前端架構師（Vue 3 / Angular / TypeScript）。
【專案背景】{{前端專案名稱}}，框架 {{Vue 3 / Angular}}。
【Digest 輸入】{{frontend digest}}（含 package.json、src/）。
【分析任務】
1. 路由結構與頁面清單。
2. 狀態管理（Pinia / NgRx / Service）設計。
3. 元件分層（頁面、容器、共用元件）與共用元件清單。
4. API 呼叫封裝方式、錯誤處理、權限控管。
5. UI 元件庫（PrimeVue / PrimeNG）與 Tailwind 使用方式。
【限制條件】只依 Digest；附檔案路徑。
【輸出格式】Markdown 各節 + 元件關係 Mermaid 圖。
【驗證要求】列出需在瀏覽器實際操作確認的 3 個流程。
```

### 16.4 Prompt 4：後端架構分析

```text
【AI 角色】你是資深 Java / Spring Boot 架構師。
【專案背景】{{後端服務名稱}}。
【Digest 輸入】{{backend digest}}（含 pom.xml 與 src/main/java）。
【分析任務】
1. 套件分層與依賴方向（Controller → Service → Repository）。
2. 交易管理（@Transactional 位置與屬性）。
3. 例外處理（@ControllerAdvice、自訂例外）。
4. 設定類別、Bean、Profile。
5. 違反分層原則的依賴。
【限制條件】只依 Digest；附類別完整路徑。
【輸出格式】分層表、依賴 Mermaid 圖、問題清單（嚴重度）。
【驗證要求】提供可轉換為 ArchUnit 規則的分層規則清單。
```

### 16.5 Prompt 5：Database Access 分析

```text
【AI 角色】你是資深資料庫與 Java 持久層專家（Oracle / DB2 / PostgreSQL / SQL Server）。
【專案背景】{{系統名稱}}，資料庫 {{DB 類型}}。
【Digest 輸入】{{digest}}（Repository / DAO / Mapper XML / SQL 檔）。
【分析任務】
1. 列出持久層技術（JPA、MyBatis、JDBC Template）。
2. 建立 Entity / Table 對照與 CRUD 矩陣。
3. 列出原生 SQL、動態 SQL、Stored Procedure 呼叫。
4. 指出 N+1、SELECT *、字串串接 SQL 等問題。
【限制條件】不得臆測未出現的資料表欄位。
【輸出格式】| 程式位置 | SQL / SP | 資料表 | 操作 | 交易 | 風險 |
【驗證要求】列出需由 DBA 以實際 DDL 驗證的項目。
```

### 16.6 Prompt 6：REST API 分析

```text
【AI 角色】你是 API 設計專家。
【專案背景】{{服務名稱}}。
【Digest 輸入】{{digest}}（Controller、DTO、Security 設定）。
【分析任務】
1. 擷取所有 API：Method、Path、Request / Response DTO、狀態碼、權限。
2. 歸納命名、版本、分頁、錯誤格式慣例。
3. 產出 OpenAPI 3 YAML 草稿。
【限制條件】DTO 欄位只列 Digest 中存在者。
【輸出格式】API 表 + OpenAPI YAML。
【驗證要求】與既有 Swagger / 實際呼叫結果比對的檢查清單。
```

### 16.7 Prompt 7：系統介接分析

```text
【AI 角色】你是系統整合架構師，熟悉 MQ、SFTP / FTPS、Web Service、主機介接。
【專案背景】{{系統名稱}}。
【Digest 輸入】{{digest}}（介接、設定、Batch 相關程式）。
【分析任務】
1. 列出所有外部介接（對象、協定、方向、同步 / 非同步、資料格式）。
2. 每個介接的錯誤處理、重送、逾時、冪等設計。
3. 介接序列圖。
【限制條件】主機位址、帳密不得輸出原值，以「<已遮蔽>」代替並標示發現位置。
【輸出格式】介接清單表 + Mermaid sequenceDiagram。
【驗證要求】列出需由介接窗口確認的規格項目。
```

### 16.8 Prompt 8：業務流程逆向工程

```text
【AI 角色】你是銀行業務系統分析師。
【專案背景】{{系統名稱}}，目標流程：{{流程名稱}}。
【Digest 輸入】{{digest}}。
【分析任務】
1. 從進入點 {{類別#方法 或 URL}} 追蹤完整流程。
2. 列出每一步的業務規則、驗證、資料異動、外部呼叫。
3. 標出交易邊界與 Rollback 條件。
4. 產出業務流程圖（Mermaid flowchart）與序列圖。
【限制條件】規則若可能存在於 SP、設定或資料表中，標示「需查證位置」。
【輸出格式】流程圖、步驟表（步驟 / 規則 / 程式位置 / 資料異動）、待確認清單。
【驗證要求】設計 3 個可在測試環境驗證此流程的測試情境。
```

### 16.9 Prompt 9：Legacy System 分析

```text
【AI 角色】你是 Legacy 系統現代化顧問（JSP / Servlet / Struts / EJB / VB.NET）。
【專案背景】{{系統名稱}}，上線 {{年}} 年，文件缺漏。
【Digest 輸入】{{00-overview}}、{{分層 digest 清單}}。
【分析任務】
1. 技術盤點與 EOL 狀態。
2. URL → Action → Service → DAO 對照表。
3. 技術債與反模式（JSP 內 SQL、巨型類別、複製程式碼）。
4. 現代化優先順序建議。
【限制條件】EOL 判斷需註明「需查官方支援公告」。
【輸出格式】盤點表、對照表、技術債表（影響 / 成本 / 建議）。
【驗證要求】列出需要以 APM 或 Log 佐證的呼叫路徑。
```

### 16.10 Prompt 10：Java Framework 升級

```text
【AI 角色】你是 Java 平台升級專家。
【專案背景】{{系統}} 由 Java {{舊版}} 升級至 Java {{新版}}。
【Digest 輸入】{{build-config digest}}、{{backend digest}}、dependency-tree.txt。
【分析任務】
1. 找出已移除或棄用的 JDK API（例如 javax.xml.bind、SecurityManager 相關）。
2. 找出需更新的建置外掛（maven-compiler-plugin、surefire 等）。
3. 找出可能受強封裝影響的反射使用。
【限制條件】每項需註明對應的官方 JDK 文件或 JEP；無法對應者列為待確認。
【輸出格式】| 項目 | 位置 | 影響 | 修改建議 | 官方依據 |
【驗證要求】提供升級後的編譯與測試指令清單。
```

### 16.11 Prompt 11：Spring Boot 升級

```text
【AI 角色】你是 Spring Boot / Spring Framework 升級專家。
【專案背景】Spring Boot {{舊版}} → {{新版}}。
【Digest 輸入】{{build-config digest}}、{{backend digest}}。
【分析任務】
1. javax → jakarta 影響範圍。
2. Spring Security 設定改寫（WebSecurityConfigurerAdapter 等）。
3. 自動設定註冊方式、設定屬性更名。
4. 第三方 Starter 相容性。
5. 分階段升級計畫與每階段驗收條件。
【限制條件】必須引用 Spring Boot / Framework 官方 Migration Guide 的章節名稱；不可宣稱「升級必定成功」。
【輸出格式】差異分析表 + 分階段計畫表。
【驗證要求】每階段需執行的編譯、測試、回歸項目。
```

### 16.12 Prompt 12：Vue Framework 升級

```text
【AI 角色】你是 Vue 生態系升級專家。
【專案背景】Vue 2 → Vue 3，Vuex → Pinia，{{舊 UI 庫}} → PrimeVue。
【Digest 輸入】{{frontend digest}}。
【分析任務】
1. 列出 Vue 3 不相容語法（filters、$listeners、v-model 變更、全域 API）。
2. Vuex Store 轉 Pinia 對照。
3. UI 元件替換對照表。
4. 建議是否使用 Migration Build 過渡。
【限制條件】依 Vue 官方 Migration Guide；附檔案路徑與出現次數。
【輸出格式】不相容清單、Store 對照表、元件對照表、計畫。
【驗證要求】E2E 測試應涵蓋的頁面清單。
```

### 16.13 Prompt 13：Angular Framework 升級

```text
【AI 角色】你是 Angular 升級專家。
【專案背景】Angular {{舊版}} → {{目標版}}。
【Digest 輸入】{{frontend digest}}（angular.json、package.json、src/app）。
【分析任務】
1. 依官方 Update Guide 列出逐版升級步驟（不可跨多個主版本一次升級）。
2. 找出 NgModule → Standalone、舊版 RxJS、已棄用 API 的使用位置。
3. PrimeNG 與其他第三方套件相容版本。
【限制條件】版本相容性需標示「依官方 Update Guide / 套件 Release Notes 確認」。
【輸出格式】逐版升級表 + 受影響檔案清單。
【驗證要求】每一步 ng update 後的建置與測試指令。
```

### 16.14 Prompt 14：Clean Architecture 分析

```text
【AI 角色】你是 Clean Architecture / Hexagonal Architecture 顧問。
【專案背景】{{服務名稱}}。
【Digest 輸入】{{backend digest}}。
【分析任務】
1. 對照 Domain、Application、Adapter（In / Out）、Infrastructure 的現況分布。
2. 找出依賴方向違規（Domain 依賴框架、Controller 直接呼叫 Repository）。
3. 提出重構後的套件結構與 Port / Adapter 介面。
【限制條件】重構建議不得改變外部 API 行為。
【輸出格式】現況對照表、違規清單、目標結構樹、ArchUnit 規則範例。
【驗證要求】重構前後需比對的測試清單。
```

### 16.15 Prompt 15：Security Code Review

```text
【AI 角色】你是應用程式安全專家，熟悉 OWASP Top 10 與金融業資安規範。
【專案背景】{{系統名稱}}，處理 {{資料類型，例如客戶個資 / 交易}}。
【Digest 輸入】{{digest}}；若為 PR Review，另附 git diff。
【分析任務】檢查注入、身分驗證、授權、機敏資料暴露、加密、反序列化、SSRF、Log 注入、相依套件風險。
【限制條件】每個發現需附檔案路徑與行內容摘要；機敏值以 <已遮蔽> 表示；區分「確定問題」與「疑似問題」。
【輸出格式】| 編號 | OWASP 類別 | 嚴重度 | 位置 | 說明 | 修正建議 |
【驗證要求】每個高風險項目提供可重現或驗證的測試方式。
```

### 16.16 Prompt 16：Code Quality Review

```text
【AI 角色】你是資深 Code Reviewer。
【專案背景】{{專案}}，規範：{{公司 Coding Standards 摘要}}。
【Digest 輸入】{{digest}} 或變更模組 Digest + diff。
【分析任務】可讀性、命名、重複程式、複雜度、例外處理、Log、測試品質、JavaDoc。
【限制條件】依公司規範判斷；附位置；建議需具體可執行。
【輸出格式】| 嚴重度 | 位置 | 問題 | 建議 | 規範條目 |
【驗證要求】可由 SonarQube / Checkstyle 規則佐證的項目標示對應規則。
```

### 16.17 Prompt 17：Test Case 產生

```text
【AI 角色】你是測試架構師。
【專案背景】{{模組}}，測試框架 {{JUnit 5 / Mockito / Vitest}}。
【Digest 輸入】{{模組 digest（含既有測試）}}。
【分析任務】
1. 分析既有測試覆蓋的情境與缺漏。
2. 針對 {{類別或方法}} 產生單元測試（正常、邊界、例外）。
3. 遵循既有測試的命名與結構風格。
【限制條件】不得修改受測程式；不可使用 Digest 中不存在的類別或方法。
【輸出格式】測試情境表 + 完整測試程式碼（附檔案路徑）。
【驗證要求】說明執行指令與預期通過數量；失敗時需檢查的地方。
```

### 16.18 Prompt 18：系統文件產生

```text
【AI 角色】你是技術文件撰寫專家。
【專案背景】{{系統名稱}}，讀者：{{PM / SA / 新進 PG / 維運}}。
【Digest 輸入】{{digest}} 與前述分析結果。
【分析任務】產出系統說明文件：概觀、架構、模組、API、資料、部署、維運、FAQ。
【限制條件】使用台灣繁體中文；技術名詞保留英文；不輸出機敏設定值。
【輸出格式】Markdown，含目錄與 Mermaid 圖。
【驗證要求】文末附「本文件依據的 Commit 與 Digest 清單」與待確認事項。
```

### 16.19 Prompt 19：程式碼重構

```text
【AI 角色】你是重構專家。
【專案背景】{{模組}}，重構目標：{{例如拆分巨型 Service、消除重複}}。
【Digest 輸入】{{模組 digest}}。
【分析任務】
1. 找出重構標的與理由（附度量，例如方法行數）。
2. 提出小步驟重構計畫，每步可獨立編譯與測試。
3. 產出第一步的程式修改（Diff 格式）。
【限制條件】行為不變；不改公開 API；不改交易邊界；只改 {{允許路徑}}。
【輸出格式】重構計畫表 + Diff。
【驗證要求】每步需通過的測試；建議新增的特性測試（Characterization Test）。
```

### 16.20 Prompt 20：新系統開發

```text
【AI 角色】你是熟悉公司共用平台的全端架構師。
【專案背景】新系統 {{名稱}}，需求：{{需求摘要}}；技術：Vue 3 + PrimeVue + Pinia、Java 25 + Spring Boot 4.x、{{DB}}。
【Digest 輸入】platform-ui、platform-api-starter、參考系統、dev-standards 的 Digest。
【分析任務】
1. 列出可直接重用的元件、Starter、API 慣例。
2. 產出系統設計（模組、API、資料、前端頁面）。
3. 產出第一個垂直切片（一支 API + 一個頁面）的程式碼與測試。
【限制條件】必須優先使用共用元件；不可自行定義與共用平台衝突的回應格式；遵循 dev-standards。
【輸出格式】設計文件 + 程式碼（附路徑）+ 測試。
【驗證要求】列出編譯、測試、ArchUnit、SonarQube 的執行指令與通過標準。
```

---

## 第 17 章：Gitingest 與其他 Codebase Context 工具比較

### 17.1 比較對象

| 工具 | 定位 | 授權 |
| --- | --- | --- |
| **Gitingest** | 將 Repository / 目錄轉為單一純文字 Digest | MIT |
| **Repomix** | 將 Repository 打包為 AI 友善的單一檔案，支援多種輸出格式與壓縮 | MIT |
| **Aider Repository Map** | Aider 內建功能，以 Tree-sitter 擷取符號並依相關性排序，提供精簡的「程式庫地圖」 | Apache-2.0 |
| **code2prompt** | Rust CLI，將程式庫轉為 Prompt，支援範本 | MIT【版本狀態待確認】 |
| **files-to-prompt** | 輕量 Python CLI，串接檔案內容 | Apache-2.0【待確認】 |
| **IDE / Agent 內建索引** | Copilot、Claude Code、Codex 等直接讀取工作區 | 商業服務 |

### 17.2 功能比較表

| 比較項目 | Gitingest | Repomix | Aider Repo Map | code2prompt |
| --- | --- | --- | --- | --- |
| 實作語言 | Python | TypeScript（Node.js） | Python | Rust |
| 安裝 | pip / pipx / Docker | npm / npx / Homebrew / Docker | pip（隨 Aider） | cargo / 套件管理器 |
| CLI | 有 | 有 | 透過 Aider | 有 |
| 程式 API | Python（`ingest`） | Node.js Library | 非獨立 API | Python SDK【待確認】 |
| Repository Tree | 有 | 有 | 有（以符號為主） | 有 |
| 完整程式碼擷取 | 有 | 有 | 否（只有簽章 / 定義） | 有 |
| Include / Exclude | 有 | 有（含 `.repomixignore`） | 依 Aider 設定 | 有 |
| Token 管理 | 總 Token 估算 | 總量與檔案層級統計 | `--map-tokens` 預算控制 | Token 計數 |
| 結構化輸出 | 純文字 | XML / Markdown / Plain 等 | 文字地圖 | 範本自訂 |
| 程式碼壓縮 | 無 | `--compress`（Tree-sitter 擷取結構） | 本質即為精簡 | 無【待確認】 |
| 安全檢查 | 無 | 內建 Secretlint 機敏資訊檢查 | 無 | 無 |
| 遠端 Repository | 有（URL） | 有（`--remote`） | 否 | 否【待確認】 |
| MCP | 非原生（0.3.1） | 提供 MCP Server 模式 | 否 | 【待確認】 |
| CI/CD 整合 | CLI / Python 自行整合 | CLI、GitHub Action【待確認】 | 否 | CLI |
| Web 介面 / 自架 | 有（FastAPI） | 官方網站；自架方式【待確認】 | 否 | 否 |
| 大型 Repository | 需分割；內建 10,000 檔 / 500 MB 上限 | 需分割或壓縮 | 適合（只輸出地圖） | 需分割 |
| 企業內部部署 | Docker 自架 Web + CLI | CLI / Docker | 本機 | 本機 |

> 上表中 Repomix、Aider、code2prompt 的細節請在導入前依各自官方文件（<https://repomix.com/>、<https://aider.chat/docs/repomap.html>）重新確認版本與參數。

### 17.3 本質差異

```mermaid
flowchart LR
    subgraph Full["完整內容"]
        G["Gitingest<br/>純文字 Digest"]
        R["Repomix<br/>結構化打包"]
    end
    subgraph Compact["精簡結構"]
        RC["Repomix --compress<br/>結構化摘要"]
        A["Aider Repo Map<br/>符號地圖 + 排序"]
    end
    G -->|"細節多 Token 多"| Use1["深入分析單一模組"]
    R --> Use1
    RC -->|"細節少 Token 少"| Use2["大型系統全貌"]
    A --> Use3["Agent 編輯時的導航"]
```

- **Gitingest 完整文字 Digest**：適合「讓 AI 讀完整程式碼」。
- **Repomix 結構化打包**：適合需要 XML 標籤分段、Secret 檢查、壓縮選項的情境。
- **Aider Repository Map**：不是「打包工具」，而是 Agent 在編輯時用來理解符號關係的地圖。

### 17.4 選擇建議

| 情境 | 建議工具 |
| --- | --- |
| 需要 Web 介面給非開發人員（PM、SA） | Gitingest 自架 |
| Python 自動化管線、批次產生 Digest | Gitingest Python API |
| 需要內建 Secret 檢查與結構化 XML | Repomix |
| 超大型 Repository 只要結構全貌 | Repomix `--compress` 或 Aider Repo Map |
| 在 Agent 中持續編輯大型程式庫 | Agent 內建索引 / Aider Repo Map |
| 一次性了解開源專案 | gitingest.com（公開 Repo） |

### 17.5 是否需要組合使用

需要。建議的組合：

1. **鳥瞰**：Repomix `--compress` 或 Aider Repo Map 產生全貌。
2. **深入**：Gitingest 針對選定模組產生完整 Digest。
3. **實作**：在實際工作目錄由 AI Agent 讀寫檔案。
4. **防護**：無論哪個工具，都再以 Gitleaks 掃描輸出。

### 17.6 企業標準工具組合建議

| 層級 | 標準工具 | 備援 |
| --- | --- | --- |
| Context 擷取（完整） | Gitingest 0.3.1（CLI / Python / 自架 Web） | Repomix |
| Context 擷取（精簡） | Repomix `--compress` | Aider Repo Map |
| Secret 掃描 | Gitleaks | Repomix 內建檢查 |
| AI Agent | 公司核准清單（Copilot、Claude Code、Codex 等） | — |
| 驗證 | Maven / npm 測試、ArchUnit、SonarQube | — |

> **活躍度考量**：由於 Gitingest 自 2025-07 起未發布新版，企業標準中須保留 Repomix 為備援，並每季重新評估主工具選擇。

**本章注意事項**：不同工具的輸出格式不同，Prompt 範本需註明 Digest 來源工具；切換工具時要重新驗證過濾規則與 Token 規模。

---

## 第 18 章：企業導入規劃與推廣建議

### 18.1 導入 Roadmap

```mermaid
flowchart LR
    P1["Phase 1<br/>技術研究與 PoC"] --> P2["Phase 2<br/>開發團隊試用"]
    P2 --> P3["Phase 3<br/>企業內部 Self-hosting"]
    P3 --> P4["Phase 4<br/>整合 AI Agent"]
    P4 --> P5["Phase 5<br/>納入 SSDLC / SDLC"]
    P5 --> P6["Phase 6<br/>全面推廣與持續改善"]
    P6 -.->|"每季檢討"| P1
```

**圖說**：每個 Phase 結束都有「進入下一階段的條件」（Gate），未達成不得進入下一階段；Phase 6 之後每季回到 Phase 1 重新評估工具與版本。

### 18.2 各階段內容

| Phase | 目標 | 範圍 | 主要產出 | Gate 條件 |
| --- | --- | --- | --- | --- |
| 1 技術研究與 PoC | 驗證功能、資安、Token 規模 | 架構組 2～3 人、3 個代表性 Repository | PoC 報告、本手冊定版、KPI 基準值 | 資安初審通過 |
| 2 開發團隊試用 | 驗證三大情境實用性 | 2 個試點專案 | 試用回饋、Prompt 範本修訂 | 試點滿意度與 KPI 量測完成 |
| 3 Self-hosting | 提供內部 Web 服務 | DevOps、資安 | 正式環境部署、監控、維運 SOP | 弱點掃描、滲透測試通過 |
| 4 整合 AI Agent | 自動化 Context 提供 | 架構組、AI 平台組 | 批次 Digest 管線、MCP 包裝（選用） | 資安審查通過 |
| 5 納入 SDLC | 成為標準作業 | PMO、品保 | SOP 正式發布、Checklist 納入審查 | 品保稽核通過 |
| 6 全面推廣 | 全公司使用 | 全開發單位 | 教育訓練、使用統計、改善紀錄 | 每季檢討 |

### 18.3 導入目標

1. 縮短 AI Agent 理解既有系統所需時間。
2. 提升逆向工程與升級評估的一致性與可追溯性。
3. 建立 Repository Context 管理制度。
4. 在不增加資安風險的前提下擴大 AI 輔助開發。

### 18.4 導入範圍

| 納入 | 暫不納入 |
| --- | --- |
| 公司自有 Repository（依資料分級） | 極機密系統（需個案核准） |
| 開源參考專案 | 含客戶資料的資料 Repository |
| 共用平台與 Design System | 外包廠商未授權的原始碼 |

### 18.5 人員角色

| 角色 | 責任 |
| --- | --- |
| 架構組 | 工具評估、標準過濾策略、Prompt 範本 |
| DevOps | 自架部署、監控、升級 |
| 資安 | 審查、掃描、政策 |
| Tech Lead | 專案內 Digest 管理、審查 AI 產出 |
| PM / SA | 使用 Web UI 與分析報告 |
| PG | 日常使用 CLI 與 AI Agent |

### 18.6 教育訓練

| 課程 | 對象 | 時數建議 | 內容 |
| --- | --- | --- | --- |
| 入門 | 全員 | 1 小時 | 第 1、4、13 章、Checklist |
| 實作 | PG / SD | 3 小時 | 第 5～8 章實機操作 |
| 進階 | 架構師 / SA | 3 小時 | 第 9～11、16 章案例演練 |
| 維運 | DevOps | 2 小時 | 第 12、14 章 |

### 18.7 工具管理、資安管理與維運管理

| 管理面向 | 做法 |
| --- | --- |
| 工具管理 | 工具清冊、版本鎖定、內部鏡像、每季活躍度評估 |
| 資安管理 | 第 13 章規範、Secret 掃描、Audit Log、AI 工具白名單 |
| 維運管理 | 第 14 章 SOP、監控告警、Rollback 程序 |

### 18.8 成效評估（KPI）

> **原則**：不預設改善百分比。Phase 1 量測「導入前基準值」，Phase 2 起以相同方法量測，比較差異。

| KPI | 定義 | 基準值量測方式 | PoC 後量測方式 |
| --- | --- | --- | --- |
| Repository Context 產生時間 | 從開始到取得可用 Digest 的時間 | 人工整理檔案給 AI 的計時（3 次平均） | Gitingest 執行時間（腳本記錄） |
| Digest Token 數量 | Summary 的 Estimated tokens | 無（新指標） | 各專案 manifest 統計 |
| AI 分析所需時間 | 提供上下文到取得可用分析的時間 | 試點專案人工記錄 | 同方法記錄 |
| 系統分析文件產出時間 | 完成一份模組說明文件的人時 | 過去專案工時紀錄 | 試點專案工時紀錄 |
| 逆向工程工時 | 每個模組完成逆向分析的人時 | 過去逆向專案或試點前估算 | 試點實際工時 |
| Framework 升級評估工時 | 完成差異分析表的人時 | 過去升級專案紀錄 | 試點實際工時 |
| AI 產生程式碼測試通過率 | 首次執行即通過的測試比例 | 導入前 AI 使用紀錄（若有） | CI 紀錄 |
| 程式碼重用率 | 新系統使用共用元件的比例 | 過去專案統計 | 試點專案統計 |
| 人工修正比例 | AI 產出需人工修改的行數比例 | 試點初期量測 | 試點後期量測 |

### 18.9 導入風險

| 風險 | 影響 | 對策 |
| --- | --- | --- |
| 原始碼外洩 | 高 | 禁用公開網站處理私有碼、AI 白名單、DLP |
| 官方停止維護 | 中 | 版本鎖定、內部鏡像、Repomix 備援 |
| AI 產出錯誤被採信 | 高 | 強制附證據路徑、人工審查、測試 |
| Digest 過期 | 中 | 第 15.5 節更新 SOP |
| Token 成本上升 | 中 | 過濾策略、模組化 Digest |
| 使用者繞過規範 | 中 | 教育訓練、Audit Log |

### 18.10 未來擴充方向

1. Digest 產生整合至 CI（合併到 `main` 後自動更新）。
2. 內部 MCP Server 提供受控的 Digest 查詢。
3. 與 RAG / Code Graph 工具整合，處理超大型 Repository。
4. 依專案類型提供標準 `.gitingestignore` 範本庫。
5. 建立 AI 分析結果的知識庫，避免重複分析。

**本章注意事項**：KPI 必須先有基準值，否則無法判斷成效；推廣速度以資安與維運能力為上限。

---

## 第 19 章：常見問題與故障排除（FAQ）

### 19.1 Gitingest 網站無法開啟

- **可能原因**：公司 Proxy 封鎖、官方網站維護、DNS 問題。
- **排查步驟**：瀏覽器開發者工具查看狀態碼；`Resolve-DnsName gitingest.com`；詢問網管是否封鎖。
- **解決方式**：依公司政策，私有程式碼本來就不應使用官方網站；改用本機 CLI 或內部自架站台。

```powershell
Resolve-DnsName gitingest.com
Test-NetConnection gitingest.com -Port 443
```

### 19.2 GitHub Repository 無法讀取

- **可能原因**：URL 錯誤、Repository 已改名或刪除、網路限制、Host 不在 `KNOWN_GIT_HOSTS` 且不符合命名規則。
- **排查步驟**：以 `git ls-remote <url>` 測試；檢查錯誤訊息是否為 `Unknown domain`。
- **解決方式**：修正 URL；內部 Git Server 改為先 Clone 再處理本機目錄。

```powershell
git ls-remote https://github.com/coderamp-labs/gitingest
```

### 19.3 Private Repository 無法存取

- **可能原因**：未提供 Token、Token 無該 Repository 權限、非 GitHub 網域的 Token 傳遞限制。
- **排查步驟**：確認 `$env:GITHUB_TOKEN` 已設定（不要印出值）；以 `git ls-remote` 搭配 Credential Manager 測試權限。
- **解決方式**：重新建立具 Contents Read-only 的 Fine-grained PAT；或先 `git clone` 再處理本機目錄。

```powershell
if ($env:GITHUB_TOKEN) { "GITHUB_TOKEN 已設定" } else { "GITHUB_TOKEN 未設定" }
```

### 19.4 PAT 無效

- **可能原因**：過期、被撤銷、Organization 未核准 Fine-grained PAT、SSO 未授權。
- **排查步驟**：在 GitHub Settings → Developer settings 檢查狀態；Organization 設定是否需要管理員核准。
- **解決方式**：重新產生並請 Organization 管理員核准；完成 SSO 授權。

```powershell
# 只顯示狀態碼，不輸出 Token
$h = @{ Authorization = "Bearer $env:GITHUB_TOKEN" }
try { (Invoke-WebRequest -Uri https://api.github.com/user -Headers $h -Method Head).StatusCode }
catch { $_.Exception.Response.StatusCode.value__ }   # 401 表示 Token 無效
```

### 19.5 Digest 沒有包含某些檔案

- **可能原因**：內建忽略清單（如 `*.gradle`、`*.svg`、`bin/`）、`.gitignore`、`.gitingestignore`、Include 白名單、`max_file_size`、10,000 檔 / 500 MB 上限、深度 20 層。
- **排查步驟**：
  1. 檢查檔案是否符合第 7.4 節內建清單。
  2. `git check-ignore -v <檔案>` 確認是否被 `.gitignore` 排除。
  3. 確認檔案大小。
- **解決方式**：加入對應 `-i`、`--include-gitignored`、調高 `-s`、縮小範圍以避免觸及上限。

```powershell
git -C D:\developer\repos\order-service check-ignore -v build.gradle
(Get-Item D:\developer\repos\order-service\src\main\resources\data.sql).Length
```

### 19.6 Token 數量過大

- **可能原因**：未排除測試、產生檔、大型資料檔；Repository 本身過大。
- **排查步驟**：查看 Summary 的 `Files analyzed`、`Estimated tokens`；以第 7.11 節找出大檔。
- **解決方式**：依第 7.14 節流程排除、拆分、只取 Tree。

### 19.7 大型 Repository 處理失敗

- **可能原因**：Clone 逾時、記憶體不足、暫存空間不足、Windows 長路徑。
- **排查步驟**：查看錯誤訊息；檢查 `%TEMP%` 空間；確認 `core.longpaths`。
- **解決方式**：先手動 `git clone --depth 1` 再以本機目錄處理；指定子目錄；把 `TEMP` 移到 D 槽。

```powershell
git clone --depth 1 https://gitlab.company.local/core/big-repo.git D:\developer\repos\big-repo
gitingest D:\developer\repos\big-repo\module-a -o module-a.txt
```

### 19.8 Docker 無法啟動

- **可能原因**：Docker Engine 未啟動、Image 拉取失敗、`--read-only` 寫入失敗。
- **排查步驟**：`docker ps`、`docker logs gitingest`、`docker inspect`。
- **解決方式**：啟動 Docker Desktop；設定 Registry Proxy；補上 `tmpfs`。

```powershell
docker logs --tail 100 gitingest
docker inspect gitingest --format "{{.State.Status}} {{.State.Error}}"
```

### 19.9 Port 衝突

- **可能原因**：8000 或 9090 已被其他程式使用。
- **排查步驟**：

```powershell
Get-NetTCPConnection -LocalPort 8000,9090 -ErrorAction SilentlyContinue |
  Select-Object LocalPort, OwningProcess, @{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

- **解決方式**：設定 `APP_WEB_BIND=8080`、`GITINGEST_METRICS_PORT` 對應的主機 Port，或停止衝突程式。

### 19.10 Python 套件安裝失敗

- **可能原因**：無法連線 PyPI、需要編譯的相依套件缺少編譯器、權限不足。
- **排查步驟**：`python -m pip install -v gitingest==0.3.1` 查看詳細錯誤。
- **解決方式**：設定內部 index-url；使用 venv / pipx 避免權限問題；升級 pip。

### 19.11 Python 版本不相容

- **可能原因**：Python 低於 3.8，或過新版本的相依套件尚未提供 Wheel。
- **排查步驟**：`python --version`、`py -0p` 列出已安裝版本。
- **解決方式**：使用 Python 3.12 / 3.13；`pipx install --python <路徑> gitingest==0.3.1`。

```powershell
py -0p
pipx install --python "D:\tools\Python313\python.exe" "gitingest==0.3.1"
```

### 19.12 SSL / Proxy 問題

- **可能原因**：公司 TLS Inspection、Proxy 未設定。
- **排查步驟**：錯誤訊息含 `CERTIFICATE_VERIFY_FAILED`、`ProxyError`。
- **解決方式**：依第 3.12 節設定 `HTTPS_PROXY`、`REQUESTS_CA_BUNDLE`、`SSL_CERT_FILE`、`git http.sslCAInfo`；Token 估算失敗時設定 `TIKTOKEN_CACHE_DIR`。

### 19.13 AI Agent 無法完整讀取 Digest

- **可能原因**：單檔附件大小上限、工具只讀取前段、Context 不足。
- **排查步驟**：請 AI 列出它看到的最後一個檔案路徑，與 Tree 比對。
- **解決方式**：拆分 Digest；改用檔案引用而非貼上；先提供 Tree 再分批提供內容。

### 19.14 AI Context Window 超載

- **可能原因**：Digest 超過模型可用 Context 的 60%～70%；長對話累積。
- **排查步驟**：AI 回答遺漏前段資訊、開始重複或幻覺。
- **解決方式**：第 8.12 節技巧：兩階段、模組化、摘要接力、開新 Session。

### 19.15 程式碼內容不完整

- **可能原因**：達到 `MAX_FILES` / `MAX_TOTAL_SIZE_BYTES` 上限（只記錄 warning）、編碼無法解讀、檔案超過大小上限。
- **排查步驟**：比對 `Files analyzed` 與實際檔案數；檢查是否為 Big5 等非 UTF-8 編碼。

```powershell
(Get-ChildItem D:\developer\repos\order-service\src -Recurse -File -Include *.java).Count
```

- **解決方式**：縮小範圍；將非 UTF-8 檔案轉碼後的副本再產生 Digest。

### 19.16 Digest 過期

- **可能原因**：Repository 已有新 Commit。
- **排查步驟**：比對 Digest 檔名 / manifest 的 Commit 與 `git rev-parse HEAD`。
- **解決方式**：依第 15.5 節重新產生；AI 對話中明確告知新版 Digest 取代舊版。

### 19.17 Docker Volume 空間不足

- **可能原因**：暫存未清理、MinIO 無 Lifecycle、Log 未輪替。
- **排查步驟**：

```powershell
docker system df
docker exec gitingest-app-1 sh -c "du -sh /tmp/gitingest; df -h /tmp"
```

- **解決方式**：設定清理排程、MinIO Lifecycle、Log 輪替；`docker image prune` 清除舊 Image（保留 Rollback 版本）。

### 19.18 系統升級後功能異常

- **可能原因**：Breaking Change、相依套件版本變更、設定變數更名。
- **排查步驟**：閱讀 Release Notes；執行第 14.10 節回歸測試；比對新舊 `.env.example` 與 `compose.yml`。
- **解決方式**：依第 14.12 節 Rollback，修正後重新升級。

### 19.19 故障排除總表

| 症狀 | 第一步檢查 | 參考章節 |
| --- | --- | --- |
| 找不到 `gitingest` 指令 | PATH / pipx ensurepath | 4.1、4.2 |
| `Unknown domain` | Git Host 命名規則 | 2.5、19.2 |
| 檔案缺漏 | 內建忽略清單、`.gitignore` | 7.4、19.5 |
| 沒有 Token 數 | tiktoken 下載 | 3.12、19.12 |
| 400 Invalid host | `ALLOWED_HOSTS` | 12.10 |
| 429 | Rate Limit | 12.1 |
| 暫存爆滿 | 清理排程 | 12.9、19.17 |

---

## 第 20 章：企業最佳實務與結論

### 20.1 Gitingest 的企業定位

Gitingest 是 **Codebase Context Engineering 工具鏈中的「完整內容擷取器」**：簡單、可自架、可程式化，但不負責語意理解、Secret 防護與 AI 呼叫。企業應把它當成「可替換的元件」，搭配治理流程使用。

### 20.2 AI Agent 開發的使用原則

1. Digest 是唯讀參考，修改一律在實際工作目錄。
2. 先計畫、後實作；限制修改範圍。
3. AI 結論須附證據路徑。
4. 編譯、測試、Review 是不可省略的驗證。

### 20.3 Repository Context 管理原則

1. Digest 必須可追溯（Repository、Commit、參數、日期、工具版本）。
2. 過期即重產；共用平台 Digest 由負責人定期更新。
3. Digest 不進 Git、不放公開位置。

### 20.4 Token 最佳化原則

1. 不超過 Context Window 的 60%～70%。
2. 先鳥瞰、後深入；依模組拆分。
3. 善用 Include 白名單；注意內建忽略清單的陷阱。

### 20.5 資訊安全原則

1. 私有程式碼不使用公開網站。
2. PAT 最小權限、短效、只用環境變數。
3. `.gitingestignore` + Gitleaks 雙重防護。
4. 只使用核准的 AI 服務。

### 20.6 逆向工程最佳實務

1. 補齊 Repository 外資料（DDL、SP、排程、設定）。
2. 分層、分模組分析。
3. Runtime 佐證與 SME 確認。
4. 待確認清單要有負責人與期限。

### 20.7 Framework Upgrade 最佳實務

1. 先建測試安全網。
2. 以實際相依樹補足 Digest。
3. 每項不相容都要有官方文件依據。
4. 小步升級、每步驗證、保留業務邏輯與交易完整性。

### 20.8 企業內部部署建議

1. 前置 SSO 與 IP 白名單；Egress 白名單。
2. 固定 Image Digest；唯讀檔案系統；資源限制。
3. PII 關閉、觀測資料留在內部。
4. 不在 Server 放共用 PAT。

### 20.9 未來 AI Agent 自動化整合方向

- CI 自動更新 Digest 與 manifest。
- 受控 MCP Server 讓 Agent 依需求取得 Digest。
- 與 Code Graph / RAG 結合處理超大型系統。
- 自動化 Secret 掃描與 Token 預算檢查成為管線標準步驟。

### 20.10 給各角色的使用建議

| 角色 | 建議 |
| --- | --- |
| PM | 使用內部 Web UI 了解系統規模（Files、Tokens），作為工作量估算參考；確保專案遵守資安規範 |
| SA | 以 Prompt 1、2、8 快速建立系統全貌與業務流程，並主導待確認清單 |
| SD | 以 Prompt 4～7、14 分析設計，產出可驗證的設計文件 |
| PG | 以 CLI 產生模組 Digest，搭配 AI Agent 實作；嚴守修改範圍與測試 |
| 架構師 | 制定過濾策略、Prompt 標準、工具組合；每季評估工具活躍度 |
| DevOps | 負責自架服務、監控、升級與弱點修補 |

### 20.11 結論

Gitingest 讓「把程式庫交給 AI」這件事變得簡單、可重複、可自動化。但企業導入的價值不在工具本身，而在於圍繞它建立的 **過濾策略、資安防護、Prompt 標準、驗證流程與維運制度**。依本手冊的 SOP 執行，Gitingest 可以成為新系統開發、Legacy 逆向工程與 Framework 升級中，AI Agent 取得可靠上下文的標準入口。

---

## 附錄 A：Gitingest 企業導入檢查清單（Checklist）

### A.1 新進成員快速上手

- [ ] 已閱讀第 1 章（定位與限制）與第 13 章（資安規範）
- [ ] 已以 pipx 安裝 `gitingest==0.3.1`，`gitingest --help` 可執行
- [ ] 工具與 Repository 放在 `D:\developer` / `D:\tools`
- [ ] 已設定 Git `core.longpaths`、公司 Proxy 與 CA 憑證
- [ ] 知道 CLI 沒有 `--tag`，`-s` 單位是 bytes
- [ ] 知道 `*.gradle`、`*.svg`、`bin/` 等會被預設忽略
- [ ] 能用 `-i` / `-e` 控制範圍，並先試算 Token
- [ ] 已建立 `.gitingestignore` 並會執行 Gitleaks
- [ ] 只使用公司核准的 AI 工具，私有程式碼不使用 gitingest.com
- [ ] PAT 為 Fine-grained、唯讀、30 天內到期，只用 Session 環境變數

### A.2 每次產生 Digest

- [ ] 來源 Repository 已更新到目標 Commit
- [ ] 檔名包含 Repository、Commit、日期
- [ ] 已排除測試（視用途）、產生檔、機敏設定、資料檔
- [ ] Token 數在預算內（模型 Context 的 60%～70%）
- [ ] Gitleaks 掃描通過
- [ ] Digest 存放於加密且受控的目錄，未進 Git

### A.3 交給 AI 分析

- [ ] Prompt 含角色、背景、Digest 說明、任務、限制、輸出格式、驗證要求
- [ ] 要求每個結論附檔案路徑，無法確認者標示待確認
- [ ] 修改程式時已限制路徑，並在實際工作目錄進行
- [ ] 結果已經編譯、測試與人工審查

### A.4 自架服務上線

- [ ] Image 來自內部 Registry 且固定 Digest
- [ ] `ALLOWED_HOSTS` 只含內部網域
- [ ] `GITINGEST_SENTRY_SEND_DEFAULT_PII=false`
- [ ] 已加入 HEALTHCHECK、資源限制、唯讀檔案系統、`cap_drop`
- [ ] Reverse Proxy：TLS、SSO、IP 白名單、Access Log 不記錄 Query String
- [ ] Egress 只允許核准的 Git Host
- [ ] Metrics 端點不對外
- [ ] 暫存清理排程 / S3 Lifecycle 已設定
- [ ] Trivy、pip-audit 掃描通過
- [ ] 回歸測試與 Smoke Test 通過
- [ ] 維運 SOP 與 Rollback 程序已演練

### A.5 定期維護

- [ ] 每月：官方 Release / Issue 檢查、弱點掃描、清理過期 Digest 與 PAT
- [ ] 每季：專案活躍度評估、替代方案（Repomix）評估、KPI 檢討
- [ ] 版本升級後已更新本手冊相關章節

---

## 附錄 B：參考資料

### B.1 Gitingest 官方資料

| 資料 | URL |
| --- | --- |
| GitHub Repository | <https://github.com/coderamp-labs/gitingest> |
| 官方網站 | <https://gitingest.com/> |
| README | <https://github.com/coderamp-labs/gitingest/blob/main/README.md> |
| Releases | <https://github.com/coderamp-labs/gitingest/releases> |
| PyPI | <https://pypi.org/project/gitingest/> |
| `entrypoint.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/entrypoint.py> |
| `__main__.py`（CLI） | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/__main__.py> |
| `ingestion.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/ingestion.py> |
| `config.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/config.py> |
| `output_formatter.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/output_formatter.py> |
| `utils/ignore_patterns.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/utils/ignore_patterns.py> |
| `utils/pattern_utils.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/utils/pattern_utils.py> |
| `utils/query_parser_utils.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/gitingest/utils/query_parser_utils.py> |
| `server/main.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/server/main.py> |
| `server/routers/ingest.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/server/routers/ingest.py> |
| `server/models.py` | <https://github.com/coderamp-labs/gitingest/blob/main/src/server/models.py> |
| `Dockerfile` | <https://github.com/coderamp-labs/gitingest/blob/main/Dockerfile> |
| `compose.yml` | <https://github.com/coderamp-labs/gitingest/blob/main/compose.yml> |
| `.env.example` | <https://github.com/coderamp-labs/gitingest/blob/main/.env.example> |
| `pyproject.toml` | <https://github.com/coderamp-labs/gitingest/blob/main/pyproject.toml> |
| Browser Extension | <https://github.com/lcandy2/gitingest-extension> |

### B.2 相關工具與文件

| 資料 | URL |
| --- | --- |
| Repomix | <https://github.com/yamadashy/repomix> |
| Repomix 官方文件 | <https://repomix.com/> |
| Aider Repository Map | <https://aider.chat/docs/repomap.html> |
| Aider FAQ | <https://aider.chat/docs/faq.html> |
| code2prompt | <https://github.com/mufeedvh/code2prompt> |
| GitHub Copilot 文件 | <https://docs.github.com/en/copilot> |
| Claude Code 文件 | <https://docs.anthropic.com/en/docs/claude-code/overview> |
| OpenAI Codex | <https://developers.openai.com/codex/> |
| Gemini CLI | <https://github.com/google-gemini/gemini-cli> |
| Model Context Protocol | <https://modelcontextprotocol.io/> |
| GitHub Fine-grained PAT | <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens> |
| Gitleaks | <https://github.com/gitleaks/gitleaks> |
| Trivy | <https://github.com/aquasecurity/trivy> |
| pip-audit | <https://github.com/pypa/pip-audit> |
| tiktoken | <https://github.com/openai/tiktoken> |
| pathspec（gitwildmatch） | <https://github.com/cpburnz/python-pathspec> |
| OWASP | <https://owasp.org/> |
| OWASP Top 10 | <https://owasp.org/www-project-top-ten/> |
| Spring Boot Migration Guides | <https://github.com/spring-projects/spring-boot/wiki> |
| Spring Framework Wiki | <https://github.com/spring-projects/spring-framework/wiki> |
| Vue 3 Migration Guide | <https://v3-migration.vuejs.org/> |
| Angular Update Guide | <https://angular.dev/update-guide> |
| OpenRewrite | <https://docs.openrewrite.org/> |

### B.3 研究說明

- 本手冊於 2026-11-30 對照 Gitingest `main` 分支原始碼與 0.3.1 Release 撰寫。
- 標示【待確認】的項目，須於 Phase 1 PoC 實測後更新本手冊。
- 其他工具（Repomix、Aider、code2prompt、各 AI Agent）的參數與功能變動頻繁，引用前請以各官方文件最新版本為準。

---

## 附錄 C：版本紀錄

| 版本 | 日期 | 說明 |
| --- | --- | --- |
| 1.0 | 2026-11-30 | 初版：20 章完整內容、SOP、Prompt 範本、Checklist、參考資料 |
