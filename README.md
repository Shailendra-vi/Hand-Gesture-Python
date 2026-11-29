# Hand Gesture Recognition

Recognises hand gestures from a webcam in real time with Python. MediaPipe finds 21 landmarks on the hand, and a pre-trained TensorFlow model classifies them into one of ten gestures, which are drawn on the video.

**Gestures:** okay, peace, thumbs up, thumbs down, call me, stop, rock, live long, fist, smile

## How it works

1. OpenCV reads frames from the webcam.
2. MediaPipe Hands detects the hand and its 21 landmarks.
3. The landmarks go to the Keras model in `mp_hand_gesture/`.
4. The predicted gesture name is drawn on the frame.

## Run it

Requirements: Python 3.8+ and a webcam.

```bash
pip install opencv-python mediapipe tensorflow numpy
python hand_gesture_detection.py
```

Press `q` to quit.

## Credits

Based on the TechVidvan hand gesture recognition tutorial, including its pre-trained model. I built this to learn MediaPipe and OpenCV.
