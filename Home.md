Welcome to the Directed-Graph wiki!


Using Directed-Graph

Member functions

DirectedGraph(unsigned int maxVertices); //Constructor
DirectedGraph(const DirectedGraph& other); //Copy constructor
bool isEmpty(); //checks whether graph is empty
unsigned int numberVertices(); //Returns number of vertices
unsigned int maxVertices(); //Returns max number of vertices
unsigned int totalEdges(); //Returns total number of edges
unsigned int vertexEdges(T vertex); //Returns number of edgesfor given vertex
unsigned int numberEdges(); //Returns number of edges
bool isFull(); //Returns true if table is full meaning max number of vertices
bool edgeExists(T vertOne, T vertTwo); //Returns true if edge exists for given vertex
bool completeGraph(); //Returns true if all vertices must have N-1 edges
void insertVertex(T thing); //Inserts vertex
void insertEdge(T vertOne, T vertTwo); //Inserts from vertex 1 to 2
void removeEdge(T vertOne, T vertTwo); //Checks whether edge exists between vertex 1 and 2
void removeVertex(T thing); //Removes vertex and any given edges
void clearGraph(); //Clears all vertices