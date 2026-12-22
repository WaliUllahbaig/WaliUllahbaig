<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="Shah Wali Ullah Baig, Data Scientist and AI Engineer: computer vision, NLP and business automation"></picture>

I'm a data scientist and AI engineer from Lahore, Pakistan. I build systems that read images and text, and I connect them to the everyday work of a business, so that a model ends up as a tool people use.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1f3a47?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTMgOWg0djEySDN6TTUgM2EyLjMwMCAyLjMwMCAwIDEgMSAwIDQuNjAwQTIuMzAwIDIuMzAwIDAgMCAxIDUgM3pNOS41MDAgOWgzLjgwMHYxLjcwMGMuNi0xIDEuOTAwLTIgMy45MDAtMiA0IDAgNC44MDAgMi42MDAgNC44MDAgNlYyMWgtNHYtNS42MDBjMC0xLjQwMCAwLTMuMTAwLTEuOTAwLTMuMTAwcy0yLjIwMCAxLjUwMC0yLjIwMCAzVjIxaC00eiIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://www.linkedin.com/in/shahwaliullahbaig/)
[![Kaggle](https://img.shields.io/badge/Kaggle-1f3a47?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/shahwaliullahbaig)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-1f3a47?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/22777981/shah-wali-ullah-baig)
[![Email](https://img.shields.io/badge/Email-0f8573?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shahwalibaig39@gmail.com)

## What I do

<p align="center">
<a href="#computer-vision"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vision-dark.svg"><img src="assets/vision-light.svg" width="270" alt="Computer vision: faces, safety gear, scans and handwriting"></picture></a>
<a href="#nlp-and-language-models"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/language-dark.svg"><img src="assets/language-light.svg" width="270" alt="NLP and language models: chatbots, agents and text understanding"></picture></a>
<a href="#business-automation"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/automation-dark.svg"><img src="assets/automation-light.svg" width="270" alt="Business automation: n8n workflows, APIs and dashboards"></picture></a>
</p>

## What I'm building now

**AI Desktop Assistant** is an AI assistant for office, finance and audit teams. The AI runs on their own Windows computer, not in the cloud, so their documents never leave the machine. An ordinary laptop with no graphics card is enough.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/assistant-dark.svg"><img src="assets/assistant-light.svg" width="100%" alt="Animated illustration: the assistant is asked what changed between two agreements, compares every line, and lists three changed figures"></picture>

*An illustration with sample figures. The project is private, so its code isn't public.*

- **Ask your files:** questions across documents, scans, spreadsheets and databases, answered with sources and charts
- **Compare documents:** every change between two versions of a contract or policy, in one report
- **Get office work done:** details from piles of scanned papers into Excel, file conversions, voiceovers, and help with files and folders, where nothing changes until the user agrees

## Selected projects

Projects with a link have public code.

### Computer vision

| Project | What it does | Built with |
|:--|:--|:--|
| **[Face recognition attendance](https://github.com/WaliUllahbaig/Computer-Vision-and-Deep-Learning/tree/main/Automatic%20Attendance%20System)** | Recognises people in a video and writes the attendance sheet. | OpenCV, face_recognition |
| **Exam face verification** | Compares a student's face with the enrolled one before an exam, and lets them in or not. Works offline. | Flask, face embeddings |
| **Safety and compliance monitoring** | Checks live video for protective equipment (PPE). | YOLOv8, OpenCV |
| **[Cardiac MRI segmentation](https://github.com/WaliUllahbaig/Computer-Vision-and-Deep-Learning/tree/main/Medical%20image%20segmentation%20for%20cardiac%20analysis%20using%20UNet)** | Outlines the heart muscle in MRI scans with a U-Net. | TensorFlow, NiBabel |
| **[Handwriting to text](https://github.com/WaliUllahbaig/Computer-Vision-and-Deep-Learning/tree/main/Handwritten%20image%20to%20text)** | Reads handwritten words from an image, with a small web app to try it. | Keras (CNN, BiLSTM, CTC), Flask |
| **[Age and gender prediction](https://github.com/WaliUllahbaig/Computer-Vision-and-Deep-Learning/tree/main/Gender%20and%20Age%20prediction)** | Predicts age and gender from a photo of a face, trained on UTKFace. | TensorFlow, Keras |

Also: crowd counting, fire detection, and games and presentations controlled by hand gestures.

### NLP and language models

| Project | What it does | Built with |
|:--|:--|:--|
| **[Robust BERT fine-tuning](https://github.com/WaliUllahbaig/Robust_BERT_Fine-Tuning_under_Class_Imbalance)** | Recognises six emotions in text, with a class-weighted loss so that rare emotions count too. **93% accuracy and 0.89 macro-F1 on the test set.** | PyTorch, Hugging Face |
| **[Codegen Agent](https://github.com/WaliUllahbaig/Codegen-Agent)** | A coding agent that runs on your own machine: it finds the relevant code in a project, writes new code, checks that it compiles, and repairs it when it doesn't. | Ollama, Qwen2.5-Coder, FAISS |
| **Data-driven chatbot** | Answers questions with real data from databases and APIs. | Python, NLP |
| **[GIFT Bot](https://github.com/WaliUllahbaig/Machine-Learning-and-NLP/tree/main/GIFT%20Bot)** | A mobile assistant for university students: it sorts their email and puts deadlines and quizzes first. | Flutter, Flask, Gmail API |
| **[Clickbait detection](https://github.com/WaliUllahbaig/Machine-Learning-and-NLP/tree/main/Clickbait%20Detection%20A%20Machine%20Learning%20Approach)** | Tells clickbait headlines from real news. **0.93 F1 on 8,640 unseen headlines.** | scikit-learn, spaCy, NLTK |

Also: a chatbot that answers from PDFs, OCR systems, churn prediction, and a mental health prediction model.

### Business automation

| Project | What it does | Built with |
|:--|:--|:--|
| **Automated audit system** | Runs audit work as an automated workflow. | n8n |
| **[PDF generation for n8n](https://github.com/WaliUllahbaig/pdf-generation-for-n8n)** | An API that turns HTML into PDF files, for workflows that need to produce documents by themselves. | Flask, WeasyPrint, Docker |
| **Counter management system** | Manages queues at service counters. | Python, PostgreSQL |
| **[StatusPlay](https://github.com/WaliUllahbaig/Status-Play-Web-App)** | One dashboard for sports groups to manage players, teams and court bookings. | Flask, JavaScript |

## Tools I use

**Languages**<br>
![Python](https://img.shields.io/badge/Python-1f3a47?style=flat-square&logo=python&logoColor=4B9CD8)
![R](https://img.shields.io/badge/R-1f3a47?style=flat-square&logo=r&logoColor=5B9BE0)
![SQL](https://img.shields.io/badge/SQL-1f3a47?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-1f3a47?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Java](https://img.shields.io/badge/Java-1f3a47?style=flat-square)
![Scala](https://img.shields.io/badge/Scala-1f3a47?style=flat-square&logo=scala&logoColor=EF5350)

**Machine learning and vision**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-1f3a47?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1f3a47?style=flat-square&logo=tensorflow&logoColor=FF8F00)
![Keras](https://img.shields.io/badge/Keras-1f3a47?style=flat-square&logo=keras&logoColor=F05050)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f3a47?style=flat-square&logo=scikitlearn&logoColor=F7931E)
![XGBoost](https://img.shields.io/badge/XGBoost-1f3a47?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-1f3a47?style=flat-square&logo=opencv&logoColor=7C8CFF)
![YOLOv8](https://img.shields.io/badge/YOLOv8-1f3a47?style=flat-square&logo=ultralytics&logoColor=6FA8FF)
![pandas](https://img.shields.io/badge/pandas-1f3a47?style=flat-square&logo=pandas&logoColor=E070C0)

**NLP and language models**<br>
![Hugging Face](https://img.shields.io/badge/Hugging_Face-1f3a47?style=flat-square&logo=huggingface&logoColor=FFD21E)
![Gemini API](https://img.shields.io/badge/Gemini_API-1f3a47?style=flat-square&logo=googlegemini&logoColor=8AB4F8)
![spaCy](https://img.shields.io/badge/spaCy-1f3a47?style=flat-square&logo=spacy&logoColor=09A3D5)
![Ollama](https://img.shields.io/badge/Ollama-1f3a47?style=flat-square&logo=ollama&logoColor=FFFFFF)
![FAISS](https://img.shields.io/badge/FAISS-1f3a47?style=flat-square&logo=meta&logoColor=4C9BFF)

**Automation, data and deployment**<br>
![n8n](https://img.shields.io/badge/n8n-1f3a47?style=flat-square&logo=n8n&logoColor=EA4B71)
![FastAPI](https://img.shields.io/badge/FastAPI-1f3a47?style=flat-square&logo=fastapi&logoColor=20C0AC)
![Flask](https://img.shields.io/badge/Flask-1f3a47?style=flat-square&logo=flask&logoColor=3BABC3)
![Django](https://img.shields.io/badge/Django-1f3a47?style=flat-square&logo=django&logoColor=5FC796)
![Docker](https://img.shields.io/badge/Docker-1f3a47?style=flat-square&logo=docker&logoColor=2496ED)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f3a47?style=flat-square&logo=postgresql&logoColor=7FA8E8)
![Power BI](https://img.shields.io/badge/Power_BI-1f3a47?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-1f3a47?style=flat-square&logo=linux&logoColor=FCC624)
![Oracle](https://img.shields.io/badge/Oracle-1f3a47?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-1f3a47?style=flat-square&logo=firebase&logoColor=FF7043)

## Learn with me

- **[Data Science Complete Course](https://github.com/WaliUllahbaig/Data-Science-Complete-Course)**: day-by-day notebooks with their datasets, from Python basics to machine learning written from scratch.
- **[Data analysis in R](https://github.com/WaliUllahbaig/R)**: visualisation, text mining, topic modelling and statistical models on real datasets.

## Get in touch

Do you have images, documents or a repetitive process that a model could handle? Write to me at [shahwalibaig39@gmail.com](mailto:shahwalibaig39@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/shahwaliullahbaig/).
