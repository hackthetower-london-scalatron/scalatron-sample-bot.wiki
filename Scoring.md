# Scoring

Each game runs for around 10,000 steps (which may take more or less time depending on the number of players and the server used to run the simulation). Each individual round has a winner, but in the spirit of competition and crushing the souls fo your rivals, we want to declare an overall winner.

To decide who is the *real winner*, the following rules will be followed:

* A number of rounds will be decided upon, at set intervals. This will be chosen according to the number of players and the performance/time run of the first iteration. Ideally we should aim to 4 rounds, but it may be cut short if the simulation takes too long.

* At the end of each round the final order will be recorded. Each player will be awarded points according to the formula `position - (#players + 1)`. This way the bottom player should get 1 point, the next one 2, etc. 

* Scores obtained in each round will be multiplied by the round number (Starting at 1). So scores in round 1 are the scores according to the previous formula, scores in second round are doubled, tripled in third round and so on. The aim of this rule is both to reward knowledge gained across rounds and to let players that underperformed earlier a chance to win if they improve. This will have a bigger effect the more players there are.

* At the end of the final round all scores are added and the final scores

Example:

* We have 3 players (A, B, C) and we play 3 rounds
* First round ends with order B,C,A. The scores for the round are: A: 1, B: 3, C: 2
* Second round ends with order A,C,B. The scores for the round are: A: 6, B: 2, C: 4. The total scores become: A: 7, B: 5, C: 6
* Third round ends with order C,A,B. The scores for the round are: A: 6, B: 3, C: 9. The final scores are: A: 13, B: 8, C: 15. 
* At the end of the third round, C wins the game.