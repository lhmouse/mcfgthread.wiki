|#   |`inline` type                                            |Out-of-line definition disposition  |Out-of-line definition linkage  |
|:---|:--------------------------------------------------------|:-----------------------------------|:-------------------------------|
|1.1 |GNU C plain `inline` [1]                                 |Not emitted                         |N/A                             |
|1.2 |GNU `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|1.3 |GNU C `extern inline` [1]<br/>GNU C++ plain `inline` [4] |Not emitted                         |N/A                             |
|2.1 |C99 plain `inline` [1]                                   |Not emitted                         |N/A                             |
|2.2 |C99 `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|2.3 |C99 `extern inline` [1]                                  |Always emitted                      |External, strong                |
|3.1 |C++ plain `inline` [1] [4]                               |Emitted only when inlining fails    |External, weak [2] [3]          |
|3.2 |C++ `static inline`                                      |Emitted only when inlining fails    |Internal                        |
|3.3 |C++ `extern inline` [1]                                  |Emitted only when inlining fails    |External, weak [2] [3]          |

[1] If a function is declared the first time with `inline` and a second time with `extern`, then it is considered `extern inline`.  
[2] On Windows `.weak` symbols may be emitted as `.linkonce` sections instead.  
[3] If all invocations to a `inline` function have been inlined, then there may be no out-of-line definition at all.  
[4] In C++ `extern` is implied unless `static` is given, except for member functions, apparently.  
