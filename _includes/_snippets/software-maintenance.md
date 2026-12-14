<!-- SLIDES: -->

## Maintenance

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Software keeps changing after delivery. <b>Maintenance</b> is the work on it after that point (<a href="https://www.iso.org/standard/80710.html" target="_blank" rel="noopener noreferrer">ISO/IEC/IEEE 14764, 2022</a>).</p>
                <ul>
                    <li><b>Corrective:</b> fix faults found in use</li>
                    <li><b>Adaptive:</b> keep it working when its environment changes</li>
                    <li><b>Perfective:</b> improve its performance or its maintainability</li>
                    <li><b>Preventive:</b> fix latent faults before they cause failures</li>
                </ul>
                <p>The first three types come from <a href="https://doi.org/10.5555/800253.807723" target="_blank" rel="noopener noreferrer">Swanson, 1976</a>.</p>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-maintain.svg" alt="The maintain phase feeds back into requirements" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Maintenance

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>AI-based components need maintenance that code alone does not (<a href="https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems" target="_blank" rel="noopener noreferrer">Sculley et al., 2015</a>, <a href="https://doi.org/10.1145/3533378" target="_blank" rel="noopener noreferrer">Paleyes et al., 2022</a>).</p>
                <ul>
                    <li><b>Data:</b> the inputs drift away from the data the component was built on</li>
                    <li><b>Model:</b> the provider updates or retires the model</li>
                    <li><b>Prompt:</b> a small change in the prompt changes the output</li>
                    <li><b>Debt:</b> glue code, configuration, and feedback loops pile up</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/ai-maintenance.svg" alt="A component with code, a model, a prompt, and data" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
