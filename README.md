# Captrio

Captrio is an AI-powered accessibility platform featuring a mobile application (Flutter) and a powerful backend service (FastAPI). It bridges communication gaps by providing real-time speech translation, visual dictionary lookups, and live Indian Sign Language (ISL) gesture recognition.

## 🌟 Key Features

*   **Real-time Speech Translation:** Translate live audio/speech across English, Hindi, Tamil, Telugu, and Malayalam using WebSockets.
*   **Sign Language Recognition (ISL):** Uses MediaPipe to track hand gestures from live camera feeds and map them to Indian Sign Language phrases.
*   **Media Processing:** Upload local audio/video files or provide YouTube links for automated transcription and translation.
*   **Visual Dictionary:** Integrated NLTK dictionary that fetches meanings, synonyms, and context images dynamically via the Pexels API.

## 🏗️ Project Structure

The repository is divided into two main components:
*   `/lib` - The cross-platform mobile application built with **Flutter**.
*   `/backend` - The AI translation and gesture recognition server built with **Python & FastAPI**.

---

## 🚀 Getting Started

### 1. Backend Setup (Python)

The backend requires **Python 3.11** or **Python 3.12** (Python 3.13+ is not fully supported by all compiled AI dependencies).

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   ```bash
   # Windows
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   
   # macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the backend server:
   ```bash
   uvicorn main:app --reload
   ```
   *The server will be available at `http://127.0.0.1:8000` (API Docs at `/docs`).*

### 2. Frontend Setup (Flutter)

Ensure you have the [Flutter SDK](https://docs.flutter.dev/get-started/install) installed.

1. Navigate to the project root:
   ```bash
   cd captrio
   ```
2. Fetch dependencies:
   ```bash
   flutter pub get
   ```
3. Run the application:
   ```bash
   flutter run
   ```

## 🛠️ Technology Stack
*   **Frontend:** Flutter, Dart
*   **Backend API:** FastAPI, Uvicorn, WebSockets
*   **AI/ML:** MediaPipe (Hand tracking), SpeechRecognition, Deep-Translator, NLTK
*   **Media Parsing:** yt-dlp, MoviePy, OpenCV

## 📄 License
This project is for educational and accessibility purposes.
