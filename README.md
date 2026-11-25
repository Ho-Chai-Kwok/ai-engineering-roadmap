# AI engineering roadmap

This is where I track my way from classical machine learning to building and shipping LLM applications. Each stage of the roadmap gets its own repository with two or three projects that get harder as they go: a beginner one to learn the idea from scratch, then intermediate and advanced ones that look more like real work.

Timeline: 25 November to 8 December 2026. Progress: **2 of 21 projects** published.

## The repositories

| # | stage | repository | projects | status |
|---|---|---|---|---|
| 1 | Classical ML | [classical-ml-projects](https://github.com/BDCALL/classical-ml-projects) | AdaBoost from scratch, Imbalanced classification, Heart disease API | 2 of 3 up |
| 2 | Deep learning | deep-learning-pytorch | Neural network in numpy, PyTorch training loop, RNN vs LSTM vs transformer | starts 27 Nov |
| 3 | Transformers and LLMs | transformers-from-scratch | BPE tokenizer, Mini GPT, Sampling and cost | starts 29 Nov |
| 4 | Prompt engineering | prompt-engineering-lab | Prompt patterns, Structured extraction, Injection and hallucination | starts 1 Dec |
| 5 | RAG | rag-from-scratch | Basic RAG, Retrieval lab, PEP chatbot API | starts 2 Dec |
| 6 | Agents | llm-agents | Agent loop, MCP notes server, Data analyst agent | starts 5 Dec |
| 7 | Fine-tuning | llm-fine-tuning | LoRA from scratch, LoRA text classifier, QLoRA instruction tuning | starts 7 Dec |

Engineering skills (Python, APIs, Git, Docker, SQL, evals, logging, cost tracking, caching) aren't a separate repo. They're built into the projects, mapped out [further down](#engineering-skills).

## All 21 projects

Status key: **done** means built, tested, with results in its README. **API run to do** or **GPU run to do** means built and tested offline, but the headline numbers need a run with an API key or a GPU. **planned** means not published yet.

| stage | project | level | date | status |
|---|---|---|---|---|
| Classical ML | [AdaBoost from scratch](https://github.com/BDCALL/classical-ml-projects/tree/main/01-adaboost-from-scratch) | beginner | 25 Nov | done |
| Classical ML | [Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification) | intermediate | 25 Nov | done |
| Classical ML | Heart disease API | advanced | 26 Nov | planned |
| Deep learning | Neural network in numpy | beginner | 27 Nov | planned |
| Deep learning | PyTorch training loop | intermediate | 27 Nov | planned |
| Deep learning | RNN vs LSTM vs transformer | advanced | 28 Nov | planned |
| Transformers and LLMs | BPE tokenizer | beginner | 29 Nov | planned |
| Transformers and LLMs | Mini GPT | intermediate | 29 Nov | planned |
| Transformers and LLMs | Sampling and cost | intermediate | 30 Nov | planned |
| Prompt engineering | Prompt patterns | beginner | 1 Dec | planned |
| Prompt engineering | Structured extraction | intermediate | 1 Dec | planned |
| Prompt engineering | Injection and hallucination | advanced | 1 Dec | planned |
| RAG | Basic RAG | beginner | 2 Dec | planned |
| RAG | Retrieval lab | intermediate | 3 Dec | planned |
| RAG | PEP chatbot API | advanced | 4 Dec | planned |
| Agents | Agent loop | beginner | 5 Dec | planned |
| Agents | MCP notes server | intermediate | 5 Dec | planned |
| Agents | Data analyst agent | advanced | 6 Dec | planned |
| Fine-tuning | LoRA from scratch | beginner | 7 Dec | planned |
| Fine-tuning | LoRA text classifier | intermediate | 7 Dec | planned |
| Fine-tuning | QLoRA instruction tuning | advanced | 7 Dec | planned |

8 December is for deploying the three portfolio projects and tidying up.

## Portfolio projects

The three I'd point an interviewer to first. Each is a service with an API, tests and a Dockerfile.

1. **PEP chatbot API (coming 4 Dec)** - RAG over real documents with hybrid search, a reranker, pgvector, caching, cost tracking, and an eval set graded by an LLM judge for faithfulness and correctness.
2. **Data analyst agent (coming 6 Dec)** - an agent that answers business questions with SQL, with read-only guardrails, memory and a reviewer, evaluated against a plain workflow to show when an agent is actually worth it.
3. **Heart disease API (coming 26 Nov)** - a classical ML pipeline served with FastAPI and Docker, where the honest result was that logistic regression beat XGBoost.

Live URLs: to be added once deployed.

## Results I'm proudest of so far

- A data leakage experiment where random labels scored 0.795 accuracy with leaky feature selection and 0.510 without. ([Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification))

## Roadmap coverage

| roadmap topic | projects |
|---|---|
| AdaBoost, gradient boosting, XGBoost | [AdaBoost from scratch](https://github.com/BDCALL/classical-ml-projects/tree/main/01-adaboost-from-scratch), [Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification), Heart disease API (planned) |
| SVMs | [Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification) |
| Splits, leakage, class imbalance, F1, PR curves | [Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification) |
| Grid search and random search | [Imbalanced classification](https://github.com/BDCALL/classical-ml-projects/tree/main/02-imbalanced-classification) |
| Backprop, gradient descent, Adam | Neural network in numpy (planned) |
| Activations, losses, dropout, batch norm | Neural network in numpy (planned), PyTorch training loop (planned) |
| A PyTorch training loop | PyTorch training loop (planned) |
| CNNs, RNNs, why transformers replaced them | PyTorch training loop (planned), RNN vs LSTM vs transformer (planned) |
| Tokenization, embeddings, attention | BPE tokenizer (planned), Mini GPT (planned) |
| GPT-style generation, pretraining, RLHF | Mini GPT (planned) |
| Temperature, top-p, context windows, token cost | Sampling and cost (planned) |
| System prompts, few-shot, chain of thought | Prompt patterns (planned) |
| JSON output and tool calling | Structured extraction (planned) |
| Hallucination and prompt injection | Injection and hallucination (planned) |
| Embeddings and vector databases | Basic RAG (planned), PEP chatbot API (planned) |
| Chunking, hybrid search, rerankers | Retrieval lab (planned), PEP chatbot API (planned) |
| RAG evaluation | Retrieval lab (planned), PEP chatbot API (planned) |
| Tool use and the agent loop | Agent loop (planned) |
| MCP | MCP notes server (planned) |
| Memory, planning, multi-agent patterns | Data analyst agent (planned) |
| When not to use agents | Data analyst agent (planned) |
| LoRA, QLoRA, Hugging Face Transformers | LoRA from scratch (planned), LoRA text classifier (planned), QLoRA instruction tuning (planned) |
| When to fine-tune vs RAG vs prompting | QLoRA instruction tuning (planned) |

## Engineering skills

| skill | where it shows up |
|---|---|
| Python with type hints and dataclasses | every repo |
| async Python | PEP chatbot API (asyncpg, async Claude client), MCP notes server |
| LLM APIs | prompt engineering, RAG and agents repos, through the Anthropic SDK |
| Building APIs with FastAPI | heart disease API, PEP chatbot API, data analyst agent |
| Docker | heart disease API, PEP chatbot API (with compose and Postgres), data analyst agent |
| SQL | PEP chatbot API (pgvector, full-text search), MCP notes server and analyst agent (SQLite) |
| LLM evals: test sets and LLM-as-judge | prompt engineering, retrieval lab, PEP chatbot API, analyst agent |
| Logging, latency and cost monitoring | heart disease API, PEP chatbot API, every LLM call |
| Caching | PEP chatbot API (TTL and LRU answer cache) |
| Testing | every project has pytest tests; the LLM ones run offline with a fake client |
| Git | this whole thing |

## How I work on each project

1. Build the simplest version from scratch so I understand it.
2. Write down what "good" means as a number before tuning anything.
3. Compare against a simple baseline, and keep the baseline in the write-up even when it wins.
4. Write the README in plain words: what I built, what I measured, what surprised me, what's still missing.
