# Virulence and AMR Gene Detection Using Assembled Genomes

This page describes the workflow for **antimicrobial-resistance (AMR)** and **virulence gene** detection from assembled bacterial genomes using the BactiPipe sub-command `detect`:

```
bactipipe detect
```

The tool screens genome assemblies against curated resistance and virulence databases, merges results from multiple tools, and generates a unified report that summarizes gene presence/absence across all analyzed samples.

---

## Purpose of This Tool

AMR and virulence gene profiling are core components of bacterial characterization following genome assembly.  
Running separate tools for resistance and virulence detection can lead to inconsistent formats and poor version tracking.  
`detect` integrates all commonly used tools under a unified, reproducible interface and ensures consistent version logging.

This sub-pipeline:

- Detects **acquired AMR genes** and **point mutations**.  
- Detects **virulence factors** grouped by functional categories.  
- Normalizes and merges results across tools.  
- Generates per-sample TSV files and a single, consolidated PDF report.

---

## Inputs and Assumptions

### 1. Assembled Genomes

A directory of assembled genomes in FASTA format is provided using `--genomes_dir`.

Example:

```
assemblies/
 ├── P25XXXXX-1.fasta
 ├── P2XXXXXX-4.fasta
 └── ...
```

The FASTA file names must correspond to isolate IDs listed in the sample sheet.

### 2. Sample Sheet

A **tab-separated file without a header** specifying which isolates to analyze.

| Column | Name | Description |
|:--|:--|:--|
| 1 | isolate | FASTA basename (without `.fasta`) |
| 2 | sample | Display name used in reports |
| 3 | specimen | Optional description (ignored) |

Example:

```
P2540308-4	N2539235-10B	Ear swab
P2540308-1	N2539235-11	fecal sample
```

Only isolates with existing FASTA files are processed. Missing files are skipped but listed in the log.

---

## Quick Start

Although this tool can be run on any genome assemblies, it is typically used after the **WGS Quality Control (QC)** stage. This ensures that the assemblies meet the minimum quality for downstream analysis.

### Example Commands

```
# View detailed usage information
bactipipe detect --help

# View supported organisms
bactipipe detect --organism-list

# Detect AMR and virulence traits
bactipipe detect   --analyst JD   --run-name 250101_10_SEQ10_XYZ   --accession P25XXXXX \
  --genomes_dir /data/assemblies   --sample_sheet /data/sample_sheet.tsv  \
  --db-dir /data/databases   --organism Escherichia   --threads 8

# Detect virulence genes only (no AMR genes)
bactipipe detect   --analyst JD   --run-name 250101_10_SEQ10_XYZ   --accession P25XXXXX \
  --genomes_dir /data/assemblies   --sample_sheet /data/sample_sheet.tsv  \
  --db-dir /data/databases  --organism Escherichia   --virulence-only --threads 8

# Detect AMR genes and point mutations (no virulence genes)
bactipipe detect   --analyst JD   --run-name 250101_10_SEQ10_XYZ   --accession P25XXXXX \
  --genomes_dir /data/assemblies   --sample_sheet /data/sample_sheet.tsv  \
  --db-dir /data/databases  --organism Escherichia   --amr-only --threads 8

```

### Mode Control

| Option | Description |
|---------|-------------|
| *(default)* | Run both AMR and virulence detection |
| `--amr-only` | Run AMR detection only |
| `--virulence-only` | Run virulence detection only |

---

## Tool Selection Logic

### AMR Detection

| Default Tool | Optional Add-ons |
|:--|:--|
| **AMRFinderPlus** | + `--abricate-resfinder` → ABRicate ResFinder  |
|  | + `--abricate-card` → ABRicate CARD |

AMRFinderPlus runs by default unless `--virulence-only` is specified.

### Virulence Detection

- **Automatic selection**  
  If the organism is one of:  
  `Escherichia`, `Staphylococcus_aureus`, `Enterococcus_faecalis`, `Enterococcus_faecium`, or `Listeria`,  
  → use **VirulenceFinder**.  
  Otherwise, use **ABRicate VFDB**.

- **Override options**  
  - `--abricate-vfdb` → use VFDB regardless of organism.  
  - `--virulencefinder` → force use of VirulenceFinder Python tool.

---

## Supported Organisms

Run the following to see all organisms supported by AMRFinderPlus (*Listeria* was added since it is supported by VirulenceFinder).  
Organisms supported by **VirulenceFinder** are marked with an asterisk (`*`):

```
bactipipe detect --organism-list
```

If an organism is not listed here, the genus name can be passed to the pipeline. In fact, any other text without spaced can be used. This is becasue we explicitely enforced the requirement for the `--genome` argument to prevent errors. In that case, the resistance point mutations will not be detected. Moreover, if the organism is not in VFDB or abricate AMR databases, the results cannot be guaranteed.

---

## Workflow Summary

1. The pipeline validates inputs and prepares the output directory.  
2. Each isolate listed in the sample sheet is processed independently.  
3. Tools are executed in parallel (one process per isolate).  
4. AMR and virulence detections are parsed and normalized.  
5. Results are merged across all samples for summary reporting.

