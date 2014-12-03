### phpseclib 1.0

Version 1.0 is a long term support (LTS) release providing PHP4 compatibility.

### phpseclib 2.0

Version 2.0 is a major release providing meta features such as PSR-4 autoloading and other infrastructure improvements.

* Minimum PHP Version 5.3.2
* PSR-4 Autoloading with namespace rooted at `\phpseclib\`
 * Removal of PHP4 constructors ✓
 * Removal of manual includes
* One Class per File ✓
* Refactoring of function files into classes ✓
* Use of class constants for actual constants (rather than defined constants)
* Side-effect free class files
* Removal of full license text from source code files ✓
* Removal of the `phpseclib_resolve_include_path` function (wrapping `stream_resolve_include_path`) ✓

### phpseclib 3.0

* Removal of defined constants with variable values
* Exceptions
* phpseclib.phar

### phpseclib 4.0

* Component-based Architecture
* Multiple composer packages (e.g. BigInteger)