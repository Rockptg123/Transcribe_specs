# 🕶️ Transcribe Specs – Assistive Communication System

## Overview
**Transcribe Specs** is an assistive technology project designed to enable **easy, real-time, two-way communication between deaf/mute individuals and hearing people**.

The system bridges the communication gap by converting:
- **Sign language → text → speech** for hearing users  
- **Spoken language → text** displayed directly to deaf users  

The primary objective of this project is to make communication **natural, accessible, and independent**, without requiring either person to learn sign language.

---

## Problem Statement
Deaf and mute individuals often face communication barriers when interacting with people who do not understand sign language. Existing solutions are often:
- Expensive
- Not portable
- Not real-time
- One-directional

**Transcribe Specs** addresses these challenges using **embedded systems, computer vision, and AI**, packaged into a wearable, spectacle-based interface.

---

## System Architecture

### 1. Deaf / Mute → Hearing Person
1. Live video feed is captured using a camera.
2. A vision-based AI model running on **Raspberry Pi 4** detects **American Sign Language (ASL)** gestures.
3. Detected gestures are converted into **text**.
4. The text is converted into **speech output** using a text-to-speech library.
5. The hearing person understands the spoken output in real time.

---

### 2. Hearing Person → Deaf / Mute
1. Spoken language is captured using a microphone.
2. Speech is converted into **text using Google Speech-to-Text API**.
3. The converted text is displayed on a **small OLED display**.
4. The OLED is mounted near the user’s eye, similar to a **smart spectacles display**, allowing the deaf user to read live subtitles.

---

## Hardware Used
- Raspberry Pi 4
- Camera module (for sign language detection)
- Microphone
- OLED display (spectacle-mounted)
- Speaker / audio output module
- Power supply / battery

---

## Software & Tools
- Python
- Computer vision–based ASL recognition model
- Google Speech-to-Text API
- Text-to-Speech (TTS) library
- Linux-based embedded environment (Raspberry Pi OS)

---

## Key Features
- Real-time sign language to text conversion
- Text-to-speech output for hearing users
- Speech-to-text conversion for deaf users
- Wearable, spectacle-mounted display concept
- Bi-directional communication support
- Designed for accessibility and ease of use

---

## Media
The following images demonstrate different components and processing stages of the system:
- ASL gesture recognition reference
- Speech-to-text conversion examples
- Google API interaction for conversation
- Video feed processing for sign recognition

All images are available in the `Media/` directory.

---

## Applications
- Assistive technology for deaf and mute individuals
- Public communication spaces (hospitals, offices, help desks)
- Educational environments
- Accessibility-focused wearable devices

---

## Future Improvements
- Support for additional sign languages
- Improved ASL model accuracy and inference speed
- Offline speech-to-text capability
- Further hardware miniaturization
- Mobile application integration

---

## Notes
This repository focuses on **project documentation and system design**.  
Source code is not publicly shared at this stage.

---

## Author
**Pruthvi R**  
Robotics & Embedded Systems Enthusiast
