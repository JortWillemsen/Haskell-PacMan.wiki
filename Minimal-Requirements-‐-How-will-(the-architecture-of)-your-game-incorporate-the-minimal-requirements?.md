Before briefly specifying how the minimum requirements are incorporated into the game, a few practices for good style used throughout all of the code are introduced:
* Each function comes with its own type. 
* Functions with two arguments are used between these arguments by turning it into an operator with backticks.
* Head and tail are avoided, since they bring possible errors with empty lists.
* Guards are prefered over conditionals.
* ='s when introducing local definitions are aligned. 
* Comments are used to explain code when necessary. 
* When defining functions, use pattern matching with guards, but not guards with ==, because == is more expensive than matching. 
* 


-- Misschien is dit niet nodig om te benoemen, maar wel handig tijdens het ontwikkelen.
