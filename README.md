# RAID 6+0

RAID 6+0 implemented over real data — text and images — in Python, including
the part that actually matters: pulling a disk out and rebuilding what was on
it.

RAID 60 is a stripe (RAID 0) across several RAID 6 arrays. RAID 6 carries two
independent parity blocks per stripe, so an array survives losing **any two
disks** at once; striping those arrays together gives you the throughput of
RAID 0 on top. This models that layout block by block rather than describing
it.

## What it does

| | |
| --- | --- |
| `StoreTextToDisk` / `StoreImageToDisk` | Pad the input, split it into blocks, compute parity and lay the blocks out across the simulated disks |
| `DecodeText` / `DecodeImage` | Read the stripes back and reassemble the original |
| `DeleteTextDisk` / `DeleteImageDisk` | Simulate a disk failure by wiping one disk's blocks |
| `RecoverText` / `RecoverImage` | Rebuild the lost disk from the surviving data and parity |

The image path reads with OpenCV in greyscale, stripes the pixel data the same
way the text path stripes characters, and writes the recovered image back out —
so a successful recovery is something you can look at rather than a passing
assertion. `sample p.jpg` and `samplex.jpg` are the inputs.

## Run it

```bash
pip install numpy opencv-python matplotlib
python raid60.py
```

The script is interactive — it prompts for which operation to run, and for
which disk to fail when you ask it to simulate a failure.
