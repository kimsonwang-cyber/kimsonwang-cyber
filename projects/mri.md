[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 /　 **04 of 05**　 /　 [English](#english)

# 多序列 MRI 病灶分割與比對
Comparing lesion masks across MR sequences

![同一座標格上的兩組合成遮罩與其差集。 / Two synthetic masks on a shared grid and the voxels unique to DWI.](../assets/mri.svg)

*合成資料示意圖 · Illustration with synthetic data*

**兩張圖的尺寸相同，遮罩為什麼還會偏移？** 矩陣大小相同的影像仍可能有不同的原點、方向與體素間距。我在疊圖前先核對這些資訊，再把影像與遮罩放到同一座標系。

我實作 DWI、ADC、FLAIR 序列篩選與對齊，串接 nnU-Net 推論並處理分割結果。重採樣時，灰階影像使用線性插值，遮罩使用最近鄰插值，以保留原始標籤。

我讓網頁的原圖與遮罩採用相同切片、方向和裁切範圍。比對 DWI 與 FLAIR 時，系統也會找出只在 DWI 遮罩中出現的位置，再按體素大小換算體積。圖例中，DWI 遮罩的 29 個體素有 14 個與 FLAIR 重疊，剩下 15 個只出現在 DWI。

## English

**Why can a mask shift even when the image dimensions match?** The same matrix size can describe different origins, orientations and voxel spacings. I check those properties before placing each image and mask in a shared coordinate system.

I implemented DWI, ADC and FLAIR selection and alignment, integrated nnU-Net inference and post-processed its masks. I used linear interpolation for grayscale images and nearest-neighbor interpolation to preserve discrete mask labels.

The viewer uses the same slice, orientation and crop for each image and overlay. I also compute the voxels present in the DWI mask but absent from the FLAIR mask, then convert that count to a volume. In this example, 14 of the 29 DWI voxels overlap with FLAIR, leaving 15 unique to DWI.

**Tools**　Python · SimpleITK · NumPy · SciPy · nnU-Net · Matplotlib

---

[← 作品集 · Portfolio](https://github.com/kimsonwang-cyber)　 ·　 [DTI →](dti.md)
