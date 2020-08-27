# atlang wiki

atlang is a tool that allows to translate a turing machine in python code in order to "execute" it. 
The idea comes from the university course of theoretical computer science in which we had to define turing machine to do something but we always had to debug it manually on paper.

And since for another course named formal language and compilers we had to make a project,  we decided to unite this two things and we came out with this tool. In particular we defined a language that allows to define turing machines(the deterministic ones) with tapes on which test the turing machine. After that with [antlr](https://www.antlr.org/) we are able to generate python code that execute our turing machine and return the tape after the computation and say if the output configuration was accepted or rejected.

In the next section we will give you further explanations, in particular about how we define the language and how it works, with attention to rule definition, tapes, and how all things put together take us to a computation. And we will also give a look on how we managed semantic error and how we effectively build a python executable.

## Index
* [atlang](https://github.com/Addooo/atlang/wiki/Home)
* [Prerequisites and tools](https://github.com/Addooo/atlang/wiki/Prerequisites-and-tools)
* [Language definition](https://github.com/Addooo/atlang/wiki/Language-definition)
  * [rules](https://github.com/Addooo/atlang/wiki/Language-definition#rules)
* [Language definition 2](https://github.com/Addooo/atlang/wiki/Language-definition-2)
  * [tape](https://github.com/Addooo/atlang/wiki/Language-definition-2#tape)
  * [compute](https://github.com/Addooo/atlang/wiki/Language-definition-2#compute)
* [Semantic errors](https://github.com/Addooo/atlang/wiki/Semantic-errors)
* [Translation in python](https://github.com/Addooo/atlang/wiki/Translation-in-Python)
* [Example](https://github.com/Addooo/atlang/wiki/Example)