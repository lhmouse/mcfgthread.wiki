|#   |`inline` type                                            |Out-of-line definition disposition  |Out-of-line definition linkage  |
|:---|:--------------------------------------------------------|:-----------------------------------|:-------------------------------|
|1.1 |C plain GNU `inline` [1]                                 |Always emitted                      |External, strong                |
|1.2 |GNU `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|1.3 |C GNU `extern inline` [1]<br/>C++ plain GNU `inline` [3] |Never emitted                       |N/A                             |
|2.1 |C99 plain `inline` [2]                                   |Never emitted                       |N/A                             |
|2.2 |C99 `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|2.3 |C99 `extern inline` [2]                                  |Always emitted                      |External, strong                |
|3.1 |C++ plain `inline` [3]                                   |Emitted only when inlining fails    |External, weak [4] [5]          |
|3.2 |C++ `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|3.3 |C++ `extern inline` [3]                                  |Emitted only when inlining fails    |External, weak [4] [5]          |

[1] In GNU C, `extern inline` applies only if every declaration has an explicit `extern`.  
[2] In C99, plain `inline` applies only if no declaration has an explicit `extern`.  
[3] In C++ `extern` is implied unless `static` is given, except for member functions, apparently.  
[4] On Windows `.weak` symbols may be emitted as `.linkonce` sections instead.  
[5] If all invocations to an `inline` function have been inlined, then there may be no out-of-line definition at all.  
