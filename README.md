# PETase-Design
海大 生科系 鄒文雄教授指導的專題題目 PETase
# 🧬 De Novo PETase Protein Design Pipeline (PETv1 – PETv5)

**作者 / 維護者**：Oliver (施程耀)  
**所屬單位**：國立臺灣海洋大學 生命科學暨生物科技學系 — 鄒文雄實驗室 (Tsou Lab)  
**核心技術棧**：`RFdiffusion2` · `LigandMPNN` · `Chai-1` · `Boltz-2` · `UCSF ChimeraX`
**聯絡方式**:(Gmail)oliver08550855@gmail.com
---

## 📖 專案簡介 (Overview)

本專案致力於利用生成式人工智慧與全原子物理預測模型，從頭設計（*De novo* design）具備聚對苯二甲酸乙二酯（PET）水解活性的新型酵素（PETase）。以天然 *Ideonella sakaiensis* PETase（PDB: `5XH3`，配體為 HEMT / `856`）的催化三聯體（Catalytic Triad: `Ser131`–`His208`–`Asp177`）與疏水口袋作為 Theozyme 約束條件，歷經五個版本的拓樸與幾何約束演化（v1 至 v5），建立了一套結合 **「幾何硬性篩選（Fail-Fast Geometry Filtering）→ 結構信心度排序 → ChimeraX 微觀驗證」** 的高通量自動化設計產線。

---

## 📂 專案目錄與最新絕對路徑架構 (Directory & Absolute Paths)

目前最新且最完整的實驗管線與篩選工具皆部署於實驗室伺服器（`lisa`）之空間中。以下列出各核心模組與最新版本的**絕對路徑**：

### 1. 配置檔與生成管線 (RFdiffusion2 & LigandMPNN)
* **Benchmark 任務定義檔（最新 V5 版）**：  
  `/nas/lab/oliver/RFdiffusion_V2/rf_diffusion/benchmark/PETv5.json`  
  *功能*：定義輸入結構 `5XH3_clean.pdb`、配體 `856`、Contig 區間以及不連續原子級鎖定（`active_site_unindexed_atomic`）。
* **Hydra 執行參數設定檔（最新 V5 版）**：  
  `/nas/lab/oliver/RFdiffusion_V2/rf_diffusion/benchmark/configs/PETv5.yaml`  
  *功能*：指定輸出路徑、呼叫 `enzyme_bench_n41` 預設模板與 `RFD_173.pt` 權重進行骨架與 MPNN 序列生成。
* **殘基絕對座標映射表（自動化幾何篩選輸入源）**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv5/ligmpnn/pdbs_position_fixed_0.jsonl`  
  *功能*：記錄每個生成設計（`cond0_N`）在重新串接骨架後，鎖定之催化胺基酸的實際 1-based 絕對編號。

### 2. 後處理與自動化篩選腳本 (Post-Processing & Filtering)
*(註：早期 `find_active_site.sh`、`filter_geometry.sh`、`rank_and_boltz.sh` 等單體腳本已整併並汰換為以下模組化 Python 產線)*
* **篩選器主目錄**：  
  `/nas/lab/oliver/RFdiffusion_V2/filter/`
* **階段一：催化三聯體幾何硬性篩選器**：  
  `/nas/lab/oliver/RFdiffusion_V2/filter/3_chai_geometry_filter.py`  
  *功能*：讀取 `pdbs_position_fixed_0.jsonl` 映射座標，量測 `Ser@OG–His@NE2`、`Asp@OD1/2–His@NE2` 與 `Ser@OG–Ligand@C09` 空間距離，淘汰催化核心崩壞的結構。
* **階段二：多維度信心度綜合評分與排序腳本**：  
  `/nas/lab/oliver/RFdiffusion_V2/filter/4_chai_score_rank.py`  
  *功能*：整合幾何距離誤差、Chai-1 `ipTM`、`pTM` 與 `complex pLDDT` 計算綜合加權分數（Aggregate Score），輸出排序總表（如 `final_chai_rank.csv`）。
* **階段三：Top N 候選結構自動打包工具**：  
  `/nas/lab/oliver/RFdiffusion_V2/filter/5_collect_top_candidates.py`  
  *功能*：依據排序結果自動提取前 $N$ 名優勝者的 `.pdb` 結構檔與評分紀錄，集中歸檔以供視覺化檢驗。

### 3. 最新成果輸出與冠軍模型 (Latest Outputs & Top Candidates)
* **PETv5 輸出根目錄**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv5/`
* **PETv5 最終 Top 10 入圍 PDB 與評分資料夾**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv5/analysis/top_candidates/`
* **PETv5 Aggregate Score 冠軍骨架（`cond0_32`）**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv5/run_active_site_unindexed_atomic_cond0_32-atomized-bb-False.pdb`  
  *(對應固定催化殘基編號：`["A33", "A34", "A61", "A81", "A111"]`)*
* **PETv5 綜合表現最佳候選骨架（`cond0_75`）**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv5/run_active_site_unindexed_atomic_cond0_75-atomized-bb-False.pdb`  
  *(對應固定催化殘基編號：`["A45", "A46", "A85", "A114", "A149"]`)*
* **歷史對照基準 — PETv3 最佳骨架（`cond0_124`）**：  
  `/nas/lab/oliver/RFdiffusion_V2/pipeline_outputs/PETv3/run_active_site_unindexed_atomic_cond0_124-atomized-bb-False.pdb`  
  *(對應固定殘基編號：`["A39", "A40", "A108", "A109", "A110", "A141", "A167"]`)*

---

## 🔄 自動化工作流程 (Workflow Architecture)

本專案打破「僅依賴折疊分數（pLDDT）挑選蛋白」的盲點，確立 **Geometry First（幾何優先）** 的三道關卡篩選哲學：

```text
[輸入結構: 5XH3_clean.pdb + Ligand: 856 (HEMT)]
                       │
                       ▼
       1. RFdiffusion2 (All-Atom / Unindexed Atomic)
          依據 PETv5.json 與 PETv5.yaml 生成全新蛋白質骨架
                       │
                       ▼
       2. LigandMPNN (Sequence Design)
          鎖定催化關鍵殘基，針對新骨架設計高親和力胺基酸序列
          產出座標映射檔: pdbs_position_fixed_0.jsonl
                       │
                       ▼
       3. Chai-1 / Boltz-2 (Structure Prediction)
          進行全原子複合物結構折疊與信心度評估 (*.json / compiled_metrics.csv)
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
[第一關：幾何硬性篩選]         [第二關：信心度綜合排序]
3_chai_geometry_filter.py      4_chai_score_rank.py
(檢驗 Ser-His-Asp 與受質距離)   (整合 ipTM, pTM, pLDDT, 距離)
        └──────────────┬──────────────┘
                       ▼
        5_collect_top_candidates.py
        自動匯出 Top 10 候選結構至 analysis/top_candidates/
                       │
                       ▼
[第三關：UCSF ChimeraX 微觀人工驗證]
檢驗催化三聯體攻擊角度、雙硫鍵完整性及 Oxyanion Hole (NH → O10) 氫鍵


https://app.notion.com/p/PETase-design-322ac9fc74a9803ba333c0784a0e42e3?source=copy_link notion 實驗記錄
