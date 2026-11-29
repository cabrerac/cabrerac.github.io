<!-- SLIDES: -->

## LLMs as Services

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <ul>
                    <li><b>Client:</b> your program. It sends a request.</li>
                    <li><b>API:</b> the contract. A model name, messages, and a reply.</li>
                    <li><b>Server:</b> the machine that runs the model and sends text back.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/soa-cloud.png" alt="Client-server cloud setup" style="height: 420px">
                <div class="footnote">Client, request, and server.</div>
            </div>
        </div>
    </div>
</div>

## LLMs as Services

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 55%">

```python
client = OpenAI(base_url=BASE_URL, api_key=secret)
reply = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": question}],
)
print(reply.choices[0].message.content)
```
            </div>
            <div class="column vertical-middle text-left" style="width: 45%">
                <ul>
                    <li><b>BASE_URL</b> names the server.</li>
                    <li><b>MODEL</b> names which model to run.</li>
                    <li>The key stays in a secret. It is not written in the file.</li>
                </ul>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
