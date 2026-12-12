# FIRA 5v5

A semi-autonomous robot soccer system combining OpenCV tracking with team strategy in C++.

**2026 中国机器人大赛暨 RoboCup 机器人世界杯中国赛（中国机器人大赛赛区）**  
FIRA 小型组 · 半自主5vs5 · 河海溯澜队 · **三等奖**

### Perception and strategy

An OpenCV pipeline processes camera frames. The C++ strategy engine uses the resulting field positions and shared geometry routines to decide how the team should move.

### Hardware and simulation

Separate camera and radio interfaces connect the strategy engine to a Daheng camera and a USB340 wireless transmitter. Simulation plugins let the same decision logic run without the physical field.

### Operator interface

A Qt 6 desktop application brings the vision and control modules together for match operation.

[← Profile](https://github.com/LinkeBai) · [Awards](https://github.com/LinkeBai/LinkeBai/blob/main/Awards.md)
