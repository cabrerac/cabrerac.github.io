<!-- SLIDES: -->

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
            <p><b>Retrieval-Augmented Generation (RAG)</b> is an alternative to fine-tuning that combines pre-trained LLMs with external knowledge sources. Instead of adapting the model to a specific domain, RAG retrieves relevant information from a database or knowledge base to enhance the model's responses in real-time.</p>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>The process combines approaches from symbolic AI and databases:</p>
                <ol>
                    <li><b>Data Collection:</b> Gather a knowledge base that the RAG system can query.</li>
                    <li><b>Pre-processing:</b> Organise the knowledge base to ensure efficient retrieval and LLM integration.</li>
                    <li><b>Model Selection:</b> Choose a pre-trained LLM that can integrate with the retrieval system.</li>
                    <li><b>Retrieval Integration:</b> Using the knowledge base and the LLM in response to queries.</li>
                    <li><b>Evaluation:</b> Assess the performance of the RAG system by using appropriate metrics.</li>
                    <li><b>Deployment:</b> Deploy the RAG system for real-time applications, ensuring it can access and retrieve information efficiently.</li>
                </ol>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/rag-process.svg" alt="RAG Process" style="height: 500px">
                <div class="footnote">RAG Process</div>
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
hits = recuperar("calibracion de sensores", notes, k=2)
pedido = "Responde solo con las notas.\n" + "\n".join(hits)
respuesta = preguntar(
    client,
    MODEL,
    [{"role": "user", "content": pedido}],
)
```
                <p>A miss is a bad note. The model is not more careful because a note was attached.</p>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/rag-process.svg" alt="RAG Process" style="height: 500px">
                <div class="footnote">RAG Process</div>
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
                    <li>The notes you already trust, from one page to a collection.</li>
                    <li>No new labels, and no change to the weights.</li>
                    <li>A retrieval step, then one call.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/rag-process.svg" alt="RAG Process" style="height: 500px">
                <div class="footnote">RAG Process</div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
