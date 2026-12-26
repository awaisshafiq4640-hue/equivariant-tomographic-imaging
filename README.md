# Equivariant Tomographic Imaging and Missing-Wedge Reconstruction

**Muhammad Awais Shafiq**

Master 2 PRIDI — Radiation Physics, Detector, Instrumentation and Imaging  
University of Strasbourg, France

## Overview

This project investigates the mathematical and computational foundations
of limited-angle tomographic reconstruction, with particular emphasis
on missing-wedge artifacts, inverse problems, rotational equivariance,
measurement distribution matching and unsupervised deep learning.

The project is inspired by research on equivariant imaging and
cryo-electron tomography (cryo-ET).

All experiments use synthetic data and controlled numerical models.

## Research Objectives

- Model three-dimensional Fourier-domain acquisition.
- Investigate limited-angle reconstruction artifacts.
- Analyze operator rank, null spaces and injectivity.
- Implement Haar-uniform rotations on SO(3).
- Investigate Fourier mask commutation and rotational covariance.
- Implement measurement-consistency optimization.
- Evaluate measurement distribution matching using Maximum Mean Discrepancy (MMD).
- Develop an unsupervised three-dimensional convolutional reconstruction network.

## Experimental Workflow

| Experiment | Description |
|---|---|
| 01 | Synthetic 3D phantom generation |
| 02 | Fourier-domain missing-wedge acquisition |
| 03 | Quantitative missing-wedge reconstruction |
| 04 | Null-space ambiguity analysis |
| 05 | Haar-uniform rotations and interpolation |
| 06 | Fourier operator commutation |
| 07 | Combined measurement operators and injectivity |
| 08 | Measurement-consistency optimization |
| 09 | Distribution matching using MMD |
| 10 | Unsupervised equivariant deep learning |

## Selected Scientific Results

### 1. Synthetic Three-Dimensional Phantom

A numerical phantom containing spherical structures, an ellipsoidal
outer shell and elongated internal structures was generated on a
64 × 64 × 64 voxel grid.

![Synthetic 3D phantom](results/01_Synthetic_3D_Phantom.png)

### 2. Fourier Missing-Wedge Acquisition

The acquisition process was modeled using binary angular Fourier masks.

| Maximum tilt angle | Fourier coverage | Retained spectral energy |
|---|---:|---:|
| ±30° | 28.906% | 42.913% |
| ±45° | 51.538% | 55.968% |
| ±60° | 71.118% | 63.265% |
| ±75° | 86.548% | 76.704% |
| ±90° | 100.000% | 100.000% |

![Fourier acquisition](results/02_Fourier_Missing_Wedge.png)

### 3. Missing-Wedge Reconstruction

Zero-filled inverse Fourier reconstruction was evaluated using
RMSE, PSNR, correlation and relative reconstruction error.

| Maximum tilt angle | RMSE | PSNR (dB) |
|---|---:|---:|
| ±30° | 0.131039 | 21.459 |
| ±45° | 0.115084 | 22.586 |
| ±60° | 0.105116 | 23.373 |
| ±75° | 0.083709 | 25.351 |
| ±90° | Approximately zero | Infinite |

The numerical reconstruction errors agreed with analytical
predictions derived from Parseval's theorem.

![Missing-wedge reconstruction](results/03_Missing_Wedge_Reconstruction.png)

![Quantitative reconstruction analysis](results/03_Reconstruction_Metrics.png)

### 4. Null-Space Ambiguity

For the ±60° acquisition geometry:

| Parameter | Value |
|---|---:|
| Image-space dimension | 262,144 |
| Operator rank | 186,432 |
| Null-space dimension | 75,712 |
| Null-space percentage | 28.882% |

Different reconstructed volumes produced identical measurements
to numerical precision, demonstrating that measurement consistency
alone does not guarantee exact reconstruction.

![Null-space ambiguity](results/04_Null_Space_Ambiguity.png)

![Measurement consistency](results/04_Measurement_Consistency.png)

### 5. Haar-Uniform Rotations

A total of 5,000 Haar-uniform rotations were generated and
numerically validated.

