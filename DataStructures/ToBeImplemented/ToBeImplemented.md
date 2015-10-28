## To Be Implemented

These are Data Structures that are not built-in, but may be required for some
ACM ICPC problems. **In particular, Graphs will almost certainly be included.**

### [Graphs](https://en.wikipedia.org/wiki/Graph_(abstract_data_type))

A Graph is a set of nodes (vertices) and the connections between them (edges).
Edges may be one-way (directed) or two-way (undirected), and may or may not
have a cost (weight) associated with them.

Graphs are often used to represent locations and roads/paths connecting them.

There are three common representations of a graph:

- Edge List
    - Each edge is represented by an `Edge` object which contains pointers
      to its vertices.
    - Edge objects may be directed or undirected; in the latter case, the code
      must check both vertices of a given edge.
    - Edge objects may contain extra data (such as a weight).
    - Edge objects are stored in a list.
    - Certain algorithms utilize an edge list sorted by weight.
- Adjacency Matrix
    - The graph is represented by a 2d array, with a row and column for each vertex
    - For unweighted graphs, `matrix[u][v]` contains `true` if there is a
      directed edge from `u` and `v`, and `false` otherwise.
    - For weighted graphs, `matrix[u][v]` contains the weight of the edge
      from `u` and `v`, or a sentinel value if there is no such edge.
    - Adjacency matrices are implicitly directed; `u` is the incedent vertex
      and `v` is the terminal vertex.
    - To make an undirected graph, it is necessary to make two entries for each
      edge: `matrix[u][v] = matrix[v][u] = weight`.
- Adjacency List
    - The graph is represented by an associative array in which the keys are
      the vertices and the values are lists of vertices adjacent to the key.
        - C++: `map<Vertex, vector<Vertex> > graph;`
        - Java: `Map<Vertex, List<Vertex>> graph = new HashMap<>();`
    - In the case where vertices are integers in the range `[0, N)`, the
      adjacency list can be implemented using
      dynamic arrays: `vector< vector<int> >`.
        - Here, the incedent vertex is used as the index of the outer `vector`,
          and the inner `vector` contains the terminal vertices.
    - For weighted graphs, you must also create `Edge` objects to store the wieghts.
        - C++: `map<Vertex, vector<Edge> > graph;`
        - Java: `Map<Vertex, List<Edge>> graph = new HashMap<>();`
    - In the case where vertices are integers in the range `[0, N)` and weights
      are integers, the adjacency list can be implemented using
      dynamic arrays: `vector< vector< pair<int, int> > >`
        - Here, the incedent vertex is used as the index of the outer `vector`,
          and the inner `vector` contains pairs which contain the terminal
          vertices and the weight of the edge.

### [Union-Find / Disjoint-Set](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)
### [Segment Tree](https://en.wikipedia.org/wiki/Segment_tree)


