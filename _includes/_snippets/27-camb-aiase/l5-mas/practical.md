<!-- NOTEBOOK: -->

This demo follows the lecture on multi-agent systems. Three agents in SDLC roles, a requirements agent, a developer agent and a tester agent, build a meeting-notes to action tracker with LangGraph. A human check step compares the tracker with the expected actions. Then we run the tracker and its tests.

Run the cells from top to bottom. At each **Check:**, confirm the `OK` message before you continue.

The proxy key is read from a Colab secret and is never written in the file. If the key or the address is missing, the calls to the service are skipped. Each step then uses a saved answer, and every cell runs the same way.

---

## Installation

Colab already includes most libraries. This cell adds `langgraph` for the agent graph, `openai` to talk to the proxy and `pytest` to run the tracker tests.

```python
%pip install -q langgraph openai pytest
```

## Imports

In the next block we import the libraries used throughout the notebook.

```python
import json  # reads the fixture files
import re  # finds the Python blocks in a message
import subprocess  # runs the tracker tests
import sys  # the Python interpreter that runs pytest
import time  # measures the time of the pipeline
import urllib.request  # downloads the fixtures
from pathlib import Path  # paths of the data and project files

from langchain_core.messages import AIMessage, HumanMessage  # LangGraph messages
from langchain_core.messages import convert_to_openai_messages  # messages to plain dictionaries
from langgraph.graph import END, START, MessagesState, StateGraph  # the graph, its state and its ends
```

---

## Configuration

The cell below holds the settings of the model service and the usage log. These are the only lines to change. Each group stores its own key in Colab secrets under the name `SECRET_NAME`. The key is never written in the notebook or in any file. `MODEL_NAME` and the two prices are placeholders to confirm.

```python
LAB = "L5"  # the demo of this notebook, written in the usage log
BASE_URL = "https://llm.hpc.cam.ac.uk/v1"  # the Cambridge proxy
SECRET_NAME = "SPLINTER_API_KEY"  # the name of the Colab secret that holds the group key
MODEL_NAME = "Qwen/Qwen3.6-35B"  # placeholder, to confirm. The default of the PUCP S5 notebook
PRICE_PER_1K_PROMPT = 0.0  # placeholder price per 1k prompt tokens, to confirm
PRICE_PER_1K_COMPLETION = 0.0  # placeholder price per 1k completion tokens, to confirm
CHARS_PER_TOKEN = 4  # rough estimate used only when the response has no usage field
USAGE_LOG = []  # one entry per model call
CURRENT_PART = "B"  # the part that makes the call, updated by the cells below
CURRENT_TURN = ""  # the turn that makes the call
colab_url = "https://colab.research.google.com/github/mlatcl/aiase/blob/gh-pages/assets/notebooks/l5-mas.ipynb"
print("Open this notebook in Colab:", colab_url)
```

---

## Part A: the meeting notes

The running example of the three demos is a meeting-notes to action tracker. It reads the notes of a meeting and lists the action items, each with an owner and a due date. The fixture `meeting_notes.json` has three short notes written for this demo, with the action items that each note should give. The names are invented.

```python
DATA_URL = "https://raw.githubusercontent.com/mlatcl/aiase/gh-pages/assets/data/"
DATA_DIR = Path("meeting_data")  # local copy of the fixtures
DATA_DIR.mkdir(exist_ok=True)


def load_fixture(name):
    """Read one fixture file as text.

    Args:
        name: File name, for example "meeting_notes.json".

    Returns:
        The file content as text.
    """
    local = Path("assets/data/27-camb-aiase") / name  # a copy inside the cloned course repository
    if local.exists():
        return local.read_text(encoding="utf-8")
    target = DATA_DIR / name
    if not target.exists():
        urllib.request.urlretrieve(DATA_URL + name, target)  # the aiase gh-pages copy
    return target.read_text(encoding="utf-8")


fixture = json.loads(load_fixture("meeting_notes.json"))  # notes and expected action items
NOTES = fixture["notes"]
EXPECTED = fixture["expected"]
for note in NOTES:
    print(note["id"], "|", note["title"], "| lines:", len(note["text"].strip().splitlines()), "| expected actions:", len(EXPECTED[note["id"]]))
print()
print(NOTES[0]["text"])
```

**Check:**

