# AI-Based-Text-Command-Interpretation-System

## 1. Project Introduction

The Text-to-Action Assistive System is an interactive application designed to convert text or voice input into visual human actions using 3D animations. The primary objective of this project is to assist people with hearing disabilities by representing information through gestures and body movements instead of audio.

The system uses rule-based intent detection to analyze the input sentence and maps it to predefined actions. These actions are then executed on a 3D animated character using Three.js and FBX animations, providing an intuitive and accessible form of communication.

## 2. Problem Statement
People with hearing impairments often face challenges in understanding audio-based information, such as announcements, instructions, or alerts. Existing systems mostly rely on text or sound, which may not always be effective or inclusive. There is a need for an assistive system that can: Interpret text or speech input Convert it into meaningful visual actions Present information in a human-understandable gesture format This project aims to address that gap by offering a visual, gesture-based communication system.

## 3. System Architecture
<img width="1020" height="587" alt="image" src="https://github.com/user-attachments/assets/eee6c132-c37e-4a70-825c-eb59f6ac5f5d" />

## 4. Module Description

### Input Module
- Accepts **text commands** through a user-friendly text input box  
- Accepts **voice commands** using browser-based speech recognition  
- Converts voice input into text for further processing  
- Supports natural language input for flexible interaction  

### Text Processing & Intent Detection Module
- Analyzes the input sentence using **Natural Language Processing (NLP)** techniques  
- Performs text preprocessing such as normalization and tokenization  
- Matches input commands with predefined phrases using a **rule-based intent map**  
- Identifies the corresponding **user intent (action)**  

### Action Mapping Module
- Maps the detected intent to a specific predefined system action  
- Ensures a **one-to-one mapping** between user command and action  
- Acts as an interface between intent detection and visual execution  

### Animation Rendering Module
- Loads **3D character models and FBX animations**  
- Renders animations using **Three.js (WebGL-based rendering)**  
- Plays animations smoothly using **AnimationMixer**  
- Handles animation transitions and automatically returns to the idle state  

### User Interface Module
- Displays the current command and action status  
- Shows the **3D animated character output** in real time  
- Designed for **clarity, accessibility, and ease of use**  
- Suitable for users with limited technical knowledge and hearing impairments

## 5. Technology Stack

### Frontend
- **HTML** – Structure of the web interface  
- **CSS** – Styling and responsive layout  
- **JavaScript** – Core logic and interaction handling  

### 3D Rendering & Animation
- **Three.js (WebGL)** – 3D rendering engine  
- **FBX** – Animation file format  
- **AnimationMixer** – Anima

## 6. Example Workflow

1. The user enters a text command or speaks a voice command  
2. The system converts voice input into text using browser-based speech recognition  
3. The input text is analyzed using NLP techniques  
4. The user’s intent is detected from the processed text  
5. The detected intent is matched with a predefined action  
6. The corresponding FBX animation is loaded  
7. The 3D character performs the mapped action  
8. The current action status is updated and displayed on the user interface  

---

## 7. Advantages

- Improves accessibility for **hearing-impaired users**  
- Provides **real-time visual feedback** through 3D animations  
- Supports **offline operation for text-based input**  
- Lightweight and fully **browser-based system**  
- Easily **scalable and extendable** for new commands and actions  
- Does not require **expensive hardware or special devices**  

---

## 8. Applications

- Assistive technology for hearing-impaired individuals  
- Educational and e-learning platforms  
- Emergency information and alert systems  
- Virtual assistant interfaces  
- Human–Computer Interaction (HCI) systems  
- Training and simulation environments  

---

## 9. Future Enhancements

- Integration of advanced **Natural Language Processing (NLP) models**  
- Support for **sign language gesture animations**  
- Multilingual text and voice input support  
- Mobile and tablet-friendly versions  
- AI-based intent classification using deep learning  
- Integration with **Virtual Reality (VR) and Augmented Reality (AR)** environments  

## 10. Web interface
<img width="1899" height="966" alt="image" src="https://github.com/user-attachments/assets/bdb884f1-f7cf-433b-b641-99e8dfa7c60c" />

## 📤 Output
### 🔹 Command Interpretation Output

<img width="1916" height="964" alt="image" src="https://github.com/user-attachments/assets/e201a486-4140-4018-af54-ebba88645c41" />

- Accepts user input in **natural language text or voice**
- Voice input is converted into text using browser-based speech recognition
- The system analyzes the text and identifies the **user intent**
- Each detected intent is mapped to a predefined system action

## 11. Viva / One-Line Description

**“The AI-Based Text Command Interpretation System converts user-provided text or voice commands into meaningful system actions using Natural Language Processing (NLP) and automation techniques, providing clear visual feedback for enhanced human–computer interaction.”**

