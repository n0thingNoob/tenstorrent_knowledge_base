# Libtt: A Compiler and Runtime for Tenstorrent Processors

## Source metadata

- Source URL: https://arxiv.org/abs/2611.34273v1
- Published: 2026-11-25
- Collected: 2026-11-30T14:13:05+00:00
- Collector: weekly_source_collect.py
- Source bucket: paper_metadata
- Evidence hint: paper
- Authors: Philipp Moritz, Sarah Dong

## Summary snippet

Libtt brings the PyTorch and JAX ecosystem to Tenstorrent hardware. It implements PJRT, the
interface through which XLA-based frameworks drive Google's TPUs, so JAX runs on it directly,
PyTorch runs through TorchTPU, and software written for TPUs carries over with no changes except
replacing custom kernels. Built on Tenstorrent's open-source compiler and runtime, libtt ships the
entire stack, from the compiler to the multi-chip runtime, as a single shared library. It contains
extensive fixes to the upstream Tenstorrent software to make existing PyTorch and JAX code work out
of the box, and extensive new compiler optimizations to make it fast. It passes most of the JAX and
TorchTPU test suites and runs SGLang, TorchTitan, and Miles, covering serving, fine-tuning, and
reinforcement learning.
