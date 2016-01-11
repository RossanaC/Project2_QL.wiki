#Case study
The case study focuses on writing code, in order to perform testing on it. In particular, the
project is divided into three steps, regarding three different implementations connected each
other.

1. Implementation of a LIFO stack of integers using an array of integers: the Stack is a LIFO
(last-in-first-out) kind of storage. The stack should have a fixed size, determined at
instantiation. It’s forbidden to use the Stack Java Class.
2. Implementation of a queue (FIFO-like storage, first-in-first-out), using 2 stacks (class
already implemented into the step 1).
3. Implementation of the game “Tower of Hanoi”, using the Stack class already
implemented. The number of disks is a variable value given at instantiation. The
program should display the moves, simply printing them on standard output.
For each phase, we performed Junit tests and studied the code re-use, proving that with UML
class diagrams.

#Java code re-use
Code re-use is the use of existing software to build new software: the main idea is that parts of a
computer program written at one time can be or should be used in the construction of other
programs written at a later time.
There are many different ways to re-use code in Java.
##Java import
In Java is possible to import different libraries and use them to build our software. It’s also
possible to do it with our own libraries and class implementations, not only with standard Java
libraries: for example, in this project we implemented an abstract class called Stack, and other
two classes LIFO and FIFO that extend Stack. We can re-use them in many different projects in
two ways: just by compiling them and importing the class files, or by generating a jar file, adding
it to the build path of the new project and importing the classes.
##Inheritance
This is a simple and powerful way to re-use code inside our project. In fact, we created an
abstract class Stack including some of the code that we need for the classes LIFO and FIFO: in
this way, we can derive our new classes from the existing one in order to re-use the fields and
methods of the existing class without having to write and maybe debug them again. A subclass
inherits all the members (fields, methods and nested classes) from its superclass.
##Java generics
With generic methods and generic classes we can specify a set of related methods with a single
method declaration or a set of related types with just one class declaration. It also provides
compile-time type safety.