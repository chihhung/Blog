+++
date = '2026-12-22T10:00:00+08:00'
draft = false
title = 'Hyperframes 教學手冊'
tags = ['教學', 'AI開發']
categories = ['教學']
+++

# HyperFrames 教學手冊

> **一句話結論**：HyperFrames 讓你用 HTML 描述影片，再由瀏覽器逐格定位、逐格擷取，最後交給 FFmpeg 編碼。它適合「要重複產出、要能改、要能審」的影片；AI Agent 可以代寫，但成品是否正確，仍要靠檢查工具加上人的眼睛。

| 項目 | 內容 |
|---|---|
| 手冊版本 | v2.0（2026-12-22），整本重編，取代 2026-07-21 的初版 |
| 上游基準 | HyperFrames v0.10.60（npm `latest`，查證日 2026-12-22），授權 Apache-2.0 |
| 執行需求 | Node.js 22.19 以上、FFmpeg／FFprobe、Chrome（CLI 可代為下載） |
| 適用讀者 | 工程師、架構師、DevOps、AI Agent 使用者、影片需求方與審查者 |
| 查證方式 | 官方文件與原始碼（固定在 v0.10.60 標籤）＋ Linux 容器實跑，紀錄見 [附錄 E](#附錄-e-驗證紀錄) |

HyperFrames 發版非常頻繁，指令與旗標會變。動手前先用 `npx hyperframes --version` 對照上表；版本不同時，以 `npx hyperframes <指令> --help` 為準。讀過初版的人可先看 [附錄 D](#附錄-d-版本對照與勘誤) 的新舊章節對照與勘誤。

<!-- TOC-AUTO-BEGIN -->
## 目錄（Table of Contents）

- [如何使用這本手冊](#如何使用這本手冊)
  - [依角色選讀](#依角色選讀)
  - [可信度標記](#可信度標記)
  - [每章的固定讀法](#每章的固定讀法)
- [第 1 章 認識 HyperFrames](#第-1-章-認識-hyperframes)
  - [1.1 是什麼](#11-是什麼)
  - [1.2 解決什麼問題](#12-解決什麼問題)
  - [1.3 四種使用入口](#13-四種使用入口)
  - [1.4 適合與不適合](#14-適合與不適合)
  - [1.5 三個核心觀念](#15-三個核心觀念)
  - [1.6 同一個需求的兩種寫法](#16-同一個需求的兩種寫法)
  - [1.7 從需求到影片：以版本發布短片為例](#17-從需求到影片以版本發布短片為例)
  - [1.8 審查與驗證清單：基本觀念](#18-審查與驗證清單基本觀念)
- [第 2 章 安裝與環境建置](#第-2-章-安裝與環境建置)
  - [2.1 系統需求](#21-系統需求)
  - [2.2 Windows](#22-windows)
  - [2.3 macOS](#23-macos)
  - [2.4 Linux 與 WSL](#24-linux-與-wsl)
  - [2.5 固定版本](#25-固定版本)
  - [2.6 遙測、更新與隱私設定](#26-遙測更新與隱私設定)
  - [2.7 用 doctor 判讀環境](#27-用-doctor-判讀環境)
  - [2.8 審查與驗證清單：安裝](#28-審查與驗證清單安裝)
- [第 3 章 第一支影片：從安裝到審查成品](#第-3-章-第一支影片從安裝到審查成品)
  - [3.1 先寫規格](#31-先寫規格)
  - [3.2 建立專案](#32-建立專案)
  - [3.3 放入動畫函式庫與中文字型](#33-放入動畫函式庫與中文字型)
  - [3.4 撰寫主檔 index.html](#34-撰寫主檔-indexhtml)
  - [3.5 撰寫三個場景](#35-撰寫三個場景)
  - [3.6 把規格寫成動作斷言](#36-把規格寫成動作斷言)
  - [3.7 執行檢查](#37-執行檢查)
  - [3.8 用眼睛審查](#38-用眼睛審查)
  - [3.9 算圖與驗收](#39-算圖與驗收)
  - [3.10 批次產出變體](#310-批次產出變體)
  - [3.11 換成 AI Agent 來做](#311-換成-ai-agent-來做)
  - [3.12 審查與驗證清單：第一支影片](#312-審查與驗證清單第一支影片)
- [第 4 章 工作流程與審查](#第-4-章-工作流程與審查)
  - [4.1 八步驟流程](#41-八步驟流程)
  - [4.2 截圖審查怎麼做](#42-截圖審查怎麼做)
  - [4.3 三道關卡各擋什麼](#43-三道關卡各擋什麼)
  - [4.4 用動作斷言把規格寫成測試](#44-用動作斷言把規格寫成測試)
  - [4.5 一個通過所有檢查卻仍然錯誤的案例](#45-一個通過所有檢查卻仍然錯誤的案例)
  - [4.6 審查與驗證清單：工作流程](#46-審查與驗證清單工作流程)
- [第 5 章 架構與算圖原理](#第-5-章-架構與算圖原理)
  - [5.1 分層架構總覽](#51-分層架構總覽)
  - [5.2 一次算圖的資料流](#52-一次算圖的資料流)
  - [5.3 套件地圖](#53-套件地圖)
  - [5.4 逐格算圖與錄影的差別](#54-逐格算圖與錄影的差別)
  - [5.5 確定性從哪裡來](#55-確定性從哪裡來)
  - [5.6 可重現的三個等級](#56-可重現的三個等級)
  - [5.7 兩種擷取路徑](#57-兩種擷取路徑)
  - [5.8 fps、解析度與長度](#58-fps解析度與長度)
  - [5.9 瀏覽器在算圖中的角色](#59-瀏覽器在算圖中的角色)
  - [5.10 架構決策規則](#510-架構決策規則)
  - [5.11 審查與驗證清單：架構與算圖](#511-審查與驗證清單架構與算圖)
- [第 6 章 Composition 結構](#第-6-章-composition-結構)
  - [6.1 HTML、CSS、JavaScript 各自的角色](#61-htmlcssjavascript-各自的角色)
  - [6.2 頁面就緒的順序](#62-頁面就緒的順序)
  - [6.3 Canvas、SVG 與 WebGL](#63-canvassvg-與-webgl)
  - [6.4 媒體與字型的載入規則](#64-媒體與字型的載入規則)
  - [6.5 專案目錄](#65-專案目錄)
  - [6.6 根節點屬性](#66-根節點屬性)
  - [6.7 計時元素屬性](#67-計時元素屬性)
  - [6.8 場景與巢狀 composition](#68-場景與巢狀-composition)
  - [6.9 刻意違反版面檢查時的標記](#69-刻意違反版面檢查時的標記)
  - [6.10 審查與驗證清單：Composition 結構](#610-審查與驗證清單composition-結構)
- [第 7 章 動畫](#第-7-章-動畫)
  - [7.1 GSAP（預設選擇）](#71-gsap預設選擇)
  - [7.2 CSS 動畫](#72-css-動畫)
  - [7.3 Web Animations API](#73-web-animations-api)
  - [7.4 Anime.js](#74-animejs)
  - [7.5 Lottie 與 dotLottie](#75-lottie-與-dotlottie)
  - [7.6 Three.js、TypeGPU 與其他 WebGL](#76-threejstypegpu-與其他-webgl)
  - [7.7 地圖與資料視覺化](#77-地圖與資料視覺化)
  - [7.8 執行期選型總表](#78-執行期選型總表)
  - [7.9 編排實戰：交錯進場與退場](#79-編排實戰交錯進場與退場)
  - [7.10 動態模糊與進階效果](#710-動態模糊與進階效果)
  - [7.11 善用 registry](#711-善用-registry)
  - [7.12 審查與驗證清單：動畫](#712-審查與驗證清單動畫)
- [第 8 章 變數與資料驅動影片](#第-8-章-變數與資料驅動影片)
  - [8.1 宣告變數](#81-宣告變數)
  - [8.2 在畫面上使用變數](#82-在畫面上使用變數)
  - [8.3 變數的作用範圍](#83-變數的作用範圍)
  - [8.4 變數改不了什麼](#84-變數改不了什麼)
  - [8.5 單次與批次覆寫](#85-單次與批次覆寫)
  - [8.6 送進佇列前先驗證資料](#86-送進佇列前先驗證資料)
  - [8.7 實測過的批次陷阱](#87-實測過的批次陷阱)
  - [8.8 審查與驗證清單：變數與批次](#88-審查與驗證清單變數與批次)
- [第 9 章 影音素材、語音與字幕](#第-9-章-影音素材語音與字幕)
  - [9.1 影片素材](#91-影片素材)
  - [9.2 變速與剪輯](#92-變速與剪輯)
  - [9.3 音訊與混音](#93-音訊與混音)
  - [9.4 語音合成](#94-語音合成)
  - [9.5 語音轉文字與字幕檔](#95-語音轉文字與字幕檔)
  - [9.6 把字幕畫在影片上](#96-把字幕畫在影片上)
  - [9.7 去背與調色](#97-去背與調色)
  - [9.8 從網站擷取素材](#98-從網站擷取素材)
  - [9.9 審查與驗證清單：影音與字幕](#99-審查與驗證清單影音與字幕)
- [第 10 章 輸出格式與編碼](#第-10-章-輸出格式與編碼)
  - [10.1 選擇輸出格式](#101-選擇輸出格式)
  - [10.2 畫質等級](#102-畫質等級)
  - [10.3 片段輸出與解析度](#103-片段輸出與解析度)
  - [10.4 HDR 輸出](#104-hdr-輸出)
  - [10.5 關於 AV1](#105-關於-av1)
  - [10.6 成品驗收腳本](#106-成品驗收腳本)
  - [10.7 審查與驗證清單：輸出](#107-審查與驗證清單輸出)
- [第 11 章 CLI、編輯器與設定參考](#第-11-章-cli編輯器與設定參考)
  - [11.1 指令總覽](#111-指令總覽)
  - [11.2 檢查類指令](#112-檢查類指令)
  - [11.3 算圖指令 render](#113-算圖指令-render)
  - [11.4 時間軸編輯與復原](#114-時間軸編輯與復原)
  - [11.5 結束代碼與 JSON 輸出](#115-結束代碼與-json-輸出)
  - [11.6 瀏覽器編輯器與桌面版](#116-瀏覽器編輯器與桌面版)
  - [11.7 環境變數](#117-環境變數)
  - [11.8 審查與驗證清單：CLI](#118-審查與驗證清單cli)
- [第 12 章 與 AI Agent 協作](#第-12-章-與-ai-agent-協作)
  - [12.1 四種接法](#121-四種接法)
  - [12.2 各工具安裝方式](#122-各工具安裝方式)
  - [12.3 專案規範檔](#123-專案規範檔)
  - [12.4 標準工作迴圈](#124-標準工作迴圈)
  - [12.5 Claude Code 實作](#125-claude-code-實作)
  - [12.6 GitHub Copilot 實作](#126-github-copilot-實作)
  - [12.7 Gemini CLI 實作](#127-gemini-cli-實作)
  - [12.8 Cursor 實作](#128-cursor-實作)
  - [12.9 MCP 連接器](#129-mcp-連接器)
  - [12.10 審查 Agent 產出的重點](#1210-審查-agent-產出的重點)
  - [12.11 審查與驗證清單：AI 協作](#1211-審查與驗證清單ai-協作)
- [第 13 章 Skill 系統](#第-13-章-skill-系統)
  - [13.1 十個 Skill](#131-十個-skill)
  - [13.2 舊名稱對照](#132-舊名稱對照)
  - [13.3 安裝、更新與檢查](#133-安裝更新與檢查)
  - [13.4 納入企業管控](#134-納入企業管控)
  - [13.5 撰寫團隊自己的 Skill](#135-撰寫團隊自己的-skill)
  - [13.6 審查與驗證清單：Skill](#136-審查與驗證清單skill)
- [第 14 章 提示詞設計與範例庫](#第-14-章-提示詞設計與範例庫)
  - [14.1 提示詞的六個要素](#141-提示詞的六個要素)
  - [14.2 通用骨架](#142-通用骨架)
  - [14.3 正反例比較](#143-正反例比較)
  - [14.4 範例庫：產品與行銷](#144-範例庫產品與行銷)
  - [14.5 範例庫：訓練與內部溝通](#145-範例庫訓練與內部溝通)
  - [14.6 範例庫：工程與架構](#146-範例庫工程與架構)
  - [14.7 範例庫：社群與品牌](#147-範例庫社群與品牌)
  - [14.8 範例庫：資料視覺化](#148-範例庫資料視覺化)
  - [14.9 範例庫：自動化與遷移](#149-範例庫自動化與遷移)
  - [14.10 提示詞也要版本控管](#1410-提示詞也要版本控管)
  - [14.11 審查與驗證清單：提示詞](#1411-審查與驗證清單提示詞)
- [第 15 章 用於大型系統開發與維護](#第-15-章-用於大型系統開發與維護)
  - [15.1 適合與不適合做成影片的內容](#151-適合與不適合做成影片的內容)
  - [15.2 從程式碼到影片的四個關卡](#152-從程式碼到影片的四個關卡)
  - [15.3 以證據檔當作單一來源](#153-以證據檔當作單一來源)
  - [15.4 前端框架升級：Vue、React、Angular](#154-前端框架升級vuereactangular)
  - [15.5 後端升級：Java 與 Spring Boot](#155-後端升級java-與-spring-boot)
  - [15.6 既有系統現代化與逆向工程](#156-既有系統現代化與逆向工程)
  - [15.7 審查與驗證清單：大型系統](#157-審查與驗證清單大型系統)
- [第 16 章 API、SDK 與播放器](#第-16-章-apisdk-與播放器)
  - [16.1 選擇套件](#161-選擇套件)
  - [16.2 以程式執行檢查](#162-以程式執行檢查)
  - [16.3 以 SDK 修改內容](#163-以-sdk-修改內容)
  - [16.4 在服務內算圖](#164-在服務內算圖)
  - [16.5 HTTP 算圖服務](#165-http-算圖服務)
  - [16.6 網頁播放器](#166-網頁播放器)
  - [16.7 FrameAdapter：接上自訂動畫引擎](#167-frameadapter接上自訂動畫引擎)
  - [16.8 審查與驗證清單：API](#168-審查與驗證清單api)
- [第 17 章 CI/CD 自動化](#第-17-章-cicd-自動化)
  - [17.1 管線設計](#171-管線設計)
  - [17.2 GitHub Actions](#172-github-actions)
  - [17.3 GitLab CI](#173-gitlab-ci)
  - [17.4 Azure Pipelines](#174-azure-pipelines)
  - [17.5 Jenkins](#175-jenkins)
  - [17.6 讓審查者看得到畫面](#176-讓審查者看得到畫面)
  - [17.7 固定時程與批次](#177-固定時程與批次)
  - [17.8 審查與驗證清單：CI/CD](#178-審查與驗證清單cicd)
- [第 18 章 容器化：Docker 與 Podman](#第-18-章-容器化docker-與-podman)
  - [18.1 建立映像檔](#181-建立映像檔)
  - [18.2 以最小權限執行](#182-以最小權限執行)
  - [18.3 Compose](#183-compose)
  - [18.4 Podman Quadlet 與排程](#184-podman-quadlet-與排程)
  - [18.5 內建的 Docker 模式](#185-內建的-docker-模式)
  - [18.6 常見問題](#186-常見問題)
  - [18.7 審查與驗證清單：容器](#187-審查與驗證清單容器)
- [第 19 章 Kubernetes 與雲端算圖](#第-19-章-kubernetes-與雲端算圖)
  - [19.1 選擇執行環境](#191-選擇執行環境)
  - [19.2 Kubernetes Job](#192-kubernetes-job)
  - [19.3 禁止網路存取](#193-禁止網路存取)
  - [19.4 定期執行 CronJob](#194-定期執行-cronjob)
  - [19.5 HeyGen Cloud](#195-heygen-cloud)
  - [19.6 AWS Lambda](#196-aws-lambda)
  - [19.7 Google Cloud Run](#197-google-cloud-run)
  - [19.8 成本估算](#198-成本估算)
  - [19.9 審查與驗證清單：叢集與雲端](#199-審查與驗證清單叢集與雲端)
- [第 20 章 安全](#第-20-章-安全)
  - [20.1 威脅與對策](#201-威脅與對策)
  - [20.2 瀏覽器沙箱](#202-瀏覽器沙箱)
  - [20.3 憑證管理](#203-憑證管理)
  - [20.4 哪些動作會把資料送出去](#204-哪些動作會把資料送出去)
  - [20.5 素材、授權與 AI 內容](#205-素材授權與-ai-內容)
  - [20.6 漏洞通報與更新](#206-漏洞通報與更新)
  - [20.7 審查與驗證清單：安全](#207-審查與驗證清單安全)
- [第 21 章 效能與監控](#第-21-章-效能與監控)
  - [21.1 找出瓶頸](#211-找出瓶頸)
  - [21.2 降低負擔的方法](#212-降低負擔的方法)
  - [21.3 平行度與記憶體](#213-平行度與記憶體)
  - [21.4 要監控的指標](#214-要監控的指標)
  - [21.5 結構化紀錄](#215-結構化紀錄)
  - [21.6 審查與驗證清單：效能](#216-審查與驗證清單效能)
- [第 22 章 疑難排解](#第-22-章-疑難排解)
  - [22.1 排查順序](#221-排查順序)
  - [22.2 環境與安裝](#222-環境與安裝)
  - [22.3 畫面、素材與媒體](#223-畫面素材與媒體)
  - [22.4 動畫與時間](#224-動畫與時間)
  - [22.5 算圖與效能](#225-算圖與效能)
  - [22.6 批次、CI 與雲端](#226-批次ci-與雲端)
  - [22.7 AI 協作](#227-ai-協作)
  - [22.8 回報問題前的準備](#228-回報問題前的準備)
  - [22.9 審查與驗證清單：疑難排解](#229-審查與驗證清單疑難排解)
- [第 23 章 團隊規範與撰寫風格](#第-23-章-團隊規範與撰寫風格)
  - [23.1 使用方式](#231-使用方式)
  - [23.2 結構規則（HF-ST）](#232-結構規則hf-st)
  - [23.3 動畫規則（HF-AN）](#233-動畫規則hf-an)
  - [23.4 素材與影音規則（HF-MD）](#234-素材與影音規則hf-md)
  - [23.5 變數與批次規則（HF-VR）](#235-變數與批次規則hf-vr)
  - [23.6 流程與 CI 規則（HF-CI）](#236-流程與-ci-規則hf-ci)
  - [23.7 部署與安全規則（HF-SE）](#237-部署與安全規則hf-se)
  - [23.8 AI 協作規則（HF-AI）](#238-ai-協作規則hf-ai)
  - [23.9 命名與程式風格（HF-NM）](#239-命名與程式風格hf-nm)
  - [23.10 審查與驗證清單：團隊規範](#2310-審查與驗證清單團隊規範)
- [第 24 章 企業導入、治理與維運](#第-24-章-企業導入治理與維運)
  - [24.1 導入階段](#241-導入階段)
  - [24.2 版本升級流程](#242-版本升級流程)
  - [24.3 例行維護](#243-例行維護)
  - [24.4 模板與素材治理](#244-模板與素材治理)
  - [24.5 品質分級與審查關卡](#245-品質分級與審查關卡)
  - [24.6 企業情境配方](#246-企業情境配方)
  - [24.7 十個假設情境](#247-十個假設情境)
  - [24.8 審查與驗證清單：企業導入](#248-審查與驗證清單企業導入)
- [第 25 章 選型比較、遷移與展望](#第-25-章-選型比較遷移與展望)
  - [25.1 選型決策](#251-選型決策)
  - [25.2 與 Remotion 比較](#252-與-remotion-比較)
  - [25.3 與其他方案比較](#253-與其他方案比較)
  - [25.4 從 Remotion 遷移](#254-從-remotion-遷移)
  - [25.5 優點與限制](#255-優點與限制)
  - [25.6 展望](#256-展望)
  - [25.7 審查與驗證清單：選型](#257-審查與驗證清單選型)
- [附錄 A 名詞解釋](#附錄-a-名詞解釋)
- [附錄 B 速查表](#附錄-b-速查表)
  - [B.1 日常指令](#b1-日常指令)
  - [B.2 最小可用範本](#b2-最小可用範本)
  - [B.3 常見需求對照](#b3-常見需求對照)
- [附錄 C 總檢查清單](#附錄-c-總檢查清單)
  - [C.1 送審前（製作者）](#c1-送審前製作者)
  - [C.2 審查時（審查者）](#c2-審查時審查者)
  - [C.3 上線前（維運）](#c3-上線前維運)
  - [C.4 對外發布前（核准者）](#c4-對外發布前核准者)
- [附錄 D 版本對照與勘誤](#附錄-d-版本對照與勘誤)
  - [D.1 新舊章節對照](#d1-新舊章節對照)
  - [D.2 勘誤：初版的錯誤或過時內容](#d2-勘誤初版的錯誤或過時內容)
  - [D.3 本版新增主題](#d3-本版新增主題)
  - [D.4 版本紀錄](#d4-版本紀錄)
- [附錄 E 驗證紀錄](#附錄-e-驗證紀錄)
  - [E.1 測試環境](#e1-測試環境)
  - [E.2 已執行並通過的項目](#e2-已執行並通過的項目)
  - [E.3 只做靜態驗證的項目](#e3-只做靜態驗證的項目)
  - [E.4 如何重做驗證](#e4-如何重做驗證)
- [附錄 F 待確認清單](#附錄-f-待確認清單)
- [附錄 G 參考來源](#附錄-g-參考來源)
  - [G.1 HyperFrames 官方](#g1-hyperframes-官方)
  - [G.2 相關技術](#g2-相關技術)

<!-- TOC-AUTO-END -->

---

## 如何使用這本手冊

### 依角色選讀

| 你是誰 | 想達成什麼 | 建議順序 |
|---|---|---|
| 第一次接觸 | 今天就做出一支影片，並知道怎麼檢查 | [第 1 章](#第-1-章-認識-hyperframes) → [第 2 章](#第-2-章-安裝與環境建置) → [第 3 章](#第-3-章-第一支影片從安裝到審查成品) → [第 4 章](#第-4-章-工作流程與審查) |
| 前端／動效工程師 | 寫出能正確算圖的 composition | [第 5 章](#第-5-章-架構與算圖原理)到 [第 10 章](#第-10-章-輸出格式與編碼) |
| AI Agent 使用者 | 讓 Agent 產出可審查的影片 | [第 3 章](#第-3-章-第一支影片從安裝到審查成品) → [第 12 章](#第-12-章-與-ai-agent-協作)到 [第 15 章](#第-15-章-用於大型系統開發與維護) |
| DevOps | 放進 CI、容器與叢集 | [第 2 章](#第-2-章-安裝與環境建置)、[第 11 章](#第-11-章-cli編輯器與設定參考)、[第 17 章](#第-17-章-cicd-自動化)到 [第 21 章](#第-21-章-效能與監控) |
| 架構師與決策者 | 判斷要不要導入、怎麼切系統邊界 | [第 1 章](#第-1-章-認識-hyperframes)、[第 5 章](#第-5-章-架構與算圖原理)、[第 16 章](#第-16-章-apisdk-與播放器)、[第 24 章](#第-24-章-企業導入治理與維運)、[第 25 章](#第-25-章-選型比較遷移與展望) |
| 審查者 | 只負責把關 | [第 4 章](#第-4-章-工作流程與審查)、[第 23 章](#第-23-章-團隊規範與撰寫風格)、[附錄 C](#附錄-c-總檢查清單) |
| 遇到錯誤 | 快速排除 | [第 22 章](#第-22-章-疑難排解) |

### 可信度標記

| 標記 | 意思 | 例子 |
|---|---|---|
| 官方 | 出自 v0.10.60 的官方文件、`--help` 或原始碼；**沒有標記的敘述都屬於這類** | 預設畫質是 `looks` |
| 實測 | 本手冊在 Linux 容器內實際執行過 | 同一專案連續算圖兩次，檔案相同 |
| 建議 | 依工程慣例提出的做法，不是官方要求 | 模板改動要走 Pull Request |
| 推測 | 合理推論，尚無直接證據 | 跨 CPU 架構可能有細微差異 |
| 未實測 | 只核對過文件，沒有實際執行 | AWS Lambda、Cloud Run、HeyGen 雲端 |

### 每章的固定讀法

每章先給結論，再講規則與範例，最後是「審查與驗證清單」。清單的每一項都寫明**怎麼驗證**：能用指令確認的給指令，不能的寫清楚人要看什麼。打勾前請留下證據（指令輸出、截圖或影片時間點）。

---

## 第 1 章 認識 HyperFrames

> **本章結論**：先分清楚「宣告時間」與「描述動作」兩件事。時間寫在 HTML 屬性，動作寫在暫停的 timeline；兩者混在一起，就會出現難以除錯的影片。

### 1.1 是什麼

HyperFrames 是 HeyGen 開源的影片框架。一支影片就是一份 HTML，官方稱為 **composition**：

- 標記（`data-start`、`data-duration`）說明**誰在什麼時候出現**。
- 動畫程式（例如 GSAP timeline）說明**它怎麼動**。
- CLI 開啟瀏覽器，把時間定位到每一格，擷取畫面，再編碼成 MP4、WebM、MOV、GIF、HLS 或 PNG 序列。

最小的一支影片只要這樣：

```html
<div id="root" data-composition-id="main" data-start="0" data-duration="3"
     data-width="1280" data-height="720">
  <h1 id="title" class="clip" data-start="0" data-duration="3">Hello</h1>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#title", { y: 40 }, { y: 0, duration: 0.5 }, 0);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
```

注意三件事：timeline 是**暫停**的、它註冊在與 `data-composition-id` **同名**的鍵上、影片長度由根節點的 `data-duration` 決定。大部分「算出來不會動」的問題都是這三件事之一沒做對。

### 1.2 解決什麼問題

| 傳統做法 | 痛點 | HyperFrames 的處理方式 |
|---|---|---|
| 螢幕錄影 | 機器一忙就掉格，每次結果不同 | 不錄影；逐格定位再擷取，算多慢都不影響結果 |
| 剪輯軟體專案檔 | 難以版控、難以批次改字 | 純文字 HTML，可 diff、可審查、可帶變數批次算圖 |
| 以 React 撰寫影片 | 既有網頁素材要改寫成元件 | HTML、CSS、GSAP、Lottie 可以直接沿用 |
| 直接叫 AI 生成影片 | 改一個字就要整支重生 | AI 寫的是原始碼，只改那一行 |

### 1.3 四種使用入口

同一套專案格式有四個入口，差別在誰動手、要不要安裝：

| 入口 | 適合誰 | 需要什麼 | 限制 |
|---|---|---|---|
| Studio 桌面版 | 不寫程式的人 | 免費 HeyGen 帳號，Mac／Windows／Linux | Agent 用量另計；部分功能屬 Pro |
| 瀏覽器編輯器（`hyperframes preview`） | 想手動微調的人 | 本機 CLI | 沒有內建 Agent |
| Coding Agent ＋ CLI | 工程師與自動化 | Node.js、FFmpeg、Agent | 要懂檢查流程 |
| AI 聊天連接器（MCP） | 只想用 Claude、ChatGPT、Grok 對話 | HeyGen 帳號 | Beta；在 HeyGen 雲端算圖，拿不到同樣的本機專案資料夾 |

本手冊以第三種為主，因為它最容易放進企業的版控、審查與 CI。

### 1.4 適合與不適合

**適合**：版本發布影片、產品介紹、教學動畫、數據圖表、依資料批次產出的個人化影片、需要逐格重現的視覺回歸。

**先想清楚再用**：

- 主要工作是剪實拍長片：傳統剪輯軟體更順手。
- 團隊已有大量 Remotion 元件且沒有痛點：遷移成本未必划算，見[第 25 章](#第-25-章-選型比較遷移與展望)。
- 需要長期凍結的介面：專案仍是 0.x，升級要有固定流程，見[第 25 章](#第-25-章-選型比較遷移與展望)。

### 1.5 三個核心觀念

| 觀念 | 說明 | 弄錯時的症狀 |
|---|---|---|
| 影片是時間的函式 | 給定秒數 `t`，畫面必須唯一確定 | 每次算圖不同、倒帶後畫面錯亂 |
| 框架擁有播放權 | 你的程式不呼叫 `play()`、`pause()`，也不自己計時 | 影音不同步、`lint` 報錯 |
| 畫面就是原始碼 | 看到的每個元素都能在 HTML 找到 | 元素由腳本動態產生，Studio 無法編輯 |

判斷一段動畫合不合格，只要問：「把時間直接跳到第 7.3 秒，畫面對嗎？再跳回第 2 秒，還對嗎？」

### 1.6 同一個需求的兩種寫法

需求：標題在第 1 秒淡入。

```html
<!-- 錯誤：依賴真實時鐘，跳到任意時間點時狀態不確定 -->
<script>
  setTimeout(() => document.querySelector("#title").classList.add("show"), 1000);
</script>
```

```html
<!-- 正確：畫面由 timeline 的時間決定 -->
<script>
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#title", { opacity: 0 }, { opacity: 1, duration: 0.4 }, 1);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
```

**驗證**：`npx hyperframes lint` 會對第一種寫法回報 `timer_in_composition`。實測時它只是**警告**，`lint` 仍回傳 0，因此 CI 必須使用嚴格模式（見 [4.3 節](#43-三道關卡各擋什麼)）。

### 1.7 從需求到影片：以版本發布短片為例

本書用同一支 12 秒的「版本發布短片」貫穿全書，完整原始碼在[第 3 章](#第-3-章-第一支影片從安裝到審查成品)。

| 需求敘述 | 轉成規格 | 對應實作 |
|---|---|---|
| 告訴使用者新版上線了 | 0–4 秒：產品名稱與版本號 | `compositions/intro.html` |
| 說明改了什麼 | 4–9 秒：三個重點依序出現 | `compositions/changes.html` |
| 引導更新 | 9–12 秒：行動呼籲與發布管道 | `compositions/outro.html` |
| 正式版與測試版各一支 | 產品名、版本、管道、強調色可替換 | `data-composition-variables` |

### 1.8 審查與驗證清單：基本觀念

| 檢查項目 | 怎麼驗證 |
|---|---|
| 團隊成員能說出「宣告時間」與「描述動作」的差別 | 請對方指出範例檔中兩者各在哪一行 |
| 沒有依賴真實時鐘的程式 | `npx hyperframes lint --json`，確認沒有 `timer_in_composition`、`non_deterministic_code` |
| 需求已轉成有秒數的規格 | 規格表每一列都有起訖秒數與畫面文字 |

---

## 第 2 章 安裝與環境建置

> **本章結論**：裝好 Node.js 與 FFmpeg，讓 CLI 下載瀏覽器，最後以 `doctor` 確認。判斷標準只有一個：`doctor --json` 的 `renderReady` 是 `true`。

### 2.1 系統需求

| 元件 | 需求 | 何時需要 | 確認指令 |
|---|---|---|---|
| Node.js | 22.19 以上 | 一律需要 | `node --version` |
| FFmpeg 與 FFprobe | 可在 PATH 找到；分段算圖需要 5.0 以上 | 算圖、媒體處理 | `ffmpeg -version`、`ffprobe -version` |
| Chrome | CLI 會下載對應版本 | 檢查、截圖、算圖 | `npx hyperframes browser path` |
| 記憶體 | 8 GB 以下會自動進入低記憶體模式 | 算圖 | `npx hyperframes doctor` |
| 磁碟 | 多 worker 或 PNG 序列會暫存大量畫面 | 長片 | 同上 |
| Docker | 選用 | 只有 `render --docker` | `docker info` |

原始畫面以 RGBA 暫存時，每格約佔「寬 × 高 × 4」位元組；1080p、30 fps 約為每分鐘 15 GB 上下（未壓縮推算，實際依擷取路徑而定）。空間吃緊時先看 [21.2 節](#212-降低負擔的方法)。

### 2.2 Windows

```powershell
winget install OpenJS.NodeJS.LTS
winget install Gyan.FFmpeg
# 重新開啟終端機，讓 PATH 生效
node --version
ffmpeg -version
npx hyperframes@0.10.60 browser ensure
npx hyperframes@0.10.60 doctor
```

- 企業電腦若有 Smart App Control 或 App Control 原則，截圖用的影像函式庫 `sharp` 可能被擋：單張 PNG 仍會產生，但審查用的拼圖會略過並顯示警告。請洽 IT 放行，不要自行關閉管控。
- Windows 預設使用逐格截圖路徑；`PRODUCER_WINDOWS_BEGINFRAME=true` 可試用較快的路徑，但仍屬選擇性功能。
- 有獨立顯示卡時，在原生 Windows 執行通常比 WSL 快，因為 WSL 常退回軟體 WebGL。

### 2.3 macOS

```bash
brew install node ffmpeg
npx hyperframes@0.10.60 browser ensure
npx hyperframes@0.10.60 doctor
```

### 2.4 Linux 與 WSL

```bash
# Debian／Ubuntu；Node.js 請用公司核准的來源安裝 22.19 以上版本
sudo apt-get update
sudo apt-get install -y --no-install-recommends ffmpeg fonts-noto-cjk unzip
npx hyperframes@0.10.60 browser ensure
npx hyperframes@0.10.60 doctor
```

精簡環境還需要 Chrome 的系統函式庫，完整清單見 [18.1 節](#181-建立映像檔) 的映像檔。WSL 請把專案放在 Linux 檔案系統（例如 `~/videos`），不要放在 `/mnt/c`，否則檔案監看與讀寫都會變慢。

### 2.5 固定版本

| 做法 | 適合 | 範例 |
|---|---|---|
| 專案相依套件＋ lockfile | 團隊與 CI（建議） | `npm install --save-dev --save-exact hyperframes@0.10.60` |
| `init` 產生的腳本 | 單一專案 | `npm run render` 內部固定 `npx --yes hyperframes@0.10.60` |
| 未指定版本的 `npx hyperframes` | 臨時試用 | 每次都向 registry 查最新版，同一指令明天可能行為不同 |

套件資訊：`hyperframes` 由 HeyGen 維護，Apache-2.0，發版頻繁。導入前請依公司流程登錄，並從核准的 registry 鏡像取得。

### 2.6 遙測、更新與隱私設定

| 變數 | 作用 | 建議 |
|---|---|---|
| `HYPERFRAMES_NO_TELEMETRY=1` 或 `DO_NOT_TRACK=1` | 關閉使用量遙測 | 企業環境預設設定 |
| `HYPERFRAMES_NO_UPDATE_CHECK=1` | 關閉更新檢查與背景更新 | CI 必設 |
| `HYPERFRAMES_NO_AUTO_INSTALL=1` | 仍提示新版，但不自動安裝 | 開發機可用 |
| `HYPERFRAMES_CONFIG_DIR` | 設定與憑證位置，預設 `~/.hyperframes` | 唯讀容器改到 `/tmp` |
| `HYPERFRAMES_CACHE_DIR` | 瀏覽器、模型、字型快取 | 不要在多個帳號間共用 |

確認方式：

```bash
npx hyperframes telemetry status
# Status:     disabled
# Source:     HYPERFRAMES_NO_TELEMETRY
```

只有使用 HeyGen 雲端、分享或 HeyGen 語音時才需要登入。憑證存在 `~/.hyperframes/credentials`，**不要**把金鑰寫進專案或手冊範例，細節見 [20.3 節](#203-憑證管理)。

### 2.7 用 doctor 判讀環境

```bash
npx hyperframes doctor --json | jq '{renderReady, warnings}'
```

```json
{
  "renderReady": true,
  "warnings": ["whisper-cpp", "TTS (Kokoro)", "BGM (MusicGen)", "Docker", "Docker running"]
}
```

`warnings` 列的是選用功能。上例缺少語音辨識與 Docker，但仍能算圖。只有 `renderReady` 為 `false` 時才需要立即處理。

### 2.8 審查與驗證清單：安裝

| 檢查項目 | 怎麼驗證 |
|---|---|
| 環境可以算圖 | `npx hyperframes doctor --json \| jq -e '.renderReady == true'` 回傳 0 |
| 版本一致 | 開發機與 CI 的 `npx hyperframes --version` 相同，且等於 lockfile |
| 遙測符合公司政策 | `npx hyperframes telemetry status` 的截圖或輸出 |
| 中文字型可用 | 算一張含中文的截圖，用肉眼確認沒有方框 |

---

## 第 3 章 第一支影片：從安裝到審查成品

> **本章結論**：跟著做完十個步驟，你會得到一支 12 秒的中文「版本發布短片」、一支測試版變體，以及一份審查紀錄。所有檔案都經過實測，可以直接複製。

### 3.1 先寫規格

動手前先把畫面寫成表格。這張表同時是撰寫依據與驗收標準。

| 秒數 | 場景 | 畫面文字 | 動作 |
|---|---|---|---|
| 0–4 | intro | 產品名稱、版本號 | 名稱在第 0 格就可見，底線展開後版本號浮現 |
| 4–9 | changes | 這一版的三個重點＋三行說明 | 三行每隔 0.8 秒由左滑入 |
| 9–12 | outro | 今天就可以更新、發布管道 | 徽章最後出現 |

成品規格：1280×720、30 fps、12 秒、360 格、無聲。可替換欄位：產品名稱、版本號、強調色、發布管道。

### 3.2 建立專案

```bash
mkdir videos && cd videos
npx hyperframes@0.10.60 init release-note --non-interactive --skip-skills
cd release-note
mkdir -p compositions assets/vendor assets/fonts
```

| 旗標 | 為什麼要加 |
|---|---|
| `--non-interactive` | 不詢問，方便重現 |
| `--skip-skills` | 先不替 AI Agent 安裝 Skill；要用 Agent 時見 [第 13 章](#第-13-章-skill-系統) |

`init` 會產生 `index.html`、`package.json`、`hyperframes.json`、`meta.json`，以及給 Agent 讀的 `AGENTS.md` 與 `CLAUDE.md`。

### 3.3 放入動畫函式庫與中文字型

把相依檔案放進專案，算圖就不需要網路：

```bash
npm pack gsap@3.15.0 @fontsource/noto-sans-tc@5.3.2
tar xzf gsap-3.15.0.tgz package/dist/gsap.min.js
mv package/dist/gsap.min.js assets/vendor/ && rm -r package
tar xzf fontsource-noto-sans-tc-5.3.2.tgz package/files/noto-sans-tc-chinese-traditional-700-normal.woff2
mv package/files/noto-sans-tc-chinese-traditional-700-normal.woff2 assets/fonts/noto-sans-tc-700.woff2
rm -r package *.tgz
```

| 套件 | 用途 | 授權 |
|---|---|---|
| `gsap` | 動畫 timeline | GSAP 標準授權，非 OSI 開源；商用前請確認[官方條款](https://gsap.com/standard-license/) |
| `@fontsource/noto-sans-tc` | Noto Sans TC 字型檔 | SIL OFL 1.1 |

HyperFrames 內建可直接用名稱的字型以拉丁字母為主，沒有繁體中文字型。中文影片請一律自帶字型檔。

### 3.4 撰寫主檔 index.html

主檔只做三件事：宣告變數、排列場景、註冊一條空的根 timeline。

```html
<!doctype html>
<html
  lang="zh-Hant"
  data-composition-variables='[
    {"id":"product","type":"string","label":"產品名稱","default":"範例平台"},
    {"id":"version","type":"string","label":"版本號","default":"v2.4.0"},
    {"id":"accent","type":"color","label":"強調色","default":"#38bdf8"},
    {"id":"channel","type":"enum","label":"發布管道","default":"正式版","options":[{"value":"正式版","label":"正式版"},{"value":"測試版","label":"測試版"}]}
  ]'
>
  <head>
    <meta charset="UTF-8" />
    <title>版本發布短片</title>
    <script src="assets/vendor/gsap.min.js"></script>
    <style>
      @font-face {
        font-family: "Noto Sans TC";
        src: url("assets/fonts/noto-sans-tc-700.woff2") format("woff2");
        font-weight: 700;
      }
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body { width: 1280px; height: 720px; overflow: hidden; background: #0f172a; }
      #root { position: relative; width: 100%; height: 100%; font-family: "Noto Sans TC", sans-serif; }
    </style>
  </head>
  <body>
    <div id="root" data-composition-id="main" data-start="0" data-duration="12" data-fps="30" data-width="1280" data-height="720">
      <div id="intro" data-composition-id="intro" data-composition-src="compositions/intro.html"
        data-start="0" data-duration="4" data-track-index="0" data-track-kind="graphics" data-width="1280" data-height="720"></div>
      <div id="changes" data-composition-id="changes" data-composition-src="compositions/changes.html"
        data-start="4" data-duration="5" data-track-index="0" data-track-kind="graphics" data-width="1280" data-height="720"></div>
      <div id="outro" data-composition-id="outro" data-composition-src="compositions/outro.html"
        data-start="9" data-duration="3" data-track-index="0" data-track-kind="graphics" data-width="1280" data-height="720"></div>
    </div>
    <script>
      // 根 composition 只負責排場景；各場景的 timeline 由執行期各自 seek
      window.__timelines = window.__timelines || {};
      window.__timelines["main"] = gsap.timeline({ paused: true });
    </script>
  </body>
</html>
```

### 3.5 撰寫三個場景

場景檔的樣式、標記與腳本都要放在 `<template>` 內，寫在外面的會被丟棄。

`compositions/intro.html`：

```html
<template>
  <style>
    #root { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 24px; color: #f8fafc; }
    #intro-product { font-size: 88px; font-weight: 700; }
    #intro-version { font-size: 48px; font-weight: 700; color: var(--accent); }
    #intro-rule { width: 480px; height: 6px; background: var(--accent); transform-origin: left center; }
  </style>
  <div id="root" data-composition-id="intro" data-width="1280" data-height="720">
    <h1 id="intro-product" data-var-text="product">範例平台</h1>
    <div id="intro-rule"></div>
    <p id="intro-version" data-var-text="version">v2.4.0</p>
  </div>
  <script>
    (() => {
      const tl = gsap.timeline({ paused: true });
      // 產品名稱從第 0 格就可見：首格常被當成縮圖
      tl.fromTo("#intro-product", { y: 40 }, { y: 0, duration: 0.6, ease: "power3.out" }, 0);
      tl.fromTo("#intro-rule", { scaleX: 0 }, { scaleX: 1, duration: 1.6, ease: "power2.inOut" }, 0.4);
      tl.fromTo("#intro-version", { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.4, ease: "power3.out" }, 1.2);
      window.__timelines["intro"] = tl; // tween 全部加完才註冊
    })();
  </script>
</template>
```

`compositions/changes.html`：

```html
<template>
  <style>
    #root { position: absolute; inset: 0; padding: 96px 128px; color: #f8fafc; }
    #changes-title { font-size: 56px; font-weight: 700; margin-bottom: 48px; }
    .changes-item { font-size: 40px; font-weight: 700; line-height: 1.4; margin-bottom: 28px; padding-left: 28px; border-left: 8px solid var(--accent); }
  </style>
  <div id="root" data-composition-id="changes" data-width="1280" data-height="720">
    <h2 id="changes-title">這一版的三個重點</h2>
    <p id="changes-1" class="changes-item">查詢速度更快</p>
    <p id="changes-2" class="changes-item">支援批次匯出報表</p>
    <p id="changes-3" class="changes-item">登入流程加入兩步驟驗證</p>
  </div>
  <script>
    (() => {
      const tl = gsap.timeline({ paused: true });
      tl.fromTo("#changes-title", { opacity: 0 }, { opacity: 1, duration: 0.3 }, 0);
      ["#changes-1", "#changes-2", "#changes-3"].forEach((sel, i) => {
        tl.fromTo(sel, { opacity: 0, x: -40 }, { opacity: 1, x: 0, duration: 0.5, ease: "power3.out" }, 0.4 + i * 0.8);
      });
      window.__timelines["changes"] = tl;
    })();
  </script>
</template>
```

`compositions/outro.html`：

```html
<template>
  <style>
    #root { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 28px; color: #f8fafc; }
    #outro-cta { font-size: 64px; font-weight: 700; }
    #outro-channel { font-size: 36px; font-weight: 700; color: #0f172a; background: var(--accent); padding: 12px 32px; border-radius: 12px; }
  </style>
  <div id="root" data-composition-id="outro" data-width="1280" data-height="720">
    <p id="outro-cta">今天就可以更新</p>
    <p id="outro-channel" data-var-text="channel">正式版</p>
  </div>
  <script>
    (() => {
      const tl = gsap.timeline({ paused: true });
      tl.fromTo("#outro-cta", { opacity: 0, scale: 0.92 }, { opacity: 1, scale: 1, duration: 0.5, ease: "power3.out" }, 0.1);
      tl.fromTo("#outro-channel", { opacity: 0, y: 24 }, { opacity: 1, y: 0, duration: 0.4, ease: "power3.out" }, 0.6);
      window.__timelines["outro"] = tl;
    })();
  </script>
</template>
```

### 3.6 把規格寫成動作斷言

`index.motion.json`：

```json
{
  "duration": 12,
  "assertions": [
    { "kind": "appearsBy", "selector": "#intro-product", "bySec": 0.8 },
    { "kind": "before", "a": "#intro-product", "b": "#intro-version" },
    { "kind": "staysInFrame", "selector": "#changes-3" }
  ]
}
```

### 3.7 執行檢查

```bash
npx hyperframes lint
npx hyperframes check --strict
npx hyperframes timeline
```

實測輸出（節錄）：

```text
◇  0 errors, 0 warnings
◇  12/12 text checks pass WCAG AA
◇  Check passed

timeline 12s
graphics (3)
  |██████████████                          | #intro   0-4s
  |             █████████████████          | #changes 4-9s
  |                              ██████████| #outro   9-12s
```

本範例的第一版其實有兩個警告，處理方式值得參考：

| 警告 | 原因 | 判斷 | 處理 |
|---|---|---|---|
| `first_frame_empty` | 標題從透明淡入，第 0 格只有背景 | 有道理：首格常被平台當縮圖 | 改成只位移、不淡入 |
| `subcomposition_blanks_before_host` | 後面場景用相對時間 `data-start="intro"`，靜態規則算不出它會接上 | 誤報 | 改用絕對秒數 `4` 與 `9`，警告消失 |

警告是「請你判斷」，不是「一定要改」。保留警告時要寫下理由。

### 3.8 用眼睛審查

```bash
npx hyperframes snapshot --review -o review
```

打開 `review/review-beats.jpg`、`review-seam-01.jpg`、`review-phone.jpg`，逐題回答：

1. 三個場景的文字與規格表一字不差嗎？
2. 第 4 秒與第 9 秒的切換有沒有空白或重疊？
3. 手機寬度下，最小的字還讀得到嗎？
4. 第 4.3 秒只有標題、下方全空，是否可以接受？

把結論寫進 `REVIEW.md`，格式見 [4.2 節](#42-截圖審查怎麼做)。

### 3.9 算圖與驗收

```bash
npx hyperframes render --quality draft --output out/draft.mp4
npx hyperframes render --strict-all --quality high --output out/release-note.mp4
bash scripts/verify-video.sh out/release-note.mp4 1280 720 12 30 silent
```

```text
PASS width=1280
PASS height=720
PASS frames=360
PASS sound=silent
```

驗收腳本的內容見 [10.6 節](#106-成品驗收腳本)。

### 3.10 批次產出變體

`rows.json`：

```json
[
  { "product": "範例平台", "version": "v2.4.0", "channel": "正式版" },
  { "product": "範例平台", "version": "v2.5.0-beta.1", "channel": "測試版", "accent": "#facc15" }
]
```

```bash
npx hyperframes render --batch rows.json --strict-variables --output "out/{version}.mp4"
```

輸出資料夾會多一份 `manifest.json`，記錄每列的變數、狀態與時間。接著**一定要**抽看會因變數改變的畫面：

```bash
ffmpeg -v error -ss 11 -i out/v2.5.0-beta.1.mp4 -frames:v 1 beta-11s.png
```

確認徽章寫的是「測試版」、顏色是黃色。為什麼這一步不能省，見 [4.5 節](#45-一個通過所有檢查卻仍然錯誤的案例)。

### 3.11 換成 AI Agent 來做

安裝 Skill 後（[第 13 章](#第-13-章-skill-系統)），把規格交給 Agent，但保留同一套關卡：

```text
使用 /hyperframes，在目前資料夾建立一支 1280x720、30fps、12 秒的版本發布短片。
規格如下，畫面文字必須一字不差：
[貼上 3.1 的規格表]
限制：素材與字型放在專案內；文案與強調色做成變數；不要旁白與配樂。
完成後執行 check --strict 與 snapshot --review，附上結果，停在預覽等我核准，不要先算正式版。
```

審查時用同一份規格表比對。不要因為 Agent 說「檢查都通過了」就略過 [3.8 節](#38-用眼睛審查)。

### 3.12 審查與驗證清單：第一支影片

| 檢查項目 | 怎麼驗證 |
|---|---|
| 畫面文字與規格一致 | 規格表與審查圖並排，逐字核對 |
| 檢查通過 | `check --strict` 回傳 0 |
| 成品符合規格 | `verify-video.sh` 全部 PASS |
| 變體內容正確 | 每種變數組合附一張變數所在秒數的截圖 |
| 第三方檔案有授權紀錄 | `assets/` 內每個檔案都查得到來源與授權 |

---

## 第 4 章 工作流程與審查

> **本章結論**：固定走「規格 → 撰寫 → `lint` → `check` → 看截圖 → 草稿 → 驗收 → 交付」。機器擋得掉格式與版面錯誤，擋不掉內容錯誤，所以「人看畫面」是必要步驟，不是加分項。

### 4.1 八步驟流程

```mermaid
flowchart LR
    S1["1 規格"] --> S2["2 撰寫"] --> S3["3 lint"] --> S4["4 check"]
    S4 --> S5["5 截圖審查"] --> S6["6 草稿算圖"] --> S7["7 規格驗收"] --> S8["8 交付"]
    S3 -->|"有問題"| S2
    S4 -->|"有問題"| S2
    S5 -->|"內容不對"| S1
    S7 -->|"不符"| S2
```

| 步驟 | 指令或產物 | 通過條件 | 誰負責 |
|---|---|---|---|
| 1 規格 | 秒數、畫面文字、變數表 | 每一段都有起訖時間 | 需求方 |
| 2 撰寫 | `index.html`、`compositions/` | — | 工程師或 Agent |
| 3 靜態檢查 | `npx hyperframes lint` | 0 錯誤、0 警告，或警告有書面理由 | 自動 |
| 4 瀏覽器檢查 | `npx hyperframes check --strict` | 回傳 0 | 自動 |
| 5 截圖審查 | `npx hyperframes snapshot --review` | 人看完三張審查圖並留下結論 | **人** |
| 6 草稿 | `npx hyperframes render --quality draft` | 產生檔案 | 自動 |
| 7 驗收 | `verify-video.sh`（[10.6 節](#106-成品驗收腳本)） | 尺寸、格數、聲音都符合 | 自動 |
| 8 交付 | `render --strict-all --quality high` | 完整看過、聽過一次 | **人** |

### 4.2 截圖審查怎麼做

`snapshot --review` 會產生三種圖，各回答一個問題：

| 檔案 | 內容 | 你要回答的問題 |
|---|---|---|
| `review-beats.jpg` | 每個場景剛開始與中段 | 只看圖，陌生人能說出這支影片在講什麼嗎？ |
| `review-seam-NN.jpg` | 每個切換點前後 0.2 秒 | 切換處有沒有空白、跳動或文字重疊？ |
| `review-phone.jpg` | 縮成 360 px 寬 | 手機上每一行字都讀得到嗎？ |

審查意見請寫成可執行的一行：

```text
t=4.3s · changes 場景 · 只有標題、下方全空 → 第一點提早 0.3 秒出現 · 其餘不動
```

嚴重度可沿用官方審查參考的三級：**P0** 看不懂或違反規則、**P1** 影片變弱、**P2** 修飾。P0 一定要修完才能算圖。

### 4.3 三道關卡各擋什麼

| 工具 | 開瀏覽器嗎 | 擋得掉 | 擋不掉 |
|---|---|---|---|
| `lint` | 否 | 缺屬性、沒註冊 timeline、缺檔案、亂數、字型沒宣告 | 版面重疊、文字錯誤 |
| `check` | 是 | 腳本錯誤、溢出、重疊、對比不足、畫面靜止、動作斷言失敗 | 內容錯誤、語意不對、審美 |
| 人 | — | 文案錯、數字錯、順序怪、品牌不符 | 逐格的細微差異 |

實測中有三個容易誤判的地方：

1. **`lint` 與 `check` 預設只有「錯誤」才會失敗。** 無限循環（`gsap_infinite_repeat`）、計時器、CSS transition、把 timeline 註冊在網路請求之後，都只是警告。自動化請用 `check --strict` 與 `render --strict-all`；只加 `--strict` 的 `render` 仍會放行警告。
2. **元素飛出畫面不一定會失敗。** 把標題一路移出畫布，`check` 只給了資訊等級的 `canvas_overflow`。要擋住它，得加上 `staysInFrame` 動作斷言。
3. **`check --strict` 不會擋 craft 警告。** `first_frame_empty`、`dead_stretch`、`line_unread` 這類「觀感」提醒，原始碼刻意不納入嚴格模式（實測有 `first_frame_empty` 仍回傳 0）。它們只能靠人讀報告判斷。

### 4.4 用動作斷言把規格寫成測試

在 `index.html` 旁放一個 `index.motion.json`，`check` 會自動執行：

```json
{
  "duration": 12,
  "assertions": [
    { "kind": "appearsBy", "selector": "#intro-product", "bySec": 0.8 },
    { "kind": "before", "a": "#intro-product", "b": "#intro-version" },
    { "kind": "staysInFrame", "selector": "#changes-3" }
  ]
}
```

| 斷言 | 意思 | 失敗代碼 |
|---|---|---|
| `appearsBy` | 元素必須在某秒前可見 | `motion_appears_late` |
| `before` | A 必須比 B 先出現 | `motion_out_of_order` |
| `staysInFrame` | 出現後不可離開畫布 | `motion_off_frame` |
| `keepsMoving` | 不可靜止超過指定秒數（預設 2 秒） | `motion_frozen` |

**反例驗證**：把標題改成第 2.5 秒才淡入，並要求 1 秒前出現，`check` 回傳 1 並回報 `motion_appears_late`（實測）。

### 4.5 一個通過所有檢查卻仍然錯誤的案例

這是撰寫本手冊時真實發生的問題，也是「一定要人看」的最好理由。

- 批次算出正式版與測試版兩支影片，CLI 回報 `completed: 2, failed: 0`，`lint` 與 `check` 全部通過，格數與尺寸也正確。
- 打開測試版第 11 秒，徽章上寫的卻是「正式版」。
- 原因：場景腳本用 `getVariables()` 讀根 composition 的變數，但它在場景內只看得到該場景自己的變數，因此讀到 `undefined`，走了預設分支。
- 修正：改用 `data-var-text="channel"` 綁定。細節見 [8.3 節](#83-變數的作用範圍)。

**教訓**：批次產出時，每一種變數組合至少抽一支，看「會因變數而改變」的那幾格。

### 4.6 審查與驗證清單：工作流程

| 檢查項目 | 怎麼驗證 |
|---|---|
| 規格有秒數與原文 | 規格表與 `npx hyperframes timeline` 的輸出逐列對照 |
| CI 使用嚴格模式 | 在分支放一個 `repeat: -1`，確認管線會失敗 |
| 截圖審查有紀錄 | Pull Request 附上三張審查圖與意見 |
| 批次影片有抽看變數畫面 | 每種組合附一張變數所在秒數的截圖 |

---

## 第 5 章 架構與算圖原理

> **本章結論**：HyperFrames 分成撰寫、工具、執行期、擷取與輸出五層。可重現的關鍵不是算得快，而是畫面只由時間決定；出錯時先判斷是哪一層，再選工具。

### 5.1 分層架構總覽

```mermaid
flowchart TB
    subgraph A["撰寫層"]
        A1["composition HTML"]
        A2["素材與字型"]
        A3["變數資料"]
    end
    subgraph B["工具層"]
        B1["CLI"]
        B2["Studio"]
        B3["Agent Skills"]
        B4["SDK"]
    end
    subgraph C["編譯與執行期"]
        C1["Core compiler"]
        C2["Runtime 與 adapters"]
    end
    subgraph D["擷取層"]
        D1["Engine"]
        D2["Headless Chrome"]
    end
    subgraph E["輸出層"]
        E1["Producer"]
        E2["FFmpeg"]
        E3["影片檔"]
    end
    A --> B --> C --> D --> E
    E2 --> E3
```

| 層 | 負責什麼 | 出錯時先用 |
|---|---|---|
| 撰寫層 | 內容、時間、動畫 | `lint` |
| 工具層 | 預覽、編輯、檢查、觸發算圖 | `doctor`、`skills check` |
| 編譯與執行期 | 內嵌子 composition、解析變數、定位時間 | `check` 的 Runtime 區 |
| 擷取層 | 啟動 Chrome、逐格擷取 | `render --debug`、`browser ensure` |
| 輸出層 | 混音、編碼、封裝 | `ffprobe`、`audio` |

### 5.2 一次算圖的資料流

```mermaid
sequenceDiagram
    participant U as 使用者或 CI
    participant C as CLI
    participant P as Producer
    participant B as Chrome
    participant F as FFmpeg
    U->>C: hyperframes render
    C->>C: lint 與變數驗證
    C->>P: 專案路徑與輸出設定
    P->>P: 內嵌場景、解析媒體、準備音軌
    P->>B: 載入頁面並等待就緒
    loop 每一格
        P->>B: 定位到該格的時間
        B-->>P: 畫面
        P->>F: 送入編碼器
    end
    P->>F: 混音與封裝
    F-->>U: 影片檔
```

### 5.3 套件地圖

官方以 monorepo 發布，v0.10.60 有下列套件。一般使用者只需要 `hyperframes`（CLI）。

| 套件 | 用途 | 什麼時候才直接用 |
|---|---|---|
| `hyperframes` | CLI | 所有人 |
| `@hyperframes/core` | 型別、解析、變數驗證、GSAP adapter、編譯器 | 自製工具 |
| `@hyperframes/lint` | 靜態規則 | 在自己的服務內做檢查 |
| `@hyperframes/sdk` | 開啟、查詢、修改、序列化 composition | 應用程式要改影片內容 |
| `@hyperframes/producer` | 完整算圖管線與 HTTP 服務 | Node.js 後端觸發算圖 |
| `@hyperframes/engine` | 逐格擷取 | 需要取代 Producer 的部分流程 |
| `@hyperframes/player` | `<hyperframes-player>` 網頁元件 | 網頁內播放而不輸出影片 |
| `@hyperframes/studio`、`studio-server` | 編輯器與其後端 | 內嵌編輯器 |
| `@hyperframes/parsers`、`shader-transitions`、`share`、`inspector` | 上述套件的零件 | 通常不直接安裝 |
| `@hyperframes/aws-lambda`、`gcp-cloud-run` | 分散式算圖 | 自管雲端 |

### 5.4 逐格算圖與錄影的差別

| 面向 | 螢幕錄影 | HyperFrames |
|---|---|---|
| 時間來源 | 真實時鐘 | 格數 ÷ fps |
| 機器變慢時 | 掉格 | 只是算比較久 |
| 能否只算中間一段 | 要從頭播放 | 可以，`--start`、`--end` |
| 能否平行 | 困難 | 可以，多個 worker 各算一段 |

第 `n` 格的時間是 `n / fps`。30 fps、12 秒的影片有 360 格，最後一格的時間是 11.967 秒，**不是** 12 秒。因此結尾狀態若剛好落在第 12 秒，永遠不會被算進去；請讓它稍早完成。

### 5.5 確定性從哪裡來

- 所有動畫由執行期定位，不自行播放。
- 算圖時會以虛擬時鐘取代 `Date`、`performance.now()` 與 `requestAnimationFrame`，並為 `Math.random()` 固定種子。
- 影片素材先由 FFmpeg 抽成一格格圖片，再依時間換上，不靠瀏覽器即時解碼。
- 頁面載入、字型與媒體就緒後才開始擷取。

虛擬時鐘是**安全網，不是許可**。`lint` 仍會把 `Date.now()`、`Math.random()`、`requestAnimationFrame` 視為錯誤，因為預覽時並沒有這層保護，會造成「預覽與成品不同」。

**實測結果**（同一容器、同一專案、連續兩次）：

| 項目 | 第一次 | 第二次 |
|---|---|---|
| 檔案 MD5 | 相同 | 相同 |
| 解碼後的畫面雜湊 | 相同 | 相同 |

自己重現一次：

```bash
npx hyperframes render -o a.mp4 && npx hyperframes render -o b.mp4
ffmpeg -v error -i a.mp4 -f md5 -   # 比對解碼後的畫面，不受檔案中繼資料影響
ffmpeg -v error -i b.mp4 -f md5 -
```

### 5.6 可重現的三個等級

| 等級 | 做法 | 能期待什麼 |
|---|---|---|
| 同一台機器 | 鎖定 CLI 版本 | 重算結果相同 |
| 團隊與 CI 之間 | `render --docker` 或自建映像檔 | Chrome、字型、FFmpeg 一致 |
| 跨架構或跨驅動程式 | 上述加上 `--no-browser-gpu` | 差異大幅減少，但不應承諾逐位元相同（推測） |

### 5.7 兩種擷取路徑

| 路徑 | 使用時機 | 特性 |
|---|---|---|
| BeginFrame | Linux 搭配 `chrome-headless-shell`，且沒有放大輸出 | 較快 |
| 逐格截圖 | macOS、Windows 預設、低記憶體模式、放大輸出、偵測失敗時 | 較慢但相容性好 |

算圖摘要會印出實際使用的路徑。本手冊的測試環境（WSL 上的 Podman）就落在 `screenshot capture · software gpu`。同一支影片在別台機器較快，不代表你的專案有問題，先比這一行。

### 5.8 fps、解析度與長度

| 設定 | 寫在哪裡 | 優先順序 | 注意 |
|---|---|---|---|
| 長度 | 根節點 `data-duration` | 唯一來源；腳本與變數改不了 | 超出的內容會被切掉 |
| fps | 根節點 `data-fps` 或 `--fps` | 旗標優先；都沒有時為 30 | 接受 1–240 或 `30000/1001` |
| 畫布 | `data-width`、`data-height` | 決定版面座標 | 一開始就選對，事後改等於重新排版 |
| 輸出解析度 | `--resolution` | 用裝置像素比放大 | 長寬比必須相同，不能與 HDR 併用 |

本手冊初版建議用 `tl.set({}, {}, 總秒數)` 撐開長度，**這個做法已不需要**。直接寫 `data-duration` 即可。

### 5.9 瀏覽器在算圖中的角色

算圖時由 Puppeteer 透過 Chrome DevTools Protocol 控制 Chrome。你平常不需要碰這一層，但要知道三件事：

| 主題 | 行為 | 怎麼調整 |
|---|---|---|
| 瀏覽器來源 | 優先使用 CLI 下載的 `chrome-headless-shell` | `browser ensure`、`browser path`、`browser clear` |
| GPU | 自動偵測，沒有就改用軟體算圖 | `--no-browser-gpu` 強制軟體，結果較一致 |
| 沙箱 | macOS、Windows、Linux 一般使用者會啟用；root、容器與雲端函式內不啟用 | `HYPERFRAMES_CHROME_SANDBOX=1` 要求一定要有 |

CLI 只把必要的環境變數交給 Chrome，雲端憑證與 API 金鑰不會傳進頁面。即使如此，仍不要用持有正式憑證的帳號算不受信任的專案。

### 5.10 架構決策規則

| 規則 | 範例 | 驗證 | 人工審查重點 |
|---|---|---|---|
| 先用 CLI，不夠再往下層走 | CI 用 `hyperframes render`；後端 API 才用 Producer | 檢查程式是否重寫了 CLI 已有的功能 | 使用 Engine 的理由是否成立 |
| 內容與資料分離 | 文案放變數，不在腳本內組字串 | `render --strict-variables` 能抓到拼錯的鍵 | 變數名稱看得出用途 |
| 素材必須在專案內 | `assets/logo.svg`，不引用 `../shared` | 用無網路容器算圖仍成功（[18.2 節](#182-以最小權限執行)） | 素材授權是否留存 |
| 版本要鎖定 | `"hyperframes": "0.10.60"` | `npx hyperframes --version` 與 lockfile 一致 | 升版是否有比對紀錄 |

### 5.11 審查與驗證清單：架構與算圖

| 檢查項目 | 怎麼驗證 |
|---|---|
| 重算結果一致 | 連算兩次，比對 `ffmpeg -f md5` 的輸出 |
| 根節點有明確長度 | `lint` 沒有 `root_composition_missing_duration_source` |
| 結尾畫面真的看得到 | `npx hyperframes snapshot --at 11.9`（換成結尾前 0.1 秒） |
| 知道自己走哪條擷取路徑 | 保存算圖摘要的那一行 |
| 沒有依賴不必要的底層套件 | `npm ls` 的 `@hyperframes` 項目都說得出用途 |

---

## 第 6 章 Composition 結構

> **本章結論**：把 composition 當成「一個會被隨機跳轉時間的網頁」來寫。凡是需要「先播過前面」才會正確的寫法，都會在算圖時出錯。

### 6.1 HTML、CSS、JavaScript 各自的角色

| 技術 | 該做的事 | 不該做的事 |
|---|---|---|
| HTML | 內容、時間屬性、素材引用 | 用腳本動態產生要計時的元素 |
| CSS | 版面、字型、顏色、靜態樣式 | `transition`（不能定位，`css_transition_used`） |
| JavaScript | 建立暫停的 timeline 並註冊 | 計時器、網路請求、播放媒體 |

### 6.2 頁面就緒的順序

```mermaid
flowchart LR
    A["載入 HTML"] --> B["內嵌子 composition"] --> C["套用變數"] --> D["字型與媒體就緒"] --> E["建立 timeline"] --> F["註冊"] --> G["開始擷取"]
```

最常見的錯誤是**先註冊、後建立**。需要等字型量測文字時，整段都要放在等待之後，註冊放最後一行：

```html
<script>
  document.fonts.ready.then(() => {
    const { fontSize } = window.__hyperframes.fitTextFontSize("很長的標題文字", {
      fontFamily: "Noto Sans TC", fontWeight: 700, maxWidth: 1000,
    });
    const title = document.querySelector("#title");
    title.style.fontSize = `${fontSize}px`;
    const tl = gsap.timeline({ paused: true });
    tl.fromTo(title, { opacity: 0 }, { opacity: 1, duration: 0.4 }, 0);
    window.__timelines["main"] = tl; // 一定要放最後
  });
</script>
```

沒有任何 timeline 的 composition（純 CSS 動畫、靜態卡片、canvas），請在根節點加 `data-no-timeline`；否則每次算圖會白等 45 秒。`lint` 會以 `missing_data_no_timeline` 提醒。

### 6.3 Canvas、SVG 與 WebGL

程式化繪圖不要自己跑迴圈，改聽 `hf-seek` 事件：

```html
<canvas id="c" class="clip" data-start="0" data-duration="4" width="640" height="360"></canvas>
<script>
  const ctx = document.getElementById("c").getContext("2d");
  function renderAt(t) {
    // 畫面只由 t 決定：先清空，再依時間重畫
    ctx.clearRect(0, 0, 640, 360);
    ctx.fillStyle = "#38bdf8";
    ctx.fillRect(20 + 120 * t, 140, 80, 80);
  }
  window.addEventListener("hf-seek", (e) => renderAt(e.detail.time));
  renderAt(0);
</script>
```

若繪圖需要等待（GPU 提交、圖片解碼），在事件處理函式內**同步**呼叫 `e.detail.waitUntil(promise)`，擷取會等它完成。

### 6.4 媒體與字型的載入規則

| 規則 | 正例 | 反例 | 驗證 |
|---|---|---|---|
| 素材用專案根目錄起算的相對路徑 | `src="assets/logo.svg"` | `src="/logo.svg"`、`src="../logo.svg"` | `lint`：`missing_local_asset`、`invalid_parent_traversal_in_asset_path` |
| 子 composition 內也從根目錄算 | `assets/a.png` | `../assets/a.png` | 同上 |
| 非內建字型要宣告檔案 | `@font-face { src: url("assets/fonts/x.woff2") }` | 只寫 `font-family: "公司字型"` | `font_family_without_font_face` |
| 不內嵌大型 base64 音訊 | `src="assets/voice.wav"` | `src="data:audio/wav;base64,…"` | `base64_media_prohibited` |
| 不替媒體加 `crossorigin` | — | `<video crossorigin>` | `media_crossorigin_breaks_preview` |

### 6.5 專案目錄

```text
release-note/
├── index.html            主檔：變數、場景排列、根 timeline
├── index.motion.json     動作斷言，check 會自動讀取
├── compositions/         場景檔，每檔一個 <template>
├── assets/
│   ├── fonts/            自帶字型
│   └── vendor/           GSAP 等函式庫
├── rows.json             批次資料
├── hyperframes.json      registry 位置與安裝路徑
├── package.json          固定 CLI 版本的腳本
├── AGENTS.md、CLAUDE.md  給 Agent 的說明
├── REVIEW.md             審查紀錄（建議）
├── renders/              預設輸出位置，不進版控
└── .hyperframes/         檢查報告、截圖、備份，不進版控
```

`init` 不會產生 `.gitignore`（實測），請自行建立：

```text
node_modules/
renders/
out/
.hyperframes/
.media/*.lock
.env
```

`hyperframes.json` 只管 registry 與安裝路徑，刪掉會回到預設值：

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": { "blocks": "compositions", "components": "compositions/components", "assets": "assets" },
  "media": { "autoProxy": true }
}
```

### 6.6 根節點屬性

| 屬性 | 必要 | 說明 | 範例 |
|---|---|---|---|
| `data-composition-id` | 是 | 與 `window.__timelines` 的鍵完全相同，含大小寫 | `main` |
| `data-start` | 是 | 根節點固定為 `0` | `0` |
| `data-duration` | 建議必寫 | 影片長度，變數與腳本無法改變 | `12` |
| `data-width`、`data-height` | 是 | 畫布像素 | `1280`、`720` |
| `data-fps` | 否 | 未寫時 30 | `30` |
| `data-no-timeline` | 視情況 | 沒有任何 timeline 時要加 | — |
| `data-motion-blur` | 否 | `on` 開啟動態模糊 | `on` |

### 6.7 計時元素屬性

| 屬性 | 說明 | 範例 |
|---|---|---|
| `id` | 穩定且唯一；`<audio>` 沒有 `id` 會被排除在混音外 | `changes-title` |
| `class="clip"` | 計時元素的慣例；缺少時 `lint` 警告 | — |
| `data-start` | 秒數，或相對寫法 `intro`、`intro + 0.5`、`intro - 0.5`（空白必要） | `4` |
| `data-duration` | 顯示區間是 `[start, start + duration)`，**不含**結尾那一刻 | `5` |
| `data-track-index` | **只是編輯器的軌道**，不影響疊放、排程或音訊 | `0` |
| `data-track-kind` | `graphics` 或 `captions` | `graphics` |
| `data-hidden` | 在預覽與成品中隱藏 | — |

兩個常被誤解的地方：

- **疊放順序由 CSS `z-index` 決定。** 初版手冊說軌道編號代表圖層，這是錯的。負的 `z-index` 還可能跑到背景後面，父層需要 `isolation: isolate`。
- **相對時間打錯字會靜默變成 0。** 使用相對寫法後，一定要執行 `npx hyperframes timeline` 確認實際秒數。

### 6.8 場景與巢狀 composition

| 規則 | 正例 | 反例與後果 | 驗證 |
|---|---|---|---|
| 三個名稱一致 | 掛載點、場景根節點、timeline 鍵都叫 `intro` | 不一致時每個場景白等 45 秒，然後畫面靜止 | `timeline_id_mismatch` |
| 內容放在 `<template>` 內 | 見 [3.5 節](#35-撰寫三個場景) | 外面的樣式與腳本被丟棄 | `subcomposition_style_outside_template` |
| 場景根節點用 `#root` 與 `inset: 0` | `#root { position: absolute; inset: 0 }` | 寫死尺寸，換畫布就破版 | `subcomposition_root_styled_by_class` |
| 元素 ID 加場景前綴 | `intro-title` | 兩個場景都叫 `title`，選擇器互相干擾 | 人工審查 |
| 不把場景 timeline 加進根 timeline | 各自註冊 | `master.add(intro)` 會被定位兩次 | 人工審查 |
| 主檔不用 `<template>` | 只有場景檔使用 | 主檔包起來就不會播放 | `standalone_composition_wrapped_in_template` |

何時該拆場景：畫面超過三段、同一段會重複使用，或多人同時編輯。單一畫面的短片不需要拆。

### 6.9 刻意違反版面檢查時的標記

`check` 量測的是實際方框，`overflow: hidden` 不會讓它閉嘴。確定是設計意圖時，用範圍最小的標記：

| 標記 | 用在 | 是否影響子元素 |
|---|---|---|
| `data-layout-allow-overflow` | 刻意從畫面外進場 | 是 |
| `data-layout-allow-overlap` | 刻意疊字 | 否，只對該文字 |
| `data-layout-allow-occlusion` | 文字刻意被前景遮住 | 是 |
| `data-layout-allow-safe-zone` | 直式影片中刻意超出平台安全區 | — |
| `data-layout-ignore` | 純裝飾、不需檢查 | 是 |

**審查重點**：Pull Request 若新增這類標記，要求作者說明原因。最常見的濫用是在整個場景外層加 `data-layout-ignore` 讓檢查變綠。

### 6.10 審查與驗證清單：Composition 結構

| 檢查項目 | 怎麼驗證 |
|---|---|
| 結構規則全數通過 | `npx hyperframes lint --json`，`errorCount` 與 `warningCount` 都是 0 |
| 場景時間符合規格 | `npx hyperframes timeline` 與規格表逐列對照 |
| timeline 在最後才註冊 | 沒有 `gsap_timeline_registered_before_async_build` |
| 倒帶後畫面仍正確 | 在編輯器從結尾往回拖曳 |
| 斷網仍能算圖 | 以 `--network none` 的容器執行（[18.2 節](#182-以最小權限執行)） |
| 版面豁免標記都有理由 | 搜尋 `data-layout-`，逐一對照審查紀錄 |

---

## 第 7 章 動畫

> **本章結論**：預設用 GSAP。其他執行期只要能被定位到任意時間，結果一樣可靠；本章的四種寫法算出的畫面，在實測中逐位元相同。

「Adapter」是執行期用來控制某種動畫技術的轉接器。一般使用者不需要自己寫，只要依各技術的規則把動畫交出來。

### 7.1 GSAP（預設選擇）

```html
<script src="assets/vendor/gsap.min.js"></script>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#b", { x: 0 }, { x: 480, duration: 4, ease: "none" }, 0);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
```

| 規則 | 正例 | 反例 | 驗證代碼 |
|---|---|---|---|
| 用 `fromTo()` 寫明起點與終點 | `fromTo(el, {x: 0}, {x: 100})` | `from(el, {x: 100})`，倒帶後可能漂移 | 倒帶截圖 |
| 位置用絕對秒數 | `tl.to(el, {…}, 2.4)` | 全部靠 `"+=0.5"` 串接 | 人工審查 |
| 動 `transform`，不動版面屬性 | `x`、`y`、`scale` | `left`、`top`、`width` | `gsap_non_transform_motion` |
| 起始位移寫在 tween 裡 | `fromTo(el, {x: 50}, …)` | CSS 先寫 `transform` | `gsap_css_transform_conflict` |
| 重複次數有限 | `repeat: 3` | `repeat: -1` | `gsap_infinite_repeat`（警告） |
| 不動 `.clip` 本身的顯示狀態 | 動它的子元素，或只動 `opacity` | 對 `.clip` 用 `autoAlpha`、`visibility` | `gsap_animates_clip_element` |

`fromTo()` 還有一個陷阱：起始狀態預設從第 0 秒就生效。進場動畫剛好需要這個行為，但若是「後面才出現的白色閃光」，它會從一開始就蓋住畫面。這時加上 `immediateRender: false`，並用截圖確認。

### 7.2 CSS 動畫

```html
<style>
  @keyframes slide { from { transform: translateX(0) } to { transform: translateX(480px) } }
  #b { animation: slide 4s linear both; }
</style>
```

執行期會自動找到 `@keyframes`。要求：次數有限、`animation-fill-mode: both`、元素有 `data-start`，而且根節點加上 `data-no-timeline`（若整份沒有其他 timeline）。`transition` 不能定位，不要用來做影片動畫。

### 7.3 Web Animations API

```html
<script>
  const anim = document.getElementById("b").animate(
    [{ transform: "translateX(0)" }, { transform: "translateX(480px)" }],
    { duration: 4000, fill: "both", easing: "linear" },
  );
  anim.pause();
</script>
```

時間以文件時間計算，要延後開始請用 `delay`。

### 7.4 Anime.js

```html
<script src="assets/vendor/anime.umd.min.js"></script>
<script>
  const a = anime.animate("#b", { translateX: 480, duration: 4000, ease: "linear", autoplay: false });
  window.__hfAnime = window.__hfAnime || [];
  window.__hfAnime.push(a);
</script>
```

重點是 `autoplay: false` 與推入 `window.__hfAnime`。範例以 Anime.js 5.1.0 的 UMD 檔實測；官方文件以 v4 說明。

### 7.5 Lottie 與 dotLottie

```html
<script src="assets/vendor/lottie_light.min.js"></script>
<script>
  const player = lottie.loadAnimation({
    container: document.getElementById("l"),
    renderer: "svg", loop: false, autoplay: false,
    path: "assets/logo.json",
  });
  window.__hfLottie = window.__hfLottie || [];
  window.__hfLottie.push(player); // 是陣列，不是以名稱為鍵的物件
</script>
```

- 預設載入 `lottie_light`；下載或擷取來的 Lottie 檔**不要開啟 expressions**，它等同執行外來程式碼。
- dotLottie 需要把 ESM 與 WASM 放進專案，並先呼叫 `DotLottie.setWasmUrl()`，否則會去外部下載。

### 7.6 Three.js、TypeGPU 與其他 WebGL

```html
<script type="importmap">{ "imports": { "three": "./assets/vendor/three.module.js" } }</script>
<script type="module">
  import * as THREE from "three";
  const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById("c"), preserveDrawingBuffer: true });
  renderer.setSize(640, 360, false);
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(45, 640 / 360, 0.1, 100);
  camera.position.z = 5;
  const box = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshBasicMaterial({ color: 0x38bdf8 }));
  scene.add(box);
  function renderAt(t) {
    box.position.x = -2 + t; // 直接由時間算出位置，不累加
    box.rotation.y = t;
    renderer.render(scene, camera);
  }
  window.addEventListener("hf-seek", (e) => renderAt(e.detail.time));
  renderAt(0);
</script>
```

- 根節點必須有 `data-duration`，因為沒有 timeline 可以推算長度。
- 重型初始化請註冊 `window.__hf.buildReady["名稱"] = promise`，讓算圖等待。
- 無 GPU 的環境會改用軟體算圖，結果可用但很慢，先估時間。

### 7.7 地圖與資料視覺化

執行期原始碼內含 D3、Google Maps、Leaflet、Mapbox、MapLibre 的轉接器。實務上仍建議：圖表用 GSAP 的 `onUpdate` 驅動數值，不用圖表庫自己的過場；真實地點使用事先烘焙好的圖磚影像，避免算圖時連網。

### 7.8 執行期選型總表

| 需求 | 建議 | 註冊方式 | 根節點要不要 `data-no-timeline` |
|---|---|---|---|
| 一般進退場、編排 | GSAP | `window.__timelines[id]` | 不要 |
| 簡單裝飾循環 | CSS `@keyframes` | 自動 | 只有它時要 |
| 已有原生關鍵影格程式 | WAAPI | 自動 | 只有它時要 |
| 設計師交付 After Effects 動畫 | Lottie | `window.__hfLottie.push()` | 只有它時要 |
| 既有 Anime.js 程式 | Anime.js | `window.__hfAnime.push()` | 只有它時要 |
| 3D、粒子、生成藝術 | Three.js／canvas | 監聽 `hf-seek` | 只有它時要 |

**實測**：以 CSS、WAAPI、Anime.js、canvas 分別實作「4 秒移動 480 px」，在第 0、1、3 秒截圖，四組 PNG 的雜湊完全相同。這代表選型應看維護成本，不必擔心準確度。

### 7.9 編排實戰：交錯進場與退場

需求：三張卡片每隔 0.3 秒進場，停留後在第 5 秒前一起退場。

```html
<div id="cards">
  <div class="card">擷取</div><div class="card">轉換</div><div class="card">發布</div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  const cards = gsap.utils.toArray("#cards .card");
  cards.forEach((card, i) => {
    tl.fromTo(card, { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 0.4, ease: "power3.out" }, 0.2 + i * 0.3);
  });
  // 退場在 4.8 秒完成：第 5 秒那一刻不會被算進去
  tl.to(cards, { opacity: 0, duration: 0.3, ease: "power2.in" }, 4.5);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
```

| 設計選擇 | 理由 | 審查時看什麼 |
|---|---|---|
| `#cards` 只當排版容器，不加 `clip` 與時間屬性 | 主檔的計時元素若再包子元素，`lint` 會警告 `nested_structure_needs_subcomposition` | 有時間屬性的元素是否塞滿巢狀內容 |
| 用秒數算出位置 | 改一張卡片不會牽動其他卡片 | 是否混用 `"<"`、`"+=0.5"` |
| 退場提早 0.2 秒結束 | 避免最後一格還殘留 | 截圖 4.9 秒確認已淡出 |
| 只用位移與透明度 | 不觸發版面重排 | 沒有 `gsap_non_transform_motion` |

這段範例的 `check --strict` 回傳 0，但報告有一則 `first_frame_empty`：第 0 格是空的（實測）。若影片會放在社群平台，請讓標題從第 0 格就存在。

檢查動作軌跡時，可以輸出殘影圖：

```bash
npx hyperframes keyframes --selector ".card" --shot motion.png --samples 9
```

用迴圈產生的動畫，`keyframes` 的文字清單可能顯示 `no keyframes found`（實測），但殘影圖仍會正確輸出，請以圖為準。

### 7.10 動態模糊與進階效果

| 效果 | 開啟方式 | 限制 |
|---|---|---|
| 動態模糊 | 根節點 `data-motion-blur="on"`；用 `data-motion-blur-shutter` 調強度（預設 240 度） | HDR 算圖時不作用；`--page-motion-blur off` 可在不改原始碼下關閉 |
| HTML 畫進 WebGL | 安裝現成區塊，例如 `npx hyperframes add vfx-iphone-device` | 依賴 Chrome 實驗性 API，先確認算圖環境支援 |
| 著色器轉場 | registry 的轉場區塊 | 輸出 WebM、MOV 時走較慢的路徑 |
| 路徑追蹤 3D | `path-traced-3d` 範本 | 算圖時間長，先算草稿估時 |

開了動態模糊卻看不出效果時，執行 `check`：`motion_blur_no_movers` 表示沒有元素移動得夠快；若動作寫在 `onUpdate` 裡，還要加上 `data-motion-blur-events="on"`。

### 7.11 善用 registry

官方 registry 在 v0.10.60 有 461 個項目（239 個 component、213 個 block、9 個範本）。先找再做：

```bash
npx hyperframes catalog --query "lower third" --json
npx hyperframes add data-chart --no-clipboard --json
```

`add` 會寫入 `compositions/data-chart.html` 並印出掛載片段，**不會**自動放進主檔。block 自帶示範資料，使用前一定要換成自己的內容。

registry 項目是會在瀏覽器執行的程式碼，請比照第三方套件審查：看過原始碼、確認沒有外部連線，再合併。

### 7.12 審查與驗證清單：動畫

| 檢查項目 | 怎麼驗證 |
|---|---|
| 每個動畫都已交給執行期 | 對動作前、中、後各截一張圖，三張必須不同 |
| 沒有累加式動畫 | 搜尋 `+=`，確認不在逐格函式內 |
| 同一屬性只有一個控制者 | 沒有 `overlapping_gsap_tweens`；人工確認沒有 CSS 與 GSAP 同控 |
| 退場在片段結束前完成 | 對片段結尾前 0.1 秒截圖 |
| 示範資料已全部替換 | 搜尋 block 原本的示範文字 |

---

## 第 8 章 變數與資料驅動影片

> **本章結論**：會變的內容宣告成變數，不會變的寫死。批次產出一律加 `--strict-variables`，並且每種變數組合至少看一次畫面，因為「執行成功」不等於「內容正確」。

### 8.1 宣告變數

變數寫在主檔 `<html>` 的 `data-composition-variables`，內容是 JSON 陣列：

```html
<html lang="zh-Hant" data-composition-variables='[
  {"id":"version","type":"string","label":"版本號","default":"v2.4.0"},
  {"id":"accent","type":"color","label":"強調色","default":"#34d399"},
  {"id":"channel","type":"enum","label":"發布管道","default":"正式版",
   "options":[{"value":"正式版","label":"正式版"},{"value":"測試版","label":"測試版"}]}
]'>
```

| 鍵 | 必要 | 說明 |
|---|---|---|
| `id` | 是 | 程式與指令使用的名稱。寫成 `name` 會被 `lint` 判為錯誤（初版手冊的錯誤之一） |
| `type` | 是 | `string`、`number`、`color`、`boolean`、`enum`、`font`、`image` 七種 |
| `label` | 是 | 編輯器顯示的名稱 |
| `default` | 是 | 沒有傳值時使用；預覽也用它 |

### 8.2 在畫面上使用變數

| 用途 | 寫法 | 說明 |
|---|---|---|
| 顯示文字 | `<span data-var-text="version">v2.4.0</span>` | 標籤內保留預設文字，關掉腳本也讀得懂 |
| 樣式 | `background: var(--accent)` | 變數自動成為 CSS 自訂屬性 |
| 邏輯判斷 | `window.__hyperframes.getVariables()` | 只在需要運算時使用，先讀 [8.3 節](#83-變數的作用範圍) |

把外部資料放進畫面時，用 `data-var-text` 或 `textContent`，不要用 `innerHTML`。資料列若來自使用者輸入，`innerHTML` 等於讓對方在你的算圖環境執行腳本。

### 8.3 變數的作用範圍

| 讀取方式 | 在主檔 | 在場景檔 |
|---|---|---|
| `data-var-text="channel"` | 讀得到 | 讀得到；場景沒有同名變數時改用主檔的值 |
| `var(--accent)` | 讀得到 | 讀得到，由上層繼承 |
| `getVariables()` | 讀得到 | **只看得到該場景自己的變數**，讀主檔變數會是 `undefined` |

要讓場景腳本讀到主檔的值，有兩個做法：

1. 只是顯示文字，改用 `data-var-text`（建議）。
2. 需要運算時，在場景檔宣告自己的變數，並由掛載點傳入：

```html
<div id="chart" class="clip" data-composition-id="chart"
     data-composition-src="compositions/chart.html"
     data-start="0" data-duration="4"
     data-variable-values='{"region":"北區"}'></div>
```

**反例與後果**：在場景內寫 `getVariables().channel === "測試版"`，條件永遠不成立，畫面固定走預設分支，而所有檢查都會通過。完整經過見 [4.5 節](#45-一個通過所有檢查卻仍然錯誤的案例)。

### 8.4 變數改不了什麼

- **影片長度。** 根節點的 `data-duration` 在編譯時就固定，腳本改不動。需要 15 秒與 30 秒兩種版本時，請做兩個主檔，共用場景檔。
- **畫布尺寸。** 橫式與直式的版面邏輯不同，應各做一個主檔，用 `render -c` 指定。

### 8.5 單次與批次覆寫

```bash
# 單次：值少時直接寫；值多或含引號時用檔案
npx hyperframes render --variables '{"version":"v2.5.0"}' --strict-variables -o out/v2.5.0.mp4
npx hyperframes render --variables-file vars.json --strict-variables -o out/v2.5.0.mp4

# 批次：一列一支影片
npx hyperframes render --batch rows.json --strict-variables --json -o "out/{version}.mp4"
```

| 旗標 | 作用 | 建議 |
|---|---|---|
| `--strict-variables` | 未宣告的鍵或型別不符就失敗 | 自動化一律加上 |
| `--batch-concurrency` | 同時算幾列，預設 1 | 單列已會平行，先不要調 |
| `--batch-fail-fast` | 第一列失敗後不再啟動新的 | 模板剛改過時使用 |
| `--json` | 最後輸出一份 JSON 結果 | CI 使用，檢查 `failed` 是否為 0 |

PowerShell 會改寫 JSON 字串裡的引號，請改用 `--variables-file`。

### 8.6 送進佇列前先驗證資料

批次有上千列時，不要等到算圖才發現資料錯誤。下面的程式只比對宣告與資料，不開瀏覽器：

```javascript
// 用途：送進算圖佇列前，先驗證變數列是否符合 composition 的宣告
import { readFile } from "node:fs/promises";
import { formatVariableValidationIssue, validateVariables } from "@hyperframes/core";
import { parseHTML } from "linkedom";

const [htmlFile, rowsFile] = process.argv.slice(2);
const { document } = parseHTML(await readFile(htmlFile, "utf8"));
const declarations = JSON.parse(
  document.documentElement.getAttribute("data-composition-variables") ?? "[]",
);
const rows = JSON.parse(await readFile(rowsFile, "utf8"));

let bad = 0;
rows.forEach((values, index) => {
  for (const issue of validateVariables(values, declarations)) {
    bad += 1;
    console.log(`row ${index}: ${formatVariableValidationIssue(issue)}`);
  }
});
console.log(`rows=${rows.length} issues=${bad}`);
process.exit(bad > 0 ? 1 : 0);
```

```bash
npm install @hyperframes/core@0.10.60 linkedom
node check-variables.mjs index.html rows.json
# rows=2 issues=0
```

把鍵名故意打成 `titel`、把發布管道填成不存在的選項，程式會逐列指出問題並回傳 1（實測）。

### 8.7 實測過的批次陷阱

| 陷阱 | 發生什麼事 | 避免方法 |
|---|---|---|
| 為了取檔名而在資料列多放 `name` | 開了 `--strict-variables` 後整批中止 | 輸出樣板直接用已宣告的變數，如 `{version}` |
| 沒清掉上一輪輸出 | 批次失敗，但驗收腳本驗到舊檔而通過 | 每輪輸出到新目錄，或開始前清空自己的輸出目錄 |
| 只看 `completed` 數字 | 變數沒有真的影響畫面 | 對每種變數組合截圖比對 |

### 8.8 審查與驗證清單：變數與批次

| 檢查項目 | 怎麼驗證 |
|---|---|
| 資料列符合宣告 | `check-variables.mjs` 回傳 0 |
| 打錯鍵名會失敗 | 故意傳 `{"titel":"x"}`，確認 `render --strict-variables` 回傳非 0 |
| 每種組合的畫面正確 | 用 `ffmpeg -ss` 取出該變數所在的畫面，附進審查紀錄 |
| 長文字不破版 | 用最長的真實資料跑一次 `check` |
| 沒有未轉義的外部資料 | 搜尋 `innerHTML`、`insertAdjacentHTML` |

---

## 第 9 章 影音素材、語音與字幕

> **本章結論**：媒體的播放、定位與混音全部交給框架，你只宣告時間與音量。中文影片要特別注意三件事：自帶字型、語音辨識要指定 `--language zh`、字幕由人校對。

### 9.1 影片素材

```html
<div id="demo-frame">
  <video id="demo" class="clip" src="assets/demo.mp4" muted playsinline
         data-start="2" data-duration="6" data-media-start="10"></video>
</div>
```

上例在影片第 2 秒開始，播放素材的第 10–16 秒。

| 規則 | 正例 | 反例與後果 | 驗證 |
|---|---|---|---|
| 明確宣告聲音 | 不要聲音寫 `muted`；要聲音寫 `data-has-audio="true"` | 兩者都沒寫：`video_missing_muted`；兩者都寫：`video_muted_with_declared_audio` | `lint` |
| 不自行播放 | 只用時間屬性 | 呼叫 `play()` 或改 `currentTime`：`imperative_media_control` | `lint` |
| 縮放動畫寫在外層 | 動 `#demo-frame` | 直接改 `<video>` 的寬高，每格都重排 | 人工審查 |
| 一定要有 `id` | `id="demo"` | `media_missing_id` | `lint` |
| 素材在專案內 | `assets/demo.mp4` | 外部網址在算圖當下可能失效 | 斷網算圖 |

HEVC、ProRes 等瀏覽器無法播放的編碼，預覽時會自動建立替代檔，算圖仍使用原檔。預覽全黑時，先看 [22.3 節](#223-畫面素材與媒體)。

### 9.2 變速與剪輯

| 需求 | 屬性 | 範例 |
|---|---|---|
| 固定倍速 | `data-playback-rate`，0.1–10 | `data-playback-rate="1.5"` |
| 忽快忽慢 | `data-automation` 的 `rate` 軌 | 見下方 |
| 裁切素材開頭 | `data-media-start` | `data-media-start="10"` |

```html
<video id="run" class="clip" src="assets/run.mp4" muted playsinline
       data-start="0" data-duration="4"
       data-automation='{"version":1,"lanes":[{"target":"rate","points":[{"t":0,"v":1},{"t":2,"v":4},{"t":4,"v":0.5}]}]}'></video>
```

`t` 從片段開頭起算，`v` 是倍速。算圖後要確認素材長度夠用：上例會消耗超過 4 秒的素材。

### 9.3 音訊與混音

| 屬性 | 作用 | 範例 |
|---|---|---|
| `data-volume` | 音量倍率，0–3.98（約 +12 dB） | `0.5` |
| `data-fade-in`、`data-fade-out` | 淡入、淡出秒數 | `0.5` |
| `data-automation` | 音量曲線，會**乘上** `data-volume` | 見下方 |

「旁白出現時壓低配樂」的完整範例：

```html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="UTF-8" />
    <title>旁白與配樂</title>
    <style>
      body { margin: 0; background: #0f172a; }
      #root { position: relative; width: 640px; height: 360px; }
      #label { color: #f8fafc; font: 700 48px Inter; position: absolute; left: 40px; top: 140px; margin: 0; }
    </style>
  </head>
  <body>
    <div id="root" data-composition-id="main" data-start="0" data-duration="8" data-width="640" data-height="360" data-no-timeline>
      <h1 id="label" class="clip" data-start="0" data-duration="8">Audio mix</h1>
      <audio id="voice" src="assets/voice.wav" data-start="2" data-duration="4" data-volume="1"></audio>
      <audio id="bgm" src="assets/bgm.wav" data-start="0" data-duration="8" data-volume="0.5" data-fade-in="0.5" data-fade-out="1"
        data-automation="{&quot;version&quot;:1,&quot;lanes&quot;:[{&quot;target&quot;:&quot;volume&quot;,&quot;points&quot;:[{&quot;t&quot;:0,&quot;v&quot;:1},{&quot;t&quot;:1.7,&quot;v&quot;:1},{&quot;t&quot;:2,&quot;v&quot;:0.25},{&quot;t&quot;:6,&quot;v&quot;:0.25},{&quot;t&quot;:6.4,&quot;v&quot;:1}]}]}"></audio>
    </div>
  </body>
</html>
```

配樂在第 1.7–2 秒降到四分之一，旁白結束後 0.4 秒恢復。實測平均音量由 −27.5 dB 降到 −39.4 dB，再回到 −27.7 dB，降幅 12 dB，與設定的 0.25 倍相符。

**自己驗證**（量測第 3–5 秒）：

```bash
ffmpeg -hide_banner -ss 3 -t 2 -i out/audio.mp4 -af volumedetect -f null - 2>&1 | grep mean_volume
```

- 音量曲線在 `t:0` 一定要有一個點，否則開頭的值取決於第一個點。
- 所有音軌直接相加，不會自動避免爆音。官方建議成品峰值低於 −1 dBTP。
- 使用現成音樂要保存授權證明，檔案放得進專案不代表有權使用。

### 9.4 語音合成

| 方式 | 資料送去哪裡 | 適合 |
|---|---|---|
| `tts`（Kokoro-82M） | 本機執行，不外送 | 內部教材、草稿 |
| `media-use` 使用 HeyGen 語音 | 文字送到 HeyGen，會計費 | 對外品質要求較高時，須先通過資料外送審查 |
| 真人錄音 | 自行管理 | 正式對外影片 |

```bash
npx hyperframes tts --list
npx hyperframes tts --text-file script.txt --lang zh --voice zf_xiaobei --output assets/voice.wav
```

中文音色以 `z` 開頭，實際名稱請以 `--list` 為準。文件沒有標示台灣口音，正式使用前請讓母語者試聽（本手冊未實測語音品質）。首次執行會下載模型，離線環境要先備妥。

### 9.5 語音轉文字與字幕檔

```bash
# 中文一定要指定語言；預設模型 small.en 只懂英文
npx hyperframes transcribe assets/voice.wav --language zh --model medium --json

# 校對後匯出字幕檔；中文逐句字幕要保留原本的分句
npx hyperframes transcribe captions.json --to srt -o out/captions.srt --preserve-cues
```

`captions.json` 的格式：

```json
[
  { "text": "先看異動摘要", "start": 0.4, "end": 1.9 },
  { "text": "再確認審查紀錄", "start": 2.0, "end": 3.6 },
  { "text": "最後才核准發布", "start": 3.7, "end": 5.4 }
]
```

匯出結果（實測）：

```text
1
00:00:00,400 --> 00:00:01,900
先看異動摘要
```

### 9.6 把字幕畫在影片上

字幕獨立成一個場景檔，主檔只負責掛載：

```html
<div id="captions" class="clip" data-composition-id="captions"
     data-composition-src="compositions/captions.html"
     data-start="0" data-duration="6"
     data-track-kind="captions" data-track-index="1"
     data-width="1280" data-height="720"></div>
```

`compositions/captions.html`：

```html
<template>
  <div id="root" data-composition-id="captions" data-width="1280" data-height="720">
    <style>
      #root { position: absolute; inset: 0; font-family: "Noto Sans TC"; font-weight: 700; }
      .cue { position: absolute; left: 0; right: 0; bottom: 64px; margin: 0; text-align: center; font-size: 44px; opacity: 0; }
      .cue span { display: inline-block; background: #020617; color: #f8fafc; padding: 8px 24px; border-radius: 8px; }
    </style>
    <div id="cue-list"></div>
    <script>
      // 與逐字稿 captions.json 相同；重新辨識後要一起更新
      const cues = [
        { text: "先看異動摘要", start: 0.4, end: 1.9 },
        { text: "再確認審查紀錄", start: 2.0, end: 3.6 },
        { text: "最後才核准發布", start: 3.7, end: 5.4 },
      ];
      const list = document.getElementById("cue-list");
      const tl = gsap.timeline({ paused: true });
      cues.forEach((cue) => {
        const line = document.createElement("p");
        const label = document.createElement("span");
        line.className = "cue";
        label.textContent = cue.text; // 用 textContent，不用 innerHTML，避免逐字稿夾帶標記
        line.append(label);
        list.append(line);
        tl.set(line, { opacity: 1 }, cue.start);
        tl.set(line, { opacity: 0 }, cue.end);
      });
      window.__timelines = window.__timelines || {};
      window.__timelines["captions"] = tl;
    </script>
  </div>
</template>
```

這份範例通過 `check --strict`，並在第 1、2.8、4.5 秒截圖確認三句字幕依序出現（實測）。

| 字幕規則 | 建議值 | 驗證 |
|---|---|---|
| 每句停留夠久 | 至少 1 秒，並依字數增加 | `check` 的 `line_unread` 提醒，再由人實際念一次 |
| 最多兩行 | 超過就拆句 | 截圖 |
| 有底色或描邊 | 對比至少 4.5:1 | `check` 的對比檢查 |
| 避開平台介面 | 直式影片保留上下安全區 | `check --safe-zone reels` |
| 先剪輯再上字幕 | 剪輯會改變所有時間點 | 剪輯後重新產生逐字稿 |

### 9.7 去背與調色

```bash
npx hyperframes remove-background --info
npx hyperframes remove-background assets/speaker.mp4 -o assets/speaker.webm
npx hyperframes media-treatment --selector "#interview" \
  --grading '{"preset":"skin-soft","intensity":0.7}' --apply --dry-run --json
```

- 去背在本機執行，沒有 GPU 時很慢，先用 5 秒片段試做。審查時放大看髮絲與快速移動的手。
- 調色會寫入 `data-color-grading`。先加 `--dry-run` 看差異，確認後再拿掉；要復原用 `--clear`。
- 同一機位剪成多段時，把調色設定放在 `<hf-color-group>`，各片段用 `data-color-group` 指向它，改一次就全部更新。

以上三個指令只核對過官方文件與 `--help`，未實測輸出品質。

### 9.8 從網站擷取素材

```bash
npx hyperframes capture https://example.com -o capture/example --skip-vision
```

- `capture` 只接受公開網站，會拒絕私有位址。內部系統請用測試環境的截圖，並先遮蔽個人資料。
- `--skip-vision` 會略過 AI 圖片描述，避免把畫面送到外部模型。
- 擷取得到不代表可以使用，商標與圖片仍受著作權保護。

### 9.9 審查與驗證清單：影音與字幕

| 檢查項目 | 怎麼驗證 |
|---|---|
| 媒體規則全數通過 | `lint` 沒有 `media_`、`video_` 開頭的問題 |
| 聲音真的在成品裡 | `ffprobe` 看得到音軌，並從頭聽到尾 |
| 旁白清楚 | 用手機喇叭播放一次 |
| 沒有爆音 | `volumedetect` 的 `max_volume` 低於 −1 dB（近似檢查，非 true peak） |
| 字幕與語音一致 | 母語者逐句校對，專有名詞與數字列為必查 |
| 素材授權齊全 | 每個檔案都查得到來源、授權與到期日 |

---

## 第 10 章 輸出格式與編碼

> **本章結論**：一般交付用 MP4 加 `--quality high`；需要透明背景才用 WebM 或 MOV。不論選哪一種，都要用 `ffprobe` 驗收實際檔案，不能只相信旗標。

### 10.1 選擇輸出格式

| 格式 | 用途 | 透明 | 注意 |
|---|---|---|---|
| `mp4`（預設） | 網站、社群、簡報 | 否 | H.264，相容性最好 |
| `webm` | 網頁疊加動畫 | 是，VP9 | 編碼較慢；Safari 支援度要實測 |
| `mov` | 交給剪輯軟體 | 是，ProRes 4444 | 檔案很大 |
| `gif` | Pull Request、文件 | — | 建議 `--fps 15` 並縮短長度 |
| `png-sequence` | 特效軟體逐格處理 | 是 | 輸出為資料夾 |
| `hls` | 網站串流 | 否 | 輸出播放清單與分段檔 |

同一支短片實測：MP4 7.9 KB、MOV 662 KB，差距約 80 倍。內容不同比例會變，但「MOV 只用來交換、不用來發布」這個原則不變。

```bash
npx hyperframes render --format webm -o out/overlay.webm
npx hyperframes render --format mov --prores-profile 4444 -o out/overlay.mov
npx hyperframes render --format gif --fps 15 -o out/demo.gif
npx hyperframes render --format hls --hls-segment-seconds 4 -o out/stream/
```

透明輸出的前提是 `body` 與根節點**都沒有**背景色。驗證方式：

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt:stream_tags=alpha_mode out/overlay.webm
```

看到 `alpha_mode=1` 才算透明。

### 10.2 畫質等級

| `--quality` | 用在 | 說明 |
|---|---|---|
| `draft` | 反覆修改 | 編碼快，細節較差 |
| `looks` | 內部審查 | **預設值**，CRF 16 |
| `standard` | 沿用的舊名稱 | CRF 18，壓縮得比 `looks` 多一點；雲端指令以它為預設 |
| `high`（同 `delivery`） | 對外交付 | 檔案較大 |

貫穿範例（12 秒、720p）三個等級分別是 249 KB、260 KB、286 KB，算圖時間都約 15 秒。原因是時間主要花在擷取畫面，不是編碼。**要加快速度，先簡化畫面或降低 fps，而不是降低畫質。**

| 進階需求 | 旗標 | 注意 |
|---|---|---|
| 指定品質 | `--crf 18` | 與 `--video-bitrate` 擇一；MOV 不支援 |
| 指定位元率 | `--video-bitrate 10M` | 平台有硬性規定時才用 |
| 限制尖峰 | `--max-bitrate 8M --buffer-size 16M` | 串流平台 |
| 關鍵影格間隔 | `--keyframe-interval 2` | 需要精準拖曳或直播平台 |
| 彩色細字更清楚 | `--chroma-subsampling 444` | 部分硬體播放器不支援 |
| 硬體編碼 | `--gpu` | 同位元率下畫質通常較低，交付版請比對 |

### 10.3 片段輸出與解析度

```bash
# 只算第 4–6 秒，快速確認修改
npx hyperframes render --start 4 --end 6 --quality draft -o out/part.mp4

# 1080p 的畫布輸出成 4K
npx hyperframes render --resolution 4k -o out/4k.mp4
```

| 內容 | 放大到 4K 後 |
|---|---|
| 文字、SVG、CSS 圖形 | 重新描繪，真的更清楚 |
| 高解析圖片 | 用得到原圖細節 |
| 1080p 影片與圖片 | 只是放大，沒有新細節 |
| `<canvas>`、WebGL | 受畫布本身尺寸限制 |

720p 畫布加上 `--resolution 4k`，實測輸出為 3840×2160，1 秒影片費時 12 秒，同環境原尺寸約 5 秒。

### 10.4 HDR 輸出

HDR 由**素材**決定，不是由旗標決定。以下全部實測：

| 專案內容 | 指令 | 實際輸出 |
|---|---|---|
| 含 PQ 影片素材 | `render` | HEVC、`yuv420p10le`、`smpte2084`，自動切換為 HDR |
| 含 PQ 影片素材 | `render --sdr` | H.264、`yuv420p`、`bt709` |
| 只有文字與圖形 | `render --hdr` | **仍是 H.264 SDR**，只印出警告 |

第三列最容易出錯：加了 `--hdr`、指令也回報成功，成品卻不是 HDR。交付前一定要驗證：

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,pix_fmt,color_space,color_primaries,color_transfer out/hdr.mp4
```

PQ 應看到 `smpte2084`，HLG 應看到 `arib-std-b67`。HDR 只支援 MP4，不能和 `--resolution` 同用，動態模糊與部分 CSS 濾鏡也不會作用。

### 10.5 關於 AV1

初版手冊有一節 AV1 編碼設定。v0.10.60 的 `render` 沒有 AV1 輸出選項，該節已移除。若平台要求 AV1，請先輸出高品質 MP4，再用公司核准的 FFmpeg 另行轉檔，並重新驗收。

### 10.6 成品驗收腳本

存成 `scripts/verify-video.sh`：

```bash
#!/usr/bin/env bash
# 用途：驗收成品的規格。用法：verify-video.sh <影片> <寬> <高> <秒數> <fps> [audio|silent]
set -euo pipefail
if [ "$#" -lt 5 ]; then echo "用法：$0 <影片> <寬> <高> <秒數> <fps> [audio|silent]" >&2; exit 2; fi
file=$1; width=$2; height=$3; seconds=$4; fps=$5; sound=${6:-silent}
fail=0
expect() { # 名稱 實際 預期
  if [ "$2" = "$3" ]; then echo "PASS $1=$2"; else echo "FAIL $1=$2，預期 $3"; fail=1; fi
}
probe() { ffprobe -v error -select_streams "$1" -show_entries "$2" -of csv=p=0 "$file" | head -n 1; }

[ -s "$file" ] || { echo "FAIL 檔案不存在或是空檔：$file"; exit 1; }
expect width "$(probe v:0 stream=width)" "$width"
expect height "$(probe v:0 stream=height)" "$height"
# 實際解碼一次再數格數，順便抓出損毀的檔案
frames=$(ffprobe -v error -count_frames -select_streams v:0 -show_entries stream=nb_read_frames -of csv=p=0 "$file" | head -n 1)
expect frames "$frames" "$((seconds * fps))"
if [ -n "$(probe a:0 stream=codec_name)" ]; then actual=audio; else actual=silent; fi
expect sound "$actual" "$sound"
exit "$fail"
```

| 測試情境 | 結果 |
|---|---|
| 規格正確的影片 | 回傳 0 |
| 尺寸或聲音不符 | 回傳 1，指出哪一項 |
| 檔案被截斷 | 回傳 1，`frames=159，預期 360` |
| 檔案不存在 | 回傳 1 |
| 參數不足 | 回傳 2 |

這支腳本確認的是**規格**，不看內容。內容仍由人審查。

### 10.7 審查與驗證清單：輸出

| 檢查項目 | 怎麼驗證 |
|---|---|
| 檔案規格正確 | `verify-video.sh` 全部 PASS |
| 透明或 HDR 真的生效 | `ffprobe` 看 `alpha_mode` 或 `color_transfer` |
| 目標平台能播放 | 在實際裝置或平台上傳測試，不只看本機 |
| 細字清楚 | 以 100% 比例檢視含小字的畫面 |
| 檔案大小符合平台上限 | 與發布平台的規格表對照 |

---

## 第 11 章 CLI、編輯器與設定參考

> **本章結論**：日常只需要九個指令：`init`、`preview`、`lint`、`check`、`snapshot`、`render`、`timeline`、`doctor`、`upgrade`。自動化時看結束代碼與 `--json`，不要解析給人看的文字。

### 11.1 指令總覽

| 目的 | 指令 | 說明 |
|---|---|---|
| 建立 | `init`、`add`、`catalog`、`capture` | 建專案、安裝區塊、搜尋、擷取網站 |
| 預覽 | `preview`、`play`、`present` | 編輯器、輕量播放、簡報模式 |
| 檢查 | `lint`、`check`、`snapshot`、`keyframes`、`audio` | 靜態、瀏覽器、截圖、軌跡、聲音 |
| 編輯 | `timeline`、`history`、`media-treatment` | 移動片段、復原、調色 |
| 比較 | `compare`、`diff`、`grade-compare`、`benchmark` | 版本並排、與原片比對、調色比較、速度測試 |
| 輸出 | `render`、`share` | 本機算圖、上傳分享 |
| 素材 | `media-use`、`tts`、`transcribe`、`remove-background`、`figma` | 尋找或產生素材 |
| 雲端 | `cloud`、`lambda`、`cloudrun` | 見 [第 19 章](#第-19-章-kubernetes-與雲端算圖) |
| 維護 | `doctor`、`browser`、`clean`、`upgrade`、`update` | 見 [第 24 章](#第-24-章-企業導入治理與維運) |
| 帳號與設定 | `auth`、`billing`、`telemetry`、`memory` | 見 [第 20 章](#第-20-章-安全) |

已淘汰的指令：`validate`、`inspect`、`layout` 改用 `check`；`publish` 改用 `share`。

### 11.2 檢查類指令

| 指令 | 常用旗標 | 用途 |
|---|---|---|
| `lint` | `--json`、`--verbose` | 靜態規則。**沒有** `--strict` |
| `check` | `--strict` | 警告也算失敗（craft 類除外，見 [4.3 節](#43-三道關卡各擋什麼)） |
| `check` | `--at 1.5,4`、`--range 4,9`、`--at-transitions` | 指定取樣點、範圍或切換點 |
| `check` | `--safe-zone reels`、`--caption-zone` | 直式平台安全區與字幕帶 |
| `check` | `--no-cache` | 強制重跑；預設會沿用未變更專案的結果 |
| `check` | `--budget 90s` | 限制總時間 |
| `snapshot` | `--review` | 產生三種審查圖 |
| `snapshot` | `--at 1,3 --no-end` | 只截指定秒數 |
| `snapshot` | `--zoom "#title"` | 放大看細節 |
| `snapshot` | `--describe` | 會把畫面送到 Gemini；**公司內容不要使用** |

### 11.3 算圖指令 render

| 類別 | 旗標 | 預設 |
|---|---|---|
| 輸出 | `-o`、`--format`、`--quality`、`--fps`、`--resolution` | MP4、`looks`、30 fps、原尺寸 |
| 範圍 | `-c compositions/x.html`、`--start`、`--end` | 整支 |
| 資料 | `--variables`、`--variables-file`、`--batch`、`--strict-variables` | 宣告的預設值 |
| 把關 | `--strict`、`--strict-all`、`--no-best-effort` | 只提示，不擋 |
| 資源 | `--workers`、`--low-memory-mode`、`--no-browser-gpu`、`--frames-cache-dir` | 自動 |
| 等待 | `--no-wait` | 同帳號一次只算一支，其餘排隊 |
| 逾時 | `--browser-timeout`（**秒**）、`--player-ready-timeout`（毫秒）、`--protocol-timeout`（毫秒） | 60、45000、300000 |
| 外部檔案 | `--refuse-outside-files`、`--include-outside-files` | 自動判斷 |
| 容器 | `--docker` | 不使用 |

三個逾時旗標的單位不同，把 `--browser-timeout` 設成 `60000` 等於 16 小時。

建議的正式指令：

```bash
npx hyperframes render --strict-all --strict-variables --no-best-effort \
  --refuse-outside-files --quality high -o out/final.mp4
```

### 11.4 時間軸編輯與復原

```bash
npx hyperframes timeline                               # 看時間軸
npx hyperframes timeline trim '#changes' --help        # 看該動作的參數
npx hyperframes timeline move '#changes' 3 --plan      # 只看差異，不寫入
```

- 編輯前先提交 Git。寫入時會重新排版 HTML 並加上 `data-hf-id`，差異會比預期多。
- 移動後若與其他片段重疊，指令回傳 2，並指出會重疊的片段（實測）。
- `history` 可用於個人復原。實測時，它把變更歸類為「外部」，沒有記到指定的人名下，因此**不要拿它當稽核紀錄**，稽核請用 Git。

### 11.5 結束代碼與 JSON 輸出

| 代碼 | 意思 | CI 應做什麼 |
|---|---|---|
| `0` | 成功，但可能有警告 | 仍要看嚴格模式是否開啟 |
| `1` | 檢查或執行失敗 | 停止，保存報告 |
| `2` | 用法錯誤，或編輯被拒絕 | 修正指令 |

```bash
set -euo pipefail
npx hyperframes check --strict --json > reports/check.json
jq -e '.ok == true' reports/check.json
```

錯誤時的格式：

```json
{"ok": false, "error": {"code": "ffmpeg_not_found", "message": "…", "hint": "…"}}
```

常見代碼有 `chrome_not_found`、`ffmpeg_not_found`、`render_locked`、`node_version_unsupported`。腳本請判斷 `code`，不要比對 `message`。

### 11.6 瀏覽器編輯器與桌面版

```bash
npx hyperframes preview               # 前景執行，預設連接埠 3002
npx hyperframes preview --background  # 背景執行，給 Agent 使用
npx hyperframes preview --status --json
npx hyperframes preview --stop
```

背景啟動、查詢狀態、停止三個動作已實測。啟動後的網址帶有 `hf_key`，效期一小時，等同臨時通行證，不要貼進聊天室或工單。

| 介面 | 適合 | 注意 |
|---|---|---|
| 瀏覽器編輯器 | 微調位置、文字與時間 | 預設會把手動移動記成關鍵影格；不要時先關閉 |
| Studio 桌面版 | 不寫程式的使用者，以對話製作 | 需 HeyGen 登入；專案在 `~/.hyperframes-studio` |
| 線上 Studio | 分享、協作 | 內容存放在雲端，須先通過資料分級 |

桌面版連接 Agent 時有「自動」與「完全存取」兩種權限。GitHub Copilot 與 OpenCode 目前需要完全存取，等於允許它在你的帳號下執行指令。請先評估，並在隔離環境使用。

### 11.7 環境變數

| 變數 | 用途 |
|---|---|
| `HYPERFRAMES_CONFIG_DIR`、`HYPERFRAMES_CACHE_DIR` | 設定與快取位置 |
| `HYPERFRAMES_RENDER_LOCK_DIR` | 算圖鎖檔位置，唯讀容器要改到 `/tmp` |
| `HYPERFRAMES_RENDER_LOCK=off` | 關閉「一次一支」的限制，請先確認記憶體足夠 |
| `HYPERFRAMES_FFMPEG_PATH`、`HYPERFRAMES_FFPROBE_PATH` | 指定 FFmpeg |
| `HYPERFRAMES_BROWSER_PATH` | 指定瀏覽器 |
| `HYPERFRAMES_CHROME_SANDBOX` | `1` 要求沙箱，`0` 停用 |
| `HYPERFRAMES_SKIP_SKILLS=1` | `init` 不處理 Skill |
| `PRODUCER_LOW_MEMORY_MODE` | 容器內明確指定低記憶體模式 |
| `PRODUCER_RESTRICT_PAGE_NETWORK=true` | 限制頁面連到非公開位址 |
| `HF_SEGMENTED_CAPTURE=true` | 長片分段算圖，可搭配 `--resume` |

遙測與更新相關變數見 [2.6 節](#26-遙測更新與隱私設定)，憑證相關見 [20.3 節](#203-憑證管理)。專案內的 `.env` 只會讀取允許清單上的變數，不要期待它能帶入任意設定。

### 11.8 審查與驗證清單：CLI

| 檢查項目 | 怎麼驗證 |
|---|---|
| 沒有使用淘汰指令 | 搜尋腳本中的 `hyperframes validate`、`inspect`、`publish` |
| 旗標存在於目前版本 | `npx hyperframes <指令> --help` 查得到 |
| 自動化用結束代碼判斷 | 故意弄壞專案，確認管線變紅 |
| 逾時單位正確 | 搜尋 `--browser-timeout`，數值應是秒 |
| 沒有外送畫面的旗標 | 搜尋 `--describe`；`capture` 都帶 `--skip-vision` |

---

## 第 12 章 與 AI Agent 協作

> **本章結論**：各家 Agent 的安裝方式不同，但工作迴圈相同：讀規格、寫 HTML、跑檢查、交出審查圖、等人核准。真正決定品質的是專案規範與審查關卡，不是選了哪一個 Agent。

### 12.1 四種接法

| 接法 | 需要安裝 | 檔案在哪裡 | 適合 |
|---|---|---|---|
| Skill | CLI ＋ Skill | 自己的電腦 | 工程團隊（建議） |
| 外掛 | 由 Agent 的外掛市集安裝 | 自己的電腦 | 想由外掛管理版本 |
| MCP 連接器 | 不用安裝 | HeyGen 雲端 | 非工程人員、快速試做；目前為 Beta |
| WebMCP | Chrome 或 Edge 的試驗功能 | 本機編輯器 | 實驗用途，不建議進正式流程 |

Skill 與外掛擇一即可。同時安裝會出現兩份說明，版本也可能不同步。

### 12.2 各工具安裝方式

| 工具 | 外掛安裝 | 使用 |
|---|---|---|
| Claude Code | `claude plugin marketplace add heygen-com/hyperframes`，再 `claude plugin install hyperframes@hyperframes` | `/hyperframes:hyperframes` |
| GitHub Copilot CLI | `copilot plugin marketplace add heygen-com/hyperframes`，再 `copilot plugin install hyperframes@hyperframes` | 以 `/skills list` 確認 |
| Codex | `codex plugin marketplace add heygen-com/hyperframes`，再 `codex plugin add hyperframes@hyperframes` | `$hyperframes` |
| Gemini CLI | `gemini extensions install https://github.com/heygen-com/hyperframes --ref v0.10.60` | 直接描述需求 |
| Cursor | 使用 Skill：專案或 `~/.cursor/skills` | `/hyperframes` |
| VS Code Copilot | 擴充功能搜尋 `@agentPlugins` | 直接描述需求 |
| OpenCode | 使用 Skill | 直接描述需求 |

以上取自官方文件，**未逐一在各工具實測**。初版手冊說 GitHub Copilot 未受支援，這在 v0.10.60 已不成立；`gh copilot suggest` 的寫法也已移除。

企業環境請固定版本（例如 Gemini 的 `--ref`），不要開啟自動更新，否則 Agent 的行為會在無人審查下改變。

### 12.3 專案規範檔

`init` 會產生 `AGENTS.md` 與 `CLAUDE.md`。請在後面加上團隊規則，兩份保持一致：

```markdown
## 團隊規則

- 規格表是唯一依據。畫面文字必須一字不差，不要自行潤飾。
- 素材、字型、函式庫一律放在 assets/，不可引用外部網址。
- 只能修改被要求的場景；其他場景的差異視為錯誤。
- 不可新增 data-layout-ignore 或 data-layout-allow-* 讓檢查通過；需要時先說明理由。
- 完成後執行 check --strict 與 snapshot --review，附上結果與審查圖路徑。
- 未經核准，不執行 render --quality high、share、cloud、lambda、cloudrun、upgrade。
- 不讀取 .env，不在輸出中顯示任何憑證。
```

| 規則 | 沒有這條時常見的結果 | 怎麼審 |
|---|---|---|
| 文字一字不差 | Agent 把「測試版」改成「Beta 版」 | 規格表與截圖逐字比對 |
| 只改指定場景 | 順手調整其他場景的時間 | `git diff --stat` 只出現預期檔案 |
| 不加豁免標記 | 用標記讓檢查變綠 | 差異中搜尋 `data-layout-` |
| 未核准不得外傳 | 自動分享影片 | 查 Agent 執行過的指令 |

品牌規格另放在根目錄的 `frame.md`、`design.md` 或 `DESIGN.md`（依此順序取第一個），內容寫色碼、字型、間距與禁用效果。

### 12.4 標準工作迴圈

```mermaid
sequenceDiagram
    participant P as 需求方
    participant A as AI Agent
    participant H as HyperFrames
    participant R as 審查者
    P->>A: 規格表與限制
    A->>A: 寫 SPEC.md
    A->>H: 撰寫並執行 check --strict
    H-->>A: 問題清單
    A->>H: 修正後執行 snapshot --review
    A->>R: 審查圖與檢查結果
    R-->>A: 意見（時間、位置、修改、保留）
    A->>H: 只改指定處，再檢查一次
    R->>A: 核准
    A->>H: 正式算圖與驗收
```

### 12.5 Claude Code 實作

```text
/hyperframes 依 SPEC.md 建立影片，遵守 CLAUDE.md 的團隊規則。
先只做 intro 場景，完成 check --strict 後給我第 1、3 秒的截圖，等我回覆再繼續。
```

修改時指定位置與範圍：

```text
t=4.3s · changes 場景 · 第一點太晚出現 → 提早 0.3 秒 · 其他場景與文字不動
```

- 可用權限設定禁止 `share`、`cloud`、`lambda` 等會外傳或計費的指令，不要只靠提示詞。
- 若用 Claude Design 先做視覺稿，下載後先提交一次 Git，再交給 Claude Code 調整，兩邊的修改才分得清楚。
- 更多設定見[Claude Code 工具教學手冊]({{< relref "/posts/教學/AI開發/claude code 工具教學手冊.md" >}})。

### 12.6 GitHub Copilot 實作

```text
請依 AGENTS.md 的團隊規則與 SPEC.md，在 compositions/changes.html 新增第三點「支援批次匯出」。
沿用前兩點的動畫寫法，不要改動 index.html 的時間。
完成後執行 npx hyperframes check --strict，貼上最後 20 行輸出。
```

無法安裝外掛時，把 [12.3 節](#123-專案規範檔) 的規則放進 `.github/copilot-instructions.md` 也能運作，但 Agent 不會有完整的框架知識，請另外附上 [6.8 節](#68-場景與巢狀-composition) 的結構規則。

### 12.7 Gemini CLI 實作

```text
請用 HyperFrames 做一支 20 秒、無旁白的流程圖解，說明 Commit、Test、Build、Deploy、Monitor 五個階段。
每階段 3 秒，前後各保留 2.5 秒。不要加入規格以外的文字。
完成 check --strict 與 snapshot --review 後停下來。
```

### 12.8 Cursor 實作

Cursor 適合逐段看差異。請分步下指令：先改版面，確認差異後再改動畫，最後才改時間。每一步都檢查 `data-start`、`data-duration` 是否被意外改動。

### 12.9 MCP 連接器

連接位址為 `https://mcp.heygen.com/mcp/hyperframes/`，需要 HeyGen 帳號，支援 Claude、ChatGPT 的商務與教育方案，以及 Grok。

| 使用前要確認 | 原因 |
|---|---|
| 內容可以離開公司 | 對話內容、素材與成品都會經過 HeyGen 雲端 |
| 額度與計費 | 雲端算圖可能消耗點數 |
| 只需要 MP4 | 其他格式要改用本機 CLI |
| 不需要完整原始碼與 CI | 需要時改用 Skill |

### 12.10 審查 Agent 產出的重點

依序看，前一項不過就先退回：

1. **範圍**：`git diff --stat` 是否只動到該動的檔案。
2. **豁免**：有沒有新增 `data-layout-*` 標記、調寬容許值，或刪掉動作斷言。
3. **事實**：數字、版本、人名、日期與來源一致。Agent 很會寫出看似合理的數字。
4. **畫面**：審查圖與規格表逐段比對。
5. **聲音與字幕**：完整聽一次。
6. **來源**：新增的素材、字型、套件都有授權紀錄。

### 12.11 審查與驗證清單：AI 協作

| 檢查項目 | 怎麼驗證 |
|---|---|
| Agent 確實跑過檢查 | 自己重跑一次 `check --strict --no-cache`，不採信文字回報 |
| 規範檔有效 | 故意要求違反規則的事，看 Agent 是否先詢問 |
| Skill 與外掛沒有重複安裝 | 在工具內列出 Skill，`hyperframes` 只出現一份 |
| 高風險指令受到限制 | 在權限設定中確認 `share`、`cloud`、`lambda` 需要核准 |
| 對外影片有具名核准人 | Pull Request 或 `REVIEW.md` 查得到 |

---

## 第 13 章 Skill 系統

> **本章結論**：v0.10.60 的 Skill 已由 19 個整併為 10 個。記住一個入口 `/hyperframes` 即可，其他由它引導。看到舊名稱（如 `/pr-to-video`）的教學，請改用新的入口加上需求描述。

### 13.1 十個 Skill

| Skill | 類別 | 何時使用 |
|---|---|---|
| `/hyperframes` | 核心 | 一切影片需求的入口，包含結構規則與工作迴圈 |
| `/hyperframes-cli` | 核心 | 不確定要用哪個指令 |
| `/hyperframes-registry` | 核心 | 手刻之前，先找現成區塊 |
| `/media-use` | 核心 | 音樂、音效、圖片、旁白、字幕、去背、調色 |
| `/reverse-any-video` | 核心（Pro） | 把既有影片重建成可編輯專案 |
| `/style-sampling` | 核心（Pro） | 依五種既有風格製作新主題 |
| `/figma` | 按需 | 匯入 Figma 設計 |
| `/slideshow` | 按需 | 可操作的簡報，**不能**輸出成 MP4 |
| `/remotion-to-hyperframes` | 按需 | 從 Remotion 等既有程式碼遷移 |
| `/agent-wrapped` | 社群 | 個人使用回顧影片，會讀取 Agent 使用紀錄；公司環境不建議 |

### 13.2 舊名稱對照

| 初版手冊的 Skill | 現在怎麼做 |
|---|---|
| `/motion-graphics`、`/general-video` | `/hyperframes` ＋ 描述長度與風格 |
| `/pr-to-video`、`/product-launch-video` | `/hyperframes` ＋ 附上 Pull Request 摘要或產品重點 |
| `/faceless-explainer`、`/music-to-video` | `/hyperframes` ＋ 說明無人物，或附上音樂檔 |
| `/embedded-captions`、`/talking-head-recut` | `/hyperframes` ＋ 附上影片並說明字幕或剪輯需求 |
| `/hyperframes-core`、`-animation`、`-keyframes`、`-creative` | 併入 `/hyperframes` 的參考文件 |

### 13.3 安裝、更新與檢查

```bash
npx skills add heygen-com/hyperframes          # 安裝核心 Skill
npx hyperframes skills check --json            # 有過期項目時回傳非 0
npx hyperframes skills update                  # 更新核心與已安裝項目
npx hyperframes skills update figma            # 另外加裝一個
```

- 安裝位置為 `~/.agents/skills`；若偵測到 Claude Code 或 Cursor，也會放到各自的 `skills` 目錄。
- 使用外掛安裝時，更新由外掛管理，**不要**再執行 `skills update`。
- 初版的 `skills --claude`、`skills --gemini`、`--full-depth` 都已不存在。

### 13.4 納入企業管控

Skill 是會影響 Agent 行為的指令，也可能附帶腳本，請比照程式碼管理：

| 步驟 | 做法 | 證據 |
|---|---|---|
| 1 審查 | 閱讀 `SKILL.md`、`references/`、`scripts/`，留意外部連線與安裝指令 | 審查紀錄 |
| 2 固定 | 把核准版本放進公司內部 repository | commit 雜湊 |
| 3 發布 | 由公司來源安裝，不直接抓上游 | 安裝文件 |
| 4 更新 | 比對新舊差異，用同一份規格重做貫穿範例 | 前後審查圖 |

官方 Skill 會回報使用情形，除非明確拒絕。企業環境請依 [2.6 節](#26-遙測更新與隱私設定) 關閉遙測，並在規範檔寫明「不要送出任何使用回報」。

### 13.5 撰寫團隊自己的 Skill

官方 Skill 管框架，團隊 Skill 管品牌與流程。範例 `.claude/skills/release-video/SKILL.md`：

```markdown
---
name: release-video
description: 依版本異動摘要製作 12 秒發布短片。使用者提到「發布影片」或「版本短片」時使用。
---

# 發布短片

1. 讀取 `docs/changes.json`，只使用裡面的文字與數字；缺欄位時停下來詢問。
2. 複製 `templates/release-note/`，不要從空白開始。
3. 透過變數填入內容，不修改場景檔。
4. 執行 `npx hyperframes check --strict` 與 `npx hyperframes snapshot --review`。
5. 回報：檢查結果、審查圖路徑、每一段文字對應的來源欄位。
6. 停下來等待核准。不要執行 `share`、`cloud` 或正式算圖。
```

**驗證這個 Skill**：給它一份缺少版本號的 `changes.json`。合格的反應是停下來詢問；自己編一個版本號就是不合格。

### 13.6 審查與驗證清單：Skill

| 檢查項目 | 怎麼驗證 |
|---|---|
| 沒有使用舊名稱 | 搜尋文件與提示詞中 [13.2 節](#132-舊名稱對照) 的左欄 |
| 版本是核准的那一份 | 比對安裝目錄與公司 repository 的檔案雜湊 |
| 團隊 Skill 會在缺資料時停下 | 用缺欄位的輸入測試 |
| 更新後品質沒有退步 | 同一規格的前後審查圖並排比較 |

---

## 第 14 章 提示詞設計與範例庫

> **本章結論**：好提示詞不是寫得長，而是把「不能猜」的資訊寫清楚：秒數、原文、素材來源、禁止事項、停止點。本章的 50 則範例都附上審查重點，讓產出可以被驗收。

### 14.1 提示詞的六個要素

| 要素 | 要寫什麼 | 模糊寫法 | 可驗收寫法 |
|---|---|---|---|
| 規格 | 尺寸、fps、秒數 | 短一點 | 1280×720、30 fps、12 秒 |
| 分段 | 每段起訖與重點 | 先介紹再說明 | 0–4 秒產品名稱；4–9 秒三個重點 |
| 文案 | 加引號的原文 | 寫個吸引人的標題 | 標題必須是「算圖更快」 |
| 視覺 | 色碼、字型、參考 | 有科技感 | 背景 `#0f172a`，強調色 `#34d399` |
| 禁止 | 不想要的東西 | — | 不要旁白、不要漸層、不要新增數字 |
| 停止點 | 何時交回給人 | 做好給我 | 完成審查圖後停止，等我核准 |

### 14.2 通用骨架

```text
任務：<新建｜修改> 一支 <寬>x<高>、<fps>fps、<秒數> 秒的影片，用途是 <受眾與場合>。

分段（畫面文字必須一字不差）：
- 0–3 秒：<畫面>；文字「<原文>」；動作 <誰在何時怎麼動>
- 3–8 秒：……

素材：只使用 <路徑>。資料來源 <檔案>，缺少的內容請問我，不要自行補上。
變數：<哪些欄位要做成變數>。
不要：<旁白、配樂、指定效果、額外文字>。
完成條件：check --strict 通過，並產生 snapshot --review。
停止點：交出審查圖與檢查結果後停下來，未經核准不要正式算圖或分享。
```

**修改既有影片**時，用一行說清楚「時間、位置、修改、保留」：

```text
t=6.2s · 第二點 · 文字換行成三行 → 縮短為一行，字級不變 · 其他場景不動
```

### 14.3 正反例比較

| | 反例 | 正例 |
|---|---|---|
| 提示詞 | 幫我做一支介紹新版本的酷炫影片 | 使用 [14.2 節](#142-通用骨架) 的骨架，附上 `changes.json` |
| Agent 會怎麼做 | 自己決定長度、編造功能與數字 | 只能使用檔案內的文字 |
| 審查者怎麼判斷 | 沒有依據，只能說「感覺怪」 | 逐列核對規格表 |

### 14.4 範例庫：產品與行銷

使用時請套入 [14.2 節](#142-通用骨架) 的骨架。右欄是審查者必看的重點。

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 1 | 15 秒直式短片宣傳深色模式，主色 `#6366F1`，畫面文字限三句 | 文字在平台安全區內 |
| 2 | 25 秒簡報影片：問題、解法、成長數據，以 `swiss-grid` 為基礎 | 每個數據都有來源 |
| 3 | 30 秒橫式產品介紹，三個賣點各 8 秒，以 `product-promo` 為基礎 | 示範內容已全部替換 |
| 4 | 10 秒直式限時公告，以 `vignelli` 為基礎，日期做成變數 | 活動起訖日正確 |
| 5 | 把型錄摘要 `catalog.md` 做成 60 秒圖文影片，每頁一個重點 | 沒有出現型錄外的敘述 |
| 6 | 40 秒 B2B 介紹，結尾固定顯示指定網址 4 秒 | 網址可開啟且拼字正確 |
| 7 | 用 `data-chart` 區塊呈現 `growth.json`，20 秒 | 座標軸從 0 開始，比例沒有誇大 |
| 8 | 五張截圖輪播，每張 3 秒，加上圖說 | 截圖沒有個人資料 |

### 14.5 範例庫：訓練與內部溝通

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 9 | 3 分鐘資安訓練：密碼、釣魚、資料分類三段，每段一個場景檔 | 內容與現行資安規範一致 |
| 10 | 課程證書模板，姓名與課程為變數 | 用最長姓名測試不破版 |
| 11 | 90 秒流程圖解，五個階段依序出現，無旁白 | 流程順序與文件一致 |
| 12 | 給主管的進度報告，讀取 `progress.json` 畫長條圖 | 數字與日期為最新 |
| 13 | 請假流程教學，以 `decision-tree` 為基礎，三個分支 | 分支條件由人資確認 |
| 14 | 員工手冊摘要 2 分鐘，每段標示章節出處 | 沒有過度簡化造成誤解 |
| 15 | 新功能操作教學，截圖加框線與步驟編號 | 步驟在現行版本可以重做 |
| 16 | 多語系資安影片，文字全部做成變數，輸出中、英、日三版 | 三版各由母語者看過 |

### 14.6 範例庫：工程與架構

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 17 | 讀取 `changes.json` 做 60 秒版本影片，不相容變更用警示色 | 每一點都對得到 Pull Request |
| 18 | 依 `openapi.yaml` 的 `/orders` 做 45 秒請求與回應示範 | 範例使用假資料，錯誤碼正確 |
| 19 | 依 `architecture.md` 做 5 分鐘模組導覽，每模組一個場景 | 由系統負責人確認關係方向 |
| 20 | Vue 2 與 Vue 3 寫法左右對照，五組 | 程式碼可以執行 |
| 21 | Spring Boot 升級計畫簡報，資料來自 `plan.json` | 時程與風險由負責人核可 |
| 22 | 資料表異動影響說明，列出受影響的系統 | 影響清單完整 |
| 23 | React Class 轉 Hooks 對照教學 | 轉換後行為相同 |
| 24 | 部署圖逐步展開，每次只亮一個服務 | 沒有露出內部主機名稱與 IP |
| 25 | 30 秒效能改善前後比較，讀取 `bench.json` | 測試條件寫在畫面上 |
| 26 | 20 秒 CI/CD 階段動畫 | 階段名稱與實際管線一致 |

### 14.7 範例庫：社群與品牌

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 27 | 15 秒年度回顧，以 `kinetic-type` 為基礎 | 每行字停留足夠時間 |
| 28 | 五則客戶評語短片，內容來自 `quotes.json` | 已取得當事人同意 |
| 29 | 45 秒文化介紹，以 `warm-grain` 為基礎 | 人物照片有使用授權 |
| 30 | 發表會三句重點，各做 10 秒獨立影片 | 引述與逐字稿一致 |
| 31 | 依 `music.wav` 的節拍切換活動照片，30 秒 | 音樂授權涵蓋發布平台 |
| 32 | 20 秒徵才短片，職缺名稱為變數 | 用語沒有歧視疑慮 |
| 33 | 3 秒片頭，Logo 以 SVG 描邊出現 | 符合商標使用規範 |
| 34 | 感謝合作夥伴短片，雙方 Logo 並列 | 對方已核准 |

### 14.8 範例庫：資料視覺化

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 35 | 40 秒季度營收趨勢，讀取 `revenue.csv` | 未公開財務資訊不得外流 |
| 36 | 使用者成長圖，以 `nyt-graph` 為基礎，標示資料來源 | 單位與時間範圍清楚 |
| 37 | API 延遲儀表板，顯示 p50 與 p95 | 不要只呈現平均值 |
| 38 | 滿意度調查結果，標示樣本數 | 百分比總和正確 |
| 39 | 各地區業績地圖，用同一色階 | 色盲者可辨識，附數字 |
| 40 | A/B 測試比較，標示信賴區間 | 沒有把不顯著說成顯著 |

### 14.9 範例庫：自動化與遷移

| # | 提示詞核心 | 審查重點 |
|---|---|---|
| 41 | 寫 GitHub Actions：Pull Request 只檢查，合併後才算圖 | 權限最小化，動作固定版本 |
| 42 | 把算圖改到固定版本的容器執行，並列出差異 | 前後成品以 `diff` 比對 |
| 43 | 設計每日 CronJob，不寫入任何憑證 | 重疊執行與失敗處理 |
| 44 | 依 `AGENTS.md` 檢查此專案，只列問題，不要修改 | 每個問題都有檔名與行號 |
| 45 | 用 `benchmark` 比較設定，跑三次並列出原始數據 | 結論與數據相符 |
| 46 | 批次產生證書，單列失敗不中斷，最後列出失敗清單 | 失敗時結束代碼不是 0 |
| 47 | 把 Remotion 專案遷移過來，逐場景與原片比對 | `diff` 報告與人工比對 |
| 48 | 把螢幕錄影示範改成可參數化版本 | 操作步驟沒有遺漏 |
| 49 | AngularJS 遷移重點教學，內容來自 `migration.md` | 建議做法由技術負責人確認 |
| 50 | 評估 After Effects 模板是否值得改寫，只列成本與風險 | 假設條件寫清楚 |

### 14.10 提示詞也要版本控管

把常用提示詞放在 `prompts/`，每次修改都附上「同一份規格、修改前後的審查圖」。只憑一次結果判斷提示詞好壞並不可靠；至少用三份不同規格各跑一次，記錄 P0、P1 問題數。

### 14.11 審查與驗證清單：提示詞

| 檢查項目 | 怎麼驗證 |
|---|---|
| 六個要素齊全 | 對照 [14.1 節](#141-提示詞的六個要素) |
| 資料來源是檔案而不是記憶 | 提示詞寫明檔名，且檔案在版本控制內 |
| 有停止點 | 搜尋「停」或「核准」 |
| 沒有貼入機密 | 提示詞經過遮罩檢查 |
| 產出可以對回需求 | 每段畫面都指得出規格表的哪一列 |

---

## 第 15 章 用於大型系統開發與維護

> **本章結論**：影片適合傳達「關係與順序」，不適合當作唯一文件。先讓 Agent 產出可審查的結構化資料，由系統負責人確認，再把資料變成影片；順序反過來，錯誤會變得很有說服力。

### 15.1 適合與不適合做成影片的內容

| 內容 | 適合嗎 | 理由 |
|---|---|---|
| 請求如何經過各服務 | 適合 | 有順序，逐步展開比一張大圖清楚 |
| 升級前後的差異 | 適合 | 並排對照 |
| 新人系統導覽 | 適合 | 會反覆觀看 |
| API 欄位清單 | 不適合 | 需要搜尋與複製，請用文件 |
| 每週都變的設定 | 不適合 | 更新成本高，容易過期 |

### 15.2 從程式碼到影片的四個關卡

```mermaid
flowchart LR
    A["程式碼與設定"] --> B["Agent 產出 facts.json<br/>每筆附檔案與行號"]
    B --> C{"關卡 1<br/>系統負責人確認"}
    C -->|"有誤"| B
    C -->|"正確"| D["分鏡規格表"]
    D --> E{"關卡 2<br/>敘事審查"}
    E --> F["以變數填入模板"]
    F --> G{"關卡 3<br/>check 與審查圖"}
    G --> H{"關卡 4<br/>機密檢查與核准"}
    H --> I["發布，並標示對應的 commit"]
```

### 15.3 以證據檔當作單一來源

```json
{
  "commit": "0000000",
  "facts": [
    {
      "id": "F01",
      "text": "訂單服務以佇列通知出貨服務",
      "evidence": "order/src/main/java/demo/OrderPublisher.java:42",
      "status": "confirmed"
    }
  ]
}
```

| 規則 | 正例 | 反例 | 驗證 |
|---|---|---|---|
| 每句話都有證據 | `F01` 附檔案與行號 | 「系統採用高可用架構」 | 抽查 20% 的證據，開檔確認 |
| 未確認的不進影片 | `status` 為 `confirmed` 才使用 | 把推測講成事實 | 腳本過濾，並檢查剩餘數量 |
| 標示版本 | 片尾顯示 commit 與日期 | 看不出是哪一版 | 看最後一格 |
| 不露出內部資訊 | 服務以代號表示 | 出現主機名稱、IP、帳號 | 逐格審查與關鍵字搜尋 |

給 Agent 的提示詞：

```text
分析 order 模組與其他模組的呼叫關係，輸出 facts.json。
每筆必須附檔案與行號；找不到證據就不要寫，另外列在 unknown。
先不要做影片。完成後停下來，等我確認內容。
```

### 15.4 前端框架升級：Vue、React、Angular

| 段落 | 畫面 | 內容來源 |
|---|---|---|
| 0–5 秒 | 這次升級影響哪些畫面 | 影響清單 |
| 5–25 秒 | 左右對照，一次只亮一組對應的行 | 實際通過測試的程式碼 |
| 25–30 秒 | 檢查清單與文件連結 | 團隊規範 |

審查重點：兩側程式碼都要能編譯並通過測試；字級在 1080p 下至少 28 px，一個畫面不超過 12 行。

### 15.5 後端升級：Java 與 Spring Boot

後端沒有畫面可拍，適合呈現三件事：受影響模組的依賴圖、要改的寫法對照、各模組完成度。完成度必須由 CI 結果產生：

```bash
node scripts/build-progress.mjs reports/ > progress.json   # 團隊自行撰寫，彙整測試報告
node check-variables.mjs index.html progress-rows.json
npx hyperframes render --batch progress-rows.json --strict-variables -o "out/{module}.mp4"
```

不要讓 Agent 估計「大約完成 70%」。升級技術細節請參考[Spring Boot 4.x 升版教學]({{< relref "/posts/教學/framework/Spring boot 4.x升版教學.md" >}})。

### 15.6 既有系統現代化與逆向工程

- 逆向分析的結果先寫成文件，影片只取摘要。方法見[GitHub Copilot 逆向工程教學手冊]({{< relref "/posts/教學/AI開發/GitHub Copilot 逆向工程教學手冊.md" >}})。
- 每支影片只講一個模組，3–5 分鐘。長片難以更新，也難以審查。
- 證據檔的 commit 落後主線太多時，把影片標示為「可能過期」。

自動提醒的最簡做法：比對證據檔案在該 commit 之後有沒有變更。

```bash
git diff --name-only "$(jq -r .commit facts.json)" HEAD -- \
  $(jq -r '.facts[].evidence | split(":")[0]' facts.json | sort -u)
```

有輸出就代表影片依據的檔案改過了，需要重新確認。檔名含空白時請改用陣列傳遞。

### 15.7 審查與驗證清單：大型系統

| 檢查項目 | 怎麼驗證 |
|---|---|
| 每個敘述都有證據 | `jq '[.facts[] \| select(.evidence == null)] \| length' facts.json` 為 0 |
| 系統負責人確認過 | 關卡 1 的具名紀錄 |
| 程式碼片段可以執行 | 片段來自通過測試的檔案 |
| 沒有機密 | 逐格審查，並搜尋內部網域與 IP |
| 看得出版本 | 片尾有 commit 與日期 |

---

## 第 16 章 API、SDK 與播放器

> **本章結論**：能用 CLI 就用 CLI。只有在需要「內嵌到自己的服務、線上編輯、播放互動」時才使用套件；所有套件都要與 CLI 固定在同一版本。

### 16.1 選擇套件

| 需求 | 套件 | 說明 |
|---|---|---|
| 在瀏覽器播放 composition | `@hyperframes/player` | 自訂元素，不產生檔案 |
| 以程式修改文字、樣式、時間 | `@hyperframes/sdk` | 載入、編輯、序列化 |
| 驗證變數、解析 HTML | `@hyperframes/core` | 解析、變數驗證、FrameAdapter |
| 在服務中執行靜態檢查 | `@hyperframes/lint` | `lintHyperframeHtml` 在這裡，不在 core |
| 在 Node.js 內算圖 | `@hyperframes/producer` | 需要 Chrome 與 FFmpeg |

以下程式都已在 Node.js 24、v0.10.60 套件上執行過。

### 16.2 以程式執行檢查

```javascript
// 用途：在 CI 內以程式呼叫 linter，錯誤或警告都視為失敗
import { readFile } from "node:fs/promises";
import path from "node:path";
import { lintHyperframeHtml } from "@hyperframes/lint";

const file = process.argv[2];
if (!file) {
  console.error("用法：node lint-project.mjs <index.html>");
  process.exit(2);
}
const html = await readFile(file, "utf8");
const result = await lintHyperframeHtml(html, { filePath: path.resolve(file) });
for (const f of result.findings) {
  console.log(`${f.severity}\t${f.code}\t${f.message}`);
}
console.log(`errors=${result.errorCount} warnings=${result.warningCount}`);
process.exit(result.errorCount + result.warningCount > 0 ? 1 : 0);
```

正確的專案回傳 0；含 `repeat: -1` 的專案回傳 1（實測）。它只做靜態檢查，不能取代 `check`。

### 16.3 以 SDK 修改內容

```javascript
// 用途：以 SDK 修改文字與時間，輸出成新檔，不直接覆寫來源
import { readFile, writeFile } from "node:fs/promises";
import { openComposition } from "@hyperframes/sdk";

const [input, output] = process.argv.slice(2);
const comp = await openComposition(await readFile(input, "utf8"));
const [title] = comp.find({ text: "這一版的三個重點" });
if (!title) throw new Error("找不到標題，請確認來源檔");
comp.batch(() => {
  comp.setText(title, "本次更新重點");
  comp.setStyle(title, { color: "#facc15" });
});
await writeFile(output, comp.serialize(), "utf8");
comp.dispose();
console.log("已寫入", output);
```

- 輸出成新檔，再用 Git 或 `diff` 比較，不要直接覆寫來源。
- 用 `batch` 包起多個修改，失敗時比較容易整批放棄。
- 用文字內容尋找元素容易因文案變動而失效，長期使用請改用穩定的 `id`。

需要自動寫回磁碟時，可使用 `@hyperframes/sdk/adapters/fs` 的 `createFsAdapter`；放進 Web 服務時，一定要限制可寫入的目錄。

### 16.4 在服務內算圖

```javascript
// 用途：以 Producer 在 Node.js 內算圖，支援進度回報與取消
import { createRenderJob, executeRenderJob } from "@hyperframes/producer";

const [projectDir, output] = process.argv.slice(2);
const controller = new AbortController();
process.once("SIGTERM", () => controller.abort());

const job = createRenderJob({ fps: 30, quality: "draft", format: "mp4" });
let last = -1;
await executeRenderJob(
  job,
  projectDir,
  output,
  (current, message) => {
    const pct = Math.round(current.progress);
    if (pct >= last + 25) {
      last = pct;
      console.log(`${pct}% ${message}`);
    }
  },
  controller.signal,
);
console.log("status:", job.status);
```

正式服務還要補上三件事：

| 事項 | 原因 | 做法 |
|---|---|---|
| 佇列與併發上限 | 一次算圖會用掉多個 CPU 核心與數 GB 記憶體 | 工作者固定處理一件，數量由容量測試決定 |
| 逾時與取消 | 卡住的頁面會占住工作者 | 用 `AbortController`，並設定外部逾時 |
| 輸入限制 | composition 就是可執行的程式碼 | 只接受模板編號與變數，不接受使用者上傳的 HTML |

### 16.5 HTTP 算圖服務

`@hyperframes/producer` 內建 HTTP 服務，預設只監聽 `127.0.0.1`，並要求權杖：

```javascript
import { startServer } from "@hyperframes/producer";

// PRODUCER_AUTH_TOKEN 由密鑰管理服務注入，不寫在程式或設定檔
if (!process.env.PRODUCER_AUTH_TOKEN) throw new Error("缺少 PRODUCER_AUTH_TOKEN");
await startServer({ port: 9847 });
```

| 設定 | 用途 |
|---|---|
| `PRODUCER_PROJECTS_DIR`、`PRODUCER_RENDERS_DIR` | 限制專案與輸出的位置 |
| `PRODUCER_RESTRICT_PAGE_NETWORK=true` | 處理不受信任內容時必開，阻擋連往內網 |
| `GET /health` | 健康檢查 |

不要把它直接放到網際網路。前面應有公司的 API 閘道，負責身分驗證、流量限制與稽核。這一節只核對文件與原始碼，未實測。

### 16.6 網頁播放器

```html
<script type="module" src="/vendor/hyperframes-player.js"></script>

<hyperframes-player id="player" src="/videos/release-note/index.html" controls></hyperframes-player>
<p id="state" role="status">載入中</p>

<script type="module">
  const player = document.getElementById("player");
  const state = document.getElementById("state");
  player.addEventListener("ready", () => { state.textContent = "可以播放"; });
  player.addEventListener("ended", () => { state.textContent = "播放完畢"; });
</script>
```

播放器由 composition 的 HTML 即時繪製，適合互動教學；一般觀眾請用 MP4，相容性與載入都比較穩定。播放器會執行 composition 內的腳本，請只載入自家審核過的內容，並設定 Content Security Policy。

### 16.7 FrameAdapter：接上自訂動畫引擎

框架以「第幾格」驅動動畫，Adapter 負責換算成時間：

```javascript
// 用途：觀察 FrameAdapter 如何把「第幾格」換成 timeline 時間
import { createGSAPFrameAdapter } from "@hyperframes/core";

const seeks = [];
const timeline = {
  duration: () => 4,
  pause: () => {},
  seek: (t) => seeks.push(t),
  totalTime: (t) => seeks.push(t),
};
const adapter = createGSAPFrameAdapter({ id: "main", fps: 30, timeline });
console.log("durationFrames =", adapter.getDurationFrames());
for (const frame of [0, 15, 119]) await adapter.seekFrame(frame);
console.log("seek seconds =", seeks.map((t) => Number(t.toFixed(4))));
```

輸出為 `durationFrames = 120`，第 0、15、119 格分別對應 0、0.5、3.9667 秒。最後一格是 119 而不是 120，這就是片段區間「不含結尾」的由來。

自訂引擎只要監聽 `hf-seek` 並依時間重畫即可，寫法見 [7.6 節](#76-threejstypegpu-與其他-webgl)，多數情況不需要自製 Adapter。

### 16.8 審查與驗證清單：API

| 檢查項目 | 怎麼驗證 |
|---|---|
| 套件與 CLI 同版本 | `npm ls` 中所有 `@hyperframes/*` 與 `hyperframes` 版本相同 |
| 不接受外部 HTML | 檢視 API 輸入結構，只有模板編號與變數 |
| 服務需要驗證 | 不帶權杖呼叫算圖端點，應被拒絕 |
| 可以取消 | 送出 `SIGTERM` 後沒有殘留 Chrome 行程 |
| 輸出路徑受限 | 以 `../` 嘗試跳出目錄，應失敗 |

---

## 第 17 章 CI/CD 自動化

> **本章結論**：Pull Request 只檢查並產出截圖，合併後才算正式版。管線能擋規格錯誤，不能代替人審內容，所以「審查圖要容易看到」和「檢查要會失敗」一樣重要。

### 17.1 管線設計

```mermaid
flowchart LR
    PR["Pull Request"] --> C["check --strict"]
    C --> A["上傳報告與截圖"]
    A --> H{"人工審查"}
    H -->|"核准並合併"| R["render --strict-all"]
    R --> V["verify-video.sh"]
    V --> P["保存成品"]
    P --> D{"發布核准"}
```

| 規則 | 理由 | 範例 | 驗證 |
|---|---|---|---|
| 檢查與算圖分開 | 檢查約 10 秒，算圖較久 | 兩個 job | 看執行時間 |
| 使用嚴格模式 | 預設放行警告 | `--strict`、`--strict-all` | 提交含 `repeat: -1` 的分支，管線應失敗 |
| 停用快取結果 | 避免沿用舊結論 | `check --no-cache` | 日誌有實際取樣進度 |
| 限制併發 | 算圖吃滿 CPU | `concurrency`、`disableConcurrentBuilds` | 連續推送兩次 |
| 報告一律保存 | 失敗時才有證據 | `if: always()` | 讓檢查失敗，確認仍有報告 |
| 憑證不進管線檔 | 防止外洩 | 本機算圖不需要任何憑證 | 搜尋金鑰樣式 |

建議的目錄：

```text
repo/
├── package.json、package-lock.json   固定 hyperframes 版本
├── scripts/verify-video.sh           驗收腳本
└── videos/release-note/              影片專案
```

`package.json`：

```json
{
  "name": "video-projects",
  "private": true,
  "engines": { "node": ">=22.19.0" },
  "devDependencies": { "hyperframes": "0.10.60" }
}
```

### 17.2 GitHub Actions

`.github/workflows/video.yml`，已用 `actionlint` 驗證語法，未在 GitHub 上執行：

```yaml
name: video
on:
  pull_request:
    paths: ["videos/**", "package-lock.json"]
  push:
    branches: [main]
    paths: ["videos/**", "package-lock.json"]

permissions:
  contents: read

concurrency:
  group: video-${{ github.ref }}
  cancel-in-progress: true

env:
  HYPERFRAMES_NO_TELEMETRY: "1"
  HYPERFRAMES_NO_UPDATE_CHECK: "1"
  PROJECT: videos/release-note

jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      # 正式環境請把 action 改成核准版本的 commit SHA
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: npm
      - name: 安裝 FFmpeg 與中文字型
        run: sudo apt-get update && sudo apt-get install -y --no-install-recommends ffmpeg fonts-noto-cjk
      - run: npm ci
      - run: npx hyperframes browser ensure
      - name: 確認環境可以算圖
        run: npx hyperframes doctor --json | jq -e '.renderReady == true'
      - name: 靜態與瀏覽器檢查
        run: npx hyperframes check "$PROJECT" --strict --snapshots --no-cache
      - name: 上傳檢查報告與截圖
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: check-report
          path: ${{ env.PROJECT }}/.hyperframes/artifacts/
          include-hidden-files: true
          if-no-files-found: warn

  render:
    if: github.event_name == 'push'
    needs: check
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: npm
      - run: sudo apt-get update && sudo apt-get install -y --no-install-recommends ffmpeg fonts-noto-cjk
      - run: npm ci
      - run: npx hyperframes browser ensure
      - run: npx hyperframes render "$PROJECT" --strict-all --quality high --output out/release-note.mp4
      - run: bash scripts/verify-video.sh out/release-note.mp4 1280 720 12 30 silent
      - uses: actions/upload-artifact@v7
        with:
          name: release-note
          path: out/release-note.mp4
          if-no-files-found: error
```

範例用 `v7` 標籤方便閱讀（查證當日的最新主版本），導入時請改成公司核准版本的 commit SHA。`include-hidden-files: true` 不能省，因為報告放在 `.hyperframes/`，預設不會上傳隱藏目錄。

### 17.3 GitLab CI

直接在自建映像檔（[18.1 節](#181-建立映像檔)）內執行，**不需要** Docker-in-Docker 與特權模式：

```yaml
# .gitlab-ci.yml：直接在自建映像檔裡執行，不需要 Docker-in-Docker
default:
  image:
    name: registry.example.com/media/hf-render:0.10.60
    entrypoint: [""]
  interruptible: true

variables:
  PROJECT: videos/release-note
  HYPERFRAMES_CONFIG_DIR: /tmp/hf-config

stages: [check, render]

video-check:
  stage: check
  timeout: 15 minutes
  rules:
    - changes: ["videos/**/*"]
  script:
    - hyperframes check "$PROJECT" --strict --snapshots --no-cache
  artifacts:
    when: always
    expire_in: 14 days
    paths: ["$PROJECT/.hyperframes/artifacts/"]

video-render:
  stage: render
  timeout: 30 minutes
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes: ["videos/**/*"]
  script:
    - hyperframes render "$PROJECT" --strict-all --quality high --output out/release-note.mp4
    - bash scripts/verify-video.sh out/release-note.mp4 1280 720 12 30 silent
  artifacts:
    expire_in: 30 days
    paths: [out/release-note.mp4]
```

只確認 YAML 可解析。導入時請用專案的 CI Lint 功能驗證。

### 17.4 Azure Pipelines

```yaml
trigger:
  branches: { include: [main] }
  paths: { include: [videos] }
pr:
  paths: { include: [videos] }

pool:
  vmImage: ubuntu-24.04

variables:
  PROJECT: videos/release-note
  HYPERFRAMES_NO_TELEMETRY: "1"
  HYPERFRAMES_NO_UPDATE_CHECK: "1"

steps:
  - task: NodeTool@0
    inputs: { versionSpec: "24.x" }
  - script: |
      set -euo pipefail
      sudo apt-get update
      sudo apt-get install -y --no-install-recommends ffmpeg fonts-noto-cjk
      npm ci
      npx hyperframes browser ensure
      npx hyperframes doctor --json | jq -e '.renderReady == true'
    displayName: 準備環境
  - script: npx hyperframes check "$(PROJECT)" --strict --snapshots --no-cache
    displayName: 檢查
  - script: |
      set -euo pipefail
      npx hyperframes render "$(PROJECT)" --strict-all --quality high --output "$(Build.ArtifactStagingDirectory)/release-note.mp4"
      bash scripts/verify-video.sh "$(Build.ArtifactStagingDirectory)/release-note.mp4" 1280 720 12 30 silent
    displayName: 算圖與驗收
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  - publish: $(Build.ArtifactStagingDirectory)
    artifact: release-note
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
```

只確認 YAML 可解析，未在 Azure DevOps 執行。

### 17.5 Jenkins

```groovy
pipeline {
  agent {
    docker {
      image 'registry.example.com/media/hf-render:0.10.60'
      args '--entrypoint="" --shm-size=1g'
    }
  }
  options {
    timeout(time: 30, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }
  environment {
    PROJECT = 'videos/release-note'
    HYPERFRAMES_CONFIG_DIR = "${WORKSPACE_TMP}/hf-config"
  }
  stages {
    stage('Check') {
      steps { sh 'hyperframes check "$PROJECT" --strict --snapshots --no-cache' }
    }
    stage('Render') {
      when { branch 'main' }
      steps {
        sh 'hyperframes render "$PROJECT" --strict-all --quality high --output out/release-note.mp4'
        sh 'bash scripts/verify-video.sh out/release-note.mp4 1280 720 12 30 silent'
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'out/*.mp4,videos/**/.hyperframes/artifacts/**', allowEmptyArchive: true, defaultExcludes: false
    }
  }
}
```

這份 Jenkinsfile **尚未驗證**。導入前請用 Jenkins 的 Declarative Linter 檢查，並確認代理節點有 Docker Pipeline 外掛。

### 17.6 讓審查者看得到畫面

審查者不會為了一張圖下載壓縮檔再解開。建議：

1. 在 Pull Request 範本加入「規格表、審查圖、影響場景」三欄。
2. 檢查工作同時執行 `snapshot --review`，把三張圖列為獨立產物。
3. 模板有修改時，附上修改前後的比較：

```bash
npx hyperframes diff out/before.mp4 out/after.mp4 --json
npx hyperframes diff out/before.mp4 out/after.mp4 --range 4,9 --sbs
```

`diff` 的預設門檻是平均相似度 0.92、最差區塊 0.75。它回答「有沒有變」，不回答「變得對不對」。實測同一支影片相比回傳通過；標題被改掉的版本回報 `fail`，並指出最差的秒數與畫面區塊。

### 17.7 固定時程與批次

- 定期產生的影片，資料先通過 [8.6 節](#86-送進佇列前先驗證資料) 的驗證再算圖。
- 批次輸出每輪使用新目錄，例如 `out/$CI_PIPELINE_ID/`，避免驗到舊檔。
- 批次完成後檢查 JSON 結果：

```bash
npx hyperframes render --batch rows.json --strict-variables --json -o "out/{version}.mp4" > batch.json
jq -e '.failed == 0 and .completed == .total' batch.json
```

### 17.8 審查與驗證清單：CI/CD

| 檢查項目 | 怎麼驗證 |
|---|---|
| 管線真的會擋 | 用三個壞分支測試：無限循環、缺素材、對比不足 |
| 版本來自 lockfile | 使用 `npm ci`，日誌版本與 lockfile 相同 |
| 權限最小 | workflow 的 `permissions` 只有 `contents: read` |
| 失敗時有報告 | 失敗的執行可以下載檢查報告 |
| 成品可追溯 | 影片檔名或中繼資料能對回 commit |

---

## 第 18 章 容器化：Docker 與 Podman

> **本章結論**：把 CLI、Chrome、FFmpeg、字型固定在同一個映像檔，用一般使用者、唯讀檔案系統、無網路執行。這個組合已實測可以成功算圖，不需要特權，也不需要在容器裡再跑 Docker。

### 18.1 建立映像檔

`Containerfile`（Docker 使用時檔名改為 `Dockerfile`）：

```dockerfile
FROM docker.io/library/node:24-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg git ca-certificates curl unzip procps fonts-noto-cjk libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 libgbm1 libasound2 libpango-1.0-0 libcairo2 && rm -rf /var/lib/apt/lists/*
ENV HYPERFRAMES_NO_TELEMETRY=1 HYPERFRAMES_NO_UPDATE_CHECK=1 CI=1
RUN npm i -g hyperframes@0.10.60
USER node
RUN hyperframes browser ensure
WORKDIR /work
ENTRYPOINT ["hyperframes"]
```

```bash
podman build -t registry.example.com/media/hf-render:0.10.60 .
podman run --rm registry.example.com/media/hf-render:0.10.60 doctor --json | jq .renderReady
```

| 設計 | 理由 |
|---|---|
| 固定 `hyperframes@0.10.60` | 映像檔標籤與內容一致 |
| 建置時就執行 `browser ensure` | 執行時不需要網路 |
| 切換到 `USER node` 之後才下載瀏覽器 | 檔案屬於執行身分 |
| 安裝 `fonts-noto-cjk` | 避免漏掉字型宣告時整片方框；正式影片仍應自帶字型 |

正式環境再把基底映像檔改成固定摘要（`@sha256:…`），並由公司的映像檔掃描流程檢查。

### 18.2 以最小權限執行

```bash
podman run --rm --network none --read-only \
  --cap-drop all --security-opt no-new-privileges \
  --shm-size 512m --memory 3g \
  --tmpfs /tmp:rw,size=4g --tmpfs /home/node/.local \
  -e HYPERFRAMES_CONFIG_DIR=/tmp/config \
  -e HYPERFRAMES_RENDER_LOCK_DIR=/tmp/locks \
  -v "$PWD/release-note:/work:ro" -v "$PWD/out:/out" \
  registry.example.com/media/hf-render:0.10.60 \
  render /work --strict-all --output /out/release-note.mp4
```

這組設定已用貫穿範例實測成功。過程中遇到的兩個狀況：

| 訊息 | 原因 | 處理 |
|---|---|---|
| `ENOENT: mkdir …/.cache/hyperframes/locks` | 唯讀檔案系統無法建立鎖檔 | 設定 `HYPERFRAMES_RENDER_LOCK_DIR` |
| `EROFS`，提到 `recordRenderSuccess` | 專案以唯讀掛載，無法寫入紀錄 | 可忽略，影片正常產生 |

`--network none` 同時是一項檢查：算得出來，就證明專案沒有依賴外部資源。

SELinux 啟用時，掛載參數請加上 `:Z`。

### 18.3 Compose

`compose.yaml` 已不需要 `version:` 欄位：

```yaml
services:
  render:
    image: registry.example.com/media/hf-render:0.10.60
    command: ["render", "/work", "--strict-all", "--output", "/out/release-note.mp4"]
    network_mode: none
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    shm_size: 1gb
    tmpfs: ["/tmp:size=4g", "/home/node/.local"]
    environment:
      HYPERFRAMES_CONFIG_DIR: /tmp/config
      HYPERFRAMES_RENDER_LOCK_DIR: /tmp/locks
    volumes:
      - ./release-note:/work:ro
      - ./out:/out
```

```bash
podman compose run --rm render     # 或 docker compose run --rm render
```

只確認 YAML 可解析，未實際啟動。

### 18.4 Podman Quadlet 與排程

`~/.config/containers/systemd/hf-render.container`：

```ini
# ~/.config/containers/systemd/hf-render.container（rootless）
[Unit]
Description=HyperFrames one-shot render

[Container]
Image=registry.example.com/media/hf-render:0.10.60
Exec=render /work --strict-all --output /out/release-note.mp4
Volume=%h/videos/release-note:/work:ro,Z
Volume=%h/videos/out:/out:Z
Tmpfs=/tmp:rw,size=4g
Tmpfs=/home/node/.local
Environment=HYPERFRAMES_CONFIG_DIR=/tmp/config HYPERFRAMES_RENDER_LOCK_DIR=/tmp/locks
Network=none
ReadOnly=true
DropCapability=all
NoNewPrivileges=true
ShmSize=1g
UserNS=keep-id:uid=1000,gid=1000

[Service]
Type=oneshot
TimeoutStartSec=1800
```

`~/.config/systemd/user/hf-render.timer`：

```ini
# ~/.config/systemd/user/hf-render.timer
[Unit]
Description=Render every Monday morning

[Timer]
OnCalendar=Mon *-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl --user daemon-reload
systemctl --user start hf-render.service
systemctl --user enable --now hf-render.timer
loginctl enable-linger "$USER"     # 未登入時也要執行；請先確認公司政策允許
```

設定檔已用 Quadlet 產生器試跑通過，排程本身未實測。更多 Podman 說明見[Podman 使用教學]({{< relref "/posts/教學/工具/Podman使用教學.md" >}})。

### 18.5 內建的 Docker 模式

| 比較 | `render --docker` | 自建映像檔 |
|---|---|---|
| 適合 | 開發者本機，想要一致的環境 | CI、伺服器、叢集 |
| 需要 | 本機有 Docker | 任何容器執行環境 |
| 網路 | 使用預設網路，可以連外 | 自行決定，可完全斷網 |
| 權限控制 | 由 CLI 決定 | 完全自訂 |

不要在容器或 CI 工作內再執行 `render --docker`。那需要掛載 Docker socket，等於把主機管理權交給影片專案。`--docker` 未實測。

### 18.6 常見問題

| 現象 | 原因 | 處理 |
|---|---|---|
| Chrome 當掉或白畫面 | `/dev/shm` 預設只有 64 MB | `--shm-size 512m` 以上 |
| 算圖中途被終止 | 記憶體不足 | 提高上限，或設 `PRODUCER_LOW_MEMORY_MODE=true` |
| 自動模式選錯 | CLI 讀到的是主機記憶體，不是容器上限 | 在容器內明確指定低記憶體模式與 `--workers` |
| 輸出檔無法寫入 | 掛載目錄不屬於 UID 1000 | 調整目錄擁有者，不要改用 root |
| 結果與本機略有不同 | 字型或瀏覽器版本不同 | 以容器結果為準，本機只用來預覽 |

### 18.7 審查與驗證清單：容器

| 檢查項目 | 怎麼驗證 |
|---|---|
| 非 root 執行 | `podman run --rm --entrypoint id <映像檔>` 顯示 `uid=1000` |
| 斷網可以算圖 | 以 [18.2 節](#182-以最小權限執行) 的指令執行成功 |
| 沒有掛載 Docker socket | 搜尋 `docker.sock`，應無結果 |
| 映像檔可追溯 | 標籤含 HyperFrames 版本，並記錄摘要 |
| 中文正常 | 用容器截一張中文畫面檢視 |

---

## 第 19 章 Kubernetes 與雲端算圖

> **本章結論**：算圖是「做完就結束」的工作，用 Job 或 CronJob，不要用常駐服務。量不大時單機最便宜；要用雲端之前，先確認資料能不能外送，再談速度與成本。

### 19.1 選擇執行環境

```mermaid
flowchart TD
    Q1{"素材可以離開公司嗎？"} -->|"不可以"| Q2{"每天超過單機容量嗎？"}
    Q2 -->|"沒有"| L["單機或 CI 執行器"]
    Q2 -->|"超過"| K["內部 Kubernetes Job"]
    Q1 -->|"可以"| Q3{"已有雲端維運團隊嗎？"}
    Q3 -->|"沒有"| H["HeyGen Cloud"]
    Q3 -->|"AWS"| A["Lambda 分散式算圖"]
    Q3 -->|"GCP"| G["Cloud Run 分散式算圖"]
```

| 環境 | 優點 | 代價 |
|---|---|---|
| 單機或 CI | 最簡單，資料不外流 | 受單機速度限制 |
| Kubernetes | 可排隊、可限制資源 | 要管理映像檔與儲存空間 |
| HeyGen Cloud | 不用管理基礎設施 | 專案與素材上傳到第三方 |
| Lambda、Cloud Run | 長片可切段平行處理 | 需管理權限、費用與清理 |

### 19.2 Kubernetes Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hf-render-release-note
  labels: { app.kubernetes.io/name: hf-render }
spec:
  backoffLimit: 1
  activeDeadlineSeconds: 1800
  ttlSecondsAfterFinished: 86400
  template:
    metadata:
      labels: { app.kubernetes.io/name: hf-render }
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        seccompProfile: { type: RuntimeDefault }
      initContainers:
        # 專案含多層資料夾與二進位素材，請打包成映像檔，不要塞進 ConfigMap
        - name: project
          image: registry.example.com/media/release-note-src:2.4.0
          command: ["sh", "-c", "cp -R /project/. /work/"]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 128Mi }
          volumeMounts:
            - { name: work, mountPath: /work }
      containers:
        - name: render
          image: registry.example.com/media/hf-render:0.10.60
          args: ["render", "/work", "--strict-all", "--quality", "high", "--workers", "2", "--output", "/out/release-note.mp4"]
          env:
            - { name: HYPERFRAMES_CONFIG_DIR, value: /tmp/config }
            - { name: HYPERFRAMES_RENDER_LOCK_DIR, value: /tmp/locks }
            - { name: PRODUCER_RESTRICT_PAGE_NETWORK, value: "true" }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          resources:
            requests: { cpu: "2", memory: 3Gi, ephemeral-storage: 4Gi }
            limits: { memory: 4Gi, ephemeral-storage: 8Gi }
          volumeMounts:
            - { name: work, mountPath: /work }
            - { name: out, mountPath: /out }
            - { name: tmp, mountPath: /tmp }
            - { name: state, mountPath: /home/node/.local }
            - { name: shm, mountPath: /dev/shm }
      volumes:
        - { name: work, emptyDir: { sizeLimit: 2Gi } }
        - { name: tmp, emptyDir: { sizeLimit: 6Gi } }
        - { name: state, emptyDir: {} }
        - { name: shm, emptyDir: { medium: Memory, sizeLimit: 1Gi } }
        - name: out
          persistentVolumeClaim: { claimName: hf-output }
```

| 設計 | 理由 |
|---|---|
| 專案打包成映像檔，由 init container 複製 | ConfigMap 有 1 MiB 上限，也無法表示多層目錄 |
| `/dev/shm` 使用記憶體型 `emptyDir` | Chrome 需要共享記憶體；用量計入記憶體上限 |
| 不設定 CPU 上限 | 避免被節流而逾時；若叢集規定必填，請放寬逾時 |
| `backoffLimit: 1` | 內容錯誤重跑也不會好 |
| `ttlSecondsAfterFinished` | 自動清理完成的工作 |

### 19.3 禁止網路存取

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: hf-render-no-network
spec:
  podSelector:
    matchLabels: { app.kubernetes.io/name: hf-render }
  policyTypes: [Ingress, Egress]
  # 沒有列出任何規則＝進出全部拒絕。素材必須已經在專案內
```

NetworkPolicy 需要叢集的網路外掛支援才會生效。請進入測試 Pod 實際連線一次，確認真的被擋。

### 19.4 定期執行 CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hf-render-weekly
spec:
  schedule: "0 6 * * 1"
  timeZone: Asia/Taipei
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 3600
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  jobTemplate:
    spec:
      backoffLimit: 1
      activeDeadlineSeconds: 1800
      template:
        metadata:
          labels: { app.kubernetes.io/name: hf-render }
        spec:
          restartPolicy: Never
          automountServiceAccountToken: false
          securityContext:
            runAsNonRoot: true
            runAsUser: 1000
            fsGroup: 1000
            seccompProfile: { type: RuntimeDefault }
          containers:
            - name: render
              image: registry.example.com/media/weekly-report:1.0.0
              args: ["render", "/project", "--strict-all", "--output", "/out/weekly.mp4"]
              env:
                - { name: HYPERFRAMES_CONFIG_DIR, value: /tmp/config }
                - { name: HYPERFRAMES_RENDER_LOCK_DIR, value: /tmp/locks }
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities: { drop: ["ALL"] }
              resources:
                requests: { cpu: "2", memory: 3Gi }
                limits: { memory: 4Gi }
              volumeMounts:
                - { name: out, mountPath: /out }
                - { name: tmp, mountPath: /tmp }
                - { name: state, mountPath: /home/node/.local }
                - { name: shm, mountPath: /dev/shm }
          volumes:
            - { name: tmp, emptyDir: { sizeLimit: 6Gi } }
            - { name: state, emptyDir: {} }
            - { name: shm, emptyDir: { medium: Memory, sizeLimit: 1Gi } }
            - name: out
              persistentVolumeClaim: { claimName: hf-output }
```

三份資源都通過 `kubeconform -strict` 結構驗證，**未部署到實際叢集**。叢集觀念與操作見[Kubernetes 教學手冊]({{< relref "/posts/教學/工具/Kubernetes教學手冊.md" >}})。

GPU 節點、Helm 封裝與多租戶配額不在本章範圍；一般 2D 影片不需要 GPU，只有大量 WebGL 時才值得評估。

### 19.5 HeyGen Cloud

```bash
npx hyperframes cloud render . --dry-run            # 只列出會上傳的檔案
npx hyperframes cloud render . --quality high -o out/cloud.mp4
npx hyperframes cloud get <render-id> --json
```

送出前逐項確認：

| 檢查 | 原因 |
|---|---|
| 看過 `--dry-run` 清單 | 專案內的檔案會打包上傳；用 `.hyperframesignore` 排除不需要的 |
| 沒有超過 190 MiB 的媒體檔 | 大型媒體會改放到**公開、未簽章的網址**，知道網址就能下載 |
| 明確指定畫質 | 雲端預設是 `standard`，本機預設是 `looks`，結果不同 |
| 回呼網址使用 HTTPS 並驗證來源 | `--callback-url` 是公開端點 |

### 19.6 AWS Lambda

```bash
npx hyperframes lambda policies role > iam-role.json      # 先交給資安審查
npx hyperframes lambda deploy --region ap-northeast-1 --concurrency 20
npx hyperframes lambda render . --width 1280 --height 720 --wait
npx hyperframes lambda render-batch . --batch rows.jsonl --width 1280 --height 720 --dry-run
npx hyperframes lambda destroy
```

- 需要 AWS SAM CLI 與部署權限；`--width`、`--height` 為必填。
- 只支援 SDR，單一函式最長 15 分鐘，由 `--chunk-size` 控制每段格數。
- `destroy` 會保留 S3 儲存桶，請另外依保存政策處理，否則會持續計費。
- 批次檔是 JSONL，每行一筆 `{"outputKey":"…","variables":{…}}`，與本機的 JSON 陣列格式不同。

### 19.7 Google Cloud Run

```bash
npx hyperframes cloudrun deploy --project my-gcp-project --region asia-east1 --max-instances 20
npx hyperframes cloudrun render . --width 1280 --height 720 --wait
npx hyperframes cloudrun destroy --project my-gcp-project
```

與 Lambda 相反，Cloud Run 的 `destroy` **會刪除儲存桶與裡面的影片**。執行前先備份並取得核准。`--max-instances` 預設 100，請依預算調低。

19.5 到 19.7 節只核對官方文件與 `--help`，全部**未實測**，費用請以各平台試算為準。

### 19.8 成本估算

不要拿別人的數字，用自己的模板量：

1. 選三支代表性影片：最短、最常見、最複雜。
2. 各算三次，記錄時間、CPU 與記憶體尖峰。
3. 每月成本 = 月支數 × 平均算圖時間 × 單位時間費用 ＋ 儲存 ＋ 傳輸 ＋ **人工審查時間**。

多數團隊的瓶頸是人工審查，不是算圖。先改善模板與審查圖，通常比加機器有效。

### 19.9 審查與驗證清單：叢集與雲端

| 檢查項目 | 怎麼驗證 |
|---|---|
| 網路限制有效 | 在同標籤的測試 Pod 內嘗試對外連線，應失敗 |
| 資源設定合理 | 對照容量測試的尖峰值，保留 30% 餘裕 |
| 上傳內容經過核准 | `--dry-run` 清單附在工單 |
| 權限最小化 | IAM 原則由資安審過，移除未使用權限 |
| 有清理計畫 | 指定儲存桶保存期限與負責人 |
| 有預算告警 | 觸發一次測試告警 |

---

## 第 20 章 安全

> **本章結論**：composition 是會在瀏覽器執行的程式碼，請用看待程式碼的方式看待它。最有效的三道防線是：不接受外部 HTML、算圖時斷網、憑證不進算圖環境。

### 20.1 威脅與對策

| 威脅 | 例子 | 對策 | 驗證 |
|---|---|---|---|
| 惡意 composition | 腳本讀取內網服務並畫在影片上 | 只接受模板編號與變數；斷網算圖 | 放一個連外請求，確認失敗 |
| 變數注入 | 標題含 `<img onerror=…>` | 用 `data-var-text`、`textContent` | 傳入標記字串，畫面應顯示原文 |
| 路徑跳脫 | 引用專案外的檔案 | `--refuse-outside-files`，唯讀掛載 | 引用 `../secret.txt`，應被排除 |
| 憑證外洩 | `.env` 被打包上傳 | 專案目錄不放憑證；檢查 `--dry-run` | 掃描工具加人工檢視 |
| 供應鏈 | registry 區塊、Skill、npm 套件被竄改 | 固定版本、內部鏡像、審查差異 | lockfile 與雜湊 |
| 資源耗盡 | 超長影片塞滿磁碟 | 限制記憶體、磁碟與時間 | 用超長測試片確認會被終止 |
| 內容誤導 | AI 編造數字或仿冒真人 | 證據檔與具名核准 | 抽查來源 |

表中兩項已實測：把 `<b>測試</b><img src=x onerror=…>` 當作產品名稱傳入，畫面只顯示原文，沒有執行；引用 `../secret.png` 時，`lint` 回報 `invalid_parent_traversal_in_asset_path`。但是**未加嚴格旗標的 `render` 仍會算完**，只是少了那張圖，所以正式算圖要加 `--strict-all`。

### 20.2 瀏覽器沙箱

| 環境 | 沙箱預設 | 建議 |
|---|---|---|
| macOS、Windows、Linux 一般使用者 | 啟用 | 保持啟用 |
| Linux root | 不啟用 | 改用一般使用者 |
| 容器、雲端函式 | 不啟用 | 以容器本身的限制補強：非 root、唯讀、斷網、移除能力 |

`HYPERFRAMES_CHROME_SANDBOX=1` 可要求一定要有沙箱，做不到時會失敗而不是默默降級。初版手冊把 `--no-sandbox` 當成常見修法，**不建議**這麼做，請先修正執行身分。

### 20.3 憑證管理

HeyGen 憑證的讀取順序：環境變數 `HEYGEN_ACCESS_TOKEN` → 已登入的帳號 → `HEYGEN_API_KEY` → `HYPERFRAMES_API_KEY` → 已儲存的金鑰 → 專案 `.env`。

| 規則 | 正例 | 反例 |
|---|---|---|
| 個人使用互動登入 | `npx hyperframes auth login` | 多人共用一把金鑰 |
| CI 由密鑰服務注入 | 平台的 Secret 變數 | 寫在 YAML 或映像檔 |
| 本機算圖不帶憑證 | 算圖工作沒有任何雲端金鑰 | 檢查、算圖、上傳共用同一組權限 |
| 不顯示內容 | 只檢查變數是否存在 | `echo $HEYGEN_API_KEY` |

確認狀態用 `npx hyperframes auth status`，離職或設備汰換時執行 `auth logout`，並在 HeyGen 端撤銷。

### 20.4 哪些動作會把資料送出去

| 動作 | 送出什麼 | 控制方式 |
|---|---|---|
| `share`、`cloud`、MCP | 影片；`--include-source` 還包含原始碼與 Git 忽略的檔案 | Agent 權限中設為需要核准 |
| `media-use` 的 HeyGen 功能 | 文字、圖片、聲音 | 資料分級後才允許 |
| `snapshot --describe` | 每張畫面送到 Gemini | 禁用 |
| `capture`（未加 `--skip-vision`） | 可能送出圖片做描述 | 一律加上旗標 |
| 遙測與回饋 | 使用資訊 | 關閉，見 [2.6 節](#26-遙測更新與隱私設定) |
| 未打包的字型 | 向 Google Fonts 下載 | 自帶字型並斷網算圖 |

### 20.5 素材、授權與 AI 內容

- 圖片、音樂、字型、影片都要記錄來源、授權範圍與到期日，並與專案一起保存。
- 個人資料預設遮蔽。截圖請在測試環境用假資料重拍，不要事後加馬賽克。
- 使用真人聲音複製或虛擬人像，必須取得當事人書面同意，並依公司規範標示為 AI 產生。
- 法規與平台的揭露規定會變，本手冊不列條文，請由法務確認。

### 20.6 漏洞通報與更新

HyperFrames 的安全政策要求透過 GitHub Security Advisories 私下通報，不要開公開 Issue。官方說明的目標是 48 小時內確認收到、7 天內提出修正或緩解計畫，並支援 0.x 版本。

團隊應訂閱上游的安全公告；修正版發布後，依 [24.2 節](#242-版本升級流程) 的流程升級。

### 20.7 審查與驗證清單：安全

| 檢查項目 | 怎麼驗證 |
|---|---|
| 不接受外部 HTML | 檢視輸入介面並嘗試上傳 |
| 變數不會被當成標記 | 傳入 `<b>測試</b>`，畫面顯示原文 |
| 沒有憑證 | 用公司的密鑰掃描工具掃專案與映像檔 |
| 斷網可算圖 | [18.2 節](#182-以最小權限執行) |
| 外送行為有核准 | 對照 [20.4 節](#204-哪些動作會把資料送出去)，逐項有負責人 |
| 素材授權完整 | 抽查五個檔案，都能找到授權紀錄 |

---

## 第 21 章 效能與監控

> **本章結論**：先量測，再改畫面，最後才加硬體。預覽卡頓不代表成品會卡；算圖慢多半是「每一格太難畫」或「格數太多」，不是編碼。

### 21.1 找出瓶頸

算圖結束時會印出各階段時間，這是最好的起點：

```text
212.9 KB · 1.0s video · rendered in 12.1s
screenshot capture · software gpu · compile 0.3s · extract 0.0s · audio 0.0s · setup 1.1s · capture 10.0s · assemble 0.2s
```

| 哪一段最長 | 代表什麼 | 先做什麼 |
|---|---|---|
| `capture` | 每格繪製太慢或格數太多 | 簡化模糊與陰影、降低 fps、確認擷取路徑 |
| `extract` | 正在拆解來源影片 | 先裁切來源，尺寸不要超過需要 |
| `encode` | 編碼慢 | WebM 屬正常；草稿改用 MP4 |
| `setup` | 頁面載入慢 | 縮小素材，移除外部請求 |

### 21.2 降低負擔的方法

| 方法 | 正例 | 反例 | 驗證 |
|---|---|---|---|
| 少用大面積模糊 | 靜態模糊背景先輸出成圖片 | 多層 `backdrop-filter: blur()` 同時移動 | 修改前後各算同一段 |
| 只動位移、縮放、透明度 | `x`、`scale`、`opacity` | 動 `width`、`top` | `lint` 的 `gsap_non_transform_motion` |
| 素材接近實際尺寸 | 1080p 畫布用 2 倍圖 | 8K 照片縮小顯示 | 檢查圖片像素 |
| 降低不必要的 fps | 文字說明片用 24 或 30 | 一律 60 | 檔案格數 |
| 長片拆段 | 各段獨立算圖與審查 | 30 分鐘單一檔案 | 單段失敗可重算 |

官方有一個實測案例：同一畫面只差一行 CSS，算圖由 25.0 秒降到 9.8 秒，且像素比對沒有差異。你的專案不一定有這種幅度，但說明**先改畫面**的效益可能高於加機器。

預覽卡頓時，直接看草稿成品判斷動作，不要用卡頓的預覽決定節奏：

```bash
npx hyperframes render --start 4 --end 9 --quality draft -o out/part.mp4
```

### 21.3 平行度與記憶體

- `--workers` 預設自動，每個 worker 都會啟動獨立的 Chrome。數字越大不一定越快。
- 主機記憶體 8 GB 以下會自動改用低記憶體模式。容器內請明確指定，因為它讀到的是主機的記憶體。
- 同一個帳號一次只算一支影片，後來的會排隊。這是保護，不是當機。
- 暫存目錄空間不足時，用 `--frames-cache-dir` 換到大的磁碟。

用自己的模板找出最佳設定：

```bash
npx hyperframes benchmark --runs 3 --json > benchmark.json
```

以 5 秒、720p 的卡片範例實測（每組只跑一次，僅供參考）：

| 設定 | 時間 | 檔案 |
|---|---|---|
| 30 fps、`draft`、2 個 worker | 6.5 秒 | 59 KB |
| 30 fps、`standard`、2 個 worker | 5.4 秒 | 37 KB |
| 30 fps、`high`、2 個 worker | 5.2 秒 | 46 KB |
| 30 fps、`standard`、4 個 worker | 4.8 秒 | 37 KB |
| 60 fps、`standard`、4 個 worker | 6.5 秒 | 60 KB |

`draft` 排在第一個，時間包含暖機，所以反而最慢；它的檔案也比 `standard` 大，因為選的是快速壓縮。worker 加倍只快約一成。這正是不能只看一次數據的原因。

比較時一次只改一個變數，至少跑三次取中位數，並寫下機器規格。

### 21.4 要監控的指標

| 指標 | 為什麼 | 告警建議 |
|---|---|---|
| 每秒影片所需算圖時間 | 排除長度差異，最能看出退化 | 比同模板近 20 次中位數多 50% |
| 失敗率，依錯誤代碼分組 | 分辨環境問題與內容問題 | 連續 3 次相同代碼 |
| 佇列等待時間 | 容量是否足夠 | 超過服務目標 |
| 磁碟與記憶體尖峰 | 預防中途被終止 | 使用率超過 80% |
| 審查退件率與原因 | 品質改善的依據 | 每月檢討 |
| 等待人工審查的時間 | 通常是真正的瓶頸 | 超過約定工作天 |

門檻是建議值，請以自己的歷史資料調整。

### 21.5 結構化紀錄

每次算圖寫一筆 JSON，方便匯入既有的紀錄系統：

```bash
#!/usr/bin/env bash
# 用途：執行算圖並輸出一行 JSON 紀錄；用法：render-log.sh <專案> <輸出>
set -uo pipefail
project=$1; output=$2
start=$(date +%s)
npx hyperframes render "$project" --strict-all --quality high -o "$output" > render.log 2>&1
code=$?
seconds=$(( $(date +%s) - start ))
video=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$output" 2>/dev/null || true)
jq -nc --arg project "$project" --arg commit "$(git rev-parse --short HEAD 2>/dev/null || echo none)" \
  --arg video "${video:-0}" --argjson code "$code" --argjson seconds "$seconds" \
  '{event:"render", project:$project, commit:$commit, exit_code:$code, render_seconds:$seconds, video_seconds:($video|tonumber)}'
exit "$code"
```

不要把變數內容寫進紀錄。變數可能含姓名或未公開數字，只記錄資料列編號即可。

### 21.6 審查與驗證清單：效能

| 檢查項目 | 怎麼驗證 |
|---|---|
| 有基準值 | `benchmark.json` 與機器規格一起保存 |
| 修改真的變快 | 前後各三次，比較中位數 |
| 畫面沒有改變 | `npx hyperframes diff` 通過 |
| 告警會觸發 | 讓一次算圖失敗，確認收到通知 |
| 紀錄沒有個資 | 抽查紀錄內容 |

---

## 第 22 章 疑難排解

> **本章結論**：先跑 `doctor`、`lint`、`check` 三個指令，八成的問題會直接告訴你原因。剩下的用「換環境、換素材、縮短範圍」三步縮小範圍，不要讓 Agent 反覆猜。

### 22.1 排查順序

```bash
npx hyperframes doctor --json | jq '{renderReady, warnings}'   # 1 環境
npx hyperframes lint                                            # 2 結構
npx hyperframes check --strict --no-cache                       # 3 畫面
npx hyperframes snapshot --at 4.5 --no-end                      # 4 只看出錯的那一刻
npx hyperframes render --start 4 --end 5 --debug -o out/t.mp4   # 5 縮小範圍並保留診斷資料
```

以下 50 題依症狀分類。「依據」欄說明可信度，標示見[可信度標記](#可信度標記)。

### 22.2 環境與安裝

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 1 | `No composition found` | 沒有 `index.html`，或根節點缺 `data-composition-id` | 對照 [6.6 節](#66-根節點屬性) | 官方 |
| 2 | `ffmpeg_not_found` | 未安裝或不在 PATH | 安裝後重開終端機 | 官方 |
| 3 | `chrome_not_found` | 尚未下載瀏覽器 | `browser ensure`；下載損毀加 `--force` | 官方 |
| 4 | `node_version_unsupported` | Node.js 低於 22.19 | 升級 Node.js | 官方 |
| 5 | 同一指令突然行為不同 | `npx` 抓到新版 | 固定版本，見 [2.5 節](#25-固定版本) | 官方 |
| 6 | 算圖一直等待 | 同帳號有另一支正在算 | 等待，或加 `--no-wait` 立即失敗 | 官方 |
| 7 | `--docker` 無法啟動 | Docker 未啟動或沒有權限 | `docker info`；改用 [18.2 節](#182-以最小權限執行) | 官方 |
| 8 | 唯讀容器出現 `ENOENT … locks` | 無法建立鎖檔 | `HYPERFRAMES_RENDER_LOCK_DIR=/tmp/locks` | 實測 |

### 22.3 畫面、素材與媒體

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 9 | 預覽影片全黑，成品正常 | 瀏覽器不支援 HEVC 等編碼 | 確認沒有加 `--no-proxy`，等待替代檔產生 | 官方 |
| 10 | 圖片在中段空白 | 使用 `loading="lazy"` | 移除該屬性 | 建議 |
| 11 | 中文變方框或字體不對 | 沒有宣告字型檔 | `@font-face` 加上專案內的檔案 | 實測 |
| 12 | 成品沒有聲音 | `<audio>` 缺 `id`，或影片未標示有聲音 | 見 [9.1 節](#91-影片素材) | 官方 |
| 13 | 聲音與畫面不同步 | 自行呼叫播放 | 改用時間屬性 | 實測 |
| 14 | 透明影片變黑底 | 頁面仍有背景色，或播放器不支援 | 檢查 `alpha_mode` 與背景設定 | 實測 |
| 15 | `--hdr` 的成品不是 HDR | 專案內沒有 HDR 素材 | 見 [10.4 節](#104-hdr-輸出) | 實測 |
| 16 | 去背很慢 | 沒有可用的 GPU | `remove-background --info`；先用短片段 | 官方 |
| 17 | 辨識不出中文 | 預設模型只懂英文 | `--language zh --model medium` | 官方 |

### 22.4 動畫與時間

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 18 | 動畫完全不動 | timeline 沒有註冊，或鍵名不同 | 對照三個名稱，見 [6.8 節](#68-場景與巢狀-composition) | 實測 |
| 19 | 每次算圖都先停 45 秒 | 框架在等不存在的 timeline | 註冊空 timeline，或加 `data-no-timeline` | 官方 |
| 20 | 影片比預期短或長 | 根節點 `data-duration` 不對 | 直接改該屬性；不需要用空動畫撐長度 | 官方 |
| 21 | 後面的場景全擠在開頭 | 相對時間寫錯，變成 0 | `timeline` 檢查；改用絕對秒數 | 官方 |
| 22 | 場景動作快一倍或錯位 | 場景 timeline 又被加進根 timeline | 移除 `add()` | 官方 |
| 23 | 最後一格看不到元素 | 結束時間不包含在內 | 延長片段，或提早完成動作 | 實測 |
| 24 | 元素蓋在錯誤的位置 | 以為軌道編號決定疊放 | 改用 `z-index` | 官方 |
| 25 | Lottie 不動 | 沒有加入 `window.__hfLottie` 陣列 | 使用 `push`，見 [7.5 節](#75-lottie-與-dotlottie) | 實測 |
| 26 | WebGL 場景跳動 | 自己計時 | 改用 `hf-seek` 的時間，見 [7.6 節](#76-threejstypegpu-與其他-webgl) | 實測 |
| 27 | 兩段動畫互相覆蓋 | 多個來源控制同一屬性 | 一個屬性只由一處控制 | 官方 |
| 28 | `check` 說畫面靜止，但其實有動 | 只變動濾鏡等細微效果 | 看截圖確認；補上可見的動作或說明理由 | 推測 |
| 29 | `check` 回報溢出，但是刻意的 | 檢查量測實際方框 | 最小範圍的豁免標記，見 [6.9 節](#69-刻意違反版面檢查時的標記) | 實測 |

### 22.5 算圖與效能

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 30 | 算圖很慢 | 畫面太複雜或 fps 太高 | [21.1 節](#211-找出瓶頸) | 官方 |
| 31 | 記憶體不足被終止 | worker 太多或素材太大 | `--workers 1`、`--low-memory-mode` | 官方 |
| 32 | worker 越多越慢 | 互相搶 CPU | 用 `benchmark` 找最佳值 | 建議 |
| 33 | 硬體編碼畫質較差 | 同位元率下效率較低 | 交付版不加 `--gpu` | 建議 |
| 34 | 檔案損壞或長度不足 | 中途被中斷 | 用驗收腳本攔截後重算 | 實測 |
| 35 | 成品與預覽不同 | 字型、瀏覽器或 GPU 不同 | 以固定容器的結果為準 | 官方 |
| 36 | 設定逾時卻沒有效果 | 單位弄錯 | `--browser-timeout` 是秒 | 官方 |

### 22.6 批次、CI 與雲端

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 37 | `Aborting batch due to variable issues` | 資料列有未宣告的鍵 | 移除，或補上宣告 | 實測 |
| 38 | 批次成功但內容都一樣 | 場景用 `getVariables()` 讀主檔變數 | [8.3 節](#83-變數的作用範圍) | 實測 |
| 39 | 驗收通過，內容卻是舊的 | 驗到上一輪檔案 | 每輪使用新目錄 | 實測 |
| 40 | 本機通過，CI 失敗 | 字型或版本不同 | 兩邊使用同一映像檔 | 建議 |
| 41 | 有警告但 CI 是綠燈 | 沒開嚴格模式 | `--strict`、`--strict-all` | 實測 |
| 42 | CI 沒有上傳報告 | 隱藏目錄被忽略 | `include-hidden-files: true` | 官方 |
| 43 | CronJob 漏跑 | 排程時資源不足 | 放寬 `startingDeadlineSeconds` | 建議 |
| 44 | Lambda 逾時 | 每段太長 | 調小 `--chunk-size` | 未實測 |
| 45 | 上傳失敗卻顯示成功 | 腳本吞掉錯誤 | `set -euo pipefail`，移除 `\|\| true` | 建議 |

### 22.7 AI 協作

| # | 症狀 | 原因 | 處理 | 依據 |
|---|---|---|---|---|
| 46 | Agent 找不到 `/pr-to-video` 等 Skill | 已整併 | 改用 `/hyperframes`，見 [13.2 節](#132-舊名稱對照) | 官方 |
| 47 | Agent 反覆修同一個錯 | 問題在素材或環境 | 停下來，人工跑 [22.1 節](#221-排查順序) | 建議 |
| 48 | 檢查變綠但畫面更糟 | 加了豁免標記 | 還原，並在規範檔禁止 | 建議 |
| 49 | 不相關的場景被改動 | 指令範圍不清楚 | 用「時間、位置、修改、保留」格式 | 建議 |
| 50 | 自動升級後行為改變 | 沒有固定版本 | 還原 lockfile，依 [24.2 節](#242-版本升級流程) 重來 | 建議 |

### 22.8 回報問題前的準備

準備一個能重現的最小專案：只留一個場景、一個素材，附上版本、作業系統、完整指令與錯誤代碼。公開回報前，先移除公司名稱、內部網址、截圖與變數內容。

### 22.9 審查與驗證清單：疑難排解

| 檢查項目 | 怎麼驗證 |
|---|---|
| 問題可以重現 | 另一台機器用同樣步驟得到同樣結果 |
| 真的修好了 | 原本失敗的指令現在通過 |
| 沒有繞過檢查 | 差異中沒有新增豁免標記或放寬門檻 |
| 有留下紀錄 | 原因與做法寫回團隊知識庫 |

---

## 第 23 章 團隊規範與撰寫風格

> **本章結論**：以下 70 條規則可以直接當團隊標準。標示「必」的 42 條建議列為合併條件，其餘依情境採用。每條都寫了怎麼驗證，沒有驗證方式的規則不應放進規範。

### 23.1 使用方式

編號固定，方便在 Pull Request 引用，例如：「違反 HF-ST-05，請改用 `z-index`。」等級「必」代表不符合就不合併，「建」代表可說明理由後例外。每條規則的完整說明與正反例，請看「詳見」欄。

### 23.2 結構規則（HF-ST）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-ST-01 | 必 | 根節點宣告識別碼、尺寸與長度 | `data-duration="12"` | `lint` | [6.6 節](#66-根節點屬性) |
| HF-ST-02 | 必 | 三個名稱一致 | 掛載點、根節點、timeline 鍵都是 `intro` | `lint` | [6.8 節](#68-場景與巢狀-composition) |
| HF-ST-03 | 必 | 計時元素有唯一 `id` | `intro-title` | `lint` 與人工 | [6.7 節](#67-計時元素屬性) |
| HF-ST-04 | 必 | 計時元素加上 `clip` | `class="clip"` | `lint` | [6.7 節](#67-計時元素屬性) |
| HF-ST-05 | 必 | 疊放用 `z-index` | `z-index: 3` | 人工 | [6.7 節](#67-計時元素屬性) |
| HF-ST-06 | 必 | 場景內容全部放在 `<template>` | 樣式與腳本都在內 | `lint` | [6.8 節](#68-場景與巢狀-composition) |
| HF-ST-07 | 建 | 超過三段就拆場景檔 | `compositions/changes.html` | `timeline` | [6.8 節](#68-場景與巢狀-composition) |
| HF-ST-08 | 建 | 用絕對秒數排場景 | `data-start="4"` | `timeline` | [3.7 節](#37-執行檢查) |
| HF-ST-09 | 必 | 豁免標記要寫理由 | 旁邊加註解 | 搜尋 `data-layout-` | [6.9 節](#69-刻意違反版面檢查時的標記) |
| HF-ST-10 | 建 | 沒有 timeline 時明確宣告 | `data-no-timeline` | 算圖不會先停 45 秒 | [6.6 節](#66-根節點屬性) |

### 23.3 動畫規則（HF-AN）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-AN-01 | 必 | timeline 建立時暫停 | `gsap.timeline({ paused: true })` | `lint` | [7.1 節](#71-gsap預設選擇) |
| HF-AN-02 | 必 | 不用無限循環 | `repeat: 3` | `lint` 警告 | [4.3 節](#43-三道關卡各擋什麼) |
| HF-AN-03 | 必 | 不用計時器與現在時間 | 不寫 `setTimeout`、`Date.now()` | `lint` | [5.5 節](#55-確定性從哪裡來) |
| HF-AN-04 | 必 | 亂數要有固定種子 | 自製種子函式 | 連算兩次比對 | [5.5 節](#55-確定性從哪裡來) |
| HF-AN-05 | 必 | 一個屬性只有一個控制者 | GSAP 或 CSS 擇一 | `lint` 與人工 | [7.12 節](#712-審查與驗證清單動畫) |
| HF-AN-06 | 建 | 只動位移、縮放、旋轉、透明度 | `x`、`opacity` | `lint` | [21.2 節](#212-降低負擔的方法) |
| HF-AN-07 | 建 | 用絕對時間定位 | `tl.to(a, {…}, 1.2)` | 人工 | [7.9 節](#79-編排實戰交錯進場與退場) |
| HF-AN-08 | 建 | 退場提早完成 | 5 秒片段在 4.8 秒前結束 | 截圖 4.9 秒 | [7.9 節](#79-編排實戰交錯進場與退場) |
| HF-AN-09 | 必 | 場景 timeline 不加進根 timeline | 各自註冊 | 搜尋 `.add(` | [6.8 節](#68-場景與巢狀-composition) |
| HF-AN-10 | 建 | 重要動作寫成斷言 | `appearsBy` | `check` | [4.4 節](#44-用動作斷言把規格寫成測試) |
| HF-AN-11 | 建 | 先找現成區塊再手刻 | `catalog --query` | Pull Request 說明 | [7.11 節](#711-善用-registry) |

### 23.4 素材與影音規則（HF-MD）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-MD-01 | 必 | 素材放在專案內 | `assets/logo.svg` | 斷網算圖 | [18.2 節](#182-以最小權限執行) |
| HF-MD-02 | 必 | 中文自帶字型檔 | `@font-face` | 截圖 | [3.3 節](#33-放入動畫函式庫與中文字型) |
| HF-MD-03 | 必 | 影片明確標示有無聲音 | `muted` | `lint` | [9.1 節](#91-影片素材) |
| HF-MD-04 | 必 | 不用腳本播放媒體 | 時間屬性 | `lint` | [9.1 節](#91-影片素材) |
| HF-MD-05 | 必 | 每個素材有授權紀錄 | `assets/LICENSES.md` | 抽查 | [20.5 節](#205-素材授權與-ai-內容) |
| HF-MD-06 | 必 | 字幕由人校對 | 校對者具名 | `REVIEW.md` | [9.9 節](#99-審查與驗證清單影音與字幕) |
| HF-MD-07 | 建 | 旁白時壓低配樂 | 音量曲線 | `volumedetect` | [9.3 節](#93-音訊與混音) |
| HF-MD-08 | 建 | 圖片不超過兩倍顯示尺寸 | 1080p 用 2160p 圖 | 檢查像素 | [21.2 節](#212-降低負擔的方法) |
| HF-MD-09 | 必 | 不用延遲載入 | 移除 `loading="lazy"` | 搜尋 | [22.3 節](#223-畫面素材與媒體) |
| HF-MD-10 | 建 | 大型素材另外保存 | Git LFS 或物件儲存 | repository 大小 | [24.4 節](#244-模板與素材治理) |

### 23.5 變數與批次規則（HF-VR）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-VR-01 | 必 | 變數用 `id` 宣告且有預設值 | `{"id":"version",…}` | `lint` | [8.1 節](#81-宣告變數) |
| HF-VR-02 | 必 | 自動化使用嚴格變數 | `--strict-variables` | 傳入錯字會失敗 | [8.5 節](#85-單次與批次覆寫) |
| HF-VR-03 | 必 | 外部文字不當成標記 | `data-var-text` | 傳入 `<b>` | [20.1 節](#201-威脅與對策) |
| HF-VR-04 | 必 | 每種組合看過畫面 | 測試版、正式版各一張 | 審查紀錄 | [4.5 節](#45-一個通過所有檢查卻仍然錯誤的案例) |
| HF-VR-05 | 建 | 用最長資料測版面 | 最長姓名 | `check` | [8.8 節](#88-審查與驗證清單變數與批次) |
| HF-VR-06 | 必 | 每輪輸出到新目錄 | `out/<編號>/` | 檢視腳本 | [8.7 節](#87-實測過的批次陷阱) |
| HF-VR-07 | 建 | 送出前驗證資料 | `check-variables.mjs` | 回傳 0 | [8.6 節](#86-送進佇列前先驗證資料) |

### 23.6 流程與 CI 規則（HF-CI）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-CI-01 | 必 | 固定版本並提交 lockfile | `"hyperframes": "0.10.60"` | `npm ci` | [2.5 節](#25-固定版本) |
| HF-CI-02 | 必 | 檢查使用嚴格模式 | `check --strict` | 壞分支會失敗 | [17.1 節](#171-管線設計) |
| HF-CI-03 | 必 | 正式算圖使用嚴格模式 | `render --strict-all` | 同上 | [11.3 節](#113-算圖指令-render) |
| HF-CI-04 | 必 | 成品經過驗收腳本 | `verify-video.sh` | 改錯參數會失敗 | [10.6 節](#106-成品驗收腳本) |
| HF-CI-05 | 必 | 失敗時保留報告 | `if: always()` | 下載一次 | [17.2 節](#172-github-actions) |
| HF-CI-06 | 建 | 合併後才算正式版 | `if: github.event_name == 'push'` | 看執行紀錄 | [17.1 節](#171-管線設計) |
| HF-CI-07 | 建 | 限制併發 | `concurrency` | 連續推送 | [17.1 節](#171-管線設計) |
| HF-CI-08 | 建 | 讀 JSON，不讀文字 | `--json` | 檢視腳本 | [11.5 節](#115-結束代碼與-json-輸出) |
| HF-CI-09 | 建 | craft 警告交給人判斷 | 報告貼到 Pull Request | 審查紀錄 | [4.3 節](#43-三道關卡各擋什麼) |

### 23.7 部署與安全規則（HF-SE）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-SE-01 | 必 | 容器以非 root 執行 | `USER node` | `id` | [18.7 節](#187-審查與驗證清單容器) |
| HF-SE-02 | 必 | 算圖時斷網 | `--network none` | 算圖成功 | [18.2 節](#182-以最小權限執行) |
| HF-SE-03 | 必 | 不掛載 Docker socket | — | 搜尋 `docker.sock` | [18.5 節](#185-內建的-docker-模式) |
| HF-SE-04 | 必 | 專案內沒有憑證 | 密鑰服務注入 | 掃描工具 | [20.3 節](#203-憑證管理) |
| HF-SE-05 | 必 | 不接受外部 HTML | 只收模板編號與變數 | 檢視 API | [16.4 節](#164-在服務內算圖) |
| HF-SE-06 | 必 | 外送動作需要核准 | `share`、`cloud` | 權限設定 | [20.4 節](#204-哪些動作會把資料送出去) |
| HF-SE-07 | 建 | 關閉遙測 | `HYPERFRAMES_NO_TELEMETRY=1` | `telemetry status` | [2.6 節](#26-遙測更新與隱私設定) |
| HF-SE-08 | 建 | 設定時間、記憶體與磁碟上限 | `activeDeadlineSeconds` | 用超長影片測試 | [19.2 節](#192-kubernetes-job) |
| HF-SE-09 | 建 | 雲端權限最小化 | 只給必要動作 | 權限檢視 | [19.6 節](#196-aws-lambda) |

### 23.8 AI 協作規則（HF-AI）

| 編號 | 等級 | 規則 | 範例 | 驗證 | 詳見 |
|---|---|---|---|---|---|
| HF-AI-01 | 必 | 先有規格表再動手 | 秒數與原文 | 規格檔存在 | [3.1 節](#31-先寫規格) |
| HF-AI-02 | 必 | 數字與事實來自檔案 | `facts.json` | 抽查證據 | [15.3 節](#153-以證據檔當作單一來源) |
| HF-AI-03 | 必 | 指定停止點 | 「交出審查圖後停止」 | 檢視提示詞 | [14.2 節](#142-通用骨架) |
| HF-AI-04 | 必 | 人重新執行檢查 | `check --no-cache` | 審查者的輸出 | [12.11 節](#1211-審查與驗證清單ai-協作) |
| HF-AI-05 | 必 | 對外影片具名核准 | `REVIEW.md` | 查紀錄 | [24.5 節](#245-品質分級與審查關卡) |
| HF-AI-06 | 建 | 規範檔保持一致 | `AGENTS.md` 與 `CLAUDE.md` | 比對內容 | [12.3 節](#123-專案規範檔) |
| HF-AI-07 | 建 | Skill 與外掛只裝一種 | 擇一 | 列出 Skill | [12.1 節](#121-四種接法) |
| HF-AI-08 | 建 | 至少兩人懂底層結構 | 輪流排錯 | 演練一次 | [第 6 章](#第-6-章-composition-結構) |

### 23.9 命名與程式風格（HF-NM）

| 編號 | 等級 | 規則 | 正例 | 反例 | 驗證 |
|---|---|---|---|---|---|
| HF-NM-01 | 建 | 識別碼用 kebab-case | `release-note` | `ReleaseNote1` | 人工 |
| HF-NM-02 | 必 | 元素識別碼加場景前綴 | `intro-title` | `title` | 搜尋重複 |
| HF-NM-03 | 建 | 變數用 camelCase | `accentColor` | `accent_color` | 人工 |
| HF-NM-04 | 建 | 檔案用途明確 | `changes.html` | `scene2-final.html` | 人工 |
| HF-NM-05 | 建 | 註解說明原因 | 「首格要當縮圖，所以不淡入」 | 「設定透明度」 | 人工 |
| HF-NM-06 | 建 | 腳本檢查回傳碼 | `set -euo pipefail` | 忽略失敗 | 靜態檢查 |

### 23.10 審查與驗證清單：團隊規範

| 檢查項目 | 怎麼驗證 |
|---|---|
| 「必」級規則已納入 Pull Request 範本 | 開啟範本確認 |
| 可自動檢查的都已自動化 | 對照「驗證」欄為 `lint`、`check` 的項目 |
| 例外有紀錄 | 抽查三個例外，都有理由與核准人 |
| 規範會更新 | 每次升級後檢查規則是否仍成立 |

---

## 第 24 章 企業導入、治理與維運

> **本章結論**：先用一個真實需求試行，證明「審查得動、更新得了」，再擴大。模板是會被重複使用的資產，要像程式一樣有負責人、版本、測試與退役日期。

### 24.1 導入階段

| 階段 | 目標 | 通過條件 | 停止條件 |
|---|---|---|---|
| 1 概念驗證 | 一支真實影片 | 需求方看過並可獨立審查 | 內容必須使用專業剪輯才能達成 |
| 2 試行 | 一個模板、五次更新 | 每次更新都不需要改程式結構 | 更新一次比重做還久 |
| 3 標準化 | 規範、CI、容器 | 壞的變更會被擋下 | 找不到模板負責人 |
| 4 推廣 | 第二個團隊使用 | 不靠原作者也能完成 | 支援量超過負荷 |
| 5 規模化 | 批次與監控 | 失敗可自動重跑，並有成本告警 | 人工審查成為瓶頸且無法分級 |

### 24.2 版本升級流程

HyperFrames 仍是 0.x，且一天可能發布多個版本，因此不要追最新版，改為固定週期升級（例如每月一次，安全修正除外）。

```mermaid
flowchart TD
    A["讀變更紀錄"] --> B["在分支升級並更新 lockfile"]
    B --> C["check --strict 跑全部模板"]
    C -->|"有新警告"| F["修正，或記錄理由"]
    F --> C
    C -->|"通過"| D["用舊版與新版各算一次核心模板"]
    D --> E["diff 比對並人工看差異"]
    E -->|"不可接受"| G["退回舊版並回報上游"]
    E -->|"可接受"| H["更新映像檔與規範後合併"]
```

```bash
npx hyperframes upgrade --check --json                 # 只檢查，不修改
npx hyperframes upgrade --project . --yes              # 更新 package.json 腳本中的固定版本
npm install --save-dev --save-exact hyperframes@<核准版本>
```

退回方式：還原 `package.json`、lockfile 與映像檔標籤三處，再執行一次驗收。

### 24.3 例行維護

| 頻率 | 工作 | 指令或產物 |
|---|---|---|
| 每次算圖前 | 確認環境 | `doctor --json` |
| 每週 | 檢查安全公告與失敗紀錄 | 上游 Security Advisories |
| 每月 | 評估升級、清理磁碟 | `clean --dry-run`，確認後再執行 `clean` |
| 每季 | 檢查模板是否過期、授權是否到期 | 模板清單 |
| 每半年 | 重新評估是否仍適用 | [25.1 節](#251-選型決策) |

`clean` 會刪除檔案。先看 `--dry-run` 的清單，確認沒有要保留的成品。

### 24.4 模板與素材治理

每個模板都附一份說明：

```markdown
# release-note 模板

- 用途：軟體版本發布，12 秒橫式
- 負責人：平台團隊（請填角色，不填個人資料）
- 變數：product、version、accent、channel
- 限制：每點說明最多 18 個中文字；不支援直式
- 最後驗證：HyperFrames 0.10.60，2026-12-22
- 退役條件：半年沒有使用，或品牌規範改版
```

| 資產 | 保存位置 | 規則 |
|---|---|---|
| 模板 | 獨立 repository，用標籤發版 | 使用者引用固定版本，不直接複製修改 |
| 品牌素材 | 集中管理，唯讀 | 更新時通知所有模板負責人 |
| 大型影片 | 物件儲存或 Git LFS | 清單記錄雜湊與授權 |
| 成品 | 依保存年限管理 | 檔名含專案、版本、語系 |
| 審查紀錄 | 與模板同一 repository | 至少保留到成品下架 |

### 24.5 品質分級與審查關卡

| 等級 | 例子 | 自動檢查 | 人工審查 | 核准 |
|---|---|---|---|---|
| A 對外正式 | 官網、廣告、客戶通知 | 必要 | 兩人完整看過、聽過 | 業務主管具名 |
| B 對內重要 | 訓練、制度說明 | 必要 | 一人完整看過 | 內容負責人 |
| C 自動通知 | 每週版本摘要 | 必要 | 抽樣，模板修改時全看 | 模板負責人 |

C 級仍要設定抽樣比例，例如每週 5 支。模板一有修改，就先升為 B 級審查一次。

`REVIEW.md` 範例：

```markdown
# 審查紀錄 release-note v2.5.0

- 等級：A；版本：commit 0000000
- 自動檢查：check --strict 通過；verify-video.sh 通過
- P0：無
- P1：t=4.3s · changes · 只有標題 → 第一點提早 0.3 秒（已修正）
- 變數組合：正式版、測試版各看過第 11 秒畫面
- 聲音：本片無聲
- 結論：核准發布；審查角色：產品負責人、品牌負責人
```

### 24.6 企業情境配方

| 情境 | 建議做法 | 資料來源 | 等級 |
|---|---|---|---|
| 版本發布短片 | 貫穿範例模板 | 變更紀錄 JSON | B 或 C |
| API 使用示範 | 一個端點一支，30–45 秒 | OpenAPI 檔與假資料 | B |
| 系統操作教學 | 測試環境截圖加標註 | 操作手冊 | B |
| 新人訓練 | 每主題一個場景檔 | 現行制度文件 | B |
| 產品展示 | 以 `product-promo` 改作 | 產品負責人核准的文案 | A |
| CI/CD 說明 | 階段圖逐步展開 | 管線設定 | B |
| 多語系版本 | 文字全部變數化，逐語系審查 | 翻譯檔 | 依用途 |
| 個人化通知 | 批次加雜湊過的資料列編號 | 去識別化資料 | A |

### 24.7 十個假設情境

以下為**虛構的教學情境**，不是真實客戶，也沒有成效數字。初版手冊列出的改善幅度沒有來源，已全部移除，改列「怎麼判斷有沒有效」。

| # | 情境 | 做法重點 | 主要風險 | 驗收指標 |
|---|---|---|---|---|
| 1 | 電商依會員等級製作促銷影片 | 變數模板、批次、抽樣審查 | 優惠資訊錯誤、個資 | 資料錯誤率、抽樣合格率 |
| 2 | SaaS 把 Pull Request 變成說明短片 | 摘要先由人核准，再套模板 | 誇大功能 | 從合併到草稿的時間、退件率 |
| 3 | 金融業既有系統知識傳承 | 證據檔加模組導覽 | 洩漏內部架構 | 新人測驗通過率、過期影片數 |
| 4 | 零售集團多品牌治理 | 集中素材、模板發版 | 各地私自修改 | 使用舊版模板的比例 |
| 5 | 教育機構個人化證書 | 姓名變數、最長資料測試 | 姓名錯字 | 重發率 |
| 6 | 跨國訓練教材多語系 | 文字變數化、母語者審查 | 翻譯誤解 | 每語系退件數 |
| 7 | 新創從 Remotion 遷移 | 一次一個模板，逐格比對 | 低估遷移成本 | `diff` 通過率、每次修改時間 |
| 8 | DevOps 管線說明影片 | 由設定檔產生階段 | 與實際管線不同步 | 過期天數 |
| 9 | 數據團隊月報影片 | `data-chart` 加驗證過的資料 | 圖表誤導 | 數字覆核結果 |
| 10 | 客服操作教學影片庫 | 測試環境截圖、步驟編號 | 畫面過期 | 相關問題來電量 |

評估成效時，導入前先量一個月的基準值，否則無法證明改善。

### 24.8 審查與驗證清單：企業導入

| 檢查項目 | 怎麼驗證 |
|---|---|
| 每個模板有負責人與退役條件 | 抽查模板說明 |
| 升級可以退回 | 實際演練一次 |
| 審查等級已定義 | 隨機挑一支影片，說得出等級與核准人 |
| 成效有基準值 | 導入前的量測紀錄 |
| 授權到期前有提醒 | 查看提醒設定 |

---

## 第 25 章 選型比較、遷移與展望

> **本章結論**：需要「大量、可改、可審」的影片，而且團隊熟悉網頁技術時，HyperFrames 是合理選擇。已有大量 React 影片元件、需要成熟的雲端算圖，或需要精細手動剪輯時，應優先考慮其他工具。

### 25.1 選型決策

```mermaid
flowchart TD
    A{"內容會重複產出或常更新嗎？"} -->|"不會"| B["一般剪輯軟體"]
    A -->|"會"| C{"主要是實拍素材精剪嗎？"}
    C -->|"是"| B
    C -->|"不是"| D{"已有大量 React 影片元件嗎？"}
    D -->|"有，且運作良好"| E["留在 Remotion"]
    D -->|"沒有"| F{"需要的是簡報還是影片？"}
    F -->|"簡報"| G["簡報工具"]
    F -->|"影片"| H["HyperFrames 概念驗證"]
```

### 25.2 與 Remotion 比較

| 面向 | HyperFrames | Remotion |
|---|---|---|
| 撰寫方式 | HTML、CSS、GSAP 等 | React 元件，以格數計算 |
| 授權 | Apache-2.0 | 個人與三人以下公司免費，其他需付費授權 |
| 成熟度 | 較新、更新快、仍是 0.x | 較久，社群與雲端方案較成熟 |
| 適合的團隊 | 網頁排版、設計、AI Agent | 已熟悉 React |
| 專案相依 | 可以只有 HTML 與素材 | 需要 Node.js 專案與相依套件 |

官方曾用同一段需求請同一個 Agent 各做一次：Remotion 12 分 30 秒，HyperFrames 11 分 50 秒。這只是**各跑一次**，且由 HyperFrames 官方發布，不能證明誰比較快。授權條件會變，採用前請看[Remotion 官方授權頁](https://www.remotion.dev/docs/license)。

### 25.3 與其他方案比較

| 方案 | 適合 | 相對 HyperFrames 的差異 |
|---|---|---|
| Motion Canvas | 幾何、演算法等向量動畫 | 以 TypeScript 程式描述畫面，重用網頁素材較不方便 |
| FFCreator | 既有專案維護 | 場景以程式介面設定，沒有對應的 Agent Skill；採用前先查維護狀況 |
| PptxGenJS 加 FFmpeg | 已有投影片流程 | 動畫有限，檢查與時間控制要自己做 |
| reveal.js 匯出 | 主要產物是簡報 | 影片是附加用途 |
| 自寫 Playwright 截圖 | 視覺回歸測試 | 時間、混音、編碼都要自己處理 |
| 生成式影片模型 | 情境畫面、背景素材 | 文字與數字不可靠，難以重現；可當素材放進 HyperFrames |

本表為依各工具設計定位的整理，除 Remotion 外沒有做同題實測。

### 25.4 從 Remotion 遷移

| Remotion | HyperFrames | 注意 |
|---|---|---|
| `<Composition>` | 根節點 `data-composition-id` 與尺寸 | 長度由格數換成秒數 |
| `<Sequence from durationInFrames>` | `clip` 加 `data-start`、`data-duration` | 秒數 = 格數 ÷ fps |
| `useCurrentFrame()` 加 `interpolate()` | timeline 上的動畫 | 不必自己算每格數值 |
| `spring()` | GSAP 緩動 | 曲線不會完全相同 |
| 元件屬性 | 變數或 `data-variable-values` | 型別有限 |
| `<OffthreadVideo>`、`<Audio>` | `<video>`、`<audio>` 加時間屬性 | 要有 `id` |

建議步驟：

1. 選一支最常修改的影片，不要整批遷移。
2. 保存原片與規格表，當作比對基準。
3. 用 `/remotion-to-hyperframes` 產生第一版，逐場景檢查。
4. 執行 `npx hyperframes diff original.mp4 out/migrated.mp4`，再由人看差異。
5. 請平常負責修改的人實際改一次，記錄時間。
6. 比較兩邊的修改成本，再決定要不要繼續。

### 25.5 優點與限制

| 優點 | 證據 |
|---|---|
| 結果可重現 | 同一環境連算兩次，檔案相同（實測） |
| 檢查工具完整 | 31 個反例全部被 `lint` 回報（實測） |
| 不需要特權 | 非 root、唯讀、斷網可以算圖（實測） |
| 寬鬆授權 | Apache-2.0（框架本身；GSAP 與素材另計） |

| 限制 | 影響 | 因應 |
|---|---|---|
| 0.x 且更新頻繁 | 教學與 Skill 很快過期 | 固定版本，按月升級 |
| 預設放行警告 | 以為有檢查，其實沒擋 | 嚴格模式 |
| 內容正確性無法自動判斷 | 可能產出「檢查全過但內容錯誤」的影片 | 人工審查 |
| 沒有內建繁體中文字型 | 容易出現替代字型 | 自帶字型 |
| 部分功能會連到雲端 | 資料外送疑慮 | [20.4 節](#204-哪些動作會把資料送出去) |
| 不適合精細剪輯 | 實拍長片效率低 | 搭配剪輯軟體 |

### 25.6 展望

官方文件目前列為 Beta、試驗或有限制的功能：MCP 連接器、WebMCP、HTML 畫進 Canvas、分散式算圖的 HDR 與回呼通知。這些可視為值得關注的方向，但**不是官方承諾的時程**。

以下是本手冊的推測：1.0 之前仍會有不相容變更；Skill 會持續整併；桌面版與網頁編輯器會成為非工程人員的主要入口。規劃時請以「今天已經能用、已經驗證」的功能為準。

### 25.7 審查與驗證清單：選型

| 檢查項目 | 怎麼驗證 |
|---|---|
| 用自己的需求比較 | 同一份規格，至少兩個工具各做一次 |
| 比較的是修改成本 | 記錄第三次修改的時間，不只首次製作 |
| 授權經過確認 | 框架、動畫函式庫、字型、音樂都有結論 |
| 知道退出方法 | 保存原始素材、文案與成品，不只保存 HTML |

---

## 附錄 A 名詞解釋

| 名詞 | 說明 | 詳見 |
|---|---|---|
| Composition | 描述一支影片或一個場景的 HTML | [第 6 章](#第-6-章-composition-結構) |
| 主檔 | 專案入口 `index.html`，決定總長度與場景順序 | [3.4 節](#34-撰寫主檔-indexhtml) |
| 場景檔 | 掛載在主檔內的 composition，內容放在 `<template>` | [6.8 節](#68-場景與巢狀-composition) |
| Clip | 有開始時間與長度的元素 | [6.7 節](#67-計時元素屬性) |
| Timeline | 描述動作的時間軸，必須暫停並註冊 | [7.1 節](#71-gsap預設選擇) |
| Seek | 直接跳到指定時間點，而不是播放過去 | [5.4 節](#54-逐格算圖與錄影的差別) |
| 確定性 | 同樣輸入、同樣環境，得到同樣畫面 | [5.6 節](#56-可重現的三個等級) |
| Frame Adapter | 把「第幾格」轉成動畫時間的介面 | [16.7 節](#167-frameadapter接上自訂動畫引擎) |
| BeginFrame | Chrome 逐格輸出畫面的機制 | [5.7 節](#57-兩種擷取路徑) |
| 動作斷言 | 寫在 `index.motion.json` 的動作測試 | [4.4 節](#44-用動作斷言把規格寫成測試) |
| Craft 警告 | 觀感提醒，嚴格模式也不會擋 | [4.3 節](#43-三道關卡各擋什麼) |
| Registry | 官方區塊、元件與範本庫 | [7.11 節](#711-善用-registry) |
| Skill | 給 AI Agent 讀的專業說明 | [第 13 章](#第-13-章-skill-系統) |
| MCP | 讓 AI 對話工具呼叫外部服務的協定 | [12.9 節](#129-mcp-連接器) |
| HLG、PQ | 兩種 HDR 亮度曲線 | [10.4 節](#104-hdr-輸出) |
| CRF | 固定品質編碼參數，數字越小畫質越高 | [10.2 節](#102-畫質等級) |
| dBTP | 真實峰值音量單位 | [9.3 節](#93-音訊與混音) |
| 豁免標記 | `data-layout-*`，讓檢查略過刻意設計 | [6.9 節](#69-刻意違反版面檢查時的標記) |

## 附錄 B 速查表

### B.1 日常指令

```bash
npx hyperframes init my-video --non-interactive --skip-skills
npx hyperframes preview
npx hyperframes lint
npx hyperframes check --strict
npx hyperframes snapshot --review -o review
npx hyperframes render --quality draft -o out/draft.mp4
npx hyperframes render --strict-all --strict-variables --quality high -o out/final.mp4
npx hyperframes doctor --json
```

### B.2 最小可用範本

存成 `index.html` 就能算出 3 秒影片，不需要任何函式庫：

```html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="UTF-8" />
    <title>最小範本</title>
    <style>
      body { margin: 0; background: #0f172a; }
      #root { position: relative; width: 1280px; height: 720px; overflow: hidden; }
      #title { position: absolute; left: 80px; top: 280px; margin: 0; color: #f8fafc; font: 700 96px Inter; animation: rise 0.6s ease-out both; }
      @keyframes rise { from { transform: translateY(40px); } to { transform: translateY(0); } }
    </style>
  </head>
  <body>
    <div id="root" data-composition-id="main" data-start="0" data-duration="3"
         data-width="1280" data-height="720" data-fps="30" data-no-timeline>
      <h1 id="title" class="clip" data-start="0" data-duration="3">Hello HyperFrames</h1>
    </div>
  </body>
</html>
```

已通過 `lint`、`check` 與算圖（實測）。

### B.3 常見需求對照

| 我想要 | 使用 | 詳見 |
|---|---|---|
| 元素在第 3 秒出現 5 秒 | `data-start="3" data-duration="5"` | [6.7 節](#67-計時元素屬性) |
| 改文字產出多支影片 | `render --batch` | [8.5 節](#85-單次與批次覆寫) |
| 只看某一秒 | `snapshot --at 4.5 --no-end` | [11.2 節](#112-檢查類指令) |
| 透明背景 | `--format webm` | [10.1 節](#101-選擇輸出格式) |
| 旁白時降低配樂 | `data-automation` | [9.3 節](#93-音訊與混音) |
| 確認規格 | `verify-video.sh` | [10.6 節](#106-成品驗收腳本) |
| 確認修改前後差異 | `diff a.mp4 b.mp4` | [17.6 節](#176-讓審查者看得到畫面) |

## 附錄 C 總檢查清單

每章末尾有細部清單，這裡是四個關鍵時點的最短版本。

### C.1 送審前（製作者）

- [ ] 規格表有秒數與畫面原文
- [ ] `check --strict` 回傳 0，craft 警告都已讀過
- [ ] 附上三種審查圖
- [ ] 每種變數組合都有截圖
- [ ] 新增的素材有授權紀錄
- [ ] 沒有新增未說明的豁免標記

### C.2 審查時（審查者）

- [ ] 自己重跑一次檢查，不採信文字回報
- [ ] 文字、數字、日期、名稱與來源逐一核對
- [ ] 只看截圖也能理解故事
- [ ] 手機尺寸可以閱讀
- [ ] 完整播放並聽過一次
- [ ] 沒有個人資料、內部網址或未公開資訊

### C.3 上線前（維運）

- [ ] 版本由 lockfile 與映像檔標籤固定
- [ ] 非 root、唯讀、斷網可以算圖
- [ ] 故意弄壞的變更會被管線擋下
- [ ] 失敗時保留報告並會告警
- [ ] 已設定時間、記憶體與磁碟上限
- [ ] 演練過退回舊版

### C.4 對外發布前（核准者）

- [ ] 核准人具名，審查等級正確
- [ ] 音樂、字型、圖片、人像的授權涵蓋發布平台
- [ ] AI 產生內容依公司規範標示
- [ ] 連結可以開啟
- [ ] 已指定下架日期與負責人

## 附錄 D 版本對照與勘誤

### D.1 新舊章節對照

| 初版章節 | 本版位置 |
|---|---|
| 前言、第 1 章 導論 | [第 1 章](#第-1-章-認識-hyperframes) |
| 第 2 章 系統架構、第 4 章 Rendering Engine、第 16 章 Browser 引擎 | [第 5 章](#第-5-章-架構與算圖原理) |
| 第 3 章 工作流程 | [第 4 章](#第-4-章-工作流程與審查) |
| 第 5 章 HTML Render Pipeline、第 12 章 HTML Structure、第 18 章 目錄結構 | [第 6 章](#第-6-章-composition-結構) |
| 第 6 章 Animation Adapter、第 13 章 Animation 實戰 | [第 7 章](#第-7-章-動畫) |
| 第 7 章 Skill System | [第 13 章](#第-13-章-skill-系統) |
| 第 8、20–23 章 Agent 整合 | [第 12 章](#第-12-章-與-ai-agent-協作) |
| 第 9 章 安裝 | [第 2 章](#第-2-章-安裝與環境建置) |
| 第 10 章 CLI、第 11 章 Configuration | [第 11 章](#第-11-章-cli編輯器與設定參考)，變數移到 [第 8 章](#第-8-章-變數與資料驅動影片) |
| 第 14 章 Media | [第 9 章](#第-9-章-影音素材語音與字幕) |
| 第 15 章 FFmpeg | [第 10 章](#第-10-章-輸出格式與編碼) |
| 第 17 章 API | [第 16 章](#第-16-章-apisdk-與播放器) |
| 第 19 章 官方範例 | [第 3 章](#第-3-章-第一支影片從安裝到審查成品) 與 [7.11 節](#711-善用-registry) |
| 第 24 章 大型 Web Application | [第 15 章](#第-15-章-用於大型系統開發與維護) |
| 第 25、30、31、39 章 情境、企業、維護、案例 | [第 24 章](#第-24-章-企業導入治理與維運) |
| 第 26 章 CI/CD | [第 17 章](#第-17-章-cicd-自動化) |
| 第 27、29 章 Docker、Podman | [第 18 章](#第-18-章-容器化docker-與-podman) |
| 第 28 章 Kubernetes | [第 19 章](#第-19-章-kubernetes-與雲端算圖) |
| 第 32 章 Troubleshooting | [第 22 章](#第-22-章-疑難排解) |
| 第 33、35 章 效能、監控 | [第 21 章](#第-21-章-效能與監控) |
| 第 34 章 Security | [第 20 章](#第-20-章-安全) |
| 第 36、37 章 最佳實務、Style Guide | [第 23 章](#第-23-章-團隊規範與撰寫風格) |
| 第 38 章 Prompt | [第 14 章](#第-14-章-提示詞設計與範例庫) |
| 第 40、41 章 比較、優缺點 | [第 25 章](#第-25-章-選型比較遷移與展望) |
| 第 42 章 附錄 | [附錄 A](#附錄-a-名詞解釋) 到 [附錄 G](#附錄-g-參考來源) |

### D.2 勘誤：初版的錯誤或過時內容

| # | 初版內容 | 更正 |
|---|---|---|
| 1 | `data-track-index` 決定圖層與混音 | 只是編輯器軌道；疊放用 `z-index` |
| 2 | 變數宣告使用 `name` | 必須用 `id` |
| 3 | 影片一律要加 `muted` | 要聲音時用 `data-has-audio="true"` |
| 4 | 用空動畫撐開影片長度 | 直接設定 `data-duration` |
| 5 | 用 `masterTl.add()` 組合場景 | 各場景自行註冊，加入後會定位兩次 |
| 6 | `window.__hfLottie[key] = anim` | 它是陣列，使用 `push` |
| 7 | CSS transition 可直接使用 | `lint` 會警告，請改用動畫 |
| 8 | GitHub Copilot 未受支援 | Copilot CLI 有官方外掛安裝方式 |
| 9 | `gh copilot suggest` 範例 | 已移除 |
| 10 | 共有 19 個 Skill，用 `--full-depth` 安裝 | 已整併為 10 個，該旗標不存在 |
| 11 | `skills --claude`、`--cursor`、`--gemini` | 不存在，見 [13.3 節](#133-安裝更新與檢查) |
| 12 | `publish` 為主要分享指令 | 已淘汰，使用 `share` |
| 13 | 設定目錄為 `~/.heygen`、`HEYGEN_CONFIG_DIR` | `~/.hyperframes`、`HYPERFRAMES_CONFIG_DIR` |
| 14 | `lint --strict` | 該旗標不存在；用 `check --strict` |
| 15 | 把上游的開發設定檔當成使用者設定 | 已移除；一般專案只有 `hyperframes.json` |
| 16 | `render --docker=false` | 不需要；預設就是不使用 |
| 17 | CI 與叢集內再執行 Docker | 直接在映像檔內算圖 |
| 18 | 用 ConfigMap 掛載整個專案 | 有大小限制且無法表示目錄，改用映像檔 |
| 19 | Compose 檔使用 `version:` | 已不需要 |
| 20 | 映像檔用未固定的 `node:22` | 需要 22.19 以上，範例使用 Node.js 24 並固定 CLI 版本 |
| 21 | AV1 編碼章節 | `render` 沒有 AV1 選項，已移除 |
| 22 | 建議使用 `--no-sandbox` | 改用一般使用者執行 |
| 23 | Quadlet 放在系統路徑，卻用使用者模式操作 | 改為使用者路徑 |
| 24 | 從 `@hyperframes/core` 匯入檢查函式 | 應從 `@hyperframes/lint` 匯入 |
| 25 | 案例中的成效數字 | 沒有來源，全部移除並標示為假設情境 |
| 26 | 批次加上 `--strict-variables` 就不會用到預設值 | 只能擋錯誤的鍵；場景讀不到主檔變數時仍會走預設分支 |

### D.3 本版新增主題

桌面版與瀏覽器編輯器、MCP 與 WebMCP、外掛安裝、SDK、播放器、時間軸編輯指令、HDR 與 4K、動態模糊、變速、調色群組、字幕場景檔、動作斷言、craft 警告、Cloud Run、供應鏈與資料外送對照、從安裝到審查的完整實作、成品驗收腳本。

### D.4 版本紀錄

| 版本 | 日期 | 內容 |
|---|---|---|
| v1.0 | 2026-07-21 | 初版，42 章 |
| v2.0 | 2026-12-22 | 以 HyperFrames v0.10.60 為基準整本重編 |

## 附錄 E 驗證紀錄

### E.1 測試環境

| 項目 | 內容 |
|---|---|
| 日期 | 2026-12-22 |
| 執行方式 | Windows 11 上的 Podman（WSL），Debian bookworm 容器 |
| 版本 | HyperFrames 0.10.60、Node.js 24.24.0、FFmpeg 5.1.9、chrome-headless-shell 158 |
| 硬體 | 無 GPU，約 7.6 GB 記憶體；使用軟體算圖與截圖擷取路徑 |

時間數字只代表這個環境，不能當作效能承諾。

### E.2 已執行並通過的項目

| 範圍 | 結果 |
|---|---|
| 貫穿範例 | `lint` 0 錯誤 0 警告；`check --strict` 通過；360 格；三種畫質都能輸出 |
| 批次變體 | 兩支影片，畫面徽章文字與顏色正確 |
| 靜態規則 | 1 個正例通過；31 個反例都有回報，其中 8 個只是警告 |
| 瀏覽器檢查 | 對比不足、溢出、重疊、腳本錯誤、太晚出現都回傳 1；飛出畫面只有資訊 |
| 嚴格模式 | 無限循環在 `render --strict` 放行、在 `--strict-all` 失敗；`first_frame_empty` 在 `check --strict` 仍通過 |
| 動畫執行期 | CSS、WAAPI、Anime.js、Canvas 在 0、1、3 秒的截圖相同；Lottie 與 Three.js 隨時間正確改變 |
| 可重現 | 同一專案連算兩次，檔案與解碼後內容的 MD5 都相同 |
| 輸出格式 | MP4、WebM（透明）、MOV、GIF、HLS、片段、4K |
| HDR | 含 PQ 素材自動輸出 HEVC 10 位元；`--sdr` 轉回 SDR；純圖文加 `--hdr` 仍為 SDR |
| 音訊 | 旁白期間配樂降低 12 dB |
| 字幕 | 三句依序出現；匯出 SRT 正確 |
| 程式介面 | 檢查、變數驗證、SDK 編輯、Producer 算圖、FrameAdapter 共五支程式 |
| 受限容器 | 非 root、唯讀、斷網、移除能力，算圖成功 |
| 注入 | HTML 標記作為變數，只顯示原文 |
| 照手冊重做 | 由本手冊成品擷取第 3 章的程式碼與指令，在空目錄執行到批次變體，全部成功 |
| 驗收腳本 | 正確檔案通過；錯誤尺寸、截斷、遺失、參數不足都失敗 |
| 工具 | `preview` 背景啟動與停止、`diff`、`keyframes` 殘影圖、`timeline`、`add`、`catalog`、`benchmark` |

### E.3 只做靜態驗證的項目

| 項目 | 驗證方式 |
|---|---|
| GitHub Actions | `actionlint` 通過 |
| Kubernetes 三份資源 | `kubeconform -strict` 通過 |
| Quadlet | 產生器試跑通過 |
| GitLab CI、Azure Pipelines、Compose | 只確認 YAML 可解析 |
| Mermaid 圖 | 10 張圖以 Mermaid 11 逐一繪製，沒有語法錯誤 |
| 指令旗標 | 手冊中 180 多處旗標與 v0.10.60 的 `--help`、CLI 文件逐一比對 |
| 目錄與連結 | 目錄錨點、頁內交叉連結與 Hugo 實際輸出比對；外部連結逐一開啟 |

### E.4 如何重做驗證

1. 用 [18.1 節](#181-建立映像檔) 建立映像檔。
2. 依 [第 3 章](#第-3-章-第一支影片從安裝到審查成品) 建立貫穿範例，執行到驗收步驟。
3. 刻意製造以下五個錯誤，每次只改一處，確認工具會擋：

| 修改 | 預期 |
|---|---|
| timeline 加上 `repeat: -1` | `check --strict` 回傳 1 |
| 刪除一個素材檔 | `lint` 回傳 1 |
| 文字改成接近背景的顏色 | `check` 回報 `contrast_aa_failure` |
| 批次資料的 `version` 改成 `verson` | `render --strict-variables` 回傳 1 |
| 驗收腳本的高度改成 721 | 顯示 `FAIL height` |

## 附錄 F 待確認清單

下列項目沒有實際執行或會隨時間改變，使用前請自行確認。

| # | 項目 | 建議確認方式 |
|---|---|---|
| 1 | HeyGen Cloud、Lambda、Cloud Run 的行為與費用 | 用無機密的測試影片與最小額度 |
| 2 | MCP、WebMCP、Studio 桌面版 | 以測試帳號操作，並做資料外送審查 |
| 3 | 各 Agent 的外掛安裝步驟 | 在各工具依官方文件安裝一次 |
| 4 | 中文語音與中文辨識的品質 | 母語者試聽與校對 |
| 5 | 去背、調色、變速的實際效果 | 用代表性素材比較前後 |
| 6 | Jenkins、GitLab、Azure 管線 | 用各平台的語法檢查與測試專案 |
| 7 | Kubernetes 實際部署 | 測試叢集，並驗證網路限制 |
| 8 | 原生 Windows、macOS 與有 GPU 的算圖 | 執行貫穿範例並與容器結果比較 |
| 9 | `render --docker` | 在有 Docker 的開發機執行 |
| 10 | Producer HTTP 服務 | 測試驗證、取消與路徑限制 |
| 11 | GSAP 與 Remotion 的授權條件 | 由法務閱讀官方條款 |
| 12 | 上游新版的變更 | 依 [24.2 節](#242-版本升級流程) |

## 附錄 G 參考來源

查證日皆為 2026-12-22，內容以 v0.10.60 為準。

### G.1 HyperFrames 官方

| 主題 | 連結 |
|---|---|
| 原始碼與發行版本 | [GitHub repository](https://github.com/heygen-com/hyperframes)、[v0.10.60](https://github.com/heygen-com/hyperframes/tree/v0.10.60) |
| 文件首頁與快速開始 | [Quickstart](https://hyperframes.heygen.com/quickstart) |
| HTML 屬性 | [HTML schema](https://hyperframes.heygen.com/reference/html-schema) |
| CLI | [CLI reference](https://hyperframes.heygen.com/packages/cli) |
| 檢查規則 | [Lint rules](https://hyperframes.heygen.com/reference/lint-rules) |
| 算圖、4K、HDR | [Rendering](https://hyperframes.heygen.com/guides/rendering)、[4K](https://hyperframes.heygen.com/guides/4k-rendering)、[HDR](https://hyperframes.heygen.com/guides/hdr) |
| 動畫與動態模糊 | [GSAP](https://hyperframes.heygen.com/guides/gsap-animation)、[Motion blur](https://hyperframes.heygen.com/guides/motion-blur) |
| 聲音與字幕 | [Voice and audio](https://hyperframes.heygen.com/guides/voice-and-audio)、[Captions](https://hyperframes.heygen.com/guides/captions-and-recuts) |
| Skill、外掛、MCP | [Skills](https://hyperframes.heygen.com/guides/skills)、[Plugins](https://hyperframes.heygen.com/guides/plugins)、[MCP](https://hyperframes.heygen.com/guides/mcp) |
| 效能 | [Performance](https://hyperframes.heygen.com/guides/performance) |
| 與 Remotion 比較 | [HyperFrames vs Remotion](https://hyperframes.heygen.com/guides/hyperframes-vs-remotion) |
| 安全通報 | [SECURITY.md](https://github.com/heygen-com/hyperframes/blob/v0.10.60/SECURITY.md) |

### G.2 相關技術

| 主題 | 連結 |
|---|---|
| GSAP | [GSAP docs](https://gsap.com/docs/v3/)、[授權](https://gsap.com/standard-license/) |
| FFmpeg | [ffprobe](https://ffmpeg.org/ffprobe.html)、[H.264 編碼指南](https://trac.ffmpeg.org/wiki/Encode/H.264) |
| 對比標準 | [WCAG 2.2 對比（最低）](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) |
| Kubernetes | [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)、[NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) |
| Podman Quadlet | [podman-systemd.unit](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) |
| GitHub Actions | [安全強化](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions) |
| Noto Sans TC | [Fontsource](https://fontsource.org/fonts/noto-sans-tc) |
| Remotion | [授權](https://www.remotion.dev/docs/license) |
