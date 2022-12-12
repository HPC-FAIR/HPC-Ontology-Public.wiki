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