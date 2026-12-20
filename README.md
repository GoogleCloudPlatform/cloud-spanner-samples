# Spanner Sample Apps and Notebooks

This repository contains notebooks and sample apps that demonstrate how to use,
develop, and manage Spanner on Google Cloud. For additional samples by
programming language, refer to the following repositories:
- [Python](https://github.com/GoogleCloudPlatform/python-docs-samples)
- [Node.js](https://github.com/GoogleCloudPlatform/nodejs-docs-samples)
- [Java](https://github.com/GoogleCloudPlatform/java-docs-samples)
- [Go](https://github.com/GoogleCloudPlatform/golang-samples)

See respective README files in sub-directories for details.

## Sample applications
- [ADK on knowledge graph](adk-knowledge-graph): Create a knowledge graph from documentation and YouTube videos. Use agents to create comic strips with Nano Banana to answer questions using the knowledge graph.
- [Banking](banking/README.md): Java-based application featuring AI integration, full-text search and BigQuery federation.
- [Chunking](chunking/README.md): Document chunking for RAG.
- [Finance](finance/README.md): gRPC server and workload generator to demonstrate key Spanner capabilities.
- [Identity and Access Management Graph](iam-access-graph/README.md): Real-time access graph from policy bindings. 
- [LoR](lor/README.md): Using Dataflow, Cloud Run and Spanner to explore Lord of the Rings characters.
- [Network Digital Twin](telco-and-csp/README.md): Advanced usage of graph to Spanner Graph to model, visualize, and query a complex telecommunications network.
- [Secure Parameters](secure-parameters/README.md): Examples demonstrating the use of Parameterized Secure Views (PSV) with Client Context to restrict query results based on user identity (Java, Go, Python, and .NET).
- [Transit Fraud Detector](TransitFraud/README.md): Advanced usage of graph capabilities to detect fraud.
- [Financial Fraud Detection](fraud-detection/README.md): End-to-end Anti-Money Laundering (AML) & Financial Fraud Detection workshop combining Cloud Spanner Graph, BigQuery, 2-hop GraphSAGE GNN embeddings, and Model Context Protocol (MCP) agentic investigation.
- [Orders Streaming Analytics](orders-streaming-analytics/README.md): Dual-path streaming with Spanner: Precomputed Lakehouse aggregates and Ad-Hoc analytics via Data Boost.
- [Spanner Multimodal Image Search](spanner-multimodal-image-search/README.md): Enterprise multimodal vector search, GCS object integration, and exact KNN vs. Approximate Nearest Neighbor (ANN) ScaNN indexing in Cloud Spanner.

## Notebooks
Some of these notebooks are hosted in external Google Cloud repositories.

- [Graph QA Chain](https://github.com/googleapis/langchain-google-spanner-python/blob/main/docs/graph_qa_chain.ipynb): Sample notebook using LangChain to query a graph through natural language.
- [Using Graph RAG with Spanner Graph](https://github.com/googleapis/langchain-google-spanner-python/blob/main/docs/graph_rag.ipynb)

## Gists
- [PageRank and Weekly Connected Components for SRE](https://gist.github.com/Lsubatin/ed0fed9621102df5d83db05aac2a98ff)

## Code of Conduct
Please review the [Code of Conduct](docs/code-of-conduct.md).

## Licensing

* See [LICENSE](LICENSE)

## Contributing

If you are interested in contributing, more details on how to do so are provided
on the [Contributing page](docs/contributing.md).

## Source Code Headers

Every file containing source code must include copyright and license
information. This includes any JS/CSS files that you might be serving out to
browsers. (This is to help well-intentioned people avoid accidental copying that
doesn't comply with the license.)
