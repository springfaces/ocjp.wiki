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


