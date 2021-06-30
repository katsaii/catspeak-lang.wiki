Catspeak is a simple imperative programming language with a syntax inspired by scripting languages like Lisp and Bash.

# Expressions

Expressions evaluate and may consist of:

 - String and integer literals
 - Array and struct literals
 - Array and struct access
 - Function calls
 - Operations

## Literals

TODO

## Array and Struct Access

TODO

## Function Call Syntax

TODO

## Operators

TODO

# Statements

There are 7 kinds of statements in Catspeak:

 - Assignment statements
 - Conditional statements
 - Conditional loops
 - Break statements
 - Continue statements
 - Print statements
 - Return statements

All statements are either separated by a new-line character, a comma, or a semi-colon. Semi-colons are only required if you want to write multiple statements on the same line.

## Assignment Statements

Assignment statements are written as two expressions separated by an equals sign:

```text
message = "my first variable"
```

The expression on the left must be a valid variable name, or an indexing expression. The following example will assign the value `12` to index `3` of `array`:

```text
array.[3] = 12
```

## Conditional Statements

TODO

## Loops

TODO

## Print Statements

TODO

## Return Statements

TODO