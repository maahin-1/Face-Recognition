# Face Recognition: real-time webcam face, eye and smile detection with OpenCV LBPH

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/vision-OpenCV-5C3EE8?logo=opencv&logoColor=white)

**This project recognises known people in a live webcam feed using OpenCV's LBPH (Local Binary Patterns Histograms) face recognizer.** A training script learns from labelled face photos in per-person folders, and a second script runs real-time face, eye and smile detection with Haar cascades and labels each detected face with the person's name. It is a compact, readable example of classical (non-deep-learning) face recognition in Python.

---

## Contents

- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Results](#results)
- [How to Run](#how-to-run)
- [FAQ](#faq)
- [License](#license)

---

## Dataset

Custom face images organized in the `images/` folder with one subfolder per person. Haar Cascade XML classifiers for face, eye, and smile detection are stored in the `cascades/` folder.

## Tech Stack

- OpenCV (with `cv2.face` contrib module)
- NumPy
- Pillow
- pickle

## Results

Demonstrates real-time face, eye, and smile detection with identity labeling using OpenCV's LBPH recognizer via a live webcam feed. The system trains on labeled face images and performs recognition in real time.

## How to Run

1. Install dependencies: `pip install opencv-python opencv-contrib-python numpy Pillow`
2. Place training images in `images/`, with a subfolder for each person's name.
3. Update file paths in `faces-train.py` and `Face Recognition.py` to match your local setup.
4. Run `python faces-train.py` to train the LBPH recognizer and generate `trainner.yml` and `labels.pickle`.
5. Run `python "Face Recognition.py"` to start real-time face recognition via webcam. Press **q** to quit.

---

## FAQ

### What is this project?
A Python and OpenCV example that trains an LBPH face recognizer on your labelled photos and then identifies those people in a live webcam stream.

### How do I train it on my own faces?
Put photos in `images/<person-name>/`, update the paths in `faces-train.py`, and run it. It writes `trainner.yml` and `labels.pickle`.

### How do I run recognition?
Run `python "Face Recognition.py"` and press q to quit. Update the file paths inside the script first.

### Which libraries does it need?
`opencv-python`, `opencv-contrib-python` (for `cv2.face`), NumPy and Pillow.

### Is this deep learning?
No. It uses classical Haar cascades for detection and an LBPH recognizer, which run on a CPU in real time.

## License

The original code in this repository is MIT. See [LICENSE](LICENSE).

The Haar cascade XML files under `cascades/` come from OpenCV and other third parties and keep the license terms stated in their own file headers. The sample photos in `images/` are not covered by the MIT license; replace them with your own.
