## Data Hiding

Hiding of the data, so that outside person can't access our data directly

By using private modifier we can implement data hiding 

     ex: class Account { private double balance = 100.00; } 

The main advantage of data hiding is that we can achieve security.


## Abstraction

Hiding internal implementation details & just highlighting the set of services what we are offering is called Abstraction
 
     ex: Car Dash board has many options to operate but we only see few button which we can have access to radio,
 mp3 player and you can also operate air condition. This explains about abstraction

     By using interfaces and abstract classes we can achieve abstraction .
     The main advantage of abstraction are 
      1. we can achieve security as no one is allowed to know our internal implementation
      2. Without effecting outside person we can change out internal implementation hence enhancement will be very  very easy 



### Tightly Encapsulated class

A class is said to be tightly encapsulated iff every data member declared as the private 

Whether the class contains getters or setters methods are not & Whether those methods declared as public or not these are not required to check 

      ex:  class A {
             private int balance; 
             public int getBalance() { return balance;}
           }

It improves the modularity of the application 



### Encapsulation

Encapsulating data and corresponding methods into a single module is called Encapsulation

If any java class follows data hiding and abstraction such type of class is said to encapsulated class
   
       ex: Encapsulation  =  Data hiding + Abstraction 

Hiding data behind methods is the central concept of encapsulation 
The main advantage of encapsulation are 
   1. We can achieve security 
   2. Enhancement will become very easily
   3. improves modularity of the application 

Identify the encapsulation in below code 

class A { int x = 10 ; } class B extends A { private int y . = 20; }

conclusion: If parent class is not tightly encapsulated then no child class is tightly encapsulated.


