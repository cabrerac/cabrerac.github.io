<!-- SLIDES: -->

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 42%">
                <ul>
                    <li>The <b>student</b> acts in the environment and records a trajectory.</li>
                    <li>The <b>teacher</b> sees extra state that exists only during training.</li>
                    <li>The teacher <b>corrects</b> the trajectory.</li>
                    <li>Those corrections update the student. At test time the extra state is gone.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 58%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/leap-overview.png" alt="LEAP algorithm" style="max-width: 100%; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2410.05434">Better than Your Teacher (Choudhury and Sodhi, 2025)</a></div>
            </div>
        </div>
    </div>
</div>

## Large Language Models (LLMs)

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 42%">
                <p><b>What you need</b></p>
                <ul>
                    <li>Trajectories from the student.</li>
                    <li>Corrections from a teacher that sees more than the student.</li>
                    <li>A fine-tuning pass, by supervised examples or by preference.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 58%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/leap-overview.png" alt="LEAP algorithm" style="max-width: 100%; height: auto;">
                <div class="footnote"><a href="https://leap-llm.github.io/">LEAP (Choudhury and Sodhi, ICLR 2025)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
