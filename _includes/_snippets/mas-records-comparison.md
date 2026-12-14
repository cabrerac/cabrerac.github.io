<!-- SLIDES: -->

## Records

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>Both versions give the same review. What changes is what we can ask afterwards.</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Question</th><th>LangGraph</th><th>LangGraph and DOAgent</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Who said what, and in what order?</td><td>Yes, in the state</td><td>Yes, in the records</td></tr>
                        <tr><td>Which messages could each agent read?</td><td>No. Every agent reads the whole state</td><td>Yes, from the topology and the audience</td></tr>
                        <tr><td>Which records did each decision use?</td><td>No</td><td>Yes, in the provenance of each decision</td></tr>
                        <tr><td>Where does the final answer come from?</td><td>Only the last message</td><td>Yes, in the provenance tree</td></tr>
                        <tr><td>Why did the model write those words?</td><td>No</td><td>No</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
