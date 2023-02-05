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
I think text descriptions here would be redundant, so I'll just write correct and incorrect ways of writing a number in Quail.****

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
> **Refactor** answer to 3.3. You should store input, $\pi$, whole circumference and stringified answer in three separate variables.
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
> If condition is `true`, then code `action_if_true` will be done. Else if there is `else` construction, then code `action_if_falce` will be done. If there is no `else` and condition is not `true`, then nothing will happen, `if` will be just skipped.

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

## Chapter VIII: Through loop. While loop

## Chapter IX: Functions

## Chapter X: Lists. Indexing

## Chapter XI: For loop. Range. Sublist

## Chapter XII: Dictionaries. For loop unpacking

## Chapter XIII: Introduction to OOP. Classes, objects

## Chapter XIV: Inheritance

## Chapter XV: Static accessor

## Chapter XVI: System types' classes. Type customization

## Chapter XVII: Exceptions

## Chapter XVIII: Variable modifiers. Polymorphism

## Chapter XIX: Using external libraries. Library `lang/random`

## Chapter XX: Creating libraries

## Chapter XXI: Events. Event handlers

## Chapter XXII: Threading. Asynchronous code

## Chapter XXIII: Preprocessor

## Chapter XXIV: Variable references. Memory organization

## Chapter XXV: Getting started with QML

## Chapter XXVI: Using `lang/reflect`

## Chapter XXVII: JavaAdapter. Using `lang/ji`

## Chapter XXVIII: Making Quail embeds with Java

## Chapter XXIX: Where to go further?

## Appendix I: Syntax reference

## Appendix II: Std library

## Appendix III: Bundled libraries
