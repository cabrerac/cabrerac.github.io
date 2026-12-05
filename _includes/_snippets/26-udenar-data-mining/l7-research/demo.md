<!-- SLIDES: -->

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Four agents with roles run one CRISP-DM process (<a href="https://arxiv.org/abs/2402.01680" target="_blank" rel="noopener noreferrer">Guo et al., 2024</a>, <a href="https://www.cs.unibo.it/~montesi/CBD/Beatriz/10.1.1.198.5133.pdf" target="_blank" rel="noopener noreferrer">Wirth and Hipp, 2000</a>).</p>
                <ul>
                    <li><b>Lead:</b> business understanding, the plan, and the final report with deployment</li>
                    <li><b>Data:</b> data understanding and data preparation</li>
                    <li><b>Model:</b> modeling, with the models it proposes for the task</li>
                    <li><b>Eval:</b> accuracy against the majority class</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-4.svg" alt="The four agents on the six phases" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The task of Lecture 6, from the start.</p>
                <ul>
                    <li><b>The question:</b> from its abstract, should our new colleague read this paper?</li>
                    <li><b>The data:</b> <a href="https://cabrerac.github.io/assets/data/26-udenar-data-mining/nutricion-papers.csv" target="_blank">nutricion-papers.csv</a>, 318 papers from OpenAlex (<a href="https://arxiv.org/abs/2205.01833" target="_blank" rel="noopener noreferrer">Priem et al., 2022</a>)</li>
                    <li><b>Success:</b> beat the majority class on 64 papers kept apart</li>
                    <li><b>The rule:</b> each agent shows its progress and waits for us before it moves on</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-3.svg" alt="A lead and three specialists" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
