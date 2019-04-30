Spring boot coding standard:
 
File encoding: UTF-8

Source files must be encoded using UTF-8.
Indentation

    Indentation uses tabs (not spaces)
    Unix (LF), not DOS (CRLF) line endings
    Eliminate all trailing whitespace 
Source file structure

A source file consists of the following, in this exact order:

    License
    Package statement
    Import statements
    Exactly one top-level class

Exactly one blank line separates each of the above sections.

Import statements

The import statements are structured as follow:

    import java.*
    import javax.*
    blank line
    import all other imports
    blank line
    import org.springframework.*
    blank line
    import static all other imports

Java source file organization

The following governs how the elements of a source file are organized:

    static fields
    normal fields
    constructors
    (private) methods called from constructors
    static factory methods
    JavaBean properties (i.e., getters and setters)
    method implementations coming from interfaces
    private or protected templates that get called from method implementations coming from interfaces
    other methods
    equals, hashCode, and toString

Formatting
K&R style

The K&R style, which is also called "the one true brace style" in hacker jargon[4][5] (abbreviated as 1TBS[6]), is commonly used in C, C++, and other curly brace programming languages. It was the style used in the original Unix kernel, Kernighan and Ritchie's book The C Programming Language, as well as Kernighan and Plauger's book The Elements of Programming Style.


int main(int argc, char *argv[])
{
    ...

    while (x == y) {

        something();
        somethingelse();

        if (some_error){
            do_correct();
        }
        else {
            continue_as_usual();
        }
    }

    finalthing();
    ...
}

Variable declaration 
variable should follow camale space , example 
camaleSpace
firstVariable

Class name declaration
Class name should start with Capital/Uppercase letter



Line wrapping

90 characters is the preferred line length we aim for. In some cases the preferred length can be achieved by refactoring code slightly. In other cases it's just not possible.

90 is not a hard limit. Lines between 90-105 are perfectly acceptable in many cases where it aids readability and where wrapping has the opposite effect of reducing readability. This is a judgement call and it's also important to seek consistency. Many times you can learn by looking how specific situations are handled in other parts of the code.

Lines between 105-120 are allowed but discouraged and should be few.

No lines should exceed 120 characters.

The one big exception to the above line wrapping rules is Javadoc where we aim to wrap around 80 characters for maximum readability in all kinds of contexts, e.g. reading on Github, on your phone, etc.

Blank Lines

Add two blank lines before the following elements:

    static {} block
    Fields
    Constructors
    Inner classes

Add one blank line after a method signature that is multiline.

Class declaration

Try as much as possible to put the implements, extends section of a class declaration on the same line as the class itself.

Order the classes so that the most important comes first.
Naming
Constant names

Constant names use CONSTANT_CASE: all uppercase letters, with words separated by underscores.

Every constant is a static final field, but not all static final fields are constants. Constant case should therefore be chosen only if the field is really a constant.

Example:

// Constants
private static final Object NULL_HOLDER = new NullHolder();
public static final int DEFAULT_PORT = -1;

// Not constants
private static final ThreadLocal<Executor> executorHolder = new ThreadLocal<Executor>();
private static final Set<String> internalAnnotationAttributes = new HashSet<String>();

variable names

Avoid using single characters as variable names. For instance prefer Method method to Method m.
Programming Practices
File history

    A file should look like it was crafted by a single author, not like a history of changes
    Don't artificially spread things out that belong together

Organization of setter methods

Choose wisely where to add a new setter method; it should not be simply added at the end of the list. Perhaps the setter is related to another setter or relates to a group. In that case it should be placed near related methods.

    Setter order should reflect order of importance, not historical order
    Ordering of fields and setters should be consistent

Ternary Operator

Wrap the ternary operator within parentheses, i.e. return (foo != null ? foo : "default");

Also make sure that the not null condition comes first.



