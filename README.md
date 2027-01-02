<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <img src="./assets/hero-light.svg" alt="Taiheng Pan. I help language models learn better, and help agents remember what matters." width="100%" />
</picture>

<p align="center">
  <a href="https://taihengpan.com"><img src="https://img.shields.io/badge/Website-taihengpan.com-2563EB?style=for-the-badge" alt="taihengpan.com" /></a>
  <a href="https://huggingface.co/Purdy0228"><img src="https://img.shields.io/badge/Hugging_Face-Purdy0228-FFD21E?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" /></a>
  <a href="https://github.com/NoetixAI"><img src="https://img.shields.io/badge/NoetixAI-organization-1f2328?style=for-the-badge&logo=github&logoColor=white" alt="NoetixAI" /></a>
</p>

<h3 align="center">Hi, I'm Taiheng. I make the best.</h3>

<p align="center">
  I work on reinforcement learning for LLMs, memory for long-running agents, and evaluation that holds up under a second look.<br>
  One paper published in TMLR, one accepted at AAMAS 2027. Every project below ships with code you can run today.
</p>

## <img src="./assets/mark-papers.svg" width="26" height="26" align="center" alt="" /> Papers

<p align="center">
  <a href="https://warwick.ac.uk/fac/sci/dcs/aamas2027/"><img src="./assets/logo-aamas2027.png" width="28%" alt="AAMAS 2027, Ha Noi" /></a>&nbsp;
  <a href="https://jmlr.org/tmlr/"><img src="./assets/logo-tmlr.png" width="28%" alt="Transactions on Machine Learning Research" /></a>&nbsp;
  <a href="https://huggingface.co/papers/2612.31967"><img src="./assets/logo-huggingface.png" width="28%" alt="Hugging Face" /></a>
</p>

