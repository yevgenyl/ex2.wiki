## Game Strategy Algorithm:
1) Before starting the game, place agents at the source of the edges on which the most valued Pokemons are located.
2) Start a while loop (the game loop).
3) Run a for loop inside the while loop. For each agent calculate the exact time needed to complete one of the following tasks:
  - move from source node to destination node of some edge.
  - move from source node of edge to the Pokemon located on this edge.
  - move from the Pokemon located on the edge (after catching) to the destination node of this edge.
4) The calculations above are made using three functions:
  - `ratio` function - used to calculated the ratio between two distances in the real world (geo location).
  - `distanceFromRatio` - used to calculate the distance from agent to his target destination based on the edge weight and the ratio function.
  - `timeToComplete` - used to calculate time in milliseconds based on the formula `time * speed = distance` (based on the two functions above).
5) Each agent receives the shortest path to most close Pokemon using Dijkstra's algorithm.
6) If Pokemon is already targeted by some other agent, then we are using Greedy algorithm strategy to find the shortest path to the most valued Pokemon.
7) If this Pokemon is also targeted, then we calculate the path to the second priority most valued Pokemon (and so on..). 
4) After calculating time for each agent, save this information in an array.
5) Sort the array.
6) After for loop ends, sleep the minimum time (from the sorted array of times).
7) Before the next beginning of the for loop, subtract the last minimum time from agent's current times. Except an agent who needs to complete an edge after catching a Pokemon.
8) Repeat until the end of game.

## Game scenarios and scores:
### Scenario 0
score: 152, moves: 64
### Scenario 1
score: 597, moves: 252
### Scenario 2
score: 300, moves: 97
### Scenario 3
score: 1000, moves: 343
### Scenario 4
score: 350, moves: 118
### Scenario 5
score: 708, moves: 278
### Scenario 6
score: 85, moves: 37
### Scenario 7
score: 396, moves: 196
### Scenario 8
score: 130, moves: 70
### Scenario 9
score: 516, moves: 251
### Scenario 10
score: 159, moves: 76
### Scenario 11
score: 2375, moves: 689
### Scenario 12
score: 66, moves: 39
### Scenario 13
score: 511, moves: 315
### Scenario 14
score: 140, moves: 86
### Scenario 15
score: 337, moves: 181
### Scenario 16
score: 193, moves: 77
### Scenario 17
score: 1231, moves: 480
### Scenario 18
score: 40, moves: 31
### Scenario 19
score: 415, moves: 276
### Scenario 20
score: 200, moves: 117
### Scenario 21
score: 349, moves: 207
### Scenario 22
score: 254, moves: 109
### Scenario 23
score: 1401, moves: 524