# 🧬 Welcome to the BactiPipe Wiki  

**BactiPipe** was developed and is actively used by the **NGS section of the Penn State Animal Diagnostic Laboratory** to bring **consistency** to the analysis of bacterial whole-genome sequencing (WGS) data.  

In diagnostic laboratories, multiple tools and parameters are available for genomic data analysis, but this flexibility often leads to variability in results from run to run. Such variability undermines one of the most critical aspects of quality control in a diagnostic setting: **reproducibility and standardization**.  

BactiPipe addresses this challenge by wrapping together the core tools used in our laboratory with carefully chosen and fixed parameters, ensuring consistent analysis across all sequencing runs.  

---

## 🔄 Workflow Overview  

The pipeline provides **end-to-end quality control and genome assembly workflows** for both **Illumina** and **Oxford Nanopore** sequencing data:  
```mermaid
graph TD
  A(Raw Reads - Illumina and Nanopore)
  B(Quality Control)
  C(Genome Assembly)
  Q(Coverage depth)
  D(Genome Quality Assessment)
    E(Organism Identification)
    F(CheckM Completeness)
    G(CheckM Contamination)

  R(Reports and Summaries)

  A --> B
  B --> C
  B --> R
  C --> Q
  B --> Q  
  C --> D
  D --> E
  D --> F
  D --> G
  E --> R
  F --> R
  G --> R
  Q --> R
  


```
---

## 📂 Quick Links  

- 🚀 [**Getting Started**](./Getting-Started)  
- 🧪 [**Pipeline Workflows**](./Pipeline-Workflows)  
- 📊 [**Database Management**](./Database-Management)  
- ❓ [**FAQ / Troubleshooting**](./FAQ--Troubleshooting)  

---

👉 From here, new users should begin with **[Getting Started](./Getting-Started)** to install the pipeline and run their first analysis.  