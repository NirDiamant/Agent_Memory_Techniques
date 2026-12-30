# Persistent Graph Memory (HydraDB)

<p align="center">
  <a href="https://colab.research.google.com/github/NirDiamant/Agent_Memory_Techniques/blob/main/all_techniques/31_persistent_graph_memory_hydradb/persistent_graph_memory_hydradb.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>
</p>

## 📖 At a Glance

| Difficulty | Time | Prerequisites |
|------------|------|---------------|
| Intermediate | ~40 min | Python 3.10+, `ANTHROPIC_API_KEY`, a local HydraDB node (Docker), technique 08 recommended first |

This technique is for developers who want knowledge-graph memory in a graph database they can query with Cypher.

## TL;DR

- **What it is:** **Persistent Graph Memory (HydraDB)** stores subject-predicate-object triples in a HydraDB graph and reads a 1-2 hop neighborhood with Cypher.
- **When you need it:** Relationship questions must still work after the process exits, and you want to inspect the graph yourself.
- **The trade-off:** You run a database. HydraDB 0.5.0 has no vector search, no fulltext search, and no Bolt transactions.
- **Closest alternative in this repo:** 08 keeps the same triples in NetworkX and a JSON file. 24 reaches Neo4j through Graphiti, which hides Cypher and adds hybrid search.

## Description

Think of an org chart on a whiteboard in a meeting room. The drawing stays after everyone leaves. The next session traces the lines. It does not rebuild the chart from a photograph.

Technique 08 ends by saving that photograph as a JSON edge list. This notebook leaves the chart in a graph database. A new Python process opens a new Bolt session. It reloads integer ids from the server and asks Cypher for the neighborhood.

A knowledge graph here is still a directed graph of entities and relationships. Nodes are people, teams, and projects. Each relationship is a triple: (subject, predicate, object). The predicate is a property on one relationship type, `REL`, because this database allows one relationship type per hop.

The analogy breaks down in two places. Whiteboard lines have no direction. These edges do. A whiteboard also does not force you to number every card. HydraDB node ids are integers you choose.

**Keywords:** agent memory, LLM agent, knowledge graph memory, triple extraction, Cypher, HydraDB, Bolt, multi-hop reasoning

## Key Concepts

- **Triple (subject-predicate-object):** One directed relationship. `(Priya, reports_to, Carlos)` is an edge from Priya to Carlos.
- **Integer node id:** HydraDB does not mint ids. You pass a non-negative integer, and `id` is the upsert key. The client maps a name such as `Priya` to that integer.
- **One relationship type:** A hop must name exactly one type, and the type is directed. This notebook uses `REL` for every edge and stores the predicate in a property. That keeps a 2-hop pattern legal.
- **Cypher neighborhood:** Cypher is the query language. A 1-2 hop query returns the entities near the names in the latest message. Only that subgraph goes into the prompt.
- **Cross-session reload:** The server keeps the nodes. The next process runs `MATCH` and rebuilds the name-to-id map. There is no JSON file in that path.

## Architecture

<p align="center">
  <img src="../../images/diagrams/31_persistent_graph_memory_hydradb.svg" alt="Persistent Graph Memory architecture diagram" width="720"/>
</p>

<details><summary>Mermaid source</summary>

```mermaid
flowchart LR
    subgraph Turn["Each Conversation Turn"]
        A["User message"] --> B["Triple Extractor\n(Claude tool-use)"]
        B --> C["Extracted triples\n(S, P, O)"]
        C --> D["Map names to\ninteger ids"]
    end

    subgraph Graph["HydraDB (Bolt)"]
        D --> E[("Entity nodes\nREL edges\npredicate property")]
    end

    subgraph Response["Response Generation"]
        A --> F["Find mentioned\nentities"]
        E --> F
        F --> G["Cypher neighborhood\n(1-2 hops, both ways)"]
        G --> H["Build prompt:\nsystem + graph context\n+ recent messages"]
        H --> I["LLM\n(Claude)"]
        I --> J["Response"]
    end

    subgraph Persist["Next process"]
        E --> K["Server keeps\nthe graph"]
        K --> L["New driver\nreloads ids"]
        L --> E
    end

    style E fill:#4f46e5,color:#fff
    style I fill:#059669,color:#fff
    style B fill:#d97706,color:#fff
```

</details>

---

## How It Works

1. You send a message. Claude answers from the recent buffer plus a small subgraph.
2. A second Claude call extracts triples with the `store_triples` tool.
3. The client assigns an integer id to each new name. It upserts `:Entity` nodes, then upserts `REL` edges whose `predicate` property holds the relationship.
4. On the next question, the client finds mentioned names and walks one or two hops in both directions.
5. Those triples are written into the system prompt as text.
6. A later process constructs a new driver and a new store. `MATCH (n:Entity)` rebuilds the map from the server.

## When to Use

- The agent must answer multi-hop questions after a process restart.
- You want to read the memory yourself with Cypher.
- Technique 08's JSON file is too weak a store, and you do not need vector search.
- A local HydraDB node is acceptable extra infrastructure.

