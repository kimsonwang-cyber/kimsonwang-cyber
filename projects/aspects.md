[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 /　 **03 of 05**　 /　 [English](#english)

# 腦部 CT 分區評分與複核
Reviewing regional CT scores

![三張合成切片逐區投票，十個區域中兩區獲得至少兩票。 / Three-slice voting across ten illustrative regions.](../assets/aspects.svg)

*合成資料示意圖 · Illustration with synthetic data*

**兩種方法得到相同總分，扣分的腦區也相同嗎？** 為了讓醫師逐區核對，我保留了十個腦區各自的判定，並把分區邊界與扣分位置疊回原始 CT 切片。

我比較左右對應區域的平均 CT 值（HU）與低 HU 像素比例，再整合中心切片和兩張相鄰切片的結果。每區至少需要兩票才會標記。圖中 M2 有三票、M4 有兩票，因此兩區都標記。只有一票的 M5 則保留紀錄。

比較三種演算法時，我把分區結果和選片狀態放進同一張表。像素不足、選片異常或缺少必要紀錄的項目會標為需複核。

## English

**If two methods give the same score, did they flag the same regions?** I retained the decision for each of the ten regions and overlaid region boundaries and deductions on the source CT slices for review.

I compared mean Hounsfield units (HU) and the proportion of low-HU pixels in mirrored regions. I then combined the central slice with its two neighbors. A region needs at least two votes to be flagged. In the diagram, M2 gets three votes and M4 gets two. Both are flagged. M5 only gets one.

To compare three methods, I exported the regional decisions alongside slice-selection status. I marked regions with too few pixels, invalid slice selection or incomplete records for review.

**Tools**　Python · NumPy · SimpleITK · PyTorch

---

[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 ·　 [MRI →](mri.md)
