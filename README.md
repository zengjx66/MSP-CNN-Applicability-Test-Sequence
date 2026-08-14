# MSP-CNN: Multi-Stage Prediction CNN for Fast CU Partition in VVC Screen Content Coding

> **Jing Chen**, **Jiaxin Zeng**, **Huanqiang Zeng**, Xudong Zhang, Qi Lin  
> IEEE Transactions on Multimedia, 2026  
> doi: [10.1109/TMM.2026.3680425](https://doi.org/10.1109/TMM.2026.3680425)

## Abstract
Versatile Video Coding Screen Content Coding
(VVC-SCC), as the latest screen content coding standard, im
proves the encoding efficiency significantly while increasing the
computational complexity. In VVC-SCC, the exhaustive search
for recursive rate distortion optimization (RDO), especially the
Quad-Tree plus Multi-Type Tree (QTMTT) structures for coding
unit (CU) partitioning, occupies most of the encoding time.
Therefore, this paper proposes a method to reduce the encoding
complexity of VVC-SCC from the perspective of CU partitioning.
To predict various stages of CU partitioning, a Multi-Stage
Prediction Convolutional Neural Network (MSP-CNN) model is
designed. A comprehensive dataset containing partition modes
and rate distortion (RD) costs corresponding to all CU sizes is
constructed to train the MSP-CNN model. The model outputs the
probabilities of all possible partition modes for current CU by
analyzing encoded frames, thus obtaining the partition result for
all CUs in the current frame. Considering that prediction network
errors may seriously affect the RD performance of the encoder,
two modes are designed to balance encoding complexity and
RD performance by utilizing multi-stage thresholds and adaptive
thresholds based on screen content edge features. Experimental
results demonstrate that the proposed method reduces the intra
coding time by 46.86% while maintaining the encoding quality,
which outperforms the state-of-the-art fast CU partitioning
methods for VVC-SCC.


## Key Features

- Multi-stage CNN architecture (one subnet per CU depth: 64→32→16→8→4) with residual blocks
- Input: luma CU pixels + normalized QP → output: per-stage partition-mode probabilities
- Early termination of QTMT RDO based on predicted probabilities
- Adaptive threshold variant using screen-content edge maps (Sobel / gradient magnitude)
- Drop-in integration into VTM encoder loop

## Dataset

We provide the screen content video sequences and JVET CTC 444 test set used for CU partition label mining and evaluation. Please download from the following Baidu Pan links:

| Dataset | Description | Link | Extraction Code |
|---------|-------------|------|-----------------|
| **SCVEandCTC444** | Screen Content Video sequences + JVET CTC 444 test set (used for CU partition label mining & evaluation) | [Baidu Pan](https://pan.baidu.com/s/1FsvtasOoAEkTXZwpzHFvRw?pwd=a6tw) | `a6tw` |
| **VVC-SCC Set** | Additional screen content sequences for training & BD-BR / ΔT testing | [Baidu Pan](https://pan.baidu.com/s/1SjE3yn_WtBRCTkFzhvfRjA?pwd=3zir) | `3zir` |

After downloading, organize the sequences according to your VTM encoding pipeline and update the sequence list file before running CU trace extraction.

## Citation
@article{zeng2025hffcnn,
  author  = {Zeng, Jiaxin and Chen, Jing and Zeng, Huanqiang and Zhang, Xudong and Lin, Qi},
  title   = {Hierarchical Feature Fusion CNN: Fast Intra Prediction Mode Decision for VVC Screen Content Coding},
  journal = {IEEE Signal Processing Letters},
  volume  = {32},
  pages   = {2229--2233},
  year    = {2025},
  publisher = {IEEE}
}

@article{chen2026mspcnn,
  author  = {Chen, Jing and Zeng, Jiaxin and Zeng, Huanqiang and Zhang, Xudong and Lin, Qi},
  title   = {Multi-Stage Prediction CNN: Fast CU Partition for VVC Screen Content Coding},
  journal = {IEEE Transactions on Multimedia},
  year    = {2026},
  doi     = {10.1109/TMM.2026.3680425}
}

