# 🤖 KOORO – AI Mock Interviewer

**Your Personal AI Interview Partner | Practice. Perform. Improve.**

KOORO is an interactive, AI-powered 3D mock interview platform designed to simulate real-world interview experiences directly in your browser. It features a realistic 3D robot interviewer that conducts personalized **Technical, HR, and Mixed interviews** through natural voice or text interactions.

Powered by Large Language Models (LLMs), real-time speech processing, and on-device facial analysis, KOORO evaluates your answers, analyzes your communication skills and confidence, and provides actionable feedback to help you become interview-ready.

## ✨ Key Features

### 🤖 Interactive 3D AI Interviewer
- Real-time 3D robot avatar built using Three.js.
- Expressive facial animations, lip-syncing, eye tracking, and contextual gestures.
- Dynamic interviewer states: **Think → Speak → Listen → Observe → Judge**.
- Realistic and engaging face-to-face interview experience.

### 🎯 Personalized Interview Experience
- Multiple interview modes: Technical, HR, and Mixed.
- Difficulty levels: Easy, Medium, and Tough.
- Role-based interview questions tailored to your target position.
- Built-in and customizable interview topics.
- Resume-based personalized questions to evaluate projects, skills, and experience.
- Flexible answering modes with voice input and text input.

### 🧠 AI-Powered Interview Evaluation
- Intelligent question generation and answer evaluation using Groq-powered LLMs.
- Evaluates answers across three dimensions:
  - Technical Accuracy
  - Communication Skills
  - Confidence
- Identifies correctly covered and missed key points.
- Highlights mistakes and provides ideal sample answers.
- Delivers actionable suggestions for improvement.

### 🎙️ Real-Time Voice Interaction
- Speech-to-text using Whisper Large V3 Turbo.
- Natural voice responses using local Pocket TTS.
- Automatic silence detection for hands-free answering.
- Browser speech synthesis as an automatic voice fallback.
- Seamless switching between speaking and typing.

### 👁️ On-Device Face Tracking & Proctoring
- Privacy-focused facial analysis using face-api.js.
- Tracks eye contact, head orientation, and facial expressions.
- Detects multiple faces and absence of the candidate.
- Monitors tab switching, window focus changes, and paste events.
- Optional strict full-screen interview mode.
- Facial tracking runs locally in the browser without streaming camera video to external servers.

### 📊 Comprehensive Interview Reports
- Overall interview readiness score out of 100.
- Individual performance evaluation and detailed feedback.
- Speech analytics, including speaking pace and filler words.
- Body language and eye-contact insights.
- Personalized 7-day interview improvement plan.
- Downloadable interview reports in PDF and JSON formats.

### ⚡ Lightweight & Developer-Friendly
- Zero-dependency Node.js backend using native modules.
- No `node_modules` installation required.
- Powered by free-tier Groq API access, subject to provider limits.
- Local CPU-based Pocket TTS voice generation.
- Built-in offline Demo Mode with sample questions and rule-based scoring.
- Automatic fallback to browser speech synthesis when local TTS is unavailable.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| 3D Graphics | Three.js, WebGL |
| Backend | Node.js (Native HTTP, FS, Fetch) |
| AI Interviewer & Evaluation | Groq API – GPT-OSS-120B |
| Vision Analysis | Qwen Vision Model |
| Speech Recognition | Whisper Large V3 Turbo |
| Text-to-Speech | Pocket TTS, Web Speech API |
| Face Tracking | face-api.js |
| Local Runtime | uv / uvx |
| Reports | PDF and JSON |

## 🔄 How KOORO Works

1. **Configure:** Select your target role, interview type, difficulty, topics, and optionally provide your resume.
2. **Interview:** Interact with the 3D AI interviewer through voice or text.
3. **Analyze:** KOORO processes your responses, observes facial cues, and evaluates your performance.
4. **Evaluate:** Receive AI-powered feedback on technical accuracy, communication, and confidence.
5. **Improve:** Review your final performance report, readiness score, and personalized 7-day improvement plan.

## 🚀 Demo Mode

KOORO includes a built-in Demo Mode that allows users to explore the interview experience without configuring a Groq API key.

It provides sample interview questions and instant rule-based scoring, making it easy to test the interface and core interview workflow.

## 🎯 Project Objective

The main objective of KOORO is to make interview preparation more accessible, interactive, and effective by combining Agentic AI, 3D visualization, speech intelligence, and computer vision into a single platform.

Rather than simply presenting interview questions, KOORO simulates an interactive interviewer, evaluates candidate performance, identifies improvement areas, and helps users build confidence before attending real-world interviews.

## 🔮 Vision

**KOORO – More than a mock interview. Your AI-powered journey towards interview success.**


