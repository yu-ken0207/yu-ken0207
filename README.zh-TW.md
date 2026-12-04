# 嗨，我是 Ken 👋

[English](README.md) | **繁體中文**

**展示影片：** LLM Agent 透過 MCP 工具派機器人在模擬醫院巡檢，視覺語言模型判讀相機畫面，最後自動產出巡檢報告（86 秒，部分快轉）。

https://github.com/user-attachments/assets/57937a1c-6734-4b5a-a181-ac8f4b9ef940



- 🤖 工作上在做巡檢機器人的 AI，用 Isaac Sim 測試：有人倒地、車禍冒煙這類現場很難安排的狀況，在模擬裡可以反覆測
- 🏢 開源 [site-twin](https://github.com/yu-ken0207/site-twin)：把真實場地建成 Isaac Sim 模擬場景，並量出跟實際的落差
- 🧰 平常做 AI Agent 和 MCP server，串接機器人的導航、拍照和通報：同一套工具，換一個 AI 模型也能直接用
- 🔧 送給開源機器人專案的修正，都已合併：
  - [commaai/openpilot#39210](https://github.com/commaai/openpilot/pull/39210)：速度規劃器記錄的延遲把秒和奈秒混在一起
  - [ros-navigation/navigation2#6906](https://github.com/ros-navigation/navigation2/pull/6906)（也補進 Lyrical 版）：Nav2 兩個 navigator 預設用同一個連接埠，開 Groot 監看時 Nav2 會啟動失敗
  - [ros-navigation/docs.nav2.org#1018](https://github.com/ros-navigation/docs.nav2.org/pull/1018)、[#1019](https://github.com/ros-navigation/docs.nav2.org/pull/1019)：Nav2 文件上的參數名稱和預設值跟程式不一樣
- 📱 也寫[手機 App](https://github.com/yu-ken0207/local-chat)，讓手機能用地端 AI 模型：對話只送到自己的電腦，也不用付費訂閱雲端服務（已收錄在 [open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps#productivity)）
  - 電腦這邊裝 [local-ai-helper](https://github.com/yu-ken0207/local-ai-helper)，支援 Windows 和 Linux：[下載](https://github.com/yu-ken0207/local-ai-helper/releases)
    <details><summary>截圖</summary>

    <a href="https://github.com/yu-ken0207/local-ai-helper"><img src="https://raw.githubusercontent.com/yu-ken0207/local-ai-helper/main/docs/images/admin-main-zh.png" height="300" alt="local-ai-helper 管理頁：已配對一支手機"></a> <a href="https://github.com/yu-ken0207/local-ai-helper"><img src="https://raw.githubusercontent.com/yu-ken0207/local-ai-helper/main/docs/images/admin-pair-zh.png" height="300" alt="用 QR code 配對手機"></a>

    </details>

**常用技術：** Python、TypeScript、Go、React Native / Expo、PyTorch、Hugging Face Transformers、Unsloth、Ollama、MCP（FastMCP）、FastAPI、ROS 2、Nav2、Isaac Sim、OpenUSD、Docker

<details>
<summary><b>專長</b></summary>

- AI Agent：用工具前先檢查、改資料前問人、做錯能復原；多個 AI 一起討論
- MCP server：登入驗證、操作紀錄
- 評測：寫情境測試 Agent，比較各家模型用工具準不準
- 在電腦上跑模型：Ollama、LM Studio、相容 OpenAI API 的伺服器
- 視覺與機器人：用視覺語言模型判斷巡檢照片、ROS 2 / Nav2 模擬導航
- 微調：用 LoRA 微調 Llama，再用 FastAPI 包成服務

</details>

<details>
<summary><b>工作專案</b></summary>

**巡檢機器人**（主要工作）

- AI 用 MCP 工具指揮機器人在模擬場地巡邏、拍照、回報，視覺語言模型負責看照片。巡檢 SOP 寫成 AI 的技能，換 SOP 不用改程式。
- 在不同場地擺出有人倒地、車禍冒煙、紙箱掉落等狀況，測機器人會不會發現、有沒有照 SOP 處理。

**openpilot 模擬測試**

- 修好模擬器轉接程式的三個問題：方向盤角度換算錯、相機每秒只有約 15 張（應該是 20 張）、慣性感測器（IMU）數值一直是 0。修完能穩定跑一圈半，偏離車道中心最多 0.24 公尺。
- 改用真車行車紀錄重播：畫面轉換搬到 GPU，每張從約 15 毫秒降到約 2 毫秒；再重播方向燈和推方向盤，openpilot 在模擬裡也會換車道，整段路都能跑完。
- 發現控制加減速的程式記錄的處理延遲單位算錯（秒和奈秒混用，記下來約 -8.5×10¹¹，正常只有幾毫秒），修正已被 openpilot 官方合併（[#39210](https://github.com/commaai/openpilot/pull/39210)）

</details>
