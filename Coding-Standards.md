This page describes the current coding standards for ORNL Slicer 2. These guidelines are necessary in order to make sure that code is consistent and more time can be spent on developing the code instead of formatting it.

# C++ Standard
ORNL Slicer 2 is currently written using C++11 conforming code. Code is expected to be standard, portable, and modern C++11 code. Avoid unnecessary vendor-specific extensions.

## Files
### include style

At the top of the file (after the header guard if working on a header file), a minimal list of #includes required by the file should be listed. We prefer these #includes to be listed in this order:

1. Main Module Header
1. System includes
1. Includes from 3d party libaries
1. Local includes

and each category should be sorted lexicographically by the full path.

The Main Module Header file applies to `.cpp` files which implement an interface defined by a `.h` file. This #include should always be included first regardless of where it lives on the file system. By including a header file first in the `.cpp` files that implement the interfaces, we ensure that the header does not have any hidden dependencies which are not explicitly #included in the header, but should be. It is also a form of documentation in the `.cpp` file to indicate where the interfaces it implements are defined.

### Self-containing Headers
Header files should be self-contained (compile on their own) and end in `.h`. Non-header files that are meant for inclusion should end in `.inc` and be used sparingly.

A header should have header guards and include all other headers it needs. In general, a header should be implemented by one or more `.cpp` files. Each of these `.cpp` files should include the header that defines their interface first.

The preferred ordering for privacy sections in headers is public, protected, then private. The preferred ordering for each privacy section is functions then member variables.

## `#include` as Little as Possible
`#include` hurts compile time performance and RAM usage. Don’t do it unless you have to, especially in header files.

But wait! Sometimes you need to have the definition of a class to use it, or to inherit from it. In these cases go ahead and `#include` that header file. Be aware however that there are many cases where you don’t need to have the full definition of a class. If you are using a pointer or reference to a class, you don’t need the header file. If you are simply returning a class instance from a prototyped function or method, you don’t need it. In fact, for most cases, you simply don’t need the definition of a class. And not including speeds up compilation.

It is easy to try to go too overboard on this recommendation, however. You must include all of the header files that you are using — you can include them either directly or indirectly through another header file. To make sure that you don’t accidentally forget to include a header file in your module header, make sure to include your module header first in the implementation file (as mentioned above). This way there won’t be any hidden dependencies that you’ll find out about later.

### File name
All files should be named using snake case (lowercase with underscores between words).

## Source Code Width
Write your code to fit within 80 columns of text. This helps those of us who like to print out code or look at your code in a default or side-by-side terminal window without resizing it.

The longer answer is that there must be some limit to the width of the code in order to reasonably allow developers to have multiple files side-by-side in windows on a modest display. If you are going to pick a width limit, it is somewhat arbitrary but you might as well pick something standard. Going with 90 columns (for example) instead of 80 columns wouldn’t add any significant value and would be detrimental to printing out code. Also many other projects have standardized on 80 columns, so some people have already configured their editors for it (vs something else, like 90 columns).

If you need to break a line of code into multiple lines, attempt to do so at natural boundaries and not the middle of your statements if possible.  That is, around operators and parentheses.

## Indentation

### Use Spaces Instead of Tabs
In all cases, prefer spaces to tabs in source files. Each indention level uses 4 spaces. Different editors/viewers expand tabs out to different tab stops. This can cause your code to look completely unreadable, and it is not worth dealing with.

### Indent Consistently

#### Format Lambdas like Blocks of Code
When formatting a multi-line lambda, format it like a block of code, that’s what it is. If there is only one multi-line lambda in a statement, and there are no expressions lexically after it in the statement, drop the indent to the standard four space indent for a block of code, as if it were an if-block opened by the preceding part of the statement:

```c++
std::sort(foo.begin(), foo.end(), [&](Foo a, Foo b) -> bool {
    if (a.blah < b.blah)
    {
      return true;
    }
    if (a.baz < b.baz)
    {
      return true;
    }
    return a.bam < b.bam;
});
```

### Braced Initializer Lists
With C++11, there are significantly more uses of braced lists to perform initialization. These allow you to easily construct aggregate temporaries in expressions among other niceness. They now have a natural way of ending up nested within each other and within function calls in order to build up aggregates (such as option structs) from local variables. To make matters worse, we also have many more uses of braces in an expression context that are not performing initialization.

The historically common formatting of braced initialization of aggregate variables does not mix cleanly with deep nesting, general expression contexts, function arguments, and lambdas. We suggest new code use a simple rule for formatting braced initialization lists: act as-if the braces were parentheses in a function call.

## Use of `class` and `struct` Keywords
In C++, the `class` and `struct` keywords can be used almost interchangeably. The only difference is when they are used to declare a class: `class` makes all members private by default while `struct` makes all members public by default.

Unfortunately, not all compilers follow the rules and some will generate different symbols based on whether `class` or `struct` was used to declare the symbol (e.g., MSVC). This can lead to problems at link time. Therefore we have added a couple of rules for using these keywords

- Only use `struct` when all members are public and there are no functions (except the constructor)
- All declarations and definitions of a given class or struct must use the same keyword.

