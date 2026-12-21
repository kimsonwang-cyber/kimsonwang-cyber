[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 /　 **05 of 05**　 /　 [English](#english)

# 白質纖維追蹤與三維檢視
White matter tracking and 3D viewing

![數學生成的示意路徑，顯示感興趣區域選取前後的路徑差異。 / Synthetic paths before and after filtering by a region of interest.](../assets/dti.svg)

*合成資料示意圖 · Illustration with synthetic data*

**選取一個區域後，哪些纖維路徑會經過它？** 我開發了網頁式三維檢視器，讓使用者圈選感興趣區域（ROI），在軸向、冠狀、矢狀切面與 3D 視圖中觀察纖維束和腫瘤的相對位置。

我撰寫影像與梯度檔的配對檢查，核對四維影像的體積數和梯度向量數，再串接 FSL Eddy、MRtrix3 與 TractSeg，完成校正、張量擬合、分束及追蹤。

我分開記錄分束與追蹤狀態。檢查視圖時，先固定種子區域並旋轉視角，確認路徑在空間中的位置保持一致，再改動種子區域，核對回傳座標及畫面更新。

## English

**Which fiber paths pass through a selected region?** I built a web viewer with a region-of-interest (ROI) editor and linked axial, coronal, sagittal and 3D views. Users can inspect how fiber bundles run relative to a tumor.

I matched 4D diffusion images to their gradient files and checked volume counts against gradient vectors. I integrated FSL Eddy, MRtrix3 and TractSeg for correction, tensor fitting, bundle segmentation and tracking.

I recorded segmentation and tracking status separately. To check the viewer, I rotated the scene with the seed fixed and verified that paths stayed in place. I then moved the seed and checked the returned coordinates against the updated view.

**Tools**　Python · Bash · FSL Eddy · MRtrix3 · TractSeg · Docker

---

[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 ·　 [五項作品 · All projects](https://github.com/kimsonwang-cyber)
