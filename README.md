# GDEMamba
Our code will be released upon acceptance of the paper.

# GDEMamba

## Environment

| Software         | Version        |
| ---------------- | -------------- |
| Operating system | Ubuntu 20.04   |
| Python           | `3.8`          |
| PyTorch          | `2.0.0+cu118`  |
| torchvision      | `0.15.1+cu118` |
| CUDA Runtime     | `11.8`         |
| NumPy            | `1.24.4`       |
| Albumentations   | `1.3.1`        |
| opencv-python    | `4.9.0.80`     |
| Pillow           | `10.4.0`       |

| Hardware | Single GPU setup                   |
| -------- | ---------------------------------- |
| CPU      | Intel Xeon Platinum 8352V          |
| GPU      | A single NVIDIA RTX 4080 SUPER GPU |

## Dataset Splits

**ISPRS Potsdam and Vaihingen** are split by original image before patches are cropped within each subset. All patches from the same original image belong to the same subset. For both datasets, checkpoints are selected using the validation set, and evaluation is performed on an independent test set.

| Dataset   | Subset | Number of original images | Original image IDs                                           |
| --------- | ------ | ------------------------: | ------------------------------------------------------------ |
| Potsdam   | Train  |                        21 | `2_11`, `2_12`, `3_10`, `3_11`, `3_12`, `4_10`, `4_11`, `5_10`, `5_11`, `5_12`, `6_8`, `6_9`, `6_10`, `6_11`, `6_12`, `7_7`, `7_8`, `7_9`, `7_10`, `7_11`, `7_12` |
| Potsdam   | Val    |                         1 | `2_10`                                                       |
| Potsdam   | Test   |                        14 | `2_13`, `2_14`, `3_13`, `3_14`, `4_13`, `4_14`, `4_15`, `5_13`, `5_14`, `5_15`, `6_13`, `6_14`, `6_15`, `7_13` |
| Vaihingen | Train  |                        15 | `1`, `3`, `5`, `7`, `11`, `13`, `15`, `17`, `21`, `23`, `26`, `28`, `32`, `34`, `37` |
| Vaihingen | Val    |                         1 | `30`                                                         |
| Vaihingen | Test   |                        17 | `2`, `4`, `6`, `8`, `10`, `12`, `14`, `16`, `20`, `22`, `24`, `27`, `29`, `31`, `33`, `35`, `38` |

Potsdam images `4_12` and `6_7` were excluded following label consistency checks. The remaining 36 images are included in the splits.

**LoveDA** follows the official patch splits. The table below lists the patch IDs for rural and urban areas; all ranges include both endpoints. The official validation set (Val) is used for checkpoint selection and local evaluation. The official test set (Test) provides images only.

| Official subset | Rural patch IDs and counts | Urban patch IDs and counts  | Total patches |
| --------------- | -------------------------- | --------------------------- | ------------: |
| Train           | `0–1365` (1,366 patches)   | `1366–2521` (1,156 patches) |         2,522 |
| Val             | `2522–3513` (992 patches)  | `3514–4190` (677 patches)   |         1,669 |
| Test            | `4191–5166` (976 patches)  | `5167–5986` (820 patches)   |         1,796 |

**Input and cropping.** Potsdam and LoveDA use RGB images, while Vaihingen uses the near-infrared, red, and green bands (IRRG). For Potsdam and Vaihingen, training patches of 1024 × 1024 pixels are extracted with a stride of 512 pixels. LoveDA directly uses the official 1024 × 1024 patches. Training samples from all three datasets are randomly rescaled and cropped to 768 × 768 pixels.

**Inference and checkpoint selection.** Validation and test inference use a single forward pass at the original image scale and orientation, with test time augmentation (TTA) disabled. For Potsdam and Vaihingen, evaluation uses windows of 1024 × 1024 pixels with a stride of 1024 pixels. LoveDA is evaluated one full patch at a time. The checkpoint from the epoch with the highest validation macro-averaged F1 score is selected; ties are resolved by choosing the earlier epoch.

**Evaluation metrics.** A confusion matrix is accumulated over the entire evaluation set before computing mean Intersection over Union (mIoU), macro-averaged F1, and Overall Accuracy (OA). For Potsdam and Vaihingen, mIoU and macro-averaged F1 are averaged over five classes: impervious surfaces, buildings, low vegetation, trees, and cars. OA is computed over all six classes, including clutter. For LoveDA, metrics are computed over all seven classes, including background, while unlabeled pixels are ignored.
