<!-- SLIDES: -->

## DOAgent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
!pip install -q git+https://github.com/cabrerac/doagent.git

from doagent import Session

session = Session.from_config({
    "shared_data": {"type": "file"},
    "scenario_name": "push",
    "output_base": "./output",
    "run_config": {"logging_level": 2},
    "policies": {
        "goal_seek": heuristic_goal_seek,
        "push_block": heuristic_push_block,
    },
})
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>Data-first Principle</b></p>
                <p>Agents communicate through a shared data substrate.</p>
                <ul>
                    <li>Config-driven Session API: one entry point for env, agents, and policies</li>
                    <li>Shared data adapters: InMemory, File (JSONL), MongoDB</li>
                    <li>Logging levels control what is recorded (traces, provenance, reasoning)</li>
                </ul>
            </div>
        </div>
    </div>
</div>

## DOAgent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```json
{
  "id": "au-abc123",
  "timestamp": "2026-03-28T10:00:00Z",
  "actor": "agent_0",
  "kind": "agent_update",
  "payload": {
    "decision": {
      "request": {"inputs": {"observation": {...}}},
      "response": {
        "choice": {"status": "act", "action": 2},
        "reasoning": {"steps": [...]}
      },
      "explanation": "Moved toward landmark."
    }
  },
  "provenance": {"agent": "agent_0", "sources": [...]},
  "accountability": {"owner": "team-a", "policy_id": "pol-1"}
}
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>Data Model</b></p>
                <ul>
                    <li><b>agent_update</b>: decision envelope with request, response (choice + reasoning), and explanation</li>
                    <li><b>outcome</b>: environment state after each step</li>
                    <li><b>trace</b>: cause-effect links between outcomes via agent_updates</li>
                </ul>
                <br>
                <p><b>Logging levels:</b></p>
                <ul>
                    <li>Level 0: agent_update + outcome</li>
                    <li>Level 1: + trace + provenance + accountability</li>
                    <li>Level 2: + explanation + reasoning</li>
                </ul>
            </div>
        </div>
    </div>
</div>

## DOAgent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
from doagent import Session

session = Session.from_config({
    ...
    "topology": {
        "mode": "peer_to_peer",
        "visibility": {
            "agent_0": ["agent_1"],
            "agent_1": ["agent_2"],
        }
    },
})
records = session.visible_records("agent_0",
    kind="agent_update")
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>Decentralisation Principle</b></p>
                <p>Support for heterogeneous communication schemas.</p>
                <ul>
                    <li>Topology: centralised, federated, peer-to-peer</li>
                    <li>Visibility filters which records each agent sees</li>
                    <li>Same agent code runs under any topology: configuration, not code change</li>
                </ul>
            </div>
        </div>
    </div>
</div>

## DOAgent

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <br>

```python
session.register_participant("agent_0",
    capabilities=["map_discovery"])

if energy <= 0:
    session.deregister_participant("agent_0")

participants = session.participation_registry
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>Openness Principle</b></p>
                <p>Agents can join and leave at any time.</p>
                <ul>
                    <li>ParticipationRegistry: register and query which agents are present</li>
                    <li>Capabilities and resources per agent</li>
                    <li>Session-level API for join/leave</li>
                </ul>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
