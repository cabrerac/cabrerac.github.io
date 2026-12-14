<!-- SLIDES: -->

## Adaptation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The action tracker extracts action items from meeting notes. Users review each item and edit the wrong ones.</p>
                <ul>
                    <li><b>Symptom:</b> users edit more and more items</li>
                    <li><b>Signal:</b> the edit rate over a window of reviews</li>
                    <li><b>Action:</b> switch from automatic to confirm all, where every item waits for a person</li>
                    <li><b>Revert:</b> go back to automatic when the edit rate drops</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/tracker-adaptation-1.svg" alt="Notes, tracker, actions, review, and edits" style="max-width: 100%; height: auto;">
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
                        <tr><th>Step</th><th>In the action tracker</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Monitor</td><td>the edit rate of each window of reviews</td></tr>
                        <tr><td>Analyse and Plan</td><td>the LLM compares the rate with the threshold and answers adapt, keep, or revert, with a reason</td></tr>
                        <tr><td>Execute</td><td>change only the mode and record the decision with its reason</td></tr>
                        <tr><td>Knowledge</td><td>the threshold, the mode, and the history of decisions</td></tr>
                    </tbody>
                </table>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/tracker-adaptation-2.svg" alt="A MAPE-K loop reads the edits and changes the mode" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Adaptation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The loop is part of the product, with guards.</p>
                <ul>
                    <li><b>Bounded:</b> it switches between two modes only</li>
                    <li><b>Explained:</b> every decision has a reason a person can read</li>
                    <li><b>Logged:</b> every decision goes into the history, even keep</li>
                    <li><b>Reversible:</b> the loop reverts when the edit rate drops</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/tracker-adaptation-3.svg" alt="The person keeps review and the loop can revert" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
