# CityPulse-CS-216L-

# CityPulse – Smart City Network Planner

## 1. Project Overview

CityPulse is a Java-based Smart City Network Planner developed for the CS-216 Data Structures course.

It represents a city as a graph where locations are vertices and roads are edges. It helps manage locations, explore road connections, find shortest paths, plan fibre networks, and support emergency services.

## 2. Technologies Used

- Java
- Eclipse IDE
- Graph Data Structure
- Adjacency List
- Adjacency Matrix
- Hashing
- BFS and DFS
- Dijkstra's Algorithm
- Floyd-Warshall Algorithm
- Kruskal's Algorithm
- Prim's Algorithm

## 3. Project Structure

```text
CityPulse/
│
├── src/
│   └── citypulse/
│       ├── CityPulseApp.java
│       ├── Place.java
│       ├── Road.java
│       └── RoadNetwork.java
│
├── data/
│   └── city.txt
│
├── images/
│
└── README.md
```

## 4. City Graph

The project contains 15 locations and 26 roads represented as a connected city network.

![City Graph](images/city-graph.png)

## 5. Project Modules

### Module 1: Location Directory
- Display city locations.
- Add new locations.
- Delete locations.
- Display location information.

![Location Directory](images/location-directory.png)

### Module 2: City Map
- Display adjacency list.
- Display adjacency matrix.
- Add roads.
- Remove roads.

![City Map](images/city-map.png)

### Module 3: Network Check
- Breadth First Search (BFS).
- Depth First Search (DFS).
- Connected components.
- Fewest-roads path.

![Network Check](images/network-check.png)

### Module 4: Fibre Network Planner
- Kruskal's algorithm.
- Prim's algorithm.
- Minimum Spanning Tree (MST).

![Fibre Network Planner](images/fibre-planner.png)

### Module 5: Emergency Dispatch
- Find emergency routes.
- Calculate shortest paths using Dijkstra's algorithm.
- Calculate road distances.

![Emergency Dispatch](images/emergency-dispatch.png)

### Module 6: Fire Station Planner
- Floyd-Warshall algorithm.
- All-pairs shortest distances.
- Fire station recommendation.

![Fire Station Planner](images/fire-station-planner.png)

## 6. How to Run the Project

1. Open Eclipse IDE.
2. Open the CityPulse project.
3. Make sure `data/city.txt` exists.
4. Open `CityPulseApp.java` inside the `citypulse` package.
5. Right-click the file.
6. Select **Run As → Java Application**.
7. The main menu will appear in the console.

## 7. Algorithm Time Complexities

Let V represent the number of locations and E represent the number of roads.

| Algorithm | Time Complexity |
|---|---|
| BFS | O(V + E) |
| DFS | O(V + E) |
| Connected Components | O(V + E) |
| Fewest Roads | O(V + E) |
| Dijkstra (array-based) | O(V² + E) |
| Floyd-Warshall | O(V³) |
| Kruskal | O(E log E) |
| Prim (current implementation) | O(VE) |

## 8. Conclusion

CityPulse demonstrates the use of graph data structures and algorithms to solve smart city network problems. It provides practical features for managing locations, exploring roads, finding routes, planning networks, and supporting emergency services.
