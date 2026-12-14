<!-- SLIDES: -->

## Deployment

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A multi-agent system that builds software is software too. It needs its own path to production (<a href="https://books.google.com/books/about/Engineering_AI_Systems.html?id=Z4s-EQAAQBAJ" target="_blank" rel="noopener noreferrer">Bass et al., 2025</a>).</p>
                <ul>
                    <li><b>Test:</b> fixtures and saved answers, no live API</li>
                    <li><b>Live:</b> a sandbox repository</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-deploy-1.svg" alt="From the repository through CI to a test and a live environment" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Deployment

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A multi-agent system that builds software is software too. It needs its own path to production (<a href="https://books.google.com/books/about/Engineering_AI_Systems.html?id=Z4s-EQAAQBAJ" target="_blank" rel="noopener noreferrer">Bass et al., 2025</a>).</p>
                <ul>
                    <li><b>Test:</b> fixtures and saved answers, no live API</li>
                    <li><b>Live:</b> a sandbox repository</li>
                    <li><b>CI:</b> lint and tests on every change</li>
                    <li><b>Versions:</b> prompts and models next to the code</li>
                    <li><b>Key:</b> one key per group, read from Colab userdata, never in files</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-deploy-2.svg" alt="CI checks, fixtures, prompts in the repository, and the group key outside the files" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

## Deployment

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-top text-left" style="width: 50%">
                <p>A multi-agent system that builds software is software too. It needs its own path to production (<a href="https://books.google.com/books/about/Engineering_AI_Systems.html?id=Z4s-EQAAQBAJ" target="_blank" rel="noopener noreferrer">Bass et al., 2025</a>).</p>
                <ul>
                    <li><b>Test:</b> fixtures and saved answers, no live API</li>
                    <li><b>Live:</b> a sandbox repository</li>
                    <li><b>CI:</b> lint and tests on every change</li>
                    <li><b>Versions:</b> prompts and models next to the code</li>
                    <li><b>Key:</b> one key per group, read from Colab userdata, never in files</li>
                    <li><b>Fail closed:</b> nothing is published if a call fails</li>
                    <li><b>Monitoring:</b> turns, calls, cost, and failures</li>
                    <li><b>Approval:</b> a person approves each live run</li>
                </ul>
            </div>
            <div class="column vertical-middle text-center" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/diagrams/mas-deploy-3.svg" alt="A person approves the live run and the records feed back" style="max-width: 100%; height: auto;">
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
