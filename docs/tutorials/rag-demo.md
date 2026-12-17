# Build a RAG in one Python script

In this tutorial you build a small but complete
[Retrieval-Augmented Generation (RAG)](../agent101/rag.md) system: you ask a
question about your own PDFs, and a local Large Language Model (LLM) answers it, citing the pages it
used. Everything runs on your own machine.

We will build it step by step in one file, `my_rag.py`. After each step you can run the
file and check the output, so you know that the step works before you go on.
Each step is one box of this diagram:

![The RAG pipeline: indexing (done once) and querying (for every question)](../agent101/figures/rag-pipeline.png)

We skip the optional re-ranking step. These are the tools we use for each of the other boxes:

| Part of the pipeline | Tool |
|---|---|
| Extraction and cleaning | [pymupdf4llm](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/) turns PDFs into Markdown text |
| Embedding | [`nomic-embed-text`](https://ollama.com/library/nomic-embed-text), run by [Ollama](https://ollama.com) |
| Index (vector database) | [FAISS](https://faiss.ai/), a library for fast vector search |
| LLM | [`gemma4:e4b`](https://ollama.com/library/gemma4), run by Ollama |

We write the code ourselves with these packages, without a framework such as
LangChain. A framework would make the script shorter, but it would hide the
parts that this tutorial wants to show you.

## Requirements

- [Ollama](https://ollama.com/download), installed and running. This tutorial
  assumes that Ollama runs on your own machine at its default address,
  `localhost:11434`.
- The two LLM models (see below).
- [`uv`](https://docs.astral.sh/uv/), to run Python scripts with their
  dependencies.

Download the two models once, in a terminal:

```bash
ollama pull gemma4:e4b                # the generative LLM, about 10 GB
ollama pull nomic-embed-text:latest   # the embedding model, about 300 MB
ollama list                           # both models must be in this list
```

## Set up the project

Make a folder for the project, with a `data` folder for the PDFs. Here we include as a test two
open-access papers about RAG from the [ACL Anthology](https://aclanthology.org/):

```bash
mkdir my-rag && cd my-rag
mkdir data
curl -L -o data/liu2024-lost-in-the-middle.pdf https://aclanthology.org/2024.tacl-1.9.pdf
curl -L -o data/es2024-ragas.pdf https://aclanthology.org/2024.eacl-demo.16.pdf
```

Later you can use your own PDFs instead, just put them in `data/`.

Next, we create our main script and add its dependencies:

```bash
uv init --script my_rag.py
uv add --script my_rag.py faiss-cpu numpy ollama pymupdf4llm
```

In this case all we have done so far is: `uv` wrote the dependencies in a comment block at the top of `my_rag.py`
(see [running scripts with uv](https://docs.astral.sh/uv/guides/scripts/)).
Make sure to keep this block. You can run the script now to test it (it only prints a message). After that, you can delete the rest of the file: we will write it step by step.

!!! tip "How to follow the steps"

    Each step adds code to `my_rag.py` and gives a new `main()` function.
    Replace the old `main()` with the new one, keep everything else, and run
    
    `uv run my_rag.py`.

    Note that the command DOES NOT have the word `python` in it, this way `uv` will respect the dependencies in the script's comments.

    For each step we add `print()` calls in `main()` as checks to show that the step works.




## Step 1: Extract and clean the text

The first step reads the PDFs. `pymupdf4llm` gives the text of each page as
Markdown, so headings and lists keep their structure. With `header=False` and
`footer=False` it also leaves out running headers, footers and page numbers,
which are noise for our search.

Each page becomes a `Chunk`: the text, plus the file name and page number. We
keep this *metadata* all the way through the pipeline, so that the final answer
can say where its information comes from.

```python
import re
from dataclasses import dataclass
from pathlib import Path

import pymupdf4llm

PDF_DIR = Path("data")


@dataclass
class Chunk:
    """A piece of text plus the metadata we need to cite it."""

    text: str
    source: str  # PDF file name
    page: int  # page number, starting at 1


def clean(text: str) -> str:
    """Collapse runs of spaces and blank lines left over from extraction."""
    text = re.sub(r"[ \t]+", " ", text)
    return re.sub(r"\n{3,}", "\n\n", text).strip()


def extract_pages(pdf_path: Path) -> list[Chunk]:
    """Read a PDF as Markdown, one Chunk per page, without headers and footers."""
    pages = pymupdf4llm.to_markdown(
        pdf_path, page_chunks=True, header=False, footer=False
    )
    return [
        Chunk(clean(p["text"]), pdf_path.name, p["metadata"]["page_number"])
        for p in pages
    ]


def main():
    pdfs = sorted(PDF_DIR.glob("*.pdf"))
    pages = [page for pdf in pdfs for page in extract_pages(pdf)]
    print(f"\n{len(pdfs)} PDFs, {len(pages)} pages")
    print("\nFirst Chunk Properties:", pages[0].source, "page", pages[0].page)
    print("\nFirst 600 chars in Chunk Text:\n", pages[0].text[:600])


if __name__ == "__main__":
    main()
```

Run `uv run my_rag.py`. You see the start of the first page:

```text
2 PDFs, 26 pages

 First Chunk Properties: es2024-ragas.pdf page 1

 First Chunk Text:
 # **RAGAS: Automated Evaluation of Retrieval Augmented Generation** 

**Shahul Es**<sup>_†_</sup> **, Jithin James**<sup>_†_</sup> **, Luis Espinosa-Anke**<sup>_∗♢_</sup> **, Steven Schockaert**<sup>_∗_</sup> 

> _†_ Exploding Gradients 

> _∗_ CardiffNLP, Cardiff University, United Kingdom 

> _♢_ AMPLYFI, United Kingdom 

{shahules786,jamesjithin97}@gmail.com 

{espinosa-ankel,schockaerts1}@cardiff.ac.uk 

## **Abstract** 

We introduce RAGAS<sup>1</sup> ( **R** etrieval **A** ugmented **G** eneration **As** sessment), a framework for reference-free evaluation of Retrieval Augmented Generati
```

!!! note "Warning: RapidOCR is missing"

    `pymupdf4llm` prints this warning. You can ignore it: RapidOCR reads
    *scanned* PDFs, and our PDFs contain real text.

## Step 2: Split the pages into chunks

A full page is too long for fine-grained search, so we further cut each page into **chunks** of 1,000 characters. We also make the consecutive chunks **overlap** by 200 characters, so if an
idea gets cut-off at the edge of one chunk it appears complete in the next one.

Add the two settings below `PDF_DIR` in your script, and the `split_into_chunks()` function above `main()`:

```python
CHUNK_SIZE = 1000  # characters per chunk
CHUNK_OVERLAP = 200  # characters shared by consecutive chunks
```

!!! note "Chunking Strategies and Granularity"

    There are many advanced ways to segment your text (which can take significantly more processing power as well). It turns out that this way of naively chunking the text is hard to beat in terms of quality of results, although having cleaner chunk units (for example, full sentences or paragraphs) can improve provenance tracking and user experience. 
    
    Also note that the chunk size and overlap is arbitrary and you might want to try different settings depending on your own use case. While small chunks can end up truncating crucial information, bigger chunks tend to mix more than one core idea and might introduce noise in the answers.

```python
def split_into_chunks(
    page: Chunk, size: int = CHUNK_SIZE, overlap: int = CHUNK_OVERLAP
) -> list[Chunk]:
    """Cut a page into overlapping windows of `size` characters."""
    step = size - overlap
    starts = range(0, max(len(page.text) - overlap, 1), step)
    return [Chunk(page.text[i : i + size], page.source, page.page) for i in starts]
```

Each chunk keeps the file name and page number of its page as metadata. Now update the `main()` function:

```python
def main():
    pdfs = sorted(PDF_DIR.glob("*.pdf"))
    pages = [page for pdf in pdfs for page in extract_pages(pdf)]
    chunks = [chunk for page in pages if page.text for chunk in split_into_chunks(page)]
    print(f"{len(pages)} pages -> {len(chunks)} chunks")
    print(chunks[0])
    # See how two consecutive chunks have some overlap
    print("\n",chunks[1])
```

Note that the last sentence of chunk 0 is "However, evaluating RAG architectures is challenging..." but it is truncated; whereas it also appears in chunk 1 (almost at the beginning) and this time you can read the whole sentence:

```text
26 pages -> 124 chunks
Chunk(text='# **RAGAS: Automated Evaluation of Retrieval Augmented Generation** \n\n**Shahul Es**<sup>_†_</sup> **, Jithin James**<sup>_†_</sup> **, Luis Espinosa-Anke**<sup>_∗♢_</sup> **, Steven Schockaert**<sup>_∗_</sup> \n\n> _†_ Exploding Gradients \n\n> _∗_ CardiffNLP, Cardiff University, United Kingdom \n\n> _♢_ AMPLYFI, United Kingdom \n\n{shahules786,jamesjithin97}@gmail.com \n\n{espinosa-ankel,schockaerts1}@cardiff.ac.uk \n\n## **Abstract** \n\nWe introduce RAGAS<sup>1</sup> ( **R** etrieval **A** ugmented **G** eneration **As** sessment), a framework for reference-free evaluation of Retrieval Augmented Generation (RAG) pipelines. RAG systems are composed of a retrieval module and an LLM based generation module. They provide LLMs with knowledge from a reference corpus, which can help to keep LLM based systems up-to-date and can reduce the risk of hallucinations, among others. However, evaluating RAG architectures is challenging because there are several dimensions to consider: the ability of the retrieva', source='es2024-ragas.pdf', page=1)

 Chunk(text='s up-to-date and can reduce the risk of hallucinations, among others. However, evaluating RAG architectures is challenging because there are several dimensions to consider: the ability of the retrieval system to identify relevant and focused context passages, the ability of the LLM to exploit such passages in a faithful way, and the quality of the generation itself. With RAGAS, we put forward a suite of metrics which can be used to evaluate these different dimensions _without having to rely on ground truth human annotations_ . We posit that such a framework can crucially contribute to faster evaluation cycles of RAG architectures, which is especially important given the fast adoption of LLMs. \n\n## **1 Introduction** \n\nLanguage Models (LMs) capture a vast amount of knowledge about the world, which allows them to answer questions without accessing any external sources. This idea of LMs as repositories of knowledge emerged shortly after the introduction of BERT (Devlin et al., 2019) and b', source='es2024-ragas.pdf', page=1)
```

## Step 3: Turn the chunks into vectors

An **embedding model** turns a text into a vector: a list of numbers that
represents its meaning. Texts with similar meanings get vectors that are close
together.

`nomic-embed-text` needs one extra detail: a **task prefix** in front of every
text. Documents get `search_document: ` and questions get `search_query: `.
With the prefix, the model knows if a text is a passage to be found or a
question that looks for passages, and it embeds the two types slightly
differently, which makes the search better. The
[model card](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) says that
the prefix is required. Ollama does not add it for you, so it is easy to
forget, and without it the search quietly gets worse.

We also make every vector one unit long (we *normalize* it). For vectors of
length 1, the inner product of two vectors is equal to their
[cosine similarity](https://github.com/facebookresearch/faiss/wiki/MetricType-and-distances),
the usual measure of how similar two embeddings are.

Add the imports and the setting, and the new class below the `Chunk` class:

```python
import faiss
import numpy as np
import ollama
```

```python
EMBED_MODEL = "nomic-embed-text:latest"
```

```python
class Embedder:
    """Turns text into unit-length vectors with an Ollama embedding model."""

    def __init__(self, model: str = EMBED_MODEL) -> None:
        self.model = model

    def embed_documents(self, texts: list[str]) -> np.ndarray:
        return self._embed([f"search_document: {t}" for t in texts])

    def embed_query(self, text: str) -> np.ndarray:
        return self._embed([f"search_query: {text}"])

    def _embed(self, texts: list[str]) -> np.ndarray:
        response = ollama.embed(model=self.model, input=texts)
        vectors = np.array(response.embeddings, dtype="float32")
        faiss.normalize_L2(vectors)  # unit length: inner product = cosine
        return vectors
```

Embedding takes time for every chunk, and on a computer without a GPU this
adds up quickly. For this check, five chunks are enough:

```python
def main():
    pdfs = sorted(PDF_DIR.glob("*.pdf"))
    pages = [page for pdf in pdfs for page in extract_pages(pdf)]
    chunks = [chunk for page in pages if page.text for chunk in split_into_chunks(page)]

    embedder = Embedder()
    vectors = embedder.embed_documents([c.text for c in chunks[:5]])  # 5 is enough for a test
    print(vectors.shape)  # (number of chunks, numbers per vector)
    print(np.linalg.norm(vectors, axis=1))  # the length of each vector
    print(vectors[0][:5])  # the first 5 numbers of the first vector
```

```text
(5, 768)
[1.        1.        1.        1.0000001 1.       ]
[ 0.0063183   0.06298143 -0.18452826 -0.13224798  0.03666521]
```

Each chunk is now represented by 768 numbers, and every vector has length 1, hence the shape (5,768). The vector values are not human-interpretable.

## Step 4: Build the index once, then load it

Now we embed all chunks and store the vectors in an in-memory **FAISS index**. We use
`IndexFlatIP`: it compares the question with *every* vector, by inner product
(which is cosine similarity for our normalized vectors). This exact search is fast enough
for thousands of chunks. Production vector databases for millions of chunks use different techniques to
*approximate* search, but the principle is the same.

The index must also remember which chunk each vector belongs to, so we keep a
list of chunks next to it.

Indexing is the "done once" part of the diagram, so we **save** the index in a
`.rag_cache` folder. The next runs will load it from there and skip steps 1 to 3.

Add `import json`, add the `asdict` to the `dataclasses` import.
Add the new class below the `Embedder` class, and the setting and function above `main()`:

```python
import json
from dataclasses import asdict, dataclass
```

```python
CACHE_DIR = Path(".rag_cache")
```

```python
class VectorIndex:
    """A FAISS index plus the chunks its vectors belong to."""

    def __init__(self, dim: int) -> None:
        self.index = faiss.IndexFlatIP(dim)  # exact search by inner product
        self.chunks: list[Chunk] = []

    def add(self, chunks: list[Chunk], vectors: np.ndarray) -> None:
        self.index.add(vectors)
        self.chunks.extend(chunks)

    def save(self, folder: Path) -> None:
        folder.mkdir(parents=True, exist_ok=True)
        faiss.write_index(self.index, str(folder / "index.faiss"))
        chunks = [asdict(c) for c in self.chunks]
        (folder / "chunks.json").write_text(json.dumps(chunks), encoding="utf-8")

    @classmethod
    def load(cls, folder: Path) -> "VectorIndex":
        faiss_index = faiss.read_index(str(folder / "index.faiss"))
        store = cls(faiss_index.d)
        store.index = faiss_index
        chunks = json.loads((folder / "chunks.json").read_text(encoding="utf-8"))
        store.chunks = [Chunk(**c) for c in chunks]
        return store


def load_or_build_index(embedder: Embedder) -> VectorIndex:
    """Load the saved index, or build and save it on the first run."""
    if CACHE_DIR.exists():
        return VectorIndex.load(CACHE_DIR)

    pdfs = sorted(PDF_DIR.glob("*.pdf"))
    pages = [page for pdf in pdfs for page in extract_pages(pdf)]
    chunks = [chunk for page in pages if page.text for chunk in split_into_chunks(page)]
    vectors = embedder.embed_documents([c.text for c in chunks])

    index = VectorIndex(vectors.shape[1])
    index.add(chunks, vectors)
    index.save(CACHE_DIR)
    return index
```

The code of steps 1 to 3 has been moved into `load_or_build_index()`, so the new `main()`
becomes short:

```python
def main():
    embedder = Embedder()
    index = load_or_build_index(embedder)
    print(f"{index.index.ntotal} vectors and {len(index.chunks)} chunks in the index")
```

```text
124 vectors and 124 chunks in the index
```

Run it a second time. The first run builds the index (a few seconds to a
minute, depending on your computer); the second run loads it in less than a
second. Note that this time we embedded all chunks (not only 5 like the previous text).
So we are going to be able to search across both complete papers.

!!! warning "The saved index does not update itself"

    The index is a snapshot of your PDFs. If you add PDFs or change steps 1
    to 3 (for example, the chunk size), you must delete the `.rag_cache` folder to
    build a new index from scratch.

## Step 5: Retrieve the best chunks

To search, we embed the question (with the `search_query: ` prefix) and ask
FAISS for the `TOP_K` most similar chunks. FAISS returns the positions of the
vectors and their scores; we use the positions to look up the chunks.

Add the setting at the top of the script, and add the `search` method **inside** the `VectorIndex` class. Don't forget to replace the `main()`:

```python
TOP_K = 5  # chunks given to the LLM
```

```python
    def search(self, query: np.ndarray, k: int = TOP_K) -> list[tuple[Chunk, float]]:
        scores, ids = self.index.search(query, k)
        pairs = zip(ids[0], scores[0], strict=True)
        return [(self.chunks[i], float(score)) for i, score in pairs if i >= 0]
```

```python
def main():
    embedder = Embedder()
    index = load_or_build_index(embedder)

    question = "Which metrics does RAGAS use to evaluate a RAG system?"
    for chunk, score in index.search(embedder.embed_query(question)):
        print(f"{score:.3f}  {chunk.source}, page {chunk.page}: {chunk.text[:60]!r}")
```

```text
0.821  es2024-ragas.pdf, page 7: 's shown that the predictions from RAGAS are closely aligned '
0.801  es2024-ragas.pdf, page 6: 'e require the LLM to gen- \n\nFigure 1: We compare the consist'
0.798  es2024-ragas.pdf, page 7: 'for evaluation<sup>6</sup> . \n\n<mark># import required modul'
0.792  es2024-ragas.pdf, page 1: 's up-to-date and can reduce the risk of hallucinations, amon'
0.767  es2024-ragas.pdf, page 1: 'another common evaluation task, but usually only datasets wi'
```

All five chunks come from the RAGAS paper, which is what we want. Two things
to notice:

- The scores are close together. With this model, the *ranking* of the chunks
  tells you more than the exact scores.
- Chunks start and end in the middle of a word, because we cut by character
  count. The overlap makes sure that no sentence is lost.

Try other questions here before you go on. This is the best place to see what
the retriever finds, and the answer can only be as good as these chunks.

## Step 6: Augment the prompt and generate the answer

Finally, we can give the chunks to the generative LLM. The **augmented prompt** has the original question
and the numbered chunks, plus short instructions: answer only from the
sources, cite them by number, and say "I don't know" if the answer is not
there. Small local models work best with short, clear instructions like these.

Add the settings below the other settings, and the new class below the other classes. Don't forget to replace the `main()`:

```python
LLM_MODEL = "gemma4:e4b"

PROMPT_TEMPLATE = """Answer the question using only the sources below.
Cite the sources you use by their number, for example [1].
If the sources do not contain the answer, say "I don't know".

Sources:
{sources}

Question: {question}"""
```

```python
class Generator:
    """Answers a question from retrieved chunks with an Ollama chat model."""

    def __init__(self, model: str = LLM_MODEL) -> None:
        self.model = model

    def build_prompt(self, question: str, chunks: list[Chunk]) -> str:
        sources = "\n\n".join(f"[{i}] {c.text}" for i, c in enumerate(chunks, 1))
        return PROMPT_TEMPLATE.format(sources=sources, question=question)

    def answer(self, question: str, chunks: list[Chunk]) -> str:
        prompt = self.build_prompt(question, chunks)
        response = ollama.chat(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            think=False,  # answer directly: faster, and less risk of "trying to be clever".
            options={"temperature": 0},  # stick to the sources, no creativity
        )
        return response.message.content.strip()
```

Two settings in `answer()`:

- `temperature` 0 makes the model pick the most likely words, so it stays
  close to the sources.
- `think=False` turns off Gemma 4's "thinking" mode, in which the model
  reasons before it answers. In our tests, thinking made each answer about
  five times slower, and the model became so careful that it answered "I
  don't know" to questions that the sources do answer. More reasoning is not
  always better for a small model with RAG.

```python
def main():
    embedder = Embedder()
    index = load_or_build_index(embedder)
    generator = Generator()

    question = "Which metrics does RAGAS use to evaluate a RAG system?"
    chunks = [chunk for chunk, _score in index.search(embedder.embed_query(question))]
    print(generator.build_prompt(question, chunks)[:400], "...\n")  # what the LLM sees
    print("\n----------- FINAL ANSWER -----------")
    print(generator.answer(question, chunks))
```

The output starts with the prompt that the LLM sees, then the answer:

```text
Answer the question using only the sources below.
Cite the sources you use by their number, for example [1].
If the sources do not contain the answer, say "I don't know".

Sources:
[1] s shown that the predictions from RAGAS are closely aligned with human judgments, ...

----------- FINAL ANSWER -----------
RAGAS can use metrics such as faithfulness, answer relevance, and context relevancy [3]. Additionally, the predictions from RAGAS have been shown to be closely aligned with human judgments for faithfulness and answer relevance [1].
```

In this case the final answer has two statements, the first one comes from chunk 1 and the second one from chunk 3. Because we always retrieve here the top 5 chunks, the "citations" will always be from 1 to 5 and always refer to the current retrieved chunks. If you want to look further into a generated statement you can check the metadata of the chunk to discover where in the paper it comes from. In step 5 we had printed the chunk metadata and if you look back you can see that chunk 1 comes from the paper `es2024-ragas.pdf`, `page 7`.

## Step 7: Ask questions from the command line

The last step replaces the fixed question with a `--query` option, and prints
the sources after the answer. The numbers in the answer, such as `[3]`, point
to this list. Add `import argparse` to the imports at the top of the script, and replace `main()`:

```python
def main():
    parser = argparse.ArgumentParser(description="Ask a question about your PDFs.")
    parser.add_argument("-q", "--query", required=True, help="your question")
    args = parser.parse_args()

    embedder = Embedder()
    index = load_or_build_index(embedder)
    results = index.search(embedder.embed_query(args.query))
    chunks = [chunk for chunk, _score in results]

    print()
    print(Generator().answer(args.query, chunks))
    print("\n\nSources:")
    for i, chunk in enumerate(chunks, 1):
        print(f"[{i}] {chunk.source}, page {chunk.page}")
```

```bash
uv run my_rag.py --query "Why do language models struggle with information in the middle of long contexts?"
```

```text
Language models struggle to robustly access and use information in long input contexts because their performance degrades significantly when the position of relevant information is changed [1, 2, 3]. Specifically, performance is often lowest when models must use information located in the middle of long input contexts [2, 3].

Sources:
[1] liu2024-lost-in-the-middle.pdf, page 1
[2] liu2024-lost-in-the-middle.pdf, page 11
[3] liu2024-lost-in-the-middle.pdf, page 1
[4] liu2024-lost-in-the-middle.pdf, page 7
[5] liu2024-lost-in-the-middle.pdf, page 11
```

Your RAG works! Try these questions too:

- `"Where in the context should relevant information be placed for language models to use it best?"`
- `"What is faithfulness in RAGAS?"`
- `"Who won the 2010 football World Cup?"`: the PDFs do not say, so the answer
  must be "I don't know".

## What we left out

This is a *naive* RAG: the simplest version that works. Real systems often add:

- **Re-ranking**: a second model reorders the retrieved chunks
  (see [Retrieval](../agent101/rag.md#retrieval)).
- **Hybrid search**: combine our vector search with keyword search (BM25),
  which is better for names, codes and rare words.
- **Better chunking**: cut at sentences or sections, not at a fixed number of
  characters (see [Indexing](../agent101/rag.md#indexing)).
- **Metadata filters**: for example, search only in papers from one year.
- **Evaluation**: measure the quality of the retrieval and of the answers,
  for example with [RAGAS](https://aclanthology.org/2024.eacl-demo.16/), one of
  our example papers (see [Evaluation](../agent101/rag.md#evaluation)).


## Example PDFs

Both papers are from the [ACL Anthology](https://aclanthology.org/) and have a
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license:

- Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua,
  Fabio Petroni, and Percy Liang. 2024.
  [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/).
  *Transactions of the Association for Computational Linguistics*, 12:157–173.
- Shahul Es, Jithin James, Luis Espinosa Anke, and Steven Schockaert. 2024.
  [RAGAs: Automated Evaluation of Retrieval Augmented Generation](https://aclanthology.org/2024.eacl-demo.16/).
  In *Proceedings of EACL 2024: System Demonstrations*, pages 150–158.

## Additional resources

Vector databases:

- [Weaviate](https://weaviate.io/)
- [Qdrant](https://qdrant.tech/)
- [FAISS](https://faiss.ai/)
- [Chroma](https://www.trychroma.com/)
- [Pinecone](https://www.pinecone.io/)

Document pre-processors:

- [pymupdf4llm](https://github.com/pymupdf/pymupdf4llm)
- [Marker](https://github.com/datalab-to/marker)
- [Docling](https://github.com/docling-project/docling)

For scanned documents and more complicated layouts, there are some interesting LLM-based moadels that extract tables, images and more. For example:

- [Surya](https://github.com/datalab-to/surya) (the model is free for research and personal use)

RAG explained:

- [What is retrieval-augmented generation?](https://research.ibm.com/blog/retrieval-augmented-generation-RAG) (IBM Research)
- [What Is Retrieval-Augmented Generation, aka RAG?](https://blogs.nvidia.com/blog/what-is-retrieval-augmented-generation/) (NVIDIA)
- [Retrieval-Augmented Generation (RAG)](https://www.pinecone.io/learn/retrieval-augmented-generation/) (Pinecone)
- [Semantic Search and Retrieval-Augmented Generation](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/tree/main/chapter08),
  a free notebook from chapter 8 of the book *Hands-On Large Language Models*
  by Jay Alammar and Maarten Grootendorst. It also shows re-ranking.
