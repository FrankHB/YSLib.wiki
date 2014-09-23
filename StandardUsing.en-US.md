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

  * [N1720](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1720.html): Proposal to Add Static Assertions to the Core Language (Revision 3)
  * [N1757](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1757.html): Right Angle Brackets (Revision 1)
  * [N1811](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1811.pdf): Adding the `long long` type to C++ (Revision 3)
  * [N1836](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1836.pdf): Draft Technical Report on C++ Library Extensions (Built-in type traits)
  * `auto`-typed variables from [N1984](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1984.pdf): Deducing the type of variable from its initializer expression (revision 4)
  * [N1987](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1987.htm): Adding "extern template" (version 2)
  * [N2343](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2343.pdf): Decltype (revision 7)
  * [N2844](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2844.html): Fixing a Safety Problem with Rvalue References: Proposed Wording (Revision 1)
    * [CWG1138](http://wg21.cmeerw.net/cwg/issue1138): Rvalue-ness check for rvalue reference binding is wrong
  * [N2927](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf): New wording for C++0x Lambdas (rev. 2)
  * `<type_traits>`
  * `<tuple>`
  * `<unordered_map>`
  * `<unordered_set>`
  * `<utility>`

Updated in 2011-05-05:

  * [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf): Proposed Wording for Variadic Templates (Revision 2) (Cancelled in 2011-05-07)
  * [N2346](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2346.htm): Defaulted and Deleted Functions
  * [N2541](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2541.htm): New Function Declarator Syntax Wording

Updated in 2011-06-14:

  * `<array>`
  * `<forward_list>`

Updated in 2011-07-05:

  * [N2431](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2431.pdf): A name for the null pointer: `nullptr` (revision 4)

Updated in 2011-09-23:

  * [N2235](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2235.pdf): Generalized Constant Expressions—Revision 5

Updated in 2011-10-08:

  * [N2242](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf): Proposed Wording for Variadic Templates (Revision 2)

Updated in 2011-10-18:

  * [N2249](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2249.html): New Character Types in C++
  * Unicode string literals from [N2442](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm): Raw and Unicode String Literals; Unified Proposal (Rev. 2)

Updated in 2011-11-04:

  * [N1653](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1653.htm): Working draft changes for C99 preprocessor synchronization

Updated in 2011-11-17:

  * [N2437](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2437.pdf): Explicit Conversion Operator Draft Working Paper (revision 3)

Updated in 2011-11-19:

  * [N2347](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2347.pdf): Strongly Typed Enums (revision 3)

Updated in 2012-03-07:

  * `<chrono>`

Updated in 2012-03-27:

  * [N2672](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm): Initializer List proposed wording

Updated in 2012-04-08 (only for implementation in platform MinGW32):

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-05-25:

  * [N1986](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1986.pdf): Delegating Constructors (revision 3)
  * [N3272](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3272.htm): Follow-up on `override` control

Updated in 2012-06-11:

  * [N2930](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html): Range-Based For Loop Wording (Without Concepts)

Updated in 2012-07-25 (for all supported implementations):

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-12-08:

  * [N3053](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3053.html): Defining Move Special Member Functions (since b230[2011-08-07])
  * [N3052](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3052.html): Converting Lambdas to Function Pointers (since b360[2012-12-07])

Updated in 2013-05-05:

  * [N2756](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2756.htm): Non-static data member initializers (since b360[2013-04-29])

Updated in 2013-07-11:

  * [N2535](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2535.htm): Namespace Association ("`inline namespace`") (since b427[2013-07-11])

Updated in 2013-08-01:

  * [N2258](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2258.pdf): Templates Aliases (since b433[2013-08-01])

Updated in 2014-02-05:

  * [CWG226](http://wg21.cmeerw.net/cwg/issue226): Default template arguments for function templates (since b387[2013-03-11])

Updated in 2014-02-16:

  * `<system_error>`

Updated in 2014-09-23:

  * `cbegin` / `cend` / `crbegin` / `crend` from [N1913](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1913.pdf): A Proposal to Improve `const_iterator` Use (version 2) (since b206[2011-05-03])
  * [LWG534](http://wg21.cmeerw.net/lwg/issue534): Missing basic_string members  (since b315[2012-06-08])
  * Raw string literals from [N2442](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm): Raw and Unicode String Literals; Unified Proposal (Rev. 2) (since b434[2013-08-04])
  * [LWG1040](http://wg21.cmeerw.net/lwg/issue1040): Clarify possible sameness of associative container's iterator and `const_iterator` (since b496[2014-05-01])
  * `<future>` (since b520[2014-07-23])
  * [N2350](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2350.pdf): Container `insert`/`erase` and iterator constness (Revision 1) (since b531[2014-08-31])
  * [N2764](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2764.pdf): Forward declaration of enumerations (rev. 3) (since b538[2014-09-23])

