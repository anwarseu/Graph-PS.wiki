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

<img width="1084" alt="1" src="https://github.com/anwarseu/Graph-PS/assets/16984558/f960bd9e-846c-4e8d-8862-0a91a342aab2">
<img width="1213" alt="2" src="https://github.com/anwarseu/Graph-PS/assets/16984558/e524365d-7785-4984-925b-3a5fd919673d">
<img width="1207" alt="3" src="https://github.com/anwarseu/Graph-PS/assets/16984558/23e723a2-d6b5-4dc9-af4d-b77caf6170ba">

```kotlin
/**
 * BFS or BFT
 */
class Graph(private val numberOfVertices: Int) {
    private val adjacencyList: MutableList<MutableList<Int>> = MutableList(numberOfVertices) { mutableListOf() }

    fun addEdge(vertex1: Int, vertex2: Int) {
        adjacencyList[vertex1].add(vertex2)
        adjacencyList[vertex2].add(vertex1) // For undirected graph
    }

    fun bfs(startVertex: Int) {
        val visited = BooleanArray(numberOfVertices)
        val queue: Queue<Int> = LinkedList()

        visited[startVertex] = true
        queue.offer(startVertex)

        while (queue.isNotEmpty()) {
            val currentVertex = queue.poll()
            print("$currentVertex ")

            for (adjacentVertex in adjacencyList[currentVertex]) {
                if (!visited[adjacentVertex]) {
                    visited[adjacentVertex] = true
                    queue.offer(adjacentVertex)
                }
            }
        }
    }
}

fun main() {
    val graph = Graph(5)
    graph.addEdge(0, 1)
    graph.addEdge(0, 2)
    graph.addEdge(1, 3)
    graph.addEdge(2, 4)

    println("Breadth First Traversal:")
    graph.bfs(0)
}
/**
 * Vertex 0 is connected to vertices 1 and 2.
 * Vertex 1 is connected to vertices 0, 3, and 4.
 * Vertex 2 is connected to vertex 0.
 * Vertex 3 is connected to vertex 1.
 * Vertex 4 is connected to vertex 1.
 *        1 -- 3
 *       /|\
 *      / | \
 *     0  |  4
 *      \ | /
 *       \|/
 *        2
 * Vertex 0: [1, 2]
 * Vertex 1: [0, 3, 4]
 * Vertex 2: [0]
 * Vertex 3: [1]
 * Vertex 4: [1]
 *
 */
```