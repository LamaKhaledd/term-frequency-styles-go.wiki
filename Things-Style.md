## 💡 Chapter Overview

The **Things** style represents object-oriented programming at its core. Problems are modeled as "things" — capsules of data with procedures (methods) that operate on them. Data is never accessed directly; all interactions happen through these procedures. Objects can reuse methods from other objects, supporting abstraction and encapsulation.

## 📝 Constraints

* Problem is decomposed into objects ("things") that make sense for the domain.
* Each object encapsulates its data and exposes only procedures to operate on that data.
* No direct access to the internal data of objects from outside; interactions go through methods.
* Objects can re-use methods from other objects (inheritance or composition).

## ⚙️ Implementation in Go

Our Go implementation follows these constraints by:

* Defining structs to represent objects: `DataStorageManager`, `StopWordManager`, `WordFrequencyManager`, and `WordFrequencyController`.
* Encapsulating data within each struct and exposing methods to interact with that data.
  * `DataStorageManager` reads and cleans the input text, exposing a `Words()` method.
  * `StopWordManager` stores stop words and exposes an `IsStopWord(word string)` method.
  * `WordFrequencyManager` tracks word counts and provides `IncrementCount(word string)` and `Sorted()` methods.
  * `WordFrequencyController` coordinates the flow: fetches words from storage, filters stop words, counts frequencies, and prints results.
* Avoiding global state; all interactions occur through method calls on objects.
* Following object-oriented principles like encapsulation and abstraction while keeping the flow clear and modular.

This style emphasizes modularity, reusability, and a natural mapping of program entities to real-world concepts. Each object is self-contained and communicates with others only through its exposed interface, making the program easier to understand, extend, and maintain.

## 🖥 Code 

```go
// pewwpewwwwpewwwwpewwwwwwwwwwwwwwwwwwwwwwwwww
