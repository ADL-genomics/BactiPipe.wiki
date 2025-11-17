# Bactipipe Strain Relatednes Analysis - Troubleshooting Notes

## 1. Missing executables or environments
**Symptom:**  
Run terminates immediately with a message such as:  
```
Required tool not found on PATH: SeqSero2_package.py
  - SeqSero2_package.py MISSING  [env=genepid]
```

**Cause:**  
The specified executable is not installed or not available in the conda environment expected by the pipeline.

**Fix:**  
- Verify the environment is installed and active:
  ```bash
  conda activate genepid
  which SeqSero2_package.py abricate cgMLST.py
  ```
- If the tool belongs to a different environment (e.g., `viramr`), activate that environment and confirm the binary exists:
  ```bash
  conda activate viramr
  amrfinder --version
  ```
- If not found, reinstall it:
  ```bash
  mamba install -n amrfinder -c bioconda amrfinderplus
  ```

---

## 2. Missing or misnamed organism
**Symptom:**  
Run fails during the serotyping or typing step with:
```
Unsupported organism: <name>
```

**Cause:**  
The organism name in the `--organism` argument or sample sheet does not match any name defined in the pipeline’s supported organism list.

**Fix:**  
Check the available organisms:
```bash
bactipipe relate --list-organisms
```
Then rerun using the exact spelling and capitalization.

---

## 3. Database folder missing or incomplete
**Symptom:**  
Run stops early with a message such as:
```
Database not found: <path>/cgmlstfinder_db
```

**Cause:**  
Required databases for MLST, cgMLST, or serotypefinder are missing or misnamed.

**Fix:**  
- Verify that the databases are installed:
  ```bash
  bactipipe list-db
  ```
- Confirm that the `$HOME/src/database/BactiPipe/` or configured database directory contains the expected subfolders (e.g., `mlst_db`, `cgmlstfinder_db`, `serotypefinder_db`).

- If missing, reinstall or update databases using:
  ```bash
  bactipipe update-db <names>
  ```
---

## 4. cgMLST or MLST fails for some samples
**Symptom:**  
Some rows in the final table show “NA” in the MLST or cgMLST columns.

**Cause:**  
- Missing or outdated scheme in the database directory.   
- Incorrect organism name (scheme mismatch).

**Fix:**  
- Check the cgMLST and MLST database path (`<db_root>/cgmlstfinder_db` and `<db_root>/mlst_db`).
- Verify the organism has an available scheme using:
  ```bash
  bactipipe relate --list-organisms
  ```
- If all appears correct, rerun the pipeline with `--resume` after deleting the output folder for the affected sample.

---

## 5. SKA2 distance failure (“No such file or directory”)
**Symptom:**  
Build phase fails with:
```
Unable to open file_list: No such file or directory
```
or
```
error: unexpected argument '--file-list' found
```

**Cause:**  
This typically occurs when:
- The SKA file list is incorrectly formatted.
- Fewer than two genomes are available for distance calculation.
- SKA2 is not properly installed or linked.

**Fix:**  
- Ensure SKA2 v0.4.1 or later is installed:
  ```bash
  ska --version
  ```
- Verify the sample sheet lists at least **two genomes**.
- Check that the SKA input file (`*.skf`) exists in the expected directory.
- If the problem persists, rerun the analysis with:
  ```bash
  --no-ska
  ```
  (This disables SKA temporarily.)

---

## 6. skani all-vs-all or ANI vs. reference produces “NA” values
**Symptom:**  
ANI matrix contains only dashes (“–”) or “NA”.

**Cause:**  
- Some genomes failed alignment due to low identity or incomplete assemblies.
- skani not installed or not in PATH.
- Input genome filenames contain spaces or special characters.

**Fix:**  
- Check `skani --version` and rerun if missing.
- Ensure all genome filenames contain only alphanumeric characters, underscores, or hyphens.
- Review `*_ani_pairs.tsv` for failed pairwise comparisons.

---

## 7. GC content reported as “NA”
**Symptom:**  
GC column shows `NA` for some samples.

**Cause:**  
- The assembly summary file was not found.
- The genome FASTA file was empty or corrupted.

**Fix:**  
- Verify the corresponding FASTA file is valid:
  ```bash
  grep ">" genome.fasta | wc -l
  ```
  (This should return one or more contigs.)
- Re-run the pipeline with `--resume` after fixing or re-downloading the affected genome.

---

## 8. “No data” in final summary or empty PDF
**Symptom:**  
Pipeline completes successfully but the final report or matrices are empty.

**Cause:**  
- Manifest file has incorrect sample paths.
- The `assemblies/genomes` directory is empty.
- The pipeline was run with incorrect `--accession` or `--run-name`.

**Fix:**  
- Confirm that each genome listed in the sample sheet exists in the assemblies folder.
- Check the manifest at:  
  `Typing_<RUN_NAME>/<ACCESSION>/<ACCESSION>_manifest.tsv`
- Re-run with corrected paths.

---

## 9. Resume functionality not skipping completed samples
**Symptom:**  
When using `--resume`, previously completed samples are still reprocessed.

**Cause:**  
The output subfolders for those samples were renamed, moved, or partially deleted.

**Fix:**  
The resume feature relies on presence of existing result directories (e.g., `seqsero2/`, `mlst/`, `cgmlst/`).  
Ensure these directories are intact.  
You can selectively force recomputation of a single sample by deleting its output directory and rerunning.

---

## 10. PDF report not generated
**Symptom:**  
The run completes but no PDF file is found.

**Cause:**  
- Missing or outdated ReportLab installation.  
- Output directory permissions issue.

**Fix:**  
- Ensure ReportLab is installed in the main environment:
  ```bash
  mamba install -n bactipipe reportlab
  ```
- Check that the directory is writable:
  ```bash
  ls -ld bactipipe_relate_output
  ```

---

## 11. Common best practices
- Use clean filenames: avoid spaces, parentheses, or non-ASCII characters.  
- Run the pipeline from a writable local drive (not a network-mounted volume).  
- Keep a stable conda environment — don’t mix tool versions mid-project.  
- Back up the `Typing_<RUN_NAME>` folder after every successful run.  
