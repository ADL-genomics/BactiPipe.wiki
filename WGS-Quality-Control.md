# BactiPipe Whole-Genome Sequencing Quality Control (QC) Overview

This page provides a unified, narrative-style overview of the **BactiPipe WGS Quality Control pipelines**.  
It summarizes how Illumina and Nanopore sequencing data move through the QC process and how final QC decisions are made.  
Platform‑specific details are provided on dedicated pages:

- [Illumina QC Pipeline](./QC_Illumina)  
- [Nanopore QC Pipeline](./QC_Nanopore)  
- [Database Management](./Database-Management)

BactiPipe QC is designed for the diagnostic needs of the **NGS section of the Penn State Animal Diagnostic Laboratory (ADL)** and closely follows internal SOP requirements. With minimal adjustments, it can be adapted for general microbial genomics workflows.

---

## Purpose of the QC Pipeline

The purpose of BactiPipe QC is to ensure that raw sequencing data meet the quality needed to produce reliable bacterial whole‑genome assemblies.  
The pipeline evaluates read quality, trimming requirements, genome coverage depth, assembly integrity, and organism identity. These results collectively determine whether a sample passes QC and is suitable for downstream analyses such as trait detection or strain relatedness.

Each sample passes through four major analytical phases:

1. **Read‑level quality assessment and improvement**  
2. **Genome assembly (for samples that meet minimum QC thresholds)**  
3. **Organism confirmation from the assembled genome**  
4. **Genome completeness and contamination assessment (CheckM)**

Every run produces a detailed QC summary table, a consolidated PDF report, a structured output directory, and a comprehensive log for traceability.

---

## High‑Level QC Workflow

Although Illumina and Nanopore QC pipelines rely on different trimming strategies and thresholds, their conceptual flow is the same.  
Each sample begins with raw sequencing data, proceeds through read quality evaluation, assembly, species confirmation, and finally CheckM-based genome assessment.

### **General QC Flow**

```mermaid
flowchart TD

    A[Start: Raw Sequencing Data] --> B{Select Platform}

    B --> C1[Illumina Reads]
    B --> C2[Nanopore Reads]

    %% Illumina branch
    C1 --> D1[Initial Quality Estimate (ProcQuality)]
    D1 --> E1{Mean Q >= 30?}

    E1 -->|Yes| F1[Proceed to Full QC Metrics (ProcQuality)]
    E1 -->|No| G1[Trim with fastp @ Q30]
    G1 --> H1[Recalculate Metrics (ProcQuality)]
    H1 --> I1{Coverage Meets Requirement?}
    F1 --> I1

    I1 -->|No| J1[Second fastp Pass @ Q28]
    J1 --> K1[Final QC Metrics (ProcQuality)]
    I1 -->|Yes| L1[Illumina Read QC Pass]
    K1 --> L1

    %% Nanopore branch
    C2 --> M2[Merge FASTQs (Local or S3)]
    M2 --> N2[Raw Metrics (fastq_metrics)]
    N2 --> O2[Filtlong Trimming]
    O2 --> P2[Final Metrics (fastq_metrics)]
    P2 --> Q2[Nanopore Read QC Pass]

    %% Shared downstream logic
    L1 --> R[Genome Assembly (SPAdes / Unicycler / Flye)]
    Q2 --> R

    R --> S[KmerFinder Species ID]
    R --> T[CheckM Completeness & Contamination]

    S --> U[Combine QC Metrics]
    T --> U

    U --> V[Final Outputs<br/>PDF QC Report + TSV Summary]
```

---

## Core Components of the QC Workflow

### **1. Sample Sheet and Expected Organism**

Both QC pipelines require a simple tab‑delimited sample sheet indicating the sample ID and expected organism (plus barcode for Nanopore runs).

Expected organism names must match the curated species list:

```
bactipipe/data/pathogenic_bacteria.txt
```

This file contains average genome sizes for pathogenic bacteria and is used to determine expected coverage.

When the organism is `"Unknown"`, the pipeline still performs species confirmation, but this does **not** influence the overall QC decision.

---

### **2. Read‑Level Quality Assessment**

