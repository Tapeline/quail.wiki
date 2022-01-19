# Outdated for 0.5! To be rewritten

### Staring the QInterpreter

So, it's pretty simple.
First thing you need to do is specify the path to Quark Source Code file.
```
-<=====>- Welcome to Quark interpreter -<=====>-
::::            Quark v0.1-alpha            ::::
::::           (C) Tapeline, 2021           ::::
-<=====>--------------------------------<=====>-
:::: Type in path to Quark Source Code> 
this/is/your/path
```
Then, type `true` if you'd like to see the Lexer and Parser 's results (Token list and AST) or `false` if not.
```
:::: Do you want to see debug messages
:::: (Tokens, AST, etc.)? Type true|false>
hereisyourchoice
-<=====>--------------------------------<=====>-
```
And the program starts!


### Getting errors
100 code (QLexer) - you have misspelled something

101 code (QParser) - seems something is out of order

102 code (QNodeRunner) - some logical errors