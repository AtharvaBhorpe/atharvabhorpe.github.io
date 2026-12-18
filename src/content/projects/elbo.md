---
title: Elbo
summary: A 3D-printed six-axis leader and follower arm set. I made it by removing one joint from the open-source ElRobot.
order: 0
objective: Turn a seven-axis open-source arm into a simpler six-axis one.
outcome: 'Calibrated, teleoperated and recorded on the real arms · policy training not yet run.'
tools: ROS 2 Jazzy · MoveIt 2 · LeRobot · MuJoCo · Foxglove · SolidCraft
role: Mechanical redesign, robot model, calibration and software
image: /images/elbo-leader-and-follower.webp
imageWidth: 1200
imageHeight: 675
imageAlt: The black Elbo leader arm with a handle in front of the orange Elbo follower arm with a gripper and camera; both have a blue upper arm
caption: The leader (front) and the follower (back).
thumbnail: /images/elbo-leader-and-follower.webp
thumbnailAlt: The Elbo leader and follower arms on a desk
demo:
  src: /media/elbo-assembly.mp4
  poster: /images/elbo-assembly-poster.jpg
  width: 1280
  height: 720
  sourceUrl: /media/elbo-assembly.mp4
  description: 'Step-by-step assembly of the follower in 35 steps, with servo horns, screws and the camera, rendered from the CAD model. Blue parts are new in Elbo; orange parts come from ElRobot.'
evidence: Calibration, teleoperation, recording and replay ran on the real arms. Policy training and rollout have not been run yet. Reach and mass come from the robot model, not from measurement. The animation is a CAD render, not a recording.
sources:
  - label: Elbo arm, printable parts and ROS 2 workspace
    url: https://github.com/AtharvaBhorpe/elbo
  - label: Elbo LeRobot workspace
    url: https://github.com/AtharvaBhorpe/elbo_lerobot
  - label: NormaCore ElRobot, the original design
    url: https://github.com/norma-core/norma-core/tree/main/hardware/elrobot
---
<section class="panel prose">

## Problem and objective

The [NormaCore ElRobot](https://github.com/norma-core/norma-core/tree/main/hardware/elrobot) is an open-source, 3D-printed arm with seven joints and a gripper. Seven joints are one more than a pose in space needs.

Elbo is the same arm with six joints: one motor fewer per arm and the standard six-axis layout.

</section>

<section class="panel prose">

## My contribution and approach

### The arm

I removed motor 3 and its joint. One longer upper-arm part and two shields replace the two brackets around that motor, and the base shield is reworked. Every other printed part is the ElRobot part.

<figure class="media"><img src="/images/elbo-follower.webp" width="675" height="1200" alt="The orange Elbo follower arm with its blue upper arm, a parallel-jaw gripper and a wrist camera" loading="lazy" /></figure>

- **Joints:** 6, plus a parallel-jaw gripper.
- **Motors:** 7 Feetech ST3215 (12 V) per arm.
- **Reach:** 416 mm from the shoulder axis to the jaw tips, from the model.
- **Mass:** 0.94 kg with motors, from the model.
- **New printed parts:** 4.

### The software

- **Robot model:** a URDF whose frames, masses and inertias come from the CAD file. MuJoCo loads the same file.
- **Calibration:** you move each joint by hand to both stops. The script derives the zero, the direction and the limits.
- **ROS 2:** MoveIt 2 planning with Pick IK, and MoveIt Servo with keyboard or PS4 controller input.
- **LeRobot:** a plugin that adds Elbo as a leader and a follower, with tasks to teleoperate, record, replay, train and roll out.
- **Foxglove:** a live 3D view of both arms, with buttons that start each task.

</section>

<section class="panel prose">

## Results and limitations

<img src="/images/elbo-leader-and-follower-pose.webp" width="1200" height="675" alt="The Elbo leader and follower arms in the same bent pose during teleoperation" loading="lazy" />

Both arms are calibrated. Teleoperation, recording and replay work on the real arms.

Policy training and rollout have not been run yet, so this project makes no claim about learned behaviour.

Elbo is derived from ElRobot, which NormaCore licenses under Apache-2.0. Elbo uses the same license.

</section>
