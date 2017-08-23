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



# Rules of Overriding 

1. In Overriding methods names and arguments must be matched ie; method signature must be matched

2. In Overriding return type must be matched. But this rule is applicable until 1.4 form version 1.5 onwards Co-Varient return types are allowed according to this child method return types need not be same as parent method return type. It's child classes allowed.

       ex:
            Object --------------> String  allowed
 
            Number  --------------> Integer allowed
 
            String  --------------> Object  not allowed
  
            Double  --------------> Integer not allowed

Co-Varient type is only applicable for Object type but not Primitive types

3. We can not override parent class final method.

4. Private methods are not visible in child classes Hence Overriding concept is not applicable for private methods.

5. Based on our requirement we can declare the same parent class private method in child class also it is valid but it is not overriding

    for parent class abstract methods we should override in child class to provide implementation.

6. We can Override parent class non-abstract method as abstract in child to stop parent class implementation availability to the child classes

7 The following modifiers wont play any restrictions in overriding 
         1. native
         2. synchronized
         3. strictfp

    final  -----> non final  --- not allowed
    nonfinal -----> final  ----- allowed
    abstract <-----> non-abstract ---- allowed
    synchronized <-----> non-synchronized ----- allowed
    native  <-----> non native  allowed

8. While Overriding we can't decrease scope of the modifier but we can increase. The following are various acceptable overriding  private < default  < protected  < public 
 
 * public ----> public 
 * protected ----> protected/ public 
 * default ------> default/protected/public 
 * private ------> private method can't be overridden

  This rule is applicable while implementing interface methods also 
  Whenever we are implementing any interface methods compulsory it should be declared as public, because every interface method is public by default

9. If child class throws some checked exception  then compulsory parent class method should throw the same checked exception or its parent class exception otherwise we will get compile time error

   but the above rules is not applicable for unchecked exceptions

### Overriding w.r.t Static Method 

 * We can not override a static method as non-static

 * We can not override a non static method as static 

 * If both parent & child class methods are static no compiler error and it seems like overriding but it is not, it is Method hiding.

🥇  Method Hiding 

              Method Hiding                                          Overriding

1)  Both methods should be static                         1) Both methods should be non-static

2) Method resolution should take care by compiler         2) Method resolution should always takes care by jvm based on rt

3) compile time, static polymorphism or early binding     3) Runtime polymorphism or dynamic polymorphism


### Overriding w.r.t Var-arg methods

We can't override a Var-arg method with general method if we are trying to override it will become overloading but not overriding 

A Var-arg method should be overridden with Var-arg method only 

If both parent and child class methods are var-arg then it will become overriding in this cas o/p is parent child

### Overriding w.r.t variable 

Overriding concept is not applicable for variables

Variables resolution always takes care by compile based on reference type runtime object will not play any role in variable resolution.

whether the variables are static or non static there is no change in result

### Difference between Overloading and Overriding 

property: method Names        🥇 

  Overloading-> In Overloading method names must be same
  Overriding -> In Overriding method names must be same

property: arguments  🥇 

  Overloading -> In Overloading arguments must be different
  Overriding  -> In Overriding arguments must be same( including order)*


property:  Method Signature  🥇 

  Overloading -> In Overloading method signature should  be different
  Overriding  -> In Overriding method signature must be same

property:  return types  🥇 

  Overloading -> In overloading return type is not restricted
  Overriding  -> In overriding method signature should not be same co-variant return types are allowed

property:  private, static, final methods  🥇 

  Overloading -> In overloading they can be overloaded
  Overriding  -> Can't be overridden

property:  Access modifiers  🥇 

  Overloading -> can be overloaded
  Overriding  -> we can't decrease the scope

property:  Throws  🥇 

  Overloading -> no restriction
  Overriding  -> size and level of checked exception we can't increase. But we can decrease no restriction for unchecked exceptions

property: Method Resolution    🥇 

  Overloading -> Method resolution happens at compile time, early binding, compile time polymorphism
  Overriding  -> late binding or dynamic polymorphism


***


* In Overloading we have to check only method names(they should be same) and arguments must be different, all remaining terms like return type, throws clause, access modifiers are not required to check.

* In Overriding we have to check each and every thing.

> In the examination identify the this point in the questions



***


#Polymorphism

>poly means many 
>morphs means forms
 i.e; Polymorphism means many forms


we can use same name to represent multi forms in polymorphism

 ex: In overloading we can have a method with one type of implementation in parent but different type of implementation in child class
     
polymorphism can be categorized into two types 
 
                 1. Compile time polymorphism  > Overloading method hiding
                 2. Runtime polymorphism       > Overriding

> The main 3 pillars of Oops are 
     > Inheritance (reusability)
     > Encapsulation (security + data hiding)
     > Polymorphism ( flexibility  which defines many forms)


