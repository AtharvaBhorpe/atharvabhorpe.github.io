---
title: 'One Contract, Two Arms: Letting Coding Agents Drive Real Robots at HackLab Berlin'
summary: 'How our team took 3rd place in the NormaCore track: why we stopped asking models for motions and let a coding agent write the robot code instead, what worked, what failed, and an honest look at the numbers.'
cover: /images/writing/hacklab-code-as-policy/elrobot-at-hacklab.jpg
coverAlt: The NormaCore ElRobot holding a block above the mat at HackLab Berlin, with a rubber ring and cubes on the table.
---

Last weekend (21 and 22 November 2026) my team and I took part in **HackLab #2, Robotics x BRISA**, in Berlin, on the NormaCore track. We had a NormaCore ElRobot (7 joints and a parallel gripper), three cameras, and two days. By the end we also had an SO-101 on the same table, and a coding agent that handed a cube from one arm to the other in the air. We finished **3rd in the NormaCore track**.

This post covers what we built, the order we tried things in, and what failed. The code, the data and every result are in the repository: [rain-droid/norma-core-5](https://github.com/rain-droid/norma-core-5).

<!-- TODO: add the demo video here, e.g. <video controls playsinline preload="metadata" src="/media/hacklab-handover.mp4"></video> -->

## The question

Most current approaches to "AI controls a robot" use a model that decides each motion again from the current camera image: a vision-language-action model, or a vision model that outputs gripper positions. That works, but it has two properties that bothered us:

- **The same task the second time is a new decision.** Nothing guarantees the same commands.
- **A correction does not stay.** If you fix a failure, the fix lives in your head or in more training data, not in the system.

So we asked a different question: what if the AI never outputs a motion at all? What if a **coding agent** (Claude Code, Codex or pi) writes and runs Python, and the Python moves the arm? This idea is called *code as policy*. Our version is inspired by [RoboHarness V2](https://github.com/BinceQu/RoboHarness/tree/main/harness/v2), whose central idea is that **the workspace is the harness**.

## First attempt: let a model decide

We did not start there. Alexander first integrated the **Dream-1 API** from DreamLabs as a "vision to gripper position" service. The gripper positions it returned were off on both arms, so we stopped using it.

In parallel, Rayane built a different approach for the SO-101: an **OpenAI decision model** that looks at the wrist camera and makes 1 to 3 decisions per second. I come back to it at the end, because it turned out to be the most useful comparison we had.

## The idea: one contract, everything else is code

The robot understands joint angles, so the contract between the agent and the robot is **only joint angles**. The full robot-side interface is one HTTP call:

```json
POST /api/joints
{"path": [[0.0, -0.37, -0.51, 0.63, 0.0, 1.28, 0.0]], "gripper": 0.5, "speed": 0.8}
```

Everything else lives in a `workspace/` folder where the agent starts: one Python file for each tool (`find_objects`, `pick_at`, `place_at`, `hand_over`, ...), robot models, camera calibrations, skills written in Markdown, and a call history. Inverse kinematics (Pinocchio and Pink), grasp planning, camera geometry and collision checks are all Python the agent can read, run and **change**.

A task then looks like this: the person says "put the blue cube on the pink box". The agent runs `find_objects`, then `pick_at`, then `place_at`, then `find_objects` again to check. If something needs a new behaviour, the agent writes a new script. If a task works, it saves the method as a skill.

## The journey, roughly in order

**Saturday afternoon: bring-up.** Servo calibration, the agent workspace, and the camera calibration, which Arian built: the lens parameters of each camera, the pose of the fixed cameras, and the hand-eye calibration of the wrist camera. One surprise: the ElRobot runs on 7.5 V rather than 12 V, so we had to patch the Station's calibration to scale its torque cap with the supply voltage.

The workspace itself was a mat with an AprilTag in each corner. The overhead camera measures object positions on the mat relative to these tags, and the wrist camera sits on the gripper.

![Top-down view of the mat with the four AprilTags, the overhead camera stand, the gripper and the wrist camera labelled](/images/writing/hacklab-code-as-policy/mat-setup-annotated.jpg)

The first real problem was not the robot but the light. At the default exposure, the overhead camera decoded the far-left tag in only 6 of 25 frames, probably because the white tape washed out the tag borders. At 4 ms exposure it decoded it in 25 of 25. The picture is much darker, but the tags are what count. (We also could not get more than 640x480 out of the cameras at first. A setup script that hands the cameras back to the kernel driver before the Station starts fixed that later, and we ran at 1280x720.)

![The overhead and wrist camera at the default exposure (left) and at 4 ms (right)](/images/writing/hacklab-code-as-policy/exposure-default-vs-4ms.jpg)

**Saturday evening: first real pick.** The top camera was calibrated from AprilTags on the mat, and the arm made its first real pick at about 20:30. An hour later came the most important design change of the weekend: **the workspace tools run in the agent's shell, and the robot side takes joint commands only.** From then on, no new function needed any change on the robot side.

**Saturday night: tracking and recovery.** Live object tracking, so a pick aims at the new position if someone moves the object. Tools that report *why* a move failed. Units in every argument name (`yaw_deg`, not `yaw`). The web UI shows what the agent sees: every object the tracker found, with its colour name, on any of the cameras.

![The web UI with the wrist camera view, each detected object outlined and named](/images/writing/hacklab-code-as-policy/webui-wrist-objects.jpg)

**Sunday early morning: verification.** Arian calibrated the wrist camera, including a hand-eye fit that copes with a half-turned calibration board. With it, `pick_verified` checks a pick with the wrist camera before and after the grasp. Arian also added two things that made the agent easier to work with: a blocked move now retries once, more slowly, and a steps panel in the web UI shows what is running now and what comes next. The tracker also learned to reason about piles of overlapping objects it did not see being built.

| Before the pick: the wrist camera corrects the aim | After the pick: the wrist camera confirms the object |
|---|---|
| ![Wrist camera view before the pick](/images/writing/hacklab-code-as-policy/pick_verified_before.jpg) | ![Wrist camera view after the pick](/images/writing/hacklab-code-as-policy/pick_verified_after.jpg) |

**Sunday morning: voice, and a mistake.** We added text and voice chat in English, German and French, with the Claude Agent SDK as the agent and Phonon for text to speech. For speech to text, we compared Parakeet v3 with Whisper `small` on nine synthesised sentences. Parakeet took about 300 ms per sentence against about 1250 ms, with fewer word errors in normal conditions (11% against 15%). Whisper did better in heavy noise, so it stays as the fallback. Nine sentences is an indication, not a benchmark.

Then I made a request that felt sensible at the time: a safer way to move, with only straight-line paths, always a top-down grasp, and a refusal when the object is too far away.

![The request for a safe movement mode, under the Parakeet and Whisper comparison](/images/writing/hacklab-code-as-policy/safe-mode-request.jpg)

The agent built it as "safe mode", along with a "collaboration mode". Both reduced the reach and the speed so much that we removed them the same morning. With the gripper forced straight down, the arm could reach an area of only about 32 by 12 cm, against 36 cm of reach when it may lean. Most of the table was "too far". Collaboration mode (lower torque, capped speed, stop on touch) made every task slower for a touch detection nobody needed yet.

A better safety fix came from a simpler complaint. The agent had just picked a roll of tape by its band and written the method into the pick-and-place skill. But the arm kept going down into the paper mat and tearing it, so I told it that. The fix was one rule in `pick_at`: never close the gripper lower than 20 mm.

![The agent picking a roll of tape by its band, updating the skill file, and then being told it keeps tearing the mat](/images/writing/hacklab-code-as-policy/agent-tape-skill.jpg)

**Sunday midday and afternoon: a second arm.** We added an Orbbec depth camera, then put an SO-101 next to the ElRobot on the same NormaCore Station, put both arms into one collision-checked model, and tried a hand-over in the air. That last part is where most of the learning happened.

![The two-arm table: the SO-101 on the right, the ElRobot at the bottom, the depth camera on its stand, and the objects on the mat](/images/writing/hacklab-code-as-policy/two-arm-table.jpg)

## The moment it clicked: the rubber ring

The pick-and-place skill had no text about rings. The standard pick tool aims at the centre of an object, and the centre of a ring is a hole.

We asked the agent to move a brown rubber ring, about 9 cm across, which is wider than the jaws. It did not use the standard pick. It read one point on the rim from the camera image and put one finger down the hole. It worked on the first attempt: the jaws closed to 19 mm on the rim. Then the agent **wrote that method into the skill file**, so the next agent that gets a ring reads it first. Later it picked a roll of tape the same way.

![The agent's session: it picks the ring by its rim, adds seven lines to the pick-and-place skill, and reports that it worked on the first try](/images/writing/hacklab-code-as-policy/agent-ring-skill.jpg)

To me this is what code as policy offers: the knowledge ends up in a file in the repository, not in model weights.

## Return measurements, not "ok"

The most useful rule we found was simple: **tools return what the robot measured.** That means the width between the jaws after a grasp, a height that was 16 mm short, or a gap of 18 mm. Every correction the agent made started from a number in a tool result. A tool that only says "ok" or "failed" gives the agent nothing to debug.

## Two arms, one cube, 91 minutes

The task: the ElRobot hands a 30 mm cube to the SO-101, in the air.

![Every hand-over attempt of the afternoon, in order](/images/writing/hacklab-code-as-policy/chart_handover_attempts.png)

**Stage 1: computed poses.** The agent computed both poses from the depth camera and a calibration between the arms. Most attempts failed, and each failure taught us something:

1. The SO-101 has no level pose near its own base, so it now comes to the cube **from below**.
2. The SO-101 stops 8 to 18 mm too low when it reaches out. Its servos are soft. The tool now **reads the joints after the move and corrects the height**. With this correction, the computed hand-over went from 0 of 3 to 2 of 2.

**Stage 2: one demonstration.** With the motors off, a person moved both arms through the hand-over by hand, once (164 seconds, 9 poses recorded). The arms replayed the poses within 2 mm, and the first replay still missed, because the cube sat about 10 mm further back in the fingers than in the demonstration. The agent added a step: **offer the cube 1 cm further, up to 3 times.** After that, 4 of the next 6 attempts worked.

![A grip that missed and a grip that worked, from the side and from the wrist camera](/images/writing/hacklab-code-as-policy/handover_grip_missed_and_worked.jpg)

Over the afternoon, 1 of the first 8 attempts worked, and 5 of the last 8. Why not every time? The jaws open 53 mm around a 30 mm cube, which leaves about 11 mm on each side. The errors that remain add up to about the same amount:

![Each remaining error compared with the room in the jaws](/images/writing/hacklab-code-as-policy/chart_error_budget.png)

## Keeping two arms from hitting each other

Both arms live in one model as capsules, including their wrist cameras, and the depth camera adds a height map of what stands on the table. Before a move starts, the tool walks the full joint path. If any part comes within 2 cm of the other arm, or goes through an object, the move is refused, and the tool says why, in plain words:

```
not moving: on the way this arm's gripper would hit the thing 47 mm tall at x=+0.078 y=+0.250.
Go over it or another way; if it has been moved since, scan again (tools/scan_obstacles.py).
```

Of 6 refused moves, 4 were correct and 2 were too strict, so we adjusted the rule. Before the check existed, the SO-101 hit a roll of tape once. A check that sometimes refuses a safe move is still better than no check.

![The web UI after a failed hand-over, with the cause shown in red](/images/writing/hacklab-code-as-policy/webui_handover_failed.jpg)

## What did not work

| What | Why |
|---|---|
| Dream-1 API for gripper positions | The positions were off on both arms. |
| Safe mode and collaboration mode | They reduced the reach and the speed too much. Removed after one morning. |
| Hand-over of a pink foam block | The ElRobot's fingers covered the block, so the SO-101 had nothing to hold. |
| Stacking with the SO-101 (0 of 2) | We calibrated it in the air, and it was 2.5 to 4.5 cm off at the table. |
| Correcting the SO-101 with the top camera | From above, its own camera hides its gripper. |
| Chess and drawing | Tested only in the simulator. |
| The newest Orbbec SDK | It did not recognise our depth camera, so we built the old v1 SDK from source. |

## Harness vs. decision model

The comparison with Rayane's decision-model branch was the most useful result of the weekend. As the team saw it, the decision model was about **twice as fast per decision and much cheaper**, it needed **no camera-to-robot calibration**, and it matched the harness on simple pick tasks. But it makes a new plan every time, and it keeps nothing it learns.

The harness is slower (seconds per agent step) and needs calibration. In return, the same task runs the same script the second time, and every correction stays in the repository as a tool or a skill.

We did not find one approach that was best for all tasks. **A fast decision model suits simple, one-off tasks. Code as policy suits tasks that must run the same way every time, and corrections that must stay.**

## What I'm taking away

- **Keep the contract small.** Joint commands only. Every new function was Python in the workspace.
- **A calibration is valid only where you made it.** The SO-101 was accurate to 8 mm in the air and 4.5 cm off at the table.
- **Measure and use with the same sensor.** We related the two arms with the depth camera rather than a ruler. The camera's error then largely cancels out, because the same camera is used again during the hand-over.
- **Soft servos do not stop where you command them.** Read the joints after each move and correct.
- **One demonstration is a good start, not the solution.** It needed one more correction to work.
- **Small counts are not proof.** Our best result is 5 of 8. We report every count, so you can judge for yourself.

## Results at a glance

| What | Result |
|---|---|
| Pick and place of a 30 mm cube (ElRobot) | 3 of 3 clean grasps |
| Place accuracy | 4 mm at 22 cm from the base; 8 to 12 mm at 34 to 35 cm |
| Hand-over of a 30 mm cube | 1 of the first 8, 5 of the last 8 |
| Stacking with the SO-101 | 0 of 2 |
| Workspace tests | 35 of 35 pass |

## Team and thanks

![Our team on stage at HackLab with the NormaCore track 3rd place on the screen](/images/writing/hacklab-code-as-policy/third-place-normacore.jpg)

We were Team 5 of the NormaCore track: [Alexander (Sander) Adamov](https://www.linkedin.com/in/alex-adamov/), [Gracia Lukelo](https://www.linkedin.com/in/gracialukelo/), [Arian Malekzadeh](https://www.linkedin.com/in/arian-malekzadeh/), [Rayane Bendjelida](https://www.linkedin.com/in/rayane-bendjelida/) and me. Some of the original team did not show up, so the organisers put new members with us, and it worked out well. We finished 3rd in the NormaCore track. Thanks to HackLab, BRISA and NormaCore for the hardware, the space, the recognition and a very long weekend.

The full write-up, with every diagram, run log and measurement, is in the [repository README](https://github.com/rain-droid/norma-core-5) and in `docs/RESULTS.md`.
