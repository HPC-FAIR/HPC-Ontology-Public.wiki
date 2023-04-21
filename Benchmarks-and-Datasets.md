There are so many tasks within the domain of source code analysis and optimizations. We focus on a few representative tasks only and collect the relevant datasets in the following table. 

For the definition of tasks, please refer to [Tasks](Tasks). 
 
| Dataset/Benchmark | Clone Detection | Defect Detection | Code Generation (text2code) |  Code Translation (code2code) |
| --- | --- | --- | --- | --- |
| BigCloneBench |x||||
| POJ-104       |x||||
| Python8000    |x||||
| Wang (2020)   ||x|||
| Defects4J     ||x|||
| Devign        ||x|||
| Github Java Corpus |||x||
| CONCODE |||x||
| CodeTrans ||||x|
| DeepTyper ||||x|
| CodeXGLUE     |||x|x|

Other datasets

Program Analysis
* GLUECode: evaluates machine learning models on local and global understanding evaluation of source code. Local reasoning is to predict a masked operator. The global understanding task is NPath prediction

Program Synthesis
* programming Puzzles (P3) Schuster et al. (2021)

Code Search
* CodeSearchNet : collected from GitHub
* NLP2TestableCode: "an Eclipse IDE plugin that retrieves code snippets from the StackOverflow database using natural language queries
and integrates the retrieved code into a Java codebase."
* AdvTest: 
Code Summarization/Documentation Generation
* Two datasets of Python and natural language comments called the Django and Euler datasets.
* CosQA: 20,000+ web queries for code search and question answering (2021)
* CoNaLa: Learning to mine aligned code and natural language pairs from stack overflow

# Code Generation (text2code)


Code Generation(text2code): Many more Datasets with natural langauge to programmming language pairs (NL-PL): close to 100 listed in [1] Table 3

https://paperswithcode.com/task/code-generation
* APPS: Automated Programming Progress Standard (NeurIPS 2021) https://github.com/hendrycks/apps, Python coding programs with unit tests
* CodeContests
* HumanEval problem solving dataset described in the paper "Evaluating Large Language Models Trained on Code". It used to measure functional correctness for synthesizing programs from docstrings. It consists of 164 original programming problems, assessing language comprehension, algorithms, and simple mathematics, with some comparable to simple software interview questions. https://github.com/openai/human-eval , Python only

# Instruction Tuning Datasets

The FLAN collection (Longpre et al., 2023) contains 15M examples covering 1836 tasks
* Longpre, S., Hou, L., Vu, T., Webson, A., Chung, H. W., Tay, Y., Zhou, D., Le, Q. V., Zoph, B., Wei, J., and Roberts, A.
(2023). The flan collection: Designing data and methods for effective instruction tuning. ARXIV.ORG.


100k real conversations between patients and doctors from HealthCareMagic.com [HealthCareMagic-100k](https://drive.google.com/file/d/1lyfqIwlLSClhgrCutWuEe_IACNq6XNUt/view?usp=sharing), used to train ChatDoctor: https://github.com/Kent0n-Li/ChatDoctor

# References

* [1] A Survey on Artificial Intelligence for Source Code: A Dialogue Systems Perspective, 2022
* [Wang 2000] W. Wang, G. Li, B. Ma, X. Xia and Z. Jin, "Detecting Code Clones with Graph Neural Network and Flow-Augmented Abstract Syntax Tree," 2020 IEEE 27th International Conference on Software Analysis, Evolution and Reengineering (SANER), 2020, pp. 261-271, doi: 10.1109/SANER48275.2020.9054857.