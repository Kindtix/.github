<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-logo.png" alt="Kindtix logo" width="120">
</p>

<h1 align="center">Kindtix</h1>

<p align="center"><strong>Kindtix helps you find and fix bad robot recordings on your own computer, with no command line.</strong></p>

<p align="center"><a href="https://kindtix.github.io/kindtix-explainer/"><strong>▶ See how Kindtix works</strong></a> (interactive page)</p>

Robots learn by copying recorded demonstrations, and many of those recordings are broken. The video freezes, the cameras drift out of sync with the joints, or the arm never moves.

Kindtix Studio is an app that checks every recording in a [LeRobot](https://github.com/huggingface/lerobot) dataset, shows you the doubtful ones, and saves a clean copy. It works today and is in testing.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-studio.png" alt="Kindtix Studio: a list of episodes marked Pass or Flagged, two camera views, a 3D arm, a timeline with a row of pictures for each camera, and Keep, Remove and Needs fix buttons">
</p>

<p align="center"><sub>Studio on the public dataset <a href="https://huggingface.co/datasets/lerobot/svla_so100_stacking">lerobot/svla_so100_stacking</a>, unmodified. It flags 5 of the 56 episodes. In this one, the arm never moves.</sub></p>

## Download for Windows

A new test version is coming. The link will be here when it's ready.

## Review: clean the data

1. **Load** a LeRobot dataset from the Hugging Face Hub or a local folder. Camera videos and HDF5 files can be imported too (first version).
2. **Check** every episode automatically, for frozen or blurred video, video out of sync with the robot, sudden joint jumps, missing values, stuck grippers, idle time and more.
3. **Review** the flagged episodes and decide what to keep, remove or fix.
4. **Export** a new dataset with your labels and a report of every problem found. The original is never changed.

Studio finds recording faults. It often misses failed grasps, so watch your episodes too.

Your recordings stay on your computer unless you publish them or connect an online AI service.

## Coach: know what to record next

The coach maps every place the robot picked something up, shades the areas with too few recordings, and lists where to put the object next.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-coach.png" alt="The Coach tab: a map of the table from above, blue where there are enough recordings and brown where there are too few, with five numbered gaps, and a list saying where to put the object for the next recordings">
</p>

<p align="center"><sub>The coach on <a href="https://huggingface.co/datasets/lerobot/svla_so101_pickplace">lerobot/svla_so101_pickplace</a>, also unmodified. 25% of the pick-up area has enough recordings, and it suggests 50 more across five spots.</sub></p>

It shows where recordings are missing. We still have to test whether filling those gaps trains a better robot.

## Also in Studio

- **Timeline:** trim an episode, or cut one long recording into several, like in a video editor.
- **Curate:** see the whole dataset on one map, find unusual recordings and near-copies, and sort them in bulk.
- **First-person videos** (first version): find the usable parts of a long video from a head or chest camera.
- **Reports:** send one page with the problems and the gaps to somebody who doesn't have Kindtix.
- **AI assistant** (optional): ask Claude, Gemini, OpenAI or a model on your own computer about a dataset.

## Where we are

We're a small team, and we're testing Studio on public LeRobot datasets. Our code is private for now.

Next for Studio:

- Sign the Windows app and add automatic updates
- Publish a before and after: public datasets we cleaned, with every problem we found
- Compare our checks with a person's review
- Test on a real arm whether the coach's suggestions train a better robot

## Talk to us

Do you work with robots, or record robot data? [Open an issue](https://github.com/Kindtix/.github/issues/new) and tell us what slows you down. Please don't post private data there, because issues are public.
