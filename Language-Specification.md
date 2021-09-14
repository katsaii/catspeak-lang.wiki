Catspeak is a simple imperative programming language with a syntax inspired by scripting languages like Lisp and Bash.

# Automatic Semicolon Insertion

Catspeak uses semicolons or commas to separate statements, array members, and struct members. However, because of automatic semicolon insertion, these are not always required; any place where a semi-colon is required, a newline or comma could be used instead.

# Comments

Comments in Catspeak use two dashes:

```text
-- hello this is a comment
```

There are no multi-line comments.

# Expressions

Expressions evaluate to a result and are used to compute basic operations. Most expressions resemble those found in GML: there are variable expressions, strings, numbers, arrays, structs, and hexadecimal literals. In addition to this, there are also binary literals. Binary literals must be preceded the `0b` prefix; for example, `0b0110` is the binary literal for the number 6.

The following snippet shows a simple expression that performs an arithmetic calculation:

```text
(1 + -8) * 12.5 / 0b0110
```

However, there are a few significant differences between Catspeak and GML. The following sections outline these differences.

## Grouping Expressions

Both GML and Catspeak have parenthesis to group expressions and/or clarify their precedence. However, Catspeak has an additional grouping operator that does not require a closing symbol; this simply uses a colon that as a prefix for the expression to group: `(1 + 2)` is equivalent to `: 1 + 2`. This is useful in situations where expressions are heavily nested to the right:
```text
1 * (1 + 1 * (1 + 1))
```
can be simplified to
```text
1 * : 1 + 1 * : 1 + 1
```

This syntax gets used often for struct literals, print statements, and return statements.

## Variables

There is one slight difference between variables in Catspeak and GML: variables are allowed to use apostrophes as a valid identifier. This makes it possible to have variables such as `x'` or `isn't`. This is mainly useful in situations where variables may share the same name.

Additionally, identifiers can include spaces if they are wrapped in backticks <code>`</code>. This is called an identifier literal:
```text
`this is an identifier with spaces!`
```

## Arrays

Arrays in Catspeak can be written in the usual GML way (i.e. `[1, 2, 3]`), or they can be separated by newline characters or semicolons:

```text
[1; 2; 3]
```
or
```text
[
  1
  2
  3
]
```

Additionally, the indexing operator is different from GML. In GML, the `[@` operator is used to index into an array (i.e. `a[@ i]`), but Catspeak uses a dot followed by the square brackets:
```text
a.[i]
```

This syntax also extends to ds_lists if `a` is a list instead of an array.

## Structs

Structs in Catspeak are slightly different from GML, allowing for expressions to be used as the keys:
```text
{
  (1 * 2) : 3
  ("hello" + "world") : true
}
```

As a result, the struct `{ x : 3 }` is not the same as it is in GML: in Catspeak a dot `.` must be used before the identifier. Therefore `{ x : 3 }` becomes `{ .x : 3 }` in Catspeak.

Additionally, the indexing operator is different from GML. In GML, the `[$` operator is used to index into a struct (i.e. `s[$ key]`), but Catspeak uses a dot followed by curly brackets:
```text
a.{i}
```

This syntax also extends to ds_maps if `a` is a map instead of a struct.

## Function Call Syntax

Function calls in Catspeak do not use parenthesis; they are just juxtaposed expressions. For example, the GML function call `mean(1 + 3, 12, -9)` becomes the following expression in Catspeak:
```text
mean (1 + 3) 12 (-9)
```

## Operators

Operators follow the same precedence rules as GML. Custom operators can be user-defined and called just like functions. The precedence of these custom operators is determined by its first character; for instance, an operator `>>=` will have the same precedence as the `>` operator.

## Functions

Catspeak lets you define new functions using the `fun` keyword followed by a block of code to execute. These definitions are expressions, just like arrays and structs, so they come after the equals sign:
```
say_hello = fun {
  print "Hello!"
}
```
Functions defined this way will be executed over multiple frames if possible.

To create a function that accepts arguments, simply include the names of the arguments after the `fun` keyword:
```
add_numbers = fun a b {
  return : a + b
}
```
Alternatively, the `arg` keyword can be used. This special `arg` variable stores the array of arguments that was passed to the Catspeak function. Using the `arg`ument array, variadic functions can be defined, such as calculating the mean of values:
```
mean = fun {
  count = 0
  for arg.[_] = n {
    count = count + n
  }
  return : count / length arg
}
print : mean 10 15 30 -- 18.3
```

## Export Functions to GML

Unfortunately normal functions in Catspeak cannot easily be executed in GML due to how Catspeak programs are executed over multiple steps. To export a Catspeak function to GML, you need to mark the function as `greedy` to make sure it executes completely in a single step. This makes it possible for GML code to run Catspeak functions as though they were normal GML functions. The following example creates a simple eager function and returns its reference so it can be used by GML code:
```
scream_hello = greedy fun {
  print "HI HELLO!!!!! WTF"
}

return scream_hello
```

# Statements

There are 8 kinds of statements in Catspeak:

 - Assignment statements
 - Conditional statements
 - While loops
 - For loops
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

Conditional statements start with the `if` keyword followed by an expression and a block:

```text
if (a > b) {
  -- a is greater than b
}
```

Just like GML, the `else` clause can be added in order to execute code if a condition is false:

```text
if (a > b) {
  -- a is greater than b
} else {
  -- a is not greater than b
}
```

## While Loops

One type of loop in Catspeak is the while-loop. While-loops resemble if statements, except they start with the `while` keyword:
```text
while (a > b) {
  a = a - 1
}
```

Additionally, `break` and `continue` can be used to break out of a loop or to continue to the next step. Unlike GML, an argument can be passed to `break` and `continue` to break out of multiple deeply nested loops. For example, to break out of two loops, `break 2` can be used:
```text
while true {
  while true {
    break 2
  }
}
-- I'm outta here!
```

## For Loops

The second type of loop in Catspeak is the for-loop. This loop makes iterating over arrays and structs far simpler compared to while-loops. The following example shows how to iterate over the values of an array and its indices:
```
array = ["Hello!", "What's up", "Kat"]
for array.[idx] = value {
  message = idx ++ " " ++ value
  print message -- 0 Hello!
                -- 1 What's up
                -- 2 Kat
}
```
The `idx` variable stores the index of the array element stored in `value`. If you only care about the index or the value, you can use the special variable name `_`, signifying you do not care about the parameter:
```
-- iterate over values of the array
for array.[_] = value {
  print value -- Hello!
              -- What's up
              -- Kat
}

-- iterate over indexes of the array
for array.[idx] = _ {
  print idx -- 0
            -- 1
            -- 2
}
```
The `_` is useful because it just discards the value assigned to it instead of performing a variable look-up.

## Print Statements

Print statements are one of the simplest statements. They consist of the keyword `print` followed by a single expression:
```text
print "secret message"
```

The print statement will output a message to GameMaker console window.

## Return Statements

Return statements end the processing of the program and return a result. They consist of the keyword `return` followed by a single expression:
```text
return 123
```