```python
assert len(NOTES) == 3  # three meeting notes
assert all(note["id"] in EXPECTED for note in NOTES)  # every note has its expected actions
print("The meeting notes and the expected actions. OK")
```

---

## Part B: the model and the saved answers

The agents use a model as a service. Our program is the client. It builds a request and reads the response. The weights stay on the server.

The Cambridge proxy speaks the same protocol as OpenAI. Its address, the secret name and the model are set in the configuration cell near the top. In Colab, each group creates a secret named `SPLINTER_API_KEY` with its own key.

### The key and the client

`read_key` asks the Colab secret store for the key and does not print it. With the key and `BASE_URL` we build the client. If the key or the address is missing, `client` stays None and the cells below do not call the server.

```python
def read_key(name):
    """Read the key from the Colab secrets.

    Args:
        name: Name of the secret.

    Returns:
        The key, or None if Colab does not have that secret.
    """
    try:
        from google.colab import userdata  # only exists inside Colab
    except ImportError:
        return None
    try:
        return userdata.get(name)  # reads the secret and does not show it
    except Exception:
        return None


key = read_key(SECRET_NAME)
client = None  # stays None without the proxy, and the calls below are skipped
if not BASE_URL or not key:
    print("No proxy or no key. The calls to the model service are skipped.")
else:
    from openai import OpenAI

    client = OpenAI(api_key=key, base_url=BASE_URL)  # the client points to the proxy, not to a local model
    print("OK")
```

### Prompt and usage log

`ask` sends a list of messages and returns the text. Each call adds one row to the usage log, with the tokens from the response. If the response has no usage field, the tokens are estimated from the length of the text.

```python
def ask(client, model, messages):
    """Ask the proxy model for a response.

    Args:
        client: Client pointing to the proxy. None skips the call.
        model: Identifier of the model.
        messages: List of dictionaries with role and content.

    Returns:
        The response text, or None if there was no call.
    """
    if client is None or not model:
        print("Call skipped. The client or MODEL_NAME is missing.")
        return None
    response = client.chat.completions.create(model=model, messages=messages)  # the server runs the model
    text = response.choices[0].message.content  # the text, without the weights
    log_usage(CURRENT_TURN, messages, response, text)  # tokens and estimated cost of this call
    return text


def estimate_tokens(text):
    """Estimate the number of tokens of a text from its length.

    Args:
        text: Any text.

    Returns:
        The estimated token count, at least 1.
    """
    return max(1, len(text or "") // CHARS_PER_TOKEN)


def log_usage(turn, messages, response, text):
    """Add one model call to the usage log.

    Args:
        turn: Step that made the call.
        messages: Messages sent to the model.
        response: Response of the model.
        text: Text of the response.
    """
    usage = getattr(response, "usage", None)
    if usage is not None and getattr(usage, "prompt_tokens", None) is not None:
        prompt_tokens = usage.prompt_tokens
        completion_tokens = usage.completion_tokens or 0
        source = "response"
    else:
        prompt_tokens = sum(estimate_tokens(m["content"]) for m in messages)  # fallback estimate
        completion_tokens = estimate_tokens(text)
        source = "estimate"
    cost = prompt_tokens / 1000 * PRICE_PER_1K_PROMPT + completion_tokens / 1000 * PRICE_PER_1K_COMPLETION
    USAGE_LOG.append({
        "lab": LAB,
        "part": CURRENT_PART,
        "turn": turn,
        "prompt_tokens": prompt_tokens,
        "completion_tokens": completion_tokens,
        "total_tokens": prompt_tokens + completion_tokens,
        "cost": round(cost, 6),
        "source": source,
    })


def usage_total():
    """Sum the usage log of this notebook.

    Returns:
        A dictionary with the number of calls, the tokens and the estimated cost.
    """
    total = {"calls": len(USAGE_LOG), "prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0, "cost": 0.0}
    for entry in USAGE_LOG:
        for field in ["prompt_tokens", "completion_tokens", "total_tokens", "cost"]:
            total[field] += entry[field]
    total["cost"] = round(total["cost"], 6)
    return total
```

### The saved answers

If the proxy does not answer, each agent uses one of these answers. The developer and the tester put their code in a Python block.

