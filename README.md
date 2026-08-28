# GEMM

## Description

This repository is a learning and experimentation project focused on **GPU GEMM (General Matrix Multiplication) performance optimization**.

Starting from a very basic GEMM implementation, it incrementally introduces optimization techniques commonly used in modern GPU kernels.  
Each optimization step is analyzed with profiling tools to answer:

- Why the optimization improves performance
- Where the current bottleneck is
- How far the implementation still is from NVIDIA CUTLASS

The goal is not only to build a “faster GEMM,” but to deeply understand:

- Where GEMM kernel bottlenecks come from
- What problem each optimization technique solves
- How memory, compute, occupancy, and latency influence each other
- How profiling data should guide the next optimization step
- Where the performance gap between handwritten kernels and CUTLASS comes from