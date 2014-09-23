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

  * Static assertions(N1720)
  * `long long`(N1811)
  * Right angle brackets(N1757)
  * Built-in type traits(N1836)
  * `auto`-typed variables(N1984)
  * Extern templates(N1987)
  * Declared type of an expression(N2343)
  * Rvalue references v2.1(N2844+, CWG defect 1138)
  * Lambda expressions and closures v1.1(N2927) 
  * `<type_traits>`
  * `<tuple>`
  * `<unordered_map>`
  * `<unordered_set>`
  * `<utility>`

Updated in 2011-05-05:

  * Variadic templates(N2242)(Cancelled in 2011-05-07)
  * Defaulted and deleted functions(N2346)
  * New function declaration syntax for deduced return types(N2541)

Updated in 2011-06-14:

  * `<array>`
  * `<forward_list>`

Updated in 2011-07-05:

  * `nullptr`(N2431)

Updated in 2011-09-23:

  * Generalized constant expressions(N2235)

Updated in 2011-10-08:

  * Variadic templates v0.9(N2242)

Updated in 2011-10-18:

  * New character types(N2249)
  * Unicode string literals(N2442)

Updated in 2011-11-04:

  * C99 preprocessor(N1653)

Updated in 2011-11-17:

  * Explicit conversion operators(N2437)

Updated in 2011-11-19:

  * Strongly-typed enums(N2347)

Updated in 2012-03-07:

  * `<chrono>`

Updated in 2012-03-27:

  * N2672: Initializer List proposed wording

Updated in 2012-04-08(only for implementation in platform MinGW32):

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-05-25:

  * Delegating constructors(N1986)
  * Explicit virtual overrides v1.0(N3272)

Updated in 2012-06-11:

  * Range-based for(N2930)

Updated in 2012-07-25:

  * `<atomic>`
  * `<condition_variable>`
  * `<mutex>`
  * `<thread>`

Updated in 2012-12-08:

  * RValue Reference v3.0(N3053) (since b230[2011-08-07])
  * Converting Lambdas to Function Pointers(N3052) (since b360[2012-12-07])

Updated in 2013-05-05:

  * Non-static data member initializers(N2756) (since b360[2013-04-29])

Updated in 2013-07-11:

  * Inline namespaces(N2535) (since b427[2013-07-11])

Updated in 2013-08-01:

  * Template aliases(N2258) (since b433[2013-08-01])

Updated in 2014-02-05:

  * Default template arguments for function templates(DR226) (since b387[2013-03-11])

Updated in 2014-02-16:

  * `<system_error>`

