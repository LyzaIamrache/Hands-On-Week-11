# 🎓 Smart Campus AI System with Well-being Support

## 📌 Overview

This project presents a Smart Campus AI system designed to assist students by providing intelligent access to campus-related information while also supporting student well-being.

The system integrates AI reasoning, data retrieval, and an interactive dashboard to deliver meaningful and interpretable insights. In addition to general campus assistance, the system includes features related to student well-being, including awareness of substance-related risks and support-oriented information.

---

## 🎯 Objective

The objective of this project is to develop an AI-powered application that:

* Helps students access campus information efficiently  
* Supports student well-being through informative insights  
* Demonstrates integration of AI with real-world applications  
* Provides an interactive and user-friendly interface  

---

## ⚙️ Technologies Used

* **Python** – Core programming language  
* **Streamlit** – Web-based user interface  
* **Snowflake** – Data storage and analytics platform  
* **Groq (Llama3)** – AI model for reasoning and responses  
* **Claude API** – Used for document parsing (e.g., syllabus extraction)  
* **Pandas / NumPy** – Data processing and analysis  

---

## 🏗️ System Architecture

**Data Sources → Snowflake → Retrieval Layer → AI Agent → Streamlit Application → Monitoring**

This modular pipeline ensures efficient data processing, scalability, and clear separation of system components.

---

## 🔍 Key Features

### 🤖 AI Assistant

* Provides intelligent answers to student queries  
* Uses AI reasoning to generate meaningful and context-aware responses  

---

### 🌱 Well-being & Awareness Feature

* Provides general information related to student well-being  
* Raises awareness about substance-related risks  
* Offers educational guidance based on user queries  
* Designed for informational and support purposes only (not medical advice)  

---

### 📅 Smart Schedule Manager (Prototype)

* Displays class schedules and academic timelines  
* Integrates academic, campus, and personal events  
* Helps students organize and manage their time effectively  
* Supports future extension for automatic syllabus parsing and schedule extraction  

---

### 📊 System Insights

* Basic monitoring and evaluation of system performance  
* Interactive dashboard for user interaction and exploration  

---
### 🎤 Optional Voice Input

* Allows users to interact with the system using speech input  
* Enhances accessibility and user experience  

---
## ▶️ How to Run

```bash
pip install -r requirements.txt
streamlit run app/streamlit_app.py
---
## 📊 Results

The system demonstrates:

- Successful integration of AI with a real-world application  
- Interactive querying through a Streamlit-based interface  
- Efficient retrieval and response generation using an AI agent  
- A functional prototype for weekly schedule management  
- Support for student well-being through informational insights  

Overall, the project showcases a complete end-to-end pipeline combining data, AI modeling, and user interaction in a Smart Campus environment.
---
## ⚖️ Ethical Considerations

- This system provides informational support only  
- It does not replace professional or medical advice  
- No personal or sensitive data is collected  

