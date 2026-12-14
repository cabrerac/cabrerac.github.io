<!-- SLIDES: -->

## Pipeline

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>The running example: agents in SDLC roles build a meeting-notes to action tracker.</p>
                <ul>
                    <li><b>Requirements:</b> reads the meeting notes and writes R1 to R3</li>
                    <li><b>Developer:</b> writes the tracker in Python</li>
                    <li><b>Tester:</b> writes tests for each requirement</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/action-pipeline-1.svg" alt="Notes, requirements, developer, tester, and tracker" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Pipeline

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>The running example: agents in SDLC roles build a meeting-notes to action tracker.</p>
                <ul>
                    <li><b>Requirements:</b> reads the meeting notes and writes R1 to R3</li>
                    <li><b>Developer:</b> writes the tracker in Python</li>
                    <li><b>Tester:</b> writes tests for each requirement</li>
                    <li><b>Loop:</b> the tester sends the code back when tests fail</li>
                    <li><b>Human check:</b> a person compares the tracker with the expected actions</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/action-pipeline-2.svg" alt="The tester loop and a person before the tracker" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
