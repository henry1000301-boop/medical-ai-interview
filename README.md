# medical-ai-interview

**An AI-Assisted Medical Pre-Consultation Platform**  
**AI 輔助醫療預問診平台**

**Current Version: v2.3**

---

# English Version

## License

This project is licensed under the **Medical-AI-Interview Attribution License**.

Copyright © 2026 [henry1000301-boop]

This license permits personal, educational, research, institutional, and commercial use, including free use by clinics and other commercial organizations.

Users may copy, modify, and distribute this software, provided that they:

- Retain the original author's name and copyright notice.
- Include a copy of the original license.
- Clearly identify modified files or versions.
- Give appropriate credit to the original author.
- Identify the person or organization responsible for modifications when distributing modified versions.

The software is provided "AS IS", without warranty of any kind, express or implied.

Please refer to the [LICENSE](LICENSE) file for the complete terms and conditions.

---

## Project Overview

**medical-ai-interview** is an AI-assisted medical pre-consultation platform designed to help patients organize and communicate their symptoms before meeting healthcare professionals.

The platform aims to reduce communication barriers between patients and healthcare providers, particularly for foreign workers, international visitors, and people from different linguistic backgrounds.

Through an AI-powered conversational interface, users can provide information about their symptoms and health history. The system guides users through a structured interview and helps organize their responses into a clearer format for medical communication.

The platform focuses on improving the completeness and clarity of information collected before a consultation. It is intended to support communication rather than replace professional medical judgment.

## Key Features

- **AI-Assisted Pre-Consultation:** Uses an AI conversational interface to guide users through a pre-consultation interview.
- **Structured Symptom Collection:** Organizes user-provided symptoms and relevant health information.
- **Multilingual Support:** Supports users from different linguistic backgrounds.
- **Improved Patient-Doctor Communication:** Helps patients communicate their conditions more clearly to healthcare professionals.
- **Web-Based Accessibility:** Accessible through web browsers on computers and mobile devices.
- **Speech Interaction:** Supports browser-based speech input and text-to-speech features where available.
- **Output Display Improvements:** Improved the presentation and alignment of AI-generated interview results in v2.3.
- **Medical Safety Positioning:** Designed as a communication assistance tool, not a medical diagnostic system.

## Technical Architecture

The platform consists of two main components.

### Frontend

- HTML
- CSS
- JavaScript
- Responsive web interface for desktop and mobile devices.
- Language selection and conversational interaction.
- Browser-based speech input and text-to-speech functionality, subject to browser support.

### Backend

- Cloudflare Workers
- Cloudflare Workers AI
- AI Model: `@cf/zai-org/glm-4.7-flash`
- AI conversation endpoint: `/api/chat`
- Health-check endpoint: `/health`

The frontend communicates with the backend through an API to generate AI-assisted interview questions and responses.

## Supported Languages

The platform supports seven languages in version 2.3:

1. Traditional Chinese
2. English
3. Vietnamese
4. Indonesian
5. Japanese
6. Korean
7. Thai

Language availability is subject to the deployed frontend and backend implementation.

## Version History

### v1.0 — Initial Prototype

- Developed the initial prototype of the medical pre-consultation platform.
- Implemented basic symptom and health information collection.
- Established the initial user interface and interview workflow.
- Supported Traditional Chinese, English, and Vietnamese.

### v1.1 — Minor Improvements

- Improved the existing user interface and user experience.
- Refined the pre-consultation workflow and existing functions.
- Maintained support for Traditional Chinese, English, and Vietnamese.

### v2.1 — AI Integration

- Integrated Cloudflare Workers AI.
- Introduced AI-generated follow-up questions for the pre-consultation interview.
- Established a backend API using Cloudflare Workers.
- Added backend health-check functionality.
- Supported Traditional Chinese, English, and Vietnamese.

### v2.2 — Multilingual Expansion

- Expanded language support from three to seven languages.
- Added Indonesian, Japanese, Korean, and Thai.
- Maintained AI-assisted pre-consultation functionality.
- Improved accessibility for users from different linguistic backgrounds.

### v2.3 — Output Display Improvements

- Fixed output alignment issues in AI-generated interview results.
- Improved the presentation and readability of interview outputs.
- Refined the display of organized medical information.
- Maintained AI-assisted pre-consultation functionality.
- Preserved support for all seven languages.

## Medical Disclaimer

This platform is intended solely for medical communication assistance and pre-consultation information organization.

It does not provide professional medical diagnoses, treatment recommendations, prescriptions, or emergency medical services. It must not be used as a substitute for professional medical evaluation or clinical judgment.

Users experiencing a medical emergency should contact local emergency services or seek immediate medical attention.

---

# 中文版

## 授權聲明（License）

本專案採用 **Medical-AI-Interview Attribution License（醫療 AI 預問診平台署名授權條款）**。

著作權所有 © 2026 [henry1000301-boop]

本授權允許個人、學校、研究機構、診所及其他組織免費使用本軟體，包含商業用途。

使用者可以複製、修改及散布本軟體，但必須遵守以下條件：

