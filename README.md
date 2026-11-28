# Economic GraphRAG

**Turns economic reports into a knowledge graph so an LLM can answer multi-step questions like "How did the rate hike affect housing loans and real estate?"**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Live demo:** _add link_  ·  **Screenshot:** _add to `assets/`_

---

## Problem
Normal RAG finds paragraphs that look similar to your question. It struggles when the answer needs connecting facts spread across documents (A affects B, B affects C). Economics is full of these chains of cause and effect.

## Approach
1. **Extract:** an LLM reads reports (RBI Bulletins, Economic Survey chapters) and pulls out entities (*repo rate, inflation, housing credit, real estate sector*) and relationships (*INCREASES, REDUCES, AFFECTS*).
2. **Build the graph:** these are stored in **Neo4j** as nodes and edges, each linked to its source paragraph.
3. **Retrieve:** a question is answered by combining **graph traversal** (follow the chain of relationships) with **vector search** (find supporting text).
4. **Answer:** the LLM writes the answer and shows the path it followed through the graph.

## Key Features
- Interactive graph view of economic relationships
- Multi-hop question answering with the reasoning path shown
- Comparison with plain vector RAG on the same questions
- Every edge links back to its source document

## Tech Stack
Python · LangChain (LLMGraphTransformer) · Neo4j AuraDB (free tier) · Groq / Gemini API · Streamlit · PyVis

## Results — GraphRAG vs vector RAG
| Question type | Vector RAG | GraphRAG |
|---|---|---|
| Single-fact questions | _TBD_ | _TBD_ |
| Multi-hop questions | _TBD_ | _TBD_ |

## Getting Started
```bash
git clone https://github.com/chhavikainth/economic-graphrag.git
cd economic-graphrag
pip install -r requirements.txt
cp .env.example .env        # add NEO4J_URI, NEO4J_PASSWORD, GROQ_API_KEY
python src/build_graph.py   # one-time graph build
streamlit run app.py
```

## Project Structure
```
├── app.py               # Streamlit app + graph viewer
├── src/
│   ├── build_graph.py   # documents → entities → Neo4j
│   ├── retriever.py     # hybrid graph + vector retrieval
│   └── qa.py            # answer generation
├── data/                # source reports
└── requirements.txt
```

## Acknowledgements
Inspired by Microsoft Research's GraphRAG paper (Edge et al., 2024)

---

**Author:** Chhavi Kainth · [LinkedIn](https://linkedin.com/in/chhavikainth) · [GitHub](https://github.com/chhavikainth)
