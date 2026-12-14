<!-- SLIDES: -->

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The notebook builds the action tracker with a small LangGraph pipeline of SDLC agents.</p>
                <ul>
                    <li><b>Input:</b> three short meeting notes</li>
                    <li><b>Agents:</b> requirements, developer, and tester</li>
                    <li><b>Graph:</b> one LangGraph node for each role</li>
                    <li><b>Human check:</b> compares the tracker with the expected actions</li>
                    <li><b>Output:</b> the tracker and its tests, run with pytest</li>
                    <li><b>Offline:</b> saved answers when there is no key</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/action-pipeline-2.svg" alt="The tester loop and a person before the tracker" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
