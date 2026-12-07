<!-- SLIDES: -->

## Multi-Agent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>In an LLM-based multi-agent system, each agent gets a <b>role</b> written in natural language (<a href="https://arxiv.org/abs/2402.01680" target="_blank" rel="noopener noreferrer">Guo et al., 2024</a>).</p>
                <ul>
                    <li><b>Lead:</b> holds the goal and splits it into tasks</li>
                    <li><b>Specialists:</b> each one does one task, with its own instructions and tools, as in AutoGen (<a href="https://arxiv.org/abs/2308.08155" target="_blank" rel="noopener noreferrer">Wu et al., 2024</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-roles-2.svg" alt="The lead sends a task to each specialist" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
