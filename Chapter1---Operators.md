### Operators

**Two Minute Drill** 

## Relational Operators

 * Relational operators always result in a Boolean value( true or false) 
 * There  are six relational operators >, >= <, <=, ==, !=. The Last tow are sometimes referred to as equality operators
 * When comparing character, java uses the Unicode value of the character as the numerical value.
 * Equality Operators
    * There are two equality operators == and !=
    * Four types of things can be tested ; number, characters, Boolean, reference variables
 * When comparing reference variables == returns true  only if both, reference refer to the same object.

## instanceof Operator
   * instanceof is for reference variables only, it checks whether the object is of a particular type.
   * The instanceof operator can be used only to test objects or null against the class types that are in the same class hierarchy
   * For interfaces an object passes the instanceof test if any of its superclass implements the interface on the rightside of the instanceof operator
   
## Arithmetic  Operators

   * The four primary math operators are add + sub - mul * div / 
   * The remainder operator % 
   * Expressions are evaluated form left to right, unless you add parentheses. unless some operator in the expression have higher precedence than others. 
   * The * / % higher precedence than + and -.

## String Concatenation 

   * If either operand is a String the + operator concatenates the operands
   * if Both operands are numeric the + operator adds the operands


##  Increment or decrement 

   * Prefix operator  ++X --x  run before the value is used in the expression
   * Postfix operator x++ x-- run after the value is used in the expression
   * In any expression, both operands are fully evaluated before the operator is applied
   * Variables marked final cannot be incremented or decremented

## Ternary Operator

    * Returns one of two values based on whether its Boolean expression is true or false
    * Returns the value after the ? if the expression is true
    * Returns the value after the : if the expression is false

## Logical operators 
    
    * The exam covers six logical operators &, |, ^, &&, ||, !
    * Logical operators work with two expression that must resolve the Boolean values
    * The && and & operators return true only if both operands are true
    * The || and | operators return true if any one is true
    * The &&  || operators are also known as short-circuit operators.
    * The  && operator does not evaluate the right operand if the left operand is false
    * The || does not evaluates the right operand if the left operand is true
    * The  & | operators always evaluate both operands
    * The  ^ operators called XOR returns true if exactly on operand is true
    * The ! operator returns the opposite value of the Boolean operand  it precedes.

  