#### Illumina QC:
Illumina reads undergo:

- A preliminary quality estimate  
- Conditional trimming using **fastp**  
  - First at Q30  
  - If needed, a second pass at Q28  
- Final quality evaluation using **ProcQuality**

Coverage requirements depend on final mean Q score and organism.

#### Nanopore QC:
Nanopore reads are processed differently:

- All FASTQ files per barcode are merged  
- Raw read quality and yield are computed  
- Reads are trimmed and subsampled using **Filtlong**, targeting a desired coverage  
- Final quality statistics determine whether assembly will proceed  

---

### **3. Genome Assembly**

Only samples satisfying the read‑level QC thresholds are assembled.

Assemblers used:

- **SPAdes** – Illumina default  
- **Unicycler** – Illumina alternative, ONT hybrid  
- **Flye** – Nanopore default  

Assemblies are located under:

```
assemblies/genomes/<sample>.fasta
```

---

### **4. Species Confirmation via KmerFinder**

Assembled genomes are compared with the KmerFinder database to determine species identity.

**QC interpretation:**

- If an expected species is provided and recognized:
  - A mismatch results in **QC Fail**
- If `"Unknown"` organism was provided:
  - The species match is reported but does not influence QC verdict

Database installation and updates:  
👉 [Database Management](./Database-Management)

---

### **5. Genome Completeness and Contamination (CheckM)**

CheckM results form part of the final QC evaluation.

QC thresholds:

- **Completeness ≥ 90%**  
- **Contamination ≤ 10%**

If CheckM fails either criterion, the sample fails QC even if other metrics passed.

---

## Final Outputs

A complete QC run produces a structured set of outputs suitable for diagnostics, reporting, and troubleshooting.

### **1. Final PDF QC Report**
This is the primary output and contains:

- Run metadata (analyst, timestamps, server, command used)
- Tool versions and database versions  
- Per‑sample QC results  
- Read‑quality plots  
- Species confirmation  
- CheckM results  
- Final Pass/Fail for each sample  

### **2. Tab‑Separated QC Summary**
A machine‑readable table summarizing all QC results:

```
<run_name>_qc_summary.tsv
```

### **3. Main Log File**
Detailed log containing timestamps, executed commands, warnings, and tool messages:

```
<timestamp>~<run_name>_qc.log
```

### **4. Structured Output Directories**
Including:

- QC metrics  
- Raw tool outputs  
- Assemblies  
- CheckM results  

Example:

```
QC_<RUN>/<accession>
 ├── qc_out/<sample>/
 ├── assemblies/genomes/
 ├── checkM/
 ├── <run_name>_qc_summary.tsv
 ├── <run_name>_QC_report.pdf
 └── <timestamp>~<run_name>_qc.log
```

---

## Troubleshooting and Diagnostics

If any step fails, BactiPipe provides multiple layers of information for debugging.

### **1. Review the Main Log File**
This file contains detailed command traces and timestamps.

### **2. Examine Raw Tool Outputs**
Each sample has:

```
qc_out/<sample>/raw_tool_outputs/
```

Inspect these for tool‑specific error messages.

### **3. Check Database Status**
Database issues are a common cause of failures.  
Verify database installation and version status using:

```
bactipipe list-db
```

Database details:  
👉 [Database Management](./Database-Management)

### **4. Verify Sample Sheet and File Naming**
Incorrect organism names or mismatched FASTQ folder names can cause early termination.

### **5. Ensure All Required Tools Are Installed**
fastp, Filtlong, SPAdes, Unicycler, Flye, KmerFinder, and CheckM must be available in the active environment.

### **6. Check System Resources**
Insufficient memory or disk space may interrupt assemblies, especially for Nanopore data.

---

## Next Steps

For platform‑specific workflows, examples, inputs, and troubleshooting, refer to:

- **Illumina QC** → [QC_Illumina](./QC_Illumina)  
- **Nanopore QC** → [QC_Nanopore](./QC_Nanopore)

This overview provides the conceptual foundation behind both QC pipelines and explains how individual components work together to generate final QC reports within BactiPipe.

