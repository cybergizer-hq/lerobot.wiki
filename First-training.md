## Imitation Learning on Real-World Robots
### TL;DR
1. Record data
2. Train model
3. Run it!

## 1. Record a dataset
```bash
lerobot-record  \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodemABCDEF \
    --robot.id=follower1 \
    --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/tty.usbmodem123456 \
    --teleop.id=leader1 \
    --display_data=true \
    --dataset.repo_id=HF_USERNAME/my_first_dataset \
    --dataset.num_episodes=10 \
    --dataset.single_task="pickup the lego cube and put it into the bin" \
    --dataset.push_to_hub=true \
    --dataset.episode_time_s=30 \
    --dataset.reset_time_s=20
```

### TIP
640x480:30FPS is enough

### Manual dataset upload (normally happens automatically)
```bash
hf upload HF_USERNAME/my_first_dataset ~/.cache/huggingface/lerobot/HF_USERNAME/my_first_dataset --repo-type dataset
```

### Visualize dataset
TBD

## 2. Train model
```bash
python src/lerobot/scripts/lerobot_train.py \
  --dataset.repo_id=HF_USERNAME/my_first_dataset \
  --policy.type=act \
  --output_dir=outputs/train/pick_place_lego \
  --job_name=train_job \
  --policy.device=cuda \
  --wandb.enable=true \
  --policy.repo_id=HF_USERNAME/pick_place_lego \
  --policy.push_to_hub=true \
  --batch_size=8 \
  --log_freq 1000
```

## 3. Evaluate model
TBD: eval?
```
lerobot-record  \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodemABCDEF \
    --robot.id=follower1 \
    --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/tty.usbmodem123456 \
    --teleop.id=leader1 \
  --display_data=true \
  --dataset.repo_id=HF_USERNAME/eval_pick_place_lego \
  --dataset.single_task="pickup the lego cube and put it into the bin" \
  --policy.path=HF_USERNAME/pick_place_lego \
  --dataset.push_to_hub=true \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=20
```