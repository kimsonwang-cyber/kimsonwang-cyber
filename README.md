![Medical Imaging AI · 醫學影像 AI 與全端開發 · kimsonwang-cyber](./assets/overview.svg)

我依醫師的需求，從零開發了一套**醫學影像輔助判讀系統**。影像從放射設備直傳或由網頁上傳後，系統會辨識序列、自動啟動分析，讓醫師在瀏覽器裡比對原始切片、病灶遮罩與量測結果。

I built a **medical imaging system** around how physicians review scans. It accepts DICOM studies from scanners or a browser, routes each series to the right analysis and displays the results alongside the original images.

## 五項作品 · Selected projects

| 專案 · Project | 功能與設計 · What I built |
| :-- | :-- |
| **[DICOM · 影像收件與自動分流](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/dicom.md)**<br>[DICOM routing](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/dicom.md) | 依序列啟動 CT 或 MRI 分析，讓重送的結果回到同一份報告。<br>Route CT and MR series and handle retries without creating duplicate reports. |
| **[CTP · 腦灌流分析](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/ctp.md)**<br>[CT perfusion](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/ctp.md) | 從動態 CT 計算血流量與灌流延遲，並列顯示兩種異常範圍。<br>Turn time series into perfusion maps and compare low-flow and delayed regions. |
| **[ASPECTS · 腦部 CT 分區評分](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/aspects.md)**<br>[Regional scoring](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/aspects.md) | 在原始切片標出扣分位置，讓醫師從總分回查十個腦區的判定。<br>Trace a CT score back to the regions and slices that contributed to it. |
| **[MRI · 病灶分割與體積量測](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/mri.md)**<br>[Lesion segmentation](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/mri.md) | 對齊 DWI、ADC 與 FLAIR，讓醫師比對原圖、病灶遮罩和體積差。<br>Align three MR sequences and compare lesion masks and volumes in the viewer. |
| **[DTI · 白質纖維追蹤](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/dti.md)**<br>[3D tractography](https://github.com/kimsonwang-cyber/kimsonwang-cyber/blob/main/projects/dti.md) | 圈選感興趣區域，在三個切面與 3D 視圖觀察纖維束和腫瘤的位置。<br>Select a seed region and explore fiber pathways in linked 2D and 3D views. |

## 我的角色 · My role

我獨立負責前後端開發、模型重新訓練及部署。我也在 Windows 模擬放射設備，將 CT 與 MR 影像傳到 Linux 主機，確認分析結果能經由 API 回傳並顯示在網頁上。

As the sole application developer, I wrote the frontend and backend, retrained models and deployed the services. I also tested the full workflow from a Windows scanner simulator to Docker jobs on Linux, the report API and the browser viewer.

**AI & imaging**　Python · PyTorch · TensorFlow · nnU-Net · SimpleITK · MRtrix3  
**Web & deployment**　JavaScript · Node.js · REST API · Docker · Linux

---

圖解使用合成資料，原始碼保留於私人倉庫。  
All figures use synthetic data. The source repositories are private.
