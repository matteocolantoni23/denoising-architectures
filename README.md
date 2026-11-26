# Image denoising: architecture and distribution shift

A course project by **Matteo Colantoni and Giovanni Nocerino** (Deep Learning, Bocconi University, 2026). We compared fully connected, convolutional, hybrid, and U-Net denoisers under a shared experimental setup, asking what changes when spatial structure and skip connections are added.

The [annotated notebook](denoising_architectures.ipynb) includes model definitions, training, image comparisons, PSNR/SSIM/MAE evaluation, a Gaussian-noise intensity sweep, salt-and-pepper stress tests, and a controlled CIFAR-10 class holdout. MNIST provides a small baseline; CIFAR-10 supplies the architecture comparison. The notebook contains saved outputs so the reported observations can be inspected without retraining.

## One comparison

| CIFAR-10 denoiser | Parameters | In-distribution PSNR | In-distribution SSIM | Held-out-class PSNR | PSNR drop |
| --- | ---: | ---: | ---: | ---: | ---: |
| Full U-Net | 7,703,107 | 32.29 dB | 0.9621 | 31.88 dB | about 0.41 dB |
| Simplified U-Net | 467,875 | 31.37 dB | 0.9544 | 31.14 dB | about 0.23 dB |

The held-out classes were **deer** and **truck**, absent from training. The full U-Net achieved higher absolute PSNR both in-distribution and on the held-out classes. The smaller U-Net lost less PSNR under this particular shift, but the 0.18 dB difference in drops is suggestive only: these recorded results come from one experimental run, without a multi-seed uncertainty estimate. They do not establish general deployment robustness.

![U-Net denoising examples on the CIFAR-10 test set](unet_cifar10_examples.png)

Saved notebook output for the full U-Net at Gaussian noise standard deviation 0.05. Rows show noisy input, denoised output, and clean reference, respectively.

## Reproduce

1. Create a Python environment and install the packages in [`requirements.txt`](requirements.txt).
2. Open `denoising_architectures.ipynb` in Jupyter and run cells in order. Torchvision downloads MNIST and CIFAR-10 on first use. Set aside substantial training time; a GPU is helpful.

Dataset files and model weights are not included. The displayed notebook outputs record the original runs. Re-running training may give slightly different values across hardware and dependency versions.

The project was developed collaboratively: we designed the experimental roadmap and implemented the code together; Matteo curated the technical notebook narrative, and Giovanni prepared the formal report and presentation.

No license is assigned pending the two authors' agreement on release terms.
