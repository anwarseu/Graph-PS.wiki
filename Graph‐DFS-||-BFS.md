# DFS or DFT
<img width="1115" alt="1" src="https://github.com/anwarseu/Graph-PS/assets/16984558/37330d89-4935-47c5-bc5f-7e8a561c4289">
<img width="1193" alt="2" src="https://github.com/anwarseu/Graph-PS/assets/16984558/1788752c-fa73-4f73-a6fc-797a2f9ed3f8">
<img width="1139" alt="3" src="https://github.com/anwarseu/Graph-PS/assets/16984558/19ab0b06-fe81-4536-ae1b-6aa19637eaa5">

```kotlin
/**
 * Graph DFS
 */
class Graph(private val numberOfVertices: Int) {
    private val adjacencyList: MutableList<MutableList<Int>> = MutableList(numberOfVertices) { mutableListOf() }

    fun addEdge(vertex1: Int, vertex2: Int) {
        adjacencyList[vertex1].add(vertex2)
    }

    fun dfs(startVertex: Int) {
        val visited = BooleanArray(numberOfVertices)
        val stack = Stack<Int>()
        stack.push(startVertex)

        while (!stack.isEmpty()) {
            val currentVertex = stack.pop()

            if (!visited[currentVertex]) {
                print("$currentVertex ")
                visited[currentVertex] = true

                for (adjacentVertex in adjacencyList[currentVertex].asReversed()) {
                    if (!visited[adjacentVertex]) {
                        stack.push(adjacentVertex)
                    }
                }
            }
        }
    }
}

fun main() {
    val graph = Graph(7)
    graph.addEdge(0, 1)
    graph.addEdge(0, 2)
    graph.addEdge(1, 3)
    graph.addEdge(1, 4)
    graph.addEdge(2, 5)
    graph.addEdge(2, 6)

    println("Depth First Traversal:")
    graph.dfs(0)
}

/**
 * Explain:
 * Vertex 0 is connected to vertices 1 and 2.
 * Vertex 1 is connected to vertices 0, 3, and 4.
 * Vertex 2 is connected to vertex 0.
 * Vertex 3 is connected to vertex 1.
 * Vertex 4 is connected to vertex 1.
 * Vertex 0: [1, 2]
 * Vertex 1: [0, 3, 4]
 * Vertex 2: [0]
 * Vertex 3: [1]
 * Vertex 4: [1]
 */
```

# BFS or BFT