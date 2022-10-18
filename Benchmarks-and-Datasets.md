There are so many tasks within the domain of source code analysis and optimizations. We focus on a few representative tasks only and collect the relevant datasets in the following table. 

For the definition of tasks, please refer to [Tasks](Tasks). 
 
| Dataset/Benchmark | Clone Detection | Defect Detection | Code Generation (text2code) |  Code Translation (code2code) |
| --- | --- | --- | --- | --- |
| GLUECode |||||
| Wang (2020) ||x|||
| Defects4J ||x|||
| Devign ||x|||
| BigCloneBench |x||||
| POJ-104 |x||||
| Python8000 |x||||
| CodeXGLUE |||x|x|
| Github Java Corpus |||x||
| CONCODE |||x||
| AdvTest |||x||
| CosQA   |||x||
| CoNaLa  |||x||
| CodeTrans ||||x|
| DeepCom |||x||
| DeepTyper ||||x|



List
* CodeXGLUE
* GLUECode: evaluates machine learning models on local and global understanding evaluation of source code. Local reasoning is to predict a masked operator. The global understanding task is NPath prediction

Program Synthesis
* programming Puzzles (P3) Schuster et al. (2021)

Clone detection
* POJ-104 dataset: collected from a programming open judge (OJ) system with 104 problems. Each has about 500 student submissions in the C/C++ programming language. The task is to retrieve other codes that solve the same problem as the input example.
* Code clone detection is included as a task on the CodeXGLUE benchmark
* BigCloneBench dataset (Svajlenko et al., 2014): the binary classification of clone, it contains about 1,731,860 Java code pairs.

Code Search
* CodeSearchNet : collected from GitHub
* NLP2TestableCode: "an Eclipse IDE plugin that retrieves code snippets from the StackOverflow database using natural language queries
and integrates the retrieved code into a Java codebase."

Code Summarization/Documentation Generation
* Two datasets of Python and natural language comments called the Django and Euler datasets.

Datasets with natural langauge to programmming language pairs (NL-PL)
* close to 100 listed in [1] Table 3

# references

* [1] A Survey on Artificial Intelligence for Source Code: A Dialogue Systems Perspective, 2022