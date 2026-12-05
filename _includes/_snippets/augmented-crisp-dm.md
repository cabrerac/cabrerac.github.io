<!-- SLIDES: -->

## CRISP-DM

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The six phases of CRISP-DM do not change (<a href="https://www.cs.unibo.it/~montesi/CBD/Beatriz/10.1.1.198.5133.pdf" target="_blank" rel="noopener noreferrer">Wirth and Hipp, 2000</a>). What changes is who does each step.</p>
                <ul>
                    <li><b>The phases:</b> business understanding, data understanding, data preparation, modeling, evaluation, and deployment</li>
                    <li><b>The data:</b> at the centre, read and changed by every phase</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-1.svg" alt="The six phases around the data" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## CRISP-DM

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents can already do the middle of the process.</p>
                <ul>
                    <li><b>Data preparation:</b> an LLM writes new features for a table from a description of the data, and improved 11 of 14 datasets (<a href="https://arxiv.org/abs/2305.03403" target="_blank" rel="noopener noreferrer">Hollmann et al., 2023</a>)</li>
                    <li><b>Data to model:</b> a data science agent plans, codes, and runs the steps (<a href="https://arxiv.org/abs/2402.18679" target="_blank" rel="noopener noreferrer">Hong et al., 2024</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-2.svg" alt="Agents in the middle phases" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## CRISP-DM

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Business understanding, evaluation, and deployment stay with a person.</p>
                <ul>
                    <li><b>The question:</b> what the label means, and what success is</li>
                    <li><b>The check:</b> a label hidden in a column makes a model look good. Leakage has been found in studies from 17 fields (<a href="https://doi.org/10.1016/j.patter.2023.100804" target="_blank" rel="noopener noreferrer">Kapoor and Narayanan, 2023</a>)</li>
                    <li><b>The decision:</b> whether to use the result</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-3.svg" alt="People at the ends of the process" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

## CRISP-DM

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Data science work moves from writing each step to asking, checking, and judging.</p>
                <ul>
                    <li><b>Education:</b> data scientists move from writing code to assessing and directing the analyses that AI does (<a href="https://arxiv.org/abs/2307.02792" target="_blank" rel="noopener noreferrer">Tu et al., 2023</a>)</li>
                    <li><b>Systems:</b> machine learning systems in the real world work better when they are designed around their data (<a href="https://doi.org/10.1145/3769292" target="_blank" rel="noopener noreferrer">Cabrera et al., 2025</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/crisp-dm-agents-3.svg" alt="People at the ends of the process" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
