# Pinecone Knowledge Base Injecter

A polished n8n workflow that ingests company documents (PDF/text), splits them into chunks, generates embeddings with Mistral Cloud, and stores vectors in Pinecone for Retrieval-Augmented Generation (RAG) systems.

Why use this
- Quick import into n8n to create a searchable knowledge base from documents.
- Uses Mistral Cloud embeddings and Pinecone vector DB with sensible defaults.
- Designed for easy configuration: index, namespace, chunking, and batching are adjustable.

Quick facts
- Default Pinecone index: `customer-success-kb`
- Default Pinecone namespace: `devtasoft-kb`
- Default chunk size: 500 chars (overlap 50)
- Default embedding batch size: 100

Repository files
| File | Type | Purpose |
|---|---:|---|
| Pinecone Knowledge Base Ingestion.json | n8n workflow (JSON) | Importable workflow. Contains nodes for loading, splitting, embedding, and inserting vectors into Pinecone. |
| Pinecone Knowledge Base Ingestion.png | image | Visual diagram / screenshot of the workflow for quick reference. |
| README.md | markdown | This file — usage, configuration, and notes. |

Workflow node summary
| Node name | n8n node type | Purpose / defaults |
|---|---:|---|
| Run Ingestion | manualTrigger | Manual start point in n8n. |
| DevtaSoft Document Text | code | Optional code node that contains embedded document text in the workflow JSON — avoid storing private docs here. |
| PDF Loader | documentDefaultDataLoader | Loads PDF/text and attaches metadata (source/type/version). |
| Text Splitter | textSplitterRecursiveCharacterTextSplitter | Splits text into chunks. Defaults: `chunkSize=500`, `chunkOverlap=50`. |
| Embeddings Mistral Cloud | embeddingsMistralCloud | Calls Mistral Cloud to generate embeddings; requires Mistral credentials in n8n. |
| Pinecone Insert | vectorStorePinecone | Batches and inserts embeddings to Pinecone. Defaults: `embeddingBatchSize=100`, `clearNamespace=true`, `pineconeIndex=customer-success-kb`, `pineconeNamespace=devtasoft-kb`. |
| Ingestion Complete | set | Emits ingestion metadata (status, timestamp, index, namespace, chunk settings). |

Quickstart — import & run
1. Run n8n (cloud or self-hosted). Example using Docker:
   - docker run -it --rm -p 5678:5678 n8nio/n8n
2. In the n8n UI: Workflows → Import → upload `Pinecone Knowledge Base Ingestion.json`.
3. Create credentials in n8n:
   - Pinecone credential: API key & environment/region.
   - Mistral Cloud credential: API key.
4. Open nodes and verify settings (index, namespace, chunking, batch size).
5. Trigger the workflow in the UI using the Run Ingestion node.

Configuration & important settings
- Pinecone
  - Index: configure in the Pinecone Insert node (default `customer-success-kb`).
  - Namespace: configure in Pinecone Insert (default `devtasoft-kb`).
  - clearNamespace: when true, it deletes the namespace before inserting — destructive.
- Chunking
  - chunkSize: default 500 characters.
  - chunkOverlap: default 50 characters.
- Embeddings
  - embeddingBatchSize: default 100 — tune for rate limits and reliability.

Security & best practices
- Never embed full private documents inside code nodes. Replace the code node with a secure loader (S3 / Drive / SharePoint).
- Use least-privilege API keys and rotate them regularly.
- Test with a small dataset first. Start with clearNamespace=false until you validate behavior.
- Monitor rate limits for Mistral and Pinecone; implement retries/backoff for production runs.

Troubleshooting
- Embeddings fail: check Mistral keys, network access, and chunk contents.
- Pinecone inserts fail: check key, index existence, region/env mismatches, and quotas.
- Timeouts / long runs: reduce batch size and chunk size or process fewer documents per run.

Ideas for improvement
- Replace embedded document text with secure file loaders (S3, Google Drive).
- Add incremental/update logic to upsert changed documents only.
- Add monitoring and alerting (email/Slack) for failures and a retry strategy.
- Provide a small example dataset and automated test run workflow.

Contributing & license
- No LICENSE file found — consider adding an explicit license (MIT, Apache-2.0, etc.) to accept contributions.
- To contribute: open an issue or submit a PR with workflow improvements, documentation, or tests.

Contact / maintainers
- Repo owner: asadxagentic-ai
