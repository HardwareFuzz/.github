# HardwareFuzz

**HardwareFuzz** builds open-source instruction modeling, differential fuzzing, and automated bug-localization tooling for processor and accelerator verification (RISC-V and beyond).

## Flagship Repositories

| Repository | Description | License |
| --- | --- | --- |
| [**riscv_fuzz_test**](https://github.com/HardwareFuzz/riscv_fuzz_test) | **RISCSmith (DAC 2026)** — RISC-V CPU fuzzing framework with constrained testcase generation, on-the-fly differential analysis, automated reduction, and core plugins. | `AGPL-3.0-only` |
| [**riscv-instruction-crates**](https://github.com/HardwareFuzz/riscv-instruction-crates) | Strongly-typed RV32/RV64 Rust instruction models, assembly round-tripping, and constrained random / multi-hart fragment generators derived from RISC-V Unified DB. | `AGPL-3.0-only` |

## Publication

If you use our tools or instruction models in academic work, please cite our **DAC 2026** paper:

> Xudong Zhang, Yuanliang Chen, Zehong Yu, Zhen Yan, Fuchen Ma, Dalong Shi, and Yu Jiang.
> **RISCSmith: Finding RISC-V CPU Bugs via Rich Instruction Construction and On-the-fly Differential Analysis.**
> *Proceedings of the 63rd ACM/IEEE Design Automation Conference (DAC '26)*, pp. 1–7, July 2026.
> DOI: [10.1145/3770743.3803916](https://dl.acm.org/doi/10.1145/3770743.3803916)

## Licensing & Contact

Our flagship repositories are released under **AGPL-3.0-only**.
For bug reports, academic collaboration, or commercial licensing inquiries, please open an issue in the relevant repository.
