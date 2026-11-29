# Systematic Review Protocol: Stack Unwinding Mitigations for eBPF-Based Telemetry Under `-fomit-frame-pointer` Optimization

## 1. Background and Rationale
Extended Berkeley Packet Filter (eBPF) technology is foundational for non-invasive cloud-native kernel telemetry and runtime security enforcement. However, aggressive compiler optimizations—specifically `-fomit-frame-pointer`—sever traditional frame-pointer chains across architectures such as x86_64 (%rbp) and AArch64 (x29), leading to truncated stack traces, degraded telemetry, and operational blind spots in production environments. Following PRISMA 2020 guidelines, this protocol documents the systematic review methodology and search strategy for evaluating stack unwinding and state-reconstruction mitigation strategies across literature published between January 2019 and October 2026.

## 2. Research Questions
- **RQ₁ (Taxonomy and Classification):** What are the prevailing structural paradigms, metadata representation schemes, and architectural workflows utilized to reconstruct call chains in the absence of frame pointers, and how are existing mitigation mechanisms systematically categorized across primary literature?
- **RQ₂ (Performance Benchmark):** What are the quantitative performance benchmarks—including execution latency overhead, CPU utilization inflation, memory footprint, and in-kernel verifier compliance—achieved across baseline state-reconstruction approaches?
- **RQ₃ (Challenges and Bottlenecks):** What are the primary methodological, architectural, and data-level bottlenecks—such as stripped binaries, JIT-compiled runtimes, and ring-buffer congestion under high-frequency workloads—identified across reviewed studies?
- **RQ₄ (Future Directions):** What open research directions, hardware-assisted primitives, and automated verification frameworks are required to advance the state of the art in cloud-native kernel telemetry?

## 3. Research Questions
- Temporal & Language Scope: Peer-reviewed English-language journal articles, conference papers, and workshop proceedings published between January 2019 and October 2026 (with foundational architectural references and technical documentation included where necessary for runtime and ABI context).
- PICOS & Boundaries: Focuses on software-based stack unwinding and state-reconstruction mechanisms (DWARF Call Frame Information [CFI] tables, Object, Register, and Call [ORC] unwinders, compact metadata tables, and out-of-band asynchronous unwinding via bpf_ringbuf) interacting with eBPF telemetry on x86_64 and AArch64. Hardware-only tracing evaluated independently of software unwinding, non-stack compiler optimizations, and general OS debugging without eBPF are out of scope.
- Screening & Cataloged Corpus: Initial database retrieval yielded 520 raw records (IEEE Xplore: 142, ACM Digital Library: 118, USENIX Association: 95, Scopus: 90, Web of Science: 75). After removing 114 duplicates, 406 unique records were screened by title/abstract (315 excluded), 91 full-text articles were assessed for eligibility (53 excluded: 20 lacking quantitative eBPF overhead metrics, 18 lacking `-fomit-frame-pointer` analysis, and 15 non-archival/grey items lacking direct relevance), resulting in n₁ = 10 primary PRISMA-included peer-reviewed studies and n₂ = 28 supporting architectural references, preprints, theses, and technical documents cataloged separately for context (N = 38 total cataloged sources).

## 4. Information Sources and Search Strategy
Searches were conducted across five primary archival databases:
1. IEEE Xplore
2. ACM Digital Library
3. USENIX Association Proceedings
4. Scopus
5. Web of Science


### Master Search Query String
```text
Query = ("eBPF" OR "Extended Berkeley Packet Filter" OR "kernel telemetry") 
        AND ("stack unwinding" OR "stack walking" OR "call stack reconstruction") 
        AND ("DWARF" OR "ORC unwinder" OR "debug metadata") 
        AND ("-fomit-frame-pointer" OR "compiler optimization" OR "stripped binaries")
