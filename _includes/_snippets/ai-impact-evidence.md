<!-- SLIDES: -->

## Evidence

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Controlled studies do not agree.</p>
                <ul>
                    <li><b>Lab:</b> developers with an AI pair programmer built an HTTP server 55.8% faster (<a href="https://arxiv.org/abs/2302.06590" target="_blank" rel="noopener noreferrer">Peng et al., 2023</a>)</li>
                    <li><b>Field:</b> experienced developers in their own mature projects took 19% longer with AI tools (<a href="https://arxiv.org/abs/2507.09089" target="_blank" rel="noopener noreferrer">Becker et al., 2025</a>)</li>
                    <li><b>Perception:</b> the same developers expected to be 24% faster, and afterwards believed they had been 20% faster (<a href="https://arxiv.org/abs/2507.09089" target="_blank" rel="noopener noreferrer">Becker et al., 2025</a>)</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/impact-evidence.svg" alt="Change in task time with AI" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Evidence

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>Industry reports measure different things.</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Setting</th><th>Result</th><th>Source</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Code migrations at Google</td><td>LLMs reduced the time needed for migrations, in an experience report with no comparison</td><td><a href="https://doi.org/10.1109/ICSE-SEIP66354.2025.00048" target="_blank" rel="noopener noreferrer">Nikolov et al., 2025</a></td></tr>
                        <tr><td>Unit tests for 25 npm packages</td><td>median statement coverage of 70.2%, against 51.3% for an earlier tool</td><td><a href="https://doi.org/10.1109/TSE.2023.3334955" target="_blank" rel="noopener noreferrer">Schäfer et al., 2024</a></td></tr>
                        <tr><td>Improving existing tests at Meta</td><td>75% of tests built, 57% passed reliably, and 25% raised coverage. Engineers accepted 73% of the recommendations</td><td><a href="https://arxiv.org/abs/2402.09171" target="_blank" rel="noopener noreferrer">Alshahwan et al., 2024</a></td></tr>
                        <tr><td>16 developers, 246 tasks in their own projects</td><td>tasks took 19% longer with AI</td><td><a href="https://arxiv.org/abs/2507.09089" target="_blank" rel="noopener noreferrer">Becker et al., 2025</a></td></tr>
                    </tbody>
                </table>
                <p>The answer depends on the task, the people, and what we measure.</p>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
