# Go vs. Java — word-count experiment

A small 2021 performance experiment comparing two implementations of a word-counting task: one in Go and one in Java. On the author's laptop, the Java implementation completed the task faster.

**Status:** archived learning experiment, not a general-purpose benchmark. The result applies to this code, input, and environment; it should not be treated as a universal comparison of Go and Java performance.

[Original Stack Overflow discussion](https://stackoverflow.com/questions/66042475/simple-go-vs-java-performance-comparison)

## Repository contents

- `book_read_test/TestBookRead.go` — Go implementation;
- `book_read_test/TestBookRead.java` — Java implementation;
- `book_read_test/ulyss10.txt.gz` — compressed input text;
- `book_read_test/results.png` — recorded results;
- `book_read_test/GO vs JAVA - Sheet1.pdf` — original result sheet.

## Reproduce

Install Go and a JDK, then prepare the input:

```bash
cd book_read_test
gzip -dk ulyss10.txt.gz
```

Run the Java version:

```bash
java TestBookRead.java
```

Run the Go version:

```bash
go run TestBookRead.go
```

Both programs print word counts, a sum, and elapsed time. Results can vary with hardware, runtime versions, warm-up, and implementation details.
