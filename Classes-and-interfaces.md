## Package api UML diagram:
![](https://github.com/yevgenyl/ex2/blob/master/git_res/api_package_diagram.png?raw=true)
## Package gameClient UML diagram:
![](https://github.com/yevgenyl/ex2/blob/master/git_res/gameClient_package_diagram.png?raw=true)
## Interface summary 
![](https://github.com/yevgenyl/ex2/blob/master/git_res/interface_summary.png?raw=true)
## Class summary
### AgentJsonDeserializer 
- This class is responsible for parsing the Json object representing the agents list from the server.
### AlgoHelper<T1> 
- This class is to be used by algorithms for storing temporal data.
### DWGraph_Algo 
- This class represents a Directed (positive) Weighted Graph Theory Algorithms including: 0
### DWGraph_DS
- This class represent an undirected positive weighted graph data structure G(V,E)
### DWGraph_DS.GraphPermission
- Class GraphPermission - A special class created to make a unique signature of the DWGraph_DS class.
### EdgeData
- This class represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.
### Ex2
- The main class of this game 
- The main method can deal with two run types: 
- 1) Login - opens the login GUI.
- 2) Direct start of the game in a specific scenario from the command line.
### Game
- This class represents the main game logic and algorithm.
### GameAgent
- This class represents an agent (pokemon agent) character.
### GameData
- This class is responsible for parsing the game data from the server and passing it to the client (Game class).
### GameFrame
- This class is responsible for showing the main graphical user interface for this game.
### GameGraphJsonDeserializer
- This class is responsible for parsing the Json object representing the graph on which the game will operate on (at the specific scenario).
### GameManager
- This class is responsible for handling data update requests.
### GamePanel
- This class is responsible for showing a visual form of the game graph (map) with all it's objects (pokemons, agents..).
### GamePokemon
- This class represents a pokemon character.
### GameResources
- This class is responsible for handling the resources,images,icons and backgrounds of the game.
### GeoLocation
- This class represents a geo location consists of long,lat,alt (x,y,z).
### GraphJsonDeserializer
- This class is responsible for parsing Json objects which represents an undirected positive weighted graphs.
### GraphJsonDeserializer.JsonDeserializerPermission
- Class JsonDeserializerPermission - A special class created to make a unique signature of the GraphJsonDeserializer class.
### LoginPanel
- This class is responsible for showing the login graphical user interface.
### NodeData
- This class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.
### Pair<T1,​T2>
- This class represents a simple and generic implementation of Pair data structure.
### Point3D
- This class represents a three dimensional point (x,y,z).
### PokemonJsonDeserializer
- This class is responsible for parsing the Json object representing the pokemons list from the server.
### Range
- This class represents a simple 1D range of shape [min,max]
### Range2D
- This class represents a 2D Range, composed from two 1D Ranges.
### Range2Range
- This class represents a simple world 2 frame conversion (both ways).
