<!-- SLIDES: -->

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next (<a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank" rel="noopener noreferrer">Wang et al., 2024</a>).</p>
                                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                    <li><b>Tool:</b> code, search, or files that the LLM calls to act</li>
                    <li><b>Result:</b> what the tool returns</li>
                    <li><b>Loop:</b> the LLM reasons over the result and acts again, until the goal is met, as in ReAct (<a href="https://arxiv.org/abs/2210.03629" target="_blank" rel="noopener noreferrer">Yao et al., 2023</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-1.svg" alt="A goal and an LLM" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next (<a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank" rel="noopener noreferrer">Wang et al., 2024</a>).</p>
                                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                    <li><b>Tool:</b> code, search, or files that the LLM calls to act</li>
                    <li><b>Result:</b> what the tool returns</li>
                    <li><b>Loop:</b> the LLM reasons over the result and acts again, until the goal is met, as in ReAct (<a href="https://arxiv.org/abs/2210.03629" target="_blank" rel="noopener noreferrer">Yao et al., 2023</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-2.svg" alt="The LLM calls a tool that returns a result" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## Agents

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>An <b>LLM agent</b> uses a large language model to decide what to do next (<a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank" rel="noopener noreferrer">Wang et al., 2024</a>).</p>
                                <ul>
                    <li><b>Goal:</b> a task in natural language, given by a person</li>
                    <li><b>LLM:</b> reads the goal and chooses the next step</li>
                    <li><b>Tool:</b> code, search, or files that the LLM calls to act</li>
                    <li><b>Result:</b> what the tool returns</li>
                    <li><b>Loop:</b> the LLM reasons over the result and acts again, until the goal is met, as in ReAct (<a href="https://arxiv.org/abs/2210.03629" target="_blank" rel="noopener noreferrer">Yao et al., 2023</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/agent-loop-3.svg" alt="The agent loop closes" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
