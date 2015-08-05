# Introduction

This is the page specifying which subset of the standard features could be used in this project.

Unless otherwise specified, date is in UTC+8.

# Basic rules

**The Forwarding Compatibility Rule:** All language features not compatible with published/normative future versions of language specification are disallowed to use.

**The Baseline Implementation Rule:** Each feature being used shall have been implemented in general available version of at least 2 [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) implementations.

# General status

The default configuration, *baseline* , is specified here. The features introduced explicitly to clearify dependences on the language implementations are also listed in this and following sections.

Several C++0x features are used since 2011-05-03, build 206. These features are also in ISO C++11(ISO/IEC 14882:2011). Previously C++03 with TR1(ISO/IEC TR 19768:2007) was used. However, the codebase is still largely based on C++03(ISO/IEC 14882:2003).

## Baseline

C++11 is now default to conform.

As per the forwarding compatibility rule, all C++03 features conflicted with future versions of C++ (e.g. `export`) are forbidden.

TR1 features are avoided and substituted by their C++11 counterparts as possible.

### Exceptions

As complement of implementations, LibDefect in YBase might have implementation-specific contents. However, they are intended for only internal use and would still guarded by conditional inclusion. The public headers shall be able used directly with each implementations meets requirements specified here.

## Evolution

For compatibility, not all of the whole project use same set of rules. That is, YBase is more stable and conservative to utilize new C++ features.

### Longterm policy

* For `ydef.h`, only a subset of C++11 would be used.
* For YBase except `ydef.h` and LibDefect discussed above, library features beyond C++11 would be used only available.
* For other parts, C++ features would be used aggressively (but still restricted by the basic rules).

### Core language compatibility features

Some core language feature have be fallback in C++03 (e.g. `constexpr`) or library (e.g. `alignof`), mostly workaround in `ydef.h`, as well as some optional extensions (e.g. `__has_feature` and `__builtin_expect`) wrapped as implementation details.


### Library compatibility features
 
To reduce impact on user code to adopt new language standards, several post-C++03 library features are implementated in namespace `ystdex` (with inlined namespace if the features have been adopted by published standards), either by `using` declarations from namespace `std` iff. provided by the standard library, or being implemented from scratch when the features are not available from the standard library (not the library implementation, i.e. implementation-specific interface are still forbidden).

They are designed to be drop-in replacement of corresponding specific version of `std` interface, with exception of argument dependent lookup on namespace `std`. YBase user code can use `ystdex` instead of `std` counterparts to simplify migration.

## Reviewed

The following editor report has been fully reviewed (b593[2015-04-23]), which means all the resolutions in the paper are categorized in the following clauses:

* [N2370](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)

**NOTE** There might exist minor differences between editor's report and the paper in the list, e.g. [N3059](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3059.pdf) (rev 5.2) in [N3091](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3091.html) is (rev 5.1). For these cases, only the later revisions at the point of time are reviewed and probably would not be updated unless necessary.

## To be done

Reviewing of following defect reports are work in progress.

