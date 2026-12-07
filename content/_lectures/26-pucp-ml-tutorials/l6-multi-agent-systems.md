---
author: Christian Cabrera Jojoa
course_code: 26-pucp-ml-tutorials
department: Department of Computer Science and Technology
description: We will finish the course with agents. We will start from large language
  models as services, and see how an agent uses one to decide, act and read the result.
  We will then build multi-agent systems, where agents with roles exchange messages
  through a shared store (DOAgent) after a plain LangGraph version. We will close
  with DOAgent, a data-oriented library that records every decision and message, so
  we can trace who did what and why.
email: chc79@cam.ac.uk
end_time: 1:00 pm
hours: 3
institution: University of Cambridge
layout: lecture
lecture_code: l6-multi-agent-systems
lecture_date: 07/12/2026
notebook_description: "Pr\xE1ctica de sesi\xF3n 6. Cuatro agentes con un modelo del\
  \ proxy de Cambridge revisan el cat\xE1logo de sismos del curso, primero con LangGraph\
  \ y despu\xE9s con LangGraph y DOAgent, y los registros de DOAgent muestran qui\xE9\
  n vio qu\xE9 y por qu\xE9."
notebook_language: es
notebook_title: Sistemas multiagente
permalink: /teaching/26-pucp-ml-tutorials/l6-multi-agent-systems/
position: Assistant Research Professor
session: 6
start_time: 10:00 am
title: Multi-Agent Systems
visible: true
---

<link rel="stylesheet" href="/assets/css/slides.css">
<link rel="stylesheet" href="/assets/css/lecture-article.css">
<div class="lecture-resources">
  <p>
    <a href="/assets/slides/26-pucp-ml-tutorials/l6-multi-agent-systems.html" target="_blank" rel="noopener noreferrer">HTML slides</a> &nbsp;|&nbsp; <a href="https://colab.research.google.com/github/cabrerac/cabrerac.github.io/blob/gh-pages/assets/notebooks/26-pucp-ml-tutorials/l6-multi-agent-systems.ipynb" target="_blank" rel="noopener noreferrer">Notebook - Individual</a>
  </p>
</div>
## Resources

#### Papers and Reports

- [Wooldridge, M., and Jennings, N. R. (1995). Intelligent Agents: Theory and Practice](https://doi.org/10.1017/S0269888900008122)
- [Yao, S., et al. (2023). ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Wang, L., et al. (2024). A Survey on Large Language Model based Autonomous Agents](https://doi.org/10.1007/s11704-024-40231-1)
- [Kwa, T., et al. (2025). Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499)
- [Jimenez, C. E., et al. (2024). SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
- [Hong, S., et al. (2024). Data Interpreter: An LLM Agent for Data Science](https://arxiv.org/abs/2402.18679)
- [Guo, T., et al. (2024). Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://arxiv.org/abs/2402.01680)
- [Wu, Q., et al. (2024). AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [Qian, C., et al. (2024). ChatDev: Communicative Agents for Software Development](https://arxiv.org/abs/2307.07924)
- [Hong, S., et al. (2024). MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework](https://arxiv.org/abs/2308.00352)
- [Li, G., et al. (2023). CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760)
- [Du, Y., et al. (2023). Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325)
- [Hammond, L., et al. (2025). Multi-Agent Risks from Advanced AI](https://arxiv.org/abs/2502.14143)
- [Huang, L., et al. (2025). A Survey on Hallucination in Large Language Models](https://doi.org/10.1145/3703155)
- [Paleyes, A., et al. (2025). Code Roulette: How Prompt Variability Affects LLM Code Generation](https://arxiv.org/abs/2506.10204)
- [Zhang, S., et al. (2025). Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://arxiv.org/abs/2505.00212)
- [Zittrain, J. (2022). Intellectual Debt](https://doi.org/10.1017/9781009207898.014)
- [Choudhury, S., and Sodhi, P. (2025). Better than Your Teacher: LLM Agents that learn from Privileged AI Feedback](https://arxiv.org/abs/2410.05434)
- [Wei, T., et al. (2026). A Survey of Agentic Reasoning for Large Language Models](https://arxiv.org/abs/2601.12538)

#### Web

- [DOAgent](https://github.com/cabrerac/doagent)
- [LangGraph](https://github.com/langchain-ai/langgraph)
