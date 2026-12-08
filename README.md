# AI engineering roadmap

I'm working through a roadmap from classical ML to building actual LLM apps, between 25 November and 8 December. Every stage gets its own repo with three projects. The first one in each is me building the thing from scratch to understand it, and they get harder from there.

This page is just me keeping track.

Finished: all 21 projects are up.

**Classical ML** in [classical-ml-projects](https://github.com/Ho-Chai-Kwok/classical-ml-projects)

- [x] [AdaBoost from scratch](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/01-adaboost-from-scratch)
- [x] [Imbalanced classification](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/02-imbalanced-classification)
- [x] [Heart disease API](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/03-heart-disease-api)

**Deep learning** in [deep-learning-pytorch](https://github.com/Ho-Chai-Kwok/deep-learning-pytorch)

- [x] [Neural network in numpy](https://github.com/Ho-Chai-Kwok/deep-learning-pytorch/tree/main/01-numpy-neural-net)
- [x] [PyTorch training loop](https://github.com/Ho-Chai-Kwok/deep-learning-pytorch/tree/main/02-pytorch-training-loop)
- [x] [RNN vs LSTM vs transformer](https://github.com/Ho-Chai-Kwok/deep-learning-pytorch/tree/main/03-rnn-vs-transformer)

**Transformers and LLMs** in [transformers-from-scratch](https://github.com/Ho-Chai-Kwok/transformers-from-scratch)

- [x] [BPE tokenizer](https://github.com/Ho-Chai-Kwok/transformers-from-scratch/tree/main/01-bpe-tokenizer)
- [x] [Mini GPT](https://github.com/Ho-Chai-Kwok/transformers-from-scratch/tree/main/02-mini-gpt)
- [x] [Sampling and cost](https://github.com/Ho-Chai-Kwok/transformers-from-scratch/tree/main/03-sampling-and-cost)

**Prompt engineering** in [prompt-engineering-lab](https://github.com/Ho-Chai-Kwok/prompt-engineering-lab)

- [x] [Prompt patterns](https://github.com/Ho-Chai-Kwok/prompt-engineering-lab/tree/main/01-prompt-patterns) - still need to do the API run
- [x] [Structured extraction](https://github.com/Ho-Chai-Kwok/prompt-engineering-lab/tree/main/02-structured-extraction) - still need to do the API run
- [x] [Injection and hallucination](https://github.com/Ho-Chai-Kwok/prompt-engineering-lab/tree/main/03-failure-modes) - still need to do the API run

**RAG** in [rag-from-scratch](https://github.com/Ho-Chai-Kwok/rag-from-scratch)

- [x] [Basic RAG](https://github.com/Ho-Chai-Kwok/rag-from-scratch/tree/main/01-basic-rag) - still need to do the API run
- [x] [Retrieval lab](https://github.com/Ho-Chai-Kwok/rag-from-scratch/tree/main/02-retrieval-lab)
- [x] [PEP chatbot API](https://github.com/Ho-Chai-Kwok/rag-from-scratch/tree/main/03-rag-api) - still need to do the API run

**Agents** in [llm-agents](https://github.com/Ho-Chai-Kwok/llm-agents)

- [x] [Agent loop](https://github.com/Ho-Chai-Kwok/llm-agents/tree/main/01-agent-loop) - still need to do the API run
- [x] [MCP notes server](https://github.com/Ho-Chai-Kwok/llm-agents/tree/main/02-mcp-notes-server)
- [x] [Data analyst agent](https://github.com/Ho-Chai-Kwok/llm-agents/tree/main/03-data-analyst-agent) - still need to do the API run

**Fine-tuning** in [llm-fine-tuning](https://github.com/Ho-Chai-Kwok/llm-fine-tuning)

- [x] [LoRA from scratch](https://github.com/Ho-Chai-Kwok/llm-fine-tuning/tree/main/01-lora-from-scratch)
- [x] [LoRA text classifier](https://github.com/Ho-Chai-Kwok/llm-fine-tuning/tree/main/02-lora-text-classifier)
- [x] [QLoRA instruction tuning](https://github.com/Ho-Chai-Kwok/llm-fine-tuning/tree/main/03-qlora-instruction-tuning) - still need to do the GPU run

## Stuff that surprised me

- Random labels scored 0.795 accuracy when I picked features before cross-validation. Done properly it was 0.510, which is what random should be. ([Imbalanced classification](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/02-imbalanced-classification))
- Logistic regression beat XGBoost on the heart disease data. Didn't expect that. ([Heart disease API](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/03-heart-disease-api))
- A transformer handled a 150-step memory task perfectly, while an RNN and an LSTM were guessing by length 50. ([RNN vs LSTM vs transformer](https://github.com/Ho-Chai-Kwok/deep-learning-pytorch/tree/main/03-rnn-vs-transformer))
- Greedy decoding got stuck repeating itself, temperature 1.5 was gibberish, and top-p fixed most of it. ([Sampling and cost](https://github.com/Ho-Chai-Kwok/transformers-from-scratch/tree/main/03-sampling-and-cost))
- Retrieval went from finding the right chunk 77% of the time to 97%, just by changing how I chunk the docs and adding BM25 and a reranker. ([Retrieval lab](https://github.com/Ho-Chai-Kwok/rag-from-scratch/tree/main/02-retrieval-lab))
- LoRA using about 1% of the parameters beat retraining the last layer. ([LoRA from scratch](https://github.com/Ho-Chai-Kwok/llm-fine-tuning/tree/main/01-lora-from-scratch))
- LoRA got 0.820 against 0.824 for full fine-tuning, and the saved adapter was 3 MB instead of 268 MB. ([LoRA text classifier](https://github.com/Ho-Chai-Kwok/llm-fine-tuning/tree/main/02-lora-text-classifier))

## If you only look at three

The [PEP chatbot API](https://github.com/Ho-Chai-Kwok/rag-from-scratch/tree/main/03-rag-api), the [Data analyst agent](https://github.com/Ho-Chai-Kwok/llm-agents/tree/main/03-data-analyst-agent), and the [Heart disease API](https://github.com/Ho-Chai-Kwok/classical-ml-projects/tree/main/03-heart-disease-api). They're the closest to real work: each one is a proper service with an API, tests and a Dockerfile. I'll add live links once they're deployed.

## Other bits

There's no separate repo for the engineering side (FastAPI, Docker, SQL, async, caching, logging, evals). That's all mixed into the projects. Everything has tests, and the LLM ones run offline with a fake client so they don't cost anything.

A few of the LLM projects still need a proper run with an API key before their numbers go in, and the QLoRA one needs a GPU. I'll fill those in as I go.

Next: getting the three services deployed.
