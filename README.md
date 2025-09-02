This project demonstrates how enterprise-scale data engineering and GenAI workflows can be combined to derive actionable insights from unstructured customer feedback.

Objective: To design an end-to-end data pipeline that ingests, processes, and warehouses Google Reviews, and then integrate it with an LLM-powered analytics layer for real-time sentiment and trend analysis.

Data Pipeline:

Implemented an ETL workflow to extract raw Google Reviews (text + metadata), transform them by cleaning/normalizing text, and load structured/unstructured data into Snowflake.

Leveraged Snowflake’s scalable data warehousing to store 50k+ reviews, supporting efficient queries and downstream analytics.

LLM Integration:

Connected Snowflake with LangChain-powered RAG pipelines, enabling retrieval-augmented analytics on customer feedback.

Used embeddings and vector search to ground LLM responses in the stored review data.

Generated insights such as sentiment trends, recurring customer issues, and product improvement suggestions in real time.

Enterprise Relevance:

Simulates how businesses can integrate customer experience analytics directly into their ERP/CRM workflows.

Showcases alignment with Micron’s JD focus: Snowflake data pipelines, RAG-based GenAI analytics, observability, and business impact generation.

Key Tools & Tech: Snowflake, Python, LangChain, FAISS, Pandas, ETL Pipelines, LLMs (OpenAI/HuggingFace).
