# Municipality-Route-Finder-Graph-Pathfinding-# Riverton Municipality Route Finder

Console app that models a municipality as an undirected weighted graph and finds a route between two locations.

## Run
    python route_finder.py          # Python 3.8+, no dependencies
    python test_route_finder.py     # unit tests

## Design
- **Graph:** directed adjacency dict built from `TWO_WAY_EDGES` and `ONE_WAY_EDGES` (15 locations, distances in km, 5 one-way streets, one disconnected cluster to demonstrate "no route").
- **Algorithms:** BFS (fewest stops) and Dijkstra (shortest distance).
- **Validation:** `is_valid_route` checks that every consecutive pair of locations has an edge *in the direction of travel*, so driving the wrong way down a one-way street is rejected.

## Team contributions
| Member | Role | Main commits / files |
|--------|------|----------------------|
| Luto, Andy F. Member 1 | Graph & map design | TWO_WAY_EDGES, ONE_WAY_EDGES, build_graph, bfs, dijkstra |
| Pajares, Charieco S. Member 2 | Algorithms |choose, main|
| Lim, Jomar T. Member 3 | Console UI |is_valid_route, test_route_finder.py|
