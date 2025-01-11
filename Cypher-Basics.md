**English** | [日本語](#cypher-の基礎)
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

<br>
<br>
<br>

[English](#cypher-basics) | **日本語**
# Cypher の基礎
Cypher は Neo4j のクエリ言語であり、グラフデータを操作するために使用されます。

## 基本概念と構文
- **ノードには `()`、リレーションシップには `[]` を使用**: 構文はグラフの構成要素を視覚的に表現しており、`()` はノードを、`[]` はリレーションシップを表します。

## 一般的なコマンド
### 作成操作
- **ノードの作成**:
   ```cypher
   CREATE (w:Work {title: "My Paper"})
   ```
   ```cypher
   CREATE (a:Author {name: "John"})
   ```
- **リレーションシップの作成**:
   ```cypher
   MATCH (a:Author {name: "John"}), (w:Work {title: "My Paper"})
   CREATE (a)-[:AUTHORED]->(w)
   ```

### クエリ操作
- **ノードのクエリ**:
   ```cypher
   MATCH (w:Work {title: "My Paper"})
   RETURN w
   ```
   ```cypher
   MATCH (a:Author {name: "John"})
   RETURN a
   ```
- **パスのクエリ**:
   ```cypher
   MATCH p = (a:Author)-[:AUTHORED*]->(w:Work)
   WHERE a.name = "John" AND w.title = "My Paper"
   RETURN p
   ```
   上記のクエリの結果は以下の図のようになります:

   ![Author John と Work My Paper の関係を示すグラフ](https://github.com/koyonkym/paper-chain-explorer/blob/main/docs/images/cypher-author-work-graph.png)

### 削除操作
- **パスの削除**:
   ```cypher
   MATCH p = (a:Author {name: "John"})-[:AUTHORED]->(w:Work {title: "My Paper"})
   DELETE p
   ```
- **すべてのノードとリレーションシップの削除**:
   ```cypher
   MATCH (n)
   DETACH DELETE n
   ```

## 追加のコマンドと洞察
- **要素IDの取得**:
   ```cypher
   MATCH (w:Work {title: "My Paper"})
   RETURN elementId(w)
   ```
   `elementId()`は、特に複雑な操作でノードやリレーションシップの一意のIDが必要な場合に使用します。
- **コマンド履歴の表示**:
   ```cypher
   :history
   ```
- **利用可能なプロシージャの表示**:
   ```cypher
   SHOW PROCEDURES
   ```

### 最短経路クエリ
- **Work間の接続を見つける**:
   ```cypher
   MATCH p = SHORTEST 1 (a:Author)-[:AUTHORED]->(w1:Work)-[*]-(w2:Work) 
   WHERE a.display_name CONTAINS 'Koyo' 
   AND w1.title CONTAINS 'Liver segmentation' 
   AND w2.title = 'Attention Is All You Need' 
   RETURN p
   ```
   プロジェクトのセットアップスクリプトを使用してデータベースをセットアップした場合、このクエリはあなたの論文が*"Attention Is All You Need"*にどのように接続されているかを明らかにします。以下はその結果のグラフの可視化です:

   ![Work 間の最短経路を示すグラフ](https://github.com/koyonkym/paper-chain-explorer/blob/main/docs/images/cypher-shortest-path-graph.png)