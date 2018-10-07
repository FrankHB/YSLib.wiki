# Introduction

There are some issues related reported, or originally found and forwarded by author of this project. Some issues might block the project in some sense. To review them conveniently, reported issues are collect in this document.

Unless otherwise specified, notations are same to those in [StandardUsing](StandardUsing.en-US.md).

# List of reported issues

Issues not rejected or withdrawn are collected and listed here (revised b840[2018-10-07]).

## Specifications

Some issues are related to the to language or enviornment specifications.

The entries may duplicate with above.

### ISO/IEC 14882 (ISO/IEC JTC1 SC22/WG21 issue list)

* [CWG 1949](http://wg21.cmeerw.net/cwg/issue1949): “sequenced after” instead of “sequenced before” (resolved at [N4567](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4567.pdf), see [N4566](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4566.html))
	* Issue delegated in [GitHub issue 61](https://github.com/cplusplus/draft/issues/61).
* [LWG 2240](http://wg21.cmeerw.net/lwg/issue2240): Probable misuse of term "function scope" in [thread.condition] (resolved)
	* Original thread posted in [std-discussion](https://groups.google.com/a/isocpp.org/forum/#!topic/std-discussion/JpQVT-pwP9E).
	* Issue delegated in [GitHub issue 57](https://github.com/cplusplus/draft/issues/57).

## Implementations of standards or specifications

Some issues are related to the to implementations of language or enviornment specifications.

### GNU C++ ([Bugzilla](https://gcc.gnu.org/bugzilla/))

* [PR 53872](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=53872): [C++11] ADL bug in `std::thread` (RESOLVED FIXED 4.7.2)
* [PR 53873](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=53873): [C++11] strange error message for template overloading (RESOLVED DUPLICATE of [bug 53862](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=53862))
	* [PR 53862](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=53862)[4.6/4.7 regression] [C++11] sorry, unimplemented: use of 'type_pack_expansion' in template (RESOLVED FIXED 4.7.1)
* [PR 54216](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=54216): Missing diagnostic for ill-formed anonymous enum declarations (RESOLVED FIXED 4.9.0)
* [PR 55053](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=55053): `std::is_explicitly_convertible` should be removed (RESOLVED WORKSFORME 4.8.0)
* [PR 56699](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=56699): [4.8/4.9 regression] Failed for sizeof (non-static member) in lambda expression (RESOLVED FIXED mainline/4.8.1)
* [PR 57183](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=57183): [C++11] `auto` and -Wunused-variable (RESOLVED FIXED 4.8.1)
* [PR 57444](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=57444): [4.8/4.9 Regression] ICE in instantiate_type for invalid use of member with *using-declaration* (RESOLVED DUPLICATE of [bug 58457](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=58457))
	* [PR 58457](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=58457): [4.8/4.9 Regression] ICE when placement `new` operator is used with using keyword and custom constructor (RESOLVED FIXED 4.8.2/4.9.0)
* [PR 58395](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=58395): Undefined behavior vs. exception (RESOLVED WONTFIX)
* [PR 59682](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=59682): Invalid syntax accepted: new-placement without *expression-list* (RESOLVED FIXED 6.0)
* [PR 59931](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=59931): Wrong wording of diagnostic about imaginary "member function type"
* [PR 60709](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=60709): [C++11]ICE when using a *braced-init-list* as function argument to initialize a reference to array (RESOLVED FIXED 4.8.3)
* [PR 61019](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=61019): ICE: incomplete type of class template as *pseudo-destructor-name* (RESOLVED FIXED 6.0)
* [PR 63400](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=63400): [C++11]precision of `std::chrono::high_resolution_clock` (UNCONFIRMED)
* [PR 65343](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=65343): unexpected exception thrown during destruction of static object in debug mode
	* Since some version of Windows 10, the crash dialog would not show, made it less annoying.
* [PR 65748](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=65748): [C++11][C++14]Invalid copy elision on operand of *throw-exception* (RESOLVED DUPLICATE of [bug 57533](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=57533))
	* [PR 57533](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=57533): When throwing local variable, it's being move-constructed even if not going out of scope. (NEW)
	* This misfeature is carefully avoided in YSLib source.
* [PR 65890](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=65890): [C++03]sizeof(qualified-id) accepted when the operand denotes a non-static member (RESOLVED INVALID)
	* This does not effect YSLib since C++11 is the baseline.
* [PR 67238](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67238): [C++11][C++14]cc1plus crash for nested `decltype` expression in parameter pack in trailing return type when '-g' enabled (RESOLVED FIXED 6.0)
	* This was worked arounded in YSLib source, before 6.0 is actually depended on.
* [PR 67795](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67795): Wrong code generated for conditional expression with cast (NEW)
	* This still block some code.
* [PR 70480](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=70480): Reduce RTTI code bloat for specified types (UNCONFIRMED)
	* For DS platform, YSLib uses `ystdex::type_id` instead `typeid` to worked around.
* [PR 71444](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=71444): Error constants for MinGW-w64 (RESOLVED FIXED 5.5, 6.4 and 7.1)
	* This was worked around in YSLib source.
* [PR 86734](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=86734): [DR 2188] `reverse_iterator::operator->` does not support overloaded `operator&` (UNCONFIRMED)
	* See upstream [LWG 2188](https://wg21.cmeerw.net/lwg/issue2188).
	* This is conditionally avoided by replacement `ystdex::reverse_iterator`.

### LLVM/Clang ([Bugzilla](https://llvm.org/bugs/))

* [PR 25306](https://llvm.org/bugs/show_bug.cgi?id=25306): `__attribute__((returns_nonnull))` does not work for `std::add_pointer_t<T>` (NEW)
* [PR 27504](https://llvm.org/bugs/show_bug.cgi?id=27504): Inherited constructor with dependent base class introduced by a *typedef-name* may not work (NEW)
* [PR 27443](https://llvm.org/bugs/show_bug.cgi?id=27443): [CWG 734] Nonconforming aliasing of block scope objects (RESOLVED DUPLICATE of [bug 18538](https://llvm.org/bugs/show_bug.cgi?id=18538))
	* [PR 18538](https://llvm.org/bugs/show_bug.cgi?id=18538): non-conforming optimization -fmerge-all-constants is enabled by default

### Microsoft Visual C++ ([Microsoft Connect](https://connect.microsoft.com/))

* [issue 1641428](https://connect.microsoft.com/VisualStudio/feedback/details/1641428): Wrong Win32 error to `errno` mapping (ACTIVE)
	* YSLib code does not rely on Universal source, instead implements the functionality spearatedly, so it has no effect.
* [YSLib issue 33](https://bitbucket.org/FrankHB/yslib/issues/33/win32-microsoft-vc-2015-parsing-bug) -> [issue 2913382](https://connect.microsoft.com/VisualStudio/feedback/details/2913382): Parameter parsing bug (ACTIVE)
* [YSLib issue 34](https://bitbucket.org/FrankHB/yslib/issues/34/win32-std-unique_ptr-operator-not) -> [issue 2918170](https://connect.microsoft.com/VisualStudio/feedback/details/2918170): `std::unique_ptr::operator->` not conforming (FIXED accroding to [here](https://blogs.msdn.microsoft.com/vcblog/2016/10/11/c1417-features-and-stl-fixes-in-vs-15-preview-5/))

## Other projects

As complement, some issues are related to other tools used by the project or referenced in documentation of this project, which may loosely concern with issues listed above.

### DrMemory

* [issue 1826](https://github.com/DynamoRIO/drmemory/issues/1826): Crash in Win10 TH2 (Closed [FIXED](https://github.com/DynamoRIO/drmemory/commit/446007ec2c76fbab9220850b38aac48c538eee18))

### devkitPro

#### libfat

* [pull request 1](https://github.com/devkitPro/libfat/pull/1): Removed redundant check (Merged)
* [issue 2](https://github.com/devkitPro/libfat/issues/2): Wrong root sectors count determined for FAT12 and FAT16? (Open)
* [issue 3](https://github.com/devkitPro/libfat/issues/3): Redundant function calls (Open)
* [issue 4](https://github.com/devkitPro/libfat/issues/4): `_FAT_directory_entryFromPosition` issues (Open)
* [issue 5](https://github.com/devkitPro/libfat/issues/5): Redundant call of `_FAT_directory_getRootEntry` for "`/`" (Open)
* [issue 6](https://github.com/devkitPro/libfat/issues/6): `ENOTDIR` vs `ENOENT` for invalid path prefix (Open)
* [issue 7](https://github.com/devkitPro/libfat/issues/7): Pathname with or without trailing slashes for directories (Open)
* [issue 10](https://github.com/devkitPro/libfat/issues/10): Setting `errno` when removing a non-empty directory (Open)

#### libnds

* [issue 3](https://github.com/devkitPro/libnds/issues/3): Compiler warnings (Closed)
* [issue 4](https://github.com/devkitPro/libnds/issues/4): About `std::chrono` clocks (Closed)
* [pull request 30](https://github.com/devkitPro/libnds/pull/30): Removed redundant code. (Merged)
* [pull request 33](https://github.com/devkitPro/libnds/pull/33): Fixed redundant qualifier (Open)

#### newlib

* [issue 5](https://github.com/devkitPro/newlib/issues/5): Nonconforming return type of `ftell` (Closed FIXED)

### Klisp

* [issue 12](https://bitbucket.org/AndresNavarro/klisp/issues/12/a-problem-of-proper-tail-call): A problem of proper tail call (NEW)
 
# Resolved implementation issues

Some issues were tagged BLOCKED status previously. Issues known resolved and confirmed to work would be put in this chapter.

