# Basic Components

Numpad consists of a few main components:

* Numbers
* Variables
* Operators
* Lists
* Whitespace

These components make use of all 16 characters, including newlines.

### Numbers

A number is any sequence of digits 1-9. For example, `0`, `1`, and `42` are all numbers.

A number can be made negative by adding a `0` at the start. For example, `01` is equivalent to -1.

### Variables

A variable is the multiplication symbol `*` followed by some nonzero number.

For example, `*4` and `*51` are variables, but `*0` is not.

Variables with negative numbers are a special case. See Functions.

### Operators

Operators are series of one or two non-digit symbols. See Operators for more details.

### Lists

Lists are groups of ints and/or other lists. They are defined by custom "parentheses" `/.`, and elements are separated by period dots `.`.

For example, the list [1, 2, [3, 4]] would be written as:

```
/.1.2./.3.4/./.
```

### Whitespace

Any series of period dots that start a line is considered whitespace and ignored.

For example, in the following, the first three dots are ignored, but the final one is parsed:

```
...4.
```