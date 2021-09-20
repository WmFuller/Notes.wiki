1. Global variables and functions
* We're not using global variables in this class.
* But we are using global functions currently, because they can be used throughout our code.
* They are created outside of main, but in the future we can create functions inside of other functions, this causes them to be effected by scope.
***
2. Examples
* Global constants are allowed and can be useful => const unsigned int EXAMPLE = 0;
* Global variables are not allowed => unsigned int exampleVar = 0; (This is when it is declared outside of main)
* Global static variables are allowed within functions.
***
3. Scope
* Scope of an identifier is the section of a program that an identifier
* 
*
> int Square(int);// prototype for function square
>
> int main()
>
> {
>
>    int a = 10; // value to square (local automatic variable)
>
>    printf("%d squared: %d\n", a, square(a));
>
> }
>
> int square(int x)
>
> {
>
>    return x * x;
>
> }
***
4. Function call stack and stack frames
* Stack is a data structure in computer science that supports the function call/return mechanism
* How the OS keeps track of everything
* The call stack is used to keep track of active functions
* Stacks are last in, first out (LIFO) last item pushed onto the is the first item popped off
* function on the top of the stack is the current executing method.
***
5. Before next class: Practice for Assignment 04 design
* Follow the steps you used to set up your first project and create a new project for assignment 04