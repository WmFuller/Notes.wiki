Review for classes and objects

object state and behavior
-object state
   -Properties that define an object.
   -Thang an object knows.
   -Dog object: name, color, size.
   -Data fields, Instance Variables, Attributes.
-Behaviors (methods) that operate on the object
   -Things an object does.
   -Dog object: bark, sit, fetch.

Class vs. Object
-Class
   -Defines properties and behaviors.
   -Does not allocate memory.
   -A class is not an object, it is used to construct an object, it's the blueprint.
   -Can create more than one object from class.
-Object
   -Represents an entity (car, house, dog).
   -Create using new operator.
   -Memory is allocated on the heap.

Example:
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

