# Overloading

* Two methods are overloaded if method names are same but arguments are different(different method signature).

* In java two methods having the same name with different argument is allowed and these methods are considered as overloaded methods.

* But in java two methods having the same name with different method signature is allowed and these methods are considered as Overloaded methods.
            
                  ex: add();
                      add(int x, int y);
                      add(int x, int y, int z);
                     all the above 3 methods are Overloaded


* Having Overloading concept in Java simplifies the programming 

 
`
public class Test {
	public void m1() {
	}
	public void m2() {
	}
}
`


* In overloading more specific version will get highest priority 



class TestPriority 
{
	public void m1(StringBuffer sb) {
		System.out.println("String buffer");
	}

	public void m1(String s){
		System.out.println("String class"); 
	}

	public static void main(String args[]) {
		TestPriority tp = new TestPriority();
		tp.m1("hello");
		tp.m1(new StringBuffer("string"));
		tp.m1(null);
	}
}

* o/p reference to m1 is ambiguous.

 
### In Overloading method resolution child-argument will get more priority than parent argument.

    ex: 

   Overriding is also know as "runtime polymorphism or dynamic polymorphism (or) Late binding"

   Overriding method resolution is also know as Dynamic method dispatch


