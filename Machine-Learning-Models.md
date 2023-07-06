Notable AI/ML models in this domain of applying ML to source code
* DreamCoder: synthesize a DSL program using input and output examples. 
* TF-Coder: uses input/output examples and natural language description as program specifications and generates Python code.
* CodeBERT:  code clone, etc.
* word2vec: AST-based RNNs with pretrained word embeddings
* MulCode: a pretrained transformer model BERT combined with an ASTbased LSTM to encode a code sequence and structure. Evaluated on three classification tasks including clone detection.
* code2vec: a code embedding of abstract syntax tree paths for semantic code search

Code Documentation Generation
* CoTexT (Phan et al., 2021)
* CodeBERT (Feng et al., 2020), 
* PLBART (Ahmad et al., 2021), 
* ProphetNET-X (Qi et al., 2021)

# Representative Models as of June, 2023

| Model Name | Released | Size | Training data Type | Size | Token Limit | Avail. |
|-------|-------|-------|-------|-------|-------|-------|
| BERT | 2018/10 | 340M | Text | 3.5B words | 512 | Weights |
| CodeBERT | 2020/11 | 125M | Mixed | 2.1M(bimodal)<br>6.4M (unimodal) | 512 | Weights |
| Megatron | 2021/04 | 1T | Text | 174 GB | 512 | Weights |
| GraphCodeBERT | 2021/05 | 110M | Code | 2.3M functions | 512 | Weights |
| CodeT5 | 2021/11 | 770M | Code | 8.35M instances | 512 | Weights |
| GPT-3 | 2022/03/15 | 175B | Mixed | 500B tokens | 4096 | Weights |
| LLaMA | 2023/02/24 | 7~65B | Mixed | 1.4T tokens | 4096 | Weights* |
| GPT-4 | 2023/03/14 | 1T | Mixed | undisclosed | 8k/32k | API* |
| BARD | 2023/03/21 | 1.6B | Mixed | 1.56T words | 1000 | API |
| Cerebras-GPT | 2023/03/28 | 0.11~13B | Text | 800 GB | 2048 | Weights |
| Dolly 2.0 | 2023/04/12 | 3~12B | Text | 15k instr./resp. | 2048 | Weights |
| StarCoder | 2023/05/4 | 15B | Code | 1T tokens | 8192 | Weights |
| StarChat-Alpha | 2023/05/4 | 16B | Code | 31k instr./resp. | 8192 | Weights |

MPT-30B: context length of 8192.

StableLM-Alpha: context length of 4096

XGen-7B : 2023/06, [Long Sequence Modeling with XGen: A 7B LLM Trained on 8K Input Sequence Length](https://blog.salesforceairesearch.com/xgen/)

# Pain points for users to find a suitable model

many features need to match user requirements
* model architectures: decoder, encoder, encoder-decoder
* pretraining datasets:  the programming languages users want to use may not be in the datasets
* size limit: too large to fit into users' environment: APIs may be a workaround

# Code Generation/Program Synthesis
* CodeT5: https://github.com/salesforce/CodeT5, CodeT5 is a new pre-trained encoder-decoder model for programming languages, which is pre-trained on 8.35M functions in 8 programming languages (Python, Java, JavaScript, PHP, Ruby, Go, C, and C#). In total, it achieves state-of-the-art results on 14 sub-tasks in a code intelligence benchmark - [CodeXGLUE](https://github.com/microsoft/CodeXGLUE).
  * Y. Wang, W. Wang, S. R. Joty, and S. C. H. Hoi. CodeT5: Identifier-aware unified pre-trained encoder-decoder models for code understanding and generation. In EMNLP (1), pages 8696–8708. Association for Computational Linguistics, 2021.
  * "CodeT5 [Wang et al., 2021] is a multi-lingual code-aware language model pretrained on large-scale source code corpora curated from Github. With a unified encoder-decoder architecture, CodeT5 achieves state-of-the-art performance in a wide range of code intelligence tasks in the CodeXGLUE benchmark [Lu et al., 2021] including both code understanding and generation tasks. " from CodeRL'2022
* CodeRL: based on CodeT5, with added reinforcement learning, https://arxiv.org/abs/2207.01780 
* PanGu-Coder: Program Synthesis with Function-Level Language Modeling, https://arxiv.org/abs/2207.11280 
* AlphaCode: Deepmind’s encoder-decoder model to generate source code from natural language code competition problems https://www.science.org/doi/10.1126/science.abq1158  

# References

https://github.com/eugeneyan/open-llms