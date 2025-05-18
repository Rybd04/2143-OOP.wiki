# **Ryan Darden: OOP Terminology**

# Home

[Abstract Classes and Methods](https://github.com/Rybd04/2143-OOP/wiki/Abstract-Classes-and-Methods):

A class that cannot be instantiated on its own and is designed to be a base class for other classes. It contains at least one pure virtual function, which is a function declared with the = 0 syntax and has no implementation in the abstract class itself.

[Access Modifiers Public, Private, Protected](https://github.com/Rybd04/2143-OOP/wiki/Access-Modifiers-Public,-Private,-Protected):

Public
Members declared as public are accessible from anywhere in the program. Any code can read or modify these members.

Private
Members declared as private are only accessible inside the class. They cannot be accessed or modified directly from outside the class. You need special functions (like getters and setters) to interact with private members.

Protected
Members declared as protected are accessible within the class and its derived classes (subclasses), but not from outside the class hierarchy.

[Class Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Class-Diagrams):

A map of classes and their relationships.

[Class Variables](https://github.com/Rybd04/2143-OOP/wiki/Class-Variables):

A class variable is a variable that is shared across all instances of a class. It is declared within the class, but outside of any instance methods

[Classes and Objects](https://github.com/Rybd04/2143-OOP/wiki/Classes-and-Objects):

A class is a blueprint or template for creating objects. It defines a set of attributes and methods that are then used to create objects

[Constructors and Destructors](https://github.com/Rybd04/2143-OOP/wiki/Constructors-and-Destructors):

Constructors
A constructor is a special method that is automatically called when an object is created. It is used to initialize the object’s state

Destructors
A destructor is a special method that is automatically called when an object is destroyed. It is used to clean up resources such as closing files or network connections.


[Encapsulation](https://github.com/Rybd04/2143-OOP/wiki/Encapsulation):

It refers to the bundling of data and the methods that operate on that data into a single unit, typically a class. It also involves restricting direct access to some components of an object, which is a form of data hiding.

[Encapsulation vs Information Hiding](https://github.com/Rybd04/2143-OOP/wiki/Encapsulation-vs-Information-Hiding):

Information hiding is a specific aspect of encapsulation where you hide the internal details of a class from the outside world. It means that users of the class should not need to know about its internal workings, just how to use it.

[Final Classes and Methods](https://github.com/Rybd04/2143-OOP/wiki/Final-Classes-and-Methods):

Final Classes
A class that can't have any subclasses.

Final Methods
A method that can't be overridden by any subclasses.

[Friends C++ Specific](https://github.com/Rybd04/2143-OOP/wiki/Friends-C----Specific):

the friend keyword is used to grant specific functions or classes access to the private and protected members of another class.

[Inheritance](https://github.com/Rybd04/2143-OOP/wiki/Inheritance):

Inheritance is the mechanism by which one class (called the child or subclass) derives or inherits the features of another class (called the parent or superclass).

[Instance Variables](https://github.com/Rybd04/2143-OOP/wiki/Instance-Variables):

A variable that is defined in a class but belongs to each individual object (instance) of that class.

[Interfaces](https://github.com/Rybd04/2143-OOP/wiki/Interfaces):

Typically represented using an abstract class that only contains pure virtual functions. It defines a set of behaviors (functions) that any derived class must implement, without providing any default implementation.

[Member Variables](https://github.com/Rybd04/2143-OOP/wiki/Member-Variables):

A member variable is any variable that is declared inside a class. It can either be an instance variable (specific to each object) or a class variable (shared across all instances).

[Method Overloading](https://github.com/Rybd04/2143-OOP/wiki/Method-Overloading):

When two or more methods in the same class have the same name but different parameter signatures (i.e., different types or number of arguments).

[Methods](https://github.com/Rybd04/2143-OOP/wiki/Methods):

A method is a function that is defined inside a class and is used to perform operations using the data (attributes or member variables) of that class.

[Multiple Inheritance](https://github.com/Rybd04/2143-OOP/wiki/Multiple-Inheritance):

Allows a class to inherit properties and behaviors from more than one base class.

[Operator Overloading](https://github.com/Rybd04/2143-OOP/wiki/Operator-Overloading):

Allows built-in operators like +,-,*,==, and others to work with objects. It involves redefining the behavior of operators.

[Overloading](https://github.com/Rybd04/2143-OOP/wiki/Overloading):

A feature that allows you to define multiple functions or operators with the same name but with different parameters or behaviors.

[Polymorphism](https://github.com/Rybd04/2143-OOP/wiki/Polymorphism):

Allows objects of different classes to be treated as objects of a common superclass, typically through method overriding or method overloading (depending on the language).

[Sequence Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Sequence-Diagrams):

A timeline of how objects talk to each other. Shows the order of function calls.

[State Diagrams](https://github.com/Rybd04/2143-OOP/wiki/State-Diagrams):

A map of all possible states of a system. Shows how the system changes over time

[Static Methods and Variables](https://github.com/Rybd04/2143-OOP/wiki/Static-Methods-and-Variables):

Static methods and static variables belong to the class itself rather than any instance of the class.

[UML Diagrams and Modeling](https://github.com/Rybd04/2143-OOP/wiki/UML-Diagrams-and-Modeling/_edit):

The blueprint for building software. Uses many diagrams including [Use Case Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Use-Case-Diagrams), [Class Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Class-Diagrams), [Sequence Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Sequence-Diagrams), and [State Diagrams](https://github.com/Rybd04/2143-OOP/wiki/State-Diagrams).

[Use Case Diagrams](https://github.com/Rybd04/2143-OOP/wiki/Use-Case-Diagrams):

A picture of what a user can do with the system.

[Virtual Functions V‐Table and Dynamic Dispatch](https://github.com/Rybd04/2143-OOP/wiki/Virtual-Functions-V%E2%80%90Table-and-Dynamic-Dispatch):

A function that can be overridden in a derived class. It allows a program to call the correct version of the function based on the type of the object being pointed to, not the type of the pointer.