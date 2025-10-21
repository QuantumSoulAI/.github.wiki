# 🗺️ MoodMapper — Emotional Intelligence Engine

## 🌟 Overview

MoodMapper is the emotional intelligence core of the QuantumSoulAI ecosystem, providing real-time mood detection, analysis, and visualization capabilities.

## 🎯 Key Features

### Mood Capture
- **Multi-modal Input:**
  - Voice tone analysis
  - Facial expression recognition
  - Text sentiment analysis
  - Physiological data (heart rate, if available)
  - Manual mood logging

### Mood Analysis
- **Dimensional Model:**
  - Valence (positive ↔ negative)
  - Arousal (calm ↔ excited)
  - Dominance (controlled ↔ uncontrolled)
- **Categorical Emotions:** Joy, sadness, anger, fear, surprise, disgust
- **Complex States:** Nostalgia, contentment, anxiety, anticipation

### Visualization
- **MoodMap Dashboard:**
  - Color-coded emotional landscape
  - Temporal timeline with zoom controls
  - Pattern recognition highlights
  - Correlation with activities/media

## 🛠 Technical Architecture

### Data Pipeline
```
Input Sources → Preprocessing → AI Analysis → Storage → Visualization
```

### AI Models
- **Voice:** Wav2Vec2 for acoustic features
- **Face:** MediaPipe + Custom emotion classifier
- **Text:** RoBERTa fine-tuned on emotion datasets
- **Fusion:** Multi-modal ensemble model

### Storage Schema
```json
{
  "mood_id": "uuid",
  "user_id": "uuid",
  "timestamp": "ISO8601",
  "valence": 0.75,
  "arousal": 0.45,
  "dominance": 0.60,
  "primary_emotion": "joy",
  "confidence": 0.87,
  "context": {
    "activity": "listening_to_music",
    "location": "home",
    "weather": "sunny",
    "social": "alone"
  },
  "triggers": ["song:track_id_123"],
  "notes": "User-provided context"
}
```

## 📁 Repositories

| Repository | Purpose | Status |
|------------|---------|--------|
| [MoodMapper-Core](https://github.com/QuantumSoulAI/MoodMapper-Core) | ML models and analysis engine | ⚡ Active |
| [MoodMapper-UI](https://github.com/QuantumSoulAI/MoodMapper-UI) | Visualization components | ⚡ Active |
| [MoodMapper-Data](https://github.com/QuantumSoulAI/MoodMapper-Data) | Datasets and training pipelines | 🌱 Evolving |

## 🚀 Usage Examples

### Python SDK
```python
from moodmapper import MoodAnalyzer

analyzer = MoodAnalyzer()
result = analyzer.analyze_text("I'm feeling great today!")
print(result.valence)  # 0.85
print(result.primary_emotion)  # "joy"
```

### REST API
```bash
curl -X POST https://api.quantumsoulai.com/mood/analyze \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text": "Feeling anxious about tomorrow"}'
```

### Flutter Widget
```dart
MoodMapWidget(
  userId: currentUser.id,
  timeRange: TimeRange.last7Days,
  onMoodSelected: (mood) {
    print('Selected mood: ${mood.primaryEmotion}');
  },
)
```

## 📊 Research & Validation

### Model Performance
- **Text Sentiment:** 89% F1-score on test set
- **Voice Emotion:** 82% accuracy (RAVDESS dataset)
- **Facial Expression:** 85% accuracy (FER2013 dataset)
- **Multi-modal Fusion:** 91% accuracy

### Datasets Used
- GoEmotions (Google)
- RAVDESS (Ryerson Audio-Visual Database)
- AffectNet (facial expressions)
- Custom curated dataset (10K+ labeled samples)

## 🌐 Integration Points

MoodMapper powers emotional intelligence across:
- **Ela:** Real-time mood tracking and avatar responses
- **Saggr.AI:** Content emotional context analysis
- **EpicSag.AI:** Mood-based content recommendations

## 🤝 Contributing

Priority areas for contribution:
- Improved multi-modal fusion algorithms
- Additional language support (non-English emotions)
- Real-time processing optimization
- Privacy-preserving ML techniques

---

**MoodMapper** — Transforming emotional data into actionable insights.

---

> Thank you..