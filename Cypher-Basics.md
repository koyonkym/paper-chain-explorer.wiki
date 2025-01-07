# Cypher Basics
Cypher is Neo4j's query language for interacting with graph data.

## Common Commands
- **Create Nodes**:
   ```cypher
   CREATE (w:Work {title: "My Paper"})
   ```
- **Create Relationships**:
   ```cypher
   MATCH (a:Author {name: "John"}), (w:Work {title: "My Paper"})
   CREATE (a)-[:AUTHORED]->(w)
   ```
- **Query Paths**:
   ```cypher
   MATCH p = (a:Author)-[:AUTHORED*]->(w:Work)
   WHERE a.name = "John" AND w.title = "My Paper"
   RETURN p
   ```