<!-- SLIDES: -->

## Multi-Agent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>A <b>multi-agent system</b> is a group of agents that each decide, and that interact to reach their goals.</p>
                <ul>
                    <li><b>Cooperation:</b> the agents share a goal</li>
                    <li><b>Competition:</b> the agents have rival goals</li>
                    <li><b>Coordination:</b> the agents agree on who does what, and when</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img src="https://upload.wikimedia.org/wikipedia/commons/d/da/Magent-graph-2.gif" alt="Multi-agent" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1017/S0269888900008122" target="_blank">Intelligent Agents: Theory and Practice - (Wooldridge and Jennings, 1995)</a><br><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a><br>Two rival teams of agents - Jordan K. Terry, CC BY-SA 4.0, via Wikimedia Commons</div>
            </div>
        </div>
    </div>
</div>

## Multi-Agent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>In an LLM-based multi-agent system, each agent gets a <b>role</b> written in natural language.</p>
                <ul>
                    <li><b>Lead:</b> holds the goal and splits it into tasks</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-1.svg" alt="A lead agent" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Multi-Agent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>In an LLM-based multi-agent system, each agent gets a <b>role</b> written in natural language.</p>
                <ul>
                    <li><b>Lead:</b> holds the goal and splits it into tasks</li>
                    <li><b>Specialists:</b> each one does one task, with its own instructions and tools</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-2.svg" alt="The lead sends a task to each specialist" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a><br><a href="https://arxiv.org/abs/2308.08155" target="_blank">AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation - (Wu et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Multi-Agent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>In an LLM-based multi-agent system, each agent gets a <b>role</b> written in natural language.</p>
                <ul>
                    <li><b>Lead:</b> holds the goal and splits it into tasks</li>
                    <li><b>Specialists:</b> each one does one task, with its own instructions and tools</li>
                    <li><b>Hand-back:</b> each specialist returns its result, and the lead checks it before the next task</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-3.svg" alt="Each specialist hands its result back" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2308.00352" target="_blank">MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework - (Hong et al., 2024)</a><br><a href="https://arxiv.org/abs/2308.08155" target="_blank">AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation - (Wu et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
