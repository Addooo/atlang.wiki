# atlang wiki

atlang is a tool that allows to translate a definition of a turing machine in python code in order to "execute" it. 
The idea comes from the university course of theoretical computer science in which we had to define turing machine to do something but we always had to debug manually on paper.

So for another course named formal language and compilers we had to make a project, and we decide to unite this two things and we come out with this tool. In particular we define a language that allows to define turing machine(the deterministic ones) with tapes on which test the turing machine. After that with antlr we were able to generate python code that execute our defined turing machine and giving back to us the result, in particular if the output configuration was accepted or rejected.

In the next section we will give you further explanation, in particulare about how we define the language and how it works, with attention to rule definition, tapes, and how all things put together take us to a computation. And we will also give a look on how we managed semantic error and how we effectively build a python executable

## Index