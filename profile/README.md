<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-logo.png" alt="Kindtix logo" width="120">
</p>

<h1 align="center">Kindtix</h1>

<p align="center"><strong>Helping robots learn reliably, from clean data to real hardware.</strong></p>

Kindtix is an early-stage robotics company. Our plan is two separate pieces of software that work together. The first one works today:

| | What it does | Status |
|---|---|---|
| **Kindtix Studio** | Finds and fixes bad recordings in robot training data | Working, in testing |
| **Simulation software** | Lets robots practise in a virtual world before they run on real hardware | Planned, not built yet |

## Kindtix Studio: clean the data

Robots learn by copying recorded demonstrations, and many of those recordings are broken. The video freezes, the cameras drift out of sync with the joints, or the arm sits idle for half the episode. Studio finds those episodes before they reach training.

Kindtix Studio is an app for checking and cleaning robot demonstration datasets in the [LeRobot](https://github.com/huggingface/lerobot) format.

1. **Load** a dataset from the Hugging Face Hub or a local folder.
2. **Check** every episode automatically.
3. **Review** the video next to the joint plot, with problems marked on the timeline. You decide what to keep, remove or fix.
4. **Export** a new LeRobot dataset with your labels and a report of every problem found. The original is never changed.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-studio.png" alt="Kindtix Studio showing an episode list, two camera views, a joint position plot with a flagged section, and Keep, Remove and Needs fix buttons">
</p>

<p align="center"><sub>Studio reviewing the public dataset <a href="https://huggingface.co/datasets/lerobot/svla_so101_pickplace">lerobot/svla_so101_pickplace</a>. It flagged 5 of 50 episodes. In this one, the joint readings freeze for about 2 seconds while the robot is being told to move.</sub></p>

### What it checks for

- Frozen or dropped video frames
- Video and robot data out of sync
- Sudden joint jumps
- Missing values
- Idle or very short episodes
- Duplicate episodes

The checks are plain, readable rules, so you can see why an episode was flagged. A person makes the final call.

## Next: train robots in simulation

Our second product will be its own software, linked to Studio. This is how we plan for it to work:

1. **Build the virtual world.** Load a digital model of the robot, with its joints, motors, weight and sensors, into a physics simulator such as MuJoCo or NVIDIA Isaac Sim. Then add floors, objects and lighting.
2. **Let the robot practise.** In imitation learning, it copies demonstrations recorded by a person. In reinforcement learning, it tries things, gets a score and improves.
3. **Run many copies at once.** Simulations run in parallel and can go faster than real time, and a crash costs nothing.
4. **Randomise everything.** Friction, weight, lighting, object positions and sensor noise keep changing, so the robot doesn't memorise one perfect world.
5. **Move it to the real robot.** Load the trained "brain", called a policy, onto the hardware, then test it and fine-tune it with real data.

We'll build on existing physics simulators and start small, with one robot arm and one pick-and-place task.

## How they link

```mermaid
flowchart LR
    A[Real recordings] --> B[Studio<br/>cleans the data]
    B --> C[Simulation<br/>trains and tests the policy]
    C --> D[Real robot]
    D -->|new recordings| A
    C -->|where it fails| B
```

Studio gives the simulation clean demonstrations to learn from. The simulation shows where the robot still fails, which tells you what to record next. New recordings from the real robot go back into Studio.

## Where we are

We're a small team. Studio works today and we're testing it on public LeRobot datasets. The simulation software is still a plan, and it may change as we learn. Our code is private for now.

## Talk to us

Do you work with robots, or record robot data? [Open an issue](https://github.com/Kindtix/.github/issues/new) and tell us what slows you down. Please don't post private data there, because issues are public.
