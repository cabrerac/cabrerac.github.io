<!-- SLIDES: -->

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>agent</b> perceives its environment and acts on it to reach a goal.</p>
                <ul>
                    <li><b>Autonomy:</b> it acts without a person at each step</li>
                    <li><b>Reactivity:</b> it responds to changes around it</li>
                    <li><b>Proactivity:</b> it takes steps towards its goal</li>
                    <li><b>Social ability:</b> it interacts with people and other agents</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Reinforcement_learning_diagram.svg" alt="Agent and environment" style="max-height: 400px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1017/S0269888900008122" target="_blank">Intelligent Agents: Theory and Practice - (Wooldridge and Jennings, 1995)</a><br>Reinforcement learning diagram - Megajuice, CC0, via Wikimedia Commons</div>
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next.</p>
                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-1.svg" alt="A goal and an LLM" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank">A Survey on Large Language Model based Autonomous Agents - (Wang et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next.</p>
                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                    <li><b>Tool:</b> code, search, or files that the LLM calls to act</li>
                    <li><b>Result:</b> what the tool returns</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-2.svg" alt="The LLM calls a tool that returns a result" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank">A Survey on Large Language Model based Autonomous Agents - (Wang et al., 2024)</a><br><a href="https://arxiv.org/abs/2210.03629" target="_blank">ReAct: Synergizing Reasoning and Acting in Language Models - (Yao et al., 2023)</a></div>
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next.</p>
                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                    <li><b>Tool:</b> code, search, or files that the LLM calls to act</li>
                    <li><b>Result:</b> what the tool returns</li>
                    <li><b>Loop:</b> the LLM reasons over the result and acts again, until the goal is met</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-3.svg" alt="The agent loop closes" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2210.03629" target="_blank">ReAct: Synergizing Reasoning and Acting in Language Models - (Yao et al., 2023)</a></div>
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents have been studied for decades. What is new is that an LLM makes the decisions.</p>
                <ul>
                    <li><b>Reactive:</b> rules from what it perceives to what it does</li>
                    <li><b>Deliberative:</b> a model of the world and a plan</li>
                    <li><b>Hybrid:</b> both, in layers</li>
                    <li><b>LLM-based:</b> goals, plans, and tool calls in natural language</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Reinforcement_learning_diagram.svg" alt="Agent and environment" style="max-height: 400px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1017/S0269888900008122" target="_blank">Intelligent Agents: Theory and Practice - (Wooldridge and Jennings, 1995)</a><br><a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank">A Survey on Large Language Model based Autonomous Agents - (Wang et al., 2024)</a><br>Reinforcement learning diagram - Megajuice, CC0, via Wikimedia Commons</div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
