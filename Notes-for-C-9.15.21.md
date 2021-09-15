1. Scanf problem in C
* Scanf ignores all leading white space (spaces, tabs, and newlines).
* After skipping over the white spaces, it reads until it finds something that doesn't belong in the type of number then it's looking for then quits, leaving any remaining input behind for the next call to scanf.
* For the assignment 3, use a while loop that checks through each character for correct input.


***

2. Modular programming
* Break a large problem into multiple smaller problems that can be tested in steps.


***

3. Constants vs variable
* Constants => cannot be altered throughout the program => value is fixed.
* Variable => A storage location paired with an associated symbolic name which has value => value is variable.
*
* You can declare a int variable and then put it into a float.
* Java throws an error when you try and put a float into an int.
* C allows you to do that, even though you will cause problems by doing so.
*
* Widening, C widens variables automatically.
* Narrowing, C narrows variables automatically, if you enter a float such as 5.6 and have C print it as an it, C will drop everything after the decimal.
* This includes 10/4, if printed as an int the output will be 2.
* [Be very carful about casting and format specifiers].
*
* Function prototypes
* Include function prototypes for all functions to take advantage of C's type-checking capabilities.
* Include parameter names in function prototypes for documentation purposes.
* Coercion of arguments, i.e., the forcing of arguments.
* => forcing of arguments to the appropriate type.
* => C does this automatically.
* => Coercion can lead to incorrect results, when using the math library ints will be turned into doubles by C
* => problems arise when downcasting.
* => going from larger to smaller, it will result in the program printing a zero.
* mixed expression types, coverts all other variables to the larger type.
* 
* [Before turning in programs, clean up the warnings, except the ones about scanf_s]
* When passing the value of a variable, you do not pass the variable, only the address which as the data within.
*
* Pass by value
* Pass by value which means when providing an argument to a function a copy of the argument is sent to the function using this process:
* => The argument is fully evaluated.
* => A copy of that value is placed into the parameter variable.
* => Because only a copy is sent.
*
* If you declare a variable as static, the memory will remember the value no matter what.
* Static variables are stored in memory outside of the main program.
*
* By default, C is pass by value for.
* But C does have pass by reference.
* Passing by reference allows you to read data from big data without making a copy.