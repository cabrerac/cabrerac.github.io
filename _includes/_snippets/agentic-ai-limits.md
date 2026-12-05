<!-- SLIDES: -->

## Limits

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents fail in ways that are hard to see.</p>
                <ul>
                    <li><b>Hallucination:</b> fluent answers that the data does not support (<a href="https://doi.org/10.1145/3703155" target="_blank" rel="noopener noreferrer">Huang et al., 2025</a>)</li>
                    <li><b>Reproducibility:</b> the same request can give different code (<a href="https://arxiv.org/abs/2506.10204" target="_blank" rel="noopener noreferrer">Paleyes et al., 2025</a>)</li>
                    <li><b>Attribution:</b> in a team of agents, the best method finds the agent behind a failure 53.5% of the time, and the step 14.2% (<a href="https://arxiv.org/abs/2505.00212" target="_blank" rel="noopener noreferrer">Zhang et al., 2025</a>)</li>
                    <li><b>Intellectual debt:</b> answers that work, without anyone knowing why (<a href="https://doi.org/10.1017/9781009207898.014" target="_blank" rel="noopener noreferrer">Zittrain, 2022</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img src="{{ site.url }}/assets/media/images/failure-attribution/fig1-overview.png" alt="Manual vs automated failure attribution of LLM multi-agent systems" style="max-height: 300px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2505.00212" target="_blank">Which Agent Causes Task Failures and When? - (Zhang et al., 2025)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
