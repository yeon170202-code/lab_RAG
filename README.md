LAB | Relevance Scoring and Rerankers for Trustworthy AI & EU AI Act
📂 Repository Map
Plaintext
.
├── relevance_scoring_rerankers.ipynb  # Main implementation notebook
├── lab_summary.md                     # Narrative summary and reranking analysis
├── README.md                          # Project documentation and setup
└── .env                               # (Local only) API keys (OpenAI & Pinecone)

🛠️ Setup and Installation
1. Environment Variables
Create a .env file in the root directory and add your credentials:
Code-Snippet
OPENAI_API_KEY=your_openai_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here

2. Python Dependencies
Install the required libraries using the following command:
Bash
pip install -U langchain-openai langchain-pinecone pypdf openai python-dotenv langchain-community

3. Pinecone Configuration
Before running the notebook, ensure you have created an index in your Pinecone dashboard with the following specifications:
Index Name: legal-tech-lab
Dimension: 1536 (matching text-embedding-3-small)
Metric: cosine

🚀 How to Run the Work
Step 1 (Data Prep): Ensure your local file paths for the EU AI Act PDF and Podcast audio match the variables in the code.

Step 2 (Indexing): Run the cells to generate embeddings and upsert them to Pinecone.

Steps 4-6 (Reranking & Filtering): Execute the logic for the OpenAI-based reranker and metadata filtering.

Step 7 (Evaluation): Run the comparison cell to view side-by-side results of Baseline vs. Reranked retrieval.

📝 Deliverables
Notebook: Contains the full pipeline, including metadata filtering and the OpenAI reranking logic.

Comparison: Evidence of retrieval quality improvement is documented via code outputs in Step 7.

Summary: See lab_summary.md for the required paragraph on reranking recommendations.

⚖️ Technical Notes
Audio Processing: For files exceeding 25MB, the code includes a mock-transcript fallback to ensure the RAG pipeline remains functional.

Reranking Approach: This lab utilizes an LLM-based reranking approach using gpt-4o-mini to re-order initial retrieval results for higher precision.