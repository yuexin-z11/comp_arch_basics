# Computer Architecture Basics

Computer architecture projects for ECE 6100, organized by the concepts they explore.

| Project | Topics | Current status |
| --- | --- | --- |
| [Instruction Trace Analysis](instruction-trace-analysis/) | Dynamic instruction mix, cycles per instruction (CPI), unique instruction addresses | Analysis implemented; saved benchmark results included |
| [Pipeline and Branch Prediction](pipeline-and-branch-prediction/) | Five-stage pipelines, data hazards, forwarding, superscalar width, branch prediction | Pipeline and branch prediction implemented; all ten supplied reference cases pass |
| [Out-of-Order Pipeline Simulator](out-of-order-pipeline/) | Register renaming, reorder buffer, in-order and out-of-order scheduling, in-order commit | One- and two-wide pipelines implemented; all 16 supplied reference cases pass |
| [CMP Memory System Simulator](cmp-memory-system/) | Set-associative caches, LRU/random replacement, multi-level hierarchy, DRAM row buffers and page policies, shared-cache way partitioning | All eight supplied reference cases pass; dynamic partitioning results are documented in [DWP_report.txt](cmp-memory-system/DWP_report.txt) |

Each project includes its C++ source, compressed input traces, scripts, and a README with build and run instructions. The pipeline projects also include supplied reference outputs. Original course labels in scripts and result files are retained so the supplied tooling continues to work.

## Getting started

Use Linux or WSL with a C++11-capable `g++`, GNU Make, `gzip`/`gunzip`, and Bash. Clone the repository and follow a project README:

```bash
git clone https://github.com/yuexin-z11/comp_arch_basics.git
cd comp_arch_basics
make -C instruction-trace-analysis/src
./instruction-trace-analysis/src/sim instruction-trace-analysis/traces/libq.otr.gz
```

Compiled simulators and object files are excluded from version control. The original course framework, traces, and reference material are preserved alongside the implementation. The instruction trace analysis matches all four saved benchmark results, the branch-prediction simulator matches all ten supplied reference cases, and the out-of-order simulator matches all 16 supplied reference cases.
