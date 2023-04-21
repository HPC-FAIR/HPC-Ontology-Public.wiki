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

| Dataset | # Tasks | # Instructions | Language | Collection Method | Usage | Access | Verified? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PromptSource (Bach et al., 2022) | 180 | 2,085 | English | Mixed | Instruct. Tuning | Open | Yes |
| P3 (Sanh et al., 2021) | 270 | 2,073 | English | Mixed | Instruct. Tuning | Open | Yes |
| xP3 (Muennighoff et al., 2022) | 83 | - | Multilingual | Mixed | Instruct. Tuning | Open | No |
| Natural Instruct v1 (Mishra et al., 2022) | 61 | 61 | English | Existing | Instruct. Tuning | Open | Yes |
| Super-Natural-Instruct v2 (Wang et al., 2022b) | 1,616 | 1,616 | Multilingual | Mixed | Instruct. Tuning | Open | Yes |
| CrossFit (Ye et al., 2021) | 160 | - | English | Existing | Instruct. Tuning | Open | Yes |
| FLAN (Wei et al., 2021) | 62 | 620 | English | Existing | Instruct. Tuning | Open | Yes |
| ExMix (Aribandi et al., 2021) | 107 | 107 | English | Existing | Instruct. Tuning | Open | - |
| UnifiedSKG (Xie et al., 2022) | 21 | 21 | English | Existing | Instruct. Tuning | Open | Yes |
| MetaICL (Min et al., 2021) | 142 | - | English | Existing | Instruct. Tuning | Open | Yes |
| InstructGPT (Ouyang et al., 2022) | - | 112,801 | English | Human Annotated | RLHF, Instruct. Tuning | Closed | Yes |
| FLAN Collection 2022 (Chung et al., 2022; Longpre et al., 2023) | 1,836 | 18,360 | English | Existing | Instruct. Tuning | Open | No |
| OPT-IML Bench (Iyer et al., 2022a) | 1,667 | 3,128 | English | Existing | Instruct. Tuning | Open | Yes |
| GLM-130B (Zeng et al., 2023) | 74 | - | Multilingual | Existing | Instruct. Tuning | Open | Yes |
| Self-Instruct (Wang et al., 2022a) | 175 | 52,445 | English | Model Generated |  Instruct.  Tuning | Open | No |
| Unnatural Instructions (Honovich et al., 2022) | - | 240,000 | English | Model Generated | Instruct. | Tuning | Open | No |
| Alpaca (Taori et al., 2023) | 175 | 51,942 | English | Model Generated | Instruct. Tuning | Open | No |
| OIG (AI, 2021) | 30 | 43M | English | Mixed | Instruct. Tuning | Open | No |
| Baize (Xu et al., 2023) | 3 | 100K+ | English | Model Generated |  Chat | Open | No |
| Camel (Guohao et al., 2023) | - | 115K | English | Model Generated |  Instruct. Tuning, Chat | Open | No |
| UltraChat (Ding et al., 2023) | - | 675K | English | Model Generated | Chat | Open | No |
| Dolly (Databricks, 2022) | 7 | 15,000 | English | Human Annotated | Instruct. Tuning | Open | Yes |
| Guanaco-Dataset (JosephusCheung, 2021) | 175 | 534,530 | Multilingual | Mixed | Instruct. Tuning | Open | No |
| ChatLLaMA Chinese-ChatLLaMA (YDli-ai, 2021) | - | - | Multilingual | Mixed | Instruct. Tuning | Open | No |
| GPT-4-LLM (Peng et al., 2023) | 175 | 165K | Multilingual | Model Generated |  RLHF, Instruct. Tuning | Open | No |
| ShareGPT (ShareGPT, 2021) | - | - | Multilingual | Model Generated | Instruct. Tuning, Chat | Closed | Yes |
| SHP (Ethayarajh et al., 2023) | 18 | 385K | English | Existing, Human Annotated |  RLHF, Instruct. Tuning | Open | Yes |
| HH-RLHF (Bai et al., 2022; Anthropic, 2022; Ganguli et al., 2022) | - | 169,550 | English | Mixed | RLHF, Instruct. Tuning | Open | Yes |
| HC3 (Guo et al., 2023) | 12 | 37,175 | Multilingual | Mixed | Instruct. Tuning | Open | Yes |
| Stack-Exchange-Preferences (Lambert et al., 2023) | - | 10M | English | Existing | RLHF, Instruct. Tuning | Open | Yes |
| InstructWild (Xue et al., 2023) | 429 | 104K | Multilingual | Model Generated | Instruct. Tuning | Open | No |

Source: Chinese Open Instruction Generalist: A Preliminary Release, 2023, https://arxiv.org/abs/2304.07987

# References

* [1] A Survey on Artificial Intelligence for Source Code: A Dialogue Systems Perspective, 2022
* [Wang 2000] W. Wang, G. Li, B. Ma, X. Xia and Z. Jin, "Detecting Code Clones with Graph Neural Network and Flow-Augmented Abstract Syntax Tree," 2020 IEEE 27th International Conference on Software Analysis, Evolution and Reengineering (SANER), 2020, pp. 261-271, doi: 10.1109/SANER48275.2020.9054857.