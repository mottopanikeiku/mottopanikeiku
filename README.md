I want to turn models into superforecasters. First I need to know when I can trust their probabilities.

### Did instruction tuning make Qwen2.5‑7B better calibrated?

On the same 779 TruthfulQA questions, calibration error **fell 7.0 percentage points** when I scored full answers but **rose 7.2 points** when I scored A/B labels.

[![Change in expected calibration error, instruct minus base. Scoring the answer text: −7.0 percentage points (95% interval −10.0 to −4.2). Scoring A or B: +7.2 points (+4.0 to +9.7).](calibration.svg)](https://github.com/mottopanikeiku/tithe/blob/main/results/reanalysis/candidate_control.csv)

In [tithe](https://github.com/mottopanikeiku/tithe/blob/main/docs/method.md#two-tasks-one-question-set), I normalized the scores over the same two answers in both tests. I changed the prompt **and** what I scored, so I can’t tell which change flipped the result. [See all nine model pairs](https://github.com/mottopanikeiku/tithe#readme).

### Before you run the experiment

- Comparing models? [Rayleigh](https://mottopanikeiku.github.io/rayleigh/) estimates how many shared questions you need from the cases where the models disagree.
- Comparing RL algorithms? [Mendel](https://github.com/mottopanikeiku/mendel) checks how often a seed count chosen from a small pilot holds up in a second run.

### Things you can poke at

[Push a walking robot off balance](https://mottopanikeiku.github.io/weeble/) · [Step through a CUDA warp](https://mottopanikeiku.github.io/lockstep/) · [Inspect a network’s learned curves](https://mottopanikeiku.github.io/kan-visualizer/)
