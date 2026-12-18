# Shane / holtwood

**Systems engineer working on AI infrastructure, GPU kernels, and performance-critical software.**

C++ · CUDA · Triton · Rust · HPC

I care about what happens after the benchmark: whether a performance claim survives a different shape, a different machine, and a clean rebuild.

> 做 AI Infra / HPC 系统，关心性能结论能否被复现。

**Open to:** AI Infra / HPC / performance engineering roles and technical collaboration.

[Website](https://imshane.site/projects) · [Systems](https://github.com/holtwood-systems) · [Arena](https://github.com/holtwood-arena) · [Forks](https://github.com/holtwood-forks) · [Genomics](https://github.com/holtwood-genomics) · [Email](mailto:jiashuai.shi@qq.com)

## Start here

Six accounts, five of them organizations. Each answers a different question:

| Account | Status | What it is |
| --- | --- | --- |
| [holtwood-systems](https://github.com/holtwood-systems) | active | Original AI Infra / HPC work: kernels, inference runtime, serving control plane, reproducible evidence |
| [holtwood-arena](https://github.com/holtwood-arena) | active | Competition and benchmark record, plus the public performance lab |
| [holtwood-forks](https://github.com/holtwood-forks) | reference | Upstream reading copies and local patch branches; not original work |
| [holtwood-projects](https://github.com/holtwood-projects) | maintenance | Earlier applications and tooling |
| [holtwood-genomics](https://github.com/holtwood-genomics) | maintenance | Prior mainline: FASTQ compression, alignment, bounded-memory pipelines |
| [holtwood](https://github.com/holtwood) | active | This profile, the repo map, dev environment, personal sites, and small personal products |

The curated entry point is [imshane.site/projects](https://imshane.site/projects). GitHub is the implementation layer, not the whole map.

## Selected work

| Project | What it is | Signal |
| --- | --- | --- |
| [paged-serving](https://github.com/holtwood-systems/paged-serving) | Rust LLM serving control plane: paged KV, continuous batching, OpenAI-compatible SSE, C ABI to a CUDA backend | control/data plane boundary |
| [tiny-llm](https://github.com/holtwood-systems/tiny-llm) | CUDA/C++ inference runtime: GGUF, W8A16, tokenizer, paged KV, CUDA Graphs | end-to-end runtime |
| [cuflash](https://github.com/holtwood-systems/cuflash) | FlashAttention from scratch in CUDA C++, including WMMA tensor cores and Split-KV | kernel depth |
| [trifuse](https://github.com/holtwood-systems/trifuse) | Fused Triton kernels registered through `torch.library` | kernel integration |
| [cuda-foundations](https://github.com/holtwood-systems/cuda-foundations) | A reproducible CUDA operator path from SGEMM to inference components | teaching by construction |
| [perf-race-lab](https://github.com/holtwood-arena/perf-race-lab) | Performance engineering lab; every number is bound to hardware and commit | measurement discipline |

Full map: [holtwood-systems/portfolio](https://github.com/holtwood-systems/portfolio).

## Competition work

I use competitions as a forcing function for measurement discipline. Current and archived work covers CANNJudge / Ascend, Kunpeng HPC, FlagOS, Muse Spark, and public performance benchmarks.

Public workspaces include [kunpeng-s2-conv](https://github.com/holtwood-arena/kunpeng-s2-conv), [kunpeng-s3-openfoam](https://github.com/holtwood-arena/kunpeng-s3-openfoam), and [perf-race-lab](https://github.com/holtwood-arena/perf-race-lab). Private competition workspaces stay private while their rules require it.

## Before systems

I came to AI infrastructure through genomics and real-time systems: BGI, Mindray, and ZEGO. That background is why I care about memory bounds, I/O behavior, and end-to-end latency, not just kernel microbenchmarks.

Older genomics and application work is intentionally archived under [holtwood-genomics](https://github.com/holtwood-genomics) and [holtwood-projects](https://github.com/holtwood-projects). The rules for what lives where are in [repo-registry/ARCHITECTURE.md](https://github.com/holtwood/repo-registry/blob/main/ARCHITECTURE.md).

## How I scope claims

- Local or CPU correctness is not device correctness.
- Device correctness is not platform acceptance.
- A benchmark is only useful with its hardware, shape, build, command, and variance record.
- If a claim does not survive a clean rebuild, it is not a result yet.

## Elsewhere

- Website: [imshane.site](https://imshane.site)
- GitHub: [@holtwood](https://github.com/holtwood)
- Email: [jiashuai.shi@qq.com](mailto:jiashuai.shi@qq.com)
