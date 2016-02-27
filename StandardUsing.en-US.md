# Introduction

This is the page specifying which subset of the standard features could be used in this project.

Unless otherwise specified, date is in UTC+8.

"**NOTE**" in capital case indicates note for maintainers and is not directly from the source of the relative contents.

# Basic rules

**The Forwarding Compatibility Rule:** All language features not compatible with published/normative future versions of language specification are disallowed to use.

**The Baseline Implementation Rule:** Each feature being used shall have been implemented in general available version of at least 2 [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) implementations.

# General status

The default configuration, *baseline*, is specified here. The features introduced explicitly to clearify dependences on the language implementations are also listed in this and following sections.

Several C++0x features are used since 2011-05-03, build 206. These features are also in ISO C++11(ISO/IEC 14882:2011). Previously C++03 with TR1(ISO/IEC TR 19768:2007) was used. However, the codebase is still largely based on C++03(ISO/IEC 14882:2003).

## Baseline

C++11 is now default to conform.

As per the forwarding compatibility rule, all C++03 features conflicted with future versions of C++ (e.g. `export`) are forbidden.

TR1 features are avoided and have been substituted by their C++11 counterparts.

### Exceptions

As complement of implementations, LibDefect in YBase might have implementation-specific contents. However, they are intended for only internal use and would still guarded by conditional inclusion. The public headers shall be able used directly with each implementations meets requirements specified here.

## Evolution

For compatibility, not all of the whole project use same set of rules. That is, YBase is more stable and conservative to utilize new C++ features.

### Longterm policy

* For `ydef.h`, for compatibility reasons, only a subset of C++11 would be mandated. The precise subset is unspecified and can vary between revisions.
* For YBase except LibDefect discussed above, library features beyond C++11 would be used only available.
* For other parts of the YSLib project, C++ features would be used aggressively (but still restrictd by the rules here, esp. the basic rules).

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

Reviewing of following defect reports and resolutions are work in progress.

