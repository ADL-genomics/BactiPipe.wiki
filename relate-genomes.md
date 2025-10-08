# Strain Relatedness Analysis Using WGS data

This page describes the workflow for bacterial typing using assembled genomes, aimed at determining the genetic relatedness among isolates within a given set. The analysis is performed using the `relate-genomes` subcommand of the BactiPipe pipeline (`bactipipe relate-genomes`). This tool classifies bacterial assemblies and summarizes their relationships to one another, optionally using a specified reference genome for comparison.

## Why this tool exists

In practice, downstream decisions often depend on a few core answers: “what is the serotype?”, “what is the sequence type(MLST or cgMLST ST if a scheme exists)?”, and “how similar are these assemblies to a known reference or to each other?”. Doing this by hand across different organisms quickly turns into juggling incompatible command‑line flags, database paths, and tool versions. This pipeline makes those answers routine. It runs organism‑aware serotyping, MLST and cgMLST where appropriate, computes ANI to a reference when one is provided (or performs an all‑vs‑all ANI when it isn’t), and complements that with SKA2 split‑kmer distances for cohort‑level relatedness. It writes a consistent set of outputs so that reporting scripts don’t have to guess where to look, and it can reuse existing results during re‑runs to save time.

The design is intentionally pragmatic. Most tools run in a single environment for simplicity and speed, while a few tools like SeqSero2 can be isolated into their own conda/mamba environments when they need older Python/Biopython stacks. Databases live under a single root directory with fixed subfolder names so the command line stays uncluttered. A small CAPS registry describes which organisms have MLST/cgMLST schemes and which serotyper to use; as schemes become available, support grows by editing that registry, not the core logic.

## Inputs and assumptions

The pipeline expects a tab‑delimited sample sheet with four columns named `sample`, `isolate`, `specimen`, and `date`. A header row with those exact names is detected and skipped. For each row the pipeline looks for an assembly named `<sample>.fasta` in the assemblies directory.

A reference assembly can optionally be provided via `--reference`. When specified, the reference is treated as a regular sample and placed as the first row in the output files. Its sample ID may be supplied explicitly via `--reference-id` or inferred from the first FASTA header. Treating the reference as a sample ensures that each result table includes a reference row, allowing all other samples to be compared directly against it. In the reference-based ANI table, the reference’s ANI/AF entries are shown as a dash.

If no reference is provided, the pipeline performs an all-vs-all ANI computation using skani. A similar pattern is applied for SKA2 split-kmer distances to estimate SNP distances either among genomes in the set or between each genome and the designated reference.

The pipeline requires a database root directory. Subfolders under that root have fixed names: `serotypefinder_db/`, `mlst_db/`, and `cgmlstfinder_db/`. These names are directly derivatives of databases from cge's bitbucket repositories: [bitbucket.org/genomicepidemiology/workspace/repositories]. They are not configurable from the command line to keep runs reproducible and to reduce surprises; if a required folder is missing, the run fails early with a clear message. The organism‑to‑scheme mapping comes from the CAPS registry and determines which MLST and cgMLST schemes (if any) are used for a given organism label.

## Quick start

```bash
# List supported organisms and their schemes, then exit
bactipipe relate-genomes --list-organisms

# Run Salmonella typing and relatedness on a batch with a shared database root
bactipipe relate-genomes \
  --run-name <RUN_NAME> \
  --organism salmonella \ # get the exact name with --list-organisms
  --db-dir /path/db_root \
  --sample-sheet /path/<sample_sheet>

# Same run, but designate a reference (it becomes row 1 in the manifest)
bactipipe relate-genomes \
  --run-name <RUN_NAME> \
  --organism salmonella \
  --db-dir /path/db_root \
  --sample-sheet /path/<sample_sheet> \
  --reference path/REF.fasta \
  --reference-id REF
```
Run `bactipipe relate-genomes --help` to get the full list of available options.

### Resuming work without re‑running finished per‑sample steps

When the pipeline has been executed previously and a quick iteration is desired, the `--resume` option can be used. In a resumed run, per-sample steps (serotyping, MLST, and cgMLST) are reused when their corresponding output files already exist and can be parsed successfully; only missing or failed samples are recomputed.

Cohort-level analyses (ANI and SKA2) are recomputed on every run by default, as their results depend on the complete set of samples included in the analysis. To force recomputation of a specific sample, the corresponding tool directory (for example, Typing_<RUN>/mlst/<sample>) can be deleted prior to rerunning the pipeline with the --resume option.





## What happens during a run

The pipeline begins by creating `Typing_<RUN_NAME>/` and initializing a `run.log` with step‑scoped messages so that long runs show visible progress. It reads the sample sheet, resolves `<sample>.fasta` for each row, records whether each file exists, and writes a manifest TSV. If a reference is provided, it is either prepended or moved to the first row when it already exists in the sample list.

