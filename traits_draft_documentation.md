# Virulence and AMR Gene Detection Using Assembled Genomes

This page describes the workflow for **antimicrobial-resistance (AMR)** and **virulence gene** detection from assembled bacterial genomes using the BactiPipe sub-command `detect`:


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

assemblies/
├── P25XXXXX-1.fasta
├── P2XXXXXX-4.fasta
└── ...


The FASTA file names must correspond to isolate IDs listed in the sample sheet.

### 2. Sample Sheet

A **tab-separated file without a header** specifying which isolates to analyze.

| Column | Name | Description |
|:--|:--|:--|
| 1 | isolate | FASTA basename (without `.fasta`) |
| 2 | sample | Display name used in reports |
| 3 | specimen | Optional description (ignored) |

Example:

P2540308-4 N2539235-10B Boot Swab - 10B
P2540308-1 N2539235-11 Boot Swab - Environmentals - 11


Only isolates with existing FASTA files are processed. Missing files are skipped but listed in the log.

---

## Quick Start

Although this tool can be run on any genome assemblies, it is typically used after the **WGS Quality Control (QC)** stage. This ensures that the assemblies meet the minimum quality for downstream analysis.

### Example Commands


Only isolates with existing FASTA files are processed. Missing files are skipped but listed in the log.

---

## Quick Start

Although this tool can be run on any genome assemblies, it is typically used after the **WGS Quality Control (QC)** stage. This ensures that the assemblies meet the minimum quality for downstream analysis.

### Example Commands


Only isolates with existing FASTA files are processed. Missing files are skipped but listed in the log.

---

## Quick Start

Although this tool can be run on any genome assemblies, it is typically used after the **WGS Quality Control (QC)** stage. This ensures that the assemblies meet the minimum quality for downstream analysis.

### Example Commands
```
View detailed usage information

bactipipe detect --help

View supported organisms

bactipipe detect --organism-list

Detect AMR and virulence traits

bactipipe detect --analyst JD --run-name 250101_10_SEQ10_XYZ --accession P25XXXXX
--genomes_dir /data/assemblies --sample_sheet /data/sample_sheet.tsv
--db-dir /data/databases --organism Escherichia --threads 8

Detect virulence genes only (no AMR genes)

bactipipe detect --analyst JD --run-name 250101_10_SEQ10_XYZ --accession P25XXXXX
--genomes_dir /data/assemblies --sample_sheet /data/sample_sheet.tsv
--db-dir /data/databases --organism Escherichia --virulence-only --threads 8

Detect AMR genes and point mutations only (no virulence genes)

bactipipe detect --analyst JD --run-name 250101_10_SEQ10_XYZ --accession P25XXXXX
--genomes_dir /data/assemblies --sample_sheet /data/sample_sheet.tsv
--db-dir /data/databases --organism Escherichia --amr-only --threads 8
```

---

## Tool Selection Logic

### AMR Detection

| Default Tool | Optional Add-ons |
|:--|:--|
| **AMRFinderPlus** | + `--abricate-resfinder` → ABRicate ResFinder |
|  | + `--abricate-card` → ABRicate CARD |

AMRFinderPlus runs by default unless `--virulence-only` is specified.

### Virulence Detection

Virulence detection tool selection depends on the **organism** and available databases.

| Organism | Default Tools and Databases | Notes |
|:--|:--|:--|
| **Escherichia** | VirulenceFinder + ABRicate VFDB + ABRicate ecoli_vf | Always runs all three databases for comprehensive coverage. |
| *Staphylococcus aureus*, *Enterococcus faecalis*, *Enterococcus faecium*, *Listeria* | VirulenceFinder only | Uses the DTU Python tool and virulencefinder_db. |
| Others | ABRicate VFDB | Used as a generic virulence gene screen. |

#### Diagnostic vs. Extended Mode for *Escherichia*

For *Escherichia*, two curated virulence gene maps are available:

