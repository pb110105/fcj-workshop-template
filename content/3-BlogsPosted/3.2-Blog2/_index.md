---
title: "Blog 2 - Internal Document Q&A with AI (RAG)"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# INTERNAL DOCUMENT Q&A WITH AI: AN AWS ARCHITECTURE APPROACH

{{% notice info %}}
**Public Post on Facebook (AWS Study Group):** [View original post on Facebook](https://www.facebook.com/share/p/1HxeQsJDfb/)
{{% /notice %}}

Finding information across internal documents can be time-consuming. A workflow may be described in a PDF, product instructions stored in another folder, and updated policies maintained in separate versions. Even after finding the right files, users still need to read them and combine the information.

This article explores a document Q&A assistant using Amazon Bedrock and Retrieval-Augmented Generation (RAG). Users can ask questions in natural language, receive answers, and review the supporting sources.

The architecture is a proposed design based on documentation research. It has not been deployed or tested as a working system.

---

### What Does RAG Help With?

RAG retrieves relevant information before using it to help a model generate an answer.

For example, when a user asks, “What are the steps for registering a business trip?”, the system searches the organization’s documents for relevant passages and provides them to the model as context.

This approach grounds answers in internal information and allows users to check the sources. It does not guarantee that every answer will be correct.

### Architecture Components

| Component | Role |
| --- | --- |
| Amazon S3 | Store original documents in a private bucket |
| Amazon Bedrock Knowledge Bases | Coordinate document ingestion and retrieve relevant content |
| Embedding model on Amazon Bedrock | Convert document chunks and queries into numerical representations for semantic search |
| Amazon OpenSearch Serverless | Store and search document vectors |
| Generation model on Amazon Bedrock | Generate answers using retrieved content |
| Amazon Cognito | Authenticate users and issue tokens |
| Amazon API Gateway | Validate access tokens and receive requests |
| AWS Lambda | Validate requests, enforce retrieval scope, and call Bedrock |
| Amazon CloudWatch | Collect Lambda logs to support troubleshooting and execution monitoring |

### Document Ingestion

The administrator uploads documents to S3 and starts a Knowledge Base synchronization job. The ingestion process splits documents into chunks, generates embeddings, and stores them in the vector index.

Uploading a file to S3 does not immediately make it available for answers. The synchronization job must complete successfully. Updated or removed documents also need to be reflected in the indexed data.

### Question and Answer Flow

1. The user signs in through Amazon Cognito.
2. The application sends the question and access token to API Gateway.
3. API Gateway validates the token and forwards the request to Lambda.
4. Lambda determines which documents the user may access and calls RetrieveAndGenerate.
5. Bedrock Knowledge Bases retrieves relevant passages and uses a model to generate an answer.
6. The application displays the answer with source references.

### Document Access Control

Authentication does not give a user permission to read every document.

An initial prototype can use a shared document collection available to all authorized users. When department-specific documents are introduced, the backend must enforce retrieval restrictions based on verified identity and trusted access rules.

A department name supplied by the user must not determine access permissions. Opening or downloading a source document also requires authorization checks.

### Answer Quality and Limitations

The system may retrieve outdated versions, incomplete passages, or conflicting documents. The model can also misinterpret the retrieved context.

Testing should therefore cover:

- Questions with clear answers in the documents.
- Questions that require information from multiple passages.
- Questions with no supporting information.
- Outdated or conflicting document versions.
- Requests for documents outside the user’s permissions.

When evidence is insufficient, the assistant should explain that it cannot find enough information to answer. Source references should also be checked to confirm that they support the generated response.

### Cost Considerations

Costs can come from document processing, embedding generation, vector storage and search, model usage, API requests, and logs.

OpenSearch Serverless pricing needs particular attention. An idle application should not be assumed to have zero infrastructure cost.

A small trial should begin with a limited document collection, controlled question and answer lengths, usage monitoring, and budget alerts.

### Why Start Without an AI Agent?

A defined RAG workflow is a suitable starting point for retrieving information and answering document-based questions.

Agent capabilities can be considered later if the assistant needs to perform actions such as creating tickets, checking orders, or updating another system.

### Key Takeaways

Building a document assistant involves more than connecting a model to PDF files. Document updates, access control, retrieval quality, and answer evaluation all affect its usefulness.

The proposed design aims to help users find information faster, inspect its sources, and recognize when the available evidence is insufficient.

**Link Post:** <https://www.facebook.com/share/p/1HxeQsJDfb/>

![Post](/fcj-workshop-template/images/3-BlogsPosted/3.2-Blog2/blog2.png)
