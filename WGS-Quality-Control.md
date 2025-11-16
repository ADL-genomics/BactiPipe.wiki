# Quality Control of Whole-Genome Sequencing Data

Quality Control (QC) is a foundational component of the BactiPipe workflow. In the diagnostic setting — where whole-genome sequencing (WGS) may inform clinical decisions, outbreak investigations, and regulatory reporting—QC cannot be optional or superficial. It must be **rigorous, transparent, and reproducible**.

This page provides a high-level overview of why QC is required for WGS-based diagnostics, how QC is structured within BactiPipe, and where to find detailed documentation for each module.

---

## Why QC Is Required

Sequencing-based diagnostics depend on the assumption that the genome assembly being analyzed is:

- **Accurate** – free from excessive sequencing errors  
- **Representative** – corresponds to the intended isolate  
- **Complete** – captures most of the organism’s genome  
- **Uncontaminated** – not mixed with unrelated organisms  
- **Reproducible** – able to withstand retrospective review  

Without strong QC safeguards, downstream analyses such as virulence gene detection, antimicrobial resistance prediction, strain relatedness, and taxonomic assignment can yield misleading or incorrect results.  

---

## Why QC Must Be Rigorous in Diagnostic Workflows

Diagnostic laboratories must meet higher standards than research pipelines. For this reason, BactiPipe QC was designed to:

### 1. Detect errors early rather than downstream
QC catches issues such as low-quality reads, insufficient depth of coverage, sample mislabeling, taxonomic mismatches, and poor assemblies *before* any interpretive analysis is performed.

### 2. Enforce objective and measurable thresholds
Hard cutoffs—such as depth of coverage, mean read quality, assembly completeness, and contamination—ensure consistency across technicians, runs, and sites.

### 3. Support auditing and traceability
Every QC run produces:
- Tool and database versions  
- Full command history  
- A structured log file  
- Raw outputs for all tools  
- A single PDF report summarizing all decisions  

This ensures that results can be independently reviewed, verified, and reproduced.

### 4. Maintain platform-specific sensitivity
Illumina and Nanopore have fundamentally different error profiles and requirements. QC must respect each platform’s characteristics to avoid incorrect failures or false passes.

---

## Reproducibility and Version Control

Reproducibility is not optional in diagnostic genomics. BactiPipe captures:

- Versions of **all external tools** (fastp, SPAdes, Skesa, Flye, Filtlong, KmerFinder, CheckM)  
- Versions of **all databases** (KmerFinder DB, CheckM marker sets)  
- The version of BactiPipe used  
- The command line used to execute the run  
- System information (hostname, date/time, environment)  
- All tool output files in their raw form  

Together, these records allow any run to be repeated exactly, even months or years later, and support traceability during quality audits.

---

## Structure of the QC Workflow

Because Illumina and Nanopore data require different pre-assembly checks, QC is divided into **three coordinated submodules**:

### 1. QC for Illumina Data  
Ensures that short-read data meet platform-specific requirements for read quality and depth before assembly.  
➡ **[QC for Illumina Data](./QC-For-Illumina-Data-Updated)**

---

### 2. QC for Nanopore Data  
Ensures that long-read data meet thresholds for yield, quality, and maximum useful depth before assembly.  
➡ **[QC for Nanopore Data](./QC-For-Nanopore-Data)**

---

### 3. QC for Assembled Genomes *(Shared for both platforms)*  
Once reads pass platform-specific QC and the genome is assembled, both workflows converge. This module performs:

- Species confirmation (KmerFinder; Kraken2 in future versions)  
- Assembly-level QC using CheckM  
- Integration of all QC metrics  
- Generation of the final diagnostic **PDF QC report** 
- Organization of raw tool outputs and log files

➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**

---

## How These Modules Work Together

1. **Raw reads undergo platform-specific QC.**  
   Illumina and Nanopore each have their own error patterns, so early QC steps differ.

2. **Passing samples are assembled using the appropriate assembler.**

3. **All assembled genomes enter a unified QC evaluation.**  
   Assembly completeness, contamination, and species identity are interpreted using the same criteria for both platforms.

4. **A single PDF QC report is produced.**  
   This report certifies whether the sample passed diagnostic QC and documents all tool versions, metadata, and intermediate metrics.

---

## **General QC Flow**

```mermaid
---
config:
  theme: neutral
---
flowchart TB
    A["**Start: Raw Sequencing Data**"] --> B{"Select Platform"}
    B --> C1["**Illumina Reads**"] & C2["**Nanopore Reads**"]
    C1 --> D1["Initial Quality Estimate: ProcQuality"]
    D1 --> E1{"Mean Q >= 30?"}
    E1 -- Yes --> F1["Proceed to Full QC Metrics"]
    E1 -- No --> G1["Trim with **Fastp** @ Q30"]
    G1 --> H1["Recalculate Metrics"]
    H1 --> I1{"Coverage Meets Requirement?"}
    F1 --> I1
    I1 -- No --> J1["Second **Fastp** Pass @ Q28"]
    J1 --> K1["**Final QC Metrics:**<br>Q&gt;= 28, cov&gt;=30X, &lt;= 300X"]
    I1 -- Yes --> L1["**Illumina Read QC Pass**"]
    K1 --> L1
    C2 --> M2["Merge FASTQs: Local or S3"]
    M2 --> N2["Raw Metrics: fastq_metrics"]
    N2 --> O2["**Filtlong** Trimming"]
    O2 --> P2["**Final Metrics:**<br>Q&gt;= 15, cov&gt;=50X, &lt;= 300X"]
    P2 --> Q2["**Nanopore Read QC Pass**"]
    L1 --> R["**Genome Assembly**:<br>SPAdes / Skesa / Flye / Autocycler"]
    Q2 --> R
    R --> S["**Species ID:**<br>KmerFinder / Kraken"] & T["**CheckM** Completeness & Contamination"]
    S --> U["Combine QC Metrics"]
    T --> U
    U --> V["**Final Output**:<br>PDF QC Report"]
    A@{ shape: rounded}
    C1@{ shape: rounded}
    C2@{ shape: rounded}
    D1@{ shape: rounded}
    F1@{ shape: rounded}
    G1@{ shape: rounded}
    H1@{ shape: rounded}
    J1@{ shape: rounded}
    K1@{ shape: rounded}
    L1@{ shape: rounded}
    M2@{ shape: rounded}
    N2@{ shape: rounded}
    O2@{ shape: rounded}
    P2@{ shape: rounded}
    Q2@{ shape: rounded}
    R@{ shape: rounded}
    S@{ shape: rounded}
    T@{ shape: rounded}
    U@{ shape: rounded}
    V@{ shape: rounded}
    style E1 fill:#FFD600
    style I1 fill:#FFD600
    style L1 fill:#C8E6C9
    style Q2 fill:#C8E6C9
    style V fill:#BBDEFB
    click C1 "./QC-For-Illumina-Data"
    click C2 "./QC-For-Nanopore-Data"
    click J1 "https://github.com/OpenGene/fastp"
    click O2 "https://github.com/rrwick/Filtlong"
```

---

## Where to Go Next

- ➡ **[QC for Illumina Data](./QC-For-Illumina-Data-Updated)**  
- ➡ **[QC for Nanopore Data](./QC-For-Nanopore-Data)**  
- ➡ **[QC for Assembled Genomes](./QC-For-Assembled-Genomes)**   

---
