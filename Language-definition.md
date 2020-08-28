## Language Definition
To have a basic idea of how we defined the language, here below we show the basic structure of the language

	`begin
	  rules
	  tapes
	  compute
  	 end`

In particular we use the `begin` and `end` keywords to indicate where the definition start and end.

## rules
To define a rule for a turing machine you have to use the following syntax:


	`current_state, sym-read, movement, new_state, sym-write [, sF]`


where:

* For the states(current_state, new_state) you can use the value s[1..n] .
* For the symbols(sym-read, sym-write) you can use number between 0 and 9 and the symbol '!' to indicate the empty space.
* For the movement you can use >,<, = for right, left, and stay.
* Optionally you can add sF to indicate that the new_state is a final_state 

Using this you are able to define the turing machine, but you have also to pay attention to three things otherwise you'll get errors.
First of all you must define a rule with s0 as current_state in order to give to the parser the fact that an initial state exist (otherwise is not a turing machine according to the definition).
Second you have also to put at least one time the sF at the end of a rule to assign a final state (you can have more final state and also the initial state can be final state).
Third you do not have to declare two rules with same current state and symbol read, otherwise this will be interpreted as an attempt to define a non deterministic turing machine, and since is not in the aim of this tool this kind of turing machine this will return  error.