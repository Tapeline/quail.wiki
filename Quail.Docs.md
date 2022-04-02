# Getting started with Quail

## 1. Types

### 1.1 Overview

There are 6 types

| Type name     | In code         | Purpose                                                                                                                                 |
| ------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Boolean       | `bool`          | Boolean values (true/false)                                                                                                             |
| Number        | `num`           | Number values (integers and floats)                                                                                                     |
| String        | `string`        | String values                                                                                                                           |
| List          | `list`          | A collection of different values`                                                                                                       |
| Container     | `container`     | A collection of different values stored in `key = value` structure                                                                      |
| Function      | `function`*     | Procedure to call
| Metacontainer | `metacontainer` | Container, but when function, stored in it, called - it'll receive reference to it's container as 1st arg. (Much like `self` in Python) |
*Also `func`, `method`, `staticmethod`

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

s1 = tostring(bool_val)
s2 = tostring(num_val)
s3 = tostring(list_val)
s4 = tostring(container_val)

# also you can use
num n
bool b
string s
list l
```

We'll talk about metacontainers a bit later.

## 2. Unary operators

Unary operator accepts only one operand in this way: `operator operand`

Let's see what unary ops are available in Quail

```
opposite = !true #also not, negate
negative = -10
check1 = exists s1 # true, because we've defined s1 above
check2 = exists whatOnEarthIsThisVariable # false
somelitter = null
check3 = exists somelitter # it can be strange but this is false. Why? Because setting variable to null is equal to deleting it
```

## 3. Binary operators

Unlike unary ops, binary accept 2 operands like this `operand1 operator operand2`

E.g `2 + 2`

> 
> Later on: a - 1st operand (left), b - 2nd operand (right)
> 

### 3.1 Addition operator

| a      | b      | Description              |
| ------ | ------ | ------------------------ |
| Number | Number | Adds two numbers         |
| String | String | Concatenates two strings |
| List   | List   | Concatenates two lists   |

### 3.2 Subtraction operator

| a      | b      | Description                                   |
| ------ | ------ | --------------------------------------------- |
| Number | Number | Subtract b from a                             |
| String | String | Remove all b in a ("hello" -  "llo" -> "he")  |
| List   | List   | Remove all b in a ([3, 5, 7] - [7] -> [3, 5]) |

### 3.3 Multiplication operator

| a      | b      | Description                                   |
| ------ | ------ | --------------------------------------------- |
| Number | Number | Multiply two numbers                          |
| String | Number | Repeat a b times ("he" * 3 -> "hehehe")       |
| List   | Number | Repeat a b times ([0, 1] * 2 -> [0, 1, 0, 1]) |

### 3.4 Division operator

| a      | b      | Description                                                         |
| ------ | ------ | ------------------------------------------------------------------- |
| Number | Number | Divide two numbers                                                  |
| String | Number | Split a into b parts ("hello" / 3 -> ["he", "ll", "o"])             |
| List   | Number | Split a into b parts ([0, 1, 2, 3, 4] / 3 -> [[0, 1], [2, 3], [4]]) |

### 3.5 `pow` operator ^

| a      | b      | Description |
| ------ | ------ | ----------- |
| Number | Number | a pow b     |

### 3.6 Integer division //

| a      | b      | Description                                                                   |
| ------ | ------ | ----------------------------------------------------------------------------- |
| Number | Number | Divide two numbers (a = 10, b = 4 -> result =/= 2,5 but result = 2)           |
| String | Number | Split a into b parts with same size ("hello" / 3 -> ["he", "ll"])             |
| List   | Number | Split a into b parts with same size ([0, 1, 2, 3, 4] / 3 -> [[0, 1], [2, 3]]) |

### 3.7 Comparison operators (<, >, <=, >=)

| a      | b      | Description              |
| ------ | ------ | ------------------------ |
| Number | Number | Compare two numbers      |
| String | Number | Compare size of a to b   |
| List   | Number | Compare size of a to b   |
| String | String | Compare sizes of a and b |
| List   | List   | Compare sizes of a and b |

### 3.8 Comparison operators 2 (`!=`, `==`, also `is` and `is not`)

Whether a is equal to b or not. Much simpler, isn't it?

### 3.9 Remainder (%)

| a      | b      | Description                    |
| ------ | ------ | ------------------------------ |
| Number | Number | a % b, nothing to explain here |

### 3.10 Logical `and`

> *omg, this is the longest article I've ever made*

| a    | b    | Description       |
| ---- | ---- | ----------------- |
| Bool | Bool | a and b are true? |

### 3.11 Logical `or`

| a      | b      | Description      |
| ------ | ------ | ---------------- |
| Bool   | Bool   | a or b are true? |
| Null   | Null   | Returns null     |
| Object | Null   | Returns a        |
| Null   | Object | Returns b        |
| Object | Object | Returns a        |

