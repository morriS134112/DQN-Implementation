# DQN-Implementation
NTU 機器學習課程 HW12 的修改實作，使用 Deep Q-Network (DQN) 解決 LunarLander-v2 任務。最終平均獎勵達 272.12 分，包含完整 Jupyter Notebook 程式碼、訓練曲線與 action list 生成。

這是 NTU 機器學習課程 HW12 的修改版本，原任務要求實作 Policy Gradient (PG) 或 Actor-Critic (AC) 方法來解決 OpenAI Gym 的 LunarLander-v2 環境。我改用 Deep Q-Network (DQN) 實現，包含經驗回放 (replay buffer)、目標網路 (target network) 與 epsilon-greedy 探索。最終測試平均獎勵為 272.12 分。
