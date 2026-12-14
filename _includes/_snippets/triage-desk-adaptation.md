<!-- SLIDES: -->

## Adaptation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The triage desk suggests labels and replies. A maintainer accepts, edits, or rejects each one.</p>
                <ul>
                    <li><b>Symptom:</b> maintainers override more and more suggestions</li>
                    <li><b>Signal:</b> the override rate, edits plus rejects, over a window</li>
                    <li><b>Action:</b> tighten the confidence cutoff, or swap the reply template</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/triage-adaptation-1.svg" alt="Issues, suggestions, review, store, and publish" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Adaptation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Step</th><th>In the triage desk</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Monitor</td><td>count overrides in each window</td></tr>
                        <tr><td>Analyse</td><td>rate above a threshold, with a minimum sample and a cool-down</td></tr>
                        <tr><td>Plan</td><td>the next cutoff within bounds, or the next approved template</td></tr>
                        <tr><td>Execute</td><td>log an AdaptationEvent, then apply the change</td></tr>
                        <tr><td>Knowledge</td><td>override counts, current settings, and history</td></tr>
                    </tbody>
                </table>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/triage-adaptation-2.svg" alt="A MAPE-K loop reads decisions and changes the settings" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Adaptation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The loop is a product component, with guards.</p>
                <ul>
                    <li><b>Bounded:</b> it changes only the cutoff and the template</li>
                    <li><b>Logged:</b> every change has an event before it takes effect</li>
                    <li><b>Reversible:</b> the maintainer can revert any adaptation</li>
                    <li><b>Reviewed:</b> human review is never bypassed</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/triage-adaptation-3.svg" alt="The maintainer keeps review and can revert changes" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
