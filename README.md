# 🏥 AI-Powered Personal Health Assistant (Python + ML + Multimodal Data)

An intelligent healthcare assistant built with **Python**, combining **machine learning**, **audio processing**, and **image input** to provide personalized health recommendations. The system acts as a lightweight multimodal AI agent capable of:

* Analyzing patient voice inputs
* Reading and interpreting basic medical images
* Tracking patient data
* Generating health suggestions and condition insights

This project showcases a practical AI-driven medical helper prototype.

---

## 📸 Demo Assets

The project includes sample media files used for testing and demonstration:

* `patient_voice.wav` — Sample patient audio
* `doctor_voice.mp3` — Example generated doctor response
* `pimple.jpg` — Sample image for skin-condition analysis
* `sample.png` — Additional test image

![demo](pimple.jpg)

---

## 🔧 Features

* 🧠 **ML-powered health suggestion engine**
* 🎤 **Voice-to-text patient input** using speech processing
* 🗣️ **AI-generated doctor-style voice response**
* 🖼️ **Image-based symptom evaluation** (basic skin issue detection)
* 📊 **Patient health record tracking**
* 🧩 Modular Python design (doctor agent, patient interface, core logic)
* 🐳 **Dockerized application** for easy deployment

---

## 🗂️ Folder Structure

```
HealthAssistant/
├── app.py                  # Main application entry point
├── doctor.py               # Doctor agent logic & health analysis
├── doctor_voice.py         # Text-to-speech / voice response generator
├── doctor_voice.mp3        # Example doctor voice output
├── patient_voice.py        # Patient voice recording/processing
├── patient_voice.wav       # Sample patient audio
├── pimple.jpg              # Example medical image input
├── sample.png              # Additional image sample
├── output.wav              # Example audio output
├── Dockerfile              # Containerization
└── .gitignore
```

---

## 🚀 Getting Started

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

*(If you want, I can generate a proper `requirements.txt` based on your imports — just send your code.)*

### 2️⃣ Run the application

```bash
python app.py
```

### 3️⃣ Docker Run (Optional)

```bash
docker build -t health-assistant .
docker run -p 8000:8000 health-assistant
```

---

## 🧠 How It Works (System Overview)

### **Patient Input Layer**

* Voice recorded via `patient_voice.py`
* Converted to text using speech-to-text libraries
* Optionally accepts image input (skin condition checks)

### **Doctor Logic Layer** (`doctor.py`)

* Parses symptoms
* Performs rule-based or ML-driven analysis
* Generates health recommendations

### **Doctor Voice Response** (`doctor_voice.py`)

* Converts generated text responses into synthetic speech
* Outputs `.mp3` or `.wav` file

### **Output**

* Text summary
* Optional audio summary for accessibility

---

## 🧪 Example Flow

1. Patient records voice input:

   ```bash
   python patient_voice.py
   ```

2. System analyzes:

   * Symptoms from speech
   * Optional medical image

3. AI generates suggestion:

   ```
   "Based on the symptoms, you may be experiencing mild inflammation…"
   ```

4. Doctor-like voice response is created:

   ```bash
   python doctor_voice.py
   ```

---

## 📦 Suggested Dependencies (If Missing)

```
speechrecognition
pydub
torch
tensorflow
opencv-python
numpy
pillow
gtts
```

---

## 🙌 Acknowledgements

* Python SpeechRecognition
* OpenCV
* TTS/Audio libraries
* ML frameworks used (PyTorch, TensorFlow, etc.)
