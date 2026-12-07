<!-- SLIDES: -->

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b> (<a href="https://arxiv.org/abs/2402.01680" target="_blank" rel="noopener noreferrer">Guo et al., 2024</a>).</p>
                                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                    <li><b>Direct:</b> only the sender and the recipients see a message, so each agent knows a different part of the conversation</li>
                    <li><b>Shared store:</b> agents publish messages and results to a common pool, and each one reads what it needs from it (<a href="https://arxiv.org/abs/2308.00352" target="_blank" rel="noopener noreferrer">Hong et al., 2024</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-1.svg" alt="One agent sends a message to another" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b> (<a href="https://arxiv.org/abs/2402.01680" target="_blank" rel="noopener noreferrer">Guo et al., 2024</a>).</p>
                                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                    <li><b>Direct:</b> only the sender and the recipients see a message, so each agent knows a different part of the conversation</li>
                    <li><b>Shared store:</b> agents publish messages and results to a common pool, and each one reads what it needs from it (<a href="https://arxiv.org/abs/2308.00352" target="_blank" rel="noopener noreferrer">Hong et al., 2024</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-2.svg" alt="Messages pass along a chain of agents" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## Communication

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents in a multi-agent system coordinate by exchanging <b>messages</b> (<a href="https://arxiv.org/abs/2402.01680" target="_blank" rel="noopener noreferrer">Guo et al., 2024</a>).</p>
                <ul>
                    <li><b>Message:</b> a sender, its recipients, and a content, which is natural language when the agents use LLMs</li>
                    <li><b>Direct:</b> only the sender and the recipients see a message, so each agent knows a different part of the conversation</li>
                    <li><b>Shared store:</b> agents publish messages and results to a common pool, and each one reads what it needs from it (<a href="https://arxiv.org/abs/2308.00352" target="_blank" rel="noopener noreferrer">Hong et al., 2024</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-3.svg" alt="Agents write to and read from a shared store" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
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
                    <li><b>Role-play:</b> two agents, a user and an assistant, solve a task by turns, guided by prompts that fix their roles (<a href="https://arxiv.org/abs/2303.17760" target="_blank" rel="noopener noreferrer">Li et al., 2023</a>)</li>
                    <li><b>Debate:</b> several LLM instances propose answers and debate them over rounds, which improves reasoning and factual accuracy (<a href="https://arxiv.org/abs/2305.14325" target="_blank" rel="noopener noreferrer">Du et al., 2023</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-messages-2.svg" alt="Messages pass along a chain of agents" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
