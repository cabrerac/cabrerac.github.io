<!-- SLIDES: -->

## Measurement

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Start from a goal, not from a metric (<a href="https://www.cs.umd.edu/projects/SoftEng/ESEG/papers/gqm.pdf" target="_blank" rel="noopener noreferrer">Basili et al., 1994</a>).</p>
                <ul>
                    <li><b>Goal:</b> what we want to learn, such as whether the agents cut the time to build a requirement</li>
                    <li><b>Questions:</b> how long does a requirement take by hand, and with agents, and what does it cost?</li>
                    <li><b>Metrics:</b> hours logged, review rounds, and tokens and spend per group</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/gqm.svg" alt="One goal, two questions, and four metrics" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Metrics

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>Productivity is not one number. Measure several dimensions together (<a href="https://doi.org/10.1145/3454122.3454124" target="_blank" rel="noopener noreferrer">Forsgren et al., 2021</a>, <a href="https://itrevolution.com/product/accelerate/" target="_blank" rel="noopener noreferrer">Forsgren et al., 2018</a>).</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Dimension</th><th>Example metric</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Time</td><td>hours to build a requirement</td></tr>
                        <tr><td>Quality</td><td>defects found by tests and by review</td></tr>
                        <tr><td>Rework</td><td>fix commits after review</td></tr>
                        <tr><td>Review</td><td>review rounds for each change</td></tr>
                        <tr><td>Delivery</td><td>lead time for changes, and change failure rate</td></tr>
                        <tr><td>LLM cost</td><td>tokens and spend per group</td></tr>
                        <tr><td>Trust</td><td>how often people accept the output</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>

## Design

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A comparison needs a baseline. Here, each group builds two requirements by hand and compares them with the AI-assisted path.</p>
                <ul>
                    <li><b>Baseline:</b> the same requirements built by hand, with a time log</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/impact-comparison-1.svg" alt="Impact comparison, step 1" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Design

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A comparison needs a baseline. Here, each group builds two requirements by hand and compares them with the AI-assisted path.</p>
                <ul>
                    <li><b>Baseline:</b> the same requirements built by hand, with a time log</li>
                    <li><b>AI-assisted:</b> the same requirements built with the agents, with the effort and the tokens read from the records</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/impact-comparison-2.svg" alt="Impact comparison, step 2" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Design

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A comparison needs a baseline. Here, each group builds two requirements by hand and compares them with the AI-assisted path.</p>
                <ul>
                    <li><b>Baseline:</b> the same requirements built by hand, with a time log</li>
                    <li><b>AI-assisted:</b> the same requirements built with the agents, with the effort and the tokens read from the records</li>
                    <li><b>Comparison:</b> time, quality, effort, and LLM cost on both paths, and the threats written down</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/impact-comparison-3.svg" alt="Impact comparison, step 3" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
