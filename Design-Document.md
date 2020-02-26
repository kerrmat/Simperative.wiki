# Matthew Kerr and Lane Thompson
#### 25 February 2020
#### CS 381
#### Final Project Design Document

### Introduction

Language Name - Simperative

Language Paradigm - Imperative

Unique - Program is fully divided into functions.  The first function is considered “Main” and runs all other programs.


### Design

*What features does your language include? Be clear about how you satisfied the constraints of the feature menu.*

- 1 - Boolean Expression type and Integer Expression Type - Can be resolved into Bool/Int
  - Level: Core 
- 2 - If conditional statements are fully supported in Cmd type
  - Level: Core
- 3 - While loops developed syntactically, but not semantically
  - Level: Core
- 4 - Variables are all stored inside Env type, which is an array of variable values.
  - Level: Core
- 5 - Functions can be defined and run from CMDs
  - Level: Sugar

#### Extra Features
- 1 - Strings and operations - Including a string expression type that supports concatenation and sub strings.
  - Level: Library
- 2 - Static Type System - Expressions are split into Boolean and integer expressions. Variable will be checked before calling the variable.
  - Level: Core

*What are the safety properties of your language? If you implemented a static type system, describe it here. Otherwise, describe what kinds of errors can occur in your language and how you handle them.*

- Simperative is a statically typed language. The semantic domain contains errors and calling a variable that doesn't exist will cause the function to return an error.

## Implementation

*What semantic domains did you choose for your language? How did you decide on these?*

- Simperative uses an Env type to store semantic information, which can either hold a list of variables describing the state of the environment after execution or an error.  Running semantic functions on either the Program, Function, or Cmd types will return an Env.

*Are there any unique/interesting aspects of your implementation you’d like to describe?*

- All variables and functions in a Simperative program are considered to be global and public, so they are accessible from anywhere within the program.



