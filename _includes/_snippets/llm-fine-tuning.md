<!-- SLIDES: -->

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
            <p><b>Fine-tuning</b> continues the training of a pre-trained LLM (e.g., GPT-3, BERT, etc.) to perform tasks on a particular domain (e.g., healthcare).</p>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>It is similar to a neural network training:</p>
                <ol>
                    <li><b>Data Collection:</b> Gather a large and relevant dataset for the specific domain or task.</li>
                    <li><b>Pre-processing:</b> Clean and pre-process the data to ensure it is in a suitable format for training.</li>
                    <li><b>Model Selection:</b> Choose a pre-trained LLM that is most suitable for the task at hand.</li>
                    <li><b>Supervised Learning:</b> Prompt engineering, error calculation, and adjusting weights using gradient descent and backpropagation.</li>
                    <li><b>Evaluation:</b> Assess the performance of the fine-tuned model using appropriate metrics and validation datasets.</li>
                    <li><b>Deployment:</b> Deploy the fine-tuned model for use in real-world applications.</li>
                </ol>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/fine-tuning-process.svg" alt="Fine Tuning Process" style="height: 500px">
                <div class="footnote">Fine Tuning Process</div>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>Full update</b></p>
                <ul>
                    <li>Every weight changes.</li>
                    <li>Same next-token training as the original model, on your examples.</li>
                </ul>
                <p><b>Light update</b></p>
                <ul>
                    <li>The model stays frozen. A small added part is trained, as in LoRA.</li>
                    <li>Instruction tuning is examples of the behaviour you want. The network stays the same.</li>
                    <li>Preference tuning is a later pass. It is not this lab.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img src="{{ site.url }}/assets/media/diagrams/training-process.svg" alt="Training Process" style="height: 420px">
                <div class="footnote">Training Process</div>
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
                    <li><b>Full update:</b> thousands to hundreds of thousands of labelled examples, and a large GPU.</li>
                    <li><b>Light update:</b> hundreds to a few thousand examples, and one GPU.</li>
                    <li>The weights change. Text used for that training can leak into later answers.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/fine-tuning-process.svg" alt="Fine Tuning Process" style="height: 500px">
                <div class="footnote">Fine Tuning Process</div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
