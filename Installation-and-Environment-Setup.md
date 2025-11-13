# BactiPipe Installation and Environment Setup

This page describes the installation procedure for the **BactiPipe** software package and its supporting environments.  
BactiPipe uses separate **Conda environments** to isolate dependencies that are otherwise incompatible.  
Following these instructions ensures a reproducible installation and consistent tool versions across systems.

---

## Quick Installation

The installation is automated through the script:

```
bash setup.sh
```

This command performs the following actions:

1. **Checks for Anaconda or Miniconda** and installs it if not detected.  
2. **Ensures Mamba** (a faster Conda solver) is available.  
3. **Creates three environments** (`bactipipe`, `genepid`, `viramr`) using pre-defined `environment.yml` files.  
4. **Installs BactiPipe** in *editable mode* (`pip install -e .`) to allow direct use and development.  
5. **Installs BaseSpace CLI** for downloading Illumina sequencing data.  
6. **Downloads and installs cgMLSTFinder** from the Center for Genomic Epidemiology Bitbucket repository.  
7. **Verifies the installation** by checking the presence of key tools.

Example:
```bash
git clone https://github.com/ADL-genomics/BactiPipe.git
cd BactiPipe
bash setup.sh
```

Once complete, activate the main environment:
```bash
conda activate bactipipe
bactipipe --help
```

---

## Environments Overview

BactiPipe maintains three separate Conda environments to prevent dependency conflicts between unrelated tools.

| Environment | Purpose | Examples of Tools |
|:-------------|:---------|:------------------|
| **bactipipe** | Core pipeline, quality control, and assembly steps | `fastp`, `flye`, `spades`, `unicycler`, `checkm-genome` |
| **genepid** | Gene typing, MLST, and cgMLST analyses | `abricate`, `mlst-cge`, `seqsero2`, `cgMLST.py` |
| **viramr** | AMR and virulence detection tools | `amrfinderplus`, `resfinder`, `virulencefinder` |

Each environment is defined under the `envs/` directory.  
For example:
```
envs/
 ├── bactipipe.yml
 ├── genepid.yml
 └── viramr.yml
```

The environments can be recreated individually if needed:
```bash
mamba env create -f envs/bactipipe.yml
mamba env create -f envs/genepid.yml
mamba env create -f envs/viramr.yml
```

---

## cgMLSTFinder Installation

The **cgMLSTFinder** tool from the [Center for Genomic Epidemiology](https://bitbucket.org/genomicepidemiology/cgmlstfinder/src/master/)  
is installed automatically during setup. The installer:

1. Clones the repository under `third_party/cgmlstfinder`.  
2. Copies `cgMLST.py` to the `bin/` directory of the `genepid` environment.  
3. Ensures it is executable and callable from anywhere via:
   ```
   conda run -n genepid cgMLST.py -h
   ```

Dependencies (`ete3`, `tabulate`, `pyroprodigal`) are included in the `genepid` environment file.

---

## Update Command

BactiPipe includes a maintenance command for updating all environments and Python packages:

```
bactipipe update-packages
```

This performs:
- Conda or Mamba updates for all packages in each environment.
- Pip upgrades for Python packages installed via `pip`.
- Safe, in-place updates of the environments without reinstallation.

It can be run periodically to keep your installation current.

---

## Installation Logic

The installation is modular and reproducible:

1. **Environment creation**  
   Each environment file (`.yml`) defines exact versions for all tools to ensure consistency.

2. **Editable installation**  
   `pip install -e .` links the local source code to the Conda environment.  
   This allows developers to update BactiPipe without reinstalling it.

3. **Cross-environment invocation**  
   BactiPipe internally runs tools with:
   ```
   conda run -n <environment> <tool>
   ```
   This ensures each tool uses the correct environment without manual activation.

4. **Third-party tools**  
   Tools such as cgMLSTFinder are not available via Conda or PyPI,  
   so they are cloned directly from their official repositories during installation.

5. **Version verification**  
   At the end of installation, `setup.sh` runs checks for representative tools to confirm availability.

---

## Post-Installation Verification

After installation, verify the setup by running:

```bash
conda activate bactipipe
bactipipe --version
bactipipe detect --help
conda run -n genepid abricate --version
conda run -n viramr amrfinder -h
```

Expected output:
- BactiPipe displays its current version (`bactipipe 0.1.0`).  
- Each environment responds correctly to its representative tools.

---

## Troubleshooting

| Symptom | Likely Cause | Solution |
|:--|:--|:--|
| `fastp missing` in check output | `fastp -h` returns non-zero exit | Replaced with `--help` in script (fixed). |
| `cgMLST.py` not found | Repository not cloned or copy failed | Re-run `bash setup.sh` or clone manually under `third_party/`. |
| Conda not recognized | PATH not initialized | Run `source ~/.bashrc` and retry. |
| Tool conflict errors | Environment corrupted | Remove affected env (`conda env remove -n <name>`) and recreate. |

---

## Summary

BactiPipe uses a **multi-environment design** to maintain stability while supporting a wide range of bioinformatics tools.  
The entire setup process is automated through a single script (`setup.sh`) that handles environment creation, source linking, and tool verification.  
Once installed, the `bactipipe` command provides access to all submodules and can manage its environments via `conda run` internally.

---
