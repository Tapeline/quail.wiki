# Getting started with Quail

## 1. Types

### 1.1 Overview

There are 6 types

| Type name | In code | Purpose |
| --- | --- | --- |
| Boolean | `bool` | Boolean values (true/false) |
| Number | `num` | Number values (integers and floats) |
| String | `string` | String values |
| List | `list` | A collection of different values` |
| Container | `container` | A collection of different values stored in `key = value` structure |
| Metacontainer | `metacontainer` | Container, but when function, stored in it, called - it'll receive reference to it's container as 1st arg. (Much like `self` in Python) |

This table can remind you about Lua. Yes, Quail is inspired by Lua.

### 1.2 Definition ang usage

```
bool_val = false

num_val = 1
num_val_float = 1.5
num_val_negative = -3.14
num_val_incorrect_definition = .404 # Instead, you should write 0.404

string_val = "String"
string_val_incorrect_escape = "This is a double quote - \""
# It will return lexing error. Use this instead:
string_val_acceptable_escape = "This is a double quote - &q;"

list_val = [0, "hello", true, [1, 2, 3], bool_val, num_val]

container_val = {name = "Mark", age = 19}

s1 = tostring bool_val
s2 = tostring num_val
s3 = tostring list_val
s4 = tostring container_val
```

We'll talk about metacontainers a bit later.

## 2. Unary operators

Unary operator accepts only one operand in this way: `operator operand`

Let's see what unary ops are available in Quail

```
ref_val = reference to some_variable
ref_val_alt = &some_variable
# Reference can be used as normal variable.
# Quail automagically find referenced value

neg = negate 1.3
neg_bool = not true


out value  # like print(). Has \n at the end
put value  # like print(), but  without \n at the end

assert expression  # returns true if expression is true, but if not, will throw an error

block variable  # Makes variable immutable
unlock variable  # Opposite to block

destroy variable  # Deletes variable from memory

```
> To be done

## 3. Binary operators

Unlike unary ops, binary accept 2 operands like this `operand1 operator operand2`

E.g `2 + 2`

> ! ! !
> 
> Later on: a - 1st operand (left), b - 2nd operand (right)
> 
> ! ! !

### 3.1 Addition operator

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Adds two numbers |
| String | String | Concatenates two strings |
| List | List | Concatenates two lists |

### 3.2 Subtraction operator

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Subtract b from a |
| String | String | Remove all b in a ("hello" -  "llo" -> "he") |
| List | List | Remove all b in a ([3, 5, 7] - [7] -> [3, 5]) |

### 3.3 Multiplication operator

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Multiply two numbers |
| String | Number | Repeat a b times ("he" * 3 -> "hehehe") |
| List | Number | Repeat a b times ([0, 1] * 2 -> [0, 1, 0, 1]) |

### 3.4 Division operator

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Divide two numbers |
| String | Number | Split a into b parts ("hello" / 3 -> ["he", "ll", "o"]) |
| List | Number | Split a into b parts ([0, 1, 2, 3, 4] / 3 -> [[0, 1], [2, 3], [4]]) |

### 3.5 `pow` operator ^

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | a pow b |

### 3.6 Integer division //

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Divide two numbers (a = 10, b = 4 -> result =/= 2,5 but result = 2) |
| String | Number | Split a into b parts with same size ("hello" / 3 -> ["he", "ll"]) |
| List | Number | Split a into b parts with same size ([0, 1, 2, 3, 4] / 3 -> [[0, 1], [2, 3]]) |

### 3.7 Comparison operators (<, >, <=, >=)

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | Compare two numbers |
| String | Number | Compare size of a to b |
| List | Number | Compare size of a to b |
| String | String | Compare sizes of a and b |
| List | List | Compare sizes of a and b |

### 3.8 Comparison operators 2 (`!=`, `==`, also `is` and `is not`)

Whether a is equal to b or not. Much simpler, isn't it?

### 3.9 Remainder (%)

| a   | b   | Description |
| --- | --- | --- |
| Number | Number | a % b, nothing to explain here |

### 3.10 Logical `and`

> *omg, this is the longest article I've ever made*

| a   | b   | Description |
| --- | --- | --- |
| Bool | Bool | a and b are true? |

### 3.11 Logical `or`

| a   | b   | Description |
| --- | --- | --- |
| Bool | Bool | a or b are true? |
| Null | Null | Returns null |
| Object | Null | Returns a |
| Null | Object | Returns b |
| Object | Object | Returns a |

### 3.12 `instanceof` operator

> Alias: `is type of`

> To be written

### 3.13 `is the same type as` operator *(Maybe the longest ever operator name)*

> To be written

### 3.14 Field references

Unlike other languages, in Quail there are 2 other possible ways to access fields in object aside from `. <- the regular dot`

There is `'s` and `'` operator and `of` operator. Examples:

```
# assume that variable a has field x and function y
# The regular way:
out a.x
a.y()

# The 's way:
out a's x  # You can use in situations like this: student's grade
a's y()  # Also you can use ', when needed (e.g.: parents' names)

# The `of` way:
out x of a
y() of a
# Reverse way: `a.x`, but `x of a`!
```

> Congrats! You've read the longest page on Quail.docs!