# Primitive Types
## Boolean
## Integer

`int number: 5`

## String
It is unclear as of now if this will be a primitive or constructed type. It may depend on the implementation (i.e. see the literature from Sebesta on types and the different ways to construct strings). 

`string name: "Dory"`

## Species
It is also unclear whether this will actually be a primitive or constructed type as of yet.

`species a: 10`

## Float (Not prioritized)


# Constructed Types

## Reaction

Declared: `reaction`

Declared and initialized: `reaction ab: a => b + c`

Literal: `a => b + c`

## Addition

Declared: ´+´

Declared and initialized: ´a + b´

Literal: `b + c`

## Expression

super class which is inherited by classes such as: Addition, multiplication, number, Variable, Reaction and VariableDeclaration.

## Multiplication

Declared: ´*´

Declared and initialized: ´a * b´

Literal: `3 * 4`

## Number

declared: ´species´ or a number such as ´3´

currently only of type ´INT´

Literal: `5`

## Variable
Declared as type of integer and represents the chemical molarity of a species in a solution

Declared: ´species´

Declared and initialized: `species a: 4`

Literal: `Iron`

## VariableDecleration
Initializes a variable

Declared: ´type id: value´

Declared and initialized: `species a: 4`

literal: ´species | reaction´
## List

# Operators
## Addition
Operator: `+`

Description: Adds together two values.

Example: x + y
## Multiplication
Operator: `*`

Description: Multiplies two values.

Example: x * y
## Division(?)
Operator: `/`

Description: Divides one value by another.

Example: x / y
# Methods
## Inbuilt Methods
### Print
### SSA/Simulate

# Control Structures
## If statement
The If statement executes if the condition holds true.
1.     if (condition)
2.         body
3.     }
## For/While Loop
The for statement executes a statement or block of statements if the condition is true. <br />
1.     for (initializer; condition; iterator){ 
2.         body 
3.     } 
<br>

The While statement executes a statement or block while its condition holds true.
1.     while(condition){
2.          body
3.     }