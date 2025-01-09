# Cypher Basics
Cypher is Neo4j's query language for interacting with graph data.

## Core Concepts and Syntax
- **Use `()` for nodes and `[]` for relationships**: The syntax visually represents graph components, with `()` resembling nodes and `[]` resembling relationships.

## Common Commands
### Create Operations
- **Create Nodes**:
   ```cypher
   CREATE (w:Work {title: "My Paper"})
   ```
   ```cypher
   CREATE (a:Author {name: "John"})
   ```
- **Create Relationships**:
   ```cypher
   MATCH (a:Author {name: "John"}), (w:Work {title: "My Paper"})
   CREATE (a)-[:AUTHORED]->(w)
   ```

### Query Operations
- **Query Nodes**:
   ```cypher
   MATCH (w:Work {title: "My Paper"})
   RETURN w
   ```
   ```cypher
   MATCH (a:Author {name: "John"})
   RETURN a
   ```
- **Query Paths**:
   ```cypher
   MATCH p = (a:Author)-[:AUTHORED*]->(w:Work)
   WHERE a.name = "John" AND w.title = "My Paper"
   RETURN p
   ```
   The result of the above query is visualized below:

   ![Graph showing the relationship between Author John and Work My Paper](https://github.com/koyonkym/paper-chain-explorer/blob/main/docs/images/cypher-author-work-graph.png)

### Delete Operations
- **Delete Paths**:
   ```cypher
   MATCH p = (a:Author {name: "John"})-[:AUTHORED]->(w:Work {title: "My Paper"})
   DELETE p
   ```
- **Delete All Nodes and Relationships**:
   ```cypher
   MATCH (n)
   DETACH DELETE n
   ```

## Additional Commands and Insights
- **Retrieve Element IDs**:
   ```cypher
   MATCH (w:Work {title: "My Paper"})
   RETURN elementId(w)
   ```
   Use `elementId()` when you need unique IDs for nodes or relationships, particularly in complex operations.
- **Command History**:
   ```cypher
   :history
   ```
- **View Available Procedures**:
   ```cypher
   SHOW PROCEDURES
   ```

### Shortest Path Query
- **Find Connections Between Works**:
   ```cypher
   MATCH p = SHORTEST 1 (a:Author)-[:AUTHORED]->(w1:Work)-[*]-(w2:Work) 
   WHERE a.display_name CONTAINS 'Koyo' 
   AND w1.title CONTAINS 'Liver segmentation' 
   AND w2.title = 'Attention Is All You Need' 
   RETURN p
   ```
   If the database is set up using the project’s script, this query reveals how your paper connects to *"Attention Is All You Need"*. Below is a visualization of the resulting graph:

   ![Graph showing the shortest path between works](https://github.com/koyonkym/paper-chain-explorer/blob/main/docs/images/cypher-shortest-path-graph.png)