<!-- SLIDES: -->

## Monitoring

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>AI-based components need the usual monitoring, and more.</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>What</th><th>Traditional component</th><th>AI-based component</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Health</td><td>uptime, errors, and latency</td><td>the same, plus model API errors and timeouts</td></tr>
                        <tr><td>Behaviour</td><td>tests and logs</td><td>output quality, override rate, and drift</td></tr>
                        <tr><td>Change</td><td>code versions</td><td>code, model, prompt, and data versions</td></tr>
                        <tr><td>Cost</td><td>compute</td><td>compute, tokens, and model calls</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>

## Monitoring

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Keep two logs, and keep them apart.</p>
                <ul>
                    <li><b>Records:</b> which agent wrote or reviewed the code, and what it read (development)</li>
                    <li><b>Events:</b> when the product changed its settings, and why (run time)</li>
                    <li><b>Together:</b> trace a behaviour back to the code and to the agent that wrote it</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/two-logs.svg" alt="Agent records and adaptation events, read by one person" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
