
# A Systematic Investigation of Stack Unwinding Mitigation Strategies for eBPF-Based Telemetry Under `-fomit-frame-pointer` Optimization

[![PRISMA 2020](https://img.shields.io/badge/PRISMA-2020%20Compliant-blue.svg)](https://www.prisma-statement.org/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Archived Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24235281-blue)](https://doi.org/10.5281/zenodo.24235281)

This repository contains the complete supplementary materials, search strings, screening protocols, and data extraction matrices for the systematic literature review titled **"A Systematic Investigation of Stack Unwinding Mitigation Strategies for eBPF-Based Telemetry Under `-fomit-frame-pointer` Optimization"**. 

---

##  Repository Overview

Extended Berkeley Packet Filter (eBPF) telemetry pipelines rely heavily on accurate call-chain reconstruction. However, aggressive compiler optimizations—specifically `-fomit-frame-pointer`—sever traditional frame-pointer chains, leading to truncated stack traces and degraded telemetry in production environments.
This repository provides a reproducible artifact package adhering to PRISMA 2020 guidelines, evaluating stack unwinding and state-reconstruction mechanisms (including DWARF Call Frame Information [CFI] tables, Object, Register, and Call [ORC] unwinders, compact metadata structures, and out-of-band asynchronous unwinding architectures) across literature published between January 2019 and October 2026.

---

##  Directory Structure

```text
├── README.md                  # Repository landing page and documentation
├── PRISMA/                    # PRISMA protocol and screening flow data
│   ├── protocol.md            # Archival review protocol
│   └── prisma_flow.csv        # PRISMA 2020 screening and inclusion counts
├── search-logs/               # Database queries and raw result counts
│   ├── ieee_xplore.txt        # Search string and export log for IEEE Xplore
│   ├── acm_dl.txt             # Search string and export log for ACM Digital Library
│   ├── usenix.txt             # Search string and export log for USENIX proceedings
│   ├── scopus.txt             # Search string and export log for Scopus
│   └── wos.txt                # Search string and export log for Web of Science
├── extraction/                # Data extraction and quality appraisal matrices
│   ├── primary_studies.csv    # Extracted metadata for primary studies (n1 = 10)
│   ├── supporting_sources.csv # Metadata for supporting/contextual sources (n2 = 28)
│   └── quality_appraisal.csv  # Risk of bias and methodological rigor assessments
├── scripts/                   # Analysis and automation utilities
│   └── prisma_metrics.py      # Script for aggregating search screening totals
└── LICENSE                    # Open-source licensing terms

```

---

## PRISMA Search & Screening Methodology

The review executed a systematic search across five primary digital libraries (`IEEE Xplore`, `ACM Digital Library`, `USENIX Association`, `Scopus`, and `Web of Science`), yielding an initial pool of $520$ raw records ($142$ from IEEE Xplore, $118$ from ACM Digital Library, $95$ from USENIX Association, $90$ from Scopus, and $75$ from Web of Science). After removing $114$ duplicate records, $406$ unique records underwent title and abstract screening ($315$ excluded), leaving $91$ full-text articles assessed for eligibility. At the full-text stage, $53$ records were excluded ($20$ for lacking quantitative metrics for eBPF overhead, $18$ for absence of `-fomit-frame-pointer` analysis, and $15$ for non-archival/grey literature lacking direct relevance).
This screening process yields $n_1 = 10$ primary peer-reviewed archival studies included in the PRISMA synthesis (Part I of Table 1), alongside $n_2 = 28$ supporting architectural references, preprints, theses, and technical documentation cataloged separately in Part II of Table 1 for architectural and background context, for a total of $N = 38$ cataloged sources.

### Master Search Query String

```text
Query = ("eBPF" OR "Extended Berkeley Packet Filter" OR "kernel telemetry") 
        AND ("stack unwinding" OR "stack walking" OR "call stack reconstruction") 
        AND ("DWARF" OR "ORC unwinder" OR "debug metadata") 
        AND ("-fomit-frame-pointer" OR "compiler optimization" OR "stripped binaries")

```

---

##  Replication & Setup Instructions

To inspect data extraction spreadsheets or run verification scripts locally:

1. **Clone the Repository:**
```bash
git clone https://github.com/ParhamShabani/eBPF-Stack-Unwinding-Systematic-Review.git
cd repository-name

```


2. **Explore Extraction Data:**
The primary study extraction matrix is available in CSV format under `extraction/primary_studies.csv`. You can open this file using standard spreadsheet software (LibreOffice Calc, Microsoft Excel) or inspect it programmatically using Python:
```python
import pandas as pd

df = pd.read_csv("extraction/primary_studies.csv")
print(df.head())

```


3. **Verify Search Metrics:**
To verify PRISMA screening totals and generate summary metrics:
```bash
python3 scripts/prisma_metrics.py

```



---

##  Citation

If you reference this dataset, protocol, or review findings in your research, please cite the paper as follows:

```bibtex
@article{Shabani2026,
  author    = {P. Shabani},
  title     = {A Systematic Investigation of Stack Unwinding Mitigation Strategies for eBPF-Based Telemetry Under \texttt{-fomit-frame-pointer} Optimization},
  journal   = {IEEE Access},
  year      = {2026},
  pages     = {1--16},
  doi       = {10.1109/ACCESS.2026.XXXXXXX}
}

```

---

##  License

This repository is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

```

```