```python
TRACKER_CODE = '''"""Meeting-notes to action tracker, written by the developer agent."""
import re

PATTERNS = [  # the four ways the notes assign an action
    re.compile(r"^(?P<owner>[A-Z][a-z]+) will (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^TODO\\((?P<owner>[A-Z][a-z]+)\\): (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^Action: (?P<owner>[A-Z][a-z]+) to (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^(?P<owner>[A-Z][a-z]+): (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
]


def extract_actions(text):
    """R1 and R2. Find the action items of a meeting note, each with an owner and a due date."""
    actions = []
    for line in text.splitlines():
        for pattern in PATTERNS:
            match = pattern.match(line.strip())
            if match:
                item = match.groupdict()
                item["status"] = "pending"  # R3, a person confirms every action
                actions.append(item)
                break
    return actions


def track(notes):
    """Run the tracker on a list of notes and return the actions of each note."""
    return {note["id"]: extract_actions(note["text"]) for note in notes}
'''

TEST_CODE = '''import json
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
sys.path.insert(0, str(ROOT))
import action_tracker  # the tracker under test

FIXTURE = json.loads((ROOT / "data" / "meeting_notes.json").read_text(encoding="utf-8"))


def found(note_id):
    note = [n for n in FIXTURE["notes"] if n["id"] == note_id][0]
    return action_tracker.extract_actions(note["text"])


def test_r1_every_expected_action_is_found():
    """R1. The tracker finds every expected action of every note, and nothing else."""
    for note_id, expected in FIXTURE["expected"].items():
        assert len(found(note_id)) == len(expected)


def test_r2_owner_and_due_date():
    """R2. Every action has the expected owner and due date."""
    for note_id, expected in FIXTURE["expected"].items():
        for item, want in zip(found(note_id), expected):
            assert item["owner"] == want["owner"]
            assert item["due"] == want["due"]
            assert item["action"] == want["action"]


def test_r3_actions_wait_for_a_person():
    """R3. Every extracted action stays pending until a person confirms it."""
    for note_id in FIXTURE["expected"]:
        assert all(item["status"] == "pending" for item in found(note_id))
'''

saved_answers = {
    "requirements": "Requirements of the action tracker.\nR1. Read a meeting note and list its action items.\nR2. Give every action item an owner and a due date.\nR3. Keep every extracted action pending until a person confirms it.\nThe notes assign actions in four ways: \"X will ... by DATE\", \"TODO(X): ... by DATE\", \"X: ... by DATE\" and \"Action: X to ... by DATE\". Sentences without an owner or a due date are not actions.",
    "developer": "I wrote the tracker for R1, R2 and R3. Each line of a note is matched against the four patterns. A line that matches becomes an action with its owner and due date, and its status is pending.\n\n```python\n" + TRACKER_CODE + "```",
    "tester": "I wrote three pytest tests on the fixture, one for each requirement.\n\n```python\n" + TEST_CODE + "```",
    "human_check": "I compared the actions found by the tracker with the expected actions of the three notes.",
}
```

### One call per turn

`llm` receives the turn and the messages. If there is a client and `MODEL_NAME`, it calls `ask`. If not, it returns the saved answer of that turn.

```python
def llm(turn, messages):
    """Ask the proxy model for a text, or use the saved answer.

    Args:
        turn: Step of the pipeline, for example "developer".
        messages: List of dictionaries with role and content.

    Returns:
        The model text, or the saved answer of that turn.
    """
    global CURRENT_TURN
    CURRENT_TURN = turn  # the turn is written in the usage log
    if client is None or not MODEL_NAME:
        return saved_answers[turn]  # without the proxy, the saved answer
    text = ask(client, MODEL_NAME, messages)  # the server runs the model
    return text or saved_answers[turn]  # an empty response also uses the saved answer
```

**Check:**

```python
trial = llm("requirements", [{"role": "user", "content": "List the requirements."}])
assert isinstance(trial, str) and trial  # there is always a text
if client is None or not MODEL_NAME:
    assert trial == saved_answers["requirements"]  # without the proxy, the saved answer
print("The model answers, online or saved. OK")
```

---

## Part C: the SDLC roles with LangGraph

An agent is a model with a role. Here three agents play SDLC roles: a requirements agent, a developer agent and a tester agent. A fourth step is the human check, where a person compares the result with the expected actions. LangGraph joins the four steps in a graph. Each node is a turn, and the graph state stores the messages.

