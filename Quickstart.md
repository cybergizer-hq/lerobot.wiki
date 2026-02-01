## 1. Install Miniforge
```bash
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```
ALTERNATIVELY,
```
brew install --cask miniforge
```

## 2. Environment Setup
Create a virtual environment with Python 3.10, using conda:
```bash
conda create -y -n lerobot python=3.10
```

## 3. Activate your conda environment
```bash
conda activate lerobot
```

## 4. Install FFmpeg
```bash
conda install ffmpeg=7.1.1 -c conda-forge
```

## 5. Install LeRobot 🤗 From our fork:
First, clone the repository and navigate into the directory:
```bash
git clone git@github.com:cybergizer-hq/lerobot.git
cd lerobot

pip install -e .
pip install -e ".[feetech]"
```