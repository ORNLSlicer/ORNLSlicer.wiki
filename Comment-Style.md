# Commenting
Comments are one critical part of readability and maintainability. Everyone knows they should comment their code, and so should you. When writing comments, write them as English prose, which means they should use proper capitalization, punctuation, etc. Aim to describe what the code is trying to do and why, not how it does it at a micro level.  The following is an example of obvious commenting and is also an example of what not to do.  The comments don't fundamentally explain what the purpose of the code is.

```c++
// get the country code
$country_code = get_country_code($_SERVER['REMOTE_ADDR']);
 
// if country code is US
if ($country_code == 'US') {
 
    // display the form input for state
    echo form_input_state();
}
```

## Class
Classes are one fundamental part of a good object oriented design. As such, a class definition should have a comment block that explains what the class is used for and how it works. Every non-trivial class is expected to have a doxygen comment block.  Trivial classes in general are classes that are data structs or utility classes such as those containing static functions.

## Function
Function defined in a class (as well as any global functions) should also be documented properly. A quick note about what it does and a description of the borderline behaviour is all that is necessary here (unless something particularly tricky or insidious is going on). The hope is that people can figure out how to use your interfaces without reading the code itself.

Good things to talk about here are what happens when something unexpected happens: does the method return null? Abort? Format your hard disk? Eat your cat?

## Comment Formatting
In general, prefer C++ style and Qt style comments (`//` for normal comments, `///` for doxygen documentation comments, `/**`! and `//!` for Qt comments). They take less space, require less typing, don’t have nesting problems, etc. There are a few cases when it is useful to use C style ( `/* */` ) comments however:

1. When writing C code: Obviously if you are writing C code, use C style comments.
1. When writing a header file that may be #included by a C source file.
1. When writing a source file that is used by a tool that only accepts C style comments.

Commenting out large blocks of code is discouraged, but if you really have to do this (for documentation purposes or as a suggestion for debug printing), use `#if 0` and `#endif`. These nest properly and are better behaved in general than C style comments.

## Doxygen use in documentation comments
Include descriptive paragraphs for all public interfaces (public classes, member and non-member functions). Don’t just restate the information that can be inferred from the API name. The first sentence (or a paragraph beginning with `\brief`) is used as an abstract. Put detailed discussion into separate paragraphs.

To refer to parameter names inside a paragraph, use the `\p` name command. Don’t use the `\arg` name command since it starts a new paragraph that contains documentation for the parameter.

Wrap non-inline code examples in `\code` ... `\endcode`.
To document a function parameter, start a new paragraph with the `\param` name command. If the parameter is used as an out or an in/out parameter, use the `\param [out]` name or `\param [in,out]` name command, respectively.

To describe function return value, start a new paragraph with the `\returns` command.

A minimal documentation comment:

```
/// Sets the xyzzy property to \p Baz.
void setXyzzy(bool Baz);
```

A documentation comment that uses all Doxygen features in a preferred way:

```c++
/**
 * \brief Does foo and bar.
 *
 * Does not do foo the usual way if \p Baz is true.
 *
 * Typical usage:
 * \code
 *   fooBar(false, "quux", Res);
 * \endcode
 *
 * \param Quux kind of foo to do.
 * \param [out] Result filled with bar sequence on foo success.
 *
 * \returns true on success.
 */
bool fooBar(bool Baz, StringRef Quux, std::vector<int> &Result);
```

Don’t duplicate the documentation comment in the header file and in the implementation file. Put the documentation comments for public APIs into the header file. Documentation comments for private APIs can go to the implementation file. In any case, implementation files can include additional comments (not necessarily in Doxygen markup) to explain implementation details as needed.
