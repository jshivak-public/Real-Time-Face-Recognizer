# Real-Time Face Recognition Demo

Python/OpenCV learning project that compares pretrained face embeddings in still images and a local webcam feed. Both scripts use the `face_recognition` library rather than training a custom model.

## What's implemented

| Script | Purpose |
|---|---|
| [main.py](main.py) | Extracts the first face from two sample images, computes a match and face distance, and draws annotations. |
| [attendence_project.py](attendence_project.py) | Loads reference images by filename and compares their embeddings with faces detected in a webcam frame. |

The image comparison path extracts pretrained 128-dimensional face descriptors and compares distances using the library's match criterion. The webcam demo detects faces in downscaled frames, scales bounding boxes back to full resolution, compares embeddings against the local reference set and displays the closest matching label or unknown.

## Run locally

Use a Python environment supported by `face_recognition` and its dlib dependency. Some platforms require a native C++ build toolchain to install dlib.

```bash
python -m pip install opencv-python numpy face-recognition
python main.py
```

The still-image demo opens two local OpenCV windows and waits for a key press. To try the separate webcam demo using consenting participants and valid single-face reference images:

```bash
python attendence_project.py
```

Run from the repository root; the scripts use relative `images/` paths. Stop the webcam loop from the terminal with Ctrl+C.

## Limitations

This is an exploratory local demo, not an access control or attendance system. It does not implement attendance persistence, liveness checks, calibrated accuracy evaluation or robust camera/error handling. The webcam path also needs more consistent RGB preprocessing. Use only images and video you are authorized to process; do not treat a face match as proof of identity.
