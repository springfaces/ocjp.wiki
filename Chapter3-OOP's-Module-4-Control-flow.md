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


