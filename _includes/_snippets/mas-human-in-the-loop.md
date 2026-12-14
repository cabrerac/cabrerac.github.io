<!-- SLIDES: -->

## People

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Agents can take SDLC roles. People still decide where it matters.</p>
                <ul>
                    <li><b>Requirements:</b> a person sets the goal and accepts the plan</li>
                    <li><b>Code:</b> a person reviews the change</li>
                    <li><b>Test:</b> a person decides what counts as passing</li>
                    <li><b>Release:</b> a person approves the merge</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-mas-roles-3.svg" alt="People keep the decisions and the agents build the product" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## People

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Not every step needs a person. Decide for each action.</p>
                <ul>
                    <li><b>Automate:</b> low risk and easy to check, such as formatting</li>
                    <li><b>Assist:</b> the agent drafts and a person decides</li>
                    <li><b>Keep:</b> steps someone must answer for, such as a release</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/sdlc-agents-3.svg" alt="The person owns each phase" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Interrupts

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>A graph can stop and wait for a person.</p>
                <ul>
                    <li><b>Checkpoint:</b> the state is saved after each step</li>
                    <li><b>Interrupt:</b> the run stops before a chosen node</li>
                    <li><b>Resume:</b> a person checks the state, edits it if needed, and lets the run go on</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
from langgraph.checkpoint.memory import MemorySaver

app = graph.compile(
    checkpointer=MemorySaver(),
    interrupt_before=["human_check"],
)
config = {"configurable": {"thread_id": "meeting-1"}}

app.invoke({"requirements": reqs}, config)  # stops before the check
print(app.get_state(config).values["code"])
app.invoke(None, config)  # approved, so the run goes on
```
</div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
