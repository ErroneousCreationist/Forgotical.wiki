### BASIC EXPRESSIONS
Forgotical is made up of expressions that do stuff. Here is an example of an expression statement:  
`MakeRoomForTheMemory:one`  
Here there are two parts, the expression and the arguments  
the expression here is 'MakeRoomForTheMemory', and the args are 'one'  
Multiple arguments must be separated with commas  

### STRINGS
Using single quotation marks, you can put strings. These are ignored by the interpreter, meaning you can put whitespace, numbers, colons, commas, anything in them. They are not mandatory, you can still just put 'one' without any quotes as an argument, but if you need to have spaces then they are required. Example:   
`MakeRoomForTheMemory:'one'`   
Note that any single quotes with a tilde directly before them are ignored.  

### ILLEGAL STUFF
Spaces and numbers are banned, and the code will error immediately if you have any outside of quotes. Don't think you can still use numbers normally, as they will not work for the maths, so you must type them out as text.  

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

### ERROR HANDLING  
You can ignore an error by putting it in curly brackets {}  
In lines with pointers, they must be outside of the square brackets.   
Sub-expressions must also have their own error handling curly braces, which must be inside their parenthesis.  
This does not make the line exempt from the whitespace or numbers ban.  
Example:  
`{[CommitPointer:'pointername',({Retrieve:'variable that does not exist'})]}`

### ILLEGAL EXPRESSIONS
Some expressions cannot be placed inside sub expressions. These include: goto statements, Destroy statements, endprogram statements.

### COMMENTS
You can put comments by using a single backslash, like this:  
`\'Comment here!'`  
It might be prudent to put the actual text in quotation marks so the interpreter doesn't catch it for using spaces or numbers  