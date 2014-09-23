# Introduction #

This is the page concerning which subset of the standard features could be used in this project.

Several C++11(ISO/IEC 14882:2011) features are used since 2011-05-03, build 206 and All C++03 features conflicted with C++11 are forbidden.

C++11 is now default to conform.

However, the codebase is still largely based on C++03(ISO/IEC 14882:2003).

Following are the features introduced explicitly to clearify dependences on the language implementations.

# Details #

C++11 core language features and headers below now could be used.

See Documentation::Designation[Designation.txt, zh-CN] @ 1.3.2.1 .

Updated in 2011-05-03:

  * N1720: Proposal to Add Static Assertions to the Core Language (Revision 3)
  * N1811: Adding the `long long` type to C++ (Revision 3)
  * N1757: Right Angle Brackets (Revision 1)
  * N1836: Draft Technical Report on C++ Library Extensions (Built-in type traits)
  * `auto`-typed variables from N1984: Deducing the type of variable from its initializer expression (revision 4)
  * N1987: Adding "extern template" (version 2)
  * N2343: Decltype (revision 7)
  * N2844: Fixing a Safety Problem with Rvalue References: Proposed Wording (Revision 1)
    * CWG1138: Rvalue-ness check for rvalue reference binding is wrong
  * N2927: New wording for C++0x Lambdas (rev. 2)
  * `<type_traits>`
  * `<tuple>`
  * `<unordered_map>`
  * `<unordered_set>`
  * `<utility>`

Updated in 2011-05-05:

  * N2242: Proposed Wording for Variadic Templates (Revision 2) (Cancelled in 2011-05-07)
  * N2346: Defaulted and Deleted Functions
  * N2541: New Function Declarator Syntax Wording

Updated in 2011-06-14:

  * `<array>`
  * `<forward_list>`

Updated in 2011-07-05:

  * N2431: A name for the null pointer: `nullptr` (revision 4)

Updated in 2011-09-23:

  * N2235: Generalized Constant Expressions—Revision 5

Updated in 2011-10-08:

  * N2242: Proposed Wording for Variadic Templates (Revision 2)

Updated in 2011-10-18:

  * N2249: New Character Types in C++
  * Unicode string literals from N2442: Raw and Unicode String Literals; Unified Proposal (Rev. 2)

Updated in 2011-11-04:

  * N1653: Working draft changes for C99 preprocessor synchronization

Updated in 2011-11-17:

  * N2437: Explicit Conversion Operator Draft Working Paper (revision 3)

Updated in 2011-11-19:

  * N2347: Strongly Typed Enums (revision 3)

Updated in 2012-03-07:

  * `<chrono>`

Updated in 2012-03-27:

  * N2672: Initializer List proposed wording

Updated in 2012-04-08 (only for implementation in platform MinGW32):

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-05-25:

  * N1986: Delegating Constructors (revision 3)
  * N3272: Follow-up on `override` control

Updated in 2012-06-11:

  * N2930: Range-Based For Loop Wording (Without Concepts)

Updated in 2012-07-25 (for all supported implementations):

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-12-08:

  * N3053: Defining Move Special Member Functions (since b230[2011-08-07])
  * N3052: Converting Lambdas to Function Pointers (since b360[2012-12-07])

Updated in 2013-05-05:

  * N2756: Non-static data member initializers (since b360[2013-04-29])

Updated in 2013-07-11:

  * N2535: Namespace Association ("`inline namespace`") (since b427[2013-07-11])

Updated in 2013-08-01:

  * N2258: Templates Aliases (since b433[2013-08-01])

Updated in 2014-02-05:

  * CWG226: Default template arguments for function templates (since b387[2013-03-11])

Updated in 2014-02-16:

  * `<system_error>`

