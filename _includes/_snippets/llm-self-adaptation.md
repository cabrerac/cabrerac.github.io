<!-- SLIDES: -->

## LLMs

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Recent work puts an LLM inside the feedback loop, as the part that decides (<a href="https://doi.org/10.1145/3686803" target="_blank" rel="noopener noreferrer">Li et al., 2024</a>).</p>
                <ul>
                    <li><b>Why:</b> LLMs read logs, metrics, and text, and can propose an action</li>
                    <li><b>Autonomy:</b> LLMs can support each step of the MAPE-K loop</li>
                    <li><b>People:</b> LLMs can help people supervise the loop, in human-on-the-loop settings</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/llm-loop-1.svg" alt="An LLM helps the Analyse and Plan steps" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## LLMs

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>MSE-K joins Analyse and Plan into one LLM step, Synthesize (<a href="https://doi.org/10.1109/ICSA-C63560.2024.00036" target="_blank" rel="noopener noreferrer">Donakanti et al., 2024</a>).</p>
                <ul>
                    <li><b>Monitor:</b> collect logs and quality-of-service metrics</li>
                    <li><b>Synthesize:</b> the LLM reads them and writes an adaptation decision</li>
                    <li><b>Execute:</b> apply the decision to the system</li>
                    <li><b>Case:</b> GPT-4 managed the SWIM web exemplar with the goal of a low response time, and the average response time stayed stable over the run</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/llm-loop-2.svg" alt="Monitor, Synthesize, and Execute over shared knowledge" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## LLMs

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Teams of agents can run these loops too.</p>
                <ul>
                    <li><b>Each agent:</b> every agent in a multi-agent system runs its own MAPE-K loop with GPT-4 in it (<a href="https://arxiv.org/abs/2307.06187" target="_blank" rel="noopener noreferrer">Nascimento et al., 2023</a>)</li>
                    <li><b>Layers:</b> one layer monitors and executes safely, a reasoning layer generates and verifies plans with agents, and a meta layer records experience to improve the policies (<a href="https://arxiv.org/abs/2512.04702" target="_blank" rel="noopener noreferrer">Pandey et al., 2025</a>)</li>
                    <li><b>Exemplars:</b> evaluated on SWIM and SWITCH against existing baselines (<a href="https://arxiv.org/abs/2512.04702" target="_blank" rel="noopener noreferrer">Pandey et al., 2025</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-3.svg" alt="A lead and three specialists" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## LLMs

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The open problems are the ones we met in this course.</p>
                <ul>
                    <li><b>Cost:</b> every loop iteration is a model call (<a href="https://arxiv.org/abs/2307.06187" target="_blank" rel="noopener noreferrer">Nascimento et al., 2023</a>)</li>
                    <li><b>Interpretability:</b> why did the model choose that action? (<a href="https://arxiv.org/abs/2307.06187" target="_blank" rel="noopener noreferrer">Nascimento et al., 2023</a>)</li>
                    <li><b>Transparency:</b> people supervising the loop need to see what it does (<a href="https://doi.org/10.1145/3686803" target="_blank" rel="noopener noreferrer">Li et al., 2024</a>)</li>
                    <li><b>Guards:</b> bounds, reasons, logs, and a way to revert, as in the action tracker</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/tracker-adaptation-3.svg" alt="The person keeps review and the loop can revert" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
