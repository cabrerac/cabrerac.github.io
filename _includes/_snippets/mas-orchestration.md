<!-- SLIDES: -->

## Orchestration

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p><b>Orchestration</b> decides which agent acts next, with what input, and when the work stops.</p>
                <ul>
                    <li><b>Sequence:</b> each agent hands its output to the next</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/orchestration-1.svg" alt="Orchestration, step 1" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Orchestration

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p><b>Orchestration</b> decides which agent acts next, with what input, and when the work stops.</p>
                <ul>
                    <li><b>Sequence:</b> each agent hands its output to the next</li>
                    <li><b>Lead and specialists:</b> a lead splits the task and collects the results</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/orchestration-2.svg" alt="Orchestration, step 2" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Orchestration

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p><b>Orchestration</b> decides which agent acts next, with what input, and when the work stops.</p>
                <ul>
                    <li><b>Sequence:</b> each agent hands its output to the next</li>
                    <li><b>Lead and specialists:</b> a lead splits the task and collects the results</li>
                    <li><b>Loop:</b> a reviewer sends the work back until it passes</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/orchestration-3.svg" alt="Orchestration, step 3" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## LangGraph

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><a href="https://github.com/langchain-ai/langgraph" target="_blank" rel="noopener noreferrer">LangGraph</a> builds an orchestration as a graph.</p>
                <ul>
                    <li><b>State:</b> the data that every node reads and updates</li>
                    <li><b>Nodes:</b> functions, one for each agent</li>
                    <li><b>Edges:</b> which node runs next</li>
                    <li><b>Conditional edges:</b> a function reads the state and picks the next node</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/langgraph-graph.svg" alt="A graph with a developer, a tester, and a loop back" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## LangGraph

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    requirements: str
    code: str
    verdict: str

graph = StateGraph(State)
graph.add_node("developer", write_tracker)
graph.add_node("tester", test_tracker)
graph.add_edge(START, "developer")
graph.add_edge("developer", "tester")
graph.add_conditional_edges("tester", route,
    {"fix": "developer", "done": END})
app = graph.compile()
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The graph for the developer and the tester.</p>
                <ul>
                    <li><b>State:</b> the requirements, the code, and the verdict</li>
                    <li><b>Edges:</b> start, developer, tester</li>
                    <li><b>Loop:</b> the tester sends the code back until the tests pass</li>
                </ul>
            </div>
        </div>
    </div>
</div>

## LangGraph

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Each node is a function. It reads the state, calls the model, and returns what it changed.</p>
                <ul>
                    <li><b>Prompt:</b> a template for the role</li>
                    <li><b>Model:</b> the same call for every agent</li>
                    <li><b>Route:</b> a plain function, so the loop is easy to test</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
def write_tracker(state: State) -> dict:
    messages = [
        {"role": "system", "content": ROLES["developer"]},
        {"role": "user", "content": state["requirements"]},
    ]
    reply = llm("developer", messages)
    return {"code": code_block(reply)}

def route(state: State) -> str:
    if state["verdict"] == "ok":
        return "done"
    return "fix"
```
</div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
