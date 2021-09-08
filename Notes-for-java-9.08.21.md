* Notes for java 9.08.21

***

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
* When a class is meant to express an interface.
* The implementation for methods may not be known until Subclasses are created.
* Leaving it to the subclasses to provide functionality, creates great flexibility.

***

3. Define an abstract class
* abstract class Animal {
* //contents
* }
* Animal myAnimal = new Annimal(); <= cannot do! Error!
*Animal[] myAnimals = new Animal[5]; <= works
* This does not create any animals, this only allocates memory for an array that will store address to Animals on the heap.

***

4. Concrete class vs Abstract class
* Concrete <= Specific enough to instantiate (Create an instance of). <= Assignment 2 (But actor could be abstract).
* Abstract <= Not specific enough to instantiate <= need polymorphism (Assignment 3).

***

5. Abstract method
* A method with no body, no code.
* Contains only a declaration. 
* Must be overridden to be of any use.

***

6. Defining an Abstract method
* Public abstract void eat(); <= void return type can be anything. <= no code in method, ends with ;

*** 

7. Example
* public class ShapeTester {
*    public static void main() {
*       Shape shape1 = new Circle(3);
*       Shape shape2 = new Rectangle(5,3);
*       display (shape1);
*       display (shape2);
*    }
*    public static void displayShape(Shape, aShape) {
*       System.out.println();
*    }
* }
* abstract class Shape {
*    private Date dateCreated;
*    public Shape() {
*       dateCreated = new Date();
*    }
*    public Date getDate() {
*       return dateCreated;
*    }
*    public abstract double getArea(); // Force all subclasses to provide implementation for getArea
* }// Shape
* class Circle extends Shape {
*    private double radius;
*    public Circle(double radius) {
*       this.radius = radius;
*    }
*    public double getArea() {// getArea
*       return radius * radius * Math.PI;
*    }
* }//Circle
* class Rectangle extends Shape {
*    private double width;
*    private double height;
*    public Rectangle(double width, double height) {
*       this.width = width;
*       this.height = height;
*    }
*    public double getArea() {// getArea
*       return width * height;
*    }
* }// Rectangle

***

8. Example 2
* abstract class Animal {
*   private String name;
*   private double weight;
*   private String food;
*   public Animal() {
*   }
*   public abstract void eat();
*   public abstract void sleep();
* }// Animal
* class Hippo extends Animal { <= Hippo is concrete!
*   public Hippo() {
*                   <= There is a call to super in here
*   }
*   @override
*   public void eat() {
*      System.out.println("Hippo is eating);
*   }
*   @override
*   public void sleep() {
*      System.out.println("...");
*   }
* }// Hippo
* Note:
* Everything is same as with concrete classes!
* Animal is still a Superclass (parent).
* Hippo is still a subclass (child).

***

9. Rules
* As soon as you place one method defined as abstract, the class must be define as abstract.
* An abstract class may contain abstract methods AND concrete methods .
* When extending an abstract class the subclass (child) must implement all abstract methods or be defined as abstract.

***

10. Interfaces
* A java class, contains 100% abstract methods.
* (In java8 you can include default and static methods, but we're not doing this).

***

11. Why interfaces
* Use to achieve abstraction
* Separate the what to do (interface), from the how to do it (implementation).
* Helps create flexible code.

***

12. ArrayList 
* Like an array
* - The ArrayList used to store a list of objects.
* Unlike an array
* -ArrayList size is not fixed.
* -ArrayList size grows dynamically as objects are added.
* First generic data structure
* Because it is generic must us angle brackets when defining <>.
* Must import java.util.ArrayList to use.
* With ArrayLists the .size() method is used instead of .length that is used with normal arrays.