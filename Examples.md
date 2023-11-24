Here is an example of a loop that loops 10 times:  

> MakeRoomForTheMemory:one  
> Commit:counter,zero  
> \\'this is where the loop starts'  
> AddAVariableToTheFollowingVariable:counter,one  
> PleaseAttemptToOutputTheFollowing:(Retrieve:counter)  
> Remember:counter   
> ConditionalGoto:(Retrieve:counter),ten,OverEqual,ten,four    
> EndTheProgramAndOutputTheFollowingYesIAmCompletelySure:(Concatnate:'Looped ',(Retrieve:counter))


Here is an example of a program that asks the user for 2 words, and then prints them with a space between them:  
> MakeRoomForTheMemory:'one'  
> MakeRoomForTheMemory:'one'  
> Commit:'word1',(PleaseGetInputFromTheUser:'b')  
> Commit:'word2',(PleaseGetInputFromTheUser:'a')  
> OutputTheFollowingWithNoNewline:(Retrieve:'word1')  
> OutputTheFollowingWithNoNewline:' '  
> PleaseAttemptToOutputTheFollowing:(Retrieve:'word2')