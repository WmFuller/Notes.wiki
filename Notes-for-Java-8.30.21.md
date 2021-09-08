1. Review for classes and objects

2. object state and behavior
*-object state
*   -Properties that define an object.
*   -Things an object knows.
*   -Dog object: name, color, size.
*   -Data fields, Instance Variables, Attributes.
*-Behaviors (methods) that operate on the object
*   -Things an object does.
*   -Dog object: bark, sit, fetch.
*
3. Class vs. Object
*-Class
*   -Defines properties and behaviors.
*   -Does not allocate memory.
*   -A class is not an object, it is used to construct an object, it's the blueprint.
*   -Can create more than one object from class.
*-Object
*   -Represents an entity (car, house, dog).
*   -Create using new operator.
*   -Memory is allocated on the heap.
*
4. Example:
-Class Dog {
    private String name;// Instance variables
    private int size;
    private String color;
    private String breed;

    public Dog() {// Public constructor, No return type not even void

    }

    public Dog (String name, int size, String color, String breed) {// Overloaded constructor, No return type not even void
       this.name=name;// Initializing instance variables
       this.size=size;
       this.color=color:
       this.breed=breed;
    }

// Getters and setters --------------
    public int getSize() {
       return size;
    }

    public void setSize(int incomingSize) {
       if(incomingSize>0) {
          size=incomingSize;
       }
    }// Note no "static" keyword

    public void bark() {
       System.out.println("Ruff ruff!!");
    }

-Layout of code
   -Place all classes in one file.
   -Public class Assignment2 {
       public static void main(.....) {
       }//Main
    }//Assignment2, All other classes go after the end of assignment2.
   -class Dog {// No public keyword

    }

-Constructors
   -Special method used to create an object.
   -Must have same name as the class.
   -Does not have a return type not even void.
   -Invoked using the new operator.
   -Creating an object is called instantiation.
   -Can be overloaded;
   -Not necessary to include, java will provide default if there is no constructor.

-Dog myDog = new Dog();

-Scanner userInput = new Scanner(System.in);// Scanner(System.in) is a constructor, new invokes constructor, userInput reference var that stores Scanner 
 address.

-Object Reference Variables
   -int value = 5;// Primitive integer variable.
   -Dog myDog;// reference variable store and address.
   -myDog = new Dog();// new Dog() allocated memory for one dog object on the heap.

-Common misunderstanding with object reference variables
   -Dog bigDog = new Dog("Max", 80, "Black", "Lab");
   -Dog tinyDog = new Dog("Tiny", 5, "White", "Terrier");
   -This code created two separate objects.
   -Dog bigDog = new Dog("Max", 80, "Black", "Lab");
   -Dog tinyDog = bigDog;
   -This code makes only one dog that has two reference variables.

-Accessing an object's data and methods
   -Scanner input = new Scanner(System.in);
    System.out.println("Enter number Students");
    int numStudents - input.NextInt();// Accessing method in scanner using dot notation.
   -Dog myDog = new Dog();// Must create parent first, parent is object class.
    myDog.bark();

-Instance variables
   -name, size, color, breed// Not shared, Each object has its owm
   -Dog myDog1 = new Dog();// name is independent of myDog2 name
   -Dog myDog2 = new Dog();

-Static variable
   -Static int numDogs;// shared by all Dog objects so if changed by one object, the change is seen by all objects.
-public int getSize() {
   return size;
 }
-public static int getNumDogs() {
   return numDogs;
 }
-Math.sqrt();// static method.