| Mode | Description |
|:--|:--|
| **Diagnostic (default)** | Mimics results expected from PCR-based pathotyping; focuses on the key virulence factors defining EHEC, EPEC, ETEC, and other clinically relevant pathotypes. |
| **Extended** (`--extended-virulence`) | Comprehensive identification of all virulence factors known in *Escherichia* based on VFDB and VirulenceFinder. |

---

## Supported Organisms

Run the following to see all organisms supported by AMRFinderPlus (*Listeria* is included for VirulenceFinder):

`bactipipe detect --organism-list`


Organisms supported by **VirulenceFinder** are automatically selected for virulence screening unless `--abricate-vfdb` is explicitly provided.  
If an unsupported organism is specified, ABRicate VFDB will be used.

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

Detect_<RUN>/<accession>
├── raw/
│ ├── amrfinder/
│ ├── abricate_resfinder/
│ ├── abricate_card/
│ ├── virulencefinder/
│ ├── abricate_vfdb/
│ └── abricate_ecoli_vf/
├── <isolate>.amr.tsv
├── <isolate>.vf.tsv
├── <isolate>.summary.tsv
├── reports/
│ ├── <accession>_vir_amr_detect.pdf
│ └── <accession>_vir_amr_detect.tsv
└── versions.json


---

## Report Content

### Header Section

The report includes:

- Run metadata (run name, accession, analyst).  
- Tool versions (e.g., `v4.0.23`).  
- Database versions (e.g., `2025-07-16.1` or `2025-Jan-14`).  
- Thresholds (`min_identity`, `min_coverage`).

### Virulence Factors Section

- Each **functional category** forms a subheading.  
- Genes are listed with descriptive notes.  
- Sample columns show `✓` where the gene is detected.  
- If virulence was skipped, this section is omitted.

### AMR Determinants Section

- Divided into **Acquired genes** and **Point mutations**.  
- Genes are grouped by antibiotic class or mutation type.  
- A `✓` indicates presence.  
- Section omitted if AMR detection was skipped.

---

## Version Tracking

| Component | Version Source |
|------------|----------------|
| **AMRFinderPlus** | `amrfinder -V` |
| **VirulenceFinder** | Conda package version or `v3.2.0` fallback |
| **VirulenceFinder DB** | `<db_root>/virulencefinder_db/VERSION` |
| **ABRicate** | `abricate --version` |
| **ABRicate Databases (VFDB, ecoli_vf, ResFinder, CARD)** | `abricate --list` (DATE column) |

---

## Thresholds

| Parameter | Default | Description |
|------------|----------|-------------|
| `--min_identity` | 90 | Minimum nucleotide identity (%) |
| `--min_coverage` | 60 | Minimum coverage of reference sequence (%) |

---

## Troubleshooting

- The run stops if a required tool or database is missing.  
- FASTA files missing from the genome folder are skipped but logged.  
- When multiple conda environments are used, the pipeline automatically switches between them.  
- `versions.json` records all tools and database versions for reproducibility.  
- Temporary directories under `<outdir>/.tmp/` are automatically cleaned after successful runs.

---

## Output Interpretation

The PDF (`<accession>_vir_amr_detect.pdf`) is the **primary output**, containing all results needed for interpretation.  
All TSV files are secondary outputs useful for troubleshooting or further analysis.

---

## Acknowledgments
This analysis integrates the following third-party tools.  
Please cite their corresponding publications when reporting results derived from this workflow.

| Tool | Reference |
|:-----|:-----------|
| **AMRFinderPlus** | [PMC8208984](https://pmc.ncbi.nlm.nih.gov/articles/PMC8208984/) |
| **VirulenceFinder** | [PMC3993690](https://pmc.ncbi.nlm.nih.gov/articles/PMC3993690/) |
| **VFDB** | [PMC539962](https://pmc.ncbi.nlm.nih.gov/articles/PMC539962/) |
| **ResFinder** | [PMC7662176](https://pmc.ncbi.nlm.nih.gov/articles/PMC7662176/) |
| **CARD** | [PMC7145624](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145624/) |
| **ABRicate** | [GitHub Repo](https://github.com/tseemann/abricate) |

---



