# Terminal Video (ASCII Player)

Render videos as ASCII art in your terminal using OpenCV and NumPy.

## Requirements
- Python 3.8+
- OpenCV (`opencv-python`)
- NumPy (`numpy`)

Install dependencies:
```bash
pip install -r requirements.txt
```

Or directly:
```bash
pip install opencv-python numpy
```

## Usage
Run the script and follow prompts:
```bash
python index.py
```
- Enter path to a video file (e.g., `vid.mp4`).
- Optionally set terminal width (characters). Default: `80`.
- Optionally set FPS. Default: uses source video FPS if available; otherwise your value.

Press Ctrl+C to stop playback.

## How it works
- Frames are resized to the given character width, with height scaled to preserve aspect ratio (halved vertically to account for character cell proportions).
- Frames are converted to grayscale and normalized.
- Brightness maps to a character ramp: `" .:-=+*#%@"`.
- Screen is cleared each frame to animate playback in the terminal.

## Troubleshooting
- If playback is too fast/slow, specify `FPS` when prompted.
- Ensure your terminal window is large enough to display the chosen width.
- On Windows, clearing uses `cls`; on Unix-like systems, `clear`.
- If you see "Video file not found", check the path or place the file next to `index.py`.

## Notes
- Tested on Windows PowerShell. Should work similarly on macOS/Linux terminals.
- Large videos will be CPU intensive due to per-frame ASCII conversion.

## License
MIT
