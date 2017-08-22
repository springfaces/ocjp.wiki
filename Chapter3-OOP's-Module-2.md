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


