# PageIndex — Vectorless RAG Crash Course

This repository demonstrates the concept and implementation of **Vectorless RAG** (Retrieval-Augmented Generation) using **PageIndex**. It explores how to build a reasoning-based RAG system that bypasses traditional chunking and vector databases in favor of a hierarchical tree index and LLM reasoning.

## 📖 What's in the Notebook (`PageIndex_Vectorless_RAG.ipynb`)

The notebook provides a complete, hands-on walkthrough of a Vectorless RAG pipeline, covering:

1. **Setup & Initialization:** Installing the `pageindex` SDK, configuring API keys, and initializing the PageIndex and Groq clients.
2. **Document Upload & Tree Indexing:** Uploading a PDF (e.g., `data-science-roadmap.pdf`) to create a hierarchical **tree index** based on the document's natural structure (chapters, sections, sub-sections) instead of arbitrary token chunks.
3. **Tree Inspection:** Exploring the generated tree structure, including node IDs, section titles, page numbers, and summaries.
4. **LLM Tree Search:** Simulating human-like reasoning over a Table of Contents. An LLM receives the compressed tree and the query, determining which specific `node_ids` are most likely to contain the answer.
5. **End-to-End Pipeline:** 
   - **Search:** Find relevant nodes.
   - **Retrieve:** Fetch context from those nodes.
   - **Generate:** Use the LLM to generate an accurate answer that cites specific section titles and page numbers.
6. **Expert-Guided Retrieval:** Injecting domain-specific routing rules directly into the prompt (e.g., "If query about financial risks -> check MD&A") to guide the LLM's retrieval process, all without the need for model fine-tuning.
7. **Chat API Integration:** Utilizing PageIndex's built-in chat capabilities for rapid, zero-setup conversational interfaces with documents.
8. **Local / Self-Hosted Execution:** Cloning the open-source `VectifyAI/PageIndex` repository to build the tree and run the pipeline locally for data privacy and custom modifications. 
9. **Vector RAG vs. PageIndex Breakdown:** A side-by-side conceptual comparison, highlighting the conceptual and performance differences.

---

## 🚀 Potential Use Cases for Vectorless RAG

Vectorless RAG shines where traditional vector search falls short—specifically involving queries over highly structured, long-form professional documents. 

* **Financial Analysis:** Querying 10-K reports, annual filings, or prospectuses. (e.g., extracting EBITDA risks from specific MD&A sections or footnotes).
* **Legal & Contract Review:** Navigating lengthy legal contracts or regulatory compliance documents where exact clauses, sections, and context boundaries are crucial.
* **Manual & Technical Documentation:** Extracting procedural steps or troubleshooting guides from large technical manuals by referencing actual chapters rather than fragmented semantic chunks.
* **Academic & Research Papers:** Querying across methodologies, abstracts, and complex paper structures with high accuracy and explainability.
* **Dynamic Expert Systems:** Creating domain-specific assistants on the fly by injecting "Expert Rules" into the LLM logic, instantly adapting the retrieval behavior without relying on expensive embedding fine-tuning.

---

## ⚠️ Limitations of Vectorless RAG

While powerful, the Vectorless RAG paradigm has some trade-offs to consider:

1. **Retrieval Latency:** Traditional vector retrieval (ANN search) takes milliseconds. Vectorless RAG uses an LLM to reason over a tree structure during the retrieval stage, which introduces latency dependent on the LLM's generation speed.
2. **Retrieval Costs:** Making an LLM request to figure out *where* to look incurs API costs that don't exist in traditional, pure-vector lookups.
3. **Dependence on Document Structure:** PageIndex relies on extracting a coherent Table of Contents and hierarchical structure. If a PDF is poorly formatted, scanned without OCR, or lacks natural division (e.g., an unstructured blob of text), building an accurate tree index becomes difficult.
4. **Scale of Corpus:** Vector databases are built to scale across millions of documents seamlessly. Running an LLM reasoning pass is highly optimized for retrieving *within* long documents, but not necessarily for filtering across a massive, enterprise-wide disparate corpus. It often works best when used in conjunction with a document-level filter first.
5. **Context Window Limits:** While tree compression mitigates this, passing a very detailed, massive document tree layout into the prompt for reasoning can consume a significant portion of an LLM's context window.

---

## 🛠️ Tech Stack & Dependencies
* Python
* `pageindex` SDK
* `groq` (For LLM reasoning and generation)
* Open-Source fallback using `VectifyAI/PageIndex` (requires Local setups, `PyMuPDF`, `LiteLLM`, etc.)
