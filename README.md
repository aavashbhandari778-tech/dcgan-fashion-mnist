# Image Generation with a Deep Convolutional GAN on Fashion-MNIST

A deep convolutional generative adversarial network (DCGAN) in PyTorch learns to generate Fashion-MNIST clothing images.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project trains a deep convolutional generative adversarial network (DCGAN) in PyTorch on the 60,000 training images of Fashion-MNIST. A convolutional generator turns random noise into 28 × 28 clothing images, and a convolutional discriminator learns to tell them from real ones. Both are trained with Adam (learning rate 0.0002) and batch size 128 for 5 epochs. Samples from the same fixed noise are shown after epoch 1 and epoch 5. The notebook was re-run on 11 December 2026 on a 4-core CPU in about 8 minutes. No quantitative quality measure such as FID was computed, and no random seed is set.

## Problem statement

The task is generative modelling: learn to produce new images that look like Fashion-MNIST clothing items.

## Dataset

Fashion-MNIST (Xiao et al., 2017) [1]: 60,000 training images, downloaded automatically by `torchvision`. Licence: [MIT](https://github.com/zalandoresearch/fashion-mnist/blob/master/LICENSE). The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Convolutional generator and discriminator in PyTorch, following the DCGAN design [2].
- Adam (learning rate 0.0002), batch size 128, 5 epochs.

## Evaluation protocol

No held-out evaluation. Visual inspection of samples from fixed noise, and loss curves.

## Results

Cell numbers count from 1. This project has no held-out evaluation.

![DCGAN samples](figures/dcgan_samples_epoch1_epoch5.png)

Figure 1. Samples from the same fixed noise after epoch 1 (left) and epoch 5 (right) (cell 4).

Re-run on 11 December 2026 with the versions in `requirements.txt`; it ran without errors and the losses were similar to the saved run (no seed is set, so exact values differ).

## Discussion and limitations

- No quantitative quality measure (such as FID) was computed.
- No random seed is set, so results vary slightly between runs.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_dcgan_fashion_mnist.ipynb` from top to bottom. The notebook downloads its data automatically. It took about 8 minutes on a 4-core CPU.

## Project structure

```
dcgan-fashion-mnist/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_dcgan_fashion_mnist.ipynb
├── data/
│   └── README.md
├── figures/
└── results/
    └── metrics.md
```

## References

1. Xiao, H., Rasul, K., & Vollgraf, R. (2017). *Fashion-MNIST: A novel image dataset for benchmarking machine learning algorithms* (arXiv:1708.07747). https://arxiv.org/abs/1708.07747
2. Radford, A., Metz, L., & Chintala, S. (2016). Unsupervised representation learning with deep convolutional generative adversarial networks. In *International Conference on Learning Representations*.

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). Fashion-MNIST keeps its own licence (MIT) and is not included here.
