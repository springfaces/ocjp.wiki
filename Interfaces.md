1. Interfaces Introduction
2. Interface declaration and Implementation
   a. Extends vs Implements
3. Interface Methods
4. Interface Variables
5. Interface Naming conflicts
    a. method naming conflicts
    b. variable naming conflicts
6. Marker Interface
7. Adapter Interface
8. Abstract class vs Concreter class vs Interface
9. Difference between abstract class and Interface


Interface: 
     Any service requirement specification(SRS) is considered as Interface
     From client perspective an interface defines the set of service what client is expecting.
     From Service provider point of view an Interface defines the set of services what provider is offering.
Hence an Interface is a contract between Client and Service provider
     
     ex: Bank ATM GUI Screen -> provides set of interfaces for customers
         Grocery checkout screen -> provides set of interfaces of checkout and payment.
     With in the Interface we can't writer any implementation because it has to highlight just the set of services what
     wer are offering or what you are expecting. Hence every method present inside interface should be abstract. Due to 
     this interface is considered to be 100% pure abstract class.

**What is an Interface**: 
      Any Service Requirement Specification or Any contract between client and service provider or 100% pure abstract class is called an interface.

The main advantage of Interface:
 We can achieve security, because we are not highlighting our internal implementation

 Enhancement will be very easy, because without effecting outside person we can change out internal implementation

 Two different systems can communicate via Interface


### Declaration and Implementation of an Interface:

We can declare an Interface by using  interface keyword, we can implement an interface by using implements keyword.

    ex: interface Intef{ 
             void m1();
             void m2();
        }
        abstract class ServiceProvider implements Intef{
             public void m1() {
              //
             }
        }
If a class Implements an interface compulsory we should provide implementation for every method of  that interface otherwise we have to declare class as abstract, violation leads to compile-time error.

When ever we are implementing an interface method, compulsory it should be declared as public otherwise we will get compiletime error.

## Extends vs Implements:
         A class can extend only one class at a time
         A class can implement any no of interfaces at a time
         A class can extend a class and can implement any no of interfaces simultaneously
     
      ex: interface a {
          }
          interface b {
          }
          interface c extends a, b { }

### Interface Methods:  

 Whether we are declaring or not every interface method by default is public 
 
          -default, public and abstract
      ex: interface Interf {
              void m1();
          }

  To make method available for every implementation class.

### Abstract 
     Because interface methods  specific requirement but not implementation 
     hence the following method declarations are equal inside interface
         void m1();  
         public void m1();
         abstract void m1();
         public abstract void m1();
As every interface method by default is public & abstract the following modifiers are not applicable for interface methods
     private, protected, default, final 
     static, strictfp, synchronized, native
hence the declaration should be like this -> public abstract void m1(); should end with ; no implementation 💯 


### Interface Variables:
    An interface can contain variables the main purpose of these variable is to specify
Constants at requirement level: Every interface variable is always public, static, final whether we are declaring or not 
   interface Intf {
       int X = 10;
    }
    public: To make the variable available for every implementation class
    static: without existing object also implementation class can access this variable 
    final: implementation class can access the variable but can't modify the variable
    
    Hence inside interface the following declarations are valid 
     int x = 10; 👍 
     public int x = 10; 👍  
     public static int x = 10; 👍  
     public static final int x = 20; 👍 
     final int x = 10; 👍  
     public final int x = 10; 
     static final int x = 10;
 
As interface variables are public static final  we can't declare with the following modifiers
    private 👎 
    protected 👎 
    default 👎 
    volatile 👎 
    transient 👎 
For interface variable it's mandatory to initialize at the time of declaration, otherwise we will get compile time error
    int x; leads to compiletime error
🥇 Exam point of view the question we can anticipate is the wrong combination of access specified to confuse. 

    
### Interface Naming conflicts:
case 1: Method Naming conflict:
    If two interfaces contains a method with the same signature and same return type  in the implementation class we can 
    provide implementation for only one method 
    
` ex: interface one {
           public void m1();
         }
         interface two {
          public void m1();
         }
         class Test implements m1, m2 {
          public void m1() {}
         }`

case 2: If Tow interfaces contains a method with some name but different args then, in the implementation class we have to provide implementation for both methods  and these methods are considered as overloaded methods
  'ex: interface one {
         public void m1();
       }
       interface two {
         public void m1(int x);
       }
       
       public class Test implements one, two {
         public void m1() {}
         public void m1(int x){}
       }
       '
The above example we can identify method overloading though interface implementation.


case 3: If two interfaces contains a method with same signature but different return types, then it is not possible to implement both interfaces at a time.

       interface one  { public void m1(); }
       interface two { public int m1(); }
we can write any java class which implements both interfaces......fix  it 

question: Is it possible a java class can implement any no of interface simultaneously?
yes, except if two interfaces contains am method with same signature but different return type.


### Variable Naming conflict: 
 If you implement two interfaces containing same variable name then the class will throw compile time error "reference type is ambiguous"
 
 'ex: class Test implements x, y { public static void main(String [] args) { out.print(x);} } 
     o/p: compiletime error'