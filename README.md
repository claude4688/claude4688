## 研究方向

**讓本機 LLM 上的 agent 變可靠：不靠更大的模型，而是靠 harness 和評測。**

我主要在 Apple Silicon 上用本機模型（Ollama、LM Studio、MLX）做實驗。
本機模型便宜又私密，但不夠穩：它會亂抓工具、說做了其實沒做、失敗了不講、編造數字。
我研究的是怎麼在模型外面那層程式處理掉這些問題，並且用數字證明有效。

| 專案 | 問題 | 結果 |
|---|---|---|
| [octopus-agent](https://github.com/claude4688/octopus-agent) | 個人 agent 框架（3.2 萬行、100+ 工具）怎麼防幻覺 | 陷阱題從 2/10 到 **8/10**；把確定的步驟交給程式，392 秒降到 **78 秒** |
| [copilot-sdk-lab](https://github.com/claude4688/copilot-sdk-lab) | 8B 小模型能不能當線上業務 | 自動評測 42 段對話：jailbreak 客人 **6/6 沒拿到折扣**，編造的回覆 **0** |
| [tw-stock-analytics](https://github.com/claude4688/tw-stock-analytics) | 讓 AI coding agent 依規格實作一個數字不能錯的系統 | 21 條偏離紀錄抓到規格本身的錯；LLM 只寫敘述、不准算數字 |

**也在本機試過影片生成**（MiniMax-H3 8-bit、Apple Silicon）：10 秒 960×544（加速版 4 步）約 10–12 分鐘，有同步生成的聲音。

<img src="assets/local-video-shiba.gif" width="400" alt="本機生成的影片：柴犬走在櫻花河岸">

## 做事的方法

- **先量再改。** 每個改動都要有前後的實測數字。
- **評測本身要先被驗證。** 我有一次的第一個分數就是測錯了東西。
- **只跑一次的分數不可信。** 有隨機性的系統要跑多次，看失敗的是不是同一批。
- **能用程式確定的事，不交給 LLM。** 又快，又不可能編造。

多數專案的原始碼沒有公開，repo 裡放的是問題、結果和心得；面試時可以現場展示。

**常用：** Python · TypeScript · FastAPI · Ollama · LM Studio · MLX · GitHub Copilot SDK · LangGraph · Playwright · MCP
