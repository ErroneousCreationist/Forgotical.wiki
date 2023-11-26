## Variables and variable management  

Variables are an important part of any programming language, Forgotical included. Heres how to use them:  

### Declaring
You can declare a new variable with the Commit keyword, like this:  
`Commit:'variable name','variable value'`  
Note: you need to have memory allocated to do this! You can allocate memory by calling MakeRoomForTheMemory.  
You can get your variable to use it any time using Retrieve in a sub-expression. If you don't know what those are, check the syntax page.  
`PleaseAttemptToOutputTheFollowing:(Retrieve:'variable name')`  

### Wait... is everything a string?!  
Yes. Everything is a string.  
For numbers, you must type them out. Like this:  
`Commit:'number','one hundred and thirty five'`  
Or this:  
`Commit:'hugenumber','thirty one thousand nine hundred and eighty four'`   
Be careful: if you type it wrong, then it will turn into zero! Or be really wrong!  

### Forgetfulness...  
Unfortunately the interpreter is pretty forgetful. As a result, if you are not constantly refreshing its memory, it will forget your variables and they will degrade until they are unusable!  
Fortunately, you can easily keep them safe by using the Remember expression, like this:  
`Remember:'variable name'`  
Additionally, the more memory you allocate using MakeRoomForTheMemory, the slower it might remember things.  

### Constants
If you don't like forgetting your variables all the time, consider using CONSTANTS (introduced v0.0.4)! The interpreter will memorise constants so well, that they can never be forgotten (by accident) or changed! This lets you keep variables that don't need to change for a long time without dealing with memory loss. Here are some code examples of using them:   
`MemoriseValueToLongTermMemory:'constant name','value'`   
`PleaseAttemptToOutputTheFollowing:(RetrieveFromLongTerm:'constant name')`   
`ForgetValueFromLongTermMemory:'constant name'`
