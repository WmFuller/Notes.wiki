1. Arrays
* In C when defining an array, tell it what type, variable name, number of elements.
> datatype arrayNameVariable[n]; form for declaring an array.
* 
* Initialize an array.
> int numberList[5]; 
>
> for ( size_t i =0; i < 5; i++) {
>
> numberList[i] = i;
>
> puts("numberList[%u] = %d\n", i, numberList[i];
>
>}
*
* C does not have out of bounds errors, if you access something outside the size of the array it will display garbage.
* 
* Symbolic constant is an identifier that's replaced with replacement text by the C preprocessor.
* #define and const
* #define can be used to create a name for a numerical, character, or string constant.
* const can be used to create read-only objects of any type including arrays, pointers.