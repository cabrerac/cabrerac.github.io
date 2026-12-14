<!-- SLIDES: -->

## Demo

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The notebook wraps the Lecture 5 action-tracker pipeline with DOAgent.</p>
                <ul>
                    <li><b>Same pipeline:</b> requirements, developer, tester, and the human check</li>
                    <li><b>Records:</b> each node decides through DOAgent</li>
                    <li><b>Topology:</b> each agent reads only the records it is allowed to see</li>
                    <li><b>Metrics:</b> time, tests passed, defects, review rounds, tokens, and cost</li>
                    <li><b>Offline:</b> saved answers when there is no key</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/action-pipeline-2.svg" alt="The action tracker pipeline" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
