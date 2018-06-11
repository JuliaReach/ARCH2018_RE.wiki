# Benchmark Report for *ARCH2018_RE*

## Job Properties
* Time of benchmark: 11 Jun 2018 - 11:46
* Package commit: dirty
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
| `["Build", "(\"BLDC01-BDS01\", \"dense\")"]`    |    2.809 s (5%) | 428.111 ms |   2.02 GiB (1%) |    34402737 |
| `["Build", "(\"BLDC01-BDS01\", \"discrete\")"]` |    2.789 s (5%) | 428.741 ms |   2.02 GiB (1%) |    34401857 |
| `["Build", "(\"BLDF01-BDS01\", \"dense\")"]`    |    9.311 s (5%) | 469.673 ms |   2.24 GiB (1%) |    36855488 |
| `["Build", "(\"BLDF01-BDS01\", \"discrete\")"]` |    2.814 s (5%) | 402.589 ms |   2.04 GiB (1%) |    34445560 |
| `["ISS", "(\"ISS01\", \"dense\")"]`             |    4.878 s (5%) | 651.076 ms |   3.27 GiB (1%) |     4234602 |
| `["ISS", "(\"ISS01\", \"discrete\")"]`          | 746.079 ms (5%) | 183.755 ms | 477.13 MiB (1%) |      486954 |
| `["ISS", "(\"ISS02\", \"dense\")"]`             | 346.956 ms (5%) |  47.044 ms | 370.63 MiB (1%) |      309127 |
| `["ISS", "(\"ISS02\", \"discrete\")"]`          | 322.184 ms (5%) |  44.045 ms | 363.26 MiB (1%) |      302539 |
| `["ISS", "(\"ISU01\", \"dense\")"]`             |    1.785 s (5%) | 416.753 ms |   1.25 GiB (1%) |     3925972 |
| `["ISS", "(\"ISU01\", \"discrete\")"]`          |    2.148 s (5%) | 327.047 ms | 937.64 MiB (1%) |     7081072 |
| `["ISS", "(\"ISU02\", \"dense\")"]`             | 235.238 ms (5%) |  28.218 ms | 140.67 MiB (1%) |     1778382 |
| `["ISS", "(\"ISU02\", \"discrete\")"]`          | 225.482 ms (5%) |  28.303 ms | 134.37 MiB (1%) |     1790942 |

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
Memory: 16.0 GB (40.47265625 MB free)
Uptime: 258072.0 sec
Load Avg:  3.4384765625  3.26708984375  3.1005859375
Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz: 
       speed         user         nice          sys         idle          irq
#1  2200 MHz     108769 s          0 s      75044 s     644300 s          0 s
#2  2200 MHz      11270 s          0 s       6679 s     809996 s          0 s
#3  2200 MHz     102095 s          0 s      41552 s     684381 s          0 s
#4  2200 MHz      11542 s          0 s       6694 s     809684 s          0 s
#5  2200 MHz     102241 s          0 s      41589 s     684168 s          0 s
#6  2200 MHz      11573 s          0 s       6724 s     809600 s          0 s
#7  2200 MHz     102157 s          0 s      41531 s     684281 s          0 s
#8  2200 MHz      11550 s          0 s       6755 s     809575 s          0 s

  BLAS: libopenblas (USE64BITINT DYNAMIC_ARCH NO_AFFINITY Haswell)
  LAPACK: libopenblas64_
  LIBM: libopenlibm
  LLVM: libLLVM-3.9.1 (ORCJIT, haswell)
```