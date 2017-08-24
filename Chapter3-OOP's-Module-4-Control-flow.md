#  Control flow 

### Static Control flow
 
  > Process: Whenever we are trying to load a java .class file, at the time of loading the following actions will be performed by jvm
      
            * Identification of static members form top to bottom
            * Execution of static variable assignment and static blocks form top to bottom 
            * Execution of main method



   public class StaticBasic 
        { 
	{
			System.out.println("This is instance block "); 
	}

		static int x = 10;

		static  {
			System.out.println("static block 1");
		}


		public static void main(String []args) {
				System.out.println("Inside main method");
				m1();
				StaticBasic  sb = new StaticBasic();
		}

		public static void m1() {
			System.out.println("method m1");
		}

		static {
				System.out.println("static block 2");
		}

		static int y = 20;
}


### Process

* When ever we are trying to execute a java class, first that .class file should be loaded, at the time of class loading the following actions will be performed automatically.

* Identification of static members from top to bottom 

* Execution of static variables assignments and static blocks form top to bottom 

* Execution of main Method.

### Read Indirectly write only static 
If a variable is inn read indirectly write only then we can't perform directly otherwise we will et compile time error saying illegal forward reference

 public class Riwos{
	 static {
		System.out.println(x);
	 }
	 static int x = 10;
	
}

### Static Block: 
 
* At the time of class loading if we want to perform any activity we have to define that activity inside static block because static blocks will be executed at the time of class loading

* With in a class we can take any no of static block but all the static blocks will be executed in a sequential order

 ex: After loading jdbc driver class we have to register driver with driver manager but every driver class contains a 
     static block to perform his activity at the time of driver class loading automatically we are not responsible to 
     perform register explicitly.
 
 ex: At the time of class loading compulsory we have to load the corresponding native libraries hece we can define this
     step inside the static block 


### Static Control flow in a Parent child related classes 

      Process: 
         Identification of static members from pare to child 1 to 11
         Execution of static variable assignment and static blocks starts from parent to child
         Execution of child class main method because child class main method is overriding the
         main method of parent class

### Process 
     Whenever we are trying to load child c lass then automatically parent class will be loaded to make parent class members available to the child class. Hence whenever we are executing child class the following is the flow with respect to static members step
  
     1. Identification of static member from parent to child 
     2. Execution of static variables assignments and static blocks form parent to child
     3. Execution of any child class main method(if the child class doesn't contain main method then automatically parent
        class main() method will be executed) * 
   Note: Whenever  we are loading child class automatically parent class will be loaded. But when ever we are loading parent class child class wont be loaded.


## Instance Control Flow

 Whenever we are creating an Object the following sequence of events will be performed automatically mean by jvm

  1. Identification of instance variables assignments and instance blocks form top to bottom 
  2. Execution of constructors 
    Note: Static control flow is only one time activity and it will be performed at the time of class loading but  
          instance control flow is not one time activity, for every Object creation it will be executed.

 ### Instance control flow from parent to child

   Whenever we are crating child class the following sequence of events will be performed automatically 
       1. Identification of instance member form parent to child.
       2. Execution of instance variable assignment and instance blocks only in parent class.
       3. Execution of parent class constructor.
       4. Execution of instance variables assignments and instance blocks only in child class.
       5. Execution of child constructor.
   

