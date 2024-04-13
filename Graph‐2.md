# Detect Cycle in a Directed Graph
<img width="931" alt="1" src="https://github.com/anwarseu/Graph-PS/assets/16984558/117bb806-869f-41a6-95f4-39e77e30be74">
<img width="1128" alt="2" src="https://github.com/anwarseu/Graph-PS/assets/16984558/f79eb075-f4d0-41a1-a39a-39699f0aad1c">
<img width="1000" alt="3" src="https://github.com/anwarseu/Graph-PS/assets/16984558/460b94c7-11ba-4a8a-a4ed-9bd4cf37976e">

```kotlin
class Graph(private val numberOfVertices: Int) {
    private val adjacencyList: MutableList<MutableList<Int>> = MutableList(numberOfVertices) { mutableListOf() }

    // Function to add an edge between two vertices
    fun addEdge(vertex1: Int, vertex2: Int) {
        adjacencyList[vertex1].add(vertex2)
    }

    // Function to check if the graph contains a cycle
    fun isCyclic(): Boolean {
        // Array to keep track of visited vertices
        val visited = BooleanArray(numberOfVertices) { false }
        // Array to keep track of vertices in the current recursion stack
        val recursionStack = BooleanArray(numberOfVertices) { false }

        // Iterate through each vertex and check for cycle
        for (i in 0 until numberOfVertices) {
            if (isCyclicUtil(i, visited, recursionStack)) {
                return true // If a cycle is found, return true
            }
        }
        return false // If no cycle is found, return false
    }

    // Utility function to perform DFS and check for cycles
    private fun isCyclicUtil(vertex: Int, visited: BooleanArray, recursionStack: BooleanArray): Boolean {
        // If vertex is already in the recursion stack, cycle detected
        if (recursionStack[vertex]) return true

        // If vertex is visited but not in the recursion stack, no cycle
        if (visited[vertex]) return false

        // Mark vertex as visited and in recursion stack
        visited[vertex] = true
        recursionStack[vertex] = true

        // Check recursively for cycles in adjacent vertices
        for (adjacentVertex in adjacencyList[vertex]) {
            if (isCyclicUtil(adjacentVertex, visited, recursionStack)) {
                return true // If cycle is found in any adjacent vertex, return true
            }
        }

        // Backtrack: Mark vertex as not in recursion stack
        recursionStack[vertex] = false
        return false // No cycle found in this path, return false
    }
}

fun main() {
    val graph = Graph(4)
    graph.addEdge(0, 1)
    graph.addEdge(0, 2)
    graph.addEdge(1, 2)
    graph.addEdge(2, 0)
    graph.addEdge(2, 3)
    graph.addEdge(3, 3)

    // Check if the graph contains a cycle
    if (graph.isCyclic()) {
        println("Graph contains a cycle")
    } else {
        println("Graph does not contain a cycle")
    }
}
```

# Detect Cycle in an Undirected Graph | Graph Coloring Method