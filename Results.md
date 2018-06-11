# Benchmark Report for *ARCH2018_RE*

## Job Properties
* Time of benchmark: 11 Jun 2018 - 17:0
* Package commit: bf7618
* Julia commit: d386e4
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
| `["Build", "(\"BLDC01-BDS01\", \"dense\")"]`    |    1.763 s (5%) | 347.395 ms |   2.02 GiB (1%) |    34402690 |
| `["Build", "(\"BLDC01-BDS01\", \"discrete\")"]` |    1.759 s (5%) | 354.506 ms |   2.02 GiB (1%) |    34401810 |
| `["Build", "(\"BLDF01-BDS01\", \"dense\")"]`    |    1.882 s (5%) | 358.780 ms |   2.13 GiB (1%) |    34604356 |
| `["Build", "(\"BLDF01-BDS01\", \"discrete\")"]` |    1.840 s (5%) | 349.073 ms |   2.04 GiB (1%) |    34445513 |
| `["ISS", "(\"ISS01\", \"dense\")"]`             |    2.818 s (5%) | 316.461 ms |   3.27 GiB (1%) |     4234507 |
| `["ISS", "(\"ISS01\", \"discrete\")"]`          | 399.634 ms (5%) |  31.493 ms | 477.13 MiB (1%) |      486954 |
| `["ISS", "(\"ISS02\", \"dense\")"]`             | 229.035 ms (5%) |  24.221 ms | 370.63 MiB (1%) |      309127 |
| `["ISS", "(\"ISS02\", \"discrete\")"]`          | 216.062 ms (5%) |  22.215 ms | 363.26 MiB (1%) |      302539 |
| `["ISS", "(\"ISU01\", \"dense\")"]`             |    1.165 s (5%) | 199.040 ms |   1.25 GiB (1%) |     3925924 |
| `["ISS", "(\"ISU01\", \"discrete\")"]`          |    1.349 s (5%) | 135.284 ms | 937.63 MiB (1%) |     7081071 |
| `["ISS", "(\"ISU02\", \"dense\")"]`             | 171.431 ms (5%) |  22.389 ms | 140.66 MiB (1%) |     1778382 |
| `["ISS", "(\"ISU02\", \"discrete\")"]`          | 155.972 ms (5%) |  21.379 ms | 134.37 MiB (1%) |     1790942 |

## Benchmark Group List
Here's a list of all the benchmark groups executed by this job:

- `["Build"]`
- `["ISS"]`

## Julia versioninfo
```
Julia Version 0.6.2
Commit d386e40 (2017-12-13 18:08 UTC)
Platform Info:
  OS: Linux (x86_64-redhat-linux)
  CPU: Intel(R) Core(TM) i5-7300HQ CPU @ 2.50GHz
  WORD_SIZE: 64
  uname: Linux 4.16.11-100.fc26.x86_64 #1 SMP Tue May 22 20:02:12 UTC 2018 x86_64 x86_64
Memory: 15.415504455566406 GB (10928.640625 MB free)
Uptime: 30893.0 sec
Load Avg:  2.32373046875  1.51904296875  1.03564453125
Intel(R) Core(TM) i5-7300HQ CPU @ 2.50GHz: 
       speed         user         nice          sys         idle          irq
#1  3380 MHz     610049 s        115 s      74533 s    1707467 s       5892 s
#2  3218 MHz     114033 s        164 s      56414 s     272856 s       5370 s
#3  3246 MHz     100973 s        123 s      38325 s     276916 s       4453 s
#4  3226 MHz     106703 s        289 s      37259 s     277770 s       3865 s

  BLAS: libopenblas (DYNAMIC_ARCH Haswell)
  LAPACK: libopenblasp.so.0
  LIBM: libopenlibm
  LLVM: libLLVM-3.9.1 (ORCJIT, broadwell)
```