* [CWG215](http://wg21.cmeerw.net/cwg/issue215): Template parameters are not allowed in `nested-name-specifier`s
* [CWG218](http://wg21.cmeerw.net/cwg/issue218): Specification of Koenig lookup (see also [CWG113](http://wg21.cmeerw.net/cwg/issue113) and [CWG143](http://wg21.cmeerw.net/cwg/issue143))
* [CWG397](http://wg21.cmeerw.net/cwg/issue397): Same address for string literals from default arguments in inline functions?
* [CWG667](http://wg21.cmeerw.net/cwg/issue667): Trivial special member functions that cannot be implicitly defined
* [CWG1135](http://wg21.cmeerw.net/cwg/issue1135): Explicitly-defaulted non-public special member functions
	* [CWG1136](http://wg21.cmeerw.net/cwg/issue1136): Explicitly-defaulted explicit constructors
	* [CWG1140](http://wg21.cmeerw.net/cwg/issue1140): Incorrect redefinition of POD class
	* [CWG1145](http://wg21.cmeerw.net/cwg/issue1145): Defaulting and triviality
	* [CWG1149](http://wg21.cmeerw.net/cwg/issue1149): Trivial non-public copy operators in subobjects
	* [CWG1208](http://wg21.cmeerw.net/cwg/issue1208): Explicit noexcept in defaulted definition

Reviewing of following editor reports are work in progress.

* [N2008](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2008.html)
* [N2283](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
* [N2589](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2589.html)
* [N2799](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2799.html)
* [N3091](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3091.html)

The following issues are being waiting to be resolved (and then be reviewed here) formally in public standards.

* [CWG943](http://wg21.cmeerw.net/cwg/issue943): Is `T()` a temporary?
	* **NOTE** see also [P0135R0](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2015/p0135r0.html)
* [N3918](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2014/n3918.html) Core Issue 1299: Temporary objects vs temporary expressions
	* [CWG1299](http://wg21.cmeerw.net/cwg/issue1299): “Temporary objects” vs “temporary expressions”
		* [CWG1651](http://wg21.cmeerw.net/cwg/issue1651): Lifetime extension of temporary via reference to subobject
		* [CWG1893](http://wg21.cmeerw.net/cwg/issue1893): Function-style cast with braced-init-lists and empty pack expansions
	* [CWG1300](http://wg21.cmeerw.net/cwg/issue1300)
		* see also [CWG914](http://wg21.cmeerw.net/cwg/issue914)
* [CWG1661](http://wg21.cmeerw.net/cwg/issue1661): Preservation of infinite loops
* [CWG1722](http://wg21.cmeerw.net/cwg/issue1722): Should lambda to function pointer conversion function be `noexcept`?

# No actions

There are nothing to do of coding and further documentations for some resolutions.

## In baseline

These issues are resolved as NAD(not a defect) and thus have been rejected by WG21 in baseline.

* [CWG37](http://wg21.cmeerw.net/cwg/issue37): When is `uncaught_exception()` `true`?
* [CWG61](http://wg21.cmeerw.net/cwg/issue61): Address of static member function "`&p->f`"
* [CWG109](http://wg21.cmeerw.net/cwg/issue109): Allowing `::template` in *using-declaration*&#8203;s
* [CWG130](http://wg21.cmeerw.net/cwg/issue130): Sequence points and *new-expression*&#8203;s
* [CWG622](http://wg21.cmeerw.net/cwg/issue622): Relational comparisons of arbitrary pointers (see [EWG91](http://wg21.cmeerw.net/ewg/issue91))
* [LWG84](http://wg21.cmeerw.net/lwg/issue84): Ambiguity with `string::insert()`
* [EWG91](http://wg21.cmeerw.net/ewg/issue91): [tiny] [Core issue 622](http://wg21.cmeerw.net/cwg/issue622), Relational comparisons of arbitrary pointers

These resolutions are already adopted as TC1(Technical Corrigendum 1), i.e. in C++03, and still effective in later versions of the standard.

* [CWG30](http://wg21.cmeerw.net/cwg/issue30): Valid uses of "`::template`"
* [CWG84](http://wg21.cmeerw.net/cwg/issue84): Overloading and conversion loophole used by `auto_ptr`
* [CWG137](http://wg21.cmeerw.net/cwg/issue137): `static_cast` of *cv* `void*`
* [LWG61](http://wg21.cmeerw.net/lwg/issue61): Exception-handling policy for unformatted output
* [N1219](www.open-std.org/jtc1/sc22/wg21/docs/papers/2000/n1219.htm): PROPOSED RESOLUTION TO LIBRARY ISSUE 60
	* [LWG60](http://wg21.cmeerw.net/lwg/issue60): What is a formatted input function?

## Not related to user code

These issues are resolved as NAD(not a defect) editorial and thus nothing to do for user code:

* [CWG1384](http://wg21.cmeerw.net/cwg/issue1384): `reinterpret_cast` in constant expressions
* [CWG1415](http://wg21.cmeerw.net/cwg/issue435): Change "declararation or definition" to "declaration"
* [CWG1520](http://wg21.cmeerw.net/cwg/issue1520): Alias template specialization vs pack expansion (see also [CWG1558](http://wg21.cmeerw.net/cwg/issue1558))
* [LWG580](http://wg21.cmeerw.net/lwg/issue580): unused allocator members
* [P0134R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0134r0.html): Introducing a name for *brace-or-equal-initializer*&#8203;s for non-static data members

These post-C++03 draft resolutions are non-normative, purely editorial or conceptional, so no actions could be taken (revised b675[2016-02-27]):

* [CWG113](http://wg21.cmeerw.net/cwg/issue113): Visibility of called function
* [CWG119](http://wg21.cmeerw.net/cwg/issue119): Object lifetime and aggregate initialization
* [CWG357](http://wg21.cmeerw.net/cwg/issue357): Definition of signature should include name
* [CWG404](http://wg21.cmeerw.net/cwg/issue404): Unclear reference to construction with non-trivial constructor (**NOTE** superseded by "non-vacuous initialization" wording in working draft)
* [CWG413](http://wg21.cmeerw.net/cwg/issue413): Definition of "empty class"
* [CWG452](http://wg21.cmeerw.net/cwg/issue452): Wording nit on description of `this`, [partially adopted](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [CWG538](http://wg21.cmeerw.net/cwg/issue538): Definition and usage of structure, POD-struct, POD-union, and POD class
	* [CWG327](http://wg21.cmeerw.net/cwg/issue327): Use of "structure" without definition
* [CWG582](http://wg21.cmeerw.net/cwg/issue582): Template conversion functions
* [CWG594](http://wg21.cmeerw.net/cwg/issue594): Coordinating issues 119 and 404 with delegating constructors (see [CWG119](http://wg21.cmeerw.net/cwg/issue119) and [CWG404](http://wg21.cmeerw.net/cwg/issue404))
* [CWG618](http://wg21.cmeerw.net/cwg/issue618): Casts in preprocessor conditional expressions
* [CWG627](http://wg21.cmeerw.net/cwg/issue627): Values behaving as types
* [LWG542](http://wg21.cmeerw.net/lwg/issue542): `shared_ptr` observers
* [LWG610](http://wg21.cmeerw.net/lwg/issue610): Suggested non-normative note for C++0x (i.e. small function object optimization)
* [LWG616](http://wg21.cmeerw.net/lwg/issue616): missing '`typename`' in `ctype_byname`
* [LWG628](http://wg21.cmeerw.net/lwg/issue628): Inconsistent definition of `basic_regex` constructor
* [LWG640](http://wg21.cmeerw.net/lwg/issue640): 27.6.2.5.2 does not handle (`unsigned`) `long long` (i.e. for `ostream::operator<<`), [outdated](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [LWG972](http://wg21.cmeerw.net/lwg/issue972): The term "Assignable" undefined but still in use
* [N2775](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2775.htm): Small library thread-safety revisions
* N3026
	* [CWG999](http://wg21.cmeerw.net/cwg/issue999): “Implicit” or “implied” object argument/parameter?

These post-C++03 draft resolutions would **never** be depended on because they are only intended useful for language implementations and there shall be no compatibility problems for conforming code (revised b593[2015-04-23]):

* [N2194](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2194.pdf): `decltype` for the C++0x Standard Library

## Outdated

These resolutions are only about TR1 or features have been formally deprecated/removed from current ISO C++, so shall never be depended on:

* [LWG527](http://wg21.cmeerw.net/lwg/issue527): `tr1::bind` has lost its Throws clause
* [LWG588](http://wg21.cmeerw.net/lwg/issue588): requirements on zero sized `tr1::array`s and other details (for `std::array`, resolved by [LWG776](http://wg21.cmeerw.net/lwg/issue776))

These resolutions are duplicate:

* [CWG1300](http://wg21.cmeerw.net/cwg/issue1300): `T()` for array types (duplicate of [CWG914](http://wg21.cmeerw.net/cwg/issue914))
* [CWG1568](http://wg21.cmeerw.net/cwg/issue1568): Temporary lifetime extension with intervening cast (duplicate of [CWG1376](http://wg21.cmeerw.net/cwg/issue1376))
* [LWG479](http://wg21.cmeerw.net/lwg/issue479): Container requirements and placement new (duplicate of [LWG580](http://wg21.cmeerw.net/lwg/issue580))
* [LWG486](http://wg21.cmeerw.net/lwg/issue486): `min`/`max` CopyConstructible requirement is too strict (duplicate of [LWG281](http://wg21.cmeerw.net/lwg/issue281))

These resolution are superseded by later modification on the working paper:

* [LWG759](http://wg21.cmeerw.net/lwg/issue759): A reference is not an object (see [LWG1204](http://wg21.cmeerw.net/lwg/issue1204))

These papers are superseded and newer revisions have been reviewed, so no further actions would be taken:

* [N1890](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1890.pdf): Initialization and initializers (see subsequent [N1919](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1919.pdf))
* [N1919](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1919.pdf): Initializer lists (see [N2100](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2100.pdf))
* [N1932](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1932.pdf): Random Number Generation in C++0X: A Comprehensive Proposal (see [N2032](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2032.pdf))
* [N1961](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1961.html): Wording for range-based for-loop (see [N2196](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2196.html))
* [N1968](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1968.pdf): Lambda expressions and closures for C++ (see [N2329](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2329.pdf): Lambda expressions and closures for C++ (Revision 1))
* [N2032](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2032.pdf): Random Number Generation in C++0X: A Comprehensive Proposal, version 2 (see [N2079](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2079.pdf))
* [N2079](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2079.pdf): Random Number Generation in C++0X: A Comprehensive Proposal, version 3 (see [N2111](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2111.pdf))
* [N2100](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2100.pdf): Initializer lists (Rev 2.) (see [N2215](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2215.pdf))
* [N2151](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2151.pdf): Variadic Templates for the C++0x Standard Library (see [N2192](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2192.pdf))
* [N2192](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2192.pdf): Variadic Templates for the C++0x Standard Library (Revision 1) (see [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf))
* [N2196](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2196.html): Wording for range-based `for`-loop (revision 1) (see [N2243](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2243.html))
* [N2202](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2202.html): C99 Compatibility : `__func__` and predeclared identifiers (see [N2251](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2251.html))
* [N2215](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2215.pdf): Initializer lists (Rev. 3) (see [N2385](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2385.pdf))
* [N2217](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2217.pdf): Placement Insert for Containers (see [N2268](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2268.pdf))
* [N2236](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2236.pdf): Towards support for attributes in C++ (see [N2379](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2379.pdf))
* [N2243](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2243.html): Wording for range-based `for`-loop (revision 2) (see [N2394](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2394.html))
* [N2251](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2251.html): C99 Compatibility : `__func__` and predeclared identifiers (revision 1) (see [N2340](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2340.htm))
* [N2268](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2268.pdf): Placement Insert for Containers (Revision 1) (see [N2345](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2345.pdf))
* [N2329](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2329.pdf): Lambda expressions and closures for C++ (Revision 1) (see [N2413](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2413.pdf))
* [N2345](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2345.pdf): Placement Insert for Containers (Revision 2) (see [N2642](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2642.pdf))
* [N2379](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2379.pdf): Towards support for attributes in C++ (Revision 2) (see [N2418](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2418.pdf))
* [N2385](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2385.pdf): Initializer lists WP wording (see [N2531](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2531.pdf))
* [N2394](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2394.html): Wording for range-based `for`-loop (revision 3) (see [N2778](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2778.htm))
* [N2413](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2413.pdf): Lambda Expressions and Closures: Wording for Monomorphic Lambdas (see [N2487](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2487.pdf))
* [N2418](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2418.pdf): Towards support for attributes in C++ (Revision 3) (see [N2553](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2553.pdf))
* [N2477](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2477.pdf): Uniform initialization design choices (Revision 2) (see [N2532](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2532.pdf))
* [N2487](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2487.pdf): Lambda Expressions and Closures: Wording for Monomorphic Lambdas (Revision 2) (see [N2529](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2529.pdf))
* [N2529](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2529.pdf): Lambda Expressions and Closures: Wording for Monomorphic Lambdas (Revision 3) (see [N2550](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2550.pdf))
* [N2531](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2531.pdf): Initializer lists WP wording (Revision 2) (see subsequent [N2575](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2575.pdf))
* [N2532](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2532.pdf): Uniform initialization design choices (Revision 2) (see subsequent [N2575](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2575.pdf))
* [N2550](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2550.pdf): Lambda Expressions and Closures: Wording for Monomorphic Lambdas (Revision 4) (see [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf))
* [N2553](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2553.pdf): Towards support for attributes in C++ (Revision 4) (see [N2751](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2751.pdf); the unavailable revised revision N2663 is wrong on [document list](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/))
* [N2575](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2575.pdf): Initializer Lists — Alternative Mechanism and Rationale (see [N2640](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2640.pdf))
* [N2635](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2008/n2635.html): Local and Unnamed Types as Template Arguments (see [N2657](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2008/n2657.htm))
* [N2640](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2640.pdf): Initializer Lists — Alternative Mechanism and Rationale (v. 2) (see [N2672](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm))
* [N2642](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2642.pdf): Proposed Wording for Placement Insert (see [N2680](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2680.pdf))
* [N2751](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2751.pdf): Towards support for attributes in C++ (Revision 5) (see [N2761](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2761.pdf))
* [N2778](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2778.htm): Wording for range-based `for`-loop (revision 4) (see [N2930](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html))
* [N2904](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2904.pdf): Defining default copy and move (see [N2953](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2953.html))
* [N2953](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2953.html): Defining Move Special Member Functions (see [N2987](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2987.html))
* [N2987](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2987.html): Defining Move Special Member Functions (see [N3044](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3044.html))
* [N3044](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3044.html): Defining Move Special Member Functions (see [N3053](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3053.html))
* [N3149](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3149.html): From *Throws: Nothing* to `noexcept` (see [N3195](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3195.htm))
* [N3248](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3248.pdf): `noexcept` Prevents Library Validation (see [N3279](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3279.pdf))
* [N3727](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3727.html): A proposal to add `invoke` function template (see [N4169](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4169.html))
* [N4017](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4017.htm): Non-member `size()` and more (see [N4155](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4155.htm))
* [N4056](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4056.html): Minimal incomplete type support for standard containers (see [N4371](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4371.html))
* [N4151](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4151.html): TriviallyCopyable `reference_wrapper` (see [N4277](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4277.html))
* [N4155](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4155.htm): Non-member `size()` and more (Revision 1) (see [N4280](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4280.pdf))
* [N4371](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4371.html): Minimal incomplete type support for standard containers, revision 2 (see [N4390](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4390.html))
* [N4390](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4390.html): Minimal incomplete type support for standard containers, revision 3 (see [N4510](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4371.html))

These features are still under development but the approved versions are superseded (note that the superseded versions may still newer than currently adopted version):

* [EWG22](http://wg21.cmeerw.net/ewg/issue22): N4030, 3745, N3694 Feature-testing recommendations for C++, N3435 Standardized feature-test macros (for adopted version, see [N4200](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4200.htm))
	* [N3435](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3435.htm): Standardized feature-test macros
	* [N3694](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3694.htm): Feature-testing recommendations for C++
	* [N3745](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3745.htm): Feature-testing recommendations for C++
	* [N4030](http://open-std.org/JTC1/SC22/WG21/docs/papers/2014/n4030.htm): Feature-testing recommendations for C++
* Feature Testing study group documents after [EWG22](http://wg21.cmeerw.net/ewg/issue22)  (for adopted version, see [N4200](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4200.htm))
	* [N4440](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4440.html): eature-testing recommendations for C++
	* See also [N4535](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4535.html) tentativelly adopted below
* [N3890](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2014/n3890.html): `Container<Incomplete Type>` (partially superseded by [N4056](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4056.html))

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

## Non defects

These out-of-baseline issues are resolved as NAD(not a defect):

* [LWG466](http://wg21.cmeerw.net/lwg/issue466): `basic_string` ctor should prevent null pointer error
* [LWG760](http://wg21.cmeerw.net/lwg/issue760): The `emplace` issue (see [LWG2164](http://wg21.cmeerw.net/lwg/issue2164) which is still open)
* [LWG763](http://wg21.cmeerw.net/lwg/issue763): Renaming `emplace()` overloads ([N2680](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2680.pdf) renamed one of the overloads to `emplace_hint`; for related discussion see [LWG1302](http://wg21.cmeerw.net/lwg/issue1302))
* [LWG1202](http://wg21.cmeerw.net/lwg/issue1202): `integral_constant` needs a spring clean
* [LWG1302](http://wg21.cmeerw.net/lwg/issue1302): different emplace semantics for sequence and associated containers
* [LWG2311](http://wg21.cmeerw.net/lwg/issue2311): Allocator requirements should be further minimized

## Not applicable

Some proposals are not approved.

* [N3400](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3400.html): A proposal for eliminating the underscore madness that library writers have to suffer

Some proposals are not applicable yet and to be resolved in future. There also may be workaround provided by C++ implementation extensions or user code.

* [N2683](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2683.html): issue 454: problems and solutions
	* [LWG454](http://wg21.cmeerw.net/lwg/issue454): `basic_filebuf::open` should accept `wchar_t` names

# Adopted changes

C++11 core language features and headers below now are being used.

## Imported TR1 Headers

TR1(see [N1836](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1836.pdf)) headers imported to C++11 are used:

* `<array>` (since b218[2011-06-14])
* `<type_traits>` (since b206[2011-05-03])
* `<tuple>` (since b206[2011-05-03])
	* with [LWG1382](http://wg21.cmeerw.net/lwg/issue1382): `pair` and `tuple` constructors should forward arguments
	* with [LWG1384](http://wg21.cmeerw.net/lwg/issue1384): Function `pack_arguments` is poorly named (i.e. `forward_as_tuple`; since b206[2011-05-03])
	* with [N2244](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2244.html): Wording for `decay`, `make_pair` and `make_tuple`
	* with [N2299](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2299.html): Concatenating `tuple`s, [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html) (since b303[2012-04-23])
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
	* replaced by C++11 `std::aligned_storage`, see [N2341](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2341.pdf) (since b206[2011-05-03])
* TR1 `<memory>` `std::tr1::shared_ptr` (since b203[2011-04-22])
	* replaced by C++11 `std::shared_ptr` (since b206[2011-05-03])
	* with [LWG545](http://wg21.cmeerw.net/lwg/issue545): When is a deleter deleted?, [reworded slightly](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
	* with [LWG575](http://wg21.cmeerw.net/lwg/issue575): the specification of `~shared_ptr` is MT-unfriendly, makes implementation assumptions, [reworded slightly](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
	* see also [LWG611](http://wg21.cmeerw.net/lwg/issue611)

## Adopted features

The conformance of following clearer specification (and possible stronger restrictions to user code) beyond C++03 are concerned and took into account:

* [CWG96](http://wg21.cmeerw.net/cwg/issue96): Syntactic disambiguation using the `template` keyword
* [LWG201](http://wg21.cmeerw.net/lwg/issue201): Numeric limits terminology wrong
* [LWG294](http://wg21.cmeerw.net/lwg/issue294): User defined macros and standard headers
* [LWG416](http://wg21.cmeerw.net/lwg/issue416): definitions of `XXX_MIN` and `XXX_MAX` macros in `climits`, [reworded slightly](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
* [LWG422](http://wg21.cmeerw.net/lwg/issue422): explicit specializations of member functions of class templates, [reworded slightly](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)
* [LWG456](http://wg21.cmeerw.net/lwg/issue456): Traditional C header files are overspecified
* [LWG420](http://wg21.cmeerw.net/lwg/issue420): is `std::FILE` a complete type?

C++11 library features used indirectly (not required, but with design in mind that could make more interface usable, e.g. macro substitution or template instantiations):

* [N2761](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2761.pdf): Towards support for attributes in C++ (Revision 6)
 
Other C++11 core and library features used directly:

* [CWG45](http://wg21.cmeerw.net/cwg/issue45): Access to nested classes (since b273[2012-01-01])
	* [CWG8](http://wg21.cmeerw.net/cwg/issue8): Access to template arguments used in a function return type and in the nested name specifier
	* [CWG10](http://wg21.cmeerw.net/cwg/issue10):  Can a nested class access its own class name as a qualified name if it is a private member of the enclosing class?
* [CWG208](http://wg21.cmeerw.net/cwg/issue208): Rethrowing exceptions in nested handlers (since b461[2013-12-23])
* [CWG226](http://wg21.cmeerw.net/cwg/issue226): Default template arguments for function templates (since b387[2013-03-11])
* [CWG254](http://wg21.cmeerw.net/lwg/issue254): Exception types in clause 19 are constructed from `std::string` (since b643[2015-10-08]; i.e. `const char*` parameter in constructor of standard exception classes)
* [CWG339](http://wg21.cmeerw.net/cwg/issue339): Overload resolution in operand of `sizeof` in constant expression (since b591[2015-04-10])
* [CWG382](http://wg21.cmeerw.net/cwg/issue382): Allow `typename` outside of templates (b421[2013-07-03])
* [LWG611](http://wg21.cmeerw.net/lwg/issue611): Standard library templates and incomplete types (since b206[2011-05-03])
* [CWG637](http://wg21.cmeerw.net/cwg/issue637): Sequencing rules and example disagree (since b297[2012-03-27])
	* [CWG222](http://wg21.cmeerw.net/cwg/issue222): Sequence points and lvalue-returning operators
* [CWG1104](http://wg21.cmeerw.net/cwg/issue1104): Global-scope template arguments vs the `<:` digraph (since b493[2014-04-16])
* [LWG49](http://wg21.cmeerw.net/lwg/issue49): Underspecification of `ios_base::sync_with_stdio` (since b565[2015-01-16])
* [LWG91](http://wg21.cmeerw.net/lwg/issue91): Description of `operator>>` and `getline()` for `string<>` might cause endless loop (since b663[2015-12-18])
* [LWG130](http://wg21.cmeerw.net/lwg/issue130): Return type of `container::erase(iterator)` differs for associative containers (since b216[2011-06-08])
* [LWG254](http://wg21.cmeerw.net/lwg/issue254): Exception types in clause 19 are constructed from `std::string` (since b643[2015-10-08])
* [LWG371](http://wg21.cmeerw.net/lwg/issue371): Stability of `multiset` and `multimap` member functions (since b216[2011-06-08])
	* see also [LWG130](http://wg21.cmeerw.net/lwg/issue130)
* [LWG376](http://wg21.cmeerw.net/lwg/issue376): `basic_streambuf` semantics (since b616[2015-07-21])
* [LWG534](http://wg21.cmeerw.net/lwg/issue534): Missing `basic_string` members (i.e. `basic_string` `pop_back`, `back` and `front`; since b315[2012-06-08])
* [LWG559](http://wg21.cmeerw.net/lwg/issue559): `numeric_limits<const T>`, [reworded slightly](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b440[2013-08-29])
* [LWG589](http://wg21.cmeerw.net/lwg/issue589): Requirements on iterators of member template functions of containers (since b216[2011-06-08])
* [LWG596](http://wg21.cmeerw.net/lwg/issue596): 27.8.1.3 Table 112 omits `"a+"` and `"a+b"` modes (since b326[2012-07-19])
* [LWG762](http://wg21.cmeerw.net/lwg/issue762): `std::unique_ptr` requires complete type? (since b238[2011-09-07])
* [CWG765](http://wg21.cmeerw.net/cwg/issue765): Local types in inline functions with external linkage (since b282[2012-02-04])
	* with extra assumption of the identity of types in function templates or in functions of class templates across translation units [which is potentially a core language defect](http://stackoverflow.com/questions/34717823/can-using-a-lambda-in-header-files-violate-the-odr/34721371#34721371)
		* see also [here(zh-CN)](Development.zh-CN.md) for detailed explanation and requiremnts on implementation
	* applied to [N2657](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2008/n2657.htm)
	* applied to [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf)
* [LWG771](http://wg21.cmeerw.net/lwg/issue771): Impossible throws clause in [string.conversions] (since b375[2013-01-22])
* [LWG772](http://wg21.cmeerw.net/lwg/issue772): Impossible return clause in [string.conversions] (since b375[2013-01-22])
* [LWG806](http://wg21.cmeerw.net/lwg/issue806): `unique_ptr::reset` effects incorrect, too permissive (since b206[2011-05-03])
* [LWG809](http://wg21.cmeerw.net/lwg/issue809): `std::swap` should be overloaded for array types (since b620[2015-08-02])
* [LWG817](http://wg21.cmeerw.net/lwg/issue817): `bind` needs to be moved (since b401[2013-05-02])
* [LWG922](http://wg21.cmeerw.net/lwg/issue922): [func.bind.place] Number of placeholders (since b437[2013-08-22])
* [LWG929](http://wg21.cmeerw.net/lwg/issue929): Thread constructor (since b384[2013-03-01])
* [LWG993](http://wg21.cmeerw.net/lwg/issue993): `_Exit` needs better specification (since b565[2015-01-16])
* [LWG1019](http://wg21.cmeerw.net/lwg/issue1019): Make `integral_constant` objects useable in *integral-constant-expression*&#8203;s (since b590[2015-04-10])
* [LWG1040](http://wg21.cmeerw.net/lwg/issue1040): Clarify possible sameness of associative container's `iterator` and `const_iterator` (since b496[2014-05-01])
* [LWG1178](http://wg21.cmeerw.net/lwg/issue1178): Header dependencies (since b338[2012-09-13])
	* [LWG343](http://wg21.cmeerw.net/lwg/issue343): Unspecified library header dependencies (see also [N2259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2259.html))
* [LWG1192](http://wg21.cmeerw.net/lwg/issue1192): `basic_string` missing definitions for `cbegin` / `cend` / `crbegin` / `crend` (since b546[2014-10-17])
* [LWG1382](http://wg21.cmeerw.net/lwg/issue1382): `pair` and `tuple` constructors should forward arguments (since b206[2011-05-03])
* [N1626](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1626.pdf): Proposed Resolution for Core Issue 39 (Rev. 1) (since b447[2013-09-25])
	* [CWG39](http://wg21.cmeerw.net/cwg/issue39): Conflicting ambiguity rules
* [N1653](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1653.htm): Working draft changes for C99 preprocessor synchronization (since b257[2011-11-04]; used GCC extensions previously for variadic macros and empty macro arguments only)
* [N1720](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1720.html): Proposal to Add Static Assertions to the Core Language (Revision 3) (since b206[2011-05-03])
	* with [CWG676](http://wg21.cmeerw.net/cwg/issue676): *static_assert-declaration*&#8203;s and general requirements for declarations
* [N1757](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1757.html): Right Angle Brackets (Revision 1) (since b206[2011-05-03])
* [N1780](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1780.html): Comments on LWG issue 233: Insertion hints in associative containers (since b216[2011-06-08])
	* [LWG233](http://wg21.cmeerw.net/lwg/issue233): Insertion hints in associative containers
	* see also [LWG371](http://wg21.cmeerw.net/lwg/issue371)
* [N1811](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1811.pdf): Adding the `long long` type to C++ (Revision 3) (since b206[2011-05-03])
* [N1822](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1822.pdf): A Proposal to add a max significant decimal digits value to the C++ Standard Library Numeric limits (since b260[2011-11-12]; i.e. `numeric_limits::max_digits10`)
	* without [LWG613](http://wg21.cmeerw.net/lwg/issue613): `max_digits10` missing from `numeric_limits`
* [N1836](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1836.pdf): Draft Technical Report on C++ Library Extensions (Built-in type traits) (since b206[2011-05-03])
	* with [LWG1182](http://wg21.cmeerw.net/lwg/issue1182): Unfortunate `hash` dependencies
	* with [LWG1255](http://wg21.cmeerw.net/lwg/issue1255): `declval` should be added to the library (since b260[2011-11-14])
	* with [LWG1270](http://wg21.cmeerw.net/lwg/issue1270): `result_of` should be moved to `<type_traits>` (since b245[2011-09-23])
* `cbegin`/`cend`/`crbegin`/`crend` from [N1913](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1913.pdf): A Proposal to Improve `const_iterator` Use (version 2) (since b206[2011-05-03])
* [N1858](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1858.html): Rvalue Reference Recommendations for Chapter 23, [reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b216[2011-06-08])
	* with [LWG759](http://wg21.cmeerw.net/lwg/issue759) superseded by [LWG1204](http://wg21.cmeerw.net/lwg/issue1204)
* [N1984](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1984.pdf): Deducing the type of variable from its initializer expression (revision 4) (since b206[2011-05-03]; i.e. `auto`-typed variables)
	* with [CWG615](http://wg21.cmeerw.net/cwg/issue615): Incorrect description of variables that can be initialized
* [N1986](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1986.pdf): Delegating Constructors (revision 3) (since b311[2011-05-25])
* [N1987](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1987.htm): Adding "`extern template`" (version 2) (since b206[2011-05-03])
* [N2179](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2179.html): Language Support for Transporting Exceptions between Threads (since b538[2014-09-28]; i.e. `exception_ptr` and `current_exception`, etc)
	* with [LWG829](http://wg21.cmeerw.net/lwg/issue829): `current_exception` wording unclear about exception type
	* with [LWG1130](http://wg21.cmeerw.net/lwg/issue1130): `copy_exception` name misleading (i.e. `make_exception_ptr`; since b550[2014-11-04])
	* with [N3195](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3195.htm): From *Throws: Nothing* to `noexcept` (version 2)
* [N2235](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2235.pdf): Generalized Constant Expressions—Revision 5 (since b246[2011-09-23]; i.e. `constexpr`)
* [N2238](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2238.html): Minimal Unicode support for the standard library (revision 3) (since b253[2011-10-18])
* [N2239](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2239.html): A finer-grained alternative to sequence points (revised) (since b297[2012-03-27]; notably order of aggregate initialization, see also [CWG1030](http://wg21.cmeerw.net/cwg/issue1030))
* [N2240](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2240.html): Two missing traits: `enable_if` and `conditional`, [added specification when `B` is `false`](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b206[2011-05-03])
* [N2241](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2241.html): Diagnostics Enhancements for C++0x (Rev. 1), [reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b476[2014-02-16]; i.e. `<system_error>`)
	* with [LWG805](http://wg21.cmeerw.net/lwg/issue805): `posix_error::posix_errno` concerns (since b550[2014-11-04]; i.e. `errc`) 
* [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf): Proposed Wording for Variadic Templates (Revision 2) (since b251[2011-10-08])
* [N2244](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2244.html): Wording for `decay`, `make_pair` and `make_tuple` (since b206[2011-05-03])
* features from [N2246](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2246.html): 2 of the least crazy ideas for the standard library in C++0x (i.e. `next`/`prev`/`is_sorted_until`/`is_heap_until`)
	* `next`/`prev` (since b375[2013-01-22])
* [N2249](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2249.html): New Character Types in C++, [library part reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b253[2011-10-18])
* [N2255](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2255.html): Minor Modifications to the type traits Wording Revision 2, [reworded](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html) (since b206[2011-05-03])
* [N2258](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2258.pdf): Templates Aliases (since b433[2013-08-01])
* [N2259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2259.html): Specify header dependency for `<iostream>` (since b338[2012-09-13]; see also [LWG343](http://wg21.cmeerw.net/lwg/issue343))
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
* [N2351](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2351.htm): Improving `shared_ptr` for C++0x, Revision 2 (i.e. `make_shared` etc; since b529[2014-08-24])
* [N2431](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2431.pdf): A name for the null pointer: `nullptr` (revision 4) (since b206[2011-05-03]; compatible layer introduced since b204[2011-04-26])
* [N2437](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2437.pdf): Explicit Conversion Operator Draft Working Paper (revision 3) (since b260[2011-11-15])
* [N2439](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2439.htm): Extending move semantics to `*this` (revised wording) (since b591[2015-04-11])
* [N2442](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm): Raw and Unicode String Literals; Unified Proposal (Rev. 2)
	* unicode string literals used since b253[2011-10-18]
	* other features used since b434[2013-08-04]
* [N2530](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2530.html): Making It Easier to Use `std::type_info` as an Index in an Associative Container (since b468[2014-01-20]; i.e. `type_info::hash_code`)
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
	* [CWG339](http://wg21.cmeerw.net/cwg/issue339): Overload resolution in operand of `sizeof` in constant expression
* [N2657](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2008/n2657.htm): Local and Unnamed Types as Template Arguments (since b206[2011-05-03])
	* [CWG488](http://wg21.cmeerw.net/cwg/issue488): Local types, overload resolution, and template argument deduction
	* with [CWG765](http://wg21.cmeerw.net/cwg/issue765) above
* [N2659](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2659.htm): Thread-Local Storage (since b425[2013-07-08])
	* with [CWG810](http://wg21.cmeerw.net/cwg/issue810): Block-scope `thread_local` variables should be implicitly `static` (since b425[2013-07-08])
* [N2672](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm): Initializer List proposed wording (since b297[2012-03-27])
	* [CWG1030](http://wg21.cmeerw.net/cwg/issue1030): Evaluation order in initializer-lists used in aggregate initialization (since b297[2012-03-27]; see also [N2239](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2239.html))
* [N2680](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2680.pdf): Proposed Wording for Placement Insert (Revision 1) (since b286[2012-02-19])
* [N2709](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2709.html): Packaging Tasks for Asynchronous Execution (since b520[2014-07-23]; i.e. `packaged_task`)
* [N2756](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2756.htm): Non-static data member initializers (since b360[2013-04-29])
* [N2764](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2764.pdf): Forward declaration of enumerations (rev. 3) (since b658[2015-12-08])
* [N2844](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2844.html): Fixing a Safety Problem with Rvalue References: Proposed Wording (Revision 1) (since b206[2011-05-03])
	* [CWG1138](http://wg21.cmeerw.net/cwg/issue1138): Rvalue-ness check for rvalue reference binding is wrong (since b206[2011-05-03])
* [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf): New wording for C++0x Lambdas (rev. 2) (since b212[2011-05-27])
	* with [CWG765](http://wg21.cmeerw.net/cwg/issue765) above
* [N2930](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html): Range-Based For Loop Wording (Without Concepts) (since b316[2011-06-11])
* features from [N2982](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2982.pdf): Allocators post Removal of C++ Concepts (Rev 1)
	* `std::addressof` used since b288[2012-02-26]
	* `std::allocator_traits` used since b592[2015-04-19]
* [N3050](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3050.html): Allowing Move Constructors to Throw (Rev. 1) (since b319[2012-06-24]; i.e. `noexcept` and `std::move_if_noexcept`)
	* with [LWG1349](http://wg21.cmeerw.net/lwg/issue1349): `swap` should not throw
	* with [N3180](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3180.htm): More on `noexcept` for the Strings Library (since b329[2012-08-05])
	* with [N3279](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3279.pdf): Conservative use of `noexcept` in the Library (since b461[2013-12-23])
* [N3052](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3052.html): Converting Lambdas to Function Pointers (since b360[2012-12-07])
* features except in `<type_traits>` from [N3053](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3053.html): Defining Move Special Member Functions (since b230[2011-08-07])
	* with [LWG1309](http://wg21.cmeerw.net/lwg/issue1309): Missing expressions for Move/CopyConstructible
		* [LWG1283](http://wg21.cmeerw.net/lwg/issue1283): MoveConstructible and MoveAssignable need clarification of moved-from state 
* [N3143](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3143.html): Proposed wording for US 90 (since b206[2011-05-03]; i.e. `std::forward`)
* [N3189](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3189.htm): Observers for the three *handler functions* (since b550[2014-11-04])
* [N3272](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3272.htm): Follow-up on `override` control (since b311[2011-05-25])

## Tentatively applied

All adopted changes are confirmed being included in the newest working paper and would not be removed in future unless they are not in the working paper or published standard any longer.

Some C++11 features are not requried to reduce compatibility impact on implementations, but can be utilized when available, i.e. used **conditionally**:

* [LWG911](http://wg21.cmeerw.net/lwg/issue911): I/O streams and move/swap semantic (since b620[2015-08-01])
* [N2340](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2340.htm): C99 Compatibility : `__func__` and predeclared identifiers (revision 2) (since b638[2015-09-24])

The conformance of following clearer specification (and possible stronger restrictions to user code) or removal beyond C++11 are concerned and took into account:

* [CWG1227](http://wg21.cmeerw.net/cwg/issue1227): Mixing immediate and non-immediate contexts in deduction failure
* [CWG1376](http://wg21.cmeerw.net/cwg/issue1376): `static_cast` of temporary to rvalue reference
* [CWG1493](http://wg21.cmeerw.net/cwg/issue1493): Criteria for move-construction
* [CWG1570](http://wg21.cmeerw.net/cwg/issue1570): Address of subobject as non-type template argument
* [CWG1596](http://wg21.cmeerw.net/cwg/issue1596): Non-array objects as `array[1]`
* [CWG1629](http://wg21.cmeerw.net/cwg/issue1629): Can a closure class be a literal type?
* [CWG1672](http://wg21.cmeerw.net/cwg/issue1672): Layout compatibility with multiple empty bases
* [CWG1885](http://wg21.cmeerw.net/cwg/issue1885): Return value of a function is underspecified
* [N3436](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3436.html): `std::result_of` and SFINAE

The conformance of following clearer drafting specification (and possible stronger restrictions to user code) or removal beyond C++14 (with Ready state for proposed resolutions still not in the working paper when adopted, or open/drafting with the problems themselves) are concerned and took into account:

* [CWG1581](http://wg21.cmeerw.net/cwg/issue1581): When are constexpr member functions defined?
* [LWG2013](http://wg21.cmeerw.net/lwg/issue2013): Do library implementers have the freedom to add `constexpr`? (see also [here](http://stackoverflow.com/questions/22182432/is-gcc-considering-builtins-of-non-constant-expression-functions-to-be-constant))
* [LWG2072](http://wg21.cmeerw.net/lwg/issue2072): Unclear wording about capacity of temporary buffers
* [LWG2385](http://wg21.cmeerw.net/lwg/issue2385): `function::assign` allocator argument doesn't make sense

Beyond C++11 core and library features used **conditionally**:

* [CWG616](http://wg21.cmeerw.net/cwg/issue616): Definition of “indeterminate value” (since b663[2016-01-11]) (see also [CWG1213](http://wg21.cmeerw.net/cwg/issue1213))
	* without [CWG129](http://wg21.cmeerw.net/cwg/issue129): Stability of uninitialized auto variables
	* without [CWG240](http://wg21.cmeerw.net/cwg/issue240): Uninitialized values and undefined behavior (see also [CWG129](http://wg21.cmeerw.net/cwg/issue129))
		* without [WG14/DR338](http://www.open-std.org/jtc1/sc22/wg14/www/docs/dr_338.htm)
	* without [CWG312](http://wg21.cmeerw.net/cwg/issue312): “use” of invalid pointer value not defined (see also [CWG623](http://wg21.cmeerw.net/cwg/issue623))
	* without [CWG623](http://wg21.cmeerw.net/cwg/issue623): Use of pointers to deallocated storage (see also [CWG312](http://wg21.cmeerw.net/cwg/issue623))
* [CWG1558](http://wg21.cmeerw.net/cwg/issue1558): Unused arguments in alias template specializations (since b653[2015-11-25]; see also [CWG1430](http://wg21.cmeerw.net/cwg/issue1430), [CWG1520](http://wg21.cmeerw.net/cwg/issue1520) and [CWG1554](http://wg21.cmeerw.net/cwg/issue1554))
* [LWG2285](http://wg21.cmeerw.net/lwg/issue2285): `make_reverse_iterator` (since b595[2015-05-01])
* [N3478](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3478.html): Core Issue 1512: Pointer comparison vs qualification conversions (since b562[2014-12-22])
	* [CWG73](http://wg21.cmeerw.net/cwg/issue73): Pointer equality 
	* [CWG1512](http://wg21.cmeerw.net/cwg/issue1512): Pointer comparison vs qualification conversions
* [N3493](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3493.html): Compile-time integer sequences (since b589[2015-04-03])
* [N3655](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3655.pdf): TransformationTraits Redux, v2 (since b595[2015-05-01])
* [N3656](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3656.htm): `make_unique` (Revision 1) (since b617[2015-07-23])
* [N3671](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3671.html): Making non-modifying sequence operations more robust: Revision 2 (since b627[2015-08-30])
* [N4169](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4169.html): A proposal to add `invoke` function template (Revision 1) (since b617[2015-07-23])
* [N4200](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4200.htm): Feature-testing recommendations for C++ (since b591[2015-04-15]; i.e. `__has_cpp_attribute`, etc)
* [N4389](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4389.html): Wording for `bool_constant`, revision 1 (since b617[2015-07-23])
* [N4535](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4535.html): Feature-testing preprocessor predicates for C++17 (i.e. `__has_include` and `__has_cpp_attribute`, see below)
	* `__has_cpp_attribute` adopted, see also [N4200](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4200.htm) above
	* Note some Clang++ extensions are also **conditionally** supported (considered for conditional inclusion) previously
		* `__has_attribute` since b431[2013-07-23]
		* `__has_extension` and `__has_feature` since b484[2013-03-09]
		* `__has_builtin` since b535[2014-09-14]

## Tentatively not applied

The following changes about standard library are not depended on, but were considered some replacements have been used as forcing the requirements for implementations:

* [N4002](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4002.pdf): Cleaning‐up `noexcept` in the Library

These post-C++14 library features are **not** depended on **currently** (revised b675[2016-02-26]) but direct replacement (to be used **conditionally** once the draft standard is approved) is provided in YBase:

* [N3911](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3911.pdf): TransformationTrait Alias `void_t` (replaced by `ystdex::void_t`, with workaround for [CWG1558](http://wg21.cmeerw.net/cwg/issue1558); see also [N3843](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3843.pdf) for motivation)
* [N4277](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4277.html): TriviallyCopyable `reference_wrapper` (Revision 1) (replaced by `ystdex::lref`)
* [N4280](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4280.pdf): Non-member `size()` and more (Revision 2) (adopted by WP 2014-11; replaced by `size`, `empty` and `data` in namespace `ystdex`, also `ystdex::range_size` with addtional interface for `std::initializer_list`)
* [N4436](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4436.pdf): Proposing Standard Library Support for the C++ Detection Idiom (partially replaced by `is_detected`, `detected_t`, `detected_or`, `detected_or_t`, `is_detected_exact` and `is_detected_convertile` in namespace `ystdex`)

These post-C++03 resolutions are **not** depended on **currently** (revised b674[2016-02-25]) but confirmed still being compatible:

* [CWG446](http://wg21.cmeerw.net/cwg/issue446): Does an lvalue-to-rvalue conversion on the "`?`" operator produce a temporary?
	* [CWG86](http://wg21.cmeerw.net/cwg/issue86): Lifetime of temporaries in query expressions
* [CWG462](http://wg21.cmeerw.net/cwg/issue462): Lifetime of temporaries bound to comma expressions
* [CWG468](http://wg21.cmeerw.net/cwg/issue468): Allow `::template` outside of templates
* [CWG475](http://wg21.cmeerw.net/cwg/issue475): When is `std::uncaught_exception()` `true`? (take 2)
* [CWG569](http://wg21.cmeerw.net/cwg/issue569): Spurious semicolons at namespace scope should be allowed
* [CWG573](http://wg21.cmeerw.net/cwg/issue573): Conversions between function pointers and `void*` (see also [CWG195](http://wg21.cmeerw.net/cwg/issue195)/[CWG1120](http://wg21.cmeerw.net/cwg/issue1120))
* [CWG1120](http://wg21.cmeerw.net/cwg/issue1120): `reinterpret_cast` and `void*` (depends on [CWG573](http://wg21.cmeerw.net/cwg/issue573))
* [CWG1164](http://wg21.cmeerw.net/cwg/issue1164): Partial ordering of `f(T&)` and `f(T&&)`
* [CWG1207](http://wg21.cmeerw.net/cwg/issue1207): Type of class member in trailing-return-type
* [CWG1213](http://wg21.cmeerw.net/cwg/issue1213): Array subscripting and xvalues (see also [CWG616](http://wg21.cmeerw.net/cwg/issue616))
* [CWG1301](http://wg21.cmeerw.net/cwg/issue1301): Value initialization of union
	* [CWG1324](http://wg21.cmeerw.net/cwg/issue1324): Value initialization and defaulted constructors
	* [CWG1368](http://wg21.cmeerw.net/cwg/issue1368): Value initialization and defaulted constructors (part 2)
* [CWG1402](http://wg21.cmeerw.net/cwg/issue1402): Move functions too often deleted
	* [CWG1491](http://wg21.cmeerw.net/cwg/issue1491): Move construction and rvalue reference members
* [CWG1412](http://wg21.cmeerw.net/cwg/issue1412): Problems in specifying pointer conversions
* [CWG1579](http://wg21.cmeerw.net/cwg/issue1579): Return by converting move constructor
* [CWG1591](http://wg21.cmeerw.net/cwg/issue1591): Deducing array bound and element type from initializer list
* [CWG1693](http://wg21.cmeerw.net/cwg/issue1693): Superfluous semicolons in class definitions (depends on [CWG569](http://wg21.cmeerw.net/cwg/issue569))
* [CWG1875](http://wg21.cmeerw.net/cwg/issue1875): Reordering declarations in class scope
* [CWG1952](http://wg21.cmeerw.net/cwg/issue1952): Constant expressions and library undefined behavior
* [LWG281](http://wg21.cmeerw.net/lwg/issue281): `std::min()` and `max()` requirements overly restrictive
* [LWG283](http://wg21.cmeerw.net/lwg/issue283): `std::replace()` requirement incorrect/insufficient
* [LWG387](http://wg21.cmeerw.net/lwg/issue387): `std::complex` over-encapsulated
* [LWG497](http://wg21.cmeerw.net/lwg/issue497): meaning of `numeric_limits::traps` for floating point types
* [LWG531](http://wg21.cmeerw.net/lwg/issue531): array forms of unformatted input functions (i.e. for `istream::get`)
* [LWG551](http://wg21.cmeerw.net/lwg/issue551): `<ccomplex>`
* [LWG566](http://wg21.cmeerw.net/lwg/issue566): array forms of unformatted input function undefined for zero-element arrays (i.e. for `istream::get`)
* [LWG576](http://wg21.cmeerw.net/lwg/issue576): `find_first_of` is overconstrained
* [LWG578](http://wg21.cmeerw.net/lwg/issue578): purpose of hint to `allocator::allocate()`
* [LWG586](http://wg21.cmeerw.net/lwg/issue586): string inserter not a formatted function
* [LWG593](http://wg21.cmeerw.net/lwg/issue593): `__STDC_CONSTANT_MACROS`
* [LWG619](http://wg21.cmeerw.net/lwg/issue619): Longjmp wording problem
* [LWG643](http://wg21.cmeerw.net/lwg/issue643): Impossible "as if" clauses
* [LWG646](http://wg21.cmeerw.net/lwg/issue646): `const` incorrect `match_result` members
* [LWG659](http://wg21.cmeerw.net/lwg/issue659): istreambuf_iterator should have an `operator->()`
* [LWG776](http://wg21.cmeerw.net/lwg/issue776): Undescribed assign function of `std::array` (i.e. `array::fill`)
* [LWG779](http://wg21.cmeerw.net/lwg/issue779): Resolution of [#283](http://wg21.cmeerw.net/lwg/issue283) incomplete
* [LWG787](http://wg21.cmeerw.net/lwg/issue787): complexity of `binary_search`
* [LWG807](http://wg21.cmeerw.net/lwg/issue807): `tuple` construction should not fail unless its element's construction fails
* [LWG844](http://wg21.cmeerw.net/lwg/issue844): `complex` `pow` return type is ambiguous
* [LWG848](http://wg21.cmeerw.net/lwg/issue848): Missing std::hash specializations for `std::bitset`/`std::vector<bool>`
* [LWG850](http://wg21.cmeerw.net/lwg/issue850): Should `shrink_to_fit` apply to `std::deque`? (i.e. `deque::shrink_to_fit`)
* [LWG852](http://wg21.cmeerw.net/lwg/issue852): unordered containers `begin(n)` mistakenly `const`
* [LWG900](http://wg21.cmeerw.net/lwg/issue900): Stream move-assignment
* [LWG1071](http://wg21.cmeerw.net/lwg/issue1071): `is_bind_expression` should derive from `integral_constant<bool>`
* [LWG1402](http://wg21.cmeerw.net/lwg/issue1402): `nullptr` constructors for smart pointers should be `constexpr`
* [LWG2112](http://wg21.cmeerw.net/lwg/issue2112): User-defined classes that cannot be derived from (i.e. `is_final`)
* [LWG2247](http://wg21.cmeerw.net/lwg/issue2247): Type traits and `std::nullptr_t` (i.e. `is_null_pointer`)
* [LWG2466](http://wg21.cmeerw.net/lwg/issue2466): `allocator_traits::max_size()` default behavior is incorrect
* [N1981](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1981.html): Uniform Use of `std::string` Revision 1
* [N1990](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1990.htm): Proposed Text for `minmax` (N1840) (i.e. `minmax` and `minmax_element` in `<algorithm>`)
* [N1991](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1991.htm): Proposed Text for `defaultfloat` (N1842) (i.e. `defaultfloat` in `<ios>`)
* [N2007](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2007.html): Proposed Library Additions for Code Conversion
* [N2111](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2111.pdf): Random Number Generation in C++0X: A Comprehensive Proposal, version 4
	* with [LWG609](http://wg21.cmeerw.net/lwg/issue609): missing `static const`
* [N2253](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2253.html): Extending `sizeof` to apply to non-static data members without an object (revision 1)
* [N2292](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2292.html): Standard Library Applications for Deleted Functions
* [N2308](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2308.html): Adding allocator support to `std::function` for C++0x, [with modification](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
* [N2321](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2321.html): Enhancing the `time_get` facet for POSIX® compatibility, Revision 2
* [N2353](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2353.html): A Specification for `vector<bool>`
* [N2547](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2547.htm): Allow atomics use in signal handlers
* [N2554](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2554.pdf): The Scoped Allocator Model (Rev 2)
* [N2760](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2760.htm): Input/Output Library Thread Safety
* [N2765](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2765.pdf): User-defined Literals (aka. Extensible Literals (revision 5))
* [N2782](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2782.htm): C++ Data-Dependency Ordering: Function Annotation (i.e. `[[carries_dependency]]`)
* N3026
	* [CWG408](http://wg21.cmeerw.net/cwg/issue408): `sizeof` applied to unknown-bound array `static` data member of template
	* [CWG490](http://wg21.cmeerw.net/cwg/issue490): Name lookup in `friend` declarations
	* [CWG722](http://wg21.cmeerw.net/cwg/issue722): Can `nullptr` be passed to an ellipsis?
	* [CWG734](http://wg21.cmeerw.net/cwg/issue734): Are unique addresses required for namespace-scope variables?
	* [CWG935](http://wg21.cmeerw.net/cwg/issue935): Missing overloads for character types for user-defined literals
	* [CWG1000](http://wg21.cmeerw.net/cwg/issue1000): Mistaking member `typedef`s for constructors
* [N3059](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3059.pdf): Proposal to simplify `pair` (rev 5.2) (i.e. `piecewise_construct_t`, etc.)
	* [LWG1321](http://wg21.cmeerw.net/lwg/issue1321): `scoped_allocator_adaptor` `construct` and `destroy` don't use `allocator_traits`
* [N3843](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3843.pdf): A SFINAE-Friendly `std::common_type`
* [N4446](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4446.html): The missing INVOKE related trait (i.e. `is_callable`)
* [N4510](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4510.html): Minimal incomplete type support for standard containers, revision 4 (adopted by WP 2015-05; however, **similar requirements for associative containers (not proposed yet) are required**, see [here (zh-CN)](Development.zh-CN.md))
* [P0096R0](http://www.open-std.org/JTC1/SC22/WG21/docs/papers/2015/p0096r0.html): Feature-testing recommendations for C++ (see [EWG22](http://wg21.cmeerw.net/ewg/issue22) and [N4200](http://open-std.org/JTC1/SC22/WG21/docs/papers/2014/n4200.htm))

