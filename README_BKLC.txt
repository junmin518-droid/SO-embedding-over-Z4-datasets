## Block Structure

Each block begins with

```text
TARGET i | BKLC [n,k,d] (for Z4_embedding_BKLC_dataset)
```

- `TARGET i`: index of the input code in the search list.
- `BKLC [n,k,d]`: parameters of the original binary code.

## Target-Level Fields

- `case_type`: whether the binary code is treated as `EVEN` or `ODD`.
- `hull_dim`: dimension of the binary hull.
- `N`: length of the shortest self-orthogonal embedding.
- `tail_columns`: number of added coordinates.
- `actions_checked`: number of action matrices checked in the binary embedding step.
- `hull_first_generator_G`: generator matrix after arranging hull rows first.
- `best_binary_min_distance`: largest minimum Hamming distance among the shortest binary doubly-even self-orthogonal embeddings found.
- `binary_inequivalent_count`: number of inequivalent binary embeddings attaining `best_binary_min_distance`.

## Binary Representative Fields

Each binary representative begins with

```text
BINARY_BEST_REP j
```

- `binary_parameters`: parameters \([N,k,d]\) of the binary shortest doubly-even self-orthogonal embedding.
- `tail_matrix_B`: binary matrix \(B\) added to the original generator matrix.
- `binary_generator_matrix_[G|B]`: generator matrix of the binary embedding.

## Z4 Lift Fields

- `lift_kernel_dim`: dimension of the kernel used in the \(\mathbb Z_4\) lifting step.
- `lifts_checked`: number of lifts checked.
- `z4_status`: status of the lift search.
- `best_Z4_lift_parameters`: parameters \([N,k,d_H,d_L]\) of the best \(\mathbb Z_4\) lift found.

Each best lift begins with

```text
BEST_Z4_LIFT_REP j
```

- `Y_matrix`: binary kernel correction matrix \(Y\).
- `lifted_tail_X=B+2Y`: lifted tail matrix over \(\mathbb Z_4\).
- `lifted_Z4_generator_matrix_[G|X]`: generator matrix of the final \(\mathbb Z_4\) code.

## Distance Notation

- \(d_H\): minimum Hamming distance.
- \(d_L\): minimum Lee distance.