The experiments investigated:

- Rotation matrix orthogonality.
- Determinant preservation.
- Rotational isotropy.
- Theoretical rotation-angle distributions.
- Interpolation-induced reconstruction errors.

| Interpolation method | Round-trip error |
|---|---:|
| Nearest neighbor | 27.44% |
| Linear | 26.41% |
| Cubic | 14.47% |

These results correspond to the particular arbitrary rotation
investigated in the interpolation sensitivity experiment.

![3D volume rotations](results/05_3D_Volume_Rotations.png)

![Haar rotation analysis](results/05_Haar_Rotation_Analysis.png)

### 6. Fourier Operator Commutation

The mathematical properties of Fourier acquisition operators
were investigated.

Fourier mask commutation and rotational covariance were
validated for exact grid rotations to approximately machine precision.

Acquisition and rotation were also shown not to commute
in the investigated example.

![Fourier mask commutation](results/06_Fourier_Mask_Commutation.png)

![Operator validation](results/06_Operator_Validation.png)

### 7. Combined Measurement Operators and Injectivity

Complementary acquisition orientations were investigated to
determine conditions for eliminating null-space ambiguity.

| Maximum tilt | Combined Fourier coverage |
|---|---:|
| ±30° | 57.788% |
| ±45° | 100% |
| ±60° | 100% |
| ±75° | 100% |
| ±90° | 100% |

Full-rank combined operators enabled exact numerical recovery
when independent noiseless measurements were available.

Rotating an existing incomplete reconstruction did not
independently recover missing information.

![Combined measurements](results/07_Combined_Measurement_Reconstruction.png)

![Rank and injectivity](results/07_Rank_and_Injectivity_Analysis.png)

### 8. Measurement-Consistency Optimization

Gradient descent was implemented using several initialization
strategies.

| Method | RMSE | Relative image error |
|---|---:|---:|
| Zero initialization | 0.105116 | 60.61% |
| Random initialization | 0.113993 | 65.73% |
| Smooth initialization | 0.117655 | 67.84% |
| Nonnegative projected GD | 0.068052 | 39.24% |

The analytical invariance of the null-space component was
numerically confirmed.

Adding a nonnegativity constraint reduced reconstruction
RMSE by approximately 35.26% compared with zero initialization.

![Optimization convergence](results/08_Optimization_Convergence.png)

![Optimization reconstruction](results/08_Optimization_Reconstructions.png)

### 9. Measurement Distribution Matching

Maximum Mean Discrepancy was implemented using multiscale
Gaussian kernels to compare synthetic measurement populations.

| Reconstruction | Unbiased MMD² | Permutation p-value |
|---|---:|---:|
| Independent ground truth | -0.003029 | 0.970 |
| Zero-filled reconstruction | 0.080739 | 0.005 |
| Random initialization | 0.080997 | 0.005 |
| Nonnegative GD | 0.014397 | 0.005 |

The nonnegative reconstruction reduced the empirical
distribution discrepancy by approximately 82.17%
relative to zero-filling.

The tests are exploratory, and the negative unbiased
MMD estimate reflects finite-sample variability.

![MMD distribution analysis](results/09_MMD_Distribution_Analysis.png)

### 10. Unsupervised Equivariant Deep Learning

A differentiable three-dimensional convolutional neural
network was implemented using PyTorch.

The reconstruction framework combines:

- Hard measurement consistency.
- Haar-uniform volume rotations.
- Equivariant imaging loss.
- Multiscale MMD distribution matching.
- Unsupervised optimization without paired ground-truth targets.

#### Network Configuration

| Parameter | Value |
|---|---|
| Volume dimensions | 32 × 32 × 32 |
| Trainable parameters | 2,177 |
| Training measurements | 64 |
| Held-out test orientations | 24 |
| Independent reference measurements | 32 |
| Optimizer | Adam |
| Learning rate | 0.002 |
| Training steps per model | 120 |
| Framework | PyTorch |

#### Test Performance

