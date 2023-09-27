# Getting started with Quail (v2.0+)

> UNDER CONSTRUCTION

## Chapter 0: Prerequisties

To begin Quail development, you must install Quail interpreter ( [Download]() ) and choose a text editor, that at least has Quail syntax highlighting ( [Comparison]() ).

After doing that, you can write a simple "Hello, world" to test your development environment. Here's a snippet:

```lua
print("Hello, world!")
```

We will use `print(something)` construction a lot, so try to remember how that's written.

## Chapter I: Numbers, operators and expressions

Computers were designed to calculate something, so let's make our computer do what it's supposed to do.

To calculate something on your own, you should have some numbers and math symbols. E.g. `2 + 4 * 5`. This is what's known as an **expression**.

In programming we also use expressions and, in fact, they are pretty similar to math expressions. We can write expression written above and try to make computer calculate it for us.

> Practice 1.1:
> 
> Write a program that calculates `2 + 4 * 5` and puts the answer into the console

If you didn't manage to write a functioning program, don't give up - you're just learning. Anyway, there's snippet for 1.1:

```lua
print(2 + 4 * 5)
```

So, what do we see here? 3 numbers and 2 operators, right? As you can see, we can introduce a number just by writing it down. And notice this thing - `4 * 5` is calculated first, as we do it in maths. This is called **operator precedence**, when one operation is preferred over another.

Are you ready for another practice?

> Practice 1.2:
> 
> Try to modify program from 1.1 and make it calculate `2 + 4` first.
> 
> *Hint: programming is a lot like maths*

So, there the answer:

```lua
print(  (2 + 4) * 5  )
```

Again, just like in maths, we use () to denote preferred operation.

Also, notice that I put lots of whitespaces between `(())` ? Actually, it does not make any difference, it just makes it easier to read. But this is not the way it should be written. In actual projects there's no big whitespaces between braces and the snippet looks like:

```lua
print((2 + 4) * 5)
```

And it still acts the same! Remember - whitespaces do not make big difference.

> Practice 1.3:
> 
> Write a program that calculates sum of 10 and 45, then multiplies it by 2
> 
> **Challenge: ... and then divides it by 3**

There are the answers:

```lua
print((10 + 45) * 2)
```

```lua
print((10 + 45) * 2 / 3)
```

So, we have another new operation - division and it is denoted by `/` slash. Actually, there are more than 4 basic arithmetic operations. I've listed them below:

| Operator  | Operation                                            | Example          |
| --------- | ---------------------------------------------------- | ---------------- |
| a `+` b   | Sum `a` and `b`                                      | `2 + 4 == 6`     |
| a `-` b   | Subtract `b` from `a`                                | `3 - 5 == -2`    |
| a `*` b   | Multiply `a` and `b`                                 | `7 * 6 == 42`    |
| a `/` b   | Divide `a` by `b`                                    | `5 / 2 == 2.5`   |
| a `//` b  | Divide `a` by `b` and make result an integer (floor) | `5 // 2 == 2`    |
| a `^` b   | `a` in power of `b`                                  | `6 ^ 2 == 36`    |
| a `%` b   | Division remainder                                   | `5 % 2 == 1`     |
| - `a`     | Negative `a`                                         | `-(2 + 3) == -5` |
| a `^` 0.5 | Square root of `a`                                   | `25 ^ 0.5 == 5`  |

Pretty simple, isn't it?

Another thing I want to cover in this chapter is negative and non-integer numbers.
I think text descriptions here would be redundant, so I'll just write correct and incorrect ways of writing a number in Quail.

**Correct:**

```lua
print(2)
print(-4)
print(0.5)
print(-0.6)
print(3.1415)
print(4000000)
```

**Incorrect:**

```lua
print(0,4)
print(.4)
print(-.3)
print(4_000_000)
```

So now, when we have covered everything about numbers, let's proceed to the final practice.

