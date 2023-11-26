## Here is a list of every keyword, what they do, and their arguments:
Commit  
Description: Set a variable's value. If you use an existing variable, it sets it to the value.  
Args: VARIABLENAME, VARIABLEVALUE  
 
Retrieve  
Description: Get a variable's value. Only does anything in sub-expressions.   
Args: VARIABLENAME  

Remember  
Description: Refreshes the interpreters memory about a specific variable or pointer.  
Args: VARIABLENAME  

MakeRoomForTheMemory  
Description: Allocate memory so that you can create variables (required for Commit). If you try to allocate more than one, the interpreter might get angry at you, if you are unlucky.  
Args: MEMORYAMOUNT (number)  

AddAVariableToTheFollowingVariable   
Description: Add to a variable. If it is used in an expression, the first argument must be the name of a variable that the second value is added onto. In a sub-expression, both must be arbitrary values that are added together.  
Args (expression): VARIABLENAME, ADDEDVALUE (number)  
Args (sub-expression): VALUEONE (number), VALUE2 (number)  

SubtractAVariableFromTheFollowingVariable  
Description: Subtract from a variable. Same as AddVariable.  
Args (expression): VARIABLENAME, SUBTRACTEDVALUE (number)  
Args (sub-expression): VALUEONE (number), VALUE2 (number)  

DivideTheFollowingVariable  
Description: Divide a variable. Same as AddVariable  
Args (expression): VARIABLENAME, DIVIDEDVALUE (number)  
Args (sub-expression): VALUEONE (number), VALUE2 (number)  

MultiplyTheFollowingVariable  
Description: Multiply a variable. Same as AddVariable  
Args (expression): VARIABLENAME, MULTEDVALUE (number)  
Args (sub-expression): VALUEONE (number), VALUE2 (number)  

PleaseDestroyAndForgetTheFollowingVariableForeverYesIAmSure  
Description: Destroy a variable (permanently).  
Args: VARIABLENAME  

CommitPointer  
Description: Create a pointer that points to a variable. The second argument must be a line number with the desired target variables declaration. In a sub-expression, it creates the pointer and returns the pointed value.  
Args: POINTERNAME, TARGETLINE (number)  

GetTheVariableDescribedByThePointerPlease  
Description: Get the value pointed by a pointer. Only does something in a sub-expression.   
Args: POINTERNAME  

DestroyThisThingThatPointsYesIAmSure  
Description: Destroy a pointer. The value it points to is untouched.  
Args: POINTERNAME  

PleaseGoBackOrForwardToReachTheFollowingLine  
Description: Go to a specific line.  
Args: LINENUMBER (number). 

EndTheProgramAndOutputTheFollowingYesIAmCompletelySure  
Description: Ends the program with the result being that argument.  
Args: OUTPUTVALUE  

PleaseAttemptToOutputTheFollowing  
Description: Outputs the following value to the console  
Args: OUTPUTVALUE  

OutputTheFollowingWithNoNewline  
Description: Output without a newline. This means multiple outputs will output onto the same line.   
Args: OUTPUTVALUE  

PleaseGetInputFromTheUser  
Description: Get input from the user. If the argument is a variable, then it writes to that variable. Otherwise it is ignored. This also works in a sub-expression, including the write to variable bit.    
Args: OPTIONALVARIABLE  

Concatnate  
Description: Concatenate strings (ignore the typo). Works like AddVariables where in an expression the first argument must be a variable that the second is added onto. In a sub-expression, both are just values that are added together.    
Args (expression): VARIABLENAME, VALUE  
Args (sub-expression): VALUE1, VALUE2  

ConditionalGoto  
Description: Performs a jump to another line depending on the conditions. The comparision type can be Equal, Over, Under, NotEqual, OverEqual, UnderEqual (case sensitive). They are compared as numbers for over, under, overequal and underequal, and as strings for everything else.  
Args: VALUE1, VALUE2, COMPARISION, TRUELINE (number), FALSELINE (number)  

PointerLineGoUp  
Description: Increment the pointer by an amount. This moves the target line up (a decrease, technically). Ensure the new target line is still a variable declaration.    
Args: POINTERNAME, AMOUNT (number)  

PointerLineGoDown  
Description: Does the same thing as PointerLineGoUp, but it moves the line down (an increase, technically).  
Args: POINTERNAME, AMOUNT (number)  

GetThePointersVariable  
Description: Retrieves the name of the variable pointed at by a pointer. Only does something in a sub-expression  
Args: POINTERNAME

MemoriseValueToLongTermMemory   
Description: Creates a new constant.  
Args: CONSTANTNAME, CONSTANTVALUE   

RetrieveFromLongTerm  
Description: Gets the value of a constant. Does nothing outside of a sub-expression.   
Args: CONSTNAME  

ForgetValueFromLongTermMemory  
Description: Destroys a constant.  
Args: CONSTNAME   

BranchLikeATree  
Description: Like a switch-case statement in any other language. The first argument is the value to compare, the second is the default line to go to (if no conditions are met), and all arguments after this are comparison value and target-line pairs. If the comparisionvalue is equal to the input value, then it goes to that ones target line. There must be at least one pair, and there is no limit to how many you can have.  
Args: VALUE, DEFAULTLINE (number), COMPARISIONVALUE1, TARGETLINE1 (number), COMPARISIONVALUE2, TARGETLINE2 (number), and so on.  