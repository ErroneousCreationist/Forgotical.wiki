### BASIC EXPRESSIONS
Forgotical is made up of expressions that do stuff. Here is an example of an expression statement:  
`MakeRoomForTheMemory:one`  
Here there are two parts, the expression and the arguments  
the expression here is 'MakeRoomForTheMemory', and the args are 'one'  
Multiple arguments must be separated with commas  

### SANITISATION OF CODE
You can put - to represent spaces (before I add quotation marks support). You cannot put commas yet, so you cannot print 'Hello, World' at the moment.  
Numbers have to be represented by their string equivalent, for example 2014 is 'two thousand and fourteen', in the code it would have to be 'two-thousand-and-fourteen'  

### SUB EXPRESSIONS
Sub expressions are expressions that are replaced with their equivalent value. For example:  
`PleaseAttemptToOutputTheFollowing:(Retrieve:variablename)`  
The '(Retrieve:variablename)' is replaced with the value of that variable, as that is what the 'Retrieve' expression does.  
It is then output by the first expression.  

### PROTECTION OF POINTER STATEMENTS
Some expressions, relating to pointers, must be protected with square brackets, like this:  
`[CommitPointer:pointername,one]`  
In sub expressions, the square brackets must be inside the parenthesis, like this:  
`PleaseAttemptToOutputTheFollowing:([CommitPointer:pointername,one])`  

### ILLEGAL EXPRESSIONS
Some expressions cannot be placed inside sub expressions. These include: goto statements, Destroy statements, endprogram statements