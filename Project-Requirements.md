# Project Requirements
## Required

#### 1. Web-based UI
* User-friendly web interface for showing document chunks stored in pgVector databases.
* Visualize document chunks, tags, and metadata.

#### 2. Document Chunk Management
* Tag, annotate, and organize document chunks.
* Edit document text while maintaining links to the original DOCX/PDF.

#### 3. Editable Document Syncing
* User can easily modify documents
* Updates to document chunks sync automatically with the original files.
* Ensures no loss of annotations or metadata during edits.
* Track document history/versions



#### 4. Metadata & Confidence Scores
* Search for documents or parts of documents
* Display retrieval confidence scores for each document chunk from the search result.
* Show metadata (e.g., source file, page number, timestamp, author).


## Desired
1. Automated document preprocessor (possibly with Docker)
2. User can interact directly with database using API
3. Tenant-division that works with SAML single sign-on
4. Export documents


## Aspirational/Additional
1. Experimentation with various embedding models and methods to improve result quality
2. More TBD



## Concerns and Suggestions - Dr. Wang
* **Editable document syncing + versioning** could become a big engineering effort (document diffing, conflict resolution, rollback). - Let's track simple edit history (e.g., timestamp + last editor). Later, expand to proper versioning if time allows.
* **Search + metadata + confidence scoring** might require building a proper retrieval pipeline. 
* **Milestones**: (1) _Fall semester_: MVP (UI, chunk browsing, tagging, search with metadata). (2) _Spring semester_: Add document editing + syncing + versioning. Explore desired/aspirational if time.

