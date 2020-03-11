# Matthew Kerr and Lane Thompson
#### 25 February 2020
#### CS 381
#### Final Project Design Document

### Introduction

Language Name - Simperative

Language Paradigm - Imperative

Unique - Program is fully divided into functions.  The first function is considered “Main” and runs all commands and other functions.


### Design

*What features does your language include? Be clear about how you satisfied the constraints of the feature menu.*

- 1 - Boolean Expression type and Integer Expression Type - Semantic Domain for Expressions is Boolean/Integer respectively.  Boolean Expressions can be Variable References, Boolean Literals, A comparison between two int expressions, a comparison between two string expressions, or logic performed on two boolean expressions.  Integer Expressions can be Variable References, Integer Literals, Arithmetic Operations of Int Expressions, and Negative Int Ecpressions.  
  - Level: Core 
- 2 - If conditional statements are fully supported in Cmd type.  The If statement has 3 parameters, a boolean expression to determine which command to run, and two commands.
  - Level: Core
- 3 - While loops developed syntactically, but not semantically.  Given two parameters, a boolean expression, and a cmd to run while the boolean expression resolves to true.
  - Level: Core
- 4 - Variables are all stored inside Env type, which contains four different arrays: an array of int variables, an array of bool variables, an array of String variables, and an array of Functions.
  - Level: Core
- 5 - Functions can be defined in the Function Array that is part of a Program, which will inizialize them into the function array in the Env variable.  Functions can be run by name from a CMD.
  - Level: Sugar

#### Extra Features
- 1 - Strings and operations - Including a string expression type that supports concatenation. String comparison supported in the bool expression type.
  - Level: Core
- 2 - Static Type System - Expressions are split into Boolean, Integer, and String expressions. We have built type checker functions as part of the compilation process to check for type errors before the program is executed.
  - Level: Core

*What are the safety properties of your language? If you implemented a static type system, describe it here. Otherwise, describe what kinds of errors can occur in your language and how you handle them.*

- Simperative is a statically typed language.  This means that we have type checker functions that will ensure that all types in a program are valid, and that there will not be any type errors during execution.  The semantic domain contains errors and calling a variable that doesn't exist will cause the function to return an error in the Env variable.

## Implementation

*What semantic domains did you choose for your language? How did you decide on these?*

- Simperative uses an Env type to store semantic information, which can either hold lists of variables and functions describing the state of the environment after execution or an error.  Running semantic functions on either the Program, Function, or Cmd types will return an Env.

*Are there any unique/interesting aspects of your implementation you’d like to describe?*

- Simperative is a dynamically scoped language, which means that all variables and functions in a Simperative program are considered to be global and public, so they are accessible from anywhere within the program.  It also means that if an external variable is referenced, that variable will contain the last value during execution, not during compilation.  This choice was made for two reasons.  First, so that functions can be stored in the Env variable and accessed by any command anywhere within a program.  Second, so that functions can work with the primary Env variable, which is the Semantic Domain of the language, and the changes to the environment made in a function will affect the Environment outside the function.

- Additionally, because parameters are passed to a function via the Env variable, this means that function definitions can also be passed as parameters to functions, in which case they will be introduced to the Full Scope of the Program, and will be accessible anywhere.  We have added restrictions, however, that a function must already be in the Env variable to be called, so it is not valid to declare a function in the parameters of its own reference, and attempting to do this will return an Error for referencing a function that does not exist.



