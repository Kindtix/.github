<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-logo.png" alt="Kindtix logo" width="120">
</p>

<h1 align="center">Kindtix</h1>

<p align="center"><strong>Helping robots learn reliably, from clean data to real hardware.</strong></p>

<p align="center"><a href="https://kindtix.github.io/kindtix-explainer/"><strong>▶ See how Kindtix works</strong></a> (interactive page)</p>

Kindtix is an early-stage robotics company. Our product, Kindtix Studio, cleans robot training data and coaches you on what to record next. It works today and is in testing.

## Kindtix Studio

Robots learn by copying recorded demonstrations, and many of those recordings are broken. The video freezes, the cameras drift out of sync with the joints, or the arm sits idle for half the episode. Even a clean dataset can have gaps, such as parts of the table where nobody ever recorded a pick-up.

Kindtix Studio is an app that finds both problems in datasets in the [LeRobot](https://github.com/huggingface/lerobot) format. It runs on your own computer, and your recordings stay there unless you publish them or connect an online AI service. It has three tabs:

| Tab | What you do there |
|---|---|
| **Review** | Watch one recording at a time, trim it, and decide whether to keep it |
| **Curate** | See the whole dataset on one map and sort it in bulk |
| **Coach** | Find out what to record next |

You can move, float or resize every panel, or open it in its own window on a second screen, then save the layout you like.

### Review: clean the data

1. **Load** a dataset from the Hugging Face Hub or a local folder. Raw robot recordings, as camera videos or HDF5 files, can be imported too (first version).
2. **Check** every episode automatically. Each one passes, fails, or is flagged for a person to look at.
3. **Review** the video next to the joint plot and a 3D view of the arm. You decide what to keep, remove or fix.
4. **Export** a new LeRobot dataset with your labels and a report of every problem found. Studio then compares the copy with the original, which it never changes.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-studio.png" alt="The Review tab: a list of episodes marked Pass or Flagged, two camera views, a 3D arm, a joint plot with flat lines marked as idle time, and Keep, Remove and Needs fix buttons">
</p>

<p align="center"><sub>Studio reviewing the public dataset <a href="https://huggingface.co/datasets/lerobot/svla_so100_sorting">lerobot/svla_so100_sorting</a>, unmodified. It passes 38 of the 52 episodes and flags 14. In this one, the arm never moves for the whole 11 seconds.</sub></p>

Studio checks for:

- Frozen or dropped video frames
- Black or blurred cameras, or a camera that was moved between recordings
- Video and robot data out of sync
- Sudden joint jumps
- Commands shifted from the robot's real position
- Grippers that are stuck or flicker
- Missing values
- Idle or very short episodes
- Duplicate episodes

The checks are plain, readable rules, so you can see why an episode was flagged. A person makes the final call.

### Timeline: trim and split

The Timeline works like the one in a video editor, with a row of pictures for each camera and the robot's movement under them. Drag an end to trim an episode, or cut one long recording into several episodes. Studio can also suggest the cuts, such as the waiting at the start or a new episode for each pick.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-timeline.png" alt="The Timeline panel under two camera views: a row of pictures per camera and a graph of the movement, with the first seconds greyed out and the kept part marked in blue">
</p>

<p align="center"><sub>Studio suggested this trim on <a href="https://huggingface.co/datasets/lerobot/svla_so101_pickplace">lerobot/svla_so101_pickplace</a>. The robot waits at the start, so 7.6 of the 10.1 seconds are kept.</sub></p>

Studio can repair two kinds of wrong values: readings that were lost for a moment, and commands that jump by a full turn. You see each old and new value and approve the repair first.

### Curate: see the whole dataset at once

Every dot is one recording, and recordings that move alike sit close together. Unusual recordings and near-copies stand out, and you can filter the list and mark every match in one go, with undo.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-curate.png" alt="The Curate tab: filters, a map with one mark per recording, coloured by check result, and a table of episodes">
</p>

<p align="center"><sub>The sorting dataset in Curate. Blue passed and yellow is flagged. Diamonds are recordings that move unlike the rest.</sub></p>

### Coach: know what to record next

The coach draws a map of every place the robot picked something up, shades the areas with too few recordings, and gives you a numbered list of where to put the object next.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-coach.png" alt="The Coach tab: a map of the table from above, blue where there are enough recordings and brown where there are too few, with five numbered gaps, and a list saying where to put the object for the next recordings; the Curate map on the left and the camera views on the right">
</p>

<p align="center"><sub>The coach on the pick-and-place dataset, also unmodified. 25% of the pick-up area has enough recordings, and it suggests 50 more across five spots.</sub></p>

- **Camera pictures** show two existing episodes to place the object between, so you know where to put the object.
- **Tips** point out what never changes, such as always grabbing at the same angle.
- **Two-armed robots** get a map and a list for each arm.
- **Videos of human hands** work too, as a first version. Film yourself picking something up, and the coach shows which parts of the table you haven't covered.

The coach shows where recordings are missing. We still have to test how much filling those gaps improves a trained robot.

### Long first-person videos (first version)

Wear a camera, record your work without stopping between tries, and Studio finds the parts you can use. It marks where the hands work in a clear picture, where you were walking or waiting, and where the picture is dark or blurred. You keep the clips you want and export them as video files or as a LeRobot dataset. That dataset has the video and the hand positions but no robot joints, so the usual robot policies can't train on it as it is.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kindtix/.github/main/profile/kindtix-pov.png" alt="A first-person video of two hands sorting things at a table, a coloured timeline under it, and a list of clips with Keep and Remove buttons">
</p>

<p align="center"><sub>A video from the public dataset <a href="https://huggingface.co/datasets/HoyerChou/EgocentricVideos">HoyerChou/EgocentricVideos</a>. Studio found 2.1 usable minutes in 3.3 recorded, in 12 clips. We haven't yet compared its choices with a person's.</sub></p>

### Share the results

Studio can turn a dataset into a one-page report with the bad recordings, the gaps and what to record next. It opens in any browser, so the person reading it doesn't need Kindtix.

### Ask an AI (optional)

You can connect Claude, Gemini, OpenAI or a model on your own computer, to ask questions about a dataset or get a second opinion on an episode. Everything else works without it.

## Download for Windows (test version)

[**Download Kindtix Studio 0.1.4**](https://github.com/Kindtix/.github/releases/download/v0.1.4/Kindtix.Studio-win-Setup.exe) (about 370 MB, Windows 10 or 11, 64-bit)

1. Run the downloaded file. It installs Studio for your account and puts a shortcut on your desktop. Windows may warn about an unknown publisher, because the installer isn't signed yet.
2. When the sign-in screen opens, choose **Continue without an account**.
3. Paste the name of a LeRobot dataset, for example `lerobot/svla_so101_pickplace`, or try the sample on the start screen.

This version is for testing only. Please email us before using it for anything else; the addresses are at the bottom of the app's window. The [release page](https://github.com/Kindtix/.github/releases/tag/v0.1.4) has the checksum and the licences of the parts inside.

## Where we are

We're a small team. Studio works today and we're testing it on public LeRobot datasets. Our code is private for now. You can [download a test version for Windows](#download-for-windows-test-version).

Next for Studio:

- Finish the Windows app, so that Studio installs like any other program
- Publish a before and after: public datasets we cleaned, with every problem we found
- Compare our checks with a person's review
- Test on a real arm whether the coach's suggestions train a better robot

## Talk to us

Do you work with robots, or record robot data? [Open an issue](https://github.com/Kindtix/.github/issues/new) and tell us what slows you down. Please don't post private data there, because issues are public.
