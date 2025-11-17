# Bactipipe Trait Detection Analysis - Troubleshooting Notes

This section outlines common issues that may interrupt or affect the analysis and provides recommended solutions.

### 1. Missing Executables or Databases
- **Symptom:** The run terminates early with a message such as  
  `Error: amrfinder not found` or `VirulenceFinder database does not exist`.  
- **Cause:** The required executable or database is not installed or not visible to the active environment.  
- **Fix:**
  - Verify that `amrfinder`, `virulencefinder`, and `abricate` are installed in their respective conda environments (`viramr` and `abricate`).  
  - Activate the correct environment manually and run `which amrfinder` or `abricate --version` to confirm availability.  
  - Ensure that the database directory provided via `--db-dir` (or `$BACTIPIPE_DB_DIR`) contains all required subfolders (`virulencefinder_db`, `vfdb`, `ecoli_vf`, etc.).  
  - Run `abricate --setupdb` inside the abricate environment if the database folders are missing.

---

### 2. “Database directory does not exist” Error
- **Symptom:** Log entry similar to  
  `Input Error: The specified database directory does not exist!`  
- **Cause:** The path passed to `virulencefinder` using the `-p` argument is incorrect, or `$BACTIPIPE_DB_DIR` was not exported.  
- **Fix:**

  - Verify that the databases are installed:
    ```bash
    bactipipe list-db
    ```
  - Confirm that the `$HOME/src/database/BactiPipe/` or configured database directory contains the expected subfolders (e.g., `virulencefinder_db`).
  - Verify the value of `$BACTIPIPE_DB_DIR` using:
    ```bash
    echo $BACTIPIPE_DB_DIR
    ```
  - Check that `<db_root>/virulencefinder_db/VERSION` exists.  
  - If using `--db-dir`, ensure it points to the parent directory that contains all databases (not directly to `virulencefinder_db`).

---

### 3. FASTA Files Not Found
- **Symptom:** Warning in log such as  
  `FASTA file for isolate P2540308-4 not found, skipping sample.`  
- **Cause:** The isolate name in the sample sheet does not exactly match the FASTA basename.  
- **Fix:**
  - Confirm that each isolate in column 1 of the sample sheet has a corresponding file named `<isolate>.fasta` in `--genomes_dir`.  
  - Check for trailing spaces or case mismatches (e.g., `.Fasta` vs `.fasta`).

---

### 4. No AMR or Virulence Genes Detected
- **Symptom:** The report states  
  `No AMR determinants detected across samples` or  
  `No virulence factors detected across samples`.  
- **Possible Causes and Fixes:**
  - **Low thresholds:** Try lowering `--min_identity` or `--min_coverage`.  
  - **Incompatible organism:** Ensure the correct `--organism` argument is specified.  
  - **Improper assembly:** Re-run QC and confirm assemblies are not fragmented or contaminated.  
  - **Incorrect map file:** For *Escherichia*, ensure the correct virulence map (`dx_vf_category_map.tsv` or `all_vf_category_map.tsv`) is being used.

---

### 5. Incorrect or Missing Versions in Report
- **Symptom:** The header lists `virulencefinder.py [-h]` or database versions are blank.  
- **Cause:** Version collection failed because the tool or DB was not accessible in its environment.  
- **Fix:**
  - Activate the environment manually and run:
    - `amrfinder -V`
    - `abricate --list`
    - `cat <db_root>/virulencefinder_db/VERSION`
  - Verify all paths and permissions are correct.
  - Re-run the pipeline after confirming tool accessibility.

---

### 6. VirulenceFinder Fails to Run but ABRicate Succeeds
- **Symptom:** Only ABRicate results appear in `raw/`, no `virulencefinder` output.  
- **Cause:** The virulencefinder script cannot locate the correct database or input path.  
- **Fix:**
  - Ensure `virulencefinder.py` is installed in the `viramr` environment.  
  - Check that the `--db-dir` path contains the `virulencefinder_db` folder and that it includes the `VERSION` file.  
  - Reinstall VirulenceFinder package if missing.

---

### 7. Incorrect Assignment of Samples in the Report
- **Symptom:** PDF columns do not match sample names or some columns are empty.  
- **Cause:** The sample names in column 2 of the sample sheet do not match the isolate IDs.  
- **Fix:**
  - Review the sample sheet and ensure the first column matches the FASTA file names exactly.  
  - Column 2 defines display names in the report; it can differ but must not be blank.

---

### 8. General Tips
- Check `logs/<sample>.log` for detailed messages on per-sample execution.  
- Use `--resume` to rerun only failed or missing samples without reprocessing the entire run.  
- Always review `versions.json` to confirm the correct databases and tool versions were used.
