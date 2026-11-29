<!-- SLIDES: -->

## LLMs Fine-Tuning

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
            <p><b>Fine-tuning</b> continues the training of a pre-trained LLM (e.g., GPT-3, BERT, etc.) to perform tasks on a particular domain (e.g., healthcare) <a href="https://arxiv.org/abs/1801.06146">(Howard and Ruder, 2018)</a>.</p>
            </div>
        </div>
    </div>
</div>

## LLMs Fine-Tuning

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p>It is similar to a neural network training:</p>
                <ol>
                    <li><b>Data Collection:</b> Gather a large and relevant dataset for the specific domain or task.</li>
                    <li><b>Pre-processing:</b> Clean and pre-process the data to ensure it is in a suitable format for training.</li>
                    <li><b>Model Selection:</b> Choose a pre-trained LLM that is most suitable for the task at hand.</li>
                    <li><b>Supervised Learning:</b> Compute the loss, then update the weights with gradient descent and backpropagation.</li>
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

## LLMs Fine-Tuning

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
                    <li>The model stays frozen. LoRA means Low-Rank Adaptation. Two thin matrices are trained beside the original weights.</li>
                    <li>Instruction tuning is examples of the behaviour you want. Training on those examples updates the weights, or the LoRA matrices.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img src="{{ site.url }}/assets/media/diagrams/training-process.svg" alt="Training Process" style="height: 420px">
                <div class="footnote"><a href="https://arxiv.org/abs/2106.09685">LoRA (Hu et al., 2021)</a>. <a href="https://arxiv.org/abs/2203.02155">Instruction tuning (Ouyang et al., 2022)</a></div>
            </div>
        </div>
    </div>
</div>

## LLMs Fine-Tuning

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>What you need</b></p>
                <ul>
                    <li><b>Full update, 7 billion parameters:</b> about 10,000 to 100,000 labelled examples. The weights are about 14 GB. Training needs one GPU with 80 GB of memory.</li>
                    <li><b>Full update, 70 billion parameters:</b> weights about 140 GB. Training needs eight GPUs with 80 GB of memory each.</li>
                    <li><b>Light update, 7 billion parameters:</b> about 1,000 to 10,000 examples, and one GPU with 24 GB of memory.</li>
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
