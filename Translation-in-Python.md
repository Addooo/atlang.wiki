# Tranlation in Python
To achieve the objective to create a python script that execute our turing Machine, we used a small interpreter written in python by us and the remaining part was built runtime during the execution. In particular after the parsing of the rules we translate them in the tuple type of python and we pass them to a class of our interpreter, and in a similar way we convert tape in list for another class of our interpreter. This is done for all the tapes we defined in the file. 

This operation come from the compute function that create this object of type String which contains the python code. Basically a function in ParserHandler class builds the python script using all the things that we obtained through the parsing and includes the interpreter through a python import.
In the end, in our main class we write the string containing the script in a file with dot py extension and after that we are able to execute and see the result.
