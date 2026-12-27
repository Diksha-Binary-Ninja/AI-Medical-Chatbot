# AI-Medical-Chatbot

## Overview

The AI Medical Chatbot is an AI-powered application that allows users to describe their health concerns through voice and upload skin images for AI-assisted analysis.

The application combines speech recognition, Generative AI, image analysis, and text-to-speech technology to provide an interactive experience. Users can speak about their concerns, receive an AI-generated response, and listen to the response in audio format.

**Note:** This project is intended for educational and informational purposes only. It does not replace professional medical advice, diagnosis, or treatment.

## Features

- **Voice Input:** Users can record or upload their voice to describe their health concerns.
- **Speech-to-Text:** Groq Whisper converts the user's voice into text.
- **Image Input:** Users can upload skin images for AI-assisted visual analysis.
- **AI Response Generation:** Groq AI processes the patient's description and image to generate a response.
- **Text-to-Speech:** Deepgram converts the generated response into audio.
- **Interactive Interface:** Gradio provides a simple and user-friendly interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Gradio | User interface |
| Groq API | AI response generation |
| Whisper | Speech-to-text conversion |
| Deepgram | Text-to-speech conversion |
| Pillow (PIL) | Image processing |
| python-dotenv | Environment variable management |

## How It Works

The application follows a simple workflow:

1. The user records or uploads a voice message describing their health concern.
2. Groq Whisper converts the voice message into text.
3. The user uploads a skin image.
4. The image and extracted text are sent to the Groq AI model.
5. The AI model generates a response based on the provided information.
6. Deepgram converts the response into audio.
7. The user can view and listen to the generated response through the Gradio interface.

## Project Structure

```text
AI Doctor/
│
├── main.py              # Main Gradio application
├── brain_groq.py        # AI response generation and image processing
├── voice.py             # Voice-to-text functionality
├── doctor_voice.py      # Text-to-speech functionality
├── .env                 # API keys and environment variables
├── .gitignore           # Files excluded from Git
└── README.md            # Project documentation
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-link>
cd AI-Doctor
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

For Windows PowerShell:

```powershell
venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install gradio groq deepgram-sdk python-dotenv pillow
```

### 5. Configure API Keys

Create a `.env` file in the project folder and add your API credentials:

```env
GROQ_API_KEY=your_groq_api_key
DEEPGRAM_API_KEY=your_deepgram_api_key
GROQ_MODEL=your_supported_vision_model
```

Replace the placeholder values with your actual API keys and a supported Groq vision model.

**Important:** Never upload your `.env` file or expose your API keys on GitHub.

### 6. Run the Application

Open the project in Visual Studio Code, activate your virtual environment, and run:

```bash
python main.py
```

Open the local Gradio URL displayed in your terminal, usually:

```text
http://127.0.0.1:7860
```

## Future Improvements

- Add support for medical reports and other document formats.
- Improve image analysis capabilities.
- Support video-based analysis.
- Add multilingual voice interaction.
- Improve response accuracy and safety guardrails.
- Include secure patient history and conversation management.

## Learning Outcomes

Through this project, I gained practical experience in:

- Integrating multiple AI APIs into one application.
- Implementing speech-to-text and text-to-speech functionality.
- Processing images using Python.
- Working with multimodal AI models.
- Building interactive applications using Gradio.
- Managing API keys and environment variables.

## Disclaimer

This chatbot is an experimental AI project developed for learning and demonstration purposes. Its responses may be inaccurate or incomplete. It is not a substitute for consultation with qualified healthcare professionals. Users should seek professional medical attention for health concerns.

---

**Developed as a hands-on project exploring the practical applications of Artificial Intelligence and Generative AI.**
