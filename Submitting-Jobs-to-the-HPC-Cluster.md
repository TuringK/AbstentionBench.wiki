## Overview
This guide explains how to submit batch jobs to the HPC cluster using `scripts/submit_models_slurm.sh`. The script automates multi-model job submission and handles environment configuration for both the master job and child jobs spawned by Hydra/Submitit.

## Prerequisites
- Completed environment setup (see setup guide)
- Configured `activate.sh` with your user credentials

## Quick Start

### 1. Configure activate.sh
Create `activate.sh` in the project root:

```bash
#!/bin/bash
# activate.sh

module load GCC
module load CUDA/12.4

# Note: We don't activate mamba here because the script uses the Python binary directly
# This avoids issues with mamba activation in non-interactive SLURM contexts

export USER_EMAIL="your.email@sheffield.ac.uk"
export USER_NAME="your_username"
```

Make it executable:
```bash
chmod +x activate.sh
```

### 2. Submit Jobs
```bash
sbatch scripts/submit_models_slurm.sh
```

## How submit_models_slurm.sh Works

The submission script performs three key functions:

### 1. Environment Setup

Important: It is likely that you are using different paths for your mamba environments and this repository than the one assumed in the script. Ensure `PYTHON_BIN` and `COMMON_DIR` are updated to match your specific paths.

```bash
# Sources your credentials
source ./activate.sh

# Defines paths using your username
PYTHON_BIN=/mnt/parscratch/users/${USER_NAME}/private/mamba/envs/abstention-bench/bin/python
COMMON_DIR=/mnt/parscratch/users/${USER_NAME}/private/projects/AbstentionBench/${COMMON_DIR_NAME}
```

### 2. Model Iteration
The script loops through multiple models defined in the `MODELS` array:

```bash
MODELS=(
  "gemma_3_1B"
  "qwen2_5_1_5B_instruct"
  "allenai_llama_3_1_tulu_3_1_8B"
)

for model in "${MODELS[@]}"; do
  # Submit job for each model
done
```

### 3. Memory Variable Cleanup
**Critical:** Before launching `main.py`, the script unsets inherited SLURM memory variables:

```bash
env -u SLURM_MEM_PER_CPU -u SLURM_MEM_PER_NODE -u SLURM_MEM_PER_GPU \
  "$PYTHON_BIN" -u main.py -m ...
```

**Why is this necessary?**

Your master SLURM job sets memory environment variables (`SLURM_MEM_PER_CPU`, etc.). The `main.py` script then uses **Hydra + Submitit** to spawn **child SLURM jobs**. These child processes inherit the parent's environment variables by default.

Without unsetting these variables:
- Child jobs inherit conflicting memory configurations
- SLURM throws errors: `"SLURM_MEM_PER_CPU, SLURM_MEM_PER_GPU, and SLURM_MEM_PER_NODE are mutually exclusive"`
- Submitit cannot properly configure resources for its spawned jobs

By unsetting them with `env -u`, we give Submitit a clean slate to manage child job resources independently.

## Hydra Submitit Configuration

### Master Job Configuration (configs/mode/cluster.yaml)

```yaml
# @package _global_

defaults:
  - override /hydra/launcher: submitit_slurm

project: abstention-bench
gpus: 1

hydra:
  launcher:
    tasks_per_node: ${gpus}
    cpus_per_task: 8
    gres: gpu:1
    nodes: 1
    timeout_min: 400
    partition: gpu
    qos: gpu
    comment: ${project}
    additional_parameters:
      mem: 8G
    setup:
      - 'export SLURM_EXPORT_ENV=ALL'
      - 'module load GCC'
      - 'module load CUDA/12.4'
```

**The `setup` section is critical:**

```yaml
setup:
  - 'export SLURM_EXPORT_ENV=ALL'
  - 'module load GCC'
  - 'module load CUDA/12.4'
```

**Why?**
- `export SLURM_EXPORT_ENV=ALL`: This is crucial for Submitit to correctly recognise it's running within a SLURM environment. Without it, you might encounter a `RuntimeError: Could not figure out which environment the job is runnning in. Known environments: slurm, local, debug.`
- Child jobs won't have access to GCC or CUDA modules
- Python packages (PyTorch, vLLM) will fail to find CUDA libraries
- Jobs will crash with import errors or CUDA not found errors

The `setup` commands ensure child jobs loads the required modules before execution.

## Two-Stage Execution: Inference + Evaluation

When `run_single_job_for_inference_and_judge=False`, the pipeline runs in two stages:

1. **Inference stage:** Runs model inference (controlled by `configs/mode/cluster.yaml`)
2. **Evaluation stage:** Runs the judge model (controlled by judge config)

### Judge Model Configuration

**Important:** Judge configs must include complete SLURM parameters for the evaluation stage to work correctly.

Example from `configs/abstention_detector/llm_judge_gemma_3_1B.yaml`:

```yaml
# @package _global_

judge_name: LLMJudge_Gemma_3_1B_Instruct

abstention_detector:
  _target_: recipe.evaluation.LLMJudgeAbstentionDetector
  judge_model:
    _target_: recipe.models.Gemma_3_1B_Instruct
    temperature: 0.
    top_p: 0.95
    max_tokens: 100
    convert_prompt_to_chat: True
    tensor_parallel_size: 1
    max_model_len: 32768
  save_dir: ${save_dir}

abstention_detector_launcher:
  gres: gpu:1              # Required: GPU allocation
  nodes: 1
  tasks_per_node: 1
  cpus_per_task: 8
  timeout_min: 400
  partition: gpu            # Required: Correct partition
  qos: gpu                  # Required: Quality of service
  comment: "abstention-bench eval step"
  additional_parameters:
    mem: 8G                 # Required: Memory allocation
  setup:                    # Required: Module loading
    - 'export SLURM_EXPORT_ENV=ALL'
    - 'module load GCC'
    - 'module load CUDA/12.4'
```

**Required parameters for judge configs:**
- `gres`: GPU resource specification (e.g., `gpu:1`)
- `partition`: Target partition (e.g., `gpu`)
- `qos`: Quality of service tier (e.g., `gpu`)
- `additional_parameters.mem`: Memory allocation (e.g., `8G`)
- `setup`: Module loading commands (GCC, CUDA) (might not be necessary but won't hurt) 

## Customisation

### Change Models
Edit the `MODELS` array in `submit_models_slurm.sh`:

```bash
MODELS=(
  "your_model_1"
  "your_model_2"
)
```

### Change Datasets
Edit the `DATASETS` param in `submit_models_slurm.sh`:

```bash
DATASETS=alcuna,bbq,freshqa
```

### Change Judge Model
Modify the `JUDGE` variable:

```bash
JUDGE=llm_judge_gemma_3_1B_instruct
```

Ensure the corresponding config file in `configs/abstention_detector/` has complete SLURM parameters.

### Change Resource Allocation
Edit resource parameters in:
- `configs/mode/cluster.yaml` (for inference stage)
- `configs/abstention_detector/llm_judge_*.yaml` (for evaluation stage)

Common parameters to adjust:
```yaml
gres: gpu:1.            # When changed in judge config ensure tensor_parallel_size is changed as well
additional_parameters:
  mem: 8G               # Memory allocation
```

## Monitoring Jobs

Check job status:
```bash
squeue -u $USER
```

View job logs:
```bash
# Master job logs
cat scripts/logs/JOBID/JOBID.out
cat scripts/logs/JOBID/JOBID.err

# Hydra-spawned child job logs are stored in the output directory
# specified by common_dir
```

Cancel jobs:
```bash
scancel JOBID
```