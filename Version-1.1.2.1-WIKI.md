This is the same as Version 1.1.2 except I fixed a possible bug with the new delete function.

Welcome to version 1.1.2.1

All functions from Versions 1.1.0 through 1.1.2 will be the same except foe the tax function.

FUNCTION arg1,arg2,etc...

Here are the functions from before.

DC variable,integer - Stores integer on variable.

LOAD variable - Sets global to variable

STORE variable - Sets variable to global

ADD variable - Adds variable to global

SUB variable - Subtracts variable from global

MULT variable - Multiplies variable to global

DIV variable - Divides global into variable

END - Ends the program

PRINT variable - Displays the contents of variable

PROMPT variable - Allows the user to enter a number on the next input. Stores that number on variable.

TAX variable,percent - Multiplies variable by percent to calculate a tax. The percent would be divided by 100 so if you type in 4 the program would consider it as 0.04. The tax is stored on global.

ALL - Display the contents of all USER-DEFINED variables.

RESET - Deletes all variables, including the global.

FUNCTIONS - Displays a list of the above commands.

DEL variable - Deletes variable from the program making it unusable.

Pretty much all I did was fix DEL.

Also. Here is some info on the global variable.

The global variable is a built-in variable that works independently from the rest of the variables.

It updates with select functions.

It default value is None. It will not work with any functions unless defined by a function. An example is LOAD.
