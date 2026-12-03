# Strix Halo measurement captures

Session logs from one Minisforum MS-S1 MAX: AMD Ryzen AI Max+ 395, Radeon 8060S (gfx1151), 128 GB unified memory, Linux, llama.cpp on Vulkan (RADV).
Contributor reports from a single machine, not independently verified. Released under CC0 1.0 (see LICENSE).

| File | What it is | Changes from the original |
|---|---|---|
| `captures/batched-bench-width-20261006T020015Z.run.log` | Runner log: commands, build 11427 (commit c06f84160), timestamps, lowest available memory | `/home/<user>/` replaced by `~/`; nothing else |
| `captures/batched-bench-width-20261006T020015Z.summary.tsv` | Aggregate decode tokens/s at 1, 4, 8, 9, 12 and 16 sequences, 3 repeats, parsed from llama-batched-bench output | none |
| `captures/batched-bench-width-20261006T020015Z.bb-{1,2,3}.out` | Raw llama-batched-bench stdout of the three repeats | none |
| `captures/batched-bench-width-hashes-20261203.txt` | SHA-256 of the binary, its libraries and both model shards, read after the run | written for publication |
| `captures/llama-bench-20261020/` | llama-bench CSV and stderr, build 11748 (3bb63cbcb): dense 27B, gpt-oss-120b, and `house` = Qwen3.6-35B-A3B UD-Q5_K_M; two runs each. The comparison runs on the older build and the draft-model runs of the same session are not included | `/home/<user>/` replaced by `~/` |
| `captures/model-memory-20261126T2241Z.txt` | GTT and MemAvailable with each of four models loaded alone | none |

Not included: allocated and reserved memory peaks, kernel and driver versions, and binary or model hashes for the llama-bench runs. The memory log does not name its llama.cpp build; the project record gives 12156 (commit 45b6604b2).
Memory values are system counters read after load, not allocator peaks.
