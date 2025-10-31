|#   |`inline` type                          |Out-of-line definition existence  |Out-of-line definition linkage   |
|:---|:--------------------------------------|:---------------------------------|:--------------------------------|
|1.1 |Plain GNU `inline` <sup>[1]</sup>      |Always                            |External <sup>[5]</sup>          |
|1.2 |GNU `static inline`                    |Only when inlining fails          |Internal                         |
|1.3 |GNU `extern inline` <sup>[1]</sup>     |Never                             |-                                |
|2.1 |Plain C99 `inline` <sup>[2]</sup>      |Never                             |-                                |
|2.2 |C99 `static inline`                    |Only when inlining fails          |Internal                         |
|2.3 |C99 `extern inline` <sup>[2]</sup>     |Always                            |External <sup>[5]</sup>          |
|3.1 |Plain C++ `inline` <sup>[3]</sup>      |Only when inlining fails          |External, vague <sup>[4]</sup>   |
|3.2 |C++ `static inline`                    |Only when inlining fails          |Internal                         |
|3.3 |C++ `extern inline` <sup>[3]</sup>     |Only when inlining fails          |External, vague <sup>[4]</sup>   |

<sup>[1]</sup> In GNU C, `extern inline` applies only if _every declaration_ has an explicit `extern`.  
<sup>[2]</sup> In C99, `extern inline` applies if _any declaration_ has an explicit `extern` or has no `inline`.  
<sup>[3]</sup> In C++ `extern` is implied if `static` is not specified, except for member functions, apparently.  
<sup>[4]</sup> These may be emitted as `.weak` symbols on Linux and in `.linkonce` sections on Windows.  
<sup>[5]</sup> Multiple external non-vague definitions of the same function may cause linker errors.  
