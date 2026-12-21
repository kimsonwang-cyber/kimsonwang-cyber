[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 /　 **01 of 05**　 /　 [English](#english)

# 影像收件、分析分流與報告
DICOM intake, routing and reports

![影像接收與報告流程圖。設備和網頁皆可提供影像，分析結果透過 API 回到檢視器。 / Two input paths, analysis jobs and a report viewer.](../assets/dicom.svg)

*合成資料示意圖 · Illustration with synthetic data*

**收到影像後，怎麼知道報告真的完成了？** 我把影像收件、分析執行與報告建立分開追蹤。即使設備已收到 DICOM C-STORE 成功回應，後端仍要核對分析輸出和報告狀態。

我用 Python 建立收件服務，也開發了網頁上傳介面。接收設備傳來的 CT 序列時，程式分別檢查灌流與非顯影影像，讓同一次檢查可以啟動兩種分析。MR 影像則先整理 DWI、ADC 與 FLAIR 序列。

我在 Node.js 報告 API 中以個案鍵查詢既有紀錄，避免重送時重複建報。跨機測試時，我從 Windows 模擬設備發送 CT 和 MR 影像，逐步核對 Linux 上的 Docker 工作、API 回應與網頁顯示。

## English

**How do I know a report is ready after a scanner sends an image?** I tracked storage, analysis and report creation as separate events. A successful C-STORE response confirms storage. The analysis job and report each need their own checks.

I built a Python receiver and a web upload interface. For CT, the receiver checks perfusion and non-contrast series independently, so one study can launch both analyses. For MR, it selects the DWI, ADC and FLAIR series before inference.

My Node.js API looks up the existing report by case key before writing a result. I tested the full path by sending CT and MR studies from a Windows simulator, following each Docker job on Linux and checking the report in the browser.

**Tools**　Python · pydicom · pynetdicom · Docker · Node.js · Express · Prisma

---

[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 ·　 [CTP →](ctp.md)
