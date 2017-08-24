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

       
