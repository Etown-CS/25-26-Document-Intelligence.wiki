# Personas

## Placeholders

## Matthew Grohotolski
- Education: Master’s in Applied Data Science 
- Title: Lead Data Scientist at Nearly Human AI 

**Story:**  
Matthew oversees the data science team responsible for deploying RAG systems with pgvector and LLM-based automation. He collaborates with product managers and client stakeholders to ensure retrieval quality is strong and AI-powered document tools deliver measurable ROI. He often faces the challenge of balancing cutting-edge AI features with reliable infrastructure and compliance requirements. He’s motivated by improving model performance while minimizing manual overhead in data ingestion and embeddings.  

**Goals:**  
- Use a Dockerized preprocessing pipeline to streamline ingestion and embedding updates.
- Monitor retrieval performance with metadata and confidence scoring.
- Implement intelligent automation (e.g., merging redundant sections, rephrasing content) without sacrificing control or auditability.  

## Jordan Smith
- Education: Bachelor’s in Business Administration  
- Title: Document Manager

**Story:**  
Jordan manages thousands of regulatory and policy documents that employees depend on daily. They are detail-oriented but frustrated by duplicate content, unclear chunk divisions, and inconsistent tagging. Jordan is not highly technical but understands the importance of metadata and organization for compliance and efficiency. They want a user-friendly interface that allows tagging, annotating, and reviewing document sections without breaking existing structure.

**Goals:**  
- Browse, tag, and annotate document chunks with linked metadata.
- Keep document storage organized and auditable.
- Ensure on-prem DOCX/PDFs remain the source of truth while syncing updates to pgvector automatically.  


## Priya Doe
- Education: Master’s in Finance & Risk Management  
- Title: Senior Editor

**Story:**  
Priya leads a team of editors responsible for reviewing and updating large volumes of compliance manuals and technical documentation. She frequently encounters redundant or outdated sections, which can confuse end-users. While she’s comfortable editing content, she relies on tools that highlight redundancies and surface confidence scores to guide editing decisions. She’s motivated by producing clear, accurate documents that minimize user errors.

**Goals:**  
- Edit chunks inline to improve clarity while preserving annotations.
- Use similarity scores to identify and merge redundant sections.
- Review AI-suggested rephrasings or flags before approving updates to the master documents and vector database. 


## User stories

### Preliminary User Stories
1. As {insert persona name - doc manager}, I want to be able to browse docs, view chunk trees with metadata, and utilize tags so that I can keep document storage organized.

2. As {insert persona name - doc manager}, I want to quickly be able to leave comments/annotations so that anyone viewing the edits can follow the editing decisions.

3. As {insert persona name - editor}, I want to be able to edit a chunk inline so that I can improve clarity if needed without breaking annotations.

4. As {insert persona name - editor}, I want to view similarity scores between chunks so that I can identify and remove redundancies.

5. As {insert persona name - programmer}, I want a docker image that handles the overhead of ingesting documents, so that we have consistent embeddings.