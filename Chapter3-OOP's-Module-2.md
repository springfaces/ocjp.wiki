#Inheritance 

### Is-A Relationships and Has-A Relationship

Basically the Is-A Relationship is Inheritance 

* Its is also know as Inheritance.

* By using extends keyword we can implement Is-A Relationship. 

* The main advantage of Is-A Relationship is code reusability.

   `class P { public void m1(); }
    class C extends P { public void m2(); }
   `
   `case1: C c = new C(); c.m1(); true C.m2(); true`
   `case2: P p1 = new C(); p1.m1(); true p1.m2() false`
   `case3: P p =  new P(); p.m1(); true p.m2(); flase`
   `case4: C c1 = new P(); compiler error;`

### Conclusion 

* What ever the parent class has by default it is available to child class, hence child class reference can call both child and parent.

* Whatever the child class has it is not available to parent. Hence on parent class reference we can only call parent class methods and we can not call child specific methods.

* Parent class reference can be used to hold child class objects by using that reference we can call only parent class methods but we can not call child specific methods.

* we can not use child class reference to hold parent class objects


The common functionality which is required for any java classes is defined in Object class and by keeping that class as Super class it's functionality by default available to every java class.

                               Object 
                                  |------------ String 
                                  |------------ StringBuffer
                                  |------------ Student .....
           In the above mentioned common functionality required for any java class is provided by Object class

The common functionality which is required for all exceptions and errors are define in Throwable  class as Thrwowable is parent class for all exceptions and errors, Its functionality will be available automatically to every child not required to rewrite 
    Q: Do Throwable has Object class as parent class? 
    A: Yes
Java doesn't support for multi inheritance but through interface it is possible.

    ex: class A extend B, C  its an invalid statement 

    ex interface A extends B, C  {} completely valid statement 

Every class in java is a child class of Object 

If out class doesn't extend any other class then only it is direct child class of Object 
 
If our class extends any other class then our class is not directly class of object.

Cyclic inheritance is not allowed in java 
   class A extends B - > class B extends C   not a valid one



## Has-A Relationship

Has-A relationship is also know as composition or aggregation 

There is no specific keyword to implement Has-A relationship mostly we use new keyword

The main advantage of Has-A relationship is Reusability of code

    ex: Class Car {
           Engine e = new Engine();
        }  
        class Engine {}
        class Car has Engine 

The main disadvantage of Has-A Relationship is it increases dependency between the classes and creates maintenance problem
(Dependency Injection will help you solve this problem)

# Composition Vs Aggregation  🥇 

### Composition

* In Composition whenever container object is destroyed all contained objects will be destroy automatically i.e; without existing container object there is no chance of existing contained object. Container and contained object have strong association  
    * University is composed of several departments, whenever you are closing University automatically all departments will be closed
     * Office has small departments when the office is closed all the departments will be closed

### Aggregation

* Whenever Container object is destroyed, there is no guaranty of destruction of contained object without existing container object there may be chance of existing contained object. 

Contained object just maintains reference objects, this relationship is called weakassociation which is nothing but "Aggregation"

  * Client and vendor relationship, If client stop services the vendor will shift to different client and will be working 
    there is no point of dependency 

In Overloading method resolution always takes care by compiler based on reference type. Hence overloading is also considered as compile time polymorphism or static polymorphism or earlybinding 
In overloading reference type will play very important role and runtime object will be dummy.



# Method Signature
  Method signature consists of name of the method and argument  list
         public void m1(int I, float f)
  
      * In java return type is not part of method signature.
      * compiler will always use method signature while resolving method calls
      * With in the same class two methods with the same signature not allowed otherwise we will get compiler error
 
