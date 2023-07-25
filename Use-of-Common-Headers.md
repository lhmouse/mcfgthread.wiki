There are three types of common headers:

### fwd.h

The _forward declarations_ header

* brings <u>simple</u> standard types, such as `size_t` and `int32_t`, by including \<stddef.h\> and \<stdint.h\>, respectively.
* declares inline functions and macros that are utilized by other <u>headers</u>, such as `max()`.
* should be included as the <u>first</u> header by other <u>headers</u>.
* provides forward declarations for everything from <u>the same</u> project.

### utils.h

The _general utilities_ header

* brings <u>complex</u> standard types, such as `std::ostream`, by including <ostream>.
* declares functions that are commonly used by other <u>source files</u>.
* <u>shall not</u> be included by other <u>headers</u> from <u>the same</u> project.
* should be included as the <u>last</u> header by other <u>source files</u>.

### precompiled.h

The _pre-compiled_ header

* includes many potential dependencies, such as \<vector\> and \<algorithm\>.
* <u>shall not</u> be included by any <u>headers</u>.
* should be included as the <u>first</u> header by other <u>source files</u>.
