# Floo Postgres Memory

<p align="center">
  <a href="https://colab.research.google.com/github/NirDiamant/Agent_Memory_Techniques/blob/main/all_techniques/31_floo_postgres_memory/floo_postgres_memory.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>
</p>

## Description

Think of a notebook you keep on a shelf at home. It works until you move house and lose it. A hosted database is that notebook in a library. It stays in one place, and every session can reach it. The analogy breaks down in one place: the library copy also answers questions, because the database can search by meaning.

This technique takes the vector store pattern from technique 06 and moves the store into Postgres. Floo provides that Postgres database as a managed service. Floo is a platform where agents build and run production web apps, with hosting, Postgres, auth, scheduled jobs, and storage. You connect to its Postgres with one connection string. The pgvector extension (a Postgres add-on for vector search) stores an embedding next to each memory and ranks rows by distance.

The notebook stores two kinds of memory in one table. Episodic memory records what happened in one interaction. Semantic memory stores a short fact on its own. Both carry a user ID, so one user's memories stay apart from another user's.

**Keywords:** agent memory, LLM agent, Floo, Postgres, pgvector, vector store memory, episodic memory, semantic memory, managed database

## Key Concepts

- **Embedding:** A list of numbers that captures what a piece of text means. Similar text gives similar lists.
- **pgvector:** A Postgres extension. It adds a `vector` column type and distance search to a normal table.
- **Managed Postgres:** A Postgres server that a provider installs, patches, and backs up. Floo provides this database for apps that run on Floo.
- **Connection string:** One URL that carries the host, database name, user, and password. The notebook reads it from `FLOO_DATABASE_URL`.
- **Cosine distance:** A measure of how far apart two vectors point. Smaller distance means closer meaning.
- **User-scoped memory:** Rows carry a `user_id`. Every search filters on it.

## Architecture

```mermaid
flowchart LR
    A["Conversation turn"] --> B["Embedding model"]
    B --> C["FlooPostgresMemory.add()"]
    C --> D[("Floo Postgres + pgvector<br/>agent_memories table")]
    E["New user query"] --> B
    B --> F["search(): cosine distance"]
    D --> F
    F --> G["Top-K memories for the prompt"]
```

## How It Works

1. You create an app on Floo and add a Postgres database. You copy its connection string into `FLOO_DATABASE_URL`.
2. The notebook connects and runs `CREATE EXTENSION IF NOT EXISTS vector`.
3. It creates one table, `agent_memories`, with columns for user ID, kind, content, embedding, and creation time.
4. `add()` embeds the text and inserts one row.
5. `search()` embeds the query. Postgres orders rows by cosine distance and returns the nearest ones for that user.
6. The agent puts those rows in its prompt and answers with memory from earlier sessions.

## When to Use

- Your agent must keep memory after the process restarts.
- More than one process or user shares the same memory store.
- Your app already uses Postgres, and you want vectors in the same database as your other data.
- You run the agent on Floo and want its database on the same platform.

## Limitations

- You need a Floo account and a database connection string. The notebook cannot run offline.
- Each add and search waits on a network call to the database and to the embedding model.
- Embedding quality sets retrieval quality, as in technique 06.
- This notebook does not cover backups, access rules, or deletion requests. Technique 30 covers those production topics.

## Notebook

[**floo_postgres_memory.ipynb**](floo_postgres_memory.ipynb): Full implementation of a `FlooPostgresMemory` class on Floo managed Postgres with pgvector. It creates the table, stores episodic and semantic memories, searches by meaning, and checks that a second user sees no rows.

## References

- [Floo](https://getfloo.com/?utm_source=nirdiamant&utm_medium=github&utm_campaign=agent_memory_techniques)
- [pgvector](https://github.com/pgvector/pgvector)
- [psycopg documentation](https://www.psycopg.org/psycopg3/docs/)

## Related Techniques

- [**06 Vector Store Memory**](../06_vector_store_memory/) - The same pattern on in-memory ChromaDB. Start there if you have not used vector search before.
- [**09 Episodic Memory**](../09_episodic_memory/) - How to structure records of past interactions.
- [**10 Semantic Memory**](../10_semantic_memory/) - How to store facts apart from the episodes they came from.
- [**21 Cross-Session Memory**](../21_cross_session_memory/) - Patterns for memory that survives across sessions.
- [**30 Production Memory Patterns**](../30_production_memory_patterns/) - Backups, deletion, and observability for a store like this one.

---

![](https://europe-west1-amt-views-tracker.cloudfunctions.net/amt-tracker?notebook=all-techniques--31-floo-postgres-memory--readme)
