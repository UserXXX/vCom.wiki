# Introduction
This page defines the coding conventions, meaning style and usage
conventions, to use in the vCom project when using Java code.

Most of the style notes are taken from the
[Google Java Style](https://google.github.io/styleguide/javaguide.html).
At some points it was changed to be more precise and better reflect the
likings of our team.

## Terminology notes
On this page, unless otherwise clarified:

1. The term *class* is used inclusively to mean an "ordinary" class, enum class, interface or
annotation type.
2. The term *comment* always refers to implementation comments. We do not use the phrase
"documentation comments", instead using the common term "Javadoc".
Other "terminology notes" will appear occasionally throughout the page.

# File basics
## Source file names
Every source files name consists of the case-sensitive name of the top-level class it contains,
plus the `.java` extension.

## Resource file names
Every resource file has a self describing name (maybe in context of the containing directory /
package name) and a file extension that clearly describes what type of data the file contains.

| File type | Extension to use |
| --------- | ---------------- |
| Java FXml | .fxml |
| Xml | .xml |
| Human readable configuration file | .config |
| Text | .txt |
| PNG image | .png |
| JPEG image | .jpg |

Resource files that correspond to a Java class file, such as a FXml file, have the same name as the
Java class file.

## File encoding
Source files and all other human readable files that contain text are encoded in **UTF-8**.

## Special characters
### Whitespace characters
Aside from the line terminator sequence, the **ASCII horizontal space character (0x20)**(SPACE) is
the only whitespace character that appears anywhere in a source file. This implies that:
1. All other whitespace characters in string and character literals are escaped.
2. Tab characters are not used for indentation, use spaces instead (see [Development environment
setup: eclipse](Development environment setup eclipse#indentation) for details on how to configure
eclipse to do this automatically for you).

### Special escape sequences
For any character that has a special escape sequence (`\b`, `\t`, `\n`, `\f`, `\r`, `\"`, `\'` and
`\\`), that sequence is used rather than the corresponding octal (e.g. `\012`) or Unicode (e.g.
`\u000a`) escape.

### Non-ASCII characters
For the remaining non-ASCII characters, either the actual Unicode character (e.g. ∞) or the
equivalent Unicode escape (e.g. \u221e) is used.

If a common symbol is needed (e.g. ∞) it is prefered to use that symbol. If the symbol is rather
uncommon both variants can be used but in both cases an explanatory comment is required.

If the symbol cannot be printed (e.g. `\ufeff`, the byte order mark) the Unicode escape sequence
with an explanatory comment is used.

| Example | Discussion |
| ------- | ---------- |
| `String unitAbbrev = "μs";` | Best: clear, even without a comment. |
| `String unitAbbrev = "\u03bcs"; // Microseconds unit` | Good: use the escape sequence and a clear comment. |
| `String unitAbbrev = "\u03bcs"; // "μs"` | Allowed, but there's no reason to do this. |
| `String unitAbbrev = "\u03bcs"; // Greek letter mu, "s"` | Allowed, but awkward and prone to mistakes. |
| `String unitAbbrev = "\u03bcs";` | Poor: the reader has no idea what this is. |
| `return '\ufeff' + content; // byte order mark` | Good: use escapes for non-printable characters, and comment. |

# Source file structure
A source file consists of, in order:

1. License and copyright information
2. Package statement
3. Import statements
4. Exactly one top-level class

Exactly one blank line separates each section that is present.

## License and copyright information
If license and/or copyright information belongs in a file, it belongs here.

## Package statement
The package statement is **not line-wrapped**. The column limit does not apply to package statements.

## Import statements
### No wildcard imports 
Wildcard imports, static or otherwise, are not used.

### No line-wrapping 
Import statements are **not line-wrapped**. The column limit does not apply to import statements.

### Ordering and spacing
Import statements are divided into groups by the first part of the package declaration (`com`,
`java`, `javax`...) and ASCII sort ordered. Each group is separated by a single blank line.

Within a group there are no blank lines, and the imported names appear in ASCII sort order.

## Class declaration 
### Exactly one top-level class declaration 
Each top-level class resides in a source file of its own.

### Class member ordering
Generally the following order is used within classes:

1. Constant declarations
2. Static attribute sdeclarations
3. Class initializer
4. Attributes
5. Getter- / setter-methods
6. Constructors
7. Other methods
8. Private classes

### Objects not fitting in this order
Objects that don't fit in the given order are placed in some logical order, which its maintainer
could explain if asked.

### Other methods
Other methods mean: regular methods and implemented methods from interfaces / abstract / parent
classes. The inner order is analogue to the one from the preceding section: The methods are
placed in some logical order, which its maintainer could explain if asked. The only exception is
that overloads are never splitted.

#### Overloads: never split
When a class has multiple constructors, or multiple methods with the same name, these appear
sequentially, with no intervening members.

### Private classes: avoid
Using private classes is avoided. Private classes are only used if their function is trivial.

# Formatting
**Terminology Note**: *block-like construct* refers to the body of a class, method or constructor.
Note that any array initializer may optionally be treated as if it were a block-like construct.

## Braces 
### Braces are used where optional 
Braces are used with if, else, for, do and while statements, even when the body is empty or
contains only a single statement.

### Nonempty blocks: K & R style 
Braces follow the Kernighan and Ritchie style ("Egyptian brackets") for *nonempty* blocks and
block-like constructs:

- No line break before the opening brace.
- Line break after the opening brace.
- Line break before the closing brace.
- Line break after the closing brace *if* that brace terminates a statement or the body of a method,
constructor or named class. For example, there is *no* line break after the brace if it is followed
by `else` or a comma.

Example:
```java
return new MyClass() {
    @Override public void method() {
        if (condition()) {
            try {
                something();
            } catch (ProblemException e) {
                recover();
            }
        }
    }
};
```
 
A few exceptions for enum classes are given in the enum classes section.

### Empty blocks: may be concise 
An empty block or block-like construct may be closed immediately after it is opened, with no
characters or line break in between ({}), unless it is part of a multi-block statement (one that
directly contains multiple blocks: `if/else-if/else` or `try/catch/finally`).

Example:
```java
void doNothing() {}
```

## Block indentation: +4 spaces 
Each time a new block or block-like construct is opened, the indent increases by four (4) spaces.
When the block ends, the indent returns to the previous indent level. The indent level applies to
both code and comments throughout the block (See the example in the nonempty blocks section).

## One statement per line 
Each statement is followed by a line-break.

## Column limit: 100 
A column limit of 100 characters is used. Except as noted below, any line that would exceed this
limit must be line-wrapped, as explained in the following section.

Exceptions:
- Lines where obeying the column limit is not possible (for example, a long URL in Javadoc, or a
long JSNI method reference).
- `package` and `import` statements.
- Command lines in a comment that may be cut-and-pasted into a shell.

## Line-wrapping 
**Terminology Note**: When code that might otherwise legally occupy a single line is divided into
multiple lines, typically to avoid overflowing the column limit, this activity is called
*line-wrapping*.

There is no comprehensive, deterministic formula showing exactly how to line-wrap in every
situation. Very often there are several valid ways to line-wrap the same piece of code.

**Tip**: Extracting a method or local variable may solve the problem without the need to line-wrap.

### Where to break 
The prime directive of line-wrapping is: prefer to break at a **higher syntactic level**. Also:

- When a line is broken at a non-assignment operator the break comes before the symbol. This also
applies to the following "operator-like" symbols: the dot separator (`.`), the ampersand in type
bounds (`<T extends Foo & Bar>`), and the pipe in catch blocks
(`catch (FooException | BarException e)`).
- When a line is broken at an assignment operator the break typically comes after the symbol, but
either way is acceptable. This also applies to the "assignment-operator-like" colon in an enhanced
`for` ("foreach") statement.
- A method or constructor name stays attached to the open parenthesis (() that follows it.
- A comma (`,`) stays attached to the token that precedes it.

### Indent continuation lines at least +4 spaces 
When line-wrapping, each line after the first (each *continuation line*) is indented at least +4
from the original line.

When there are multiple continuation lines, indentation may be varied beyond +4 as desired. In
general, two continuation lines use the same indentation level if and only if they begin with
syntactically parallel elements.

The section on Horizontal alignment addresses the discouraged practice of using a variable number
of spaces to align certain tokens with previous lines.

## Whitespace 
### Vertical Whitespace 
A single blank line appears:

1. *Between* consecutive members (or initializers) of a class: fields, constructors, methods,
nested classes, static initializers, instance initializers. **Exception**: A blank line between two
consecutive fields (having no other code between them) is optional. Such blank lines are used as
needed to create *logical groupings* of fields.
2. Within method bodies, as needed to create *logical groupings* of statements.
3. *Optionally* before the first member or after the last member of the class (neither encouraged
nor discouraged).
4. As required by other sections of this page.

*Multiple* consecutive blank lines are permitted, but never required (or encouraged).

### Horizontal whitespace 
Beyond where required by the language or other style rules, and apart from literals, comments and
Javadoc, a single ASCII space also appears in the following places **only**.

- Separating any reserved word, such as `if`, `for` or `catch`, from an open parenthesis (`(`) that
follows it on that line
- Separating any reserved word, such as `else` or `catch`, from a closing curly brace (`}`) that
precedes it on that line
- Before any open curly brace (`{`), with two exceptions:
 - `@SomeAnnotation({a, b})` (no space is used)
 - `String[][] x = {{"foo"}};` (no space is required between `{{`)
- On both sides of any binary or ternary operator. This also applies to the following
"operator-like" symbols:
 - the ampersand in a conjunctive type bound: `<T extends Foo & Bar>`
 - the pipe for a catch block that handles multiple exceptions:
 `catch (FooException | BarException e)`
 - the colon (`:`) in an enhanced `for` ("foreach") statement
- After `,:;` or the closing parenthesis (`)`) of a cast
- On both sides of the double slash (`//`) that begins an end-of-line comment. Here, multiple spaces
are allowed, but not required.
- Between the type and variable of a declaration: `List<String> list`
- Optional just inside both braces of an array initializer
 - `new int[] {5, 6}` and `new int[] { 5, 6 }` are both valid

**Note**: This rule never requires or forbids additional space at the start or end of a line, only
*interior* space.

### Horizontal alignment: never used 
**Terminology Note**: *Horizontal alignment* is the practice of adding a variable number of
additional spaces in your code with the goal of making certain tokens appear directly below
certain other tokens on previous lines.

This practice is not permitted.

## Grouping parentheses: recommended 
Optional grouping parentheses are omitted only when author and reviewer agree that there is no
reasonable chance the code will be misinterpreted without them, nor would they have made the code
easier to read. It is *not* reasonable to assume that every reader has the entire Java operator
precedence table memorized.

## Specific constructs 
### Enum classes 
After each comma that follows an enum constant, a line-break is optional.

An enum class with no methods and no documentation on its constants may optionally be formatted as
if it were an array initializer.

```java
private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }
```
 
Since enum classes *are classes*, all other rules for formatting classes apply.

### Variable declarations 
#### One variable per declaration 
Every variable declaration (field or local) declares only one variable: declarations such as
`int a, b;` are not used.

#### Declared when needed, initialized as soon as possible 
Local variables are **not** habitually declared at the start of their containing block or block-like
construct. Instead, local variables are declared close to the point they are first used (within
reason), to minimize their scope. Local variable declarations typically have initializers, or are
initialized immediately after declaration.

### Arrays 
#### Array initializers: can be "block-like" 
Any array initializer may *optionally* be formatted as if it were a "block-like construct." For
example, the following are all valid (**not** an exhaustive list):

```java
new int[] {
    0, 1, 2, 3
}

new int[] {
    0,
    1,
    2,
    3,
}
    
new int[] {
    0, 1,
    2, 3
}

new int[]
    {0, 1, 2, 3}
```
        
#### No C-style array declarations 
The square brackets form a part of the *type*, not the variable: `String[] args`, not `String args[]`.

### Switch statements
**Terminology Note**: Inside the braces of a *switch block* are one or more *statement groups*.
Each statement group consists of one or more *switch labels* (either `case FOO:` or `default:`),
followed by one or more statements.

#### Indentation 
As with any other block, the contents of a switch block are indented +4.

After a switch label, a newline appears, and the indentation level is increased +4, exactly as if
a block were being opened. The following switch label returns to the previous indentation level,
as if a block had been closed.

#### Fall-through: commented 
Within a switch block, each statement group either terminates abruptly (with a `break`, `continue`,
`return` or thrown exception), or is marked with a comment to indicate that execution will or
*might* continue into the next statement group. Any comment that communicates the idea of
fall-through is sufficient (typically `// fall through`). This special comment is not required in
the last statement group of the switch block. Example:

```java
switch (input) {
    case 1:
    case 2:
        prepareOneOrTwo();
        // fall through
    case 3:
        handleOneTwoOrThree();
        break;
    default:
        handleLargeNumber(input);
}
```

#### The default case is present 
Each switch statement includes a `default` statement group, even if it contains no code.

### Annotations 
Annotations applying to a class, method or constructor appear immediately after the documentation
block, and each annotation is listed on a line of its own (that is, one annotation per line). These
line breaks do not constitute line-wrapping, so the indentation level is not increased. Example:

```java
@Override
@Nullable
public String getNameIfPresent() { ... }
```
 
**Exception**: A *single* parameterless annotation *may* instead appear together with the first
line of the signature, for example:

```java
@Override public int hashCode() { ... }
```
 
Annotations applying to a field also appear immediately after the documentation block, but in this
case, *multiple* annotations (possibly parameterized) may be listed on the same line; for example:

```java
    @Partial @Mock DataLoader loader;
```

There are no specific rules for formatting parameter and local variable annotations.

### Comments
#### Block comment style 
Block comments are indented at the same level as the surrounding code. They may be in `/* ... */`
style or `// ...` style. For multi-line `/* ... */` comments, subsequent lines must start with `*`
aligned with the `*` on the previous line.

```java
/*
 * This is
 * okay.
 */

// And so
// is this.

/* Or you can
 * even do this. */
```

Comments are not enclosed in boxes drawn with asterisks or other characters.

### Modifiers 
Class and member modifiers, when present, appear in the order recommended by the Java Language
Specification:

```java
    public protected private abstract static final transient volatile synchronized native strictfp
```
    
### Numeric Literals 
`long`-valued integer literals use an uppercase `L` suffix, never lowercase (to avoid confusion
with the digit `1`). For example, `3000000000L` rather than `3000000000l`.

# Naming 
## Rules common to all identifiers
Identifiers use only ASCII letters and digits, and in two cases noted below, underscores. Thus each
valid identifier name is matched by the regular expression `\w+`.

Special prefixes or suffixes, like those seen in the examples `name_`, `mName`, `s_name` and
`kName`, are **not** used.

## Rules by identifier type 
### Package names 
Package names are all lowercase, with consecutive words simply concatenated together (no
underscores). For example, `com.example.deepspace`, not `com.example.deepSpace` or
`com.example.deep_space`.

### Class names 
Class names are written in UpperCamelCase.

Class names are typically nouns or noun phrases. For example, `Character` or `ImmutableList`.
Interface names may also be nouns or noun phrases (for example, `List`), but may sometimes be
adjectives or adjective phrases instead (for example, `Readable`).

There are no specific rules or even well-established conventions for naming annotation types.

*Test* classes are named starting with the name of the class they are testing, and ending with
`Test`. For example, `HashTest` or `HashIntegrationTest`.

### Method names
Method names are written in lowerCamelCase.

Method names are typically verbs or verb phrases. For example, `sendMessage` or `stop`.

Underscores may appear in JUnit *test* method names to separate logical components of the name. One
typical pattern is `test<MethodUnderTest>_<state>`, for example `testPop_emptyStack`. There is no
One Correct Way to name test methods.

### Constant names
Constant names use `CONSTANT_CASE`: all uppercase letters, with words separated by underscores. But
what *is* a constant, exactly?

Every constant is a static final field, but not all static final fields are constants. Before
choosing constant case, consider whether the field really *feels like* a constant. For example, if
any of that instance's observable state can change, it is almost certainly not a constant. Merely
*intending* to never mutate the object is generally not enough. Examples:

```java
// Constants
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
static final Joiner COMMA_JOINER = Joiner.on(',');  // because Joiner is immutable
static final SomeMutableType[] EMPTY_ARRAY = {};
enum SomeEnum { ENUM_CONSTANT }

// Not constants
static String nonFinal = "non-final";
final String nonStatic = "non-static";
static final Set<String> mutableCollection = new HashSet<String>();
static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
static final Logger logger = Logger.getLogger(MyClass.getName());
static final String[] nonEmptyArray = {"these", "can", "change"};
```
 
These names are typically nouns or noun phrases.

### Non-constant field names 
Non-constant field names (static or otherwise) are written in lowerCamelCase.

These names are typically nouns or noun phrases. For example, `computedValues` or `index`.

### Parameter names 
Parameter names are written in lowerCamelCase.

Parameter names with less than three characters should be avoided.

### Local variable names 
Local variable names are written in lowerCamelCase, and can be abbreviated more liberally than
other types of names.

However, names with less than three characters should be avoided, except for looping variables.

Even when final and immutable, local variables are not considered to be constants, and should not
be styled as constants.

### Type variable names 
Each type variable is named in one of two styles:

1. A single capital letter, optionally followed by a single numeral (such as `E`, `T`, `X`, `T2`)
2. A name in the form used for classes, followed by the capital letter `T` (examples: `RequestT`,
`FooBarT`).

## Camel case: defined 
Sometimes there is more than one reasonable way to convert an English phrase into camel case, such
as when acronyms or unusual constructs like "IPv6" or "iOS" are present. To improve predictability,
we use the following (nearly) deterministic scheme.

Beginning with the prose form of the name:

1. Convert the phrase to plain ASCII and remove any apostrophes. For example, "Müller's algorithm"
   might become "Muellers algorithm".
2. Divide this result into words, splitting on spaces and any remaining punctuation (typically
   hyphens). *Recommended*: if any word already has a conventional camel-case appearance in common
   usage, split this into its constituent parts (e.g., "AdWords" becomes "ad words"). Note that a
   word such as "iOS" is not really in camel case *per se*; it defies *any* convention, so this
   recommendation does not apply.
3. Now lowercase *everything* (including acronyms), then uppercase only the first character of:
   - ... each word, to yield *upper camel case*, or
   - ... each word except the first, to yield *lower camel case*
4. Finally, join all the words into a single identifier.

Note that the casing of the original words is almost entirely disregarded. Examples:

| Prose form              | Correct             | Incorrect           |
| ----------------------- | ------------------- | ------------------- |
| "XML HTTP request"      | `XmlHttpRequest`    | `XMLHTTPRequest`    |
| "new customer ID"       | `newCustomerId`     | `newCustomerID`     |
| "inner stopwatch"       | `innerStopwatch`    | `innerStopWatch`    |
| "supports IPv6 on iOS?" | `supportsIpv6OnIos` | `supportsIPv6OnIOS` |
| "YouTube importer"      | `YouTubeImporter`   | `YoutubeImporter`   |

**Note**: Some words are ambiguously hyphenated in the English language: for example "nonempty"
and "non-empty" are both correct, so the method names `checkNonempty` and `checkNonEmpty` are
likewise both correct.

# Programming Practices 
## @Override: always used 
A method is marked with the `@Override` annotation whenever it is legal. This includes a class
method overriding a superclass method, a class method implementing an interface method, and an
interface method respecifying a superinterface method.

**Exception**: `@Override` may be omitted when the parent method is `@Deprecated`.

## Caught exceptions: not ignored 
Except as noted below, it is very rarely correct to do nothing in response to a caught exception
(Typical responses are to log it, or if it is considered "impossible", rethrow it as an
`AssertionError`).

When it truly is appropriate to take no action whatsoever in a catch block, the reason this is
justified is explained in a comment.

```java
try {
    int i = Integer.parseInt(response);
    return handleNumericResponse(i);
} catch (NumberFormatException ok) {
    // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```
    
**Note**: In tests, exceptions that are expected are **not** catched and ignored, use the
`expected` parameter for `@Test` instead!

## Static members: qualified using class
When a reference to a static class member must be qualified, it is qualified with that class's
name, not with a reference or expression of that class's type.

```java
Foo aFoo = ...;
Foo.aStaticMethod(); // good
aFoo.aStaticMethod(); // bad
somethingThatYieldsAFoo().aStaticMethod(); // very bad
```

## Finalizers: not used 
It is extremely rare to override `Object.finalize`.

**Tip**: Don't do it. If you absolutely must, first read and *realy* understand how finalizers
work, and *then* don't do it.

# Javadoc 
## Formatting 
### General form 
The *basic* formatting of Javadoc blocks is as seen in this example:

```java
/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
public int method(String p1) { ... }
```
    
... or in this single-line example:

```java
/** An especially short bit of Javadoc. */
```

The basic form is always acceptable. The single-line form may be substituted when there are no
at-clauses present, and the entirety of the Javadoc block (including comment markers) can fit on a
single line.

### Paragraphs 
One blank line - that is, a line containing only the aligned leading asterisk (`*`) - appears
between paragraphs, and before the group of "at-clauses" if present. Each paragraph but the first
has `<p>` immediately before the first word, with no space after.

### At-clauses 
Any of the standard "at-clauses" that are used appear in the order `@param`, `@return`, `@throws`,
@deprecated, and these four types never appear with an empty description. When an at-clause doesn't
fit on a single line, continuation lines are indented four (or more) spaces from the position of
the `@`.

## The summary fragment 
The Javadoc for each class and member begins with a brief **summary fragment**. This fragment is
very important: it is the only part of the text that appears in certain contexts such as class and
method indexes.

This is a fragment - a noun phrase or verb phrase, not a complete sentence. It does **not** begin
with `A {@code Foo} is a...`, or `This method returns...`, nor does it form a complete imperative
sentence like `Save the record.`. However, the fragment is capitalized and punctuated as if it were
a complete sentence.

**Tip**: A common mistake is to write simple Javadoc in the form `/** @return the customer ID */`.
This is incorrect, and should be changed to `/** Returns the customer ID. */`.

## Where Javadoc is used 
At the *minimum*, Javadoc is present for every `public` class, and every `public` or `protected`
member of such a class, with a few exceptions noted below.

Other classes and members still have Javadoc as *needed*. Whenever an implementation comment would be
used to define the overall purpose or behavior of a class, method or field, that comment is written
as Javadoc instead (It's more uniform, and more tool-friendly.).

### Exception: self-explanatory methods
Javadoc is optional for "simple, obvious" methods like `getFoo`, in cases where there
*really and truly* is nothing else worthwhile to say but "Returns the foo".

**Important**: it is not appropriate to cite this exception to justify omitting relevant
information that a typical reader might need to know. For example, for a method named
`getCanonicalName`, don't omit its documentation (with the rationale that it would say only
`/** Returns the canonical name. */`) if a typical reader may have no idea what the term "canonical
name" means!

### Exception: overrides 
Javadoc is not always present on a method that overrides a supertype method. 