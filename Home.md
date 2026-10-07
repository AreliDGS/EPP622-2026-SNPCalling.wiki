# EPP622-2026 / Test 2: Professional SNP Calling Pipeline

Welcome to the documentation repository for **Test 2**. This project implements a pipeline to identify and evaluate **5,000 engineered SNPs** in the *Saccharomyces cerevisiae* genome. ---

* **Student Name:** Areli Daniela Gonzalez Sandoval
* **Compute Server:** Linux cluster, UTK property. 
* **Repository URL:** [EPP622-2026-SNPCalling](https://github.com/AreliDGS/EPP622-2026-SNPCalling)

---

### Laboratory Notebook Index

The pipeline documentation is divided into independent modules, use the links below to navigate through each analysis phase:

#### Initial Phase and Workspace Setup
* [0. Environment Setup and Data Preparation](0.-Environment-Setup-and-Data-Preparation)
  * *Directory infrastructure, symbolic links to raw datasets, and environment verification.*

#### Quality Control and Read Preprocessing
* [1. Initial Quality Control (FastQC + MultiQC)](1.-Initial-Quality-Control-\(FastQC-+-MultiQC\))
  * *Baseline biometric assessment of raw samples A, B, C, and D.*
* [2. Read Trimming and Filtering (fastp)](2.-Read-Trimming-and-Filtering-\(fastp\))
  * *Adapter removal and manual overriding of the poly-G tail clipping mechanism.*

#### Alignment and Variant Calling
* [3. Alignment to Reference Genome (bwa-mem2)](3.-Alignment-to-Reference-Genome-\(bwa-mem2\))
  * *Mapping reads against the S. cerevisiae reference and depth metrics extraction via samtools.*
* [4. Raw Variant Calling (bcftools)](4.-Raw-Variant-Calling-\(bcftools\))
  * *Genotyping and initial identification of raw SNPs and Indels using mpileup.*
* [5. Stringent Variant Filtering (bcftools filter)](5.-Stringent-Variant-Filtering-\(bcftools-filter\))
  * *Comparative analysis between Gentle and Stringent filtration thresholds.*

#### Validation and Critical Assessment
* [6. Evaluation Against the Truth Set](6.-Evaluation-Against-the-Truth-Set)
  * *Performance benchmarking metrics: Precision, Recall, and F1-Score calculated via evaluate_snps_v4.py.*
* [7. Discussion, Analytical Questions, and AI Pipeline Audit](7.-Discussion,-Analytical-Questions,-and-AI-Pipeline-Audit)
  * *False positive/negative curation via genome browsers (IGV/JBrowse) and a critical review of the baseline AI model.*

---
## Paths for instructor review

The following path locations target the report files:

*   **Pre-trimming MultiQC Report:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/01_multiqc_raw_report.html`
*   **Post-trimming MultiQC Report:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/02_multiqc_trimmed_report.html`
*   **BWA-MEM2 Alignment MultiQC Report:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/03_multiqc_alignment_report.html`
*   **BCFtools Stats - RAW SNP Set:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/04_variant_calling/yeast_data.raw.stats.txt`
*   **BCFtools Stats - GENTLE Filtered Set:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/05_filtering/yeast_data.gentle.stats.txt`
*   **BCFtools Stats - STRINGENT Filtered Set:** `/nfs/home/agonza84/EPP622-2026-SNPCalling/results/05_filtering/yeast_data.stringent.stats.txt`

