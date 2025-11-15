# Nanopore Whole-Genome Sequencing Quality Control

This page describes the workflow for **Oxford Nanopore (ONT) WGS Quality Control (QC)** using the BactiPipe sub-command:

```
bactipipe qc-nanopore
```

The pipeline evaluates raw Nanopore reads, performs quality and coverage filtering, assembles genomes, confirms organism identity, assesses genome completeness and contamination, and generates a final **PDF QC report** summarizing all results, versions, and metadata.

---

## Purpose of This Tool

Nanopore reads differ significantly from Illumina reads—longer but noisier—requiring a QC process designed specifically for ONT data.

This sub-pipeline:

- Consolidates all FASTQ files from each barcode  
- Computes raw read quality and yield  
- Filters reads with **Filtlong** according to quality and target coverage  
- Generates detailed QC plots and metrics  
- Assembles genomes using **Flye** or **Unicycler**  
- Confirms species identity using **KmerFinder**  
- Runs **CheckM** to assess genome completeness and contamination  
- Produces per-sample summaries, a TSV file, and a consolidated **PDF QC report**

---

## Final QC PDF Report

At the end of the run, BactiPipe generates a comprehensive **PDF QC report** containing:

### **1. Run Metadata**
- Run name  
- Analyst name  
- Input/output directories  
- Server hostname  
- Timestamp of pipeline start and finish  
- Command used  
- Number of CPUs used  

### **2. Tool and Database Versions**
Versions are automatically detected for:
- Filtlong  
- Flye or Unicycler  
- KmerFinder  
- CheckM  
- BactiPipe version  
- Python version  
- Database versions (KmerFinder DB, CheckM DB)  

Database details:  
👉 [Database Management](./Database-Management)

### **3. Sample-Level QC Metrics**
For each sample:
- Raw read count and total bases  
- Raw mean read quality  
- Trimmed read quality and total bases  
- Coverage and required minimum coverage  
- KmerFinder species ID  
- CheckM completeness and contamination  
- Final Pass/Fail status  
- Associated QC plots

---

## Inputs and Assumptions

### 1. Raw Nanopore Reads

Nanopore runs typically follow:

```
<run_folder>/
    fastq_pass/
        barcode01/*.fastq.gz
        barcode02/*.fastq.gz
        ...
```

The pipeline automatically merges all FASTQ files per barcode.

### 2. Sample Sheet

A **three-column tab-delimited file without a header**:

| Column | Name | Description |
|--------|------|-------------|
| 1 | sample | Sample ID |
| 2 | organism | Expected organism name |
| 3 | barcode | Nanopore barcode (e.g., NB01, barcode02) |

Organism names must match:

```
bactipipe/data/pathogenic_bacteria.txt
```

Unknown organisms are allowed; species confirmation will not be used in the QC decision.

---

## Quick Start

Standard usage at ADL:

```
bactipipe qc-nanopore   --analyst JD   --run-name 250101_12_SEQ12_XYZ   --sample-sheet nanopore_samples.txt   --raw-reads /gridION/run_folder   --outdir /analysis/results   --threads 48
```

View usage:

```
bactipipe qc-nanopore --help
```

---

## QC Logic for Nanopore Reads

The Nanopore QC process is designed to ensure sufficient data yield and quality.

### **Step 1 — Merge FASTQ Reads**

All FASTQ files within each barcode folder are merged using one of:

- `merge_gz_fastqs()` (local runs)  
- `merge_gz_fastqs_s3()` (S3-based runs)

### **Step 2 — Raw Metrics (fastq_metrics)**

The pipeline computes:
- Read count  
- Total bases  
- NanoPlot-style mean read quality  
- Base-level error frequencies  

These are written to `quality_metrics.txt`.

### **Step 3 — Filtlong Trimming**

Filtlong is used to:
- Remove poor-quality reads  
- Trim low-quality ends  
- Subsample reads to reach a *desired* target coverage

Decision logic:

- If total bases < `min_coverage × genome_size` →  
  Keep the **best 90% of reads** using:
  ```
  filtlong --min_mean_q 15 --keep_percent 90 --min_length 500
  ```
- Otherwise, target the desired coverage (default 300×):
  ```
  filtlong --min_mean_q 15 --target_bases N --min_length 500
  ```

### **Step 4 — Recompute Metrics**

Trimmed reads undergo a second metrics computation.

Minimum thresholds:

- **Mean read Q ≥ 15**  
- **Coverage ≥ minimum coverage (default: 50×)**

If failed: QC = Fail.

---

## Species Confirmation

After assembly, genomes are screened using **KmerFinder**.

### Interpretation:

- If expected organism provided and recognized:
  - **Pass** if best hit matches  
  - **Fail** otherwise  
- If organism `Unknown` or not recognized:
  - Species confirmation is descriptive only  
  - Does **not** affect QC

Database requirements:  
👉 [Database Management](./Database-Management)

---

## Genome Assembly

If read QC passes:

- Default assembler: **Flye**
- Alternative: **Unicycler**

Assemblies are saved to:

```
assemblies/genomes/<sample>.fasta
```

---

## CheckM Assessment

CheckM is used to estimate:

- **Completeness**  
- **Contamination**  

QC thresholds:

- Completeness ≥ **90%**  
- Contamination ≤ **10%**

---

## Output Structure

Outputs are organized as:

```
QC_<RUN>/<accession>
```

### Directory Layout

```
qc_out/
  ├── SampleA/
  │    ├── consolidated.fastq.gz
  │    ├── trimmed.fastq
  │    ├── quality_metrics.txt
  │    ├── *_distribution.png
  │    ├── *_metrics.png
  │    └── raw_tool_outputs/
assemblies/
  └── genomes/
       └── SampleA.fasta
checkM/
  └── checkM_stats.txt
<run_name>_qc_summary.tsv
<run_name>_QC_report.pdf
<timestamp>~<run_name>_qc.log
```

### Raw Tool Outputs

Each sample includes raw output for:
- Filtlong  
- fastq_metrics intermediate logs  
- Assembler logs  
- KmerFinder raw results  
- CheckM raw outputs  

These are essential for troubleshooting.

---

## Troubleshooting

### 1. Log File

Every run generates a detailed run log:

```
<timestamp>~<run_name>_qc.log
```

The log includes timestamps, command invocations, error messages, and system information.

### 2. Per-Sample Raw Outputs

Each sample includes a `raw_tool_outputs/` directory with:
- Filtlong logs  
- fastq_metrics raw statistics  
- Assembler logs  
- KmerFinder raw outputs  
- CheckM intermediate files  

Inspect these when QC fails.

### 3. Pipeline Failure Checklist

If the run fails:

- **Check database status**

```
bactipipe list-db
```

Details here:  
👉 [Database Management](./Database-Management)

- Confirm Filtlong, Flye, Unicycler, KmerFinder, and CheckM are installed  
- Ensure sample-barcode mapping in the sample sheet is correct  
- Ensure barcode directories exist in the raw run folder  
- Confirm sufficient RAM (Nanopore assemblies can be RAM-intensive)  
- Verify adequate storage space  

---

## Acknowledgments

This workflow integrates:

| Tool | Reference |
|------|-----------|
| Filtlong | Wick et al. |
| Flye | Kolmogorov et al. 2019 |
| Unicycler | Wick et al. 2017 |
| KmerFinder | Clausen et al. 2018 |
| CheckM | Parks et al. 2015 |

---

