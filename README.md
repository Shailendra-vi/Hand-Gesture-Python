# Hand Gesture Recognition

Recognises hand gestures from a webcam in real time with Python. MediaPipe finds 21 landmarks on the hand, and a pre-trained TensorFlow model classifies them into one of ten gestures, which are drawn on the video.

**Gestures:** okay, peace, thumbs up, thumbs down, call me, stop, rock, live long, fist, smile

## How it works

1. OpenCV reads frames from the webcam.
2. MediaPipe Hands detects the hand and its 21 landmarks.
3. The landmarks go to the Keras model in `mp_hand_gesture/`.
4. The predicted gesture name is drawn on the frame.

## Run it

Requirements: Python 3.12 and a webcam.

The pinned versions matter. `mediapipe` releases after 0.10.21 removed the legacy
`mp.solutions` API this code is written against, and 0.10.21 in turn pins
`protobuf<5`, which caps TensorFlow at 2.18.x. Use a virtual environment so these
pins don't clash with other projects:

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate    # macOS / Linux
pip install -r requirements.txt
python hand_gesture_detection.py
```

Press `q` to quit.

## Credits

Based on the TechVidvan hand gesture recognition tutorial, including its pre-trained model. I built this to learn MediaPipe and OpenCV.
