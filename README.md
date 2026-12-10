# Medical-AI-Interview

**An AI-Assisted Medical Pre-Consultation Platform**  
**AI 輔助醫療預問診平台**

**Current Version: v3.1**

---

# English Version

## License

This project is licensed under the **Medical-AI-Interview Attribution License**.

Copyright © 2026 henry1000301-boop

This license permits personal, educational, research, institutional, and commercial use, including free use by clinics and other commercial organizations.

Users may copy, modify, and distribute this software, provided that they:

- Retain the original author's name and copyright notice.
- Include a copy of the original license.
- Clearly identify modified files or versions.
- Give appropriate credit to the original author.
- Identify the person or organization responsible for modifications when distributing modified versions.

The software is provided "AS IS", without warranty of any kind, express or implied.

For the complete terms and conditions, please refer to the [LICENSE](LICENSE) file.

---

## Project Overview

**Medical-AI-Interview** is an AI-assisted medical pre-consultation platform designed to help patients organize and communicate their symptoms and relevant health information before meeting healthcare professionals.

The platform aims to reduce communication barriers between patients and healthcare providers, particularly for foreign workers, international visitors, and people from different linguistic backgrounds.

Through an AI-powered conversational interface and structured input tools, users can provide information about their symptoms and health history. The system guides users through a pre-consultation workflow and organizes their responses into a clearer format for medical communication.

The project focuses on improving the completeness, clarity, and efficiency of information collection before a medical consultation.

It is designed to support communication between patients and healthcare professionals, rather than replace professional medical judgment.

## Key Features

- **AI-Assisted Pre-Consultation:** Uses an AI conversational interface to guide users through a structured pre-consultation interview.
- **Structured Symptom Collection:** Organizes user-provided symptoms, medical history, and relevant health information.
- **Interactive Body Diagram:** Allows users to enlarge a body diagram and select the location of their discomfort or pain.
- **Pain Location Recording:** Records user-selected body locations as part of the pre-consultation information.
- **Inline History Editing:** Allows users to directly edit or clear individual medical history fields in the frontend summary panel.
- **10-Field Intake Tracking:** Tracks the completion status of 10 structured intake fields and synchronizes progress between the frontend and backend.
- **Multilingual Support:** Supports seven languages for users from different linguistic backgrounds.
- **AI-Generated Follow-Up Questions:** Generates follow-up questions based on the information provided by users.
- **Urgent Warning Handling:** Includes backend logic for identifying urgent warning signs and handling uncertain responses.
- **Speech Interaction:** Supports browser-based speech input and text-to-speech functionality where available.
- **Responsive Web Interface:** Accessible through desktop and mobile web browsers.
- **Medical Safety Positioning:** Functions as a communication assistance tool, not a medical diagnostic or treatment system.

## Technical Architecture

The platform consists of two main components.

### Frontend

- HTML
- CSS
- JavaScript
- Responsive web interface for desktop and mobile devices.
- Interactive AI conversation interface.
- Interactive body diagram with image enlargement and location selection.
- Recording of user-selected body locations.
- Inline editing for structured medical history fields.
- 10-field intake progress tracking.
- Language selection and multilingual interaction.
- Browser-based speech input and text-to-speech functionality, subject to browser support.

### Backend

- Cloudflare Workers
- Cloudflare Workers AI
- AI Model: `@cf/zai-org/glm-4.7-flash`
- AI Conversation Endpoint: `/api/chat`
- Health Check Endpoint: `/health`

The frontend communicates with the backend through an API to generate AI-assisted interview questions and responses.

The backend handles conversation requests, interview progression, structured intake data, and urgent warning logic.

## Supported Languages

Version 3.1 supports the following seven languages:

1. Traditional Chinese
2. English
3. Vietnamese
4. Indonesian
5. Japanese
6. Korean
7. Thai

Language availability and functionality depend on the deployed frontend and backend implementation.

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
- Introduced AI-generated follow-up questions.
- Established a backend API using Cloudflare Workers.
- Added backend health-check functionality.
- Supported AI-assisted pre-consultation in three languages.

### v2.2 — Multilingual Expansion

- Expanded language support from three to seven languages.
- Added Indonesian, Japanese, Korean, and Thai.
- Maintained AI-assisted pre-consultation functionality.
- Improved accessibility for users from different linguistic backgrounds.