* [CWG446](http://wg21.cmeerw.net/cwg/issue446): Does an lvalue-to-rvalue conversion on the "`?`" operator produce a temporary?
* [CWG462](http://wg21.cmeerw.net/cwg/issue462): Lifetime of temporaries bound to comma expressions

Reviewing of following editor reports are work in progress.

* [N2008](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2008.html)
* [N2283](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
* [N2589](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2589.html)
* [N2799](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2799.html)
* [N3091](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3091.html)

# No actions

There are nothing to do of coding and further documentations for some resolutions.

## In baseline

These resolutions are already adopted in C++03 and still effective in later versions of the standard.

* [LWG61](http://wg21.cmeerw.net/cwg/issue61): Exception-handling policy for unformatted output
* [N1219](www.open-std.org/jtc1/sc22/wg21/docs/papers/2000/n1219.htm): PROPOSED RESOLUTION TO LIBRARY ISSUE 60
	* [LWG60](http://wg21.cmeerw.net/cwg/issue60): What is a formatted input function?

## Not related to user code

These post-C++03 draft resolutions would __never__ be depended on because they are only intended useful for language implementations and there shall be no compatibility problems for conforming code (revised b593[2015-04-23]):

* [N2194](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2194.pdf): `decltype` for the C++0x Standard Library

These post-C++03 draft resolutions are purely editorial or conceptional, so no actions could be taken (revised b593[2015-04-23]):

* [CWG452](http://wg21.cmeerw.net/cwg/issue452): Wording nit on description of `this`, [partially adopted](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [CWG627](http://wg21.cmeerw.net/cwg/issue627): Values behaving as types
* [LWG628](http://wg21.cmeerw.net/lwg/issue628): Inconsistent definition of `basic_regex` constructor
* [LWG640](http://wg21.cmeerw.net/lwg/issue640): 27.6.2.5.2 does not handle (`unsigned`) `long long` (i.e. for `ostream::operator<<`), [outdated](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [LWG972](http://wg21.cmeerw.net/lwg/issue972): The term "Assignable" undefined but still in use
* [N2775](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2775.htm): Small library thread-safety revisions

## Non defects

These resolutions are closed as NAD(not a defect) and thus have been rejected by WG21.

* [LWG](http://wg21.cmeerw.net/lwg/issue1202): `integral_constant` needs a spring clean

## Outdated

These resolutions are about TR1 and never be depended on:

* [LWG527](http://wg21.cmeerw.net/lwg/issue527): `tr1::bind` has lost its Throws clause

These resolutions are duplicate or resoved by other resolutions:

* [CWG86](http://wg21.cmeerw.net/cwg/issue86): Lifetime of temporaries in query expressions (resolved by [CWG446](http://wg21.cmeerw.net/cwg/issue446) and [CWG462](http://wg21.cmeerw.net/cwg/issue462))
* [CWG1568](http://wg21.cmeerw.net/cwg/issue1568): Temporary lifetime extension with intervening cast (duplicate of [CWG1376](http://wg21.cmeerw.net/cwg/issue1376))

These features are superseded, so no further actions would be taken:

* [N2192](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2192.pdf): Variadic Templates for the C++0x Standard Library (Revision 1) (see [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf))
* [N2550](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2550.pdf): Lambda Expressions and Closures: Wording for Monomorphic Lambdas (Revision 4) (see [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf))
* [N2778](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2778.htm): Wording for range-based `for`-loop (revision 4) (see [N2930](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html))

## Revoked

These features were once adopted by the working paper but later removed away, so no actions would be taken until introduced to the draft again:

* [LWG1029](http://wg21.cmeerw.net/cwg/issue86): Specialized algorithms for memory management need to be concept-constrained templates 
* [LWG1001](http://wg21.cmeerw.net/lwg/issue1001): Pointers, concepts and headers (see [LWG1178](http://wg21.cmeerw.net/lwg/issue1178))
* [N2525](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2525.pdf): Allocator-specific Swap and Move Behavior (i.e. `allocator_propagate_*`)
* [N2620](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2620.pdf): Concepts for the C++0x Standard Library: Diagnostics library
* [N2736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2736.pdf): Concepts for the C++0x Standard Library: Numerics (Revision 3)
* [N2755](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2755.htm): Concepts for the C++0x Standard Library: Chapter 17 -Introduction (Revision 2)
* [N2758](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2758.pdf): Iterator Concepts for the C++0x Standard Library (Revision 5)
* [N2759](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2759.pdf): Concepts for the C++0x Standard Library: Algorithms (Revision 5)
* [N2768](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2768.pdf): Allocator Concepts, part 1 (revision 2)
* [N2770](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2770.pdf): Concepts for the C++0x Standard Library: Utilities (Revision 5)
* [N2773](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2773.pdf): Proposed Wording for Concepts (Revision 9)
* [N2774](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2774.pdf): Foundational Concepts for the C++0x Standard Library (Revision 5)
* [N2776](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2776.pdf): Concepts for the C++0x Standard Library: Containers (Revision 4)
* [N2777](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2777.pdf): Concepts for the C++0x Standard Library: Iterators (Revision 4)
* [N2779](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2779.pdf): Concepts for Clause 18: Part 2
* [N2780](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2780.pdf): Named Requirements for C++0X Concepts, version 2
* [N2786](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2786.pdf): Simplifying `unique_copy` (Revision 1)

There are actions taken by the committee to remove away some former working draft features which are never used here:

* [N2549](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2549.htm): Excision of Clause 31 (i.e. `<date_time>`)

## Not applicable

Some proposals are not applicable yet and to be resolved in future. There also may be workaround provided by C++ implementation extensions or user code.

* [N2683](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2683.html): issue 454: problems and solutions
	* [LWG454](http://wg21.cmeerw.net/lwg/issue454): `basic_filebuf::open` should accept wchar_t names

# Adopted changes

C++11 core language features and headers below now are being used.

## Imported TR1 Headers

TR1 headers imported to C++11 are used:

* `<array>` (since b218[2011-06-14])
* `<type_traits>` (since b206[2011-05-03])
* `<tuple>` (since b206[2011-05-03])
* `<unordered_map>` (since b206[2011-05-03])
* `<unordered_set>` (since b206[2011-05-03])

## Headers

New non-TR1 headers from C++11 are used:

* `<atomic>` (for all platforms from b590[2015-04-03]; for platforms supporting multithreading since b328[2011-07-25]; for platform MinGW32 since b299[2013-04-08])
* `<chrono>` (since b291[2012-03-07])
* `<forward_list>` (since b218[2011-06-14]; see [N2543](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2543.htm))
* `<typeindex>` (since b468[2014-01-20])
* `<system_error>` (since b476[2014-02-16]; see [N2241](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2241.html))

For all implementations supporting multithreading, these headers are also used:

* `<condition_variable>` (since b328[2011-07-25]; for platform MinGW32 since b299[2013-04-08])
* `<future>` (since b520[2014-07-23])
* `<mutex>` (since b328[2011-07-25]; for platform MinGW32 since b299[2013-04-08])
* `<thread>` (since b328[2011-07-25]; for platform MinGW32 since b299[2013-04-08])

Note: [LWG1360](http://wg21.cmeerw.net/lwg/issue1360) specified single-threaded program should be able to use `<atomic>`, and resolved by [N3256](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3256.html). However, the current YSLib doesn't require it for single-threaded programs.

## Technicle Reports

TR1 features was once used, but now retired and corresponding ISO C++ features shall be used, since [they are imported from TR1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2008.html):

* TR1 `<type_traits>` including metafunctions and `std::tr1::aligned_storage` (since b175[2010-12-23])

## Adopted features

C++11 library features used indirectly (not required, but with design in mind that could make more interface usable, e.g. macro substitution or template instantiations):

* [N2345](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2345.pdf): Placement Insert for Containers (Revision 2) (since b338[2012-09-13])
* [N2761](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2761.pdf): Towards support for attributes in C++ (Revision 6)
 
Other C++11 core and library features used directly:

* [CWG226](http://wg21.cmeerw.net/cwg/issue226): Default template arguments for function templates (since b387[2013-03-11])
* [CWG339](http://wg21.cmeerw.net/cwg/issue339): Overload resolution in operand of `sizeof` in constant expression (since b591[2015-04-10])
* [CWG382](http://wg21.cmeerw.net/cwg/issue382): Allow typename outside of templates (b421[2013-07-03])
* [CWG637](http://wg21.cmeerw.net/cwg/issue637): Sequencing rules and example disagree (since b297[2012-03-27])
	* [CWG222](http://wg21.cmeerw.net/cwg/issue222): Sequence points and lvalue-returning operators
* [CWG1104](http://wg21.cmeerw.net/cwg/issue1104): Global-scope template arguments vs the `<:` digraph (since b493[2014-04-16])
* [LWG49](http://wg21.cmeerw.net/lwg/issue49): Underspecification of `ios_base::sync_with_stdio` (since b565[2005-01-16])
* [LWG534](http://wg21.cmeerw.net/lwg/issue534): Missing `basic_string` members (since b315[2012-06-08])
* [LWG596](http://wg21.cmeerw.net/lwg/issue596): 27.8.1.3 Table 112 omits `"a+"` and `"a+b"` modes (since b326[2012-07-19])
* [LWG817](http://wg21.cmeerw.net/lwg/issue817): `bind` needs to be moved (since b401[2013-05-02])
* [LWG922](http://wg21.cmeerw.net/lwg/issue922): [func.bind.place] Number of placeholders (since b437[2013-08-22])
* [LWG929](http://wg21.cmeerw.net/lwg/issue929): Thread constructor (since b384[2013-03-01])
* [LWG993](http://wg21.cmeerw.net/lwg/issue993): `_Exit` needs better specification (since b565[2015-01-16])
* [LWG1019](http://wg21.cmeerw.net/lwg/issue1019): Make `integral_constant` objects useable in `integral-constant-expression`s (since b590[2015-04-10])
* [LWG1040](http://wg21.cmeerw.net/lwg/issue1040): Clarify possible sameness of associative container's iterator and `const_iterator` (since b496[2014-05-01])
* [LWG1178](http://wg21.cmeerw.net/lwg/issue1178): Header dependencies (since b338[2012-09-13])
	* [LWG343](http://wg21.cmeerw.net/lwg/issue343): Unspecified library header dependencies (see also [N2259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2259.html))
* [LWG1192](http://wg21.cmeerw.net/lwg/issue1192): `basic_string` missing definitions for `cbegin` / `cend` / `crbegin` / `crend` (since b546[2014-10-17])
* [LWG1255](http://wg21.cmeerw.net/lwg/issue1255): `declval` should be added to the library (since b260[2011-11-14])
* [LWG1382](http://wg21.cmeerw.net/lwg/issue1382): `pair` and `tuple` constructors should forward arguments (since b206[2011-05-03])
* [N1653](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1653.htm): Working draft changes for C99 preprocessor synchronization (since b257[2011-11-04]; used GCC extensions previously for variadic macros and empty macro arguments only)
* [N1720](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1720.html): Proposal to Add Static Assertions to the Core Language (Revision 3) (since b206[2011-05-03])
* [N1757](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1757.html): Right Angle Brackets (Revision 1) (since b206[2011-05-03])
* [N1811](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1811.pdf): Adding the `long long` type to C++ (Revision 3) (since b206[2011-05-03])
* [N1822](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1822.pdf): A Proposal to add a max significant decimal digits value to the C++ Standard Library Numeric limits (since b260[2011-11-12]; i.e. `numeric_limits::max_digits10`)
* [N1836](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1836.pdf): Draft Technical Report on C++ Library Extensions (Built-in type traits) (since b206[2011-05-03])
* `cbegin`/`cend`/`crbegin`/`crend` from [N1913](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1913.pdf): A Proposal to Improve `const_iterator` Use (version 2) (since b206[2011-05-03])
* [N1984](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1984.pdf): Deducing the type of variable from its initializer expression (revision 4) (since b206[2011-05-03]; i.e. `auto`-typed variables)
* [N1986](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1986.pdf): Delegating Constructors (revision 3) (since b311[2011-05-25])
* [N1987](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1987.htm): Adding "`extern template`" (version 2) (since b206[2011-05-03])
* [N2179](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2179.html): Language Support for Transporting Exceptions between Threads (since b538[2014-09-28])
* [N2235](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2235.pdf): Generalized Constant Expressions—Revision 5 (since b246[2011-09-23]; i.e. `constexpr`)
* [N2238](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2238.html): Minimal Unicode support for the standard library (revision 3) (since b253[2011-10-18])
* [N2239](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2239.html): A finer-grained alternative to sequence points (revised) (since b297[2012-03-27]; notably order of aggregate initialization)
* [N2240](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2240.html): Two missing traits: enable_if and conditional, [added specification when `B` is `false`](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b206[2011-05-03])
* [N2241](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2241.html): Diagnostics Enhancements for C++0x (Rev. 1), [reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b476[2014-02-16]; i.e. `<system_error>`)
* [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf): Proposed Wording for Variadic Templates (Revision 2) (since b251[2011-10-08])
* [N2244](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2244.html): Wording for `decay`, `make_pair` and `make_tuple` (since b206[2011-05-03])
* features from [N2246](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2246.html): 2 of the least crazy ideas for the standard library in C++0x (i.e. `next`/`prev`/`is_sorted_until`/`is_heap_until`)
	* `next`/`prev` (since b375[2013-01-22])
* [N2249](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2249.html): New Character Types in C++, [library part reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b253[2011-10-18])
* [N2255](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2255.html): Minor Modifications to the type traits Wording Revision 2, [reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b206[2011-05-03])
* [N2258](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2258.pdf): Templates Aliases (since b433[2013-08-01])
* [N2259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2259.html): Specify header dependency for `<iostream>` (since b338[2012-09-13]; see also [LWG343](http://wg21.cmeerw.net/lwg/issue343))
* [N2299](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2299.html): Concatenating `tuple`s, [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html) (since b303[2012-04-23])
* features(e.g. `alignof`) from [N2341](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2341.pdf): Adding Alignment Support to the C++ Programming Language / Wording
	* `std::aligned_storage` used instead of `std::tr1::aligned_storage` since b206[2011-05-03]
	* other features except `std::aligned_union` used since b315[2012-06-08]
* [N2342](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2342.htm): POD's Revisited; Resolving Core Issue 568 (Revision 5) (since b206[2011-05-03])
	* [CWG568](http://wg21.cmeerw.net/cwg/issue568): Definition of POD is too strict
* [N2343](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2343.pdf): Decltype (revision 7) (since b206[2011-05-03])
* [N2346](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2346.htm): Defaulted and Deleted Functions (since b207[2011-05-05])
* [N2347](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2347.pdf): Strongly Typed Enums (revision 3), [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html) (since b261[2011-11-19])
* [N2348](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2348.pdf): Wording for `std::numeric_limits<T>::lowest()` (since b242[2011-09-16])
* [N2349](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2349.pdf): Constant Expressions in the Standard Library — Revision 2, [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html) (since b260[2011-11-12])
* [N2350](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2350.pdf): Container `insert`/`erase` and iterator constness (Revision 1) (since b531[2014-08-31])
* [N2431](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2431.pdf): A name for the null pointer: `nullptr` (revision 4) (since b206[2011-05-03]; compatible layer introduced since b204[2011-04-26])
* [N2437](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2437.pdf): Explicit Conversion Operator Draft Working Paper (revision 3) (since b260[2011-11-15])
* [N2439](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2439.htm): Extending move semantics to `*this` (revised wording) (since b591[2015-04-11])
* Unicode string literals from [N2442](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm): Raw and Unicode String Literals; Unified Proposal (Rev. 2) (since b253[2011-10-18])
* [N2442](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm): Raw and Unicode String Literals; Unified Proposal (Rev. 2) (since b434[2013-08-04])
* [N2535](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2535.htm): Namespace Association ("`inline namespace`") (since b427[2013-07-11])
* [N2540](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2540.htm): Inheriting Constructors (revision 5) (since b538[2014-09-24])
* [N2541](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2541.htm): New Function Declarator Syntax Wording (since b207[2011-05-05])
* [N2543](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2543.htm): STL singly linked lists (revision 3) (since b218[2011-06-04]; i.e. `<forward_list>`)
* [N2544](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2544.pdf): Unrestricted Unions (Revision 2) (since b569[2015-01-29])
* [N2546](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2546.pdf): Removal of `auto` as a storage-class specifier (since b206[2011-05-03])
	* [CWG629](http://wg21.cmeerw.net/cwg/issue629): `auto` parsing ambiguity 
* [N2559](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2559.htm): Nesting Exception Objects (Revision 1) (since b477[2014-02-19])
	* [CWG819](http://wg21.cmeerw.net/lwg/issue819): `rethrow_if_nested` (since b477[2014-02-19])
* [N2634](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2634.html): Solving the SFINAE problem for expressions (since b591[2015-04-10])
* [N2672](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm): Initializer List proposed wording (since b297[2012-03-27])
* [N2709](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2709.html): Packaging Tasks for Asynchronous Execution (since b520[2014-07-23]; i.e. `packaged_task`)
* [N2756](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2756.htm): Non-static data member initializers (since b360[2013-04-29])
* [N2844](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2844.html): Fixing a Safety Problem with Rvalue References: Proposed Wording (Revision 1) (since b206[2011-05-03])
	* [CWG1138](http://wg21.cmeerw.net/cwg/issue1138): Rvalue-ness check for rvalue reference binding is wrong (since b206[2011-05-03])
* [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf): New wording for C++0x Lambdas (rev. 2) (since b206[2011-05-03])
* [N2930](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html): Range-Based For Loop Wording (Without Concepts) (since b316[2011-06-11])
* features from [N2982](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2982.pdf): Allocators post Removal of C++ Concepts (Rev 1) (since b592[2015-04-19])
	* `std::addressof` used since b288[2012-02-26]
	* `std::allocator_traits` used since b592[2015-04-19]
* [N3050](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3050.html): Allowing Move Constructors to Throw (Rev. 1) (since b319[2012-06-24]; i.e. `noexcept` and `std::move_if_noexcept`)
* [N3052](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3052.html): Converting Lambdas to Function Pointers (since b360[2012-12-07])
* features except in `<type_traits>` from [N3053](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3053.html): Defining Move Special Member Functions (since b230[2011-08-07])
* [N3143](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3143.html): Proposed wording for US 90 (since b206[2011-05-03])
* [N3272](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3272.htm): Follow-up on `override` control (since b311[2011-05-25])

## Tentatively applied

All adopted changes are confirmed being included in the newest working paper and would not be removed in future unless they are not in the working paper or published standard any longer.

Some C++11 features are not requried to reduce compatibility impact on implementations, but can be utilized when available, i.e. used **conditionally**:
* [LWG911](http://wg21.cmeerw.net/lwg/issue911): I/O streams and move/swap semantic (since b620[2015-08-01])

The conformance of following clearer specification (and possible stronger restrictions to user code) beyond C++11 are concerned and took into account:

* [CWG1376](http://wg21.cmeerw.net/cwg/issue1376): `static_cast` of temporary to rvalue reference
* [CWG1629](http://wg21.cmeerw.net/cwg/issue1629): Can a closure class be a literal type?
* [CWG1672](http://wg21.cmeerw.net/cwg/issue1672): Layout compatibility with multiple empty bases
* [CWG1885](http://wg21.cmeerw.net/cwg/issue1885): Return value of a function is underspecified

Beyond C++11 core and library features used **conditionally**:

* [LWG2285](http://wg21.cmeerw.net/lwg/issue2285): `make_reverse_iterator` (since b595[2015-05-01])
* [N3478](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3478.html): Core Issue 1512: Pointer comparison vs qualification conversions (since b562[2014-12-22])
	* [CWG73](http://wg21.cmeerw.net/cwg/issue73): Pointer equality 
	* [CWG1512](http://wg21.cmeerw.net/cwg/issue1512): Pointer comparison vs qualification conversions
* [N3493](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3493.html): Compile-time integer sequences (since b589[2015-04-03])
* [N3655](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3655.pdf): TransformationTraits Redux, v2 (since b595[2015-05-01])
* [N3656](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3656.htm): `make_unique` (Revision 1) (since b617[2015-07-23])
* [N4200](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4200.htm): Feature-testing recommendations for C++ (since b591[2015-04-15])
* [N4389](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4389.html): Wording for `bool_constant`, revision 1 (since b617[2015-07-23])
* [N4446](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4446.html): The missing INVOKE related trait (since b617[2015-07-23])

## Tentatively not applied

These post-C++03 resolutions are __not__ depended on __currently__ (revised b595[2015-06-30]) but confirmed still being compatible:

* [CWG616](http://wg21.cmeerw.net/cwg/issue616): Definition of “indeterminate value”
* [CWG1402](http://wg21.cmeerw.net/cwg/issue1402): Move functions too often deleted
* [LWG531](http://wg21.cmeerw.net/lwg/issue531): array forms of unformatted input functions (i.e. for `istream::get`)
* [LWG551](http://wg21.cmeerw.net/lwg/issue551): `<ccomplex>`
* [LWG566](http://wg21.cmeerw.net/lwg/issue566): array forms of unformatted input function undefined for zero-element arrays (i.e. for `istream::get`)
* [LWG586](http://wg21.cmeerw.net/lwg/issue586): string inserter not a formatted function
* [LWG643](http://wg21.cmeerw.net/lwg/issue643): Impossible "as if" clauses
* [LWG646](http://wg21.cmeerw.net/lwg/issue646): `const` incorrect `match_result` members
* [LWG659](http://wg21.cmeerw.net/lwg/issue659): istreambuf_iterator should have an `operator->()`
* [LWG900](http://wg21.cmeerw.net/lwg/issue900): Stream move-assignment
* [LWG1071](http://wg21.cmeerw.net/lwg/issue1071): `is_bind_expression` should derive from `integral_constant<bool>`
* [N1981](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1981.html): Uniform Use of `std::string` Revision 1
* [N1990](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1990.htm): Proposed Text for `minmax` (N1840) (i.e. `minmax` and `minmax_element` in `<algorithm>`)
* [N1991](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1991.htm): Proposed Text for `defaultfloat` (N1842) (i.e. `defaultfloat` in `<ios>`)
* [N2007](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2007.html): Proposed Library Additions for Code Conversion
* [N2253](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2253.html): Extending sizeof to apply to non-static data members without an object (revision 1)
* [N2292](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2292.html): Standard Library Applications for Deleted Functions
* [N2308](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2308.html): Adding allocator support to `std::function` for C++0x, [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [N2321](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2321.html): Enhancing the time_get facet for POSIX® compatibility, Revision 2
* [N2340](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2340.htm): C99 Compatibility : `__func__` and predeclared identifiers (revision 2)
* [N2351](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2351.htm): Improving `shared_ptr` for C++0x, Revision 2
* [N2353](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2353.html): A Specification for `vector<bool>`
* [N2530](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2530.html): Making It Easier to Use `std::type_info` as an Index in an Associative Container (i.e. `type_info::hash_code`)
* [N2547](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2547.htm): Allow atomics use in signal handlers
* [N2554](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2554.pdf): The Scoped Allocator Model (Rev 2)
* [N2764](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2764.pdf): Forward declaration of enumerations (rev. 3)
* [N2760](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2760.htm): Input/Output Library Thread Safety
* [N2765](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2765.pdf): User-defined Literals (aka. Extensible Literals (revision 5))
* [N2782](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2782.htm): C++ Data-Dependency Ordering: Function Annotation (i.e. `[[carries_dependency]]`)
* [N3059](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3059.pdf): Proposal to simplify `pair` (rev 5.2) (i.e. `piecewise_construct_t`, etc.)
	* [LWG1321](http://wg21.cmeerw.net/lwg/issue1321): `scoped_allocator_adaptor` `construct` and `destroy` don't use `allocator_traits`

