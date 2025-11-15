# BactiPipe Quality Control Overview

This page provides a high-level overview of the **BactiPipe** quality-control (QC) pipeline for bacterial whole-genome sequencing (WGS) data.

BactiPipe supports two sequencing platforms:

- Illumina short-read WGS
- Oxford Nanopore long-read WGS

Platform-specific details:
- [Illumina QC pipeline](./QC_Illumina)
- [Nanopore QC pipeline](./QC_Nanopore)
- [Database management](./Database-Management)

## Commands

Run pipelines via the main CLI:
- `bactipipe qc-illumina`
- `bactipipe qc-nanopore`

## 1. Goals

1. Assess raw read quality.
2. Ensure sufficient sequencing depth.
3. Confirm organism identity (when available).
4. Evaluate assembly quality with CheckM.
5. Produce a final integrated QC summary.

## 2. High-Level Workflow

1. Validate sample sheet (sample ID, organism, barcode for ONT).
2. Perform read-level QC (fastp, filtlong, ProcQuality, etc.).
3. Assemble reads (SPAdes, Unicycler, Flye).
4. Confirm taxonomy (KmerFinder).
5. Assess assembly quality (CheckM).
6. Produce run summary and logs.

## 3. QC Logic Diagram

```mermaid
flowchart TD
    A[Start: Raw sequencing data<br/>(Illumina or Nanopore)] --> B{Select platform}

    B --> C1[Illumina reads]
    B --> C2[Nanopore reads]

    C1 --> D1[Initial quality estimate<br/>ProcQuality]
    D1 --> E1{Mean Q ≥ 30?}

    E1 -->|Yes| F1[Detailed QC<br/>ProcQuality]
    E1 -->|No| G1[fastp trimming @ Q30]
    G1 --> H1[Recompute metrics<br/>ProcQuality]
    H1 --> I1{Coverage ≥ threshold?}
    F1 --> I1

    I1 -->|Yes| J1[QC Pass]
    I1 -->|No| K1[Second fastp @ Q28]
    K1 --> L1[Final QC metrics]

    C2 --> M2[Merge FASTQs<br/>local/S3]
    M2 --> N2[Raw metrics<br/>fastq_metrics]
    N2 --> O2[filtlong trimming]
    O2 --> P2[Final QC metrics]

    L1 --> Q[Coverage check]
    P2 --> Q

    Q -->|PASS| R[Genome assembly<br/>SPAdes/Unicycler/Flye]
    Q -->|FAIL| Z1[QC Fail]

    R --> S[KmerFinder species ID]
    R --> T[CheckM genome quality]

    S --> U[Combine metrics]
    T --> U
    U --> V[Final QC summary TSV]
```

## 4. Shared QC Concepts

### Sample Sheet & Organisms
Organism names must match entries in:
`bactipipe/data/pathogenic_bacteria.txt`

If organism unknown → coverage recalculated after assembly.

### QC Metrics
- Mean read quality (Illumina & Nanopore)
- Coverage depth
- Species confirmation (KmerFinder)
- CheckM completeness & contamination

### Overall QC Decision
PASS requires:
- Quality thresholds met
- Coverage threshold met
- If expected species given: taxonomic confirmation Pass
- CheckM completeness ≥ 90% and contamination ≤ 10%

## 5. Tools Used

- fastp  
- Filtlong  
- ProcQuality  
- SPAdes  
- Unicycler  
- Flye  
- KmerFinder  
- CheckM  
- Kraken2 (optional)

## 6. Outputs

```
<run_name>/
    qc_out/<sample>/
    assemblies/genomes/<sample>.fasta
    checkM/checkM_stats.txt
    <run_name>_qc_summary.tsv
    <timestamp>~<run_name>_qc.log
```

See platform pages for details:
- [Illumina QC](./QC_Illumina)
- [Nanopore QC](./QC_Nanopore)
