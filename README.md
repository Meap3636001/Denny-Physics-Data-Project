# Denny — Attendance vs External Factors（幼兒園出席資料分析）

## 中文簡介
我是 Denny。本專案以幼兒園每日出席資料（真實或模擬）為例，展示我從原始資料到可解釋結論的完整流程：資料載入、清理、探索性分析、簡單模型擬合與視覺化。我會把所有程式碼與 notebook 放在此 repository 中，讓有興趣的人能直接重現我的分析流程與結果。

## English short intro
I am Denny. This project uses kindergarten attendance data (real or simulated) to demonstrate my end-to-end workflow: data ingestion, cleaning, exploratory analysis, simple model fitting, and visualization. All code and notebooks are included so others can reproduce the analysis and results.

---

## 我為什麼做這個專案 / Why I did this project
我選擇這個題材，主要是因為它具備典型資料分析的所有步驟（raw → clean → model → report），可以清楚呈現我在資料處理與實驗式分析上的能力。這些能力與物理研究中處理實驗資料、估計不確定度與檢驗模型的流程非常相近，因此我把該專案當作展現我能處理實驗性資料的範例。

I chose this topic because it contains the typical stages of data work (raw → clean → model → report), which clearly show my skills in data processing and empirical analysis. These skills closely map to tasks in physics research—handling experimental data, uncertainty quantification, and model validation—so this project serves as an example of my capability to work with experimental-style datasets.

---

## 我在專案中要完成的工作（Deliverables I will provide）
- `notebooks/attendance_analysis.ipynb`：Jupyter notebook，包含資料處理、分析步驟與圖表。  
- `data/attendance_sample.csv`：範例資料（如使用真實資料則以適當方式處理與脫敏）。  
- figs/ 或 `demo/`：我會放關鍵圖表或 demo GIF，讓檢視者不用執行程式也能快速看出結果。  
- `requirements.txt`：環境與套件清單（方便他人重現）。  
- （選）`report.pdf`：我會提供 1–2 頁的簡短報告，說明方法、結果與討論。

- notebooks/attendance_analysis.ipynb : Jupyter notebook with processing steps and plots.  
- data/attendance_sample.csv : example dataset (sensitive data will be anonymized or simulated).  
- figs/ or demo/ : key figures or demo GIFs for quick inspection.  
- requirements.txt : list of dependencies for reproducibility.  
- (optional) report.pdf : a 1–2 page short report describing methods, results and discussion.

---

## 為什麼這個專案能反映我的物理能力（How this relates to physics）
- 我在專案中實作的流程（資料清理、誤差估計、模型擬合、殘差檢視）與物理實驗常見的分析步驟一致。  
- 若資料具有時間序列特性，我會採用趨勢/季節性拆解與頻譜分析，這與物理中處理振動或訊號的思路相同。  
- 我會在 notebook 中呈現不確定度估計（例如用 bootstrap 或誤差傳遞），並把結果在圖表與短報告中解釋清楚，方便在申請研究助理或碩士時引用。

- The processing steps I implement—data cleaning, uncertainty estimation, model fitting, and residual analysis—mirror common practices in physics experiments.  
- For time-series data, I apply trend/seasonality decomposition and spectral analysis, which align with methods used for signal and vibration analysis in physics.  
- I include uncertainty quantification (e.g., bootstrap or error propagation) in the notebook and explain findings in figures and a short report, so these materials can be cited for RA or graduate applications.

---

## 資料格式範例 / Data format example
範例 `attendance_sample.csv`（示意）：
