<!-- SLIDES: -->

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The notebook adds a MAPE-K loop to the action tracker from Lecture 5.</p>
                <ul>
                    <li><b>Input:</b> simulated user reviews of the extracted actions</li>
                    <li><b>Monitor:</b> the edit rate of each window</li>
                    <li><b>Analyse and Plan:</b> the LLM decides adapt, keep, or revert, and explains why</li>
                    <li><b>Execute:</b> switch the mode and record the reason</li>
                    <li><b>Offline:</b> saved answers when there is no key</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/tracker-adaptation-2.svg" alt="A MAPE-K loop reads the edits and changes the mode" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
