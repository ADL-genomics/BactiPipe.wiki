# Quality Control of Nanopore WGS Data

This page describes the workflow for **Nanopore WGS Quality Control (QC)** using the BactiPipe sub-command:

```
bactipipe qc-nanopore
```

The pipeline merges raw FASTQ files per barcode, evaluates read quality and sequencing depth, applies Filtlong-based trimming, performs long-read genome assembly, and then forwards high-quality assemblies to the shared post-assembly QC workflow. A consolidated **PDF QC report** is generated at the end of the run (see *QC for Assembled Genomes*).

---

## Overview of the tool

Nanopore sequencing produces long reads with variable error profiles. The goal of this QC workflow is to ensure that each dataset contains:

- Sufficient read depth (depth of coverage ≥ 50×)
- Adequate mean read quality
- A readset capable of producing a high-quality assembly

Only samples that meet these pre-assembly QC thresholds proceed to species confirmation and assembly-level QC.

This sub-pipeline:

- Accepts input from **local storage or AWS S3**
- Consolidates all FASTQ files belonging to each barcode
- Computes raw read statistics  
- Performs quality-and-coverage–aware read filtering using **Filtlong**
- Enforces minimum depth and quality requirements
- Assembles genomes using **Flye** (default)
- Produces per-sample QC metrics and a consolidated **QC report**

---

## Final QC PDF Report (Nanopore Component)

The final PDF report contains:

- Run metadata (run name, analyst, timestamps, server, sequencing platform)
- Software versions (Filtlong, Flye, BactiPipe version, Python environment)
- QC thresholds used
- Per-sample raw and trimmed read statistics
- Mean read quality and total bases
- Coverage depth and trimming summaries
- Assembly status and metrics

Post-assembly QC (species identification, CheckM, and final QC decision) is documented separately in:

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## Inputs and Assumptions

### 1. Raw Nanopore FASTQs

BactiPipe accepts input either from a **local directory** or directly from **AWS S3**.

Nanopore runs typically have this structure:

```
<RUN_FOLDER>/
    fastq_pass/
        barcode01/*.fastq.gz
        barcode02/*.fastq.gz
        ...
```

BactiPipe automatically locates all FASTQ files under each barcode and consolidates them into a single readset per sample, regardless of whether the files are stored locally or in S3.

### 2. Sample Sheet

A **three-column, tab-delimited file without a header**:

| Column | Name | Description |
|--------|------|-------------|
| 1 | sample | Sample ID |
| 2 | organism | Expected organism name |
| 3 | barcode | Nanopore barcode (e.g., NB01, barcode02) |

Organism names must match exactly the curated list in:

```
bactipipe/data/pathogenic_bacteria.txt
```

If `"Unknown"` is used, species confirmation later in the workflow does **not** affect the final QC call.

---

## Quick Start

A typical diagnostic run uses:

```
bactipipe qc-nanopore   --name XYZ   --run-name 25XXXX_XX_SEQ12_ABC   --sample-sheet nanopore_samples.xlsx   --raw-reads /path/to/run_folder   --outdir /analysis/results   --threads 64
```

Usage help:

```
bactipipe qc-nanopore --help
```

---

## QC Logic for Nanopore Reads

### **Step 1 — Consolidation of FASTQ Files**

For each barcode, BactiPipe automatically gathers all FASTQ files from either the local filesystem or AWS S3 and consolidates them into a single FASTQ file. This ensures uniform processing regardless of storage location and avoids issues caused by fragmented readsets.

---

### **Step 2 — Raw Read Metrics**

A fast initial assessment of read quality is performed by streaming the consolidated FASTQ file and decoding Phred quality strings.

The following metrics are computed:

- Total number of reads  
- Total number of bases  
- Mean read quality  
- Read length distribution  
- Proportions of Q<10, Q10–19, and Q≥20 bases  

These metrics reveal whether a dataset is likely to meet the minimum depth of coverage **before** filtering.

---

### **Step 3 — Filtlong Trimming and Read Filtering**

Filtlong is used to remove low-quality reads and reduce excessively high depth.

#### **Low-yield samples (< 50× depth)**  
When raw data contain too few bases for assembly, Filtlong is used to retain only the best reads:

- The lowest-quality fraction of reads is removed.
- The remaining reads have higher average quality and more favorable length distribution.

#### **High-yield samples (> 300× depth)**  
Excessively deep datasets are subsampled to avoid long-read assembly artifacts:

- Filtlong selects reads to target a maximum depth of approximately 300×.
- This reduces computational burden and limits the accumulation of sequencing errors.

### **Post-Filtlong thresholds**

To proceed to assembly, samples must meet:

- Mean read quality ≥ **15**
- Depth of coverage ≥ **50×**

If either threshold is not met → **QC Fail** (no assembly attempted).

---

## Step 4 — Genome Assembly

Samples that pass read-level QC are assembled using:

- **Flye** (default Nanopore assembler), or  
- **Unicycler** (legacy support; long-read mode)  
- **Autocycle** (future support)

Assemblies are written to:

```
assemblies/genomes/<sample>.fasta
```

After assembly, samples transition to the shared QC workflow:

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## Tool Selection and Versions

| Step | Tool / Module | Role in the Pipeline |
|------|---------------|-----------------------|
| FASTQ ingestion | Local filesystem or AWS S3 | Reads FASTQ data from either source and consolidates them per barcode |
| Raw QC | Internal FASTQ quality parser | Computes total bases, mean quality, and Q-score distributions |
| Read filtering | **Filtlong** | Removes low-quality reads and subsamples to a maximum useful depth |
| Assembly | **Flye** (default) / Unicycler (legacy) | Generates long-read assemblies |

---

## Output Structure (Nanopore-Specific Components)

All outputs are stored under:

```
<OUTPUT_DIR>/<RUN_NAME>/<ACCESSION>
```

### Directory Layout (Pre-Assembly)

```
<OUTPUT_DIR>/<RUN_NAME>/
 ├── qc_out/<sample>/
 │     ├── consolidated.fastq
 │     ├── trimmed.fastq
 │     ├── raw_tool_outputs/
 ├── assemblies/genomes/
 ├── <run_name>_QC_report.pdf
 └── <timestamp>~<run_name>_qc.log
```

Shared post-assembly QC output structure is described in:

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## Post-Assembly QC

After assembly, all remaining steps are platform-agnostic. These include species confirmation, CheckM evaluation, final QC integration, and generation of the diagnostic PDF report. They are documented in:

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## Acknowledgments

This workflow integrates:

| Tool | Reference |
|------|-----------|
| Filtlong | Wick et al. |
| Flye | Kolmogorov et al. 2019 |
| Unicycler (legacy) | Wick et al. 2017 |
| BactiPipe | ADL Genomics Workflow |

---