### The roles and the task

```python
TASK = "Build a meeting-notes to action tracker that lists the action items of each note, each with an owner and a due date, and test it on the fixtures."
REQUIREMENTS = "R1. List the action items of a note. R2. Give each action an owner and a due date. R3. Keep each action pending until a person confirms it."
ROLES = {
    "requirements": "You are the requirements agent. Read the meeting notes and write the requirements of the action tracker as R1, R2 and R3. Describe how the notes assign actions.",
    "developer": "You are the developer. Write the action tracker in Python as one module with extract_actions(text) and track(notes). Put the full module in one Python block.",
    "tester": "You are the tester. Write pytest tests for R1, R2 and R3 on the fixture. Put the test code in one Python block.",
    "human_check": "You are the person who checks the result.",
}
TURNS = ["requirements", "developer", "tester", "human_check"]  # the order of the pipeline
```

### The graph

Each node joins the messages said before it, speaks, and returns its message. The human check does not call the model. It compares the actions of the tracker written by the developer with the expected actions, and records what a person would decide.

```python
def code_block(text):
    """Take the first Python block of a message.

    Args:
        text: A message.

    Returns:
        The code, or None if the message has no Python block.
    """
    match = re.search(r"```python\n(.*?)```", text, re.S)
    return match.group(1) if match else None


def human_check(developer_text):
    """The human check step. Compare the tracker of the developer with the expected actions.

    Args:
        developer_text: Message of the developer, with the tracker in a Python block.

    Returns:
        A short note with the decision of the person.
    """
    code = code_block(developer_text)
    if not code:
        return "HUMAN CHECK: REJECTED. The developer message has no Python block."
    namespace = {}
    try:
        exec(code, namespace)  # the tracker written by the developer
        found = namespace["track"](NOTES)
    except Exception as error:
        return f"HUMAN CHECK: REJECTED. The tracker does not run: {error}"
    wrong = []
    for note_id, expected in EXPECTED.items():
        got = [{k: item.get(k) for k in ["action", "owner", "due"]} for item in found.get(note_id, [])]
        if got != expected:
            wrong.append(note_id)
    if wrong:
        return "HUMAN CHECK: REJECTED. The actions differ from the expected ones in " + ", ".join(wrong) + "."
    return "HUMAN CHECK: APPROVED. The actions of the three notes match the expected actions."


def pipeline_node(turn):
    """Create the LangGraph node of a turn.

    Args:
        turn: Step of the pipeline.

    Returns:
        A function that receives the state and returns the new message.
    """
    def node(state):
        history = convert_to_openai_messages(state["messages"])  # LangChain messages to dictionaries
        if turn == "human_check":
            developer_text = [m["content"] for m in history if m.get("name") == "developer"][-1]
            return {"messages": [AIMessage(content=human_check(developer_text), name=turn)]}
        context = "\n\n".join(f"{m.get('name', 'task')}: {m['content']}" for m in history)
        notes_text = "\n\n".join(note["id"] + "\n" + note["text"] for note in NOTES)
        messages = [
            {"role": "system", "content": ROLES[turn]},
            {"role": "user", "content": TASK + "\n\n" + REQUIREMENTS + "\n\nMeeting notes:\n" + notes_text + "\n\n" + context},
        ]
        return {"messages": [AIMessage(content=llm(turn, messages), name=turn)]}

    return node


def build_graph():
    """Build the graph of the four steps, from the requirements to the human check."""
    graph = StateGraph(MessagesState)
    previous = START
    for turn in TURNS:
        graph.add_node(turn, pipeline_node(turn))
        graph.add_edge(previous, turn)
        previous = turn
    graph.add_edge(previous, END)
    return graph.compile()


CURRENT_PART = "C"  # calls of this cell are logged under this part
start_time = time.perf_counter()
state = build_graph().invoke({"messages": [HumanMessage(content=TASK)]})  # runs the four steps
PIPELINE_SECONDS = time.perf_counter() - start_time
for message in state["messages"][1:]:
    print(f"[{message.name}]", message.content[:500], "\n")
print("pipeline seconds:", round(PIPELINE_SECONDS, 3))
```

**Check:**

```python
names = [message.name for message in state["messages"][1:]]
assert names == TURNS  # four steps, in order
assert state["messages"][-1].content.startswith("HUMAN CHECK:")  # the person gives a decision
print("LangGraph runs the four steps. OK")
```

