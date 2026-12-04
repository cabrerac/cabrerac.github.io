<!-- SLIDES: -->

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Software engineering is our worked case. A person works in each phase of the life cycle.</p>
                <ul>
                    <li><b>Augmented:</b> a person and an AI share the work</li>
                    <li><b>Automated:</b> the AI works alone</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-1.svg" alt="A person in each phase" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.2139/ssrn.4573321" target="_blank">Navigating the Jagged Technological Frontier - (Dell'Acqua et al., 2023)</a><br><a href="https://doi.org/10.1145/3695988" target="_blank">Large Language Models for Software Engineering: A Systematic Literature Review - (Hou et al., 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>In <b>augmented software engineering</b>, an agent joins each phase.</p>
                <ul>
                    <li><b>Requirements and design:</b> the agent drafts, and the person decides</li>
                    <li><b>Code and test:</b> the agent writes and runs, and the person reviews</li>
                    <li><b>Maintain:</b> the agent proposes fixes, and the person accepts them</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-2.svg" alt="An agent next to each person" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.1145/3695988" target="_blank">Large Language Models for Software Engineering: A Systematic Literature Review - (Hou et al., 2024)</a><br><a href="https://arxiv.org/pdf/2307.07924">ChatDev: Communicative Agents for Software Development - (Qian et al, 2024)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The frontier of what AI does well is jagged.</p>
                <ul>
                    <li><b>Inside it:</b> consultants with AI finished 12% more tasks, 25% faster, and with 40% higher quality</li>
                    <li><b>Outside it:</b> they were 19 percentage points less likely to be right</li>
                    <li><b>So:</b> the person still owns each phase</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-3.svg" alt="The person owns each phase" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://doi.org/10.2139/ssrn.4573321" target="_blank">Navigating the Jagged Technological Frontier - (Dell'Acqua et al., 2023)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Speed depends on the task and on the person.</p>
                <ul>
                    <li><b>A new task:</b> developers with Copilot wrote an HTTP server 55.8% faster</li>
                    <li><b>Their own projects:</b> experienced developers were 19% slower with early-2025 tools, and still felt 20% faster</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-2.svg" alt="An agent next to each person" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2302.06590" target="_blank">The Impact of AI on Developer Productivity: Evidence from GitHub Copilot - (Peng et al., 2023)</a><br><a href="https://arxiv.org/abs/2507.09089" target="_blank">Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity - (Becker et al., 2025)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The code depends on how we ask.</p>
                <ul>
                    <li><b>Prompt variability:</b> small changes in the wording of a prompt change the code an LLM writes, and whether it works</li>
                    <li><b>Users:</b> the same task, asked by people with different backgrounds, gives different programs</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/prompt-variability.png" alt="Prompt Variability" style="max-height: 400px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2506.10204" target="_blank">Code Roulette: How Prompt Variability Affects LLM Code Generation - (Paleyes et al., 2025)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>A model can look right for the wrong reason.</p>
                <ul>
                    <li><b>Noisy tasks:</b> LLMs solve tasks so obfuscated that people cannot read them</li>
                    <li><b>Memorisation:</b> this does not happen on tasks published after their training, which points to memorised answers</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/noisy-results-humans-llms.png" alt="Noisy Results Humans vs LLMs" style="max-height: 400px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2505.23598">LLM Performance for Code Generation on Noisy Tasks (Sendyka et al., 2025)</a></div>
            </div>
        </div>
    </div>
</div>

## Augmentation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>VibeSafe</b> gives people and agents shared project rules.</p>
                <ul>
                    <li><b>Intent first:</b> tenets, requirements, and plans are written before the code</li>
                    <li><b>Humans decide:</b> AIs advise, and a named person owns each decision</li>
                    <li><b>Breadcrumbs:</b> each step leaves a trace that people and agents can follow</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-3.svg" alt="The person owns each phase" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://github.com/lawrennd/vibesafe" target="_blank">VibeSafe: Practices for LLM Co-Created Code Bases - (Lawrence, 2025)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