### v2.3 — Output Display Improvements

- Fixed output alignment issues in AI-generated interview results.
- Improved the presentation and readability of interview outputs.
- Refined the display of organized medical information.
- Maintained existing AI-assisted pre-consultation functionality.
- Preserved support for all seven languages.

### v2.4 — Inline Field Editing & Intake Workflow Synchronization

- Added click-to-edit functionality for structured medical history fields in the frontend summary panel.
- Added field editing, saving, and cancellation functionality.
- Synchronized frontend and backend tracking across all 10 intake fields, including `location`.
- Unified intake progress calculation and display.
- Improved urgent warning-sign handling through independent `urgent: true` detection.
- Improved progression when users provide unknown or uncertain answers.
- Strengthened request body size validation and JSON parsing error handling.
- Improved prompt data boundary isolation in the Cloudflare Worker.
- Preserved support for all seven languages.

### v3.1 — Interactive Body Diagram & Location Selection

- Added an interactive body diagram for symptom location selection.
- Added image enlargement functionality to support more precise location selection.
- Allowed users to select the location of their pain or discomfort directly on the enlarged diagram.
- Added recording of selected body locations as part of pre-consultation information.
- Improved the way users communicate the location of their symptoms.
- Maintained existing AI-assisted pre-consultation functionality.
- Preserved support for all seven languages.

---

## Medical Disclaimer

This platform is intended solely for medical communication assistance and pre-consultation information organization.

It does not provide professional medical diagnoses, treatment recommendations, prescriptions, or emergency medical services.

User-selected locations on the body diagram represent information provided by the user and do not constitute an AI-generated medical assessment.

It must not be used as a substitute for professional medical evaluation or clinical judgment.

Users experiencing a medical emergency should contact local emergency services or seek immediate medical attention.

---

# 中文版

## 授權聲明（License）

本專案採用 **Medical-AI-Interview Attribution License（醫療 AI 預問診平台署名授權條款）**。

著作權所有 © 2026 henry1000301-boop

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

**Medical-AI-Interview** 是一套 AI 輔助醫療預問診平台，旨在協助患者於正式就醫前整理並表達自身症狀及相關健康資訊。

本平台致力於降低患者與醫療人員之間的溝通障礙，特別是針對外籍移工、外國旅客及不同語言背景的使用者。

使用者可透過 AI 對話介面及結構化輸入工具提供自身症狀及健康資訊，由系統引導完成預問診流程，並協助整理回答，使醫療人員能更清楚地了解患者的主訴。

本專案著重於提升就醫前資訊蒐集的完整性、清晰度及溝通效率。

平台定位為醫療溝通輔助工具，協助患者與醫療專業人員進行資訊交流，而非取代醫療專業人員的評估與臨床判斷。

## 功能特色

- **AI 輔助預問診：** 透過 AI 對話介面，引導使用者逐步完成結構化預問診流程。
- **結構化症狀蒐集：** 整理使用者提供的症狀、病史及相關健康資訊。
- **互動式人體示意圖：** 提供人體示意圖放大功能，方便使用者選擇身體不適或疼痛的位置。
- **疼痛位置記錄：** 將使用者在人體示意圖上選取的位置記錄為預問診資料的一部分。
- **病史欄位原地編輯：** 支援在前端病史摘要中直接點選欄位，進行修改或清除。
- **10 項問診欄位追蹤：** 追蹤 10 項結構化問診欄位的完成狀態，並同步前後端進度。
- **多國語言支援：** 支援七種語言，降低不同語言背景使用者的溝通障礙。
- **AI 智慧追問：** 根據使用者提供的資訊，自動產生相關追問問題。
- **緊急警示處理：** 透過後端邏輯辨識緊急警示徵象，並改善不確定回答的處理方式。
- **語音互動：** 在瀏覽器支援的情況下，提供語音輸入及文字轉語音功能。
- **響應式網頁介面：** 支援電腦及手機瀏覽器使用。
- **醫療安全定位：** 作為醫療溝通輔助工具，不提供診斷及治療取代服務。

## 技術架構

本平台主要由前端與後端兩個部分組成。

### 前端（Frontend）