| Method | Mean RMSE | Relative image error | Test MMD² |
|---|---:|---:|---:|
| Zero-filled | 0.073576 | 52.37% | 0.135019 |
| Nonnegative GD | 0.042425 | 30.20% | 0.058255 |
| Equivariant CNN | 0.042962 | 30.58% | 0.050733 |
| Equivariant CNN + MMD | 0.043714 | 31.11% | 0.047913 |

Compared with zero-filled reconstruction, the equivariant
CNN with MMD achieved:

- Approximately **40.59% lower reconstruction RMSE**.
- Approximately **64.51% lower measurement distribution discrepancy**.
- Measurement-consistency residuals of approximately 10⁻⁷.

Nonnegative gradient descent achieved the lowest mean RMSE,
whereas equivariant learning with MMD achieved the lowest
test distribution discrepancy.

![Deep learning performance](results/10_Deep_Learning_Performance.png)

![Deep learning reconstruction](results/10_Deep_Learning_Reconstruction.png)

## Repository Structure

```text
equivariant-tomographic-imaging/
├── Equivariant_Tomographic_Imaging.ipynb
├── results/
│   ├── Figures (.png)
│   ├── Quantitative results (.csv)
│   ├── Numerical arrays (.npz)
│   └── Trained model weights (.pt)
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

## Software Requirements

- Python
- NumPy
- SciPy
- Matplotlib
- pandas
- PyTorch
- Jupyter Notebook

## How to Run

Clone the repository:

```bash
git clone https://github.com/awaisshafiq4640-hue/equivariant-tomographic-imaging.git
```

Enter the project directory:

```bash
cd equivariant-tomographic-imaging
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Equivariant_Tomographic_Imaging.ipynb` and execute
Experiments 01 through 10 in sequence.

The final experiment automatically uses CUDA when available
and otherwise runs on the CPU.

## Scientific Limitations

This project is a preliminary synthetic numerical investigation.

- Acquisition is modeled using idealized binary Fourier masks.
- Real cryo-electron tomography data are not used.
- Physical acquisition noise and electron scattering are not
  explicitly modeled.
- Arbitrary rotations introduce numerical interpolation errors.
- Neural network training uses reduced-resolution volumes.
- Training and testing use different orientations of a single phantom.
- Generalization to independent biological structures is not established.
- Statistical superiority between reconstruction methods is not established.
- The implementation does not reproduce the complete ICECREAM algorithm
  or establish a general exact-recovery theorem.

## Future Work

- Real cryo-electron tomography reconstruction.
- Noise-aware acquisition and learning.
- Larger and more diverse 3D training datasets.
- SO(3)-equivariant neural architectures.
- Advanced measurement distribution matching.
- Mathematical exact-recovery conditions.
- Sensitivity analysis of interpolation and discretization.
- GPU-accelerated reconstruction.

## References

1. D. Chen, J. Tachella and M. E. Davies.
   *Equivariant Imaging: Learning Beyond the Range Space.*
   IEEE/CVF International Conference on Computer Vision (ICCV),
   pp. 4359–4368, 2021.

2. V. Kishore, V. Debarnot, R. D. Righetto, B. D. Engel
   and I. Dokmanić.
   *Icecream: High-fidelity equivariant cryo-electron tomography.*
   Acta Crystallographica Section D, 2026.

## Related Projects

- [Mammography Image Quality](https://github.com/awaisshafiq4640-hue/mammography-image-quality)
- [EEG Brain Activity Mapping](https://github.com/awaisshafiq4640-hue/eeg-brain-activity-mapping)
- [C-arm Geometric Calibration](https://github.com/awaisshafiq4640-hue/carm-geometric-calibration)
- [Ultrasound Shear-Wave Elastography](https://github.com/awaisshafiq4640-hue/ultrasound-shear-wave-elastography)

## Author

**Muhammad Awais Shafiq**

Master 2 PRIDI — University of Strasbourg, France

Research interests:

- Medical imaging
- Inverse problems
- Computational physics
- Signal and image processing
- Tomographic reconstruction
- Scientific machine learning

Email: mashafiq@etu.unistra.fr

[LinkedIn](https://www.linkedin.com/in/muhmmad-awais-shafiq-a846631b1/)

## License

MIT License.
