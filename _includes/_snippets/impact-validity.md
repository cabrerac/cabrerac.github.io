<!-- SLIDES: -->

## Validity

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>Every comparison has threats to its validity. Write them down (<a href="https://doi.org/10.1007/978-3-642-29044-2" target="_blank" rel="noopener noreferrer">Wohlin et al., 2012</a>).</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Threat</th><th>In a hand versus AI comparison</th><th>What to do</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Internal</td><td>the second build is easier, because we learned from the first</td><td>swap the order, or use different requirements</td></tr>
                        <tr><td>Construct</td><td>hours logged may not be the real effort</td><td>log time as you go, and count review rounds too</td></tr>
                        <tr><td>Conclusion</td><td>two requirements are a small sample</td><td>report the numbers, and avoid strong claims</td></tr>
                        <tr><td>External</td><td>a student project is not a company</td><td>say where the result may hold</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>

## Reproducibility

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The same request can give different code (<a href="https://arxiv.org/abs/2506.10204" target="_blank" rel="noopener noreferrer">Paleyes et al., 2025</a>).</p>
                <ul>
                    <li><b>Runs:</b> repeat each AI-assisted step more than once</li>
                    <li><b>Versions:</b> record the model, the prompt, and the date</li>
                    <li><b>Records:</b> keep the agent records, so others can see what happened</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img src="{{ site.url }}/assets/media/images/prompt-variability.png" alt="Prompt Variability" style="max-height: 380px; max-width: 100%; width: auto; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2506.10204">Code Roulette: How Prompt Variability Affects LLM Code Generation (Paleyes et al., 2025)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
