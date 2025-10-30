A guide on how to install Mamba on your HPC account

## Prerequisites
Make sure you're running a worker node (GPU not required):
```bash
srun --pty bash -i
```

## Prepare Shell
Load all of the required modules:
1. GCC -> `module load GCC/12.3.0`
2. CUDA -> `module load CUDA/12.1.1`

## Install Mamba
1. Download the Mamba installation script
```bash
wget https://github.com/conda-forge/miniforge/releases/download/25.9.1-0/Miniforge3-25.9.1-0-Linux-x86_64.sh
```
2. Set execution permissions on the file
```bash
chmod +x ./Miniforge3-25.3.1-0-Linux-x86_64.sh
```
3. Run the script
```bash
./Miniforge3-25.3.1-0-Linux-x86_64.sh
```

Mamba will ask for a default install directory, I would NOT recommend setting it to your home `/~` (default) to prevent hitting the file quota. I put mine in my fastdata folder `/mnt/parscratch/users/[YOUR_USERNAME]/private/mamba`

## Add Mamba to PATH
You'll need to add the Mamba executable to your path to be able to call it from anywhere. The executable is found under the Mamba's installation directory followed by `/bin`, so in my case `/mnt/parscratch/users/[YOUR_USERNAME]/private/mamba/bin`. The easiest way of doing this is by editing your `~/.bashrc` by adding the following line at the very bottom of the file:
```bash
PATH="/mnt/parscratch/users/[YOUR_USERNAME]/private/mamba/bin:$PATH"
```

You'll then need to reload the shell by running `source ~/.bashrc`. You should be able to use the `mamba` command now