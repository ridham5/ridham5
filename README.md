## Hi, I'm Ridham 👋

Computer Engineering (Software Option) student at **Toronto Metropolitan University**, graduating **April 2027**.
I build backend and distributed systems, and I like working close to the hardware too. Looking for **new-grad Software Engineer roles (2027)**.

- 💼 **Former Software Developer Intern, Market Power Mitigation (16-month PEY) at the IESO**, Ontario's electricity system operator: led a 4-person co-op team that rebuilt a market-monitoring tool, took over a Python and Oracle SQL tool that cut one assessment from about a week to under 30 minutes, and automated 15+ recurring assessments
- ⚡ Built an **LLM inference engine and server in C++**, live on AWS
- 🔐 Building the backend for **SecureSense**, an IoT tamper-detection capstone
- 📍 Toronto / Brampton, ON

### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**LLM Inference Engine**](https://github.com/ridham5/llm-engine-cpp) | Runs a 360M-parameter chat model on a laptop with no GPU: 35x faster than plain code with SIMD, threads and int8. With 8 users at once, the first word arrives in 43 ms instead of 9.4 s. [Try it live](https://18-191-130-26.sslip.io) | C++20, ARM NEON, Docker, AWS, GitHub Actions |
| [**SecureSense**](https://github.com/ridham5/SecureSense) | Backend for an ESP32 tamper-detection safe: validates HMAC-signed device messages, blocks replays, and recovers from outages with 0 lost or duplicate events. 0.91 ms median processing | Python, FastAPI, SQLite, pytest, Docker, GitHub Actions |
| [**Student Budget Microservices**](https://github.com/ridham5/student-budget-microservices) | Budgeting app split into 5 microservices with 4 separate databases, async messaging over Kafka, deployed with Docker on Kubernetes (Google Cloud) | Java, JAX-RS, Tomcat, MySQL, Kafka, Docker, Kubernetes, GKE |
| [**AI Image Detector**](https://github.com/ridham5/ai-image-detector) | Tells real photos from AI-generated ones with three methods (FFT + SVM, ResNet-50, CLIP). ResNet-50 reaches 96.6% accuracy (AUC 0.995); robustness and unseen-generator tests, Grad-CAM, live demo | Python, PyTorch, scikit-learn, CLIP, Gradio |
| [**MCB1700 Media Center**](https://github.com/ridham5/MCB1700-Media-Center) | Firmware for an ARM Cortex-M3 board: photo gallery, USB audio player, Tetris and Snake on a 320×240 LCD with 64 KB of RAM | C, ARM Cortex-M3, Keil µVision |
| [**Rideshare Management System**](https://github.com/ridham5/Rideshare-Carpool-Management-System) | Full-stack carpool app: post, search and book rides, with role-based access and atomic seat booking so no ride is overbooked. I was PM and backend developer | React, Node.js, Express, MongoDB, JWT |

### Tools I use most

**Languages:** `Python` · `Java` · `C++` · `C` · `SQL (Oracle, MySQL)` · `JavaScript`  
**Backend & data:** `FastAPI` · `Node.js / Express` · `JAX-RS` · `pandas` · `PyTorch`  
**Infra:** `Docker` · `Kubernetes` · `AWS` · `Kafka` · `GitHub Actions` · `Linux` · `Git`  
**Embedded:** `ARM Cortex-M3` · `ESP32`

### Contact

[LinkedIn](https://linkedin.com/in/ridham-aggarwal) · ridhamaggarwal5@gmail.com
