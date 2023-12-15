## How does Forgoticals control work?
Forgotical is much simpler than other overcomplicated languages. Control, or the current line that the program is on, flows down the code file (or increases technically). This is best illustrated in step mode, where you can see how every line is executed after the last one.   

## thanks captain obvious, but how do I branch?
If statements, like in most languages, are so complicated. There are different contexts, the control flows around and goes everywhere, so messy. In Forgotical, branching is EASY! The 'PleaseGoBackOrForwardToReachTheFollowingLine' is the basis of branching. For example:  
`PleaseGoBackOrForwardToReachTheFollowingLine:'ten'`  
This moves control to line ten. How is this useful? We need the special variants of go to for this. Introducing...  

## ConditionalGoTo
This is your if statement. It looks like this:  
`ConditionalGoTo:(Retrieve:'variable'),'desired value','Equal','ten','sixteen'`   
This line does the following:
* Get a variable's value (unrelated, but it is probably how you will be using it)
* Gets a second value (could be a variable as well)
* Compares the two with the comparator (in this case it is equality)
* If it returns TRUE: go to line ten
* If it returns FALSE: go to line sixteen
This is useful for single comparisons, but if you have something that can be one of many values, you have...  

## BranchLikeATree
This is your switch case. It looks like this:   
`BranchLikeATree:(Retrieve:'operation'),'twenty','add','thirteen','sub','fourteen','mul','fifteen','div','sixteen'`  
This looks like a lot, but its quite simple really. It does the following:  
* Get a variable's value (unrelated, but it is probably how you will be using it)
* Starting from the third argument, compares it with every second argument (e.g. 'add','sub', so on)
* If it is equal to one of these, it goes to the corresponding line (e.g. for 'add' it is 'thirteen', for 'sub' its 'fourteen')
* If it is not equal to any of the pairs, go to the line specified by the second argument.  
This is very useful for stuff like the branching maths example.  

## WHERE ARE MY FUNCTIONS?!?!??!?!?!
There are no functions in Forgotical. Screw functions anyway. Too complicated and messy and whatever. Instead we have...   

## LINE POINTERS
These are the most complex control manipulation ever gets in Forgotical. Heres the line pointers example to illustrate how they work:   
`MakeRoomForTheMemory:'one'`  
`Commit:'var','funny variable value'`  
`[CommitLinePointer:'function','six','seven']`  
`[DoLinePointer:'function']`  
`EndTheProgramAndOutputTheFollowingYesIAmCompletelySure:(Retrieve:'var')`  
`Commit:'var','funnier variable value'`  
`\'this is filler'`     
Here is how this works:  
* Control flows normally until it reaches line 3. This executes the line pointer created on line 2. As such, control is passed to line 6.
* Control goes to line 6 and flows normally until it reaches the end of line 7. This is detected and control is switched to line 4, which is the line after the execution.
* The program then ends, outputting 'funnier variable value' as expected. 
Line pointers are great for doing repetitive stuff since you can declare it once and use it whenever, however be wary of your line numbers!