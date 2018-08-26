# MathQuiz - Dev Memo
Just a few notes for our plans.

* Various difficulties: exercises are built via trees
  * ~~Unary or binary operators at each node - leaves are numbers~~ done
  * ~~Tree depth is configurable~~ done
  * ~~Choice of operators at each node is random~~ done
  * ~~Support for custom functions and input generators. A huge fan of the gamma function? No problem, just add it.~~ done. gamma function is already included, though.
    * Provide a general interface to do so, e.g. implement a function gamma(x) that computes the output value and a function gamma_input that generates random (or not so random) possible inputs.
* ~~Parantheses only if necessary~~ done
* Response validation - normalize and trim text, replace decimal seperators and more.
* Leaderboard: Display of top scores in GUI - Perhaps addon internal communication with other addon users
* Correct mapping of different chat roles to consolidated channels, e.g. Party and PartyLeader both correspond to party chat.
