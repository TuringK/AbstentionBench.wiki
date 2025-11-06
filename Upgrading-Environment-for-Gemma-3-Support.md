# Upgrading Environment for Gemma 3 Support

## Overview
Gemma 3 requires updated dependencies:
- **vLLM**: 0.6.4 → 0.8.5+
- **PyTorch**: 2.5.2 → 2.6.0
- **CUDA**: 12.1 → 12.4

## Prerequisites
- Complete the original setup guide (HuggingFace auth, repository cloned)
- Access to a GPU worker node

## Recommended: Recreate Environment

The safest approach is to recreate the environment from scratch using the updated setup script.

### 1. Remove Old Environment
```bash
mamba env remove -n abstention-bench
```

### 2. Load Required Modules
```bash
module load GCC
module load CUDA/12.4
```

### 3. Run Updated Setup Script
Save as `setup.sh`:

```bash
#!/bin/bash
# setup.sh

# Create and activate the new environment as per the environment.yml file
mamba env create -f environment.yml
mamba activate abstention-bench

# Install uv for faster and clearer dependency management
pip install uv

# We need PyTorch first to build vllm dependencies
if [[ $OSTYPE == "darwin"* ]]; then
    uv pip install torch==2.6.0 
else
    uv pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
fi 

uv pip install tiktoken sentencepiece --only-binary :all:
uv pip install xformers==0.0.29.post2 --no-build-isolation # build will use already installed PyTorch
uv pip install vllm==0.8.5.post1 --torch-backend=cu124
uv pip install -e .

# Test that PyTorch is installed correctly
pytorch_version_output=`python -c "import torch; print(torch.__version__)"`
if [[ $pytorch_version_output == *"124"* ]]; then
    echo "PyTorch is installed with CUDA 12.4!"
else
    echo "PyTorch installation missing CUDA 12.4. Please install with pip using official instructions"
fi
```

Run it:
```bash
chmod +x setup.sh
./setup.sh
```

## Alternative: Upgrade Existing Environment

If you feel confident, you can upgrade your existing environment instead:

### 1. Load Required Modules
```bash
module load GCC
module load CUDA/12.4
```

### 2. Activate and Upgrade
```bash
mamba activate abstention-bench

# Install uv
pip install uv

# Upgrade to PyTorch 2.6 with CUDA 12.4
if [[ $OSTYPE == "darwin"* ]]; then
    uv pip install torch==2.6.0 
else
    uv pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
fi 

# Upgrade dependencies
uv pip install tiktoken sentencepiece --only-binary :all:
uv pip install xformers==0.0.29.post2 --no-build-isolation
uv pip install vllm==0.8.5.post1 --torch-backend=cu124
uv pip install -e .
```

## Update Activation Script
Update `activate.sh`:

```bash
# activate.sh
module load GCC
module load CUDA/12.4

mamba activate abstention-bench
```

Run this every time you log onto a worker node.

## Request Gemma 3 Access
Request access on Hugging Face:
- [[Gemma 3 1B](https://huggingface.co/google/gemma-3-1b-it)](https://huggingface.co/google/gemma-3-1b-it)

## Key Version Changes
- CUDA: 12.1.1 → 12.4
- PyTorch: 2.5.2+cu121 → 2.6.0+cu124  
- vLLM: 0.6.4 → 0.8.5.post1
- xformers: 0.0.28 → 0.0.29.post2