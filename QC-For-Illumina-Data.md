# Quality Control of Illumina WGS Data 

This page describes the workflow for **Illumina WGS Quality Control (QC)** using the BactiPipe sub-command:

```
bactipipe qc-illumina
```

The pipeline evaluates raw read quality, verifies sufficient sequencing depth, confirms the expected organism (when provided), performs genome assembly, and generates a final **PDF QC report** that summarizes all results, versions, and metadata.

---

## Overview of the tool

Illumina QC is the primary diagnostic stage in the BactiPipe workflow. It ensures that sequence data meet minimum quality, depth, and species-identification requirements before downstream analyses (traits detection, strain relatedness, etc.).

This sub-pipeline:
- Performs a **two-step trimming logic** based on Q30/Q28 thresholds.
- Evaluates the sequencing depth using the average genome coverage depth.  
- Confirms species identity using **KmerFinder** (Kraken2 is also available and could be used instead if necessary.) 
- Assembles genomes using **SPAdes** or **Skesa**  
- Assesses assembly completeness and contamination using **CheckM**  
- Produces:
  - Per-sample QC metrics  
  - A run-level summary  
  - A consolidated **PDF QC report** containing all relevant information  

---

## Final QC PDF Report

At the end of the run, BactiPipe generates a detailed **PDF QC report** containing:

### **1. Run Metadata**
Run metadata provide essential contextual information about the analysis, including the run name, the analyst who executed the pipeline, the sequencing platform used (Illumina or Nanopore), the date and time of the analysis, and the server or workstation on which it was performed. These details support traceability and compliance with diagnostic documentation standards.

### **2. Tool Version Numbers & QC Cutoffs**
BactiPipe automatically records and displays the version numbers of all tools used during the run, along with the specific QC thresholds applied when determining pass/fail status. Capturing this information ensures full reproducibility and allows analyses to be repeated or audited with confidence.

### **3. Sample-Level QC Results**
For each sample:
- Raw and trimmed mean quality  
- Coverage depth and coverage requirements  
- Expected vs. identified organism  
- KmerFinder/Kraken2 match scores  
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

Most diagnostic runs can be performed with:

```
bactipipe qc-illumina   --name XYZ   --run-name 25XXXX_XX_SEQ04_XYZ  --sample-sheet path/sample_sheet.xlsx   --raw-reads /path/to/raw_fastqs   --outdir /analysis/results   --threads 64
```

View usage:

```
bactipipe qc-illumina --help
```
---

## QC Logic for Illumina Reads

### **Step 1 — Initial Quality Estimation**

A preliminary estimate of read quality is computed directly from the raw FASTQ files. Each FASTQ record is streamed line-by-line, and the Phred+33 quality string is decoded into numerical quality scores. For every read:

- the per-base Phred values are extracted,
- the total number of bases, number of reads, and sum of all quality scores are updated, and
- counts of bases in each quality category (Q≥30, Q20–29, Q<20) are accumulated.

This enables fast, memory-efficient computation of the mean read quality for the entire dataset.

Based on this initial estimate:

- If mean Q ≥ 30 → trimming is skipped and the reads are carried forward.
- If mean Q < 30 → reads undergo trimming with fastp @ Q30.

### **Step 2 — fastp Trimming (Q30)**

If the initial quality threshold is not met, reads are trimmed with **[fastp](https://github.com/OpenGene/fastp)**. After trimming, the same internal quality-calculation routine described above is applied again:

- The FASTQ is streamed,
- Phred scores are decoded,
- New mean quality, Q30/Q20/Q<20 distributions, total bases, and coverage estimates are computed.

These updated metrics determine whether trimming at Q30 is sufficient or whether a second trimming attempt (Q28) is necessary.

### **Step 3 — Coverage Depth Check**

This is the estimated coverage depth, calculated as:

```
depth = total_bases / expected_genome_size
```

Required depth thresholds depend on the quality of the reads in FASTQ files:

| Mean Q After QC | Required Coverage |
|-----------------|------------------|
| ≥ 30 | 30× |
| ≥ 29 | 40× |
| ≥ 28 | 50× |

An additional **+10×** is automatically added for **Escherichia coli**.

If Q30-trimmed reads fail coverage → **Second fastp pass @ Q28**.

### **Step 4 — fastp Trimming (Q28)**

A second trimming attempt is performed using a more permissive Q28 setting. The Q28-trimmed reads become the **final reads** for:

- QC metrics  
- Assembly  
- Species confirmation  

If coverage still fails → **QC fails**.

---

## Tool Selection and Versions

| Step | Tool / Module | Role in the Pipeline |
|------|---------------|-----------------------|
| Pre-QC quality estimation | **Internal FASTQ quality parser** | Streams FASTQ files, decodes Phred scores, and computes mean quality, Q-score distributions, total reads, and total bases. |
| Trimming | **fastp** | Performs Q30 and (if needed) Q28 trimming passes to improve read quality and coverage. |
| Assembly | **SPAdes** or **Skesa** | De novo assembly of Illumina reads (default: SPAdes). |
| Species confirmation | **KmerFinder** or **Kraken2** | Confirms organism identity using assembled genomes; required when an expected organism is provided (default: KmerFinder). |
| Assembly QC | **CheckM** | Evaluates genome completeness and contamination and contributes to the final QC status. |

---

## Taxonomic Confirmation

After assembly, genomes are screened using **KmerFinder** (Kraken2 support is coming soon).

### Rules

- If the expected organism is provided and recognized:
  - **Pass** if KmerFinder best hit matches.  
  - **Fail** if mismatched.  
- If expected organism is `"Unknown"`:
  - Species match is reported.
  - Does **not** affect QC status.

More information about KmerFinder can be found at the [**KmerFinder repository**](https://bitbucket.org/genomicepidemiology/kmerfinder/src/master/).

---

## CheckM Assessment

CheckM provides genome completeness and contamination.

QC thresholds:

- **Completeness ≥ 90%**  
- **Contamination ≤ 10%**

Information about how CheckM computes these metrics can be found at the [**CheckM wiki**](https://github.com/Ecogenomics/CheckM/wiki).

---

## Output Structure

All outputs are organized under:

```
<OUTPUT_DIRECTORY>/<RUN_NAME>/<accession>
```

### Directory Layout

```
<OUTPUT_DIR>/<RUN_NAME>/
 ├── qc_out/<sample>/
 ├── assemblies/genomes/
 ├── checkM/
 ├── kmerFinder/
 ├── <run_name>_qc_summary.tsv
 ├── <run_name>_QC_report.pdf
 └── <timestamp>~<run_name>_qc.log
```

### Raw Tool Outputs

For every sample, the pipeline stores unprocessed tool outputs in dedicated subdirectories. These files provide full details of each processing step and are essential for troubleshooting. The raw outputs include:

- QC metrics files and plots before and after QC 
- fastp trimming reports and logs
- SPAdes or Skesa assembly logs
- KmerFinder raw output files, including `results.txt`
- CheckM intermediate and tabular result files
- Temporary files generated during read processing and assembly

---

## Post-Assembly QC

After assembly, all remaining steps are platform-agnostic and shared between Illumina and Nanopore workflows. These include species confirmation, assembly-level QC with CheckM, final QC integration, and generation of the diagnostic PDF report.

For details on these shared steps, see:

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## Acknowledgments

This workflow integrates:

| Tool | Reference |
|------|-----------|
| fastp | Chen et al. 2018 |
| SPAdes | Bankevich et al. 2012 |
| Skesa | Souvorov et al. 2018 |
| KmerFinder | Clausen et al. 2018 |
| CheckM | Parks et al. 2015 |

---
