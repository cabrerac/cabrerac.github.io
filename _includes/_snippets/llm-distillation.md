<!-- SLIDES: -->

## Knowledge Distillation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 100%">
            <p><b>Knowledge distillation</b> trains a student model to imitate a teacher model. The teacher's answers are the labels. The student is smaller, so the same behaviour costs less to run <a href="https://arxiv.org/abs/1503.02531">(Hinton, Vinyals, and Dean, 2015)</a>.</p>
            </div>
        </div>
    </div>
</div>

## Knowledge Distillation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
               <p>Learning from Experts with Access to Privilege (LEAP):</p>
                <ul>
                    <li>The <b>student</b> acts in the environment and records a trajectory.</li>
                    <li>The <b>teacher</b> sees extra state that exists only during training.</li>
                    <li>The teacher <b>corrects</b> the trajectory.</li>
                    <li>Those corrections update the student. At test time the extra state is gone.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/leap-overview.png" alt="LEAP algorithm" style="max-width: 100%; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2410.05434">Better than Your Teacher (Choudhury and Sodhi, 2025)</a></div>
            </div>
        </div>
    </div>
</div>

## Knowledge Distillation

<div class="rows" style="height: 100%">
    <div class="row" style="height: 100%">
        <div class="columns" style="width: 100%">
            <div class="column vertical-middle text-left" style="width: 50%">
                <p><b>What you need</b></p>
                <ul>
                    <li>In the LEAP runs: 3,257 training games, or 12,086 shopping tasks.</li>
                    <li>The student is an 8 billion parameter model. The teacher is a larger hosted model.</li>
                    <li>The light update used 2 or 4 GPUs with 48 GB of memory each.</li>
                </ul>
            </div>
            <div class="column vertical-middle text-left" style="width: 50%">
                <img class="external-svg" src="{{ site.url }}/assets/media/images/leap-overview.png" alt="LEAP algorithm" style="max-width: 100%; height: auto;">
                <div class="footnote"><a href="https://arxiv.org/abs/2410.05434">Better than Your Teacher (Choudhury and Sodhi, 2025)</a></div>
            </div>
        </div>
    </div>
</div>

<!-- end SLIDES: -->
