## 💡 Chapter Overview

The **Monolithic** style represents the classic, all-in-one approach to programming where the entire computation is performed in a single block of code. There are no named abstractions, minimal library usage, and all logic is sequentially implemented in one large function or program.

<br>

## 📝 Constraints

* No named abstractions (functions, classes) beyond the main program.
* Minimal or no use of external libraries.
* Entire program written as a single conceptual unit.
* All control flow and data management handled manually.

<br>

## ⚙️ Implementation in Go

Our Go implementation follows the constraints by:

* Using a single `main` function to process the term frequency task.
* Maintaining a global slice `wordFreqs` to store word-frequency pairs.
* Reading the stop words file and input text file sequentially.
* Iterating through each line and each character to detect words, increment their counts, and maintain ordering by frequency.
* Handling word detection manually by checking each character, identifying the start and end of words, and ignoring stop words.
* Dynamically inserting new words into the `wordFreqs` slice and reordering the slice immediately after updating counts to always maintain the descending frequency order.
* Printing the top 25 words at the end.

This style emphasizes **explicit control of data and logic**, demonstrating a straightforward approach to problem-solving without relying on advanced language features. It provides a clear view of the underlying computational steps, making it easier to understand the full program flow at the cost of readability and maintainability in larger programs.

<br>

## 🖥 Code

```
// weweeeeeeeeeeeeeee codeeee 
```


