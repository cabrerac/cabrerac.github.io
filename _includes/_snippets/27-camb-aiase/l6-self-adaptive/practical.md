<!-- NOTEBOOK: -->

This demo follows the lecture on self-adaptive maintenance. We add a MAPE-K loop to the meeting-notes to action tracker built in L5. The loop monitors how often users edit the extracted actions. The model makes the analyse and plan decision and explains it, and execute and knowledge stay simple and visible.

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
LAB = "L6"  # the demo of this notebook, written in the usage log
BASE_URL = "https://llm.hpc.cam.ac.uk/v1"  # the Cambridge proxy
SECRET_NAME = "SPLINTER_API_KEY"  # the name of the Colab secret that holds the group key
MODEL_NAME = "Qwen/Qwen3.6-35B"  # placeholder, to confirm. The default of the PUCP S5 notebook
PRICE_PER_1K_PROMPT = 0.0  # placeholder price per 1k prompt tokens, to confirm
PRICE_PER_1K_COMPLETION = 0.0  # placeholder price per 1k completion tokens, to confirm
CHARS_PER_TOKEN = 4  # rough estimate used only when the response has no usage field
USAGE_LOG = []  # one entry per model call
CURRENT_PART = "B"  # the part that makes the call, updated by the cells below
CURRENT_TURN = ""  # the turn that makes the call
colab_url = "https://colab.research.google.com/github/mlatcl/aiase/blob/gh-pages/assets/notebooks/l6-self-adaptive.ipynb"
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

### The tracker from L5

L6 starts from the tracker built in L5. It is written here as a file, so this demo does not depend on running L5 again.

```python
TRACKER_CODE = '''"""Meeting-notes to action tracker, built in L5."""
import re

PATTERNS = [
    re.compile(r"^(?P<owner>[A-Z][a-z]+) will (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^TODO\\((?P<owner>[A-Z][a-z]+)\\): (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^Action: (?P<owner>[A-Z][a-z]+) to (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
    re.compile(r"^(?P<owner>[A-Z][a-z]+): (?P<action>.+?) by (?P<due>\\d{4}-\\d{2}-\\d{2})\\.?$"),
]


def extract_actions(text):
    """Find the action items of a meeting note, each with an owner and a due date."""
    actions = []
    for line in text.splitlines():
        for pattern in PATTERNS:
            match = pattern.match(line.strip())
            if match:
                item = match.groupdict()
                item["status"] = "pending"
                actions.append(item)
                break
    return actions
'''
Path("action_tracker.py").write_text(TRACKER_CODE, encoding="utf-8")
sys.path.insert(0, str(Path(".").resolve()))
import action_tracker

edits = json.loads(load_fixture("user_edits.json"))  # simulated user reviews of extracted actions
REVIEWS = edits["reviews"]
WINDOW = edits["window_size"]
print("actions extracted:", sum(len(action_tracker.extract_actions(note["text"])) for note in NOTES))
print("user reviews:", len(REVIEWS), "| window size:", WINDOW)
```

---

## Part C: the MAPE-K loop

Self-adaptation is a property of the tracker. The loop watches how users review the extracted actions. MAPE-K splits the loop into Monitor, Analyse, Plan, Execute and Knowledge. Here the model makes the analyse and plan decision and explains it, so a person can read why the tracker adapted.

### Knowledge and Monitor

The knowledge holds the threshold, the current mode and the history of decisions. The tracker has two modes. In `automatic` mode, the extracted actions are shown as they are. In `confirm_all` mode, every extracted action waits for a person to confirm it before it is saved. Monitor computes the edit rate of one window, the share of extracted actions that users edited.

```python
def new_knowledge():
    """The knowledge at the start."""
    return {"threshold": 0.4, "mode": "automatic", "history": []}


def monitor(window_reviews):
    """Monitor. The edit rate of one window of user reviews."""
    edited = sum(1 for review in window_reviews if review["edited"])
    return {"reviews": len(window_reviews), "edited": edited, "edit_rate": round(edited / len(window_reviews), 2)}
```

### Analyse and Plan with the model

The model receives the monitor result, the threshold and the current mode. It answers with one decision, `ADAPT`, `KEEP` or `REVERT`, and a reason. The saved answer follows the same rule, so the loop also runs without the proxy.