---

## Part D: the tracker and its tests

We take the Python block of the developer as `action_tracker.py` and the Python block of the tester as `tests/test_action_tracker.py`. Then we run the tracker on the notes and run the tests.

```python
PROJECT = Path("action_tracker")  # the tracker folder
(PROJECT / "tests").mkdir(parents=True, exist_ok=True)
(PROJECT / "data").mkdir(exist_ok=True)
(PROJECT / "data" / "meeting_notes.json").write_text(load_fixture("meeting_notes.json"), encoding="utf-8")
texts = {message.name: message.content for message in state["messages"][1:]}
developer_code = code_block(texts["developer"])
tester_code = code_block(texts["tester"])
if developer_code:
    (PROJECT / "action_tracker.py").write_text(developer_code, encoding="utf-8")
if tester_code:
    (PROJECT / "tests" / "test_action_tracker.py").write_text(tester_code, encoding="utf-8")


def run_pytest(folder):
    """Run the tests of a folder with pytest.

    Args:
        folder: The project folder.

    Returns:
        The completed process, with the output and the exit code.
    """
    return subprocess.run([sys.executable, "-m", "pytest", "-q", "-p", "no:cacheprovider"], cwd=folder, capture_output=True, text=True)


sys.path.insert(0, str(PROJECT.resolve()))
import action_tracker  # the tracker written by the developer

for note_id, actions in action_tracker.track(NOTES).items():
    print(note_id)
    for item in actions:
        print(f"   {item['owner']:8} | {item['due']} | {item['action']} | {item['status']}")
test_result = run_pytest(PROJECT)
print(test_result.stdout[-800:])
```

**Check:**

```python
assert texts["human_check"].startswith("HUMAN CHECK: APPROVED")  # the person approved the tracker
assert test_result.returncode == 0  # the tests pass
print("The tracker works and its tests pass. OK")
```

---

## You continue here

These exercises are for the second hour. Change one thing at a time and run the cells again.

**Exercise 1.** Write a fourth meeting note of your own, with two action items in the formats above, and add its expected actions. Run the tracker on it. Does it find both actions?

```python
my_note = ""  # your meeting note
# my_actions = action_tracker.extract_actions(my_note)
# for item in my_actions:
#     print(item)
```

**Exercise 2.** Add a new way to assign an action, for example "Owner: Sam. Task: send the slides. Due: 2027-02-20." Add the pattern to the tracker, or ask the developer agent for it by changing its role. Which step of the pipeline should catch a missing pattern?

```python
# your change here
```

---

## Usage and cost

The usage log has one row per model call, with the part, the tokens and the estimated cost. The prices in the configuration cell are placeholders, so the cost stays 0 until they are confirmed. With the saved answers there are no model calls and the total is 0.

```python
print(f"{'part':6} | {'turn':12} | {'prompt':>7} | {'completion':>10} | {'total':>7} | {'cost':>9} | source")
for entry in USAGE_LOG:
    print(f"{entry['part']:6} | {entry['turn']:12} | {entry['prompt_tokens']:7} | {entry['completion_tokens']:10} | {entry['total_tokens']:7} | {entry['cost']:9} | {entry['source']}")
total = usage_total()
print(f"{LAB} total: {total['calls']} calls, {total['prompt_tokens']} prompt tokens, {total['completion_tokens']} completion tokens, {total['total_tokens']} total tokens, estimated cost {total['cost']}")
```

**Check:**

```python
assert all(entry["lab"] == LAB for entry in USAGE_LOG)  # every row belongs to this notebook
assert usage_total()["total_tokens"] == sum(e["prompt_tokens"] + e["completion_tokens"] for e in USAGE_LOG)  # the total adds up
if key:
    for entry in USAGE_LOG:
        assert key not in str(entry)  # the key is not in the usage log
print("The usage log and the notebook total. OK")
```

---

## Recap

- A multi-agent system can follow the SDLC roles. Here a requirements agent, a developer agent and a tester agent build the action tracker, and a person checks the result.
- LangGraph joins the steps in a graph and keeps the messages in its state.
- Without the proxy, the saved answers let every cell run.
- The usage log shows the tokens and the estimated cost of each model call.

<!-- end NOTEBOOK: -->
