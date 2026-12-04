# NexaRAG PostgreSQL runtime

This public repository publishes the Windows x64 PostgreSQL runtime used by NexaRAG. It contains no NexaRAG application source or user data.

GitHub Actions downloads the official EDB PostgreSQL binaries, builds pgvector from upstream source, verifies that PostgreSQL initializes and `CREATE EXTENSION vector` succeeds, then publishes a ZIP and SHA-256 checksum as the `nexarag-postgres-windows` release.

The private NexaRAG repository downloads that public release on first launch. Runtime binaries and database files are not committed here.
