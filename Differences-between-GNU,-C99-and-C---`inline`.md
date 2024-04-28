|#   |`inline` type                                             |Out-of-line definition disposition  |Out-of-line definition linkage  |
|:---|:---------------------------------------------------------|:-----------------------------------|:-------------------------------|
|1.1 |C plain GNU `inline` [1]                                  |Always emitted                      |External                        |
|1.2 |GNU `static inline`                                       |Emitted only when inlining fails    |Internal, optional              |
|1.3 |C GNU `extern inline` [1]<br/>C++ plain GNU `inline` [3]  |Never emitted                       |N/A                             |
|2.1 |C99 plain `inline` [2]                                    |Never emitted                       |N/A                             |
|2.2 |C99 `static inline`                                       |Emitted only when inlining fails    |Internal, optional              |
|2.3 |C99 `extern inline` [2]                                   |Always emitted                      |External                        |
|3.1 |C++ plain `inline` [3]                                    |Emitted only when inlining fails    |External, optional, vague [4]   |
|3.2 |C++ `static inline`                                       |Emitted only when inlining fails    |Internal, optional              |
|3.3 |C++ `extern inline` [3]                                   |Emitted only when inlining fails    |External, optional, vague [4]   |

[1] In GNU C, `extern inline` applies only if _every declaration_ has an explicit `extern`.  
[2] In C99, `extern inline` applies if _any declaration_ has an explicit `extern` or has no `inline`.  
[3] In C++ `extern` is implied if `static` is not specified, except for member functions, apparently.  
[4] These may be emitted as `.weak` symbols on Linux and in `.linkonce` sections on Windows.  