- HTML
- CSS
- JavaScript
- 支援電腦及手機的響應式網頁介面。
- AI 對話互動介面。
- 人體示意圖互動功能，包含圖片放大及位置選取。
- 記錄使用者選取的身體位置。
- 病史欄位原地編輯功能。
- 10 項問診欄位進度追蹤。
- 多國語言選擇與對話互動。
- 瀏覽器語音輸入及文字轉語音功能，實際支援情況依瀏覽器而定。

### 後端（Backend）

- Cloudflare Workers
- Cloudflare Workers AI
- AI 模型：`@cf/zai-org/glm-4.7-flash`
- AI 問診 API：`/api/chat`
- 系統健康檢查 API：`/health`

前端透過 API 與後端連接，由 AI 協助產生問診問題及對話回覆。

後端負責處理對話請求、問診流程推進、結構化欄位資料及緊急警示相關邏輯。

## 支援語言

v3.1 版本支援以下七種語言：

1. 繁體中文（Traditional Chinese）
2. 英文（English）
3. 越南文（Vietnamese）
4. 印尼文（Indonesian）
5. 日文（Japanese）
6. 韓文（Korean）
7. 泰文（Thai）

實際語言功能依部署的前端與後端版本為準。

## 版本資訊（Version History）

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
- 支援繁體中文、英文及越南文三種語言的 AI 輔助預問診。

### v2.2 — 多國語言擴充（Multilingual Expansion）

- 將語言支援從三種擴充至七種。
- 新增印尼文、日文、韓文及泰文。
- 保留既有 AI 輔助預問診功能。
- 提升不同語言背景使用者的使用便利性。

### v2.3 — 輸出顯示修正（Output Display Improvements）

- 修正 AI 問診結果輸出錯位問題。
- 改善問診結果的文字排列與顯示格式。
- 提升整理後醫療資訊的可讀性。
- 維持既有 AI 輔助預問診功能。
- 保留七種語言支援。

### v2.4 — 欄位原地編輯與問診流程同步（Inline Field Editing & Intake Workflow Synchronization）

- 前端病史摘要新增欄位點選編輯功能。
- 新增欄位修改、儲存及取消功能。
- 前後端問診欄位與進度計算同步為 10 個欄位，包含 `location`。
- 統一問診進度計算與顯示邏輯。
- 強化緊急警示徵象的獨立判斷機制（`urgent: true`）。
- 改善使用者回答「不確定」或「不知道」時的問診流程推進機制。
- 加強請求本文大小檢查及 JSON 解析錯誤處理。
- 強化 Cloudflare Worker 中 Prompt 的資料邊界隔離。
- 保留七種語言支援。

### v3.1 — 互動式人體示意圖與位置選取（Interactive Body Diagram & Location Selection）

- 新增互動式人體示意圖，協助使用者選擇身體不適的位置。
- 新增圖片放大功能，提升位置選取的便利性。
- 使用者可在放大後的人體示意圖上直接點選疼痛或不適部位。
- 新增使用者選取位置的記錄功能，將其納入預問診資訊。
- 改善使用者描述症狀位置的方式。
- 維持既有 AI 輔助預問診功能。
- 保留七種語言支援。

---

## 醫療免責聲明（Medical Disclaimer）

本平台僅用於輔助醫療溝通及就醫前資訊整理。

本系統不提供專業醫療診斷、治療建議、處方或緊急醫療服務，亦不能取代醫療專業人員的評估與臨床判斷。

人體示意圖上的位置由使用者自行選取，僅代表使用者提供的資訊，不構成 AI 自動產生的醫療評估。

若使用者遇到緊急醫療狀況，應立即聯絡當地緊急救援服務或尋求醫療協助。

---

# Project Information

- **Project:** Medical-AI-Interview
- **Current Version:** v3.1
- **Project Type:** AI-Assisted Medical Pre-Consultation Platform
- **Technology:** HTML, CSS, JavaScript, Cloudflare Workers, Cloudflare Workers AI
- **AI Model:** GLM-4.7-Flash
- **Supported Languages:** 7
- **Intake Fields:** 10
- **License:** Medical-AI-Interview Attribution License
- **Copyright:** © 2026 henry1000301-boop

For licensing details, please refer to the [LICENSE](LICENSE) file.
