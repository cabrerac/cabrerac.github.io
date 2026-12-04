<!-- SLIDES: -->

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Four agents, one team, one run of CRISP-DM.</p>
                <ul>
                    <li><b>Lead:</b> business understanding, the plan, and the final report with deployment</li>
                    <li><b>Data:</b> data understanding and data preparation</li>
                    <li><b>Model:</b> modeling, with the models it proposes for the task</li>
                    <li><b>Eval:</b> accuracy against the majority class</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-4.svg" alt="The four agents on the six phases" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://www.cs.unibo.it/~montesi/CBD/Beatriz/10.1.1.198.5133.pdf" target="_blank">CRISP-DM: Towards a Standard Process Model for Data Mining - (Wirth and Hipp, 2000)</a><br><a href="https://arxiv.org/abs/2402.01680" target="_blank">Large Language Model based Multi-Agents: A Survey of Progress and Challenges - (Guo et al., 2024)</a></div>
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
                    <li><b>The data:</b> <a href="https://cabrerac.github.io/assets/data/26-udenar-data-mining/nutricion-papers.csv" target="_blank">nutricion-papers.csv</a>, 318 papers from OpenAlex</li>
                    <li><b>Success:</b> beat the majority class on 64 papers kept apart</li>
                    <li><b>The rule:</b> each agent shows its progress and waits for us before it moves on</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-3.svg" alt="A lead and three specialists" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2205.01833" target="_blank">OpenAlex: A Fully-Open Index of Scholarly Works - (Priem et al., 2022)</a></div>
            </div>
        </div>
    </div>
</div>

## Debrief

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>What each agent did, and what we checked.</p>
                <ul>
                    <li><b>The label:</b> did it follow the rule of Lecture 6?</li>
                    <li><b>The inputs:</b> did the topics column stay out, since the label comes from it?</li>
                    <li><b>The split:</b> did the 64 papers stay apart until evaluation?</li>
                    <li><b>The number:</b> how far above the majority class, 0.69, did it land?</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-4.svg" alt="The four agents on the six phases" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1016/j.patter.2023.100804" target="_blank">Leakage and the Reproducibility Crisis in Machine-Learning-Based Science - (Kapoor and Narayanan, 2023)</a></div>
            </div>
        </div>
    </div>
</div>

## Debrief

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The same steps as the Lecture 6 notebook.</p>
                <ul>
                    <li><b>Fast:</b> the agents wrote and ran the code in minutes</li>
                    <li><b>Ours:</b> the question, the label, the baseline, and the check</li>
                    <li><b>Interactive:</b> each agent showed its progress and waited for us</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-3.svg" alt="A lead and three specialists" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2307.02792" target="_blank">What Should Data Science Education Do with Large Language Models? - (Tu et al., 2023)</a><br><a href="https://doi.org/10.2139/ssrn.4573321" target="_blank">Navigating the Jagged Technological Frontier - (Dell'Acqua et al., 2023)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
