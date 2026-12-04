<!-- SLIDES: -->

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b>.</p>
                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-1.svg" alt="One agent sends a message to another" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1017/S0269888900008122" target="_blank">Intelligent Agents: Theory and Practice - (Wooldridge and Jennings, 1995)</a><br><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b>.</p>
                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                    <li><b>Direct:</b> only the sender and the recipients see a message, so each agent knows a different part of the conversation</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-2.svg" alt="Messages pass along a chain of agents" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b>.</p>
                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                    <li><b>Direct:</b> only the sender and the recipients see a message, so each agent knows a different part of the conversation</li>
                    <li><b>Shared store:</b> agents publish messages and results to a common pool, and each one reads what it needs from it</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-3.svg" alt="Agents write to and read from a shared store" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2308.00352" target="_blank">MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework - (Hong et al., 2024)</a><br><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Conversation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents can improve an answer by talking to each other.</p>
                <ul>
                    <li><b>Role-play:</b> two agents, a user and an assistant, solve a task by turns, guided by prompts that fix their roles</li>
                    <li><b>Debate:</b> several LLM instances propose answers and debate them over rounds, which improves reasoning and factual accuracy</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-2.svg" alt="Messages pass along a chain of agents" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2303.17760" target="_blank">CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society - (Li et al., 2023)</a><br><a href="https://arxiv.org/abs/2305.14325" target="_blank">Improving Factuality and Reasoning in Language Models through Multiagent Debate - (Du et al., 2023)</a></div>
            </div>
        </div>
    </div>
</div>

## Simulation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents can also simulate people.</p>
                <ul>
                    <li><b>Generative agents:</b> 25 agents live in a small town, with a memory of what they saw, reflections, and plans</li>
                    <li><b>Emergence:</b> one agent wants to host a party, and the invitations spread from agent to agent until guests arrive</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img src="https://upload.wikimedia.org/wikipedia/commons/d/da/Magent-graph-2.gif" alt="Multi-agent" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2304.03442" target="_blank">Generative Agents: Interactive Simulacra of Human Behavior - (Park et al., 2023)</a><br>Two rival teams of agents - Jordan K. Terry, CC BY-SA 4.0, via Wikimedia Commons</div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
