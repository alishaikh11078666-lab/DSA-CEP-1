# DSA Complex Engineering Problem 1

**Course:** Data Structures & Algorithms  
**Author:** Abdul Qadeer
**Institution:** DHA Suffa University  
**Language:** Python 3.x  

## 📌 Project Overview
This project is a custom **Search Engine and Inverted Index** designed specifically to parse, index, and query Electronic Devices and Circuits (EDC) lecture notes in PDF format. 

The system reads the text directly from PDF files, cleans the data, and builds an optimized search index. When a user queries a technical term (e.g., "semiconductor", "electron"), the engine retrieves the documents and ranks them based on term frequency (relevance).

## ⚙️ Algorithms & Data Structures Used
To ensure efficient indexing and querying, this project implements several core data structures from scratch:

### 🔹 Data Structures
* **Hash Table (Inverted Index):** Acts as the primary dictionary mapping words to their respective document occurrences. Provides `O(1)` average lookup time.
* **Linked List (Postings Nodes):** Handles hash table collisions and links multiple documents to a single keyword. Each node stores the `doc_id` and the `count` (frequency) of the word.
* **Binary Search Tree (Keyword Dictionary):** Maintains a dynamically sorted alphabetical list of all unique keywords extracted from the lectures.
* **Max-Heap (Priority Queue):** Used during the search phase to dynamically rank the retrieved documents. Documents with a higher mention count are popped from the heap first.

## 📊 Complexity Analysis

Let **N** be the total words in a document, **W** be the number of unique keywords, and **D** be the total number of documents.

| Operation | Component Used | Time Complexity (Avg) | Time Complexity (Worst) | Space Complexity |
| :--- | :--- | :---: | :---: | :---: |
| **PDF Text Extraction** | PyPDF2 Reader | `O(N)` | `O(N)` | `O(N)` |
| **Keyword Parsing** | Regex & Split | `O(N)` | `O(N)` | `O(N)` |
| **Keyword Insertion** | Binary Search Tree | `O(log W)` | `O(W)` | `O(W)` |
| **Document Indexing** | Hash Table + Linked List | `O(1)` per word | `O(1)` per word | `O(W * D)` |
| **Query Search** | Hash Table | `O(1)` | `O(W)` | `O(1)` |
| **Result Ranking** | Max-Heap | `O(D log D)` | `O(D log D)` | `O(D)` |

## 🚀 How to Run

### 1. Prerequisites
You will need Python installed on your system. This project also relies on the `PyPDF2` library to extract text from PDFs.
```bash
pip install PyPDF2
