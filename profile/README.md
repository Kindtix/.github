<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-logo.png" alt="Kindtix logo" width="120">
</p>

<h1 align="center">Kindtix</h1>

<p align="center"><strong>Helping robots learn reliably, starting with their data.</strong></p>

Kindtix is an early-stage robotics company. We want to make it easier to get robots working in the real world, and we're starting with the data they learn from.

Robots learn by copying recorded demonstrations, and many of those recordings are broken. The video freezes, the cameras drift out of sync with the joints, or the arm sits idle for half the episode. Our first product finds those episodes before they reach training.

## Our first product: Kindtix Studio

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

## Where we are

We're a small, early-stage team. Studio works today and we're testing it on public LeRobot datasets. The code is private for now.

## Where we're going

Cleaning data is the first step. This is the order we plan to work in, and only the first step exists today:

1. **Clean data (now):** find and fix bad recordings.
2. **Collect data (next):** help teams record good demonstrations from the start.
3. **Train and test:** turn clean data into robot skills and measure how well they work.
4. **Support robots in the real world:** monitor deployed robots and feed their failures back into training.

We're talking to people in the field as we go, so the plan may change.

## Talk to us

Do you work with robots, or record robot data? [Open an issue](https://github.com/Kindtix/.github/issues/new) and tell us what slows you down. Please don't post private data there, because issues are public.
