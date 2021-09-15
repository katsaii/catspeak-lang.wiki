Catspeak has a small standard library that contains common constants and functions that are considered necessary for all programs.

# Constants

The following table lists all Catspeak constants and a description of what they hold.

| Name | Description |
|:--- |:--- |
| `undefined` | GML constant `undefined` |
| `true` | GML constant `true` (the number `1`) |
| `false` | GML constant `false` (the number `0`) |
| `NaN` | GML constant `NaN` |
| `infinity` | GML constant `infinity` |

# Functions

The following table lists all Catspeak functions and a description of their behaviour.

| Name | Description |
|:--- |:--- |
| `bool` | Converts a numeric value into a Boolean, otherwise returns `false` |
| `string` | Converts a value into a string, any struct fields starting with an underscore are ignored |
| `real` | Attempts to convert a value into a number, otherwise a runtime error is thrown |
| `typeof` | Returns the type of value as a string |
| `length` | Returns the length of an array or ds_list |
| `keys` | Returns an array of variable names for a struct, ds_map, or object instance |

# Operators

The following table lists all Catspeak operators, including their precedence and behaviour. All operators in Catspeak are left-associative.

| Name | Precedence | Description |
|:--- |:--- |:--- |
| `%` | 5 | Remainder |
| `*` | 4 | Multiplication |
| `/` | 4 | Division |
| `//` | 4 | Integer division |
| `-` | 3 | Subtraction |
| `+` | 3 | Addition |
| `++` | 3 | String concatenation |
| `==` | 2 | Relational equals |
| `!=` | 2 | Relational not-equals |
| `>` | 2 | Relational greater-than |
| `>=` | 2 | Relational inclusive greater-than |
| `<` | 2 | Relational less-than |
| `<=` | 2 | Relational inclusive less-than |
| `!` | 2 | Unary logical negation |
| `~` | 2 | Unary bitwise negation |
| `>>` | 2 | Bitwise right-shift |
| `<<` | 2 | Bitwise left-shift |
| `&&` | 1 | Logical **AND** |
| `&` | 1 | Bitwise **AND** |
| `^^` | 0 | Logical **XOR** |
| `^` | 0 | Bitwise **XOR** |
| `\|\|` | 0 | Logical **OR** |
| `\|` | 0 | Bitwise **OR** |