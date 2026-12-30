# CV Face Blur Privacy

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-face-blur-privacy/)

> **Automatic Haar-cascade face anonymizer with Gaussian blur, pixelate, and censor-bar modes.**

Category: **Computational Photography & Geometry**

## Features

- Uses OpenCV's bundled frontal-face Haar cascade (no download needed)
- Three privacy modes: Gaussian blur, mosaic pixelation, black censor bar
- Ideal for quick video/photo anonymization before sharing


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-face-blur-privacy/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-face-blur-privacy.git
cd cv-face-blur-privacy
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `m`: Cycle anonymization mode
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
