## Document Loading

Document loading is the first step in a Retrieval-Augmented Generation (RAG) pipeline, where raw files, web pages, or database records are parsed into a standardized document structure (page_content plus metadata) before chunking and embedding

In a Retrieval-Augmented Generation (RAG) pipeline, a document loader is the first step that pulls raw data from external sources—like PDFs, web pages, CSVs, Notion workspaces, or databases—and converts it into a standard document format that the rest of the pipeline can process.


## TYPES OF SEARCHING

Types of searching in RAG
1. Keyword search (BM25)

Finds information based on matching words.

Example: Student searches "mitochondria".

It looks for documents containing that term.

Good for exact medical terms, drug names and abbreviations.

2. Vector search (Semantic search)

Finds information based on meaning rather than exact words.

Example:
- Question: "What makes the heart pump blood?"
- Document: "The cardiac cycle describes the events of one heartbeat."
It can recognise that the two are related even though the words differ.

Uses embeddings and similarity calculations.

3. Hybrid search

Combines keyword search and vector search.

This is a strong candidate for PRION because medical questions contain both exact terminology and natural-language explanations.

Combines the strengths of BM25 and semantic search.

4. Metadata filtering

Searches only within selected document attributes.

Example: Search for "heart function" only in the Anatomy textbook or Cardiovascular chapter.

Useful for filtering by book, chapter, subject and page.

5. Multi-query search

Converts one question into multiple related search queries.

Example: "Explain hypertension" could generate searches for:
- Definition of hypertension
- Causes of hypertension
- Mechanism of hypertension
Useful when one question has multiple aspects.

6. Query rewriting

Improves or clarifies a student's original question before searching.

Example: "What happens when heart muscle dies?" could be rewritten as "What is myocardial infarction and how does it affect cardiac muscle?"

7. HyDE (Hypothetical Document Embeddings)

The system generates a hypothetical answer or passage, embeds it, and searches for similar real documents.

Advanced technique; test carefully because the hypothetical passage may be incorrect.

8. Reranking

First retrieve several possible matches, then use another model to reorder them by relevance.

Example: Retrieve 20 passages, rerank them and send the best 5 to the LLM.