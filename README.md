<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <img src="./assets/hero-light.svg" alt="Taiheng Pan. I help language models learn better, and help agents remember what matters." width="100%" />
</picture>

<p align="center">
  <a href="https://huggingface.co/Purdy0228"><img src="https://img.shields.io/badge/Hugging_Face-Purdy0228-FFD21E?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" /></a>
  <a href="https://github.com/NoetixAI"><img src="https://img.shields.io/badge/NoetixAI-organization-1f2328?style=for-the-badge&logo=github&logoColor=white" alt="NoetixAI" /></a>
</p>

<h3 align="center">Hi, I'm Taiheng. I make the best.</h3>

I work on reinforcement learning for LLMs, memory for long-running agents, and evaluation that holds up under a second look. Every project below ships with code you can run today.

## <img src="./assets/mark-papers.svg" width="26" height="26" alt="" /> Papers

<p>
  <a href="https://warwick.ac.uk/fac/sci/dcs/aamas2027/"><img src="./assets/logo-aamas2027.png" height="92" alt="AAMAS 2027, Ha Noi" /></a>&nbsp;&nbsp;
  <a href="https://jmlr.org/tmlr/"><img src="./assets/logo-tmlr.png" height="92" alt="Transactions on Machine Learning Research" /></a>&nbsp;&nbsp;
  <a href="https://huggingface.co/papers/2612.31967"><img src="./assets/logo-huggingface.png" height="92" alt="Hugging Face Daily Papers" /></a>
</p>

- **[Same State, Different Decision: Order Sensitivity in Tool-Calling LLM Agents](https://github.com/pth2002/swap-test)** <img src="https://img.shields.io/badge/AAMAS_2027-accepted-2563EB?style=flat-square" alt="Accepted at AAMAS 2027" /><br>Same two tool calls, opposite order, and the agent can fail. For one model, the swap changed the outcome on 30 of 233 pairs. A plain rerun changed 1.
- **[Correcting Selection Bias in Oracle Routing Headroom for Conversational Memory Retrieval](https://github.com/pth2002/shuffle-axis-null)** <a href="https://openreview.net/forum?id=6yR2QUf51I"><img src="https://img.shields.io/badge/TMLR-accepted-112467?style=flat-square" alt="Accepted at TMLR, on OpenReview" /></a><br>Feed it pure noise, and a common evaluation still reports a gain. With that illusion removed, a 0.069 MRR gain on LoCoMo becomes −0.003.
- **[Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://github.com/NoetixAI/awesome-org-agi)** <a href="https://arxiv.org/abs/2612.31967"><img src="https://img.shields.io/badge/arXiv-2612.31967-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2612.31967" /></a> <a href="https://huggingface.co/papers/2612.31967"><img src="https://img.shields.io/badge/HF-paper-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face paper page" /></a><br>Reached #1 on Hugging Face Daily Papers. How AI agents can work as a lasting organization instead of a temporary chat, with an analysis of 210 agent architectures and benchmarks.

## <img src="./assets/mark-built.svg" width="26" height="26" alt="" /> What I've built

- **[Probe the Harness](https://github.com/pth2002/probe-the-harness)** <a href="https://arxiv.org/abs/2610.02911"><img src="https://img.shields.io/badge/arXiv-2610.02911-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2610.02911" /></a> <a href="https://pypi.org/project/probe-the-harness/"><img src="https://img.shields.io/pypi/v/probe-the-harness?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI probe-the-harness" /></a><br>My new RL method won every run, so I audited the training harness and found four bugs propping it up. PTH runs the same four checks on your verl logs in one command.
- **[RL Method Tracker](https://github.com/pth2002/rl-method-tracker)** <a href="https://arxiv.org/abs/2610.28027"><img src="https://img.shields.io/badge/arXiv-2610.28027-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2610.28027" /></a> <a href="https://huggingface.co/datasets/Purdy0228/rl-method-tracker"><img src="https://img.shields.io/badge/Hugging_Face-dataset-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face dataset" /></a><br>Which RL post-training methods for language models actually reach open-source training frameworks. Of 1,598 methods on arXiv, 37 reached framework code. The tracker updates every week.
- **[ConvMemory](https://github.com/pth2002/ConvMemory)** <a href="https://arxiv.org/abs/2605.28062"><img src="https://img.shields.io/badge/arXiv-2605.28062-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2605.28062" /></a> <a href="https://huggingface.co/Purdy0228/ConvMemory-LoCoMo-MPNet"><img src="https://img.shields.io/badge/Hugging_Face-checkpoint-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face checkpoint" /></a> <a href="https://pypi.org/project/convmemory/"><img src="https://img.shields.io/pypi/v/convmemory?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI convmemory" /></a><br>A 14 MB reranker for agent memory. On LoCoMo it beats both BGE cross-encoders and lands within 2% of mxbai-rerank-large's MRR while running 68 times faster.
- **[repofit](https://github.com/pth2002/repofit)** <a href="https://pypi.org/project/repofit/"><img src="https://img.shields.io/pypi/v/repofit?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI repofit" /></a> <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.pth2002/repofit"><img src="https://img.shields.io/badge/MCP_Registry-repofit-1FB5A6?style=flat-square" alt="MCP Registry" /></a><br>Reads what your coding agents already know about you and picks the GitHub projects you will actually use. It runs inside your agent as an MCP server, with no API key.
- **[FinPilot](https://github.com/pth2002/FinPilot)**<br>Qwen2.5-3B trained with SFT and then DPO into an A-share investing assistant. A GPT-4o judge preferred its answers 74% of the time.
- **[BiLegalContract-RAG-Tool](https://github.com/pth2002/BiLegalContract-RAG-Tool)**<br>A contract assistant for Chinese, English or both. Clause-aware chunking alone lifted Chinese Recall@5 by 93%.

## <img src="./assets/mark-stack.svg" width="26" height="26" alt="" /> Toolbox

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-icons-dark.svg" />
    <img src="./assets/stack-icons-light.svg" alt="Python, PyTorch, Hugging Face, FastAPI, TypeScript, React, Vite, PostgreSQL, Docker, Linux, Git, GitHub, GitHub Actions, LaTeX and R" width="624" />
  </picture>
</p>

## <img src="./assets/mark-year.svg" width="26" height="26" alt="" /> A year of building

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pth2002/pth2002/output/contributions-dark.svg" />
  <img src="https://raw.githubusercontent.com/pth2002/pth2002/output/contributions-light.svg" alt="A year of contributions, with a snake eating its way through every active day." width="100%" />
</picture>

<p align="center"><sub>Redrawn every day by GitHub Actions from my contribution calendar.</sub></p>
