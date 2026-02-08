# 16S Multi-Region Snakemake Pipeline (QIIME2 2024.10) — Research-Safe v1.0.0

This repository runs a **complete, research-oriented** multi-region 16S analysis pipeline in **Snakemake**, following the step order in your PPTX:
Import → (optional) FastQC/MultiQC → Cutadapt per-region → DADA2 per-region → Train region-specific classifiers → Taxonomy per-region → Merge → VSEARCH consensus taxonomy → SEPP phylogeny → Filtering → Alpha rarefaction → Core metrics → Gemelli RPCA (+ QC) → PERMANOVA/Significance → Qurro → Exports for R.

## 0) Requirements
- Linux / WSL2 / macOS recommended (Windows native is not recommended for QIIME2).
- **Miniforge / Mambaforge** installed (recommended).
- Internet access (for downloading reference databases and SEPP refs).
- Paired-end FASTQ data.
 Research-safe features
- Pinned QIIME2 release (**qiime2-amplicon=2024.10**, **python=3.10**)
- Uses official QIIME2 2024.10 channel (reduces conda solver issues)
- Validates manifest paths **and** validates metadata contains all manifest samples
- Optional QC (FastQC + MultiQC) via `run_qc: true/false`
- Paper-style Methods in `docs/METHODS.md`
- Publishing guide in `docs/PUBLISHING.md`



## Methods for papers
Read: `docs/METHODS.md`
