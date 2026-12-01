# Final project — Emotion Detector (AI-Based Customer Feedback Analytics)

**Emotion Detector** (`oaqjp-final-project-emb-ai`) is a Flask web application powered by IBM Watson NLP (`EmotionPredict`) that analyzes customer text feedback and extracts fine-grained emotion scores (`anger`, `disgust`, `fear`, `joy`, and `sadness`) along with the dominant emotion.

## Project Structure

- `EmotionDetection/`
  - `__init__.py` — Package initialization importing `emotion_detection`
  - `emotion_detection.py` — `emotion_detector()` calling the Watson NLP EmotionPredict API, formatting scores, and handling HTTP 400 errors
- `test_emotion_detection.py` — Unit tests verifying emotion classification across all 5 emotions
- `server.py` — Flask web server exposing `/` and `/emotionDetector` with error handling for blank/invalid inputs
- `templates/index.html` & `static/mywebscript.js` — Interactive web UI

## Setup & Usage

```bash
python3 -m pip install requests flask pylint
python3 test_emotion_detection.py
python3 server.py
pylint server.py
```
