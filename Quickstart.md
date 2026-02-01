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

---

# SO-101

## 1. Find the USB ports associated with each arm
```bash
python src/lerobot/scripts/lerobot_find_port.py 
# example: /dev/tty.usbmodem123456
```

## 3. Calibrate Arms

### Leader
```bash
python src/lerobot/scripts/lerobot_calibrate.py \
    --teleop.type=so101_leader \
    --teleop.port=/dev/tty.usbmodem123456 \
    --teleop.id=leader1
```

### Follower
```bash
python src/lerobot/scripts/lerobot_calibrate.py \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodemABCDEF \
    --robot.id=follower1
```

Congrats 🎉, your robot is all set to learn a task on its own. Start training it by following the tutorial.

You can test and verify your setup by playing with teleoperation:
```bash
python src/lerobot/scripts/lerobot_teleoperate.py \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodemABCDEF \
    --robot.id=follower1 \
    --teleop.type=so101_leader \
    --teleop.port=/dev/tty.usbmodem123456 \
    --teleop.id=leader1
```

---

## Imitation Learning on Real-World Robots
1. Record data
2. Train model
3. Evaluate model

> [!IMPORTANT]
> **Note:** Better to decrease cameras resolution (e.g., 640x480).

## 4. Record a dataset

## 5. Dataset upload

## 6. Replay an episode