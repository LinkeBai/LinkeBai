# FIRA 13取7

Vision-based motion control and speed planning for a differential-drive soccer robot.

**2026 中国机器人大赛暨 RoboCup 机器人世界杯中国赛（中国机器人大赛赛区）**  
FIRA 小型组 · 标准平台 · 河海衡矩队 · **一等奖（冠军）**

### Motion control

The controller estimates speed and turn rate from timestamped camera observations. It rejects duplicate frames and resets its estimates when tracking is lost.

### Cornering

Before entering an arc, the planner checks how fast the outer wheel needs to turn. It reserves 20% of the wheel command range for corrections and adjusts the lookahead distance as speed changes.

### Testing

Trial logs record planned speed, measured speed and turn-rate error so different feedback settings can be compared under the same conditions.

[← Profile](https://github.com/LinkeBai) · [Awards](https://github.com/LinkeBai/LinkeBai/blob/main/Awards.md)
