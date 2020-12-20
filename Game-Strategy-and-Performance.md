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
![](https://github.com/yevgenyl/ex2/blob/master/git_res/0.png?raw=true)
### Scenario 1
score: 597, moves: 252
![](https://github.com/yevgenyl/ex2/blob/master/git_res/1.png?raw=true)
### Scenario 2
score: 300, moves: 97
![](https://github.com/yevgenyl/ex2/blob/master/git_res/2.png?raw=true)
### Scenario 3
score: 1000, moves: 343
![](https://github.com/yevgenyl/ex2/blob/master/git_res/3.png?raw=true)
### Scenario 4
score: 350, moves: 118
![](https://github.com/yevgenyl/ex2/blob/master/git_res/4.png?raw=true)
### Scenario 5
score: 708, moves: 278
![](https://github.com/yevgenyl/ex2/blob/master/git_res/5.png?raw=true)
### Scenario 6
score: 85, moves: 37
![](https://github.com/yevgenyl/ex2/blob/master/git_res/6.png?raw=true)
### Scenario 7
score: 396, moves: 196
![](https://github.com/yevgenyl/ex2/blob/master/git_res/7.png?raw=true)
### Scenario 8
score: 130, moves: 70
![](https://github.com/yevgenyl/ex2/blob/master/git_res/8.png?raw=true)
### Scenario 9
score: 516, moves: 251
![](https://github.com/yevgenyl/ex2/blob/master/git_res/9.png?raw=true)
### Scenario 10
score: 159, moves: 76
![](https://github.com/yevgenyl/ex2/blob/master/git_res/10.png?raw=true)
### Scenario 11
score: 2375, moves: 689
![](https://github.com/yevgenyl/ex2/blob/master/git_res/11.png?raw=true)
### Scenario 12
score: 66, moves: 39
![](https://github.com/yevgenyl/ex2/blob/master/git_res/12.png?raw=true)
### Scenario 13
score: 511, moves: 315
![](https://github.com/yevgenyl/ex2/blob/master/git_res/13.png?raw=true)
### Scenario 14
score: 140, moves: 86
![](https://github.com/yevgenyl/ex2/blob/master/git_res/14.png?raw=true)
### Scenario 15
score: 337, moves: 181
![](https://github.com/yevgenyl/ex2/blob/master/git_res/15.png?raw=true)
### Scenario 16
score: 193, moves: 77
![](https://github.com/yevgenyl/ex2/blob/master/git_res/16.png?raw=true)
### Scenario 17
score: 1231, moves: 480
![](https://github.com/yevgenyl/ex2/blob/master/git_res/17.png?raw=true)
### Scenario 18
score: 40, moves: 31
![](https://github.com/yevgenyl/ex2/blob/master/git_res/18.png?raw=true)
### Scenario 19
score: 415, moves: 276
![](https://github.com/yevgenyl/ex2/blob/master/git_res/19.png?raw=true)
### Scenario 20
score: 200, moves: 117
![](https://github.com/yevgenyl/ex2/blob/master/git_res/20.png?raw=true)
### Scenario 21
score: 349, moves: 207
![](https://github.com/yevgenyl/ex2/blob/master/git_res/21.png?raw=true)
### Scenario 22
score: 254, moves: 109
![](https://github.com/yevgenyl/ex2/blob/master/git_res/22.png?raw=true)
### Scenario 23
score: 1401, moves: 524
![](https://github.com/yevgenyl/ex2/blob/master/git_res/23.png?raw=true)