---

## Output Structure

All output files are organized under the specified `--outdir`  
(default: `Detect_<run-name>/<accession>`).

```
Detect_<RUN>/<accession>
 ├── raw/
 │    ├── amrfinder/
 │    ├── abricate_resfinder/
 │    ├── abricate_card/
 │    ├── virulencefinder/
 │    └── abricate_vfdb/
 ├── <isolate>.amr.tsv
 ├── <isolate>.vf.tsv
 ├── <isolate>.summary.tsv
 ├── reports/
 │    ├── <accession>_vir_amr_detect.pdf
 │    └── <accession>_vir_amr_detect.tsv
 └── versions.json
```

| File | Description |
|------|--------------|
| `raw/` | Raw outputs from individual tools. |
| `<isolate>.amr.tsv` | Parsed AMR genes and point mutations. |
| `<isolate>.vf.tsv` | Parsed virulence factors. |
| `<isolate>.summary.tsv` | Combined per-sample results. |
| `<accession>_vir_amr_detect.pdf` | Unified multi-sample report. |
| `<accession>_vir_amr_detect.tsv` | Unified multi-sample report. |
| `versions.json` | Tool and database version information. |

---

## Report Content

### Report Overview

The PDF report (`reports/<accession>_vir_amr_detect.pdf`) consolidates all isolates into a single, printable document.  
It contains two major sections: **Virulence Factors** and **AMR Determinants**.

### Header Section

The report begins with:

- Run name, accession, and analyst name.  
- Tool versions (e.g., `v4.0.23`).  
- Database versions (e.g., `2025-07-16.1` or file-based version tags).  
- Thresholds (`min_identity`, `min_coverage`).

### Virulence Factors Section

- Each functional category (e.g., *Adhesion*, *Iron uptake*, *Toxin*) forms a subheading.  
- Rows list detected genes with notes describing gene function.  
- Columns represent samples (column 2 of the sample sheet).  
- A check mark (`✓`) indicates gene presence.  
- The entire section is omitted if virulence analysis was skipped.

### AMR Determinants Section

- Separated into two groups:
  - **Acquired genes** – grouped by antibiotic class.
  - **Point mutations** – grouped by mutation type and phenotype.
- A check mark (`✓`) indicates presence.  
- The section is omitted if AMR analysis was skipped.

---

## Version Tracking

All software and database versions are automatically detected and recorded in `versions.json`  
and displayed in the PDF header.

| Component | Version Source |
|------------|----------------|
| **AMRFinderPlus** | `amrfinder -V` output |
| **ResFinder** | `<db_root>/resfinder_db/VERSION` |
| **VirulenceFinder** | `<db_root>/virulencefinder_db/VERSION` |
| **ABRicate** | `abricate --version` |
| **VFDB / CARD** | `abricate --list` |

Tool versions are reported as `vX.Y.Z`.  
Database versions use release dates (e.g., `2025-07-16.1`) when available.

---

## Thresholds

| Parameter | Default | Description |
|------------|----------|-------------|
| `--min_identity` | 90 | Minimum nucleotide identity (%) |
| `--min_coverage` | 60 | Minimum coverage of reference sequence (%) |

Thresholds are displayed in both `versions.json` and the PDF header.


## Troubleshooting

If the run exits with errors or seem to complete but fails to produce expected output files, investigate the root cause for the error:

- Open the `logs` subdirectory within the output directory and check the log file for one of the samples.
- You may need to check the tool-specific log file in the tool's raw output path under the subdirectory `<OUTPUT_DIR>/raw/<tool>`.

See the detailed [Troubleshouting notes](./Traits-Detection-Troubleshooting-Notes)

If the run terminates with an error or appears to complete but expected output files are missing, you should investigate the underlying cause:

Start by opening the logs subdirectory in the output directory and review the log for one of the samples. These logs capture all tool commands, error messages, and file-level issues encountered during processing.

If the issue appears tool-specific (e.g., AMRFinderPlus, VirulenceFinder, ABRicate), also examine the raw tool outputs under <OUTPUT_DIR>/raw/<tool>/, where additional error messages may be recorded.

For more detailed guidance on identifying and resolving common issues, see the dedicated [Troubleshouting notes](./Traits-Detection-Troubleshooting-Notes).

---

## Acknowledgments

This analysis integrates the following third-party tools.  
Please cite the corresponding publications when reporting results derived from this workflow.

| Tool | Reference |
|:-----|:-----------|
| **AMRFinderPlus** | [PMC8208984](https://pmc.ncbi.nlm.nih.gov/articles/PMC8208984/) |
| **VirulenceFinder** | [PMC3993690](https://pmc.ncbi.nlm.nih.gov/articles/PMC3993690/) |
| **VFDB** | [PMC539962](https://pmc.ncbi.nlm.nih.gov/articles/PMC539962/) |
| **ResFinder** | [PMC7662176](https://pmc.ncbi.nlm.nih.gov/articles/PMC7662176/) |
| **CARD** | [PMC7145624](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145624/) |
| **ABRicate** | [GitHub Repo](https://github.com/tseemann/abricate) |

---