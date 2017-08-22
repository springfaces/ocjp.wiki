# Datatypes:

                                            Primitive Datatypes
                 ----------------------------------------------------------------------        
                |                                |                                     |  
          Numeric Datatype                  Char Datatype                      Boolean Datatypes
                |                               char                           true    |     false
         ------------------------------------   
        |                                    |
Integral datatypes                 Floating Point datatypes             
|_                                      |_
  byte                                    float
  short                                   double
  int 
  long


### byte:  
           size: 1 byte 8 bit 
           Rang; -128 to 127 
           Max-value: 127
  
The most significant bit is called sign bit 
0 means +ve value, 1 means -ve value

+ve numbers are represented directly in the memory where as -ve numbers are represented in 2's compliment form
           ex: byte  b = 101;
               byte b = 127;
           ex: byte b = 130; 
              will lead to compile time error: possible loos of precision found int required byte.

           ex: byte b = 123.12r;
              o/p: compiler error: possible loss of precision found double required byte

           ex: byte b = ture;
              o/p: compiler error: incompatible type found Boolean required byte
  
            ex: byte b ="raghu";
              o/p: compiler error: incompatible type found String required byte
 
* Byte datatype is best suitable if we want to handle data in terms of streams either from the file or from the network.

### Short:
