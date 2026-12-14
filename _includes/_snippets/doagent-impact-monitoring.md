<!-- SLIDES: -->

## Monitoring

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>DOAgent turns the process into data. Each decision is a record, so the impact metrics come from the records, not from memory.</p>
                <ul>
                    <li><b>Time:</b> how long the pipeline takes</li>
                    <li><b>Quality:</b> tests passed, defects, and review rounds</li>
                    <li><b>Cost:</b> model calls, tokens, and spend for each group</li>
                    <li><b>Trace:</b> which records each decision used</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/doagent-architecture.svg" alt="DOAgent architecture" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Monitoring

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
                <p>Each metric has a place in the records.</p>
                <table class="table" style="font-size: 0.75em">
                    <thead>
                        <tr><th>Metric</th><th>Where it comes from</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Time</td><td>a timer around the pipeline run</td></tr>
                        <tr><td>Tests passed and defects</td><td>pytest on the code and tests taken from the developer and tester records</td></tr>
                        <tr><td>Review rounds</td><td>the verdict in the human check decision</td></tr>
                        <tr><td>Agent turns and messages</td><td>agent_update and message records, with their author and audience</td></tr>
                        <tr><td>Tokens and spend</td><td>the usage log of the model client, one row for each call</td></tr>
                        <tr><td>Provenance</td><td>the records that each decision read</td></tr>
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
                <br>

```python
USAGE_LOG = []

def ask(client, model, messages, turn):
    reply = client.chat.completions.create(
        model=model, messages=messages)
    USAGE_LOG.append({"turn": turn,
        "tokens": reply.usage.total_tokens})
    return reply.choices[0].message.content
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Tokens come from the model client, not from DOAgent.</p>
                <ul>
                    <li><b>Log:</b> one row for every model call, with its tokens</li>
                    <li><b>Spend:</b> tokens times the price of the model</li>
                    <li><b>Group:</b> one key per group, so the spend adds up for each group</li>
                </ul>
            </div>
        </div>
    </div>
</div>

## Monitoring

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>After the run, read the records instead of asking the agents.</p>
                <ul>
                    <li><b>Turns:</b> one agent_update record for each decision</li>
                    <li><b>Messages:</b> who wrote to whom</li>
                    <li><b>Tokens:</b> from the usage log of the model calls</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
from collections import Counter

session.close()  # writes the records to files
decisions = session.inspect("agent_update")
messages = session.inspect("message")

turns = Counter(d.actor for d in decisions)
print("turns per agent:", dict(turns))
print("messages:", len(messages))
print("tokens:", sum(r["tokens"] for r in USAGE_LOG))
```
</div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
