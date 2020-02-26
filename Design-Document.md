# Matthew Kerr and Lane Thompson
#### 25 February 2020
#### CS 381
#### Final Project Design Document

## Introduction

Language Name - Simperative

Language Paradigm - Imperative

Unique - Program is fully divided into functions.  The first function is considered “Main” and runs all other programs.


## Design

*What features does your language include? Be clear about how you satisfied the constraints of the feature menu.*

- 1 - Boolean Expression type and Integer Expression Type - Can be resolved into Bool/Int
  - Level: Core 
- 2 - If conditional statements are fully supported in Cmd type
  - Level: Core
- 3 - While loops developed syntactically, but not semantically
  - Level: Core
- 4 - Variables are all stored inside Env type, which is an array of variable values.
  - Level: Core
- 5 - Functions can be defined - cannot be called, no parameter support

No Extra Features have been implemented yet - we can talk about design

*What level does each feature fall under (core, sugar, or library), and how did you determine this?*


*What are the safety properties of your language? If you implemented a static type system, describe it here. Otherwise, describe what kinds of errors can occur in your language and how you handle them.*

Contains Maybe type when searching for a variable name, in case variable does not exist.  If variable does not exist will return Nothing.  If a variable doesn't exist, the environment value is set to error and the program is terminated.


## Implementation


*What semantic domains did you choose for your language? How did you decide on these?*

Currently, the Program, Function, and Cmd types all have Env or Error as the semantic domain, which is a list of variables describing the state of the program.

*Are there any unique/interesting aspects of your implementation you’d like to describe?*