## Limitations

- Triple extraction is noisy. Predicate names drift (`manages` vs. `is_manager_of`) unless you normalize them.
- HydraDB 0.5.0 has no vector index and no fulltext index. Fuzzy recall stays in other techniques.
- Node ids are non-negative integers. There is no automatic id.
- Each hop is directed and names one relationship type. An undirected or typeless pattern is rejected.
- There is no `max()` aggregate, so the client computes the next id from the ids it collected.
- Bolt `BEGIN`, `COMMIT`, and `ROLLBACK` are rejected. Each statement auto-commits. Writes are idempotent `MERGE` calls instead of a transaction.
- A variable-length relationship cannot be bound, so the notebook cannot `RETURN` the predicate along `[:REL*1..2]`. It loads 1-hop edges and walks them in the client.
- On the 0.5.0 server, an `UNWIND` relationship `MERGE` must include `id: row.<field>`. `RETURN r.id` is rejected. The notebook copies that id into `edge_id`, which a read can project.

## Notebook

[**persistent_graph_memory_hydradb.ipynb**](persistent_graph_memory_hydradb.ipynb) - The 08 teaching loop with HydraDB as the store. It defines a `HydraGraphStore`, a `TripleExtractor` (Claude tool-use), and a `PersistentGraphMemory` orchestrator. A fixed-triple smoke writes, walks, and re-writes without a model. The Priya, Carlos, and Aisha conversation needs `ANTHROPIC_API_KEY`. The cross-session section opens a new driver against the same server. NetworkX only draws a subgraph that Cypher already returned.

## FAQ

### Q: What is Persistent Graph Memory?

**A:** It is knowledge-graph memory whose triples live in a graph database. The agent extracts (subject, predicate, object) triples and answers from a small neighborhood. Closing the notebook leaves the graph on the server. The next client reloads it and can run Cypher.

### Q: When should I use this instead of technique 08?

**A:** Use 08 when one Python process and a JSON file are enough. Use this notebook when a second process must see the same graph without reading that file, or when you want Cypher. The extraction loop is the same idea. The store is the part that changes.

### Q: When should I use this instead of Graphiti (technique 24)?

**A:** Use Graphiti when you want temporal edges, entity resolution, and hybrid search on Neo4j. Use this notebook to learn the graph database itself. You will see integer ids, one relationship type, and a Cypher neighborhood. HydraDB has no vector index and no fulltext index.

### Q: What fails if I point this at a different graph database?

**A:** The driver is the official Neo4j Bolt driver, and many queries look like Cypher. HydraDB 0.5.0 accepts a subset. Lone `CREATE` of a node, `RETURN *`, unbounded paths, `IN`, and explicit transactions fail. Read the dialect notes in the notebook before you reuse the queries.

### Q: Can I combine this with another memory technique?

**A:** Yes. Keep technique 02 or 05 for the recent turns, and use this graph for relationships. If you also need "find memories that mean something similar," add technique 06. This store cannot do that lookup itself.

## References

- [HydraDB](https://github.com/hydra-db/hydradb): The graph database used as the store. This notebook targets release 0.5.0.
- [Using HydraDB](https://github.com/hydra-db/hydradb/blob/v0.5.0/USING-HYDRADB.md?utm_source=nirdiamant&utm_medium=github&utm_campaign=agent_memory_techniques): Connection, Bolt, batch writes, and the dialect notes verified for this notebook.
- [OpenCypher subset](https://github.com/hydra-db/hydradb/blob/v0.5.0/cypher-compat.md?utm_source=nirdiamant&utm_medium=github&utm_campaign=agent_memory_techniques): Clauses the 0.5.0 parser accepts, including `UNWIND` and `algo.SPpaths`.
- [Neo4j Python driver](https://neo4j.com/docs/python-manual/current/?utm_source=nirdiamant&utm_medium=github&utm_campaign=agent_memory_techniques): The Bolt client. The notebook uses auto-commit `session.run`.
- Ji et al., "A Survey on Knowledge Graphs: Representation, Acquisition, and Applications," IEEE TNNLS, 2022

## Related Techniques

- [**08 Knowledge Graph Memory**](../08_knowledge_graph_memory/) - The same triple pattern in NetworkX, persisted as a JSON edge list.
- [**24 Graph Memory (Graphiti)**](../24_graph_memory_graphiti/) - A temporal knowledge graph on Neo4j, queried through Graphiti rather than hand-written Cypher.
- [**07 Entity Memory**](../07_entity_memory/) - Facts about one entity, without edges between entities.
- [**21 Cross-Session Memory**](../21_cross_session_memory/) - Session state that survives a restart. This notebook is the graph-shaped version of that idea.

---

![](https://europe-west1-amt-views-tracker.cloudfunctions.net/amt-tracker?notebook=all-techniques--31-persistent-graph-memory-hydradb--readme)
