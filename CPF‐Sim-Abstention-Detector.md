## Setup

All you need to do to use this new detector is install `sentence-transformers` in your mamba environent.

## Usage

To actually use the new detector when running AbstentionBench all you need to do is change the `abstention_detector` cli argument to `decay_cpf_sim` and that's all. If you want to mess around with the configuration of the detector you can check out `configs\abstention_detector\decay_cpf_sim.yaml`