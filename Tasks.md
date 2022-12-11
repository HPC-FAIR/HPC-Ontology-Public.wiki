Focusing on the domain of analyzing, transforming, and optimizing source code, we identify the folloing typical tasks (sorted alphabetically): 

# List of Programming language Processing Tasks

* Program analysis:  or compiler analysis
  * Algorithm Classification: detecting the use of a finite set of algorithms in a code.
  * Code Representation: study effective representation
  * Reachability
  * Dominator trees
  * Liveness analysis
  * Predicting variable names and types in JavaScript: JSNice
  * Mapping comments onto code tokens
  * Source code classification and tagging  
  * API mining
  * Idiom mining: pattern mining? Inferring Coding Conventions
  * Program verification  
  * Quality assessment: assess or predict issues related to various quality attributes such as reliability, maintainability,
and run-time performance.
    * Code smell detection: classify smelly snippets from non-smelly code. Code smells impair the code quality and make the software difficult to extend and maintain
* Cloze Testing: occlusion test or “filling the blank”, predicting the correct token in a code function given a natural language description and a code function with a masked token.
* Clone Detection: find similar pair of code. estimating semantic similarity between two codes. detecting portions of code that mean or do the same thing. Can be considered a sub-field of program analysis.
* Code Completion: completing code based existing code or comments. predict the next code token or the next section of code. Generating a code snippet that best completes a given program.
* Code Search: find matching code for a given natual language query
* Code Refinement or refactoring: automatically rewriting a codebase which is either buggy or convoluted.
  * Refactoring: transformations intended to improve code quality (specifically maintainability), while preserving the program behavior (functional requirements) from users’ perspective.
* Code Repair: or Code Fixing, repair codebases given a compiler error message and a corresponding codebase. or Program Repair, fixing issues in source code. reproducing a code without an existing defect. The defects are found by mining git repositories for very simple commits with descriptive message of the the issue being fixed.
* Code Review: automatically review and comment on source code
* Code Translation: transforming code into another form. translate source code from a particular language (e.g. Python) to another
language (e.g. JavaScript). Also known as Code Transpiling.
  * Code migration: another name?
  * Code Obfuscation
  * Code deobfuscation
  * Decompilation: Generating source code from binary code
* Code Summarization: or Code Documentation Generation. generating natual language summary/documentation/comments for a given code snippet
* Code Generation: generating a snippet of code given a natural language description.  data visualization, bash commands, solve interview-level programming questions.
  * Program synthesis: constructing full or partial programs that complete a specified task. Generating source code from logic statements, input/output pairs, or natural language description. 
  * Semantic Parsing: the program specification is in natural language only. generating executable meaning representations,
such as lambda calculus or database queries. an unambiguous meaning representation (also referred to as logical forms or semantic representations).  Compared to "Code Generation from Natural Language", Semantic parsing also includes other executable representations such as first order logic and graphs.
  * Fuzzing: generate random but functioning programs for benchmarks and compiler fuzzing.
* Defect Detection: or Bug Localization: detecting insecure code that can be exploited in attacks such as DoS. The task is a binary classification problem. use commits with information about resolved vulnerabilities to predict detects in new code. detecting errors, bugs in source code??
  * Vulnerability analysis: analyze source code to identify potential security vulnerabilities
  * bug localization: another name?
* Documentation Translation: translating document from one natual language to another. This is also a natural language processing task.
* Performance Modeling: modeling the performance of a program, predicting its execution time 
* Program Induction: "fit a given pair of input/output examples to mimic program execution, in which the execution correctness is more important than the readability of source code."
* Test data/case generation

# Taxonomies of task

There are multiple methods to category the tasks. 

Taxonomy based on the actions
* Analysis: the category of tasks to understand source code, without changing them. Typical examples include these related to compiler Analysis
* Transformation: source-to-source translation or language-to-language translation for modernization, code refactoring, porting to new platforms, and so on
  * Optimization: a special transformation aimed to improve performance, efficiency and so on. 
* Code Generation: generating code from higher level specification

Program Comprehension
* Change Analysis
* Code summarization
* entity identification
* program classification 

Taxonomy based on input and output
* Code to Analysis
* Code to Code
* Code to Text
* Text to Code
* Text to Text
* semantic matching  

# Code Generation/Program Synthesis

Code Generation: generating a snippet of code given a natural language description.  data visualization, bash commands, solve interview-level programming questions.
  * Program synthesis: constructing full or partial programs that complete a specified task. Generating source code from logic statements, input/output pairs, or natural language description. 
  * Semantic Parsing: the program specification is in natural language only. generating executable meaning representations,
such as lambda calculus or database queries. an unambiguous meaning representation (also referred to as logical forms or semantic representations).  Compared to "Code Generation from Natural Language", Semantic parsing also includes other executable representations such as first order logic and graphs.
  * Fuzzing: generate random but functioning programs for benchmarks and compiler fuzzing.

SOTA
* https://paperswithcode.com/sota/text-to-code-generation-on-codexglue-concode

# References

* Triet H. M. Le, Hao Chen, and Muhammad Ali Babar. 2020. Deep Learning for Source Code Modeling and Generation: Models, Applications, and Challenges. ACM Comput. Surv. 53, 3, Article 62 (May 2021), 38 pages. https://doi.org/10.1145/3383458