Before heavy work begins the tool performs preflight checks. It confirms the presence of required executables either in the current environment or inside the configured conda/mamba environments for tools like SeqSero2. It also confirms the presence of all required database folders under the provided database root. If SKA2 is enabled, an early SKA preflight writes a file list containing absolute paths to every present genome and aborts the run if there are fewer than two genomes to compare; this prevents long runs from failing late.

Each sample, including the reference, is then typed. The serotyper is organism‑aware. Salmonella uses SeqSero2 in k‑mer mode with an automatic, logged fallback to assembly mode when the known `input_Ks` bug occurs. E. coli uses SerotypeFinder to extract O and H types. Klebsiella prefers Kleborate (which wraps Kaptive for K and O loci) and falls back to SerotypeFinder for O type if necessary. Other organisms use SerotypeFinder by default. Seven‑gene MLST is run when the CAPS registry indicates a scheme exists and uses the scheme name from that registry. cgMLST is also run when a scheme exists for the organism; the parser for the produced summary is tolerant to minor header variations. Independently of typing, the pipeline computes a length‑weighted GC percentage for each sample directly from the FASTA so that very small contigs do not distort the number.

Relatedness comes next. When you provided a reference, the pipeline computes ANI between the reference and every other sample. By default the tool chooses skani and falls back to fastANI only if skani fails for a particular pair. The skani output includes an alignment fraction (AF), which is the fraction of the genome that aligned while estimating ANI; this is extremely useful for quality control when a high ANI is supported by only a tiny aligned region. When you did not provide a reference, the pipeline performs an all‑vs‑all ANI using skani’s triangle mode and writes both the pairs and a matrix with sample labels. In addition to ANI, the pipeline runs SKA2 split‑kmer distances for the cohort unless you disable it with `--no-ska`. If a reference is present, a derived table lists the split‑kmer distance from each sample to the reference; otherwise, an all‑pairs table is produced.

Finally, the pipeline consolidates results into a single final table per run and writes it alongside the intermediate TSVs. The reference row is present in every table and shows `-` for fields such as ANI or SKA distance that do not apply to comparing the reference with itself.

## Command reference

## Overview of the Typing Workflow

When initiated, the pipeline creates a directory named `Typing_<RUN_NAME>/` and starts a `run.log` file that records step-specific progress messages for long runs. It then:

- Reads the sample sheet.  
- Resolves each `<sample>.fasta` file listed.  
- Verifies file existence and writes a **manifest TSV** summarizing all samples.  
- If a reference is provided, ensures it appears as the first row in the manifest (either prepended or repositioned if already present).

---

## Preflight Checks

Before computationally intensive steps begin, several validation procedures are performed:

- **Environment verification** – Confirms that required executables are available either in the active environment or in the designated conda/mamba environments (e.g., for *SeqSero2*).  
- **Database verification** – Ensures all required database folders are present under the specified database root.  
- **SKA2 preflight (if enabled)** – Generates a list of absolute genome paths and halts the run early if fewer than two genomes are found, preventing wasted runtime on invalid datasets.

---

## Typing Phase

Each sample—reference included—is typed using organism-specific tools:

- **Salmonella** – Uses *SeqSero2* in k-mer mode, with an automatic fallback to assembly mode when the known `input_Ks` bug is detected.  
- **E. coli** – Uses *SerotypeFinder* to identify O and H antigen types.  
- **Klebsiella** – Prefers *Kleborate* (which wraps *Kaptive* for K and O loci) and falls back to *SerotypeFinder* for O-type if needed.  
- **Other organisms** – Default to *SerotypeFinder*.  

Additionally:  
- **Seven-gene MLST** is executed when a corresponding scheme is listed in the **CAPS registry**, using the scheme name provided there.  
- **cgMLST** is run when an organism-specific scheme exists; the parser tolerates minor header variations in output files.  
- **GC content** is computed directly from each FASTA, using a length-weighted average to avoid distortion by small contigs.

---

## Relatedness Analysis

Depending on whether a reference genome is provided, the relatedness phase proceeds as follows:

- **Reference-based mode** – Computes pairwise ANI between the reference and each other sample.  
  - Uses **skani** by default, with automatic fallback to **fastANI** for failing pairs.  
  - The skani output includes the **alignment fraction (AF)**, indicating the proportion of the genome that aligned—a key quality-control metric.  
- **All-vs-all mode** – If no reference is supplied, computes all-pair ANI in skani’s *triangle mode*, generating both pairwise and matrix-formatted outputs.  
- **SKA2 split-k-mer distances** – Calculated for all genomes unless disabled with `--no-ska`.  
  - When a reference is present, a derived table reports distances to the reference.  
  - Without a reference, a complete all-pairs distance table is generated.

---

## Finalization

Upon completion, all intermediate TSVs are consolidated into a single **final results table** for the run.  
- The reference row is included in every table.  
- For fields where self-comparison is not applicable (e.g., ANI or SKA distance), a dash (`-`) is displayed.  


## Output structure and file semantics

## Output Structure

