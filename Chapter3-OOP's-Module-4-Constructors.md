# Constructors 
**Object Creation is not enough its mandatory that we should preform initialization then only Object is in a position to provide response properly**

**When ever we are creating an object some peace of code will be executed automatically to perform initialization this peace of code is nothing but a constructor. Hence the main Objective of constructor is to perform initialization fro the newly created object**




  class Student {
		private int rollNo;
		private String firstName;
		private String lastName;
		private String email;

		public Student() {
		}

		public Student(int rollNo, String firstName, String lastName, String email) {
				this.rollNo = rollNo;
				this.firstName = firstName;
				this.lastName = lastName;
				this.email = email;
		}


		public static void main(String []args) {
				Student student = new Student();
                Student student1  = new Student(1, "bogimi", "raghu", "raghu.bogim@gmail.com");
			    System.out.println(student.toString());
				System.out.println(student1.toString());
		}

		public String toString() {
				return "rollNo: " + rollNo + " first name: " + firstName + " last name: " + lastName +" email: " + email;
		}
}


### Instance block vs Constructor 

  At the time of Object creation if we want to perform initialization of instance variable then we should go for Constructor 
  Other than initialization activity if we want to perform any activity at the time of Object creation then we should go for Instance block 

 We can't replace the constructor with the instance block the reason is that the constructor will accept parameters where as the instance block will not.

Similarly we can't replace instance block with constructor because a class can contain more than one constructor. If we want to replace instance block with constructor then in every constructor we have to write instance block code because at 
runtime which constructor will be called we can expect its results duplicate and crate maintenance problem.


### Rules to define constructor 
  1. The name of the constructor and the corresponding class should always be the same.
  2. Return type concept is not applicable for constructor if so, by default it is considered as a class method.
  3. The only applicable modifiers for the constructor are public, private, protected, default if wear trying to us
     any other modifiers then we will get compile time error.
  

## Singleton Class
   The process of creating single object per application or per scope or per session is called Singleton. Single class 
   Object will be created and will be served for numerous calls such type of class is called Singleton class.

           ex: Runtime ActionServlet.


   The main advantage of singleton is instead of creating a separate object for every requirement we can will create only 
   one instance mean single object
   We can create our own Singleton class by declaring a private constructor and a factory method.
          
   **Factory Method** : By using class name if we call any method of that class and returns same class then that method is 
   called as factory method.
   
      similarly we can crate doubleton, tripleton .........etc


### Default Constructor

   * If we are not writing any constructor the compiler will always generate default constructor.
   * If we are creating at least one constructor then compiler will not generate a constructor.
   * A call will contain  explicit or implicit constructor.

 ### Prototype of default constructor:

   It is always no argument constructor
   The access modifier of default constructor is same as class modifier but this rule is applicable 
   It contains only one line its is no argument call to super class constructor

 
### Super & this

 * The first line inside a constructor should be either super()  or this()
 * If we are not writing anything inside the constructor jvm will always place super().

Case 1: 
     we have to keep either super() or this () only as the first line in the constructor
           
              class Test{
               Test() { 
                    super();
                 }  
              }


case 2: 
     Within  the constructor we can use either super() or this() but not both simultaneously
            Test() { super(); this(); } // call to this must be the first statement in the constructor

case 3: 
     We can use super() and this() only inside the constructor if we use anywhere else in the class compiler will throws an error 

  super() , this()  both are not allowed simultaneously inside the constructor 


this() is used to call the current class constructor 

Super() to call parent class constructor 


super, this are keywords to refers super and current class instance members 

We can use anywhere except in static area




## Constructor Overloading 

* A class can contain more than one constructor with different method signature  it is considered to be constructor overloading 


* Inheritance and Overriding concepts are not allowed to constructors 

* Every class in java including abstract class can contain constructor but interfaces are not allowed to have constructors


* case1: Recursive method call in compile time error and recursive constructor call is also compile time error.
 
  if the parent class contains same constructor then while writing child class we have to take special care about constructors
 
 * Whenever we are writing an constructor with arguments its highly recommended to write no argument constructor 


 * If parent class constructor throws checked Exception compulsory child class constructor should throws checked exception or its parent otherwise the code won't compile


* **Every class contains constructor - true**
* **Only concrete classes can contain Constructors but not abstract class - false**   
* **The name of the constructor need not be same as class name - false**
* **Return type is applicable for constructors - false**
* **The only applicable modifier for constructors are public and default - false**
* **If we are trying to declare a return type to a constructor will get an compiler time error - false**
* **Compiler will always generate a default constructor - true**
* **The access modifier to a default constructor is always default - false**
* **The first line of every constructor should be super - false**
* **If we are not writing anything the compiler will always place this() - false**
* **Interface can contain Constructor - false**
* **Both Overloading and Overriding are applicable for constructor - false**
* **Inheritance concept is applicable for constructors - false**


### Typecasting 

* Parent class can be used to hold child class object

               **Parent p = new Child():**

* Similarly interface can be used to hold implemented class Object
  
               **Runnable r = new Thread();

       Syntax:     **A b = (C) d;**
   
              * A: class | interface
              * b: reference type
              * C: class | interface
              * d: Object reference | Object 


* Compiler Rule 1: 

  C and type must have some relationship either parent to child or child to parent or some type) otherwise we will get compiletime error 
            Object o = new String("raghu");
            StringBuffer sb = (StringBuffer)o;

            String s = new String("raghu");
            Sb sb  = (Sb)s; leads to inconvertable types

* Compiler rule 2: ------------------ ***incomplete
