# Python Style Guide

The python style conventions here are largely based on the style recommended by
the [PEP 8][pep8] standard. The [Google Python style guide][google-python] was
referenced for the list of topics.

## General Rules

- Indent with 4 spaces.
- All lines should be at most 79 characters long.
- Separate top-level definitions (and modules, and constants, etc.) with 2 blank
  lines; separate method definitions and "code paragraphs" (logical sections of
  code within a function or method) with 1 blank line.
- Use descriptive names and avoid single-letter variable names except for
  iterators/generators where the variable is obvious (for example a range of
  integers) and exceptions (where the variable should be named `e`).
- Use double quotes for docstrings and single quotes for string constants
  (except where the string contains single quotes and can be escaped by using
  double quotes).
- Run a linter such as [pylint][pylint] over code while writing or before
  committing, and certainly before merging in new code.
- Never use semicolons.
- Consistency is important.

## Imports

Per PEP 8, imports should be structured as follows, with the blank lines
included:
```python
# standard library imports

# third-party imports

# local imports
```
The imports within each section should ideally be alphabetized. For example:
```
from datetime import datetime, timedelta

import flask
from flask_sqlalchemy_session import current_session

from .auth import login_required, get_current_user
from .errors import Unauthorized
```
This style makes it obvious where each import is from and easy to look for a
specific library in the list of imports.

Different libraries should be on separate lines: do
```python
import math
import random
```
not
```python
import math, random
```

## Documentation

All docstrings should be delimited by double quotes. We use the Sphinx
documentation generator, which uses reStructuredText. The Sphinx documentation
has a [good reference for reStructuredText][reStructuredText].

Docstring summaries and comments should be written in the imperative mood (and
preferably in complete sentences); for instance, write:
```
Redirect the user to the login page.
```
Rather than:
```
This function redirects the user to the login page.
```

Docstrings for trivial helper functions/methods should be one line with no
spaces around the quotation marks:
```python
def is_even(n):
    """Return a boolean indicating whether the input is even."""
    return n % 2 == 0
```
Docstrings for functions that are not trivial should be one or two lines of
concise summary on a new line after the opening quotes, followed by a blank
line, followed by further details.
```python
def foo(bar):
    """
    Foo this bar.

    To convert the bar to a foo, it must first be converted to a baz using
    `baz_from_bar`, and then to a foo brom the baz using `foo_a_baz`.
    """
    baz = baz_from_bar(bar)
    result_foo = foo_a_baz(baz)
    return result_foo
```

## Spacing

Individual binary operators should have a space on either side:
```python
x = y + z
```
but if there are multiple binary operators with differing precedence, then, for
just the operators with the highest precedence, the spaces should be removed:
```python
x = 2.5*y + z/8.0
a = (math.pi*b + c/b) / (c - b)
```

## Breaking Long Lines

Line-breaking with `\` should be avoided; implicit line joining using
parentheses is preferred. For chaining methods and function calls, use the
following style:
```python
var = (
    obj
    .method1()
    .method2()
    .method3()
)
```
For function definitions with long arguments, use the following style:
```python
def func_with_some_very_long_arguments(
        some_very_long_argument_1, some_very_long_argument_2,
        some_very_long_argument_3):
    # Function body
```
Note that for the function definition the arguments are indented by 8 spaces
beyond the function `def`, to separate them from the indented block of the
function body. The same style applies to other lines followed by an indented
block; for example:
```python
with func_with_some_very_long_arguments(
        some_very_long_argument_1, some_very_long_argument_2,
        some_very_long_argument_3):
    # Code block
```
Alternatively, for lists and function calls, the variables/arguments can be
listed one per line with a comma after the last one:
```python
list_with_long_elements = [
    long_list_element_1,
    long_list_element_2,
    long_list_element_3,
]
```

### Long String Constants

Break up long string constants in the following style.
```python
long_string = (
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse"
    " posuere est leo, eget rhoncus libero venenatis vitae. Nulla lobortis"
    " ligula eget pretium ultricies."
)
```

## Whitespace and Blank Lines

All "sections" of code should be separated by 2 blank lines (where a "section"
is a function or class definition, import block, group of constants, etc.).
Blank lines should be used sparingly in functions and blocks of code to
delineate logical sections, like "paragraphs" of code.

In a class, there should be one blank line between each method definition,
including before the `__init__`.
```python
class Foo(object):
    """
    A class that represents a Foo.

    Do not use if you are trying to represent a Bar.
    """

    def __init__(self, qux):
        self.qux = qux

    def __str__(self):
        return 'Foo'
```

There should be no trailing whitespace at the end of any lines.

## Logic

### LBYL and EAFP

Most conditionals can be expressed either in the "look before you leap" (LBYL)
style or the "easier to ask forgiveness than permission" (EAFP) style:
```python
# LBYL style
for bar in baz:
    if bar not in foo:
        continue
    print(foo[bar])

# EAFP style
for bar in baz:
    try:
        print(foo[bar])
    except KeyError:
        continue
```
Prefer the style that leads to more readable code. The LBYL style is likely to
be preferable in cases where the code in the non-exceptional case is longer,
since it will be less nested. The EAFP style is likely to be preferable in
cases where the `try` (or analogous code block) is short.

### Empty Returns

Empty return statements are not essential; however, do write an empty return
statement when it is necessary to make obvious that the return type is None or
to clarify the control flow of a function.

## Variable Naming

- `lowercase_with_underscores` style applies to:
    - Packages
    - Modules
    - Functions
    - Non-global variables
    - Methods
    - Arguments
- `CapitalWordsNoUnderscores` style applies to:
    - Classes
    - Exceptions
- `ALL_CAPS_WITH_UNDERSCORES` style applies to:
    - Global variables



# Markdown Style Guide

- Lines should wrap at 80 characters long.
- There should be a blank line before and after section headings:

```markdown
# Foo

Some foo.

## Bar

Some bar.
```

[pep8]: https://www.python.org/dev/peps/pep-0008/
[google-python]: https://google.github.io/styleguide/pyguide.html
[pylint]: https://www.pylint.org/
[reStructuredText]: http://www.sphinx-doc.org/en/stable/rest.html
[sample-repository]: http://python-guide-pt-br.readthedocs.io/en/latest/writing/structure/#sample-repository