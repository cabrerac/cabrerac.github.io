<!-- SLIDES: -->

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
            <p><b>Prompt Engineering</b> is a lightweight alternative to fine-tuning and RAG. Instead of changing model weights or building a retrieval pipeline, we craft <em>instructions, examples, and constraints</em> (the "prompt") so that a frozen LLM performs the desired task.</p>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>Typical prompt-engineering workflow:</p>
                <ol>
                    <li><b>Task definition:</b> Specify what output format and style you need.</li>
                    <li><b>Baseline prompt:</b> Write a clear instruction (zero-shot) or add 1-5 examples (few-shot).</li>
                    <li><b>Iterate and test:</b> Evaluate outputs, add system messages, or reorder examples to reduce errors and bias.</li>
                    <li><b>Guardrails:</b> Include refusals, safety clauses, or value alignment statements.</li>
                    <li><b>Templates:</b> Keep one prompt and fill the context for each new input.</li>
                    <li><b>Deployment:</b> Store the prompt with version control and monitor performance over time.</li>
                </ol>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/prompt-engineering-process.svg" alt="Prompt Engineering Process" style="height: 500px">
                <div class="footnote">Prompt Engineering Process</div>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">

```python
expected_format = """
Return your answer in JSON with the following keys:
{
  "title": string,          # concise headline (at most 12 words)
  "summary": [string, ...]  # 3 to 5 bullet points
}
"""

article = """<ARTICLE TEXT HERE>"""

prompt = f"""
You are a helpful assistant.

TASK: Summarise the article below.

OUTPUT FORMAT (baseline)
{expected_format}

ARTICLE
""" + article
```
</div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/prompt-engineering-process.svg" alt="Prompt Engineering Process" style="height: 500px">
                <div class="footnote">Prompt Engineering Process</div>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>What you need</b></p>
                <ul>
                    <li>No new training set. Zero examples, or a handful written in the prompt.</li>
                    <li>One call to the server. The weights stay frozen.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/prompt-engineering-process.svg" alt="Prompt Engineering Process" style="height: 500px">
                <div class="footnote">Prompt Engineering Process</div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
