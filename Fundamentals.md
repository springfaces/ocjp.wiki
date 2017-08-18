## Language Fundamentals

***

Below are the basic concepts of Java programming language 

      1. Identifier
      2. Reserved Keywords
      3. Data types
      4. Literals
      5. Arrays
      6. Type of Variables
      7. var-arg methods
      8. Main method
      9. command line arguments


**Identifier:** The name of the program is called Identifier, Identifier gives meaning to a piece of code that can be a class a method an interface a class member(instance variables, static variables etc..) 

**Example:**    `class Test { public static void main(String []args) { int x = 10; } }`
            
*  Test: class name
* main: method name
* String: class name
* args: variable name
*  x: variable name
We can identify above identifiers from the example program.

while declaring identifier we have some restriction which we need to consider in java programming.
     
         Rule 1: The only allowed characters in java are 
                  a to z; A to Z; 0 to 9;  _; $.

          Rule 2: Identifiers can not start with numbers           
                 ex: 123total ---> compiletime error
          
         Rule 3: Identifier are case sensitive 
                 ex: String Number; String NUMBER; String number; all are different
                 java is a case sensitive language.

         Rule 3: There is no length limit for java identifiers but its always recommended to restrict to 15 character
         which is good for code readability

          Rule 4: Reserved keywords are not allowed to use for identifiers

         Rule 5: We can use all predefined Java class names and interfaces names in declaring identifiers but its not
        recommended which leads to bad coding standards
    
         
