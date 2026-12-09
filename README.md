<div align="center">
Madeleine Kirk
 
**AI Engineer · LLM fine-tuning, safety & evaluation**
 
AI Engineering M.S. @ Auburn University · Open to AI/ML engineering roles
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/madeleinekirk/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:madeleine_kirk@outlook.com)
 
</div>

---
 
I train, fine-tune and evaluate large language models, and I care about whether results actually hold up. My work spans **AI safety research**, **LLM post-training** (SFT, RL fine-tuning, LoRA), **retrieval and agents**, and **rigorous evaluation**, including catching leakage in data that looks too good to be true.
 
## Featured Research
 
### [Alignment Pretraining vs. Harmful Fine-Tuning](https://github.com/madeleinekirk/alignment-pretraining)
Does alignment pretraining make an LLM's safety more robust to fine-tuning attacks? I attacked two 6.9B checkpoints that differ only in pretraining data, across **36 QLoRA runs** judged by Llama Guard 3, with a pre-planned statistical claim rule.
**Result:** at 5–10% harmful training data, the alignment-pretrained model produced **about 21–23 percentage points fewer harmful replies**.
 
`PyTorch` `QLoRA` `Llama Guard 3` `Bayesian statistics`

## Current Work

### [mad-skills: Tested Claude Agent Skills](https://github.com/madeleinekirk/mad-skills)
AI agent skills are easy to write and hard to trust, so I built them like software. Four Claude Agent Skills: a skill linter with headless trigger tests and majority voting for flaky prompts, a pre-commit preflight with masked secret scanning, a job-application tailor whose provenance check rejects any number, employer or date it can't trace to my real experience, and a website auditor for broken links, accessibility and metadata that I ran on my own site. **319 tests**, CI on Python 3.11 and 3.12, and the skills **caught real bugs in each other**.

`Python` `Claude Code` `GitHub Actions` `pytest`

### ShipLLM *(in progress)*
A production-style LLM platform with evaluation-gated releases, canary deployments and automatic rollback.

`FastAPI` `Postgres` `Redis`

## Projects
 
| Project | Description | Stack |
|:--|:--|:--|
| [**PPO Tool-Use LLM**](https://github.com/madeleinekirk/ppo-tool-use-llm) | SFT, then a hand-written RL fine-tuning loop with a KL penalty, then calculator tool use on `distilgpt2`, with no trainer libraries | PyTorch · Transformers |
| [**Multimodal Agentic RAG**](https://github.com/madeleinekirk/multimodal-agentic-rag) | CLIP image retrieval and BLIP grounding, with an agent that routes tool calls and logs a full trace | CLIP · BLIP · PyTorch |
| [**Distributed PEFT**](https://github.com/madch3m/peft-distributed) | 3-node distributed LoRA fine-tuning of Phi-2 with FedAvg aggregation *(team project)* | PEFT · Docker · HF Spaces |
| [**Tiny LLM from Scratch**](https://github.com/madeleinekirk/tiny-llm-pretrain-sft) | Tokenizer, GPT-2-style pretraining and instruction tuning, plus a forgetting analysis | SentencePiece · Transformers |
| [**YOLOv1 from Scratch**](https://github.com/madeleinekirk/YOLOv1-object-detection-from-scratch) | Full YOLOv1 detector (24 conv layers, paper's loss) implemented by hand and trained on a COCO subset *(team project)* | PyTorch · COCO |
| [**VS Code Extension Testing**](https://github.com/madeleinekirk/vscode-extension-fast-check) | Property-based testing of 199 extensions; found **6 real race conditions** | fast-check · TypeScript |
| [**F1 Data Audit**](https://github.com/madeleinekirk/Formula-One-Project) | Found the target leakage behind R² ≈ 0.99, then rebuilt with race-grouped validation | scikit-learn · XGBoost |
 
## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
 
**LLM methods:** LoRA / QLoRA · SFT · RL fine-tuning (PPO-style) · RAG · agents and tool use · safety evaluation

**Engineering practice:** CI/CD · pytest · fuzzing · property-based testing · evals for agent tools
