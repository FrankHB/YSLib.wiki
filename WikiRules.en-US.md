# General

## Scope

This document describes a set of rules for creating and maintaining documentations or some other kinds of materials, which is not project-specific. This document is also self-conforming to these rules.

## Notation

Terms are emphasized at first appearence in *italic*.

## Terms and definitions

### Resources

Contents of materials are split as *resources* (e.g. [*files*](http://en.wikipedia.org/wiki/Computer_file)) in possibly nested *namespaces* (e.g. [*directories*](http://en.wikipedia.org/wiki/Directory_%28computing%29)). A namespace is also considered as a resource for convenience.

### Paths and identifiers

A *path* is used to identifying or locating a resource, which can be in various forms (e.g. filesystem [*path*](http://en.wikipedia.org/wiki/Path_%28computing%29) or [*URL*](http://en.wikipedia.org/wiki/Uniform_resource_locator)).

A path may have several *components* denoting different *levels* of namespace or the last level non-namespace resource.

An *empty path* is a path without any components.

A path with more than one components shall have syntactic *separators* (e.g. a slash(`/`) or whitespace) to split different components.

An *identifier* is a path with exactly one components without any separators, which can be used to differentiate resources in the same namespace or to collectively name some sets of resources in various namespaces.

A resource may be denoted with not necessarily the unique identifier or path. However, all resources this document discussed below are named.

## Languages

English wording documentation is intended to be conforming to [the ISO/IEC directive, part 3](http://std.dkuug.dk/jtc1/sc22/wg9/isodir3.pdf). Note the use of modal verbs is distinct with [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt). For RFC documents, RFC 2119 is preferred, but not necessary with the case clarification (i.e. [RFC 8174](https://tools.ietf.org/html/rfc8174)) for documents published earlier than RFC 8174 due to compatibility issues.

### Editions in languages

A set of documentation may be in one (natural) language. The [IETF language tag](http://en.wikipedia.org/wiki/IETF_language_tag) with at least one subtag and additional prefix dot(`.`) shall be placed in the end of identifier of the resource before the dot and the extension name (if any). Otherwise the documentation shall be in multiple languages or without text contents (e.g. containing only ideographic images), and no language code shall be in the identifier of the resource.

When the additional dot and tag is removed, all different resource with same names shall refer to the same set of contents only in different languages, or at least one of them shall be *incomplete* which means to be *completed* as in former case. The resource is one *edition* in the specific language of the documentation.

Unless explicitly specified, when the meaning is in conflict for multiple editions in different languages, the complete one shall be valid over others. If there are no only one complete edition, the validity is specified in following order:

* `en-US`
* `en`
* `zh-CN`
* `zh`

If no one edition in above languages is complete, the documentation is defective.

A language tag may be used to annotate one or more words in text. An annotation of such use is a *language tag annotation*, which consists of a tag combined with one pair of enclosing parentheses (namely, `(` and `)`).

[Hyperlinks](https://en.wikipedia.org/wiki/Hyperlink) in pages should preferrably link to localized contents corresponding to the language or one of the major languages used in the page (if any) when suitable. If contents of the linked target is in other languages (esp. when there are more than one semantically identical editions in multiple languages), at least one language tag for majority of the contents should be noted subsequent to the hyperlink; otherwise, the tag should be omitted. For compatibility of client programs, each link of [URI](https://en.wikipedia.org/wiki/URI) should be encoded in form of normalized [Percent-Encoding in RFC 3986](https://tools.ietf.org/html/rfc3986#section-2.1).

Additionally, several hyperlinks are normalized with same form for specific language. Currently the rule consists of following cases:

* For [Chinese Wikipedia(zh-CN)](https://zh.wikipedia.org/zh-cn), the link shall following the rule in [the language conversion help page(zh-CN)], with small letter "cn" in the link.

### Grammartical notes

The following grammartical forms of English (with `en` or `en-US` tags) are considered idiomatic and application of such forms may be preferred:

* [bare passive clause](http://en.wikipedia.org/wiki/English_passive_voice#Additional_passive_constructions) omitting the auxiliary verb for short descriptive notes (e.g. commit messages in repositories and assertions messages in programs)
* [zero article](https://en.wikipedia.org/wiki/Zero-marking_in_English#Zero_article) for singular form of a countable noun denoting a specialized term being referenced, usually used in a terse-style title or in a list term (like this line)

# Format-specific rules

## Text files

Unless otherwise specified, all text files should be encoded as UTF-8 with [BOM](http://en.wikipedia.org/wiki/Byte_order_mark) enabled.

Any use of encoding which may not be converted verbatim and losslessly in binary form to UTF-8 shall be explicit specified in documantation.

BOM should be omitted for text files dedicated to tools without capability of properly handling it. Otherwise, BOM shall be used as possible when it can clarify the encoding being used.

Unless definitely intended and explictly specified in documentation, newlines shall be consistent. Default use of newline is [CR+LF](http://en.wikipedia.org/wiki/CRLF).

Two subsequent newlines indicates an [EOF](http://en.wikipedia.org/wiki/End-of-file) logically. Subsequent newlines out of verbatim quoted text (including source code) should only be used at EOF.

Except at the first of line, each word which consists of [alphanumeric](http://en.wikipedia.org/wiki/Alphanumeric) characters should be seperated by a single space character(U+0020) with other words.

No [space characters](http://en.wikipedia.org/wiki/Space_characters#Spaces_in_Unicode) should be at [EOL](http://en.wikipedia.org/wiki/End-of-line).

To keep the semantics rules clear, use [horizontal tab character(U+0009)](http://en.wikipedia.org/wiki/Tab_key#Tab_characters) instead of [other spaces(i.e. U+0020)](http://en.wikipedia.org/wiki/Space_%28punctuation%29) to indent, unless the text is verbatim quoted.

## [Markdown](http://en.wikipedia.org/wiki/Markdown)

Names of markdown files should be with `.md` extension.

### Dialects

Unless explicitly specified elsewhere, only common dialects are to be used. Currently this should be [GFM](https://help.github.com/articles/github-flavored-markdown). And if the content may be presented on [Bitbucket](https://bitbucket.org) wiki, more strict rules applies, notably [there is currently no inline HTML support](https://bitbucket.org/site/master/issue/6930/support-some-or-all-html-in-markdown-bb).

### Syntactic restrictions

As text files, markdown files shall obey the same rules above. The indentation rule is necessary to avoid some compatibility issues, e.g. [this](https://bitbucket.org/site/master/issue/7748/markdown-nested-lists-not-working-bb-8925).

As specified, reserved characters defined by RFC 3986 should be percentage-encoded. Notably, the parentheses(`()`) in hyperlinks shall be encoded to make it more fault-tolerent for some editors.

Headers should be prefixed by `#`s.

For sake of compact annotation representation, there should be no redundant characters allowed between the annotated words and annotation (esp. [whitespace characters](https://en.wikipedia.org/wiki/Whitespace_character)), even there are whitespaces in the words. The annotation in this rule includes any language tag annotation defined in previous subclause.

The whitespace rules in the language annotation is also

# Cross references

This document is used by the YSLib project. It may be also referenced by other repositories. 

**Except for the following list, do not edit unless ultimately necessary.**

Known refereced by:

* [Programing Language Documentations](https://github.com/FrankHB/pl-docs) by FrankHB

