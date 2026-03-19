# 🌍🤖 LanguaBot Core

**A sleek, natively multilingual conversational AI powered by Google Gemini 2.5 Flash.**

---

## 📖 Table of Contents
1. [About The Project](#-about-the-project)
2. [Key Features](#-key-features)
3. [Tech Stack](#-tech-stack)
4. [Quick Start Guide](#-quick-start-guide)
5. [Project Structure](#-project-structure)

---

## 🚀 About The Project
LanguaBot is a lightweight but powerful web application designed to break down language barriers. Unlike traditional bots that require external translation APIs, LanguaBot leverages the native multilingual capabilities of foundational LLMs to detect, process, and respond to user inputs in their native language in real-time.

---

## ✨ Key Features
* **Zero-Configuration Translation:** Speak to it in Japanese, Spanish, or English. It automatically adapts without explicit language toggles.
* **Glassmorphism UI:** A modern, dark-themed interface built with CSS backdrop filters and responsive design.
* **Asynchronous Processing:** Non-blocking API calls ensure the UI remains snappy.
* **Visual Feedback:** Integrated typing indicators and smooth message animations.
* **Secure by Design:** API keys are completely isolated using environment variables.

---

## 🛠 Tech Stack
* **Backend:** Python & Flask
* **AI Engine:** google-genai (Gemini 2.5 Flash)
* **Frontend:** HTML5, Vanilla JS, CSS3
* **Security:** python-dotenv

---

## ⚡ Quick Start Guide

Follow these steps to get your own instance of LanguaBot running locally.

### Step 1: Setup the Environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Configure API Keys
Create a file named `.env` in the root folder and add your key:
```text
GEMINI_API_KEY="your_actual_api_key_here"
```

### Step 4: Boot the Core
```bash
python app.py
```
Navigate to [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

---

## 📂 Project Structure
```text
LanguaBot/
├── templates/
│   └── index.html         
├── app.py                 
├── requirements.txt       
├── .gitignore             
└── README.md              
```