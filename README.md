![Header](https://capsule-render.vercel.app/api?type=waving&color=0:090979,50:00D4FF,100:7B2FF7&height=180&section=header&text=Pavan%20Mohith&fontSize=56&fontColor=ffffff&animation=fadeIn)

<div align="center">

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=00D4FF&center=true&width=620&lines=Edge+AI+%26+Computer+Vision+Researcher;Co-inventor+on+a+published+Indian+patent+application;Python+%C2%B7+PyTorch+%C2%B7+Django+%C2%B7+IoT;CSE+%40+KL+University+%C2%B7+CGPA+9.34)

[![GitHub](https://img.shields.io/badge/GitHub-Mohiru2005-181717?style=for-the-badge&logo=github)](https://github.com/Mohiru2005)
[![Email](https://img.shields.io/badge/Email-pesalamohith@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pesalamohith@gmail.com)
[![HackerRank](https://img.shields.io/badge/HackerRank-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/h23000310661)
[![CodeChef](https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/users/cosmic_mochi)
<!-- Add your LinkedIn here once you have the profile URL:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-HANDLE) -->

</div>

---

## 👋 About me

I'm a final-year Computer Science student at **KL University** who builds machine learning that has to run on small hardware, and the software around it. My work sits between **computer vision for agriculture**, **edge computing** and **IoT backends**.

| | |
|---|---|
| 🔭 **Working on** | Attention placement in lightweight detectors for edge deployment |
| 📜 **Published** | Indian patent application No. 202641133140 A (co-inventor) |
| 🧠 **Core stack** | Python, PyTorch, YOLOv8, Django, MQTT |
| ☁️ **Learning** | Docker, Kubernetes, DevOps workflows |
| 🎓 **Graduating** | 2027 |

---

## 📜 Patent

<table>
<tr>
<td>

### Edge-Optimized Asymmetric Attention Routing for Real-Time Agricultural Object Detection

![Status](https://img.shields.io/badge/Indian_Patent_Application-Published-7B2FF7?style=flat-square)
![Role](https://img.shields.io/badge/Role-Co--Inventor-00D4FF?style=flat-square)

An edge-oriented detection architecture that applies spatial attention to shallow feature levels (P2/P3) to preserve fine object boundaries, and uses density-gated routing to skip unnecessary computation in deeper layers. It targets dense, partially occluded agricultural objects on resource-constrained devices.

**Application No.** 202641133140 A &nbsp;·&nbsp; **Filed** 05 Nov 2026 &nbsp;·&nbsp; **Published** 13 Nov 2026 (Patent Office Journal No. 46/2026)
**Applicant:** Koneru Lakshmaiah Education Foundation

</td>
</tr>
</table>

---

## 🔬 Research: where should attention go in a tiny detector?

**Repo:** [YoloV8nWeedDetection](https://github.com/Mohiru2005/YoloV8nWeedDetection) &nbsp;·&nbsp; **Stack:** Python · PyTorch · Ultralytics YOLOv8 · CBAM

Small weeds in aerial imagery are mostly resolved at the shallow P2/P3 levels. I tested whether adding attention only there works as well as adding it everywhere, using a custom **residual CBAM** module with a zero-initialised learnable scale, so pretrained YOLOv8n weights are preserved at the start of training.

**Setup:** 823 training / 235 validation images, 50 epochs, same seed and hyperparameters for every run.

| Model | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 | Params added vs. YOLOv8n |
|---|---|---|---|---|---|
| Vanilla YOLOv8n | 0.736 | 0.711 | **0.776** | **0.518** | none |
| Uniform CBAM (P2–P5) | 0.645 | 0.655 | 0.681 | 0.414 | +43.9K |
| **Asymmetric CBAM (P2–P3)** | 0.708 | 0.646 | 0.690 | 0.407 | **+2.8K** |

**What I found**
- Asymmetric placement beat uniform placement on precision and mAP@0.5 while adding about **16× fewer parameters**.
- Inference was **2.8 ms per image** on a T4 GPU for the asymmetric model.
- On this small dataset, plain YOLOv8n still scored highest. The open question is whether the gap closes with more data or longer training, and that is what I'm investigating next.

---

## 💡 Projects

### 🏠 NexusHome: AI-powered smart home automation
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

- Real-time IoT device monitoring and remote appliance control.
- MQTT messaging between devices and Django backend services.
- Centralised dashboard for sensor data and device status, with automation rules on top.

### 🌱 Asymmetric Attention YOLOv8
See the research section above.

---

## 🚀 Repositories

<div align="center">

<a href="https://github.com/Mohiru2005/YoloV8nWeedDetection"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=YoloV8nWeedDetection&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/Mohiru2005/CVR"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=CVR&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/Mohiru2005/IOT_PROJECT_AG"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=IOT_PROJECT_AG&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/Mohiru2005/IOT_PROJECT_DJANGO"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=IOT_PROJECT_DJANGO&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/Mohiru2005/SmartMealTracker"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=SmartMealTracker&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/Mohiru2005/Tomato"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Mohiru2005&repo=Tomato&theme=tokyonight&hide_border=true" /></a>

[![All repositories](https://img.shields.io/badge/Browse_all_repositories-00D4FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/Mohiru2005?tab=repositories)

</div>

---

## 🧰 Tech stack

| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **AI / ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square) |
| **Backend & IoT** | ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Cloud & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 🏆 Highlights

- 📜 Co-inventor on a published Indian patent application in edge-based agricultural object detection.
- 🥇 Qualified for the first round of the MSME Hackathon.
- 🎓 B.Tech CSE at KL University, **9.34 CGPA** (Intermediate 89%, SSC 98%).
- 🧭 Technical Core Team Lead, Yuva Tourism Club (2024–2025).
- 🛡️ Completed a 4-day Cybersecurity Workshop by Cyberyaan.
- 📜 Git Foundations Certification.

---

<div align="center">

**Open to internships and research collaborations in edge AI, computer vision and backend development.**
Reach me at [pesalamohith@gmail.com](mailto:pesalamohith@gmail.com).

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:090979,50:00D4FF,100:7B2FF7&height=100&section=footer)

</div>
