# BactiPipe Database Management

BactiPipe uses several external databases for genome assembly QA, species identifcation, genomic feature detection, typing, and related analyses.

This page explains how databases are organized, where they are stored, how they are installed, and how to check for updates using the built-in BactiPipe commands.

---

## Database Root Directory

All **CGE databases** (git-based databases maintained by the Center for Genomic Epidemiology) are stored under:

```
$BACTIPIPE_DB_DIR
```

### Default location

If not set manually, BactiPipe assigns:

```
$HOME/src/database/BactiPipe/
```

This path is created during installation and added to your shell initialization file (`.bashrc` or `.zshrc`).

---

## Database Structure

CGE databases (those maintained in Bitbucket repositories) are stored under the database root:

```
$BACTIPIPE_DB_DIR/
 ├── cgmlstfinder_db/
 ├── kmerfinder_db/
 ├── mlst_db/
 ├── serotypefinder_db/
 └── virulencefinder_db/
```

### Tool-managed databases (not inside `$BACTIPIPE_DB_DIR`)
Two tools manage their own databases internally inside their Conda environments:

| Tool | Environment | DB Location |
|------|-------------|-------------|
| **AMRFinderPlus** | `viramr` | `$CONDA_PREFIX/share/amrfinderplus/data/<version>/` |
| **ABRicate** | `genepid` | `$CONDA_PREFIX/db/` (or `$ABRICATE_DB` if set) |

These databases **are not placed under BACTIPIPE_DB_DIR**, because the tools maintain their own download/update logic.

---

## Supported Databases

| Key               | Directory / Source       | Type             | Description |
|------------------|---------------------------|------------------|-------------|
| `cgmlstfinder`   | `$BACTIPIPE_DB_DIR/cgmlstfinder_db` | git + installer | cgMLSTFinder typing DBs |
| `kmerfinder`     | `$BACTIPIPE_DB_DIR/kmerfinder_db`   | git + installer | KmerFinder DB (bacteria) |
| `mlst`           | `$BACTIPIPE_DB_DIR/mlst_db`         | git             | MLST profiles + alleles |
| `serotypefinder` | `$BACTIPIPE_DB_DIR/serotypefinder_db` | git           | SerotypeFinder DB |
| `virulencefinder`| `$BACTIPIPE_DB_DIR/virulencefinder_db` | git           | VirulenceFinder DB |
| `amrfinder`      | env: `viramr` | tool-managed | AMRFinderPlus AMR sequence/mutation DB |
| `abricate`       | env: `genepid` | tool-managed | ABRicate DBs (VFDB, CARD, etc.) |

---

## Listing Installed Databases

To see which databases are present, and where they are located:

```
bactipipe list-db
```

Example output:

```
Database root: /home/user/src/database/BactiPipe

Label               Key            Type            Status       Location
cgmlstfinder_db     cgmlstfinder   git+INSTALL.py  installed    /…/cgmlstfinder_db
kmerfinder_db       kmerfinder     git+INSTALL.sh  installed    /…/kmerfinder_db
mlst_db             mlst           git-only        installed    /…/mlst_db
serotypefinder_db   serotypefinder git-only        missing      /…/serotypefinder_db
virulencefinder_db  virulencefinder git-only       installed    /…/virulencefinder_db
amrfinder           amrfinder      tool-managed    installed    /…/envs/viramr/share/amrfinderplus/…
abricate            abricate       tool-managed    installed    (inside genepid environment)
```

### ABRicate database list

If ABRicate is installed, `list-db` also prints:

```
ABRicate databases (env: genepid):
  DATABASE        SEQUENCES   TYPE   DATE
  plasmidfinder        460     nucl   2025-Jan-14
  vfdb                2597     nucl   2025-Jan-14
  ncbi                5386     nucl   2025-Jan-14
  …
```

---

## Installing or Updating Databases

To install or update a specific set of databases:

```
bactipipe update-db virulencefinder,amrfinder,kmerfinder
```

To install/update **all** supported databases:

```
bactipipe update-db all
```

### CGE databases (git)

Installed by cloning/updating a Bitbucket repository.

#### cgmlstfinder_db

```
git clone https://bitbucket.org/genomicepidemiology/cgmlstfinder_db.git
cd cgmlstfinder_db
conda run -n genepid python INSTALL.py
```

#### kmerfinder_db

```
git clone https://bitbucket.org/genomicepidemiology/kmerfinder_db.git
cd kmerfinder_db
bash INSTALL.sh <db_dir> bacteria latest
```

#### mlst_db, serotypefinder_db, virulencefinder_db

```
git clone <respective Bitbucket repository>
```

### AMRFinderPlus database (tool-managed)

```
conda run -n viramr amrfinder -u
```

### ABRicate databases (tool-managed)

```
conda run -n genepid abricate --setupdb
```

---

## Checking for Updates Without Installing

```
bactipipe check-updates
```

This checks:

### 1. **Conda environment updates**  
(using `conda search --outdated`)

### 2. **Git-based databases**  
- Compares local HEAD vs upstream HEAD  
- Reports “update available” if remote is newer  

### 3. **AMRFinderPlus database**  
BactiPipe uses:

```
amrfinder --database_version
```

to display:

```
Database version: YYYY-MM-DD.X
Database directory: ...
```

⚠️ AMRFinder does **not** provide a “check online without updating” mode.  
Therefore, `check-updates` reports the installed version and instructs:

> “Run `bactipipe update-db amrfinder` to refresh.”

### 4. **ABRicate databases**  
BactiPipe parses the **DATE** column of `abricate --list`.

A DB is considered **stale** if older than **6 months**.

Example output:

```
abricate          3/7 DBs older than 6 months (oldest: 2024-01-10)
amrfinder         installed DB version 2025-07-16.1 (not checked against NCBI)
```

---

## DB Version Freshness Policies

### CGE git DBs  
Up-to-date if local commit matches upstream.

### ABRicate DBs  
Fresh if updated within ~6 months.

### AMRFinder DB  
Version is the directory name inside:

```
$CONDA_PREFIX/share/amrfinderplus/data/<version>/
```

No official API exists to determine the newest version without calling `amrfinder -u`.

---

## Customizing Database Locations

You may set a custom root directory *before installation*:

```
export BACTIPIPE_DB_DIR=/mnt/data/BactiPipeDB
bash setup.sh
```

or afterward:

```
echo 'export BACTIPIPE_DB_DIR=/mnt/data/BactiPipeDB' >> ~/.bashrc
source ~/.bashrc
```

AMRFinder and ABRicate DBs remain inside their respective Conda environments.

---

## Summary

- CGE databases live under `$BACTIPIPE_DB_DIR` and are git-managed.  
- AMRFinder and ABRicate manage their own DBs inside Conda envs.  
- `list-db` displays all DBs, including ABRicate’s internal DB list.  
- `check-updates` safely reports:  
  - Conda environment upgrades  
  - Git DB updates  
  - Installed AMRFinder DB version  
  - ABRicate DB freshness  
- Updates are performed via:

```
bactipipe update-db <names>
```

---
