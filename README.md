# RAG Chatbot — AWS Bedrock 🤖☁️

A fully serverless, cloud-native **Retrieval Augmented Generation (RAG) Chatbot** built on **AWS Bedrock**. The chatbot answers questions based on custom documents stored in Amazon S3, using vector embeddings and a foundation model to generate accurate, context-aware responses.

---

## 🚀 Live Demo

> **Question asked:** "Tell me about cloud and AWS"
> 
> **Chatbot responded** with accurate, context-aware information retrieved directly from the knowledge base documents — not from the model's training data.

---

## 🏗️ Architecture

```
User Question
      ↓
AWS Bedrock Knowledge Base
      ↓
Searches Vector Embeddings (Amazon S3 Vectors)
      ↓
Retrieves Relevant Document Chunks from S3
      ↓
Titan Text Embeddings V2 + Foundation Model
      ↓
Generates Accurate, Context-Aware Answer
      ↓
Response returned to User
```

---

## ☁️ AWS Services Used

| Service | Purpose |
|---|---|
| **AWS Bedrock** | Managed AI service — hosts foundation models and Knowledge Base |
| **Amazon S3** | Stores knowledge documents uploaded for the chatbot |
| **Bedrock Knowledge Base** | Indexes documents into vector embeddings for semantic search |
| **Amazon S3 Vectors** | Vector store — stores and searches embeddings efficiently |
| **Titan Text Embeddings V2** | Converts documents into vector embeddings |
| **IAM** | Manages permissions between AWS services securely |

---

## 📂 Project Structure

```
RAG-Chatbot-AWS-Bedrock/
│
├── documents/
│   ├── 7edge_company_info.txt       # Knowledge document 1
│   └── cloud_aws_info.txt           # Knowledge document 2
│
├── screenshots/
│   ├── s3_bucket.png                # S3 bucket with documents
│   ├── knowledge_base.png           # Knowledge Base - Available status
│   └── chatbot_response.png         # Live chatbot answering a question
│
└── README.md
```

---

## 🛠️ How It Works

### 1. Document Storage — Amazon S3
Documents containing knowledge are uploaded to an S3 bucket (`nextwork-rag-bedrock-ck`). These act as the knowledge source for the chatbot.

### 2. Knowledge Base — AWS Bedrock
A Bedrock Knowledge Base is created and connected to the S3 bucket. It automatically indexes all documents into vector embeddings using **Titan Text Embeddings V2**.

### 3. Vector Search — S3 Vectors
When a user asks a question, the Knowledge Base searches the vector store to find the most semantically relevant document chunks.

### 4. Answer Generation — Foundation Model
The retrieved document chunks + the user's question are passed to a foundation model on AWS Bedrock, which generates a precise, context-aware answer.

### 5. Fully Serverless
The entire pipeline runs on AWS managed services — no servers to manage, no infrastructure to maintain. Scales automatically on demand.

---

## 💡 What is RAG?

**RAG (Retrieval Augmented Generation)** solves a key problem with AI models — they can hallucinate or lack specific knowledge. RAG grounds the AI's responses in real documents by:

1. **Retrieving** relevant content from a knowledge base first
2. **Augmenting** the user's question with that retrieved context
3. **Generating** an accurate answer based on real data

This makes responses far more accurate and reliable compared to a plain LLM.

---

## 🔧 Setup Guide

### Prerequisites
- AWS Account (Free Tier)
- IAM User with AdministratorAccess

### Steps

**1. Create S3 Bucket**
- Go to AWS S3 → Create bucket
- Upload your knowledge documents (PDF, TXT)

**2. Create Bedrock Knowledge Base**
- Go to AWS Bedrock → Knowledge Bases → Create
- Connect your S3 bucket as data source
- Select Titan Text Embeddings V2 as embeddings model
- Select S3 Vectors as vector store
- Click Create → Sync data source

**3. Test the Chatbot**
- Go to Knowledge Base → Test Knowledge Base
- Ask questions based on your uploaded documents
- Verify responses are grounded in your documents

---

## 📸 Screenshots

### S3 Bucket — Documents Uploaded
![S3 Bucket](screenshots/s3_bucket.png)

### Knowledge Base — Available
![Knowledge Base](screenshots/knowledge_base.png)

### Chatbot — Live Response
![Chatbot Response](screenshots/chatbot_response.png)

---

## 🎯 Key Learnings

- Hands-on experience with **AWS Bedrock** and cloud-native AI services
- Understanding of **RAG architecture** and how it reduces AI hallucination
- Working with **vector embeddings** and semantic search
- Building **serverless pipelines** on AWS with no infrastructure management
- Connecting multiple AWS services — S3, Bedrock, IAM — in a real project
- Understanding **IAM roles and permissions** for secure service communication

---

## 👨‍💻 Author

**Chinmaya Kagolli**  
MCA Student — RV College of Engineering, Bengaluru  
[LinkedIn](https://www.linkedin.com/in/chinmayak/) | [GitHub](https://github.com/ChinmayaK11)
