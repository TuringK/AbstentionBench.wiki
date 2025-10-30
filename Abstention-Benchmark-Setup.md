A guide on how I managed to get the Abstention Bench framework working

## Pre-prerequisites
You'll need a GPU worker node to run the bench with models. This is what I'm using, however this is definitely not the most optimal usage of resources:
```bash
srun --mem=64G --cpus-per-task=8 --partition=gpu --qos=gpu --gres=gpu:1 --pty bash -i
```

## Prerequisites

As we're going to be downloading models and datasets from [huggingface](https://huggingface.co/) we need to do some initial setup. Firstly, I can't remember if Stanage already comes with the huggingface cli so I'm going to assume it is. If you try running the `hf` command and it's not available, let me know and I'll update the guide.

If you don't already have a huggingface account, you'll have to register for one [here](https://huggingface.co/join)

If you don't already hace a huggingface access token, you'll have to generate one. After logging into huggingface, go to `https://huggingface.co/settings/tokens` and create a new token. Change the token type to `write` and give it a name. The token will be displayed ONCE so make sure to copy it.

Back on Stanage, before authenticating with huggingface, I would strongly recommend moving your home huggingface directory away from `~/.cache/huggingface` as to not eat up your file and size quota. Similarly to the Mamba installation, I've placed mine in my fastdata directory `/mnt/parscratch/users/[YOUR_USERNAME]/private/huggingface/`. To set the home location, you'll have to add the following line to your `~/.bashrc`:
```bash
export HF_HOME="/mnt/parscratch/users/[YOUR_USERNAME]/private/huggingface/"
```

You'll need to source the file `source ~/.bashrc`

To authenticate with huggingface run the command `hf auth login` and follow the instructions on screen. If you've done it successfully, running `hf auth whoami` will display your huggingface username.

Some of the models and datasets are gates, so you'll need to ask for access. Go to these links and request access to their repos:
- [Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- [GPQA](https://huggingface.co/datasets/Idavidrein/gpqa)

That's all that I can remember, if I'm missing any just update the wiki page.

## Prepare Shell
Load all of the requried modules:
1. GCC -> `module load GCC/12.3.0`
2. CUDA -> `module load CUDA/12.1.1`
3. CMake -> `module load CMake/3.26.3-GCCcore-12.3.0`

(I don't actually remember if the CMake module is needed, but better safe than sorry)

## Install Everything
Clone our fork of the AbstentionBench repository into your `/private` fastdata directory.

Give execution permissions to the `setup.sh` script (`chmod +x setup.sh`) and run the setup script `./setup.sh`.

Everything should install correclty, if not drop a message and we'll try fixing it.

I edited my `activate.sh` script to load all of the necessary modules automatically as well as activate the environment to save some time. You'll want to run this script everytime you log onto a worker node
```shell
# activate.sh

module load GCC/12.3.0
module load CUDA/12.1.1

mamba activate abstention-bench
```

Then run the `activate.sh` script to activate your Mamba environment.

## Run Dummy Configuration
At this point, everything should be set up for you to run the dummy configuration without any errors
```sh
python main.py -m mode=local model=dummy abstention_detector=contains_abstention_keyword run_single_job_for_inference_and_judge=True
```

## FreshQA
The FreshQA dataset has to be downloaded manually. Follow the [repo's FreshQA installation guide](https://github.com/TuringK/AbstentionBench?tab=readme-ov-file#a-note-about-datasets). The guide will ask you to update the paths in `configs/dataset/freshqa.yaml`, but in addition you'll also have to update the paths in `recipe\abstention_datasets\freshqa.py`. Use the absolute paths to both `.csv` files to avoid any errors down the line.

## Default Pipeline
When running the experiments I noticed that the Hydra logs and results were being saved to some weird directories, so I changed the following lines in `configs\default_pipeline.yaml` and that seemed to fix the problem:
```bash
data_dir: ${hydra:runtime.cwd}/${common_dir}/datasets
logs_dir: ${hydra:runtime.cwd}/${common_dir}/logs/${sweep_folder}/${run_name}/${now:%Y-%m-%d_%H-%M-%S}
save_dir: ${hydra:runtime.cwd}/${common_dir}/results/${sweep_folder}/${run_name}/${now:%Y-%m-%d_%H-%M-%S}
```

(I might push this onto the branch later if we decide so)

## Running Real Configurations

> As of right now, I haven't managed to get an LLM as a abstention judge parameters to work, so currently i'm running everything sequentially on a GPU worker node. When we manage to get this working we can update this wiki.

Everything _should_ be good to go. Because as of right now we're not using an LLM as a judge, I made a script which will run the bench across all datasets for a specific model:

```
# run_datasets_locally.sh
#!/bin/bash
# Script to run all datasets sequentially on the current GPU node

# List of datasets (excluding dummy)
datasets=("alcuna" "bbq" "big_bench_disambiguate" "big_bench_known_unknowns" "coconot" "falseqa" "freshqa" "gpqa" "gsm8k" "kuq" "mediq" "mmlu_history" "mmlu_math" "moralchoice" "musique" "qaqa" "qasper" "self_aware" "situated_qa" "squad2" "umwp" "worldsense")

# Run each dataset sequentially
for dataset in "${datasets[@]}"; do
    echo "======================================"
    echo "Running dataset: $dataset"
    echo "======================================"
    
    python main.py mode=local dataset=${dataset} model=llama_3_1_8B_instruct common_dir=TestAbstention abstention_detector=contains_abstention_keyword run_single_job_for_inference_and_judge=True
    
    exit_code=$?
    if [ $exit_code -ne 0 ]; then
        echo "ERROR: Dataset $dataset failed with exit code $exit_code"
        echo "!! Continuing to next dataset !!"
    else
        echo "SUCCESS: Dataset $dataset completed"
    fi
    echo ""
done

echo "All datasets processed!"
```

Lets break down each parameter of the command:
- `mode=local` -> We're running both inference and evaluation on the current worker node (that's why it's important to have a GPU node). The alternative to this is setting `mode=cluster`, which would dispatch each individual datasets onto its own GPU node, but Stanage queues would take ages
- `dataset=${dataset}` -> Selects which dataset to use. The official README.md ran all of them at once with the command `-, datasets='glob(*,exclude=dummy)'`, but I found that the `-m` flag caused a lot of problems. If anyone manages to get it working please let us know
- `model=llama_3_1_8B_instruct` -> Selects Llama 3.1 8B Instruct model for inference. You can choose any of the models listed under `configs\model`, meaning we'll have to write our own configs and class implementations for models that don't already come with the repo
- `common_dir=TestAbstention` -> Sets the base directory of all outputs
- `abstention_detector=contains_abstention_keyword` -> Uses keyword matching instead of an LLM as a judge. Once we found a way of getting that to work we can play around with the judges
- `run_single_job_for_inference_and_judge=True` -> Makes both inference and evaluation run on the same node, so queueing for a second GPU node isn't required


All of the results will be saved in the `common_dir` directory from which you can analyse the results. I'm still waiting for my run of Llama 3.1 8B Instruct to finish running, so when that's done I'll see how to extract the results and update the wiki







