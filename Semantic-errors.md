# Semantic errors

We basically manage just three semantic errors, and these are the ones explained in the section rule in the language definition. So for the details:
* No Initial state: A turing machine for definition needs an initial state so we decide to use the symbol 's0' to indicate it, and we make the use of it at least in one rule as a constrait, otherwise it's not a turing machine according the definition.
* No final state: The same of the above, with also the fact that a turing machine can have more than one final state so we give the possibility to create all the final states that you want, including using the initial state as a final state.
* Non deterministic turing machine: Since as already said we are not interested in non deterministic turing machine we decided to control that exist some rules that does not make our turing machine definition a definition of a non deterministic turing machine.