> Practice 1.4
> 
> Write a program that calculates sqrt of one thrid of the circumference (length of a circle's outline) of a circle with $R = 4 + 5$ (radius)
> 
> Tip: The formula is $\sqrt {{2 \pi R} \over {3}}$
> 
> **Do not delete this program, we'll return to it later**

Answer to final practice:

```lua
print(((2 * 3.1415 * (4 + 5)) / 3) ^ 0.5)
```

## Chapter II: First meeting with strings

Our output from 1.4 is not very informative. It's only a number without any description. Let's now add a label to this output. And to do that we'll need **strings**.

String is basically text. Syntactically, it's denoted with double quotes `"` at the start and at the end. Example:

```lua
print("Oh, hello there!") 
```

But how we can add some description, like `Answer is` to our number input? You can use `+` operator to **add string to another string**. Let's try it!

```lua
print("Answer is " + ((2 * 3.1415 * (4 + 5)) / 3) ^ 0.5)
```

And... This returns an error. Why? That's the reason: we are trying to add **string to a number**, not **string to string**. We can convert number to string using **type conversion**

> Type to string conversion
> 
> Syntax: `string(value)`
> 
> Returns: A string containing text representation of `value` 

Try to fix our snippet by yourself!

> Practice 2.1:
> Modify the snippet and make it work without errors
> 
> Snippet:
> 
> ```lua
> print("Answer is " + ((2 * 3.1415 * (4 + 5)) / 3) ^ 0.5)
> ```
> 
> **Do not delete this program, we'll return to it later**

The answer is:

```lua
print("Answer is " + string(((2 * 3.1415 * (4 + 5)) / 3) ^ 0.5))
```

We'll come to strings later, but for now this knowledge is enough.

## Chapter III: Input and number conversion

Imagine that you should make a program that can calculate $\sqrt {{2 \pi R} \over {3}}$ for any $R$. End user 90% chance knows nothing in programming, so he cannot just take an editor, open your source code and modify the expression. What should you do then? The answer is - make your program capable of getting user input.

At the moment we know only one function - `print`. It takes some value and puts into console. Now welcome its relative - `input`! 

> `input` Function
> 
> Syntax: `input()` or `input(message)`
> 
> Action: Waits until user puts something in console and presses `Enter`, then returns inputted value. If `message` is provided, then prints an input prompt
> Returns: `string`

Get ready for another task

> Practice 3.1:
> 
> Modify answer from 2.1 to take input instead of hard-coded radius.
> 
> Do not forget: $R$ was $4 + 5$

The answer is:

```lua
print("Answer is " + string(((2 * 3.1415 * input()) / 3) ^ 0.5))
```

But, does it work? Let's test it. Unfortunately, no. And the reason here is similar to reason why snippet from **Chapter II** did not work. We are trying to **multiply a number by a string**. This is not possible, so Quail gives an error. And the solution is actually very similar to 2.1 solution. Just add a type conversion. But this time - **from string to number**. 

> Type to number conversion
> 
> Syntax: `num(value)`
> 
> Returns: Number representation of a `value`
> 
> Can throw an error when `value` is not a valid number

So, here's another practice:

> Practice 3.2:
> 
> Modify the snippet and make it work
> 
> ```lua
> print("Answer is " + string(((2 * 3.1415 * input()) / 3) ^ 0.5))
> ```

And the answer is:

```lua
print("Answer is " + string(((2 * 3.1415 * num(input())) / 3) ^ 0.5))
```

The final practice:

> Practice 3.3:
> 
> Modify the 3.2 answer and make it display an input prompt `"R="` 
> 
> **Do not delete this program, we'll return to it later**

Answer to final practice:

```lua
print("Answer is " + string(((2 * 3.1415 * num(input("R="))) / 3) ^ 0.5))
```

Our snippet gets bigger and more complicated overtime, but don't worry - we'll resolve this problem right now.

## Chapter IV: Variables and null

It will be great if we could not only calculate, but also store data. And, actually, we can! We can use **variables**.

Variable is some sort of a cell in memory. It has a name and a value assigned to it. We can assign any variable at any moment using this syntax: `variable = value`. We can retrieve data from variable just by writing its name. Referencing to unassigned variable returns `null`.

**Variable name can contain only A-Z, a-z letters, underscores, and numbers (only after at least one letter)**

**Correct variable names**: `hello`, `d2`, `this_is_MY_variable`

**Incorrect variable names**: `@hello`, `2d`, `this is MY variable`

Example of variable usage:

```lua
a = 10 + 5
b = num(input())
print(a * b + 45)
```

> Practice 4.1
> 
> **Refactor** answer to 3.3. You should store input, $\pi$, whole circumference and stringified answer in four separate variables.
> 
> *Refactoring is the process of restructuring code, while not changing its original functionality. The goal of refactoring is to improve internal code by making many small changes without altering the code's external behavior*
> 
> **Do not delete this program, we'll return to it later**

Answer to 4.1:

```lua
R = num(input("R="))
pi = 3.1415
C = 2 * pi * R
answer = string((C / 3) ^ 0.5)
print("Answer is " + answer)
```

Now your program is looking way better and you can clearly tell what part of it does what.

One little thing I need to tell you about - the `null`. Null is literally nothing. It's not even $0$. You cannot anything with `null`, if you'll try - it'll give an error.

## Chapter V: Booleans and logic operations

Let me introduce new data type - `boolean`. Boolean is a very simple type, it can represent only either false or true value. In Quail, you can write `false` or `true` to create a boolean. There are also available opertions for booleans and type converter.

> Type to boolean conversion
> 
> Syntax: `bool(value)`
> 
> Returns: New boolean value that matches the `value`
> 
>                 If `value` is string then acceptable values are `"true"` or `"false"`
> 
>                 If `value` is number then any value apart from `0` will be `true`, `0` will be  `false`
> 
> Can throw an error if `value` is not a boolean.

Boolean operations:

| Operator               | Operation       | Example                                                                              |
| ---------------------- | --------------- | ------------------------------------------------------------------------------------ |
| a `and` b<br/>a `&&` b | Logic 'and'     | `true and false == false`<br/>`true and true == true`<br/>`false and false == false` |
| a `or` b<br/>a `\|     | ` b             | Logic 'or'                                                                           |
| `!` a                  | Logic inversion | `!true == false`<br/>`!false == true`                                                |

Also `or` is a bit special. If `a` and `b` operands are booleans, then it acts as logic 'or', but in other case, table below is applied:

| a        | b        | a `or` b       |
| -------- | -------- | -------------- |
| Not null | Not null | Returns `a`    |
| Null     | Not null | Returns `b`    |
| Not null | Null     | Returns `a`    |
| Null     | Null     | Returns `null` |

There are also available comparison operators:

| Operator | Operation                            | Example           |
| -------- | ------------------------------------ | ----------------- |
| a `>` b  | `a` is greater than `b`?             | `4 > 2 == true`   |
| a `<` b  | `a` is less than `b`?                | `4 < 2 == false`  |
| a `>=` b | `a` is greater than or equal to `b`? | `3 >= 3 == true`  |
| a `<=` b | `a` is less than or equal to `b`?    | `5 <= 3 == false` |
| a `==` b | `a` is equal to `b`?                 | `6 == 6 == true`  |
| a `!=` b | `a` is not equal to `b`?             | `5 != 6 == true`  |

Now when you know a lot more about logic and comparison, get ready for practice.

> Practice 5.1:
> 
> - Modify answer to 4.1 and make it ask not only radius, but also user's expectations about the value. Then, print message that says was user correct or not.
>   
>   *Tip: look how $R$ is inputted*
> 
> - Also make it calculate just the circumference.
>   
>   *Tip: delete the `answer` variable, and convert to string only circumference*
> 
> **Do not delete this program, we'll return to it later**

And the answer is:

```lua
R = num(input("R="))
expects = num(input("Guess: "))
pi = 3.1415
C = 2 * pi * R
print("Answer is " + string(C))
print("Did expectations met? " + string(expects == answer))
```

## Chapter VI: Branching

At the moment we can input negative radius and that is a problem. But now we can check whether the value is positive (`x > 0`). And now let me introduce the first construction - `if`. 

> `if` construction
> 
> Syntax: 
> 
> ```lua
> if condition
>     action_if_true
> else
>     action_if_false
> ```
> 
> Else can be skipped:
> 
> ```lua
> if condition
>     action_if_true
> ```
> 
> If condition is `true`, then code `action_if_true` will be done. Else if there is `else` construction, then code `action_if_false` will be done. If there is no `else` and condition is not `true`, then nothing will happen, `if` will be just skipped.

> Notice that `    ` space. This can be achieved through pressing `TAB` key.

With this construction we can check something and make decisions. E.g.:

```lua
n = 432552
guess = num(input("Enter your guess"))
if n == guess
    print("You've guessed the number!")
else
    print("Sorry. You are incorrect.")
```

This snippet provides us possibility to set some number and then make user guess it. If user is correct, then one message will be displayed, else other.

> Practice 6.1
> 
> - Now modify the program, so that it will display an error if user's $R < 0$, else it will display $2{\pi}R$
> 
> - Also, remove guessing functionality
> 
> **Do not delete this program, we'll return to it later**

And here comes the answer:

```lua
R = num(input("R="))
pi = 3.1415
C = 2 * pi * R
if R < 0
    print("R < 0!")
else
    print("Answer is " + string(C))
```

## Chapter VII: Statements and blocks

Let's say we want to put more than one line into `if` construction. How we can do that? One could think about this kind of approach:

```lua
R = num(input("R="))
if R < 0
    print("R < 0!")
    print("Try again")
```

But when we run that program, `Try again` is printed every time, even if `R >= 0`. That is because of how language sees your code.

There is a basic concept, that's called **statement**. According to Wikipedia, 

> **statement** is a syntactic unit of an imperative programming language that expresses some action to be carried out. A program written in such a language is formed by a sequence of one or more statements. A statement may have internal components (e.g. expressions)

To put it simply, a statement can be equated to the line: one line - one statement.

The `if` construction looks for **one** statement after condition and then considers the `if` section complete. To pack multiple statements to one we can use **blocks**.

Block is a statement that contains an ordered collection of statements. When block is being executed, each statement in that block will be executed one-by-one from the first to the last. Blocks are usually denoted with curly braces, but in Quail there are other ways to denote blocks:

```lua
# The normal way
if condition {
    print("This is statement 1")
    print("This is statement 2")
    print("This is statement 3")
}


# The Lua way
if condition then
    print("This is statement 1")
    print("This is statement 2")
    print("This is statement 3")
end


# The Python way
if condition:
    print("This is statement 1")
    print("This is statement 2")
    print("This is statement 3")


# Btw, you can wrap single or no statements whatsoever:
if condition {}
if condition {
    print("This is the only statement")
}
```

For simplicity, we will use curly-brace-denoted block throughout this whole tutorial.

> Practice 7.1
> 
> - Modify your program to print "Try again!" after printing "R < 0!"
> 
> **Do not delete this program, we'll return to it later**

The answer is:

```lua
R = num(input("R="))
pi = 3.1415
C = 2 * pi * R
if R < 0 {
    print("R < 0!")
    print("R < 0!")
} else
    print("Answer is " + string(C))
```

## Chapter VIII: Through loop. While loop

Keep your circumference calculator and start a new program.

Now we want to calculate a factorial of some inputted number.

> *Factorial of $n$ is a product of all numbers from $1$ to $n$, including $n$. Often written as $n!$*
> 
> *Example: $4! = 1 \cdot 2 \cdot 3 \cdot 4$*

How do we do that? Now loops will come in handy.

**Loop** is a statement that is executed many times, while some condition is met.

The simplest loop is **while**:

> `while` construction
> 
> Syntax:
> 
> ```lua
> while condition
>     statement
> ```
> 
> Executes `statement` repeatedly while `condition == true`

So, how we should calculate the factorial? We can start from $1$, multiply by this number, increase it by $1$. Continue this while this number is less than or equal to $n$. You can try to write it yourself. *Tip: introduce 3 variables: `n`  for inputted number, `i`  for increasing number and `r`  for result*

The answer is:

```lua
n = num(input())
i = 1
r = 1
while i <= n {
    r = r * i
    i = i + 1
}
print(r)
```

This will give us the factorial. But is does look quite ugly, doesn't it? We can fix this using `through` loop:

> `through` construction
> 
> Syntax:
> 
> ```lua
> through start_number:end_number as iterator
>     statement
> ```
> 
> Behaviour:
> 
> Starts at `iterator = start_number` Executes `statement` and each time moves `iterator` by $1$. Continues while `iterator < end_number`.
> 
> Example:
> 
> ```lua
> through 1:11 as i {
>     print(i)
> }
> ```
> 
> Will output:
> 
> ```
> 1
> 2
> 3
> 4
> 5
> 6
> 7
> 8
> 9
> 10
> ```
> 
> Note that 11 is not included. To include it, write `:+` instead of `:`:
> 
> ```lua
> through 1:+11 as i {
>     print(i)
> }
> ```
> 
> Will output:
> 
> ```
> 1
> 2
> 3
> 4
> 5
> 6
> 7
> 8
> 9
> 10
> 11
> ```

Ready for another practice?

> Practice 8.1
> 
> Rewrite previous factorial program using `through` instead of `while`
> 
> *Tip: do not forget to include $n$ in loop*
> 
> **Do not delete this program, we'll return to it later**

The answer is:

```lua
n = num(input())
r = 1
through 1:+n as i
    r = r * i
print(r)
```

## Interchapter practice I:

> Combine your circumference calculator and factorial calculator into one program
> 
> *Tip: first ask user for the action (factorial or circumference) then with `if` and `==` choose the right code.*
> 
> *Tip 2: you can combine `else` and `if` to make conditional else*
> 
> **Do not delete this program, we'll return to it later**

The answer is:

```lua
action = input("Circumference (C) or Factorial (F)? ")
if action == "C" {
    R = num(input("R="))
    pi = 3.1415
    C = 2 * pi * R
    if R < 0 {
        print("R < 0!")
        print("R < 0!")
    } else
        print("Answer is " + string(C))
} else if action == "F" {
    n = num(input())
    r = 1
    through 1:+n as i
        r = r * i
    print(r)
}
```

## Chapter IX: Functions

Despite all your tries, code again looks quite messy. Let's see another instrument for making code clearer - a **function**.

Function is a packaged sequence of program instructions that performs a specific task. This function can then be used in programs wherever that particular task should be performed.

> `function` construction
> 
> Syntax:
> 
> ```lua
> function function_name()
>     statement
> ```
> 
> or
> 
> ```lua
> function function_name(function_argument1, function_arg2, ...)
>     statement
> ```

We can **call a function** using its name and a pair of round braces:

```lua
function_name()
```

We can also **return a value from a function**:

```lua
function add(a, b) {
    return a + b
}

c = add(5, 9)
print(c)
```

Let's now split our code using functions. Yes, another practice!

> Practice 9.1
> 
> Split your code into different functions - one for circumference, other for factorial
> 
> **Do not delete this program, we'll return to it later**

The answer is:

```lua
function circumference() {
    R = num(input("R="))
    pi = 3.1415
    C = 2 * pi * R
    if R < 0 {
        print("R < 0!")
        print("R < 0!")
    } else
        print("Answer is " + string(C))
}


function factorial() {
    n = num(input())
    r = 1
    through 1:+n as i
        r = r * i
    print(r)
}


action = input("Circumference (C) or Factorial (F)? ")
if action == "C"
    circumference()
else if action == "F"
    factorial()
```

The code is much more understandable now!

## Chapter X: Lists. Indexing

Let's now say we want to calculate average of some collection of numbers. We can do it easily with 2 numbers:

```lua
a = num(input())
b = num(input())
print((a + b) / 2)
```

We can easily do it with 3 and 4 numbers, but when it comes to big sequences, e.g. 100 or 200 it becomes pretty difficult. And more than that, what if we want to calculate average of sequence of unknown size? **List** will come in handy. 

**List** is an ordered collection of different elements, with varying size. You can add, remove, insert, access elements and do much more with them.

> Defining an empty list `l = []`
> 
> Defining a list: `l = [1, 3, 5, 7]`
> 
> Adding element to list `l.add(9)` => `[1, 3, 5, 7, 9]`
> 
> Removing element from list `l.remove(1)` => `[3, 5, 7, 9]`
> 
> Accessing element in list `l[0]` => `3`. Note that in programming we count from zero, so `l[0] - first element`
> 
> Size of list `l.size()` => `4`

So, how do we input a varying-long sequence of numbers?

```lua
strings = input().split(" ")
numbers = []
through 0:strings.size() as i {
    numbers.add(num(strings[i]))
}
```

Let's explain every line:

1. We input a string and split it using space as separator
   
   > string.split(delimiter)
   > 
   > Splits string into parts using provided delimiter. Returns list of strings

2. We create an empty list, where we will put our numbers

3. Loop through 0 to size of string list, store in `i`

4. For each index, get string with corresponding index in `strings` list, convert it to a number and add it into `numbers` list

As a result, we get list `numbers` that contains all numbers, that user has inputted in the following format: `1 3 5 7 9`

> Practice 10.1
> 
> Make a new program that calculates average of all numbers inputted by user. Use code provided above.
> 
> *Tip: $avg(x_1, x_2,...,x_n) = {1 \over n } \cdot (x_1 + x_2 + ... + x_n)$*
> 
> **Do not delete this program, we'll return to it later**

Answer to 10.1:

```lua
strings = input().split(" ")
numbers = []
through 0:strings.size() as i {
    numbers.add(num(strings[i]))
}

sum = 0
through 0:numbers.size() as i {
    sum = sum + numbers[i]
}

print(sum / numbers.size())
```

## Chapter XI: For loop. Range. Sublist

Now, when we introduced lists, time has come for **range**, **sublist** and **for loop**.

Let's start with range: **Range** is a sequence of numbers from $n$ to $m$ (not including $m$ if denoted with `:`, included when denoted with `:+`), where each one differs from its neighbours by $k$. To say more correctly - range is an arithmetic progression. Syntax is: `n:m`, `n:m:k`, `n:+m`, `n:+m:k`.

Examples: 

- `0:5` = `[0, 1, 2, 3, 4]`

- `0:+5` = `[0, 1, 2, 3, 4, 5]`

- `3:0` = `[3, 2, 1]`

- `0:10:2` = `[0, 2, 4, 6, 8]`

Range immediatly creates a list, when it is being executed.

Moving forward to sublists: **Sublist** is a list that has been created from a certain part of other list, starting from index $n$ to $m$ (not including $m$ if denoted with `:`, included when denoted with `:+`) with a certain step $k$. Syntax is similar to range.

Examples:

Assume `l = ["a", "b", "c", "d", "e", "f"]`

- `l[0:2]` = `["a", "b"]`

- `l[0:+2]` = `["a", "b", "c"]`

- `l[0:+4:2]` = `["a", "c", "e"]`

There are a few tricks with sublists:

- `l[:2]` = `["a", "b"]`
  `l[:n]` - from start to $n$

- `l[4:]` = `["e", "f"]`
  `l[n:]` - from $n$ to end

- `l[::-1]` = `["f", "e", "d", "c", "b", "a"]`
  Basically, it says: from start to end, every element with step -1 (backwards), so it reverses the list

Let's move to **for list**:

> `for` construction
> 
> Syntax:
> 
> ```lua
> for iterator in collection
>     statement
> ```
> 
> Behaviour:
> 
> Start at first element in `collection`. `iterator` is the current element. Walks through all elements in collection, keeping original order.
> 
> Example:
> 
> ```lua
> for n in 0:5 {
>     print(n)
> }
> ```
> 
> Will output:
> 
> ```
> 0
> 1
> 2
> 3
> 4
> ```
> 
> Strings are also supported
> 
> ```lua
> for character in "abc" {
>     print(character)
> }
> ```
> 
> Will output:
> 
> ```
> a
> b
> c
> ```

> Practice 11.1
> 
> Refactor 10.1 using for loop
> 
> **Do not delete this program, we'll return to it later**

Answer to 11.1:

```lua
strings = input().split(" ")
numbers = []
for s in strings {
    numbers.add(num(s))
}

sum = 0
for n in numbers {
    sum = sum + n
}

print(sum / numbers.size())
```

#### Chapter XI Appendix I: List manipulation



## Chapter XII: Dictionaries. For loop unpacking

Let's take a break from maths, and do something else. So, what if your calculator needs to be able to display error messages in different languages? The easiest way to do it is a **dictionary**.

**Dictionary** is an _unordered_ key-value structure. Each unique key corresponds to certain value. Syntax is: `{key=value, key=value, key=value}`. You can put items into dictionary, access them, etc. Examples:

Assume `d = {"one" = 1, "two" = 2, "three" = 3}`

- `d["one"]` = `1`

- `d["ten"]` = `null` (that key is not present, so it's null)

- `d["ten"] = 10`

- `d["ten"]` = `10` (now we set "ten" -> 10)

- `d.keys()` = `["one", "two", "three", "ten"]` (not necessarily in that order)

- `d.values()` = `[1, 2, 3, 10]` (not necessarily in that order)

- `d.pairs()` = `[["one", 1], ["two", 2], ["three", 3], ["ten", 10]]` (not necessarily in that order)

- `d.size()` = `4` (number of key=value pairs)

Notice, that dictionaries, unlike lists and strings, do not have strict order, therefore there are no indexes. Dictionaries can only be iterated by keys:

```lua
for key in d.keys() {
    print(d[key])
}
```

Also you should note, that all keys in Quail must be strings.

Let's return to our **for loop**. It has a secret ability: it can iterate more that one iterator at once. Basically it works like that: let's say we have a loop `for a, b in l { ... }`. The loop will one-by-one go through elements of `l` and try to unpack them. If element is a list and its size is equal to iterator count, then each sub-element of that element will be mapped to its iterator. In any other case, there will be an error. Example:

```lua
d = {"a" = 1, "b" = 2, "c" = 3}
for key, value in d.pairs() {
    print(key)
    print(value)
    print("---")
}
```

Will output: (not necessarily in that order)

```
a
1
---
b
2
---
c
3
---
```

Let's return to our translator problem, here is the solution:

```lua
lang = {
    "en" = {
        "picked_language" = "Language picked",
        "farewell" = "Bye!"
    },
    "de" = {
        "picked_language" = "Sprache ausgewählt",
        "farewell" = "Tschuss!"
    }
}

userLang = input("Choose your language: ")
print(lang[userLang]["picked_language"])
print(lang[userLang]["farewell"])
```

We are storing dictionaries of different translations under their language keys, then letting user select language, then selecting suitable message dictionary and accessing messages from it.

> Practice 12.1
> 
> Modify the input line in program above to display all possible languages
> 
> *Tip: use keys() method*

Answer to 12.1:

```lua
lang = {
    "en" = {
        "picked_language" = "Language picked",
        "farewell" = "Bye!"
    },
    "de" = {
        "picked_language" = "Sprache ausgewählt",
        "farewell" = "Tschuss!"
    }
}

print("Available languages:")
for language in lang.keys() {
    print(language)
}
userLang = input("Choose your language: ")
print(lang[userLang]["picked_language"])
print(lang[userLang]["farewell"])
```

#### Chapter XII Appendix I: Dict manipulation

## Chapter XIII: Generators

## Chapter XIV: Introduction to OOP. Classes, objects

## Chapter XV: Inheritance

## Chapter XVI: Static accessor

## Chapter XVII: System types' classes. Type customization

## Chapter XVIII: Exceptions

## Chapter XIX: Variable modifiers. Polymorphism

## Chapter XX: Annotations and decorators

## Chapter XXI: Using external libraries. Library `lang/random`

## Chapter XXII: Creating libraries

## Chapter XXIII: Events. Event handlers

## Chapter XXIV: Threading. Asynchronous code

## Chapter XXV: Preprocessor

## Chapter XXVI: Variable references. Memory organization

## Chapter XXVII: Getting started with QML

## Chapter XXVIII: Using `lang/reflect`

## Chapter XXIX: Using `lang/ji`

## Chapter XXX: Where to go further?

**Congratulations!**

You have made it, you've read all the Getting Started's 30+ chapters. Now you can consider yourself a pro in Quail programming.

Now I recommend you save **Quail Core Docs** as a bookmark and look through it to learn about different built-in functions, classes and methods.

If you want to know even more about Quail, then you can proceed reading the **Quail Specification**

Thank you for using Quail!
