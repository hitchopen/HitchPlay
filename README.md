<p align="center">
  <img src="assets/hero.jpg" alt="HitchPlay: drive a robot by talking to it. A phone shows the spoken request and asks for confirmation, next to the real rover." width="100%">
</p>

HitchPlay lets you control a robot in plain language. Say what you want, and an Android phone turns your words into a ROS 2 command. Once you approve it, the rover carries it out.

<p align="center">
  <a href="https://youtu.be/QfCmIGPUlbI"><b>Watch the demo</b></a>
  &nbsp;·&nbsp;
  <a href="#get-started"><b>Get started</b></a>
  &nbsp;·&nbsp;
  <a href="#work-with-us"><b>Work with us</b></a>
</p>

<p align="center">
  <a href="https://youtu.be/QfCmIGPUlbI"><img src="assets/demo.jpg" alt="Frame from the demo video: the phone app on the left, the rover returning to base in a hallway on the right. Select to watch." width="100%"></a>
</p>

## How it works

<p align="center">
  <img src="assets/how-it-works.png" alt="Four steps. On the phone, offline: 1, speak. 2, Whisper hears the words and Qwen 2.5 7B writes the ROS 2 command. 3, confirm the command. On the rover: 4, drive, mapping with LiDAR and stopping for obstacles." width="100%">
</p>

The app also shows live video, the map and battery level, and lets you drive by hand or send the rover back to base.

## Why it matters

- **It works without the cloud.** After a one-time 4.8 GB model download, speech recognition and the language model run offline on the phone.
- **No programming needed.** You describe the movement, and the app writes the ROS 2 command.
- **You stay in control.** The app waits for your approval, and the rover stops when its LiDAR detects an obstacle ahead.
- **It can grow beyond one robot.** Commands are standard ROS 2 service calls, so the approach can be adapted to other ROS 2 robots.

## What you need

<img src="assets/rover.jpg" alt="The rover, with labels for the LiDAR, which maps the space and detects obstacles, and the onboard computer, which runs ROS 2" width="48%" align="right">

- **Phone:** Android, with Snapdragon 8 Gen 2, 8 Gen 3 or 8 Elite
- **Robot:** Leo Rover
- **Onboard computer:** Raspberry Pi 5 with Ubuntu 24.04 and ROS 2 Jazzy
- **LiDAR:** Slamtec A2M12
- **Camera:** optional, for live video

HitchPlay is an early release, tested on the Leo Rover.

<br clear="both">

## Get started

| Step | Guide |
|---|---|
| 1. Set up the rover | [English](src/INSTRUCTIONS.md) · [中文](src/INSTRUCTIONS_CN.md) |
| 2. Install the phone app, called Ursa | [Quick start](ursa/README.md#getting-started-with-the-app) · [Build guide](ursa/BUILD_GUIDE.md) |
| No compatible phone? | [Control the rover from a PC](example/README.md) |

## Work with us

Want to bring HitchPlay to another robot, or support the project? Write to [info@intelligentracing.com](mailto:info@intelligentracing.com).

## Credits and license

**Rover ROS 2 server:** Kai Mohl, Franco Huang, Tianlun Zhang, Alex Nan, Michael Wu and Dr. Allen Y. Yang.
**Phone app:** sponsored by Qualcomm and built on its [Chat App demo](https://github.com/quic/ai-hub-apps). **Demo video:** Xinran Fang.

HitchPlay is licensed under [AGPL-3.0](LICENSE). The `ursa` directory includes third-party code under the [Qualcomm BSD-3-Clause license](third-party-licenses/qualcomm-bsd3-clause.txt). © 2025
