# SVD Image Compression

Interactive image compression using Singular Value Decomposition. Upload any image, adjust the rank-k parameter, and see the rank-k approximation reconstruct the image in real time alongside compression stats and the full linear algebra pipeline breakdown.

Built for UE24MA241B - Linear Algebra and Its Applications, PES University.

---

## How It Works

An image is treated as a matrix A of pixel intensities. SVD decomposes it as:

```
A = U * S * V^T
```

The rank-k approximation keeps only the top k singular triplets:

```
A_k = U_k * S_k * V_k^T
```

This is the best possible rank-k approximation by the Eckart-Young theorem. Most of the visual information lives in the first few singular values, so you can drop the rest and still reconstruct a recognizable image at a fraction of the storage cost.

---

## Pipeline

```
Real-World Data (image)
  -> Matrix Representation       pixels as an m x n matrix
  -> Structure of the Space      rank, column space, redundancy
  -> Orthogonalization           U and V as orthonormal bases
  -> Pattern Discovery           singular values ranked by importance
  -> Remove Redundancy           truncate to top-k components
  -> System Simplification       diagonalization via S_k
  -> Final Output                compressed image + compression ratio
```

---

## Features

- Runs entirely in the browser, no backend or dependencies
- Randomized SVD via power iteration for speed
- Side-by-side original vs compressed image
- Singular value spectrum chart showing kept vs dropped components
- Live stats: matrix dimensions, compression ratio, energy retained
- Step-by-step pipeline breakdown with results at each stage
- Viva prep section covering likely exam questions

---

## Usage

Open `svd_compression.html` in any modern browser.

1. Drop or upload an image
2. Adjust the rank-k slider
3. Select RGB or grayscale mode
4. Click Compress

No installation required.

---

## Compression Ratio

Original storage: `m * n` values  
Compressed storage: `k * (m + n + 1)` values

For a 512x512 image at k=20, that is roughly 12x compression at over 95% energy retained.

---

## Linear Algebra Concepts Used

| Concept | Role |
|---|---|
| Matrix Representation | Encode image pixels as a 2D matrix |
| Rank and Column Space | Measure information dimensionality |
| Gram-Schmidt / Orthogonalization | Basis of U and V matrices |
| Eigenvalues and Eigenvectors | Singular values derived from eigenvalues of A^T A |
| Diagonalization | S_k as diagonal scaling matrix |
| Least Squares / Projection | Rank-k approximation as optimal projection |

---

## Course

UE24MA241B - Linear Algebra and Its Applications  
Department of Computer Science and Engineering  
PES University, Bengaluru