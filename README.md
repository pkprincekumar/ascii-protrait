# ASCII Video

Play a video file or your webcam as live black and white ASCII art, using Python.

## Features

- Black and white ASCII rendering in its own window
- Works with video files and webcams
- Mirrored webcam view, like a selfie
- Sharpened edges and darkened corners for a clearer picture
- Video files loop automatically
- Skips frames on slower computers to keep normal speed

## Requirements

- Python 3.8 or newer
- NumPy
- OpenCV
- Pillow
- A desktop environment (the output opens in a window)

## Installation

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install the libraries:

```bash
pip install numpy opencv-python pillow
```

## Folder Setup

Put the code file and your video in the same folder:

```
ascii-video/
├── ascii_video.py
├── myvideo.mp4
└── README.md
```

Open a terminal in that folder before running the script. To open the folder:

```bash
cd path/to/ascii-video
```

Replace `myvideo.mp4` in the commands below with the exact name of your video, including its extension. If the name has spaces, put it in quotes:

```bash
python ascii_video.py "my holiday video.mp4"
```

A video stored in another folder also works if you give its full path.

## Usage

Play a video file:

```bash
python ascii_video.py myvideo.mp4
```

Use your webcam:

```bash
python ascii_video.py 0
```

If you have more than one camera, try `1` or `2`.

If you run the script without an argument, it looks for `video.mp4` in the current folder.

## Controls

| Key | Action |
|---|---|
| `Space` | Pause or resume |
| `R` | Restart the video (files only) |
| `Q` / `Esc` | Close the window |

## Settings

Change these values at the top of `ascii_video.py`:

| Setting | Default | Description |
|---|---|---|
| `COLS` | `130` | Characters in one row. Higher is sharper but slower |
| `CW`, `CH` | `7`, `11` | Size of each character cell in pixels |
| `HEIGHT` | `720` | Largest window height |
| `MAX_WIDTH` | `1280` | Largest window width |
| `CLARITY` | `0.45` | How visible the video is behind the text (`0` = text only) |

## How It Works

1. Each frame is resized and converted to grayscale.
2. Local contrast and edges are enhanced, and the corners are darkened.
3. The brightness of each cell is matched to a character, from light (`.`) to heavy (`@`).
4. The characters are drawn over a faint copy of the frame.

## Troubleshooting

| Problem | Solution |
|---|---|
| `Could not open video` | Check the file path, or try another camera number |
| Playback is choppy | Lower `COLS` to `100` |
| No window appears | Install `opencv-python`, not `opencv-python-headless` |

## Limitations

- No sound
- The output is not saved to a file
