## 💡 Chapter Overview

The **MapReduce** style is a divide-and-conquer approach to processing large datasets. Input data is **partitioned into independent blocks**, processed in parallel (or sequentially), and results are combined using a reduce function. This style is particularly effective for data-intensive applications.

## 📝 Constraints

* Input data is divided into **blocks**.
* A **map function** applies a worker function independently to each block.
* A **reduce function** takes the outputs of the worker functions and recombines them into a coherent result.
* Map and reduce functions may be applied **in parallel** if the language/runtime supports concurrency.
* Worker functions should do minimal computation; aggregation happens during the reduce phase.

## ⚙️ Implementation in Go

* Each block of input is represented as a **slice of strings**.
* The **map function** transforms a block into intermediate results (e.g., word-count pairs).
* The **reduce function** merges intermediate results into a final aggregate (e.g., total word frequencies).
* Go channels and goroutines can be used to process multiple blocks **concurrently**, mimicking a parallel MapReduce framework.
* Example design:
  - `Partition(data []string, blockSize int) [][]string` — splits input into blocks.
  - `Map(block []string) map[string]int` — counts words in a block.
  - `Reduce(results []map[string]int) map[string]int` — merges block counts into a final map.
* Sorting and output are performed after the reduction phase.

## 🖥 Code

```go
// pewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpewpew
