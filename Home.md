Welcome to the DesignPatterns wiki!
# Creational Patterns
* It has five flavors mentioned below and to remember all of them use: **Famous BAPS**
* A class creational pattern uses inheritance to vary the class that's instantiated, whereas an object creational pattern will delegate instantiation to another object. 
* They give you a lot of flexibility in what gets created, who creates it, how it gets created, and when.  
* They shows how to make this design more flexible, not necessarily smaller.
* They provide different ways to remove explicit references to concrete classes from code that needs to instantiate them.

 ### Abstract Factory	
      Creates an instance of several families of classes

 ### Builder
      Separates object construction from its representation

 ### Factory Method 
      * Creates an instance of several derived classes. 
      * Frameworks use abstract classes to define and maintain relationships between objects. A framework is often
        responsible for creating these objects as well.
      * This creates a dilemma: The framework must instantiate classes, but it only knows about abstract classes,
        which it cannot instantiate.
      * The Factory Method pattern offers a solution. It encapsulates the knowledge of which subclass to create
        and moves this knowledge out of the framework.

 ### Prototype 
      A fully initialized instance to be copied or cloned
 ### Singleton 
      A class of which only a single instance can exist 