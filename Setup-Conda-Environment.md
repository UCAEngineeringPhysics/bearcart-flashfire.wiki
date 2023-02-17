## 1. Install Miniforge
The following step should be the same both on host machine and on RPi.

### 1.1 Download and Run Installation Script 
```shell
cd ~
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh"
bash Mambaforge-$(uname)-$(uname -m).sh
```

### 1.2 Setup Conda Configurations
> - **If Bash is your shell (Your host machine running linux)**, copy and paste the following into `$HOME/.bashrc`
> - **If Zsh is your shell (that Ubuntu RPi)**, Copy and paste the following into `$HOME/.config/zsh/zsh-exports`
```shell
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('$HOME/mambaforge/bin/conda' 'shell.zsh' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "$HOME/mambaforge/etc/profile.d/conda.sh" ]; then
        . "$HOME/mambaforge/etc/profile.d/conda.sh"
    else
        export PATH="$HOME/mambaforge/bin:$PATH"
    fi
fi
unset __conda_setup
if [ -f "$HOME/mambaforge/etc/profile.d/mamba.sh" ]; then
    . "$HOME/mambaforge/etc/profile.d/mamba.sh"
fi
# <<< conda initialize <<<
```
**Note: you can use `mamba` or `conda` interchangeably, but `mamba` may speed things up. For example, to create a Conda environment, both `conda create -n <env_name>` and `mamba create -n <env_name>` would work.**

## 2. Setup Conda Environment on Host Machine
### 2.1. Create a Conda Environment
```shell
mamba create -n <env_name> python=3.10  # create env
mamba activate <env_name>  ## activate env
```
### 2.2 Install PyTorch with CUDA Support
```shell
mamba install pytorch torchvision torchaudio pytorch-cuda=11.6 -c pytorch -c nvidia
```
You can install other dependent packages (e.g. matplotlib, pandas, etc.) according to your needs either by Pip or Conda.
> This will install the latest version of pytorch. So far, we installed PyTorch 1.13.1.

## 3. Setup Conda Environment on RPi

### 3.1. Create a Conda Environment
```shell
mamba create -n <env_name> python=3.9  # create env
mamba activate <env_name>  ## activate env
```
### 3.2 Install All Dependent Packages using Pip
```shell
git clone -branch zhang_dev https://github.com/willward20/WHAM.git
cd WHAM
pip install -r requirements.txt
```
> This will install the PyTorch 1.10.2 and torchvision 0.10.0.
