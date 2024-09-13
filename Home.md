# Welcome to the **triton-cpu-anirudh** Wiki!

## Implemented Features

- Lowered the following Triton (TTIR) operations to SCF: `Splat`, `MakeRange`, `Load`, `Store`, `Reduce`.
  
- Fully lowered the following operations from Triton to LLVM via a custom SCF pass:
  - 1D constant store
  - 1D block load and store
  - 2D constant store
  - 2D block load and store
  - 1D elementwise addition
  - 1D reduction