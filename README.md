### 你好，我是劉景文 Jingwen Liu

從物流、餐飲、製造現場轉職 AI 工程。資展國際「AI 大型語言模型 LLM 工程師就業養成班」486 小時已結訓（2026/11），也透過 TAICA 修習 AI 課程，目前就讀國立空中大學管理與資訊學系。以前在現場帶過約 10 位司機。

**想做的方向：** AI／LLM 應用與系統工程（推論部署、Agent 評測與可靠性）、機器學習、電腦視覺與機器人軟體

#### 代表作品

**LLM 推論部署與 Agent 評測**
- [Local LLM Serving Lab](https://github.com/jingwenliu0113-afk/llm-serving-lab)：在 Apple M4 Pro 與 RTX 5070 Ti 上比較 llama.cpp、vLLM，看模型大小、量化、context 長度與並發怎麼影響品質、延遲與記憶體，整理成依用途選配置的決策表；另實作 OpenAI 相容的純 ASGI gateway（`capserve`），依實測 SLO 容量執行准入控制與斷線中止。
- [Agent Gym](https://github.com/jingwenliu0113-afk/agent-gym)：可重置、逐位元重播的 agent 測試環境，從失敗紀錄的每一步重跑估計 `P(success | checkpoint k)`，定位 agent 從哪一步開始救不回來。
- [Incident Investigator](https://github.com/jingwenliu0113-afk/incident-investigator)：LLM agent 能不能從凍結的 OpenTelemetry 遙測快照找出故障源頭？判定規則事先登記，50 個測試案件中本機 9B agent 拿 0.58，沒有勝過統計 baseline 的 0.66，照實公開並分析原因。

**團隊專題（五人協作）**
- [冷氣不冷，然後呢？（企業 AI 維運案件協作平台）](https://github.com/jingwenliu0113-afk/rtu-maintenance-platform-public)：資展國際結訓專題，商用空調維運的地端 AI 平台。我擔任組長，帶 4 位組員、拆成 5 個模組；137 個跨模組契約測試與 2,500+ 測試在 CI 通過，並完成離線端到端驗收。

**機器人與電腦視覺**
- [巡檢機器人：主動感知](https://github.com/jingwenliu0113-afk/inspection-robot-active-perception)：在 ROS 2 Jazzy＋Gazebo Harmonic 的模擬中，機器人在有限的視角次數內判斷目標「有／沒有／無法確定」。評估標準事先寫定，正式測試集只跑一次。結果發現大部分的改善來自判定規則，而不是選視角的策略（只在模擬中驗證，沒有上實機）。

**向量搜尋與系統底層實作**
- [Rust HNSW](https://github.com/jingwenliu0113-afk/rust-hnsw)：以零外部相依的純安全 Rust 從零實作 HNSW 與 PyO3 綁定，透過統一批次介面與 hnswlib、FAISS 依事先登記的規則比較，並檢驗 SQ8 量化的兩個事先登記假設：排序損失分解（H2）成立；純量相依鏈延遲（H1）在第一輪正式量測因背景雜訊無法判定，全套重跑後成立（原因與條件差異見 decision 020）。

#### 聯絡

LinkedIn：[linkedin.com/in/jingwen-liu-267892303](https://www.linkedin.com/in/jingwen-liu-267892303)

---

*Career changer (logistics → AI), looking for AI / LLM engineering, inference & evaluation systems, machine learning, and robotics software roles.*
