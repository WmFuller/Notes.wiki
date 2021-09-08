* Notes for java 9.08.21
1. Abstract classes
* A class that represents a generic concept.
* Cannot be instantiated.
* Meaning that you cannot use the new operator to create an instance of it.
* Must be extended to be of any use.
* -Abstract class defines the behavior, while subclasses implement that behavior.
* class Animal { // Superclass
*   public Animal{
*   }
* }
* class Hippo extends Animal {// Subclass
*   public hippo {
*   }
* }

***

2. Why abstract classes
* What does the animal look like? <= cannot describe <= when an object doesn't make or have a clear meaning <= make class abstract.
* Subclass can describe the object.

***

3. Define an abstract class
* abstract class Animal {
* //contents
* }
* Animal myAnimal = new Annimal(); <= cannot do! Error!
*Animal[] myAnimals = new Animal[5]; <= works
* This does not create any animals, this only allocates memory for an array that will store address to Animals on the heap.
4. Concrete class vs Abstract class
* Concrete <= Specific enough to instantiate (Create an instance of). <= Assignment 2 (But actor could be abstract).
* Abstract <= Not specific enough to instantiate <= need polymorphism (Assignment 3).
5. Abstract method