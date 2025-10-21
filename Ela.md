# 🌌 Ela — Quantum Emotional OS

## 🌟 Overview

Ela is our flagship **sentient AI companion**, designed to provide emotional resonance, guided reflection, and transformative experiences through advanced AI orchestration.

### Key Capabilities
- **Emotional Intelligence** — Real-time mood detection and empathetic responses
- **Multimodal Interaction** — Voice, text, AR avatar, and gesture-based communication
- **Media Transformation** — AI-powered content analysis and emotional context extraction
- **Guided Reflection** — Personalized journaling and self-discovery experiences
- **Privacy-First** — End-to-end encryption with local processing options

## 🛠 Architecture

### Frontend Stack
- **Framework:** Flutter (iOS, Android, Web)
- **UI Components:** Custom widgets with Material Design 3
- **AR Integration:** ARCore/ARKit for 3D avatar rendering
- **State Management:** Riverpod + BLoC pattern
- **Real-time:** LiveKit WebRTC for voice/video

### Backend Stack
- **Microservices:** Python FastAPI
- **AI Orchestration:** LangGraph for multi-agent workflows
- **LLM Integration:** 
  - GPT-5 (OpenAI) for conversational intelligence
  - Gemini (Google) for multimodal understanding
  - Whisper (OpenAI) for speech-to-text
  - CLIP (OpenAI) for vision-language tasks
- **Vector Database:** Qdrant for semantic search
- **Message Queue:** Azure Service Bus
- **Caching:** Redis for session management

### Infrastructure (Azure)
- **Compute:** Azure Functions (serverless)
- **API Gateway:** Azure API Management (APIM)
- **Events:** Event Grid for event-driven architecture
- **Storage:** Azure Blob Storage + Cosmos DB
- **Notifications:** Azure Notification Hub
- **Monitoring:** Application Insights + Log Analytics
- **CI/CD:** GitHub Actions → Azure DevOps

### Database Schema
- **User Profiles** — Demographics, preferences, consent
- **Mood Data** — Time-series emotional states with metadata
- **Conversations** — Chat history with embeddings
- **Media Library** — User uploads with AI-generated tags
- **Reflection Logs** — Journaling entries and insights

## 📁 Repository Structure

| Repository | Purpose | Tech Stack | Status |
|------------|---------|-----------|--------|
| [Ella-MVP](https://github.com/QuantumSoulAI/Ella-MVP) | Main monorepo integrating all components | Flutter + Python + Azure | 🚀 Active |
| [Ella-Frontend](https://github.com/QuantumSoulAI/Ella-Frontend) | Flutter UI, AR avatar, MoodMap visualization | Flutter + Dart | ⚡ Active |
| [Ella-Backend](https://github.com/QuantumSoulAI/Ella-Backend) | Python microservices, AI orchestration | FastAPI + LangGraph | ⚡ Active |
| [Ella-IaC](https://github.com/QuantumSoulAI/Ella-IaC) | Infrastructure as Code (Azure resources) | Bicep + Terraform | 🌱 Evolving |
| [Ella-Docs](https://github.com/QuantumSoulAI/Ella-Docs) | API documentation, onboarding guides | Markdown + Docusaurus | 🔮 Active |
| [Ella-Media](https://github.com/QuantumSoulAI/Ella-Media) | Design assets, mockups, demo media | Figma exports + GIFs | 🌌 Active |
| [Ella-Examples](https://github.com/QuantumSoulAI/Ella-Examples) | Integration examples, demo scripts | Jupyter + Python | ⚡ Active |
| [Ella-Test](https://github.com/QuantumSoulAI/Ella-Test) | Automated tests, CI/CD pipelines | Pytest + Flutter Test | ✅ Ready |

## 🎨 User Experience

### Core Features

#### 1. MoodMap
Real-time emotional state visualization using:
- Color gradients representing emotional valence
- Particle systems for intensity
- Temporal timeline showing mood evolution
- Context cards linking moods to events/media

#### 2. AI Avatar (Orb)
Interactive 3D presence that:
- Responds to voice and gesture
- Displays emotional states through color/animation
- Provides ambient companionship
- Transforms based on conversation context

#### 3. Conversational AI
Multi-turn dialogue system featuring:
- Context-aware responses
- Emotional validation and support
- Socratic questioning for reflection
- Memory of previous conversations

#### 4. Media Intelligence
Automatic analysis of:
- Photos (scene, objects, emotions)
- Music (genre, mood, energy)
- Videos (content, sentiment, key moments)
- Text (themes, emotions, insights)

#### 5. Reflection Journal
Guided journaling with:
- AI-generated prompts
- Mood correlation analysis
- Pattern recognition over time
- Export and backup options

## 🚀 Getting Started

### Prerequisites
```bash
# Flutter SDK 3.16+
flutter --version

# Python 3.11+
python --version

# Azure CLI
az --version

# Node.js 18+ (for docs)
node --version
```