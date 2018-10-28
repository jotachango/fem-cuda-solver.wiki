## Introduction

The acoustic FEM model is implemented in C++, in single and double precision, using CUDA libraries running on a GPU. In order to compare the performance of the GPU implementation, the model has also been implemented in MATLAB.

### FEM Model
The acoustic model is a rectangular rigid-walled cavity with dimensions `Lx × Ly × Lz = 0.414m × 0.314m × 0.360m` filled with air, for which `ρ0 = 1.21kg m−3` and the speed of sound `c = 342ms−1`.

### Simulation Procedure
The CUDA and MATLAB implementations execute the following procedure:
1) Inertia and stiffness matrices are created based on the cavity features. These matrices give the behavior of a single acoustic element.
2) According to the number of the chosen elements, the global matrix assembly process is computed using inertia and stiffness matrices for each element.
3) For CUDA,` Divide an conquer (cusolverDn<t>sygvd()) and (cusolverDn<t>sygvj())` method are applied to solve the global matrices of the model (Jacobi method with tolerance value: 1e−3 and the maximum number of sweeps: 15).
4) For MATLAB (CPU), `eig() function` is used (`QR method`) to solve the global matrices.
  