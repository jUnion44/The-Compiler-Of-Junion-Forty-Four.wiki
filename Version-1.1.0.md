Welcome to version 1.1.0

This update changes the syntax.

All functions from Version 1.0.0 will be the same, however, their arguments will appear in the following format:

FUNCTION _arg1_,_arg2_,_etc..._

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

TAX variable,integer - Multiplies variable by integer to calculate a tax. The tax is stored on global.

ALL - Display the contents of all USER-DEFINED variables.

RESET - Deletes all variables, including the global.

FUNCTIONS - Displays a list of the above commands.

Pretty much all I did was make the two-argument functions a bit different.