1. **保留原作者資訊：** 必須保留原始作者名稱及著作權聲明。
2. **保留授權條款：** 散布本軟體或其衍生版本時，必須附上完整授權文件。
3. **標示修改內容：** 修改程式碼或檔案時，必須清楚標示修改過的檔案或版本。
4. **標註原作者：** 使用、修改或散布本專案時，必須以合理且清楚的方式標註原始專案作者。
5. **標註修改者：** 散布修改後的版本時，必須標明負責修改的個人或組織。

本軟體以「現狀」（AS IS）提供，不附帶任何明示或默示的保證。

完整授權條款請參閱專案根目錄中的 [LICENSE](LICENSE) 檔案。

---

## 專案介紹

**medical-ai-interview** 是一套 AI 輔助醫療預問診平台，旨在協助患者在正式就醫前整理並表達自身症狀及相關健康資訊。

本平台致力於降低患者與醫療人員之間的溝通障礙，特別是針對外籍移工、外國旅客及不同語言背景的使用者。

使用者可透過 AI 對話介面提供自身症狀及健康資訊，由 AI 引導完成結構化問診流程，並協助整理回答，使醫療人員能更清楚地了解患者的主訴。

本專案著重於提升就醫前資訊蒐集的完整性與溝通效率，定位為醫療溝通輔助工具，而非取代醫療專業人員的專業評估與臨床判斷。

## 功能特色

- **AI 輔助預問診：** 透過 AI 對話介面，引導使用者逐步回答症狀相關問題。
- **結構化症狀蒐集：** 整理使用者提供的症狀、病史及相關健康資訊。
- **多國語言支援：** 支援不同語言背景的使用者，降低語言溝通障礙。
- **改善醫病溝通：** 協助患者更完整、清楚地向醫療人員描述自身狀況。
- **網頁式平台：** 可透過電腦及手機瀏覽器使用。
- **語音互動：** 在瀏覽器支援的情況下，提供語音輸入及文字轉語音功能。
- **輸出顯示改善：** v2.3 修正 AI 問診結果的輸出錯位問題，改善資訊排列與閱讀體驗。
- **醫療安全定位：** 作為醫療溝通輔助工具，不取代醫療專業人員的專業評估與臨床判斷。

## 技術架構

本平台主要由前端與後端兩個部分組成。

### 前端（Frontend）

- HTML
- CSS
- JavaScript
- 支援電腦及手機的響應式網頁介面。
- 語言選擇與 AI 對話互動。
- 瀏覽器語音輸入及文字轉語音功能，實際支援情況依瀏覽器而定。

### 後端（Backend）

- Cloudflare Workers
- Cloudflare Workers AI
- AI 模型：`@cf/zai-org/glm-4.7-flash`
- AI 問診 API：`/api/chat`
- 系統健康檢查 API：`/health`

前端透過 API 與後端連接，由 AI 協助產生問診問題及對話回覆。

## 支援語言

v2.3 版本支援以下七種語言：

1. 繁體中文（Traditional Chinese）
2. 英文（English）
3. 越南文（Vietnamese）
4. 印尼文（Indonesian）
5. 日文（Japanese）
6. 韓文（Korean）
7. 泰文（Thai）

實際語言功能依部署的前端與後端版本為準。

## 版本資訊

### v1.0 — 初始原型（Initial Prototype）

- 建立醫療預問診平台的初始原型。
- 實作基本症狀及健康資訊蒐集。
- 建立初始使用者介面與問診流程。
- 支援繁體中文、英文及越南文。

### v1.1 — 小幅改版（Minor Improvements）

- 改善既有使用者介面與操作體驗。
- 微調預問診流程及原有功能。
- 維持繁體中文、英文及越南文三種語言。

### v2.1 — AI 功能整合（AI Integration）

- 整合 Cloudflare Workers AI。
- 導入 AI 自動生成追問問題的功能。
- 使用 Cloudflare Workers 建立後端 API。
- 新增後端健康檢查功能。
- 支援繁體中文、英文及越南文三種語言的 AI 問診。

### v2.2 — 多國語言擴充（Multilingual Expansion）

- 將語言支援從三種擴充至七種。
- 新增印尼文、日文、韓文及泰文。
- 保留 AI 輔助預問診功能。
- 提升不同語言背景使用者的使用便利性。

### v2.3 — 輸出顯示修正（Output Display Improvements）

- 修正 AI 問診完成後的輸出錯位問題。
- 改善問診結果的文字排列與顯示格式。
- 提升整理後醫療資訊的可讀性。
- 維持既有 AI 輔助預問診功能。
- 保留七種語言支援。

## 醫療免責聲明

本平台僅用於輔助醫療溝通及就醫前資訊整理。

本系統不提供專業醫療診斷、治療建議、處方或緊急醫療服務，亦不能取代醫療專業人員的評估與臨床判斷。

若使用者遇到緊急醫療狀況，應立即聯絡當地緊急救援服務或尋求醫療協助。

---

# Project Information

- **Project:** medical-ai-interview
- **Current Version:** v2.3
- **Technology:** HTML, CSS, JavaScript, Cloudflare Workers, Cloudflare Workers AI
- **AI Model:** GLM-4.7-Flash
- **Supported Languages:** 7
- **License:** Medical-AI-Interview Attribution License
- **Copyright:** © 2026 [Original Author Name]

For licensing details, please refer to the [LICENSE](LICENSE) file.
