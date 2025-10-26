# Pipeline Style README

## 💡 Chapter Overview

The **Pipeline** style is inspired by mathematical function composition and the concept of factory pipelines. The program is decomposed into independent, pure functions that take input, produce output, and are composed sequentially. There is no shared state between functions, which ensures idempotence and predictability.

This style enforces a strict separation between steps in a computation, making programs easier to reason about, test, and parallelize.

## 📝 Constraints

* Decompose the problem using functional abstraction.
* Functions take input and produce output; no shared state.
* Functions are composed sequentially in a pipeline.
* Pure functions preferred; side effects minimized and isolated.

## ⚙️ Implementation in Go

Our Go implementation follows these principles by:

* Defining each step of the term frequency computation as a separate function:

  * `readFile(path string) string` – Reads the contents of a file.
  * `filterCharsAndNormalize(data string) string` – Replaces non-alphanumeric characters with whitespace and converts to lowercase.
  * `scan(data string) []string` – Splits the normalized string into words.
  * `removeStopWords(words []string) []string` – Removes stop words from the list.
  * `frequencies(words []string) map[string]int` – Counts the occurrences of each word.
  * `sortWordFreq(wordFreq map[string]int) []WordFreqPair` – Returns a sorted slice of word-frequency pairs.
  * `printTopN(wordFreqs []WordFreqPair, n int)` – Prints the top N words with their frequencies.

* Composing the functions in the `main` function so that the output of one serves as the input to the next:

  ```go
  printTopN(
      sortWordFreq(
          frequencies(
              removeStopWords(
                  scan(
                      filterCharsAndNormalize(
                          readFile(os.Args[1]),
                      ),
                  ),
              ),
          ),
      ),
      25,
  )
  ```

* Ensuring that functions are idempotent and produce the same output given the same input.

* Isolating I/O operations to the edges of the pipeline (beginning and end), keeping internal steps pure and deterministic.

This approach mirrors the mathematical notion of function composition `f ∘ g ∘ h`, where each function operates independently, allowing easier testing, reasoning, and potential concurrency.

## 🖥 Code

```go
// Yemkennn daaa mesh makaaaniiii                                                     
```