```python
ROLES = {
    "analyse_plan": "You are the analyse and plan step of a self-adaptive action tracker. Compare the edit rate with the threshold. If the edit rate is above the threshold and the mode is automatic, decide ADAPT to switch to confirm_all. If the edit rate is at or below the threshold and the mode is confirm_all, decide REVERT to go back to automatic. Otherwise decide KEEP. Answer with two lines: DECISION: <ADAPT, KEEP or REVERT> and REASON: <one or two sentences>.",
}


def saved_decision(prompt):
    """The saved answer of the analyse and plan step, with the same rule as the role."""
    rate = float(re.search(r"edit rate: ([0-9.]+)", prompt).group(1))
    threshold = float(re.search(r"threshold: ([0-9.]+)", prompt).group(1))
    mode = re.search(r"mode: (\w+)", prompt).group(1)
    if rate > threshold and mode == "automatic":
        return f"DECISION: ADAPT\nREASON: The edit rate {rate} is above the threshold {threshold}, so users correct many extracted actions. Every action should wait for a person to confirm it."
    if rate <= threshold and mode == "confirm_all":
        return f"DECISION: REVERT\nREASON: The edit rate {rate} is at or below the threshold {threshold}, so the tracker can go back to automatic mode."
    return f"DECISION: KEEP\nREASON: The edit rate {rate} and the threshold {threshold} do not ask for a change in {mode} mode."


def analyse_plan(stats, knowledge):
    """Analyse and Plan. Ask the model for a decision and its reason.

    Args:
        stats: Result of monitor.
        knowledge: The knowledge of the loop.

    Returns:
        The decision, the reason and the text of the answer.
    """
    prompt = f"edit rate: {stats['edit_rate']}\nedited: {stats['edited']} of {stats['reviews']}\nthreshold: {knowledge['threshold']}\nmode: {knowledge['mode']}"
    messages = [{"role": "system", "content": ROLES["analyse_plan"]}, {"role": "user", "content": prompt}]
    text = llm("analyse_plan", messages, prompt)
    decision = re.search(r"DECISION: (ADAPT|KEEP|REVERT)", text)
    reason = re.search(r"REASON: (.+)", text, re.S)
    return {"decision": decision.group(1) if decision else "KEEP", "reason": reason.group(1).strip() if reason else text, "prompt": prompt}
```

### One call per turn

`llm` receives the turn and the messages. If there is a client and `MODEL_NAME`, it calls `ask`. If not, it returns the saved answer.

```python
def llm(turn, messages, prompt=""):
    """Ask the proxy model for a text, or use the saved answer.

    Args:
        turn: Step that calls the model.
        messages: List of dictionaries with role and content.
        prompt: The monitor result, used by the saved answer.

    Returns:
        The model text, or the saved answer.
    """
    global CURRENT_TURN
    CURRENT_TURN = turn  # the turn is written in the usage log
    prompt = prompt or messages[-1]["content"]  # the monitor result is the last message
    if client is None or not MODEL_NAME:
        return saved_decision(prompt)  # without the proxy, the saved answer
    text = ask(client, MODEL_NAME, messages)  # the server runs the model
    return text or saved_decision(prompt)  # an empty response also uses the saved answer
```

**Check:**

```python
trial = llm("analyse_plan", [{"role": "user", "content": "edit rate: 0.6\nthreshold: 0.4\nmode: automatic"}])
assert "DECISION:" in trial  # there is always a decision
print("The model answers, online or saved. OK")
```

### Execute

Execute applies the decision. It changes only the mode of the tracker, and it records every decision with its reason in the knowledge, even when nothing changes.

```python
def execute(result, knowledge, window):
    """Execute. Apply the decision and record it with its reason."""
    old_mode = knowledge["mode"]
    if result["decision"] == "ADAPT" and old_mode == "automatic":
        knowledge["mode"] = "confirm_all"
    elif result["decision"] == "REVERT" and old_mode == "confirm_all":
        knowledge["mode"] = "automatic"
    knowledge["history"].append({"window": window, "decision": result["decision"], "reason": result["reason"], "old_mode": old_mode, "new_mode": knowledge["mode"]})
    return knowledge["mode"]
```

### The loop on the user reviews

We run the loop once per window and print the monitor result, the decision, the reason and the mode.

```python
CURRENT_PART = "C"  # calls of this cell are logged under this part
knowledge = new_knowledge()
windows = [REVIEWS[i:i + WINDOW] for i in range(0, len(REVIEWS), WINDOW)]
for number, window_reviews in enumerate(windows, start=1):
    stats = monitor(window_reviews)  # Monitor
    result = analyse_plan(stats, knowledge)  # Analyse and Plan, with the model
    mode = execute(result, knowledge, number)  # Execute
    print(f"window {number} | edit rate {stats['edit_rate']} | {result['decision']:6} | mode {mode}")
    print("   reason:", result["reason"])
```

**Check:**

```python
decisions = [entry["decision"] for entry in knowledge["history"]]
assert len(decisions) == len(windows)  # one decision per window
assert all(entry["reason"] for entry in knowledge["history"])  # every decision has a reason
assert set(entry["new_mode"] for entry in knowledge["history"]) <= {"automatic", "confirm_all"}  # only the two modes
print("Decisions:", decisions)
print("The MAPE-K loop decides with a reason for every window. OK")
```

---

## You continue here

These exercises are for the second hour.

**Exercise 1.** Change the threshold in `new_knowledge` to 0.2 and run the loop again. Which windows change their decision, and do the reasons explain it?

```python
# your change here
```

**Exercise 2.** Look at the reasons of the model when the proxy is available. Does each reason name the edit rate and the threshold? Write one sentence on whether you would trust the decision from its reason.

```python
# your notes here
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

- Self-adaptation is a property of the tracker. The MAPE-K loop watches the edit rate of the extracted actions.
- The model makes the analyse and plan decision and gives a reason, so a person can read why the tracker adapted.
- Execute changes only the mode, and the knowledge keeps the threshold, the mode and the history.

<!-- end NOTEBOOK: -->
