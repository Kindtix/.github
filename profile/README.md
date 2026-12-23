<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-logo.png" alt="Kindtix logo" width="120">
</p>

<h1 align="center">Kindtix</h1>

<p align="center"><strong>Helping robots learn reliably, from clean data to real hardware.</strong></p>

<p align="center"><a href="https://kindtix.github.io/kindtix-explainer/"><strong>▶ See how Kindtix works</strong></a> (interactive page)</p>

Kindtix is an early-stage robotics company. Our plan is two separate pieces of software that work together. The first one works today:

| | What it does | Status |
|---|---|---|
| **Kindtix Studio** | Cleans robot training data and coaches you on what to record next | Working, in testing |
| **Simulation software** | Lets robots practise in a virtual world before they run on real hardware | Planned, not built yet |

## Kindtix Studio

Robots learn by copying recorded demonstrations, and many of those recordings are broken. The video freezes, the cameras drift out of sync with the joints, or the arm sits idle for half the episode. Even a clean dataset can have gaps, such as parts of the table where nobody ever recorded a pick-up.

Kindtix Studio is an app that finds both problems in datasets in the [LeRobot](https://github.com/huggingface/lerobot) format. It has three workspaces:

| Workspace | What you do there |
|---|---|
| **Review** | Watch one recording at a time and decide whether to keep it |
| **Curate** | See the whole dataset on one map and sort it in bulk |
| **Coach** | Find out what to record next |

You can move, float or resize every panel, or open it in its own window on a second screen, then save the layout you like.

### Review: clean the data

1. **Load** a dataset from the Hugging Face Hub or a local folder. Raw robot recordings, as camera videos or HDF5 files, can be imported too (first version).
2. **Check** every episode automatically.
3. **Review** the video next to the joint plot and a 3D view of the arm, with problems marked on the timeline. You decide what to keep, remove or fix.
4. **Export** a new LeRobot dataset with your labels and a report of every problem found. The original is never changed.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-studio.png" alt="The Review workspace: an episode list, two camera views, a 3D arm, a joint position plot with flat lines marked as idle time, and Keep, Remove and Needs fix buttons">
</p>

<p align="center"><sub>Studio reviewing the public dataset <a href="https://huggingface.co/datasets/lerobot/svla_so100_sorting">lerobot/svla_so100_sorting</a>, unmodified. It passes 34 of the 52 episodes and asks a person to look at 18. In this one, the arm never moves for the whole 11 seconds.</sub></p>

Studio checks for:

- Frozen or dropped video frames
- Black or blurred cameras
- Video and robot data out of sync
- Sudden joint jumps
- Commands shifted from the robot's real position
- Grippers that are stuck or flicker
- Missing values
- Idle or very short episodes
- Duplicate episodes

The checks are plain, readable rules, so you can see why an episode was flagged. A person makes the final call. You can also connect an AI assistant, such as Claude, Gemini, OpenAI or a model on your own computer, to ask questions about a dataset or get a second opinion on an episode.

### Curate: see the whole dataset at once

Every dot is one recording, and recordings that move alike sit close together. Unusual recordings and near-copies stand out, and you can filter the list and mark every match in one go, with undo.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-curate.png" alt="The Curate workspace: filters, a map with one mark per recording, coloured by check result, and a table of episodes">
</p>

<p align="center"><sub>The same dataset in Curate. Blue dots passed and yellow squares need a look. Diamonds are recordings that move unlike the rest.</sub></p>

### Coach: know what to record next

The coach draws a map around the robot of every place it picked something up, shades the areas with too few recordings, and gives you a numbered list of where to put the object next.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-coach.png" alt="The Coach workspace: in the middle, a fan-shaped map around the robot, blue where there are enough recordings and brown where there are too few, with four numbered gaps, and a list saying where to put the object for the next recordings; the Curate map on the left and the camera views on the right">
</p>

<p align="center"><sub>The coach on another public dataset, <a href="https://huggingface.co/datasets/lerobot/svla_so101_pickplace">lerobot/svla_so101_pickplace</a>, also unmodified. 58% of the pick-up area has enough recordings, and it suggests 40 more across four spots.</sub></p>

- **Camera pictures** show two existing episodes to place the object between, so you know where to put the object.
- **Tips** point out what never changes, such as always grabbing at the same angle.
- **Two-armed robots** get a map and a list for each arm.
- **Videos of human hands** work too, as a first version. Film yourself picking something up, and the coach shows which parts of the table you haven't covered.

The coach shows where recordings are missing. We still have to test how much filling those gaps improves a trained robot.

### Share the results

Studio can turn a dataset into a one-page report with the bad recordings, the gaps and what to record next. It opens in any browser, so the person reading it doesn't need Kindtix.

## Next: train robots in simulation

Our second product will be its own software, linked to Studio. This is how we plan for it to work:

1. **Build the virtual world.** Load a digital model of the robot, with its joints, motors, weight and sensors, into a physics simulator such as MuJoCo or NVIDIA Isaac Sim. Then add floors, objects and lighting.
2. **Let the robot practise.** In imitation learning, it copies demonstrations recorded by a person. In reinforcement learning, it tries things, gets a score and improves.
3. **Run many copies at once.** Simulations run in parallel and can go faster than real time, and a crash costs nothing.
4. **Randomise everything.** Friction, weight, lighting, object positions and sensor noise keep changing, so the robot doesn't memorise one perfect world.
5. **Move it to the real robot.** Load the trained "brain", called a policy, onto the hardware, then test it and fine-tune it with real data.

We'll build on existing physics simulators and start small, with one robot arm and one pick-and-place task.

## How they link

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-loop-dark.png">
    <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-loop-light.png" alt="A loop of four steps. Recordings, where a person shows the robot what to do, go to Kindtix Studio, which removes bad recordings and finds the gaps. Studio feeds the simulation, where the robot practises in a virtual world, and the simulation feeds the real robot. The simulation tells Studio what the robot still gets wrong, and the real robot gives new recordings. The simulation and its links are planned; the rest works today.">
  </picture>
</p>

Studio gives the simulation clean demonstrations to learn from. The simulation shows where the robot still fails, which will help the coach decide what to record next. New recordings from the real robot go back into Studio.

## Where we are

We're a small team. Studio works today and we're testing it on public LeRobot datasets. The simulation software is still a plan, and it may change as we learn. Our code is private for now.

Next for Studio:

- Publish a before and after: public datasets we cleaned, with every problem we found
- Compare our checks with a person's review
- Test on a real arm whether the coach's suggestions train a better robot

## Talk to us

Do you work with robots, or record robot data? [Open an issue](https://github.com/Kindtix/.github/issues/new) and tell us what slows you down. Please don't post private data there, because issues are public.
