When wildcard % appears in the dependency list, it is replaced with 
the same string that was used to perform substitution in the target.

Inside actions we can use:  
    $@ to represent the full target name of the current target  
    $? returns the dependencies that are newer than the current target  
    $* returns the text that corresponds to % in the target     
    $< returns the name of the first dependency 
    $^ returns the names of all the dependencies with space as the delimiter