All outputs generated for a run are stored under the directory `Typing_<RUN_NAME>/`. At the top level, the manifest and run configuration JSON files are located alongside the main log file. Intermediate TSV files are produced for:

- **Serotypes**
- **MLST**
- **cgMLST**
- **Assembly summaries**
- **ANI table** (when a reference genome is provided)

Tool-specific subdirectories are also created under `serotype/`, `mlst/`, and `cgMLST/`. Each sample has its own folder within these directories, containing the raw tool outputs and a corresponding `stdout` log for debugging.  
Artifacts generated by **SKA2** are stored under `ska/` and include:

- A file list of processed genomes  
- All-pairs distance tables  
- An optional reference-based subset  
- Ready-to-use matrices for SNP and Mash distances  

---

## Final Output

The final consolidated results table is written as `<RUN_NAME>_final.tsv`.  
This table:

- Preserves the **manifest order**  
- Includes the columns `sample`, `isolate`, `specimen`, and `date` from the sample sheet  
- Adds:
  - `serotype` — predicted serotype  
  - `ST` — seven-gene MLST sequence type  
  - `cgST` — cgMLST type, when applicable  
  - `gc` — length-weighted GC percentage per sample (reported to three decimals)

When a reference genome is included, an additional **`ANI`** column is present, reporting the reference-based ANI for each sample. The reference row is represented with a dash (`-`).  

When **SKA2** analysis is performed with a reference, a **`SKA_snps_vs_ref`** column is also included, showing the split-k-mer SNP distance between each sample and the reference (the reference row again displays `-`).  

A detailed ANI table, `<RUN_NAME>_ani.tsv`, is also generated and includes:

- **ANI** and **AF** values  
- The **tool used** for each pairwise comparison  

This table supports quality-control review by highlighting cases where, for example, a high ANI is supported by a very low alignment fraction.

---

A typical tree looks like this:

```
Typing_<RUN>/
  run.log
  <RUN>_manifest.tsv
  <RUN>_run_config.json
  <RUN>_serotypes.tsv            # sample, serotype, formula (intermediate)
  <RUN>_mlst.tsv                 # sample, ST
  <RUN>_cgmlst.tsv               # sample, cgST
  <RUN>_assembly_summary.tsv     # sample, num_seqs, sum_len, min_len, max_len, gc
  <RUN>_ani.tsv                  # sample, ANI, AF, tool (only when reference is used)
  <RUN>_final.tsv                # consolidated summary for reporting

  serotype/
    <sample>/seqsero2|serotypefinder|kleborate/ …

  mlst/
    <sample>/results.txt, mlst.stdout.txt

  cgMLST/
    <sample>/<scheme>_summary.txt, cgmlst.stdout.txt

  ska/
    <RUN>_ska.filelist.txt
    <RUN>_ska.distances.tsv
    <RUN>_ska_vs_reference.tsv   # only when reference is provided
    <RUN>_ska_matrix.snps.tsv
    <RUN>_ska_matrix.mash.tsv
```
The file `<RUN>_final.tsv` is considered the primary output of the pipeline and contains all information required to interpret strain relatedness. All other files are provided to facilitate troubleshooting in cases where certain results in the main output appear inconsistent or when additional detail is needed beyond what is included in the primary output file.

## Installation and environments

Most of the toolchain can live comfortably in a single environment, which keeps installation straightforward. SeqSero2, and sometimes Kleborate, benefit from being isolated into dedicated environments because of their Python/Biopython requirements. The recommended approach uses mamba to create a base environment for the main workflow and small auxiliary environments for the few picky tools. The pipeline automatically runs those tools inside the designated environments when the environment variables, for example `BACTIPIPE_ENV_SEQSERO2` are set. If those variables are not present, the current environment is used.

## Troubleshooting and operational notes

During preflight, the run terminates early if a required executable is missing, displaying an explicit message that identifies the missing tool and, when relevant, the environment in which it was expected. Database folders are also verified in advance to prevent long analyses from failing late due to a missing scheme.

The known `input_Ks` error in SeqSero2 is handled automatically by retrying in assembly mode; this fallback is logged both to stdout and to the corresponding sample’s serotype directory. SKA2 requires at least two genomes to compute distances, and the early SKA preflight writes a file list before halting the run if this condition is not met.

When a run is resumed with `--resume`, any sample that is unexpectedly recomputed can be rebuilt selectively by removing its tool output folder and re-running the pipeline.

The ANI output includes the alignment fraction (AF) in the dedicated ANI TSV for quality control, but AF is intentionally excluded from the final summary table to maintain compactness. Including AF in the final table, if desired, requires only a minor modification to the consolidation step.

## Extending support to new organisms

Support grows by editing the CAPS registry that maps organism labels to serotyper backends and to MLST and cgMLST schemes. Adding a new organism is simply a matter of naming the serotyper to use and, when available, the MLST and cgMLST scheme identifiers. The `--list-organisms` command reflects the registry and makes it easy to verify that the intended organism label resolves to the expected behavior before a run.
