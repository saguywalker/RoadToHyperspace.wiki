1. Why is Java called the “Platform Independent Programming Language”?

     Java has the java virtual machine(JVM), it can interpret java bytecode to run the java.

2. What is the difference between JDK and JRE?

     JDK is java development kit and JRE is java runtime environment that's mean JRE is one of JDK.

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”? 

     -Autoboxing is an automatic conversion of primitive data types to wrapper class (double to Double)
     -Unboxing is an automatic conversion of wrapper class to primitive data types (Integer to int)

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?

     Variable that's has static keyword mean "Class variable". If don't it is "Instance variable or Object variable".

5. Why can’t you access “non-static variables” in the “static” context?

     When you use static method that's mean you operand with class, not object so you can't access to non-static variable/method because it's object variable or method.

6. What is a constructor? What does a “default constructor” look like?

     Constructor is an action when we create the object. A default constructor is a default action when you don't specify the parameter of constructor.

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?

     In s1, create the new address that stores "CSC105" and point to them.But s2 is just a point to address that store "CSC105" and don't have to create new address. 

8. What is the difference between the “==” operator and the “equals” method?

     "==" is check the address of item that we compare. But "equals" use to check the value in address of item that we compare.

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?

     String is immutable so it's cannot change the value, but StringBuilder and StringBuffer can. StringBuilder is faster than StringBuffer because it isn't a thread safe.

10. What is the difference between the “final” keyword and the “finally” keyword?

     "final" keyword use when you want to declared and instantiate the constant. "Finally" keyword use with try catch statement. 

11. What are Java’s “enum” classes?

     Class that's contain constant such as class month contain {JANUARY=1,FEBRUARY,MARCH,...,DECEMBER} with value 1 to 12

12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?

     List, Maps and Set.