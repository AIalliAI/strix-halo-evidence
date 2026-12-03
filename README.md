# Strix Halo measurement captures

Session logs from one Minisforum MS-S1 MAX: AMD Ryzen AI Max+ 395, Radeon 8060S (gfx1151), 128 GB unified memory, Linux, llama.cpp on Vulkan (RADV).
Contributor reports from a single machine, not independently verified. Released under CC0 1.0 (see LICENSE).

| File | What it is | Changes from the original |
|---|---|---|
| `captures/batched-bench-width-20261006T020015Z.run.log` | Runner log: commands, build 11427 (commit c06f84160), timestamps, lowest available memory | `/home/<user>/` replaced by `~/`; nothing else |
| `captures/batched-bench-width-20261006T020015Z.summary.tsv` | Aggregate decode tokens/s at 1, 4, 8, 9, 12 and 16 sequences, 3 repeats, parsed from llama-batched-bench output | none |
| `captures/model-memory-20261126T2241Z.txt` | GTT and MemAvailable with each of four models loaded alone | none |

Not included: the raw stdout tables of llama-batched-bench, binary hashes and model file hashes. The memory log does not name its llama.cpp build; the project record gives 12156 (commit 45b6604b2).
Memory values are system counters read after load, not allocator peaks.