### 3.12 `instanceof` operator

> Alias: `is type of`

| a      | b      | Description            |
|--------|--------|------------------------|
| Object | String | If Object is type of b |


### 3.13 `is the same type as` operator *(Maybe the longest ever operator name)*

| a      | b      | Description                    |
|--------|--------|--------------------------------|
| Object | Object | If a's type's equal to b's type|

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

### 3.15 Range operator `:`

| a      | b      | Description                                                      |
|--------|--------|------------------------------------------------------------------|
| Number | Number | Returns a list contains all ints from a to b (including a and b) |

### 3.16 Stepped range operator `a : b step c`

| a      | b      | c      | Description                                                                           |
|--------|--------|--------|---------------------------------------------------------------------------------------|
| Number | Number | Number | Returns a list contains all ints from a to b (including a and b) with difference of c |
|        |        |        | Example: 0 : 10 step 2 -> [0, 2, 4, 6, 8, 10]                                         |

### 3.17 Linking operator `<-`

| a             | b      | Description                                           |
|---------------|--------|-------------------------------------------------------|
| Some variable | Object | Link (don't create a copy) name `a` to value `b`      |
|               |        | Funny Fact: This was a bug, turned up being a feature |

### 3.18 Assignement operator `=`

| a             | b      | Description                                          |
|---------------|--------|------------------------------------------------------|
| Some variable | Object | Create a copy of `b` and store it in `a`             |

## 4. Blocks
Block is a statement that can hold multiple statements
Block can be opened with these keywords: `do`, `does`, `with`, `has`, `{`
And it should be closed with one of these: `end`, `}`

## 5. Functions

```
# declaring a function
function sayhi { # it does not receive any args
    out("Hi")
}

function opposite(n) {
    return not n
}

function sum(a, b) {
    return a + b
}

# since all of these 3 functions have only one statement, they can be simplified to:
function sayhi out("Hi")
function opposite(n) return not n
function sum(a, b) return a + b

# also you can declare anonymous functions and then assign them to variable, or pass as value
anonfun = function (somearg) return somearg is type of "num"

# calling
functionToCall(arg0, arg1...)

# function can receive as many args as you want
# there can be 3 cases:
# 1. Insufficient args => all args that weren't passed will be null
# 2. Sufficent args => everything as it is
# 3. Too much args => extra args will be ignored

# multiple calls f()()()... allowed
```

## 6. Lists and their methods

### 6.1 Few words about list
List is a structure that holds multiple values identified by integer number starting with 0
```
list l # < These 2 are equal
l = [] # |
l1 = [1, "b", false, null, [1, 2]] # any values can be stored
```

### 6.2 List methods
| Syntax            | Description                                       |
|-------------------|---------------------------------------------------|
| add(value)        | Add value to a list                               |
| find(value)       | Returns index of first occurence of value in list |
| get(index)        | Get value at index                                |
| remove(index)     | Remove value from list by index                   |
| removeitem(value) | Remove value from list                            |
| reverse()         | Returns a reversed list                           |
| size()            | Returns size of list                              |

## 7. Containers and their methods

### 7.1 Few words about container
Container is a structure 
_To be written_

## 8. Metacontainers a.k.a. classes
_To be written_

## 9. Libraries
_To be written_

## 10. Built-ins

### 10.1 Variables
| Name     | Value             |
|----------|-------------------|
| nothing  | null              |
| million  | 1'000'000         |
| trillion | 1'000'000'000'000 |
| billion  | 1'000'000'000     |

### 10.2 Functions
| Name                    | Description                                             |
|-------------------------|---------------------------------------------------------|
| out(value)              | Print value with \n                                     |
| put(value)              | Print value                                             |
| input(value)            | Print value and wait for input then return user's input |
| clock()                 | Get current time in seconds                             |
| millis()                | Get current time in milliseconds                        |
| fileread(path)          | Get contents of file                                    |
| fileexists(path)        | Check if file exists                                    |
| filewrite(path, content)| Write to file (Write, not append)                       |
| tostring(value)         | Convert value to string                                 |
| tonum(value)            | Convert value to num                                    |
| tobool(value)           | Convert value to bool                                   |
| refreshtypes()          | See 8.3                                                 |

## 11. Instructions
One word simple commands
```
break # break a loop
continue # jump to a next iteration
memory # dump memory contents to console
breakpoint # dump memory contents to console and wait
```

## 12. Effects
Syntax: `EFFECT EXPRESSION`

```
use "lib" # also using and deploy. For more info see 9.
return value # return value
assert expr # throws an error when expr is false or null
throw "error" # throws an error
```

## 13. Constructions
_To be written_


# Th-th-th that's all folks!