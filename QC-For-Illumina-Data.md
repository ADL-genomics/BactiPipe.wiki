# Illumina Whole-Genome Sequencing Quality Control

This page describes the workflow for **Illumina WGS Quality Control (QC)** using the BactiPipe sub-command:

```
bactipipe qc-illumina
```

The pipeline evaluates raw read quality, verifies sufficient sequencing depth, confirms the expected organism (when provided), performs genome assembly, and generates a final **PDF QC report** that summarizes all results, versions, and metadata.

---

## Purpose of This Tool

Illumina QC is the primary diagnostic stage in the BactiPipe workflow.  
It ensures that sequence data meet minimum quality, depth, and species-identification requirements before downstream analyses (assembly, traits detection, strain relatedness, etc.).

This sub-pipeline:

- Evaluates raw FASTQ quality using **fastp** and **ProcQuality**  
- Performs **two-step trimming logic** based on Q30/Q28 thresholds  
- Confirms species identity using **KmerFinder**  
- Assembles genomes using **SPAdes** or **Unicycler**  
- Assesses assembly completeness and contamination using **CheckM**  
- Produces:
  - Per-sample QC metrics  
  - A run-level TSV summary  
  - A consolidated **PDF QC report** containing all relevant information  

---

## Final QC PDF Report

At the end of the run, BactiPipe generates a detailed **PDF QC report** containing:

### **1. Run Metadata**
- Run name  
- Analyst name  
- Input/output directory paths  
- Server hostname  
- Timestamp of pipeline start and finish  
- Command used to run the pipeline  
- Number of CPU threads used  

### **2. Tool and Database Versions**
All versions are automatically detected and displayed, including:
- fastp  
- SPAdes or Unicycler  
- KmerFinder  
- CheckM  
- BactiPipe version  
- Python environment  
- Database versions (KmerFinder DB, CheckM DB)  
Details for database setup and maintenance:  
👉 [Database Management](./Database-Management)

### **3. Sample-Level QC Results**
For each sample:
- Raw and trimmed mean quality  
- Coverage depth and coverage requirements  
- Expected vs. identified organism  
- KmerFinder match scores  
- CheckM completeness & contamination  
- Final Pass/Fail decision  
- Visual QC plots (quality distribution and summary metrics)

This PDF file serves as the **primary deliverable** for Illumina QC.

---

## Inputs and Assumptions

### 1. Raw FASTQ Reads

FASTQs must be organized as:

```
<raw_dir>/
 ├── Sample1/
 │     ├── *.fastq.gz
 ├── Sample2/
 │     ├── *.fastq.gz
...
```

Single-end or paired-end reads are supported.

### 2. Sample Sheet

A **two-column, tab-delimited file without a header**:

| Column | Name | Description |
|--------|------|-------------|
| 1 | sample | Identifier matching FASTQ folder |
| 2 | organism | Expected organism name |

Organism names **must match exactly** the curated list in:

```
bactipipe/data/pathogenic_bacteria.txt
```

If the organism is unknown (e.g., “Unknown”), taxonomic confirmation does **not** influence the overall QC verdict.

---

## Quick Start

Most ADL diagnostic runs can be performed with:

```
bactipipe qc-illumina   --analyst JD   --run-name 250101_10_SEQ10_ABCD   --sample-sheet sample_sheet.txt   --raw-reads /path/to/raw_fastqs   --outdir /analysis/results   --threads 16
```

View usage:

```
bactipipe qc-illumina --help
```

---

## QC Logic for Illumina Reads

### **Step 1 — Initial Quality Estimation**

A preliminary estimate of mean read quality is generated using `ProcQuality`.

- If **mean Q ≥ 30** → *Skip trimming*; proceed to full QC  
- If **mean Q < 30** → run **fastp trimming @ Q30**

### **Step 2 — fastp Trimming (Q30)**

Command template:

```
fastp -q 30 -u 10 -l 100
```

After trimming, `ProcQuality` recomputes QC metrics.

### **Step 3 — Coverage Check**

Coverage is calculated as:

```
coverage = total_bases / expected_genome_size
```

Required coverage thresholds:

| Mean Q After QC | Required Coverage |
|-----------------|------------------|
| ≥ 30 | 30× |
| ≥ 29 | 40× |
| ≥ 28 | 50× |
+10× automatically added for **Escherichia coli**

If Q30-trimmed reads fail coverage → **Second fastp pass @ Q28**.

### **Step 4 — fastp Trimming (Q28)**

A second trimming attempt is performed using:

```
fastp -q 28 -u 10 -l 100
```

The Q28-trimmed reads become the **final reads** for:
- QC metrics  
- Assembly  
- Species confirmation  

If coverage still fails → **QC fails**.

---

## Tool Selection and Versions

| Step | Tool | Notes |
|------|------|-------|
| Pre-QC quality estimation | ProcQuality | Base-quality profiling and plots |
| Trimming | fastp | Q30 and Q28 passes |
| Assembly | SPAdes or Unicycler | Default: SPAdes |
| Species confirmation | KmerFinder | Required when an expected species is provided |
| Assembly QC | CheckM | Completeness & contamination |

---

## Taxonomic Confirmation

After assembly, genomes are screened using **KmerFinder**.

### Rules

- If the expected organism is provided and recognized:
  - **Pass** if KmerFinder best hit matches  
  - **Fail** if mismatched  
- If expected organism is `"Unknown"`:
  - Species match is reported  
  - Does **not** affect QC status

Database requirements:  
👉 [Database Management](./Database-Management)

---

## CheckM Assessment

CheckM provides genome completeness and contamination.

QC thresholds:

- **Completeness ≥ 90%**  
- **Contamination ≤ 10%**

---

## Output Structure

All outputs are organized under:

```
QC_<RUN>/<accession>
```

### Directory Layout

```
qc_out/
  ├── SampleA/
  │    ├── quality_metrics.txt
  │    ├── *quality_distribution.png
  │    ├── *metrics.png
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

Each sample includes:

- fastp logs  
- SPAdes/Unicycler logs  
- KmerFinder raw `results.txt`  
- CheckM tabular outputs  
- Temporary intermediate files  

These are essential for debugging.

---

## Troubleshooting

### 1. Detailed Log File

The output directory contains a dedicated log:

```
<timestamp>~<run_name>_qc.log
```

The log includes timestamps for every action and detailed messages for each tool invoked.

### 2. Raw Output Subdirectories

Each step produces raw tool outputs under:

```
qc_out/<sample>/raw_tool_outputs/
```

This includes fastp command output, assembler logs, and all unfiltered KmerFinder/CheckM files.

### 3. Pipeline Failure Checklist

If the run fails:

- **Check database status**

```
bactipipe list-db
```

For installation/update procedures:  
👉 [Database Management](./Database-Management)

- Ensure fastp, SPAdes, Unicycler, KmerFinder, and CheckM are installed in your environment  
- Confirm organism names match `pathogenic_bacteria.txt`  
- Ensure FASTQ folder names match sample sheet IDs  
- Verify sufficient storage space and file permissions  

---

## Acknowledgments

This workflow integrates:

| Tool | Reference |
|------|-----------|
| fastp | Chen et al. 2018 |
| SPAdes | Bankevich et al. 2012 |
| Unicycler | Wick et al. 2017 |
| KmerFinder | Clausen et al. 2018 |
| CheckM | Parks et al. 2015 |

---

