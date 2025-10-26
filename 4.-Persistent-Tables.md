## 💡 Chapter Overview

The **Persistent Tables** style focuses on storing data beyond program execution so that multiple programs can query and manipulate it efficiently. Data is structured into tables that model the domains of the problem, making queries over it straightforward and performant.

## 📝 Constraints

* Data persists beyond program execution.
* Input data is modeled in terms of domains or types and stored in tables.
* Concrete data is associated with its domains to establish relationships.
* The problem is solved primarily through queries over the persistent data.
* Programs do not rely on in-memory storage for long-term processing.

## ⚙️ Implementation in Go

Our Go implementation follows these constraints by:

* Using a relational database (SQLite) to store documents, words, and characters.
* Creating tables for each domain:
  * `documents` table stores file names and identifiers.
  * `words` table stores each word, associated with its document ID.
  * `characters` table stores characters of each word, associated with word IDs.
* Populating the tables by reading input files, extracting words, filtering stop words, and storing words and their characters.
* Querying the database to retrieve statistics, such as the 25 most frequent words.
* Separating data storage from query operations to allow reuse and efficient analysis without reprocessing the original files.

This style emphasizes persistence, query-driven computation, and the ability to reuse and extend the stored data for future analysis. It is particularly well-suited for applications that require repeated data mining or multi-program access to structured data.

## 🖥 Code

```go
// Bkam ya shaghaf w ana bashtreek
