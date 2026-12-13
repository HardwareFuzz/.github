# HardwareFuzz

**HardwareFuzz** is the **Hardware Security Group** of [**WingTecher Lab**](http://www.wingtecher.com/en/index.html) (Software System Security Assurance Group), affiliated with the School of Software, **Tsinghua University**.

We focus on automated defect discovery, security assurance, and verification for modern hardware and architecture-level systems—spanning **CPUs (RISC-V, ARM)**, **GPUs and accelerators**, and **hardware/ISA simulators**.

## Research Focus

- **ISA & Instruction Modeling**: Automated, specification-driven instruction modeling and constraint-aware test program synthesis.
- **Hardware & Simulator Fuzzing**: Differential fuzzing, multi-hart / multi-core testing, and trap/microarchitectural bug localization across RTL designs and reference models.
- **Hardware–Software Co-Verification**: End-to-end verification across toolchains, simulators, and silicon implementations.

## Selected Open-Source Projects

| Project | Focus | License |
| --- | --- | --- |
| [**riscv_fuzz_test**](https://github.com/HardwareFuzz/riscv_fuzz_test) | RISCSmith RISC-V CPU differential fuzzing framework & core adapters | `AGPL-3.0-only` |
| [**riscv-instruction-crates**](https://github.com/HardwareFuzz/riscv-instruction-crates) | Typed RV32/RV64 instruction models & generators from RISC-V Unified DB | `AGPL-3.0-only` |

## Selected Publications

- **TrapFuzz**: *Understanding and Detecting Recovery Failure Issues in Multi-Trap Mechanisms of CPUs* — Yuanliang Chen, Xudong Zhang, Zehong Yu, Zhen Yan, Fuchen Ma, Yu Jiang. **ASPLOS 2027** ([DOI](https://doi.org/10.1145/3845814.3850036) · [PDF](http://www.wingtecher.com/themes/WingTecherResearch/assets/papers/paper_from_27/TrapFuzz_ASPLOS2027.pdf)).
- **DRVFuzz**: *Data-Sensitive RISC-V CPU Fuzzing* — Zehong Yu, Yuanliang Chen, Zhen Yan, Xudong Zhang, Zhensheng Xian, Yu Jiang. **USENIX Security 2026** ([Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/yu-zehong) · [PDF](http://www.wingtecher.com/themes/WingTecherResearch/assets/papers/paper_from_26/DRVFuzz.pdf)).
- **RISCSmith**: *Finding RISC-V CPU Bugs via Rich Instruction Construction and On-the-fly Differential Analysis* — Xudong Zhang, Yuanliang Chen, Zehong Yu, Zhen Yan, Fuchen Ma, Dalong Shi, Yu Jiang. **DAC 2026** ([DOI](https://dl.acm.org/doi/10.1145/3770743.3803916)).

## Connect & Join Us

Learn more about our lab, team, and openings for interns, graduate students, and postdocs at [**wingtecher.com**](http://www.wingtecher.com/en/index.html). For bug reports, academic collaboration, or commercial licensing inquiries, feel free to open an issue in the relevant repository.
