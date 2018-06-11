# Benchmark Report for *ARCH2018_RE*

## Job Properties
* Time of benchmark: 11 Jun 2018 - 12:34
* Package commit: c8d260
* Julia commit: 0d7248
* Julia command flags: None
* Environment variables: None

## Results
Below is a table of this job's results, obtained by running the benchmarks.
The values listed in the `ID` column have the structure `[parent_group, child_group, ..., key]`, and can be used to
index into the BaseBenchmarks suite to retrieve the corresponding benchmarks.
The percentages accompanying time and memory values in the below table are noise tolerances. The "true"
time/memory value for a given benchmark is expected to fall within this percentage of the reported value.
An empty cell means that the value was zero.

| ID                                              | time            | GC time    | memory          | allocations |
|-------------------------------------------------|----------------:|-----------:|----------------:|------------:|
| `["Build", "(\"BLDC01-BDS01\", \"dense\")"]`    |    2.753 s (5%) | 467.099 ms |   2.02 GiB (1%) |    34402737 |
| `["Build", "(\"BLDC01-BDS01\", \"discrete\")"]` |    2.762 s (5%) | 479.084 ms |   2.02 GiB (1%) |    34401858 |
| `["Build", "(\"BLDF01-BDS01\", \"dense\")"]`    |    3.077 s (5%) | 478.353 ms |   2.13 GiB (1%) |    34604425 |
| `["Build", "(\"BLDF01-BDS01\", \"discrete\")"]` |    2.899 s (5%) | 455.184 ms |   2.04 GiB (1%) |    34445630 |
| `["ISS", "(\"ISS01\", \"dense\")"]`             |    4.287 s (5%) | 647.225 ms |   3.27 GiB (1%) |     4234515 |
| `["ISS", "(\"ISS01\", \"discrete\")"]`          | 752.517 ms (5%) | 202.906 ms | 477.13 MiB (1%) |      486894 |
| `["ISS", "(\"ISS02\", \"dense\")"]`             | 348.592 ms (5%) |  54.918 ms | 370.63 MiB (1%) |      309087 |
| `["ISS", "(\"ISS02\", \"discrete\")"]`          | 330.901 ms (5%) |  56.672 ms | 363.26 MiB (1%) |      302539 |
| `["ISS", "(\"ISU01\", \"dense\")"]`             |    1.758 s (5%) | 414.277 ms |   1.25 GiB (1%) |     3925932 |
| `["ISS", "(\"ISU01\", \"discrete\")"]`          |    2.122 s (5%) | 321.256 ms | 937.63 MiB (1%) |     7081012 |
| `["ISS", "(\"ISU02\", \"dense\")"]`             | 239.392 ms (5%) |  28.638 ms | 140.66 MiB (1%) |     1778342 |
| `["ISS", "(\"ISU02\", \"discrete\")"]`          | 220.297 ms (5%) |  27.588 ms | 134.37 MiB (1%) |     1790942 |

## Benchmark Group List
Here's a list of all the benchmark groups executed by this job:

- `["Build"]`
- `["ISS"]`

## Julia versioninfo
```
Julia Version 0.6.1
Commit 0d7248e (2017-10-24 22:15 UTC)
Platform Info:
  OS: macOS (x86_64-apple-darwin14.5.0)
  CPU: Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz
  WORD_SIZE: 64
  uname: Darwin 15.6.0 Darwin Kernel Version 15.6.0: Wed Nov  2 20:30:56 PDT 2016; root:xnu-3248.60.11.1.2~2/RELEASE_X86_64 x86_64 i386
Memory: 16.0 GB (145.9453125 MB free)
Uptime: 260961.0 sec
Load Avg:  3.24365234375  2.966796875  2.97998046875
Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz: 
       speed         user         nice          sys         idle          irq
#1  2200 MHz     115205 s          0 s      77879 s     663924 s          0 s
#2  2200 MHz      11916 s          0 s       7077 s     837847 s          0 s
#3  2200 MHz     108383 s          0 s      43406 s     705133 s          0 s
#4  2200 MHz      12204 s          0 s       7093 s     837519 s          0 s
#5  2200 MHz     108517 s          0 s      43436 s     704939 s          0 s
#6  2200 MHz      12235 s          0 s       7119 s     837439 s          0 s
#7  2200 MHz     108458 s          0 s      43391 s     705015 s          0 s
#8  2200 MHz      12215 s          0 s       7159 s     837400 s          0 s

  BLAS: libopenblas (USE64BITINT DYNAMIC_ARCH NO_AFFINITY Haswell)
  LAPACK: libopenblas64_
  LIBM: libopenlibm
  LLVM: libLLVM-3.9.1 (ORCJIT, haswell)
```