## Use `auto` Type Deduction to Make Code More Readable
Use auto **if and only if** it makes the code more readable or easier to maintain.

# Style Issues


## Don’t use `else` after a `return`
Please do not use `else` or `else if` after something that interrupts control flow — like `return`, `break`, `continue`, `goto`, etc.

## Name Types, Functions, Variables, and Enumerators Properly
Poorly-chosen names can mislead the reader and cause bugs. We cannot stress enough how important it is to use descriptive names. Pick names that match the semantics and role of the underlying entities, within reason. Avoid abbreviations unless they are well known. After picking a good name, make sure to use consistent capitalization for the name, as inconsistency requires clients to either memorize the APIs or to look it up to find the exact spelling.

- **Type names** (including classes, structs, enums, typedefs, etc) should be nouns and pascal-case (e.g. TextFileReader).
- **Variable names** should be nouns (as they represent state). The name should be snake case (all lower case and have underscores between words). Member variables should start with `m_`.
- **Function names** should be verb phrases (as they represent actions) and command-like functions should be imperative. The name should be camelCase.
- **Enum declarations** are types and should follow the naming convention for types.
- **Enumerators** (e.g. `enum { kFoo, kBar }`) should start with 'k' and they  be pascal-case.

## Assert Liberally
Use the `assert` macro to its fullest. Check all of your preconditions and assumptions, you never know when a bug (not necessarily even yours) might be caught early by an assertion, which reduces debugging time dramatically. The `<cassert>` header file is probably already included by the header files you are using, so it doesn't cost anything to use it. When we build production code, asserts will automatically be excluded, so there's no performance impact there.

## Do Not Use using namespace std
We prefer to explicitly prefix all identifiers from the standard namespace with an `std::` prefix, rather than rely on `using namespace std;`.

In header files, adding a `using namespace XXX` directive pollutes the namespace of any source file that includes the header. This is clearly a bad thing.

In implementation files (e.g. `.cpp` files), the rule is more of a stylistic rule, but is still important. Basically, using explicit namespace prefixes makes the code clearer, because it is immediately obvious what facilities are being used and where they are coming from. And more portable, because namespace clashes cannot occur between our code and other namespaces.

## Use range-based `for` loops wherever possible
The introduction of range-based for loops in C++11 means that explicit manipulation of iterators is rarely necessary. We use range-based for loops wherever possible for all newly added code. This reduces the chance of making a mistake when constructing loops.

## Don’t evaluate `end()` every time through a loop
In cases where range-based for loops can’t be used and it is necessary to write an explicit iterator-based loop, pay close attention to whether `end()` is re-evaluted on each loop iteration. One common mistake is to write a loop in this style:

```c++
BasicBlock *BB = ...
for (auto I = BB->begin(); I != BB->end(); ++I)
{
  ... use I ...
}
```

The problem with this construct is that it evaluates `BB->end()` every time through the loop. Instead of writing the loop like this, we strongly prefer loops to be written so that they evaluate it once before the loop starts. A convenient way to do this is like so:

```c++
BasicBlock *BB = ...
for (auto I = BB->begin(), E = BB->end(); I != E; ++I)
{
  ... use I ...
}
```

The observant may quickly point out that these two loops may have different semantics: if the container (a basic block in this case) is being mutated, then `BB->end()` may change its value every time through the loop and the second loop may not in fact be correct. If you actually do depend on this behavior, please write the loop in the first form and add a comment indicating that you did it intentionally.

Why do we prefer the second form (when correct)? Writing the loop in the first form has two problems. First it may be less efficient than evaluating it at the start of the loop. In this case, the cost is probably minor - a few extra loads every time through the loop. However, if the base expression is more complex, then the cost can rise quickly. I’ve seen loops where the end expression was actually something like: `SomeMap[X]->end()` and map lookups really aren't cheap. By writing it in the second form consistently, you eliminate the issue entirely and don’t even have to think about it.

The second (even bigger) issue is that writing the loop in the first form hints to the reader that the loop is mutating the container (a fact that a comment would handily confirm!). If you write the loop in the second form, it is immediately obvious without even looking at the body of the loop that the container isn’t being modified, which makes it easier to read the code and understand what it does.

## Don’t use `inline` when defining a function in a class definition
A member function defined in a class definition is implicitly inline, so don’t put the inline keyword in this case.

## Spaces around operators
We prefer to have a space before and after all operators (e.g. `+`, `-`, `=`, `==`, `<<`, etc).  To be clear, all binary operators (including parameter lists) should have spaces while all unary operators and open/closing parenthesis, brackets, etc. do not.

## Prefer Preincrement
Hard fast rule: Preincrement (`++X`) may be no slower than postincrement (`X++`) and could very well be a lot faster than it. (It avoids performing automatic variable duplication.) Use preincrementation whenever possible.

## Namespacing
- There should never be an anonymous namespace
- Most everything should be in the ORNL namespace
- At most one extra namespace can be used

## Old code in comments
While not ideal, there are some cases where code is left in the file but is completely commented out.  Maybe this was the previous implementation of something you want to keep around?  Maybe some type of reference?  As long as the file is not too cluttered, this can be done, but just like the active code, it should have good comments around it.