- **[Same State, Different Decision: Order Sensitivity in Tool-Calling LLM Agents](https://github.com/pth2002/swap-test)** <a href="https://warwick.ac.uk/fac/sci/dcs/aamas2027/"><img src="https://img.shields.io/badge/AAMAS_2027-accepted-2563EB?style=flat-square" alt="Accepted at AAMAS 2027" align="center" /></a> <a href="https://github.com/pth2002/swap-test"><img src="https://img.shields.io/badge/code-1f2328?style=flat-square&logo=github&logoColor=white" alt="Code on GitHub" align="center" /></a><br>Same two tool calls, opposite order, and the agent can fail. The swap test catches it: 30 of 233 outcomes changed for one model, against 1 for a plain rerun.

- **[Correcting Selection Bias in Oracle Routing Headroom for Conversational Memory Retrieval](https://github.com/pth2002/shuffle-axis-null)** <a href="https://openreview.net/forum?id=6yR2QUf51I"><img src="https://img.shields.io/badge/TMLR-published-112467?style=flat-square" alt="Published in TMLR, on OpenReview" align="center" /></a> <a href="https://github.com/pth2002/shuffle-axis-null"><img src="https://img.shields.io/badge/code-1f2328?style=flat-square&logo=github&logoColor=white" alt="Code on GitHub" align="center" /></a><br>Pure noise in, a gain out. The shuffle-axis null exposes it: an apparent 0.069 MRR gain on LoCoMo drops to −0.003.

- **[Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://github.com/NoetixAI/awesome-org-agi)** <a href="https://huggingface.co/papers/2612.31967"><img src="https://img.shields.io/badge/HF_Daily_Papers-reached_%231-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Reached #1 on Hugging Face Daily Papers" align="center" /></a> <a href="https://arxiv.org/abs/2612.31967"><img src="https://img.shields.io/badge/arXiv-2612.31967-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2612.31967" align="center" /></a><br>Most AI agent teams are a temporary group chat. This paper lays out how to build one that lasts as an organization, with an analysis of 210 agent architectures and benchmarks.

## <img src="./assets/mark-built.svg" width="26" height="26" align="center" alt="" /> What I've built

- **[Probe the Harness](https://github.com/pth2002/probe-the-harness)** <a href="https://arxiv.org/abs/2610.02911"><img src="https://img.shields.io/badge/arXiv-2610.02911-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2610.02911" align="center" /></a> <a href="https://pypi.org/project/probe-the-harness/"><img src="https://img.shields.io/pypi/v/probe-the-harness?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI probe-the-harness" align="center" /></a><br>Four silent bugs can crown the wrong RL method. PTH catches them, starting with one command on your verl logs. Validated on 156 real training logs.

- **[RL Method Tracker](https://github.com/pth2002/rl-method-tracker)** <a href="https://arxiv.org/abs/2610.28027"><img src="https://img.shields.io/badge/arXiv-2610.28027-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2610.28027" align="center" /></a> <a href="https://huggingface.co/datasets/Purdy0228/rl-method-tracker"><img src="https://img.shields.io/badge/Hugging_Face-dataset-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face dataset" align="center" /></a><br>Of 1,598 RL training methods on arXiv, 37 reached the code of a major open-source framework. Updated every week, with the dataset hosted at the invitation of the Hugging Face open-source team.

- **[ConvMemory](https://github.com/pth2002/ConvMemory)** <a href="https://arxiv.org/abs/2605.28062"><img src="https://img.shields.io/badge/arXiv-2605.28062-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2605.28062" align="center" /></a> <a href="https://huggingface.co/Purdy0228/ConvMemory-LoCoMo-MPNet"><img src="https://img.shields.io/badge/Hugging_Face-checkpoint-FFD21E?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face checkpoint" align="center" /></a> <a href="https://pypi.org/project/convmemory/"><img src="https://img.shields.io/pypi/v/convmemory?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI convmemory" align="center" /></a><br>A 14 MB reranker for agent memory, 68 times faster than mxbai-rerank-large with 98% of its MRR on LoCoMo. It beats both BGE cross-encoders.

- **[repofit](https://github.com/pth2002/repofit)** <a href="https://pypi.org/project/repofit/"><img src="https://img.shields.io/pypi/v/repofit?style=flat-square&color=2563EB&logo=pypi&logoColor=white&label=PyPI" alt="PyPI repofit" align="center" /></a> <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.pth2002/repofit"><img src="https://img.shields.io/badge/MCP_Registry-repofit-1FB5A6?style=flat-square" alt="MCP Registry" align="center" /></a><br>Reads what your coding agents already know about you and picks the GitHub projects you will actually use. No API key needed, and 618 downloads in its first month.

- **[FinPilot](https://github.com/pth2002/FinPilot)**<br>Qwen2.5-3B turned into an A-share investing assistant with SFT and DPO. A GPT-4o judge picked the DPO version 74% of the time.

- **[BiLegalContract-RAG-Tool](https://github.com/pth2002/BiLegalContract-RAG-Tool)**<br>A contract assistant for Chinese, English or both. Clause-aware retrieval lifted Chinese Recall@5 by 93%.

## <img src="./assets/mark-stack.svg" width="26" height="26" align="center" alt="" /> Toolbox

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-icons-dark.svg" />
    <img src="./assets/stack-icons-light.svg" alt="Python, PyTorch, Hugging Face, FastAPI, TypeScript, React, Vite, PostgreSQL, Docker, Linux, Git, GitHub, GitHub Actions, LaTeX and R" width="624" />
  </picture>
</p>

## <img src="./assets/mark-year.svg" width="26" height="26" align="center" alt="" /> A year of building

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pth2002/pth2002/output/contributions-dark.svg" />
  <img src="https://raw.githubusercontent.com/pth2002/pth2002/output/contributions-light.svg" alt="A year of contributions, with a snake eating its way through every active day." width="100%" />
</picture>

<p align="center"><sub>Redrawn every day by GitHub Actions from my contribution calendar